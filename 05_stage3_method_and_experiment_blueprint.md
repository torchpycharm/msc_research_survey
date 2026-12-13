# Stage 3：方法架构与双真车实验方案设计（方向 2A × 场景 A）

> [!IMPORTANT]
> **当前锁定坐标（基于 Stage 2 确认）**
> - **算法主线（方向 2A）**：解耦式双时间尺度潜空间世界模型（*Disentangled Dual-Timescale Sim-Prior Latent World Model*）——同时在线适应**“自车物理动力学失配”**与**“局部遮挡下的未知/中途变招对手”**。
> - **验证场景（场景 A）**：遮挡掩体下的 **1v1 双目标区域攻防拦截博弈（Occluded Multi-Zone Reach-Avoid Game）**——依托 `27_sim`（1 kHz MuJoCo）预训练 + **2 台真实全自主轮式底盘**（车载 Livox Mid-360 + Jetson Orin NX）零碰撞实测。
> - **目标投稿档位**：**ICRA / IROS / IEEE RA-L**（稳健保底与快发首选）或 **CoRL**（若真机跨人类遥控对手与解耦消融曲线足够惊艳）。

---

## 1. 审稿人灵魂拷问（Devil's Advocate）：为什么不能直接把 PIA (TD-MPC2) 和对手分类器拼起来？

在动笔写代码和见许老师之前，必须先回答顶会审稿人最刁钻的一问：*“如果我直接跑 PIA (`2610.26757`)，或者在 TD-MPC2 (`2310.16828`) 输入里拼一个 LILI (`2011.06619`) 的潜向量，会发生什么？”*

通过对 `2610.26757`、`2310.16828` 与 `2610.04937` 全文公式的交叉推演，直接拼接会撞上**三个非平凡的底层耦合死结**（这正是你论文 Introduction 最硬的理论立意）：

1. **时间尺度错配与在线经验池污染（Timescale Mismatch & Replay Contamination）**：
   - PIA（`2610.26757` Alg. 1）通过混合离线仿真池 $\mathcal{B}_{\text{off}}$ 与真机在线池 $\mathcal{B}_{\text{on}}$（按比例 $q_\alpha = \alpha p_{\text{off}} + (1-\alpha)p_{\text{on}}$）在**回合间**微调单一世界模型参数 $\theta$。
   - **物理失配（地面摩擦、轮胎滑移、功率限幅）是慢变/准静态的**（跨回合恒定）；但**对手战术变招是毫秒—秒级非平稳的**（回合第 6 秒还在佯攻 $G_1$，第 7 秒借掩体盲区急折切向 $G_2$）。把非平稳对手轨迹塞进单一在线微调池，不同战术模式下的转移 $(s_t, a_t) \to s_{t+1}$ 会在隐空间相互覆盖抵消，导致世界模型越微调越糊。
2. **隐空间残差归因混淆与不确定性惩罚失灵（Residual Confounding & Wrong Uncertainty Response）**：
   - TD-MPC2 是无解码器（Decoder-free）隐式世界模型，潜一致性损失 $\|d_\theta(z_t, a_t) - \text{sg}(h_\theta(s_{t+1}))\|_2^2$ 把自车状态与对手状态揉在同一个潜向量 $z_t$ 中。一旦预测残差飙升，单一潜模型**分不清是“自车地面打滑没刹住”还是“对手突然变向假动作”**。
   - 更致命的是：PIA 对所有模型不确定性施加统一的**保守惩罚（Uncertainty Penalty）**——在单车竞速中，不确定 = 减速保安全；但在 1v1 遮挡拦截中，对手躲进掩体导致“意图不确定性”飙升时，统一惩罚会让防守车**原地僵死不敢动**，而最优策略恰恰是**卡在 $G_1, G_2$ 中轴线做多假设对冲（Hedging）或主动探头恢复视线（Active Probing）**！
3. **闭环博弈引发的分类器分布偏移（Closed-Loop Probing Shift，`2610.04937` Sec. III-A 证明）**：
   - 若用独立分类器识别对手模式并硬切换策略，防守车一变招，进攻车的观测与反应轨迹随之改变，立刻触发分类器在两个类别间高频震荡。

---

## 2. 核心算法架构：双时间尺度解耦潜世界模型（Dual-Timescale Factorized World Model）

为了逐一击破上述三个死结，我们将架构设计为 **“一套 100% Sim-to-Real 对齐的轻量化感知接口 + 三个精准耦合的算法模块”**。

### 2.1 零视觉渲染鸿沟的观测与动作接口（直接复用你现有的 `27_sim` 与 `27_nav_software`）

> [!TIP]
> **为什么完全不用 RGB 图像？**
> 彻底绕开游戏渲染与真实相机光照的 Sim-to-Real 鸿沟！直接采用 **2D 激光雷达距离扇区 + 视线遮挡掩码（LOS-Masked）相对运动状态**——这套数据在 `27_sim`（MuJoCo `ray` 传感器）与真车（Livox Mid-360 点云压平切片 + FAST-LIO2 定位）之间**物理几何几乎 1:1 同构**，训练极快（单卡数小时）、真车零微调即可对齐输入格式。

- **控制频率分层**（遵循 `From Hitter to Player 2610.14067` 的运动-策略解耦准则）：
  - **上层世界模型规划器（10–20 Hz，Jetson Orin NX）**：输出连续底盘期望速度指令 $\mathbf{a}_t = (v_x^{\text{cmd}}, v_y^{\text{cmd}}, \omega_z^{\text{cmd}}) \in \mathbb{R}^3$。
  - **底层运动控制器（1 kHz，STM32H7 固件 / `27_sim` 级联 PID + 功率限幅模型）**：跟踪 $\mathbf{a}_t$ 并执行硬安全避碰屏障（Control Barrier / 虚拟刹停）。
- **两路严格物理隔离的输入流**：
  1. **自车本体动力学流 $\mathbf{x}^{\text{ego}}_t$**（完全不含任何对手信息！）：
     $$\mathbf{x}^{\text{ego}}_t = \big[\mathbf{v}^{\text{body}}_t,\; \mathbf{a}_{t-1},\; \mathbf{v}^{\text{body}}_t - \mathbf{a}_{t-1},\; p^{\text{arena}}_t\big]$$
     包含车体速度、上一拍指令及速度跟踪残差——专门暴露地面摩擦打滑、电机惯量延迟与功率受限特征。
  2. **局部遮挡博弈观测流 $\mathbf{o}^{\text{game}}_t$**（严格模拟真实车载局部视野，绝不开上帝视角！）：
     $$\mathbf{o}^{\text{game}}_t = \big[\mathbf{l}^{\text{lidar}}_t \in \mathbb{R}^{36},\; m^{\text{vis}}_t \cdot \mathbf{p}^{\text{rel}}_{\text{opp}, t},\; m^{\text{vis}}_t \cdot \mathbf{v}^{\text{rel}}_{\text{opp}, t},\; \mathbf{p}^{\text{last}}_{\text{opp}, t},\; \Delta t_{\text{lost}}, \; \mathbf{p}^{\text{goals}}_{\text{rel}, t}\big]$$
     其中 $m^{\text{vis}}_t \in \{0, 1\}$ 为**视线遮挡掩码（LOS Mask）**：只有当对手处于自车探测半径内且两者连线未被障碍箱遮挡（真车直接由车载 LiDAR 聚类/跨车位姿加实时射线遮挡裁剪生成，严谨且可复现！）时 $m^{\text{vis}}_t = 1$；一旦对手钻进掩体阴影，$m^{\text{vis}}_t = 0$，模型只能看到“最后消失位置 $\mathbf{p}^{\text{last}}_{\text{opp}}$ 与丢失时长 $\Delta t_{\text{lost}}$”。

---

### 2.2 三大核心算法模块（对应论文 Method 的三个小节）

```mermaid
flowchart TD
    subgraph Inputs["实时车载输入 (10-20 Hz)"]
        EgoHist["自车本体指令-响应窗口\nτ_ego (t-Hp : t)"]
        GameHist["局部遮挡交互历史窗口\nτ_game (t-Ho : t, 含 LOS 掩码)"]
    end

    subgraph Module1["模块 1：双时间尺度解耦潜编码器"]
        PhysEnc["慢尺度物理潜编码器 E_phys\n(跨回合平滑更新 / 在线微调)"]
        OppEnc["快尺度对手信念编码器 E_opp\n(Causal Transformer / GRU)"]
        Surprise["预测惊奇度变点门控 β_t\n(检测中途变招 → 秒级重置旧信念)"]
        EgoHist --> PhysEnc --> Zp["物理潜变量 z_phys\n(摩擦 / 延迟 / 功率特性)"]
        GameHist --> OppEnc --> Surprise --> Zo["对手策略信念分布\nN(μ_opp, σ_opp²)"]
    end

    subgraph Module23["模块 2 & 3：因子化潜世界模型 + 非对称不确定性 MPPI 规划"]
        Sample["从信念分布采样 M 组对手意图\nz_opp^(1..M) ~ N(μ_opp, σ_opp²)"]
        Rollout["H 步耦合潜动力学推演 (TD-MPC2 架构)\nz_ego(h+1) = d_ego(z_ego, a_h, z_phys)\nz_opp_state(h+1) = d_opp(z_opp_state, z_ego, z_opp^(m))"]
        Score["非对称风险目标评分 J(a_0:H-1)\n物理不确定性 → 保守限速防撞\n对手意图不确定性 → 期望/CVaR 多分支卡位对冲"]
        Zp --> Rollout
        Zo --> Sample --> Rollout --> Score
    end

    Score --> Cmd["最优速度指令 a_t = (vx, vy, wz)\n+ 安全距离屏障 CBF (d > 0.55m)"]
```

#### 模块 1：双时间尺度解耦编码与“变点惊奇度”遗忘机制（Dual-Timescale Disentangled Encoders with Surprise Forgetting）
- **结构隔离 + 正交解耦**：
  - $z^{\text{phys}}_t = \mathcal{E}_{\text{phys}}(\tau^{\text{ego}}_{t-H_p:t})$ 仅读取自车指令-实际速度序列，通过自车一步速度残差预测与跨回合指数滑动平均（EMA）/PIA 混合回放进行**慢速稳健适应**。
  - $(\mu^{\text{opp}}_t, \log \sigma^{\text{opp}}_t) = \mathcal{E}_{\text{opp}}(\tau^{\text{game}}_{t-H_o:t})$ 采用因果 GRU/轻量 Transformer 读取局部遮挡交互序列；训练期参考 `Spatial OM (2610.18229)` 引入**事后辅助监督（Hindsight Auxiliary Head）**：预测对手当前真实锁定的目标区与未来 $K$ 步位移（仅训练期作为辅助 Loss，**测试期完全无需特权信息**！）。
- **应对“中途突然变招”的变点自适应门控（Change-Point Surprise Gate）**：
  - 当对手再次露头或改变机动方向，若实际观测偏离世界模型上一拍预测分布（马氏距离惊奇度 $S_t = \|\mathbf{o}_{\text{opp}, t} - \hat{\mathbf{o}}_{\text{opp}, t}\|_{\Sigma^{-1}}^2 > \eta$），门控系数 $\beta_t = \exp(-\kappa \max(0, S_t - \eta))$ 自动衰减 GRU 隐状态中的历史旧记忆，使对手意图信念在 **$0.3\text{--}0.5\text{ s}$ 内迅速切换到新战术模式**，而 $z^{\text{phys}}_t$ 丝毫不受干扰！

#### 模块 2：因子化耦合潜动力学模型（Factorized Coupled Latent Dynamics，基于 TD-MPC2 `2310.16828`）
- 将隐空间状态显式拆为 $z_h = [z^{\text{ego}}_h \;\|\; z^{\text{opp-state}}_h]$，前向推演 $h = 0, \dots, H-1$ 时：
  $$z^{\text{ego}}_{h+1} = d^{\text{ego}}_\theta\big(z^{\text{ego}}_h,\; \mathbf{a}_h,\; z^{\text{phys}}_t\big), \qquad z^{\text{opp-state}}_{h+1} = d^{\text{opp}}_\theta\big(z^{\text{opp-state}}_h,\; z^{\text{ego}}_h,\; \tilde{z}^{\text{opp}}\big)$$
  注意 $d^{\text{opp}}_\theta$ 显式把 $z^{\text{ego}}_h$ 作为输入——这意味着世界模型在脑海里推演时，**知道对手也会根据我方的走位做出反应**（例如我方封死左路，贪婪切换型对手会改走右路！），从而涌现出类似 `LILI (2011.06619)` 的**走位威慑与诱导卡位**能力！

#### 模块 3：非对称不确定性潜空间 MPPI 规划（Asymmetric Uncertainty-Aware Latent Planning）
- 对候选动作序列 $\mathbf{a}_{0:H-1}$，从当前对手策略分布 $\mathcal{N}(\mu^{\text{opp}}_t, \sigma^{\text{opp}}_t)$ 中采样 $M$ 个意图假设 $\{\tilde{z}^{\text{opp}}_{(m)}\}_{m=1}^M$ 并行推演（GPU 上 batch 矩阵乘仅需 $<5\text{ ms}$）：
  $$J(\mathbf{a}_{0:H-1}) = \underbrace{\frac{1}{M}\sum_{m=1}^M \left[\sum_{h=0}^{H-1} \gamma^h R_\theta(z^{(m)}_h, \mathbf{a}_h) + \gamma^H Q_\theta(z^{(m)}_H, \mathbf{a}_H)\right]}_{\text{多意图分支期望拦截收益（盲区自动中线卡位对冲！）}} - \underbrace{\lambda_{\text{phys}} \cdot U_{\text{phys}}(z^{\text{ego}}_{0:H}, z^{\text{phys}}_t)}_{\text{仅对物理动力学不确定性做保守防滑惩罚}}$$
- **直观物理效果**：当对手躲在中心掩体后、不知道去 $G_1$ 还是 $G_2$ 时（$\sigma^{\text{opp}}_t$ 大），$M$ 个采样分支一半冲 $G_1$、一半冲 $G_2$，最大化期望/CVaR 回报会**自动驱使防守车抢占能同时兼顾两侧咽喉的咽喉要道或探头消除盲区**；一旦对手露头真意图锁定（$\sigma^{\text{opp}}_t$ 骤降），所有分支坍缩为同一方向，防守车立刻全速精准截击！

---

## 3. 审稿人挑不出刺的实验方案设计（`27_sim` + 双真车 Arena）

### 3.1 场地几何与零碰撞规则（仿真与实车 1:1 复刻）
- **场地尺寸**：$5.0\text{ m} \times 7.0\text{ m}$（或根据你们实验室/训练场实际空地微调，四周围挡）。
- **掩体与双目标布局**：
  - 防守方半场底线左右两侧各标定一个圆形目标区 **$G_1, G_2$**（半径 $0.45\text{ m}$，间距约 $3.2\text{ m}$，迫使防守车若被假动作骗到一侧就绝对来不及救另一侧！）。
  - 场地中段布置 **3 个标准矩形掩体箱**（例如 $0.8\text{m}\times 0.6\text{m}$ 纸箱/木箱，高度 $>0.5\text{m}$ 以遮挡激光雷达视线），形成左、中、右三条带视野盲区的突防走廊。
- **胜负与绝对安全判定**：
  - **进攻胜利**：$T_{\max} = 20\text{ s}$ 内进攻车中心进入 $G_1$ 或 $G_2$。
  - **防守拦截成功**：两车中心距离 $d \le r_{\text{cap}} = 0.75\text{ m}$（且无掩体阻隔）。
  - **硬安全屏障（零碰撞保障）**：两车底层均运行独立于算法的距离斥力/CBF 刹停保护（$d \le r_{\text{safe}} = 0.55\text{ m}$ 或距障碍物 $\le 0.25\text{ m}$ 时底层直接切零速刹停）——**一学期跑几百局真车也绝不会撞坏一台车！**

### 3.2 结构化对手库设计（Opponent Zoo：区分“训练见过”与“测试未见过 OOD”）

这是审稿人判断你是不是“过拟合死记硬背”的核心标尺：

| 类别 | 对手代号 | 行为逻辑实现（在 `27_sim` 与真车 2 号车上运行同一套节点） | 考察能力 |
| :--- | :--- | :--- | :--- |
| **训练池 (In-Dist)** | `P1: Direct-Rusher` | 锁定距离较近的目标区全速导航突防 | 基础高速截击能力 |
| **训练池 (In-Dist)** | `P2: Shadow-Flanker` | 代价地图对防守车视线扇区加高惩罚，专走掩体阴影绕远端目标 | 局部遮挡下的盲区预判 |
| **训练池 (In-Dist)** | `P3: Reactive-Evader` | 实时检测防守车偏向，一旦防守车距目标更近立刻掉头换另一目标 | 闭环博弈耦合推演 |
| **训练池 (In-Dist)** | `P4: Self-Play PPO` | 与防守车对训收敛的强化学习进攻策略 | 高强度纳什均衡对抗基线 |
| **测试未见 (OOD-1)** | **`U1: Deceptive-Feint`（假动作诱骗）** | 先朝 $G_1$ 高速冲刺露头 $1.5\text{ s}$，刚进中心掩体盲区立即急刹横向切向 $G_2$ | **识破假动作 vs 被骗失位** |
| **测试未见 (OOD-2)** | **`U2: Triggered-Switcher`（中途变招）** | 前 $8\text{ s}$ 执行保守绕障试探，触发时间/距离阈值瞬间切换全速强冲模式 | **变点门控 $\beta_t$ 的秒级适应延迟** |
| **测试未见 (OOD-3)** | **`U3: BT-Tactical`（行为树复合策略）** | 直接复用/裁剪你们 `nus2026_bt` 的多分支战术行为树（完全未参与训练） | 对复杂手工工程策略的零样本泛化 |
| **真车王牌演示 (OOD-4)** | **`U4: Human-RC`（人类飞手遥控进攻车！）** | 找实验室同学拿遥控器亲自开 2 号车做假动作突防，挑战你的全自主 1 号防守车 | **顶会 Video 最强名场面（人类博弈实测）** |

### 3.3 物理动力学失配压力测试（验证 $z^{\text{phys}}_t$ 解耦价值）
不需要破坏硬件，用两个极干净、完全可量化的物理扰动即可在仿真和真车同时测：
1. **底盘功率/加速度非对称限幅突变**：直接利用你下位机和 `27_sim` 现成的裁判功率/最大加速度限制接口，测试期将防守车功率上限从 $80\text{ W}$ 降至 $45\text{ W}$（刹停与加速距离显著变长——如果不适应物理潜变量 $z^{\text{phys}}_t$，按原物理模型推演卡位必因刹不住或加速慢半拍而漏人！）。
2. **地面摩擦失配**：仿真摩擦系数 $\mu \in [0.35, 1.0]$ 偏移；真车在普通实验室地面 vs 铺设光滑 PVC/灰尘地面（或打滑轮组）对比。

### 3.4 对比基线（Baselines）、消融实验（Ablations）与核心指标

- **5 个标准对比基线**（代码量可控，大半与主框架共享骨干）：
  1. `Geometric / Reactive MPC`：传统几何截击规划（假设对手匀速直线或朝最近目标运动，无学习世界模型）。
  2. `Self-Play PPO (LSTM/GRU)`：端到端无模型循环自博弈强化学习（对标 `AgilePE 2608.14135` 范式）。
  3. `Vanilla TD-MPC2`（`2310.16828`）：仿真域随机化预训练的单一潜世界模型，无显式解耦。
  4. `Vanilla PIA`（`2610.26757`）：单一潜世界模型 + 在线混合回放适应 + 统一不确定性惩罚（直接用实验证明 PIA 原文 Sec. VIII 所说的“遇到对手会混淆失配”！）。
  5. `TD-MPC2 + Hard Classifier (CBO)`（`2610.04937`）：不采样信念分布，直接用分类器硬选最高概率对手模式（验证闭环震荡问题）。
- **3 个关键消融实验**：
  - `w/o Factorized Split`（合并 $z^{\text{phys}}$ 与 $z^{\text{opp}}$）
  - `w/o Surprise Forgetting Gate`（去掉变点门控 $\beta_t$，看对抗 `U2 中途变招` 时的适应延迟退化多少秒）
  - `w/o Multi-Belief Rollout`（规划时只取均值 $\mu^{\text{opp}}_t$ 不采样方差 $\sigma^{\text{opp}}_t$，看遮挡盲区是否被 `U1 假动作` 骗空）
- **5 项核心定量指标**：
  1. **拦截成功率（Interception Success Rate, %）**（分 In-Dist、OOD 假动作、物理失配三组汇报 Cross-Play 矩阵）
  2. **变招适应延迟（Adaptation Latency $\tau_{\text{adapt}}$, s）**：对手在 $t_{\text{switch}}$ 变招后，策略信念交叉熵/预测误差收敛回稳态所需的秒数
  3. **动力学-对手解耦纯净度（Disentanglement Linear Probe / Mutual Info）**：改变地面摩擦/功率时 $z^{\text{opp}}$ 保持不变，对手变招时 $z^{\text{phys}}$ 保持不变的可视化曲线（审稿人最爱的理论验证图！）
  4. **安全违规率（Collision Rate, %）** 与 **Orin NX 单步规划耗时（Inference Time, ms，目标 $<10\text{ ms}$ @ 20 Hz）**

---

## 4. 一学期最小可行论文路线图（MVP Execution Milestones）

| 阶段 | 周期估算 | 核心交付物 | 风险控制 |
| :--- | :--- | :--- | :--- |
| **M1：仿真环境与对手库搭建** | 第 1–3 周 | 在 `27_sim` 中搭好 $5\times 7\text{ m}$ 三掩体双目标场地 + LOS 射线遮挡观测接口 + `P1-P4` & `U1-U3` 对手库 | 纯 Python/MuJoCo 改造，直接复用你现有 `mjsim/env.py`，零硬件阻塞 |
| **M2：算法训练与仿真消融大表** | 第 4–8 周 | 基于官方开源 `TD-MPC2` PyTorch 代码改写双分支解耦编码器与多信念 MPPI；跑出完整仿真 Cross-Play 胜率表与解耦曲线 | 观测是低维向量（36 维 LiDAR + 状态），单张 RTX 4090 几小时即可训完一轮，试错极快！ |
| **M3：双真车闭环部署与人类挑战赛** | 第 9–12 周 | 1 号车（舵轮或全向）跑 Orin NX TensorRT/PyTorch 20Hz 潜世界模型防守，2 号车跑 `U1/U2/U3` 及**人类飞手遥控进攻**，录制 40~60 局定量统计与一镜到底俯拍对比视频 | 虚拟拦截半径 $0.75\text{ m}$ + 底层 $0.55\text{ m}$ 刹停保护，双车零碰撞损耗 |
| **M4：论文撰写与投稿** | 第 13–15 周 | 完成 8 页 IEEE RA-L / ICRA（或 CoRL）标准论文与补充视频 | 图表结构清晰：架构图 + 仿真大表 + 变招潜空间演化时序图 + 真车俯拍轨迹对比图 |
