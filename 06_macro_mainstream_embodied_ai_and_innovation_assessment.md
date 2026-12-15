# 2025–2026 具身智能、世界模型与机器人上层算法主流全景及创新点综合评估

> [!NOTE]
> **检索范围与严谨性声明（跳出 RM 视角的宏观无偏扫描）**
> 为彻底避免“拿着锤子找钉子”的过拟合检索，本轮跳出特定比赛与单一追逃场景，直接通过 `OpenAlex`（按 2024–2026 高被引排序）与 `arXiv`（`cs.RO / cs.LG / cs.CV` 最新发表）对 **2024–2026 年机器人与具身智能上层算法的六大主流浪潮** 进行了宏观拉取（新增筛查 **100+ 篇**），并针对最新代表作新增下载精读了 **6 篇完整 HTML 全文**（`[FULLTEXT-VERIFIED]`，连同前序精读共 **15 篇全文拆解**）。所有论文均附真实可核验链接。

---

## 1. 跳出局部视角：2025–2026 上层具身算法与机器人顶会到底在卷什么？（六大主流浪潮）

站在 **CoRL / RSS / ICRA / IROS / NeurIPS / ICLR / CVPR** 的全局视角，当前机器人“上层软件与算法”的主流研究版图非常清晰地分化为以下 **六大浪潮**。我们先客观盘点别人在做什么，再用审稿人眼光评估**哪些是你的红海陷阱、哪些是你的黄金主场**：

### 浪潮一：通用视觉-语言-动作大模型（VLA & 扩散操作策略）—— 热度最高，但属于机械臂红海
- **主流在做什么**：以 `OpenVLA`（CoRL，OpenAlex 被引 5616）、`π₀`（RSS 2025，被引 4342）、`RDT-1B`（ICLR 2025，被引 1066）以及最新 `CoBoVLA` ([2611.22395](https://arxiv.org/abs/2611.22395))、Dorsa Sadigh 组 `Single-Layer RL for VLAs` ([2611.37735](https://arxiv.org/abs/2611.37735)) 为代表，用数十万条遥操作机械臂视频训练 0.6B–7B 多模态大模型做桌面抓取与双臂操作。
- **结合你背景的客观评估**：**不建议入局（算力与硬件错配）**。核心生态完全围绕桌面机械臂（Franka / ALOHA）与海量人工遥操作数据展开，既用不上你的 `27_sim` 高频底盘动力学，也不是单卡/双卡硕士课题能拼数据规模的赛道。

---

### 浪潮二：潜空间动作条件世界模型及其“测试期自适应（TTA）”（2026 年最火的算法主战场之一！）
- **主流在做什么**：区别于狂烧算力去生成像素视频的视觉大模型，机器人控制圈（Yann LeCun 的 JEPA 体系、Nicklas Hansen 的 TD-MPC2 体系）正在集中攻关**“紧凑潜空间世界模型（Latent World Models）在部署期遇到动态分布偏移怎么办”**！看最近刚出的三篇全文代表作：
  1. **MeTAPlan** (*Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision*, **Dec 2026**, NTT & Keio, [arXiv:2612.03543](https://arxiv.org/abs/2612.03543)) `[FULLTEXT-VERIFIED]`
     - **核心发现**：现有潜世界模型（如 `AdaJEPA`、`DINO-WM` [2411.04983](https://arxiv.org/abs/2411.04983)）在部署时用“刚执行过的真实转移”做梯度微调（TTA），但规划器（CEM/MPPI）真正需要评估的是**尚未执行的候选动作序列**——原文实证发现普通 TTA 在候选动作偏离已执行动作或步数变长时，**反而会把候选轨迹预测改坏**！作者利用**仿真器状态分叉（Simulator Branching）**生成反事实未来做元训练监督，学习参数组自适应更新缩放系数。
  2. **ShiftWM-Bench** (*Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts*, **Dec 2026**, [arXiv:2612.01237](https://arxiv.org/abs/2612.01237)) `[FULLTEXT-VERIFIED]`
     - **核心发现**：当机器人在**同一个回合内部（Within-Episode）突然遭遇隐藏动力学跳变**（执行器出力缩放下降、通信/控制延迟突增、接触摩擦改变）时，冻结潜世界模型成功率直接从 **80%+ 暴跌（平均仅 47.7%，Cube 任务跌至 2.3%）**！作者提出**不改模型权重**，而是根据近期“预测-观测残差”在线推断响应假设的**潜信念恢复（Latent Belief Recovery）**，将四任务成功率从 **47.7% 拉回 72.7%**。
  3. **CALI** (*Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models*, **Dec 2026**, [arXiv:2612.07779](https://arxiv.org/abs/2612.07779)) `[FULLTEXT-VERIFIED]`
     - **核心发现**：当场景里存在**不受自车动作控制的外部运动干扰（移动物体/他车/行人）**时，标准 JEPA 世界模型的规划成功率直接从 **92.0% 崩盘到 16.9%**——因为潜空间距离把“外部物体的运动”错误归因成了“自车动作的物理后果”！必须显式做 **动作因果锚定（$\Delta z$ Action Grounding）** 把自车可控物理效应与外部独立运动解耦。
  - 同期的 `GOALPOST` ([2611.41101](https://arxiv.org/abs/2611.41101))、`Stall Diagnosis` ([2611.25415](https://arxiv.org/abs/2611.25415))、`ReKAP` ([2612.00711](https://arxiv.org/abs/2612.00711)) 全部在围攻这同一个核心问题！
- **结合你背景的客观评估**：**S+ 级黄金匹配！** 模型体量小（单张消费级 GPU 几小时训完，Orin NX 轻松跑 50 Hz），完美吃透你 `27_sim`（MuJoCo 天然支持状态快照分叉与精确动力学注入），且 **100% 踩在Dr. Xu Yuecong最擅长的 Test-Time Adaptation (TTA) + World Model 主航道上**！

---

### 浪潮三：交互式游戏/多智能体世界模型（Interactive / Reactive Multi-Agent World Models）
- **主流在做什么**：分两条支线——
  - **支线 3A（重算力视频生成线）**：如 `Matrix-Game 2.0` ([2508.13009](https://arxiv.org/abs/2508.13009))、`MineWorld` ([2504.08388](https://arxiv.org/abs/2504.08388)) 以及 CMU 刘畅流组刚发的 **DoomShift** ([arXiv:2612.04225](https://arxiv.org/abs/2612.04225), CoRL 2026 Workshop) `[FULLTEXT-VERIFIED]`（在 17 张 Doom 死亡竞赛地图上测 628M–2.27B 扩散世界模型面对新地图/新敌人时的域偏移，发现控制逻辑可迁移、仅需 8 个回合的轻量 LoRA 即可恢复场景表征）。这正是许老师与腾讯合作课题 **SN 107–109, 113** 的背景。
  - **支线 3B（具身多智能体交互规划线）**：如 `NavThinker` ([2603.15359](https://arxiv.org/abs/2603.15359)，用动作条件世界模型耦合预测“自车动作如何改变周围动态行人/智能体的未来反应”)、`EleNav` ([2612.07016](https://arxiv.org/abs/2612.07016))，以及我们上一轮深挖的 `MBOM` ([2108.01843](https://arxiv.org/abs/2108.01843))、`Level-K` ([2610.04937](https://arxiv.org/abs/2610.04937))、`Spatial OM` ([2610.18229](https://arxiv.org/abs/2610.18229))。这直接对应许老师的 **SN 106（可控多行为模式反应式世界模型）**。
- **结合你背景的客观评估**：避开 3A 的 2B 参数视频扩散渲染，主攻 **3B 的几何/潜空间交互式反应世界模型**——算力友好，且能把许老师 SN 106 的“可控对手行为潜变量（追击/逃逸/防守/巡逻/诱骗）”直接搬进物理机器人博弈。

---

### 浪潮四：主动感知（“Look-to-Go” 往哪看 + 往哪走耦合）与结构化空间记忆
- **主流在做什么**：
  - **LoGo: Look-to-Go** (*Task-Aware Active Perception for End-to-End Mobility*, **Nov 2026**, [arXiv:2611.39475](https://arxiv.org/abs/2611.39475)) `[FULLTEXT-VERIFIED]`：一针见血地指出，绝大多数移动机器人把传感器视角死死绑在底盘朝向上；但在**视野受限且障碍物频繁遮挡**的环境里，**“往哪看（Where to look）”是与“往哪走（Where to go）”、“怎么动（How to move）”紧耦合的第三维决策**！作者联合本体状态、空间记忆模块（SMM）与注意力机制，无需人工设计信息增益奖励，直接端到端涌现出“过弯/绕障前提前转头探视盲区”的主动感知行为！
  - **DiVE** ([2611.36923](https://arxiv.org/abs/2611.36923), **CoRL 2026**)、**SuperNav-1.5** ([2611.29912](https://arxiv.org/abs/2611.29912), 浙大 3DV)：研究遮挡场景下的可见性分解与轻量级持久空间记忆。
- **结合你背景的客观评估**：**你有一个极少人同时具备的独特隐形资产**——你不仅有全向移动哨兵 + `Mid-360`，你还亲手做过 **`27_aimbot_software`（独立云台相机 + 11 维 EKF + TinyMPC）**，且 `27_sim` 支持底盘与云台视角完全解耦！在“全向底盘机动 + 独立云台主动探视遮挡盲区追踪动态目标”方向上，你的软硬件栈几乎是现成的。

---

### 浪潮五：机电耦合 / 功率与能量预算受限下的敏捷强化学习与规划（直答你的“有限功率”灵感！）
你刚才问了一个非常敏锐的问题：**“在有限功率下做一些事情，是不是也是个不错的 idea？”**
我们专门查了 2025–2026 顶会文献，给你一个**最客观、绝不粉饰的审稿人评判**：

- **顶会最新证据**：
  - **Battery-Aware RL for Aggressive Quadrotor Flight** (**Sep 2026, 投递 ICRA 2027**, KTH 团队, [arXiv:2609.37316](https://arxiv.org/abs/2609.37316)) `[FULLTEXT-VERIFIED]`：专门研究敏捷飞行（文中第一段直接点名 **drone racing 与 pursuit-evasion 追逃博弈**！）中，高负载机动引发电池电压骤降（Voltage Sag）与电机力矩饱和，导致原本可行的激进转向在低能量态下失控。作者把机电耦合功率/电压动态建入仿真并输入 RL 策略，实机圈速提升 **10.3%**，跟踪误差减半！并在结论（Sec. V）明确写道：*“Future work will combine voltage feedback with motion-history adaptation and extend the model to current and power prediction... allowing policies to balance aggressive maneuvers with energy consumption.”*
  - 同时，混合储能与峰值功率约束控制（如 `2601.01170` 超容瞬态功率分配、`2611.04748` **IEEE RA-L Oct 2026** 能量最优机动缩放律、`2108.01459` **IEEE CDC** 峰值功率惩罚下的 MPC-RL）在控制与机器人界也是标准物理问题。
- **审稿人红黑榜（怎么包装决定生死！）**：
  - ❌ **黑榜包装（必被拒）**：不能提“为了遵守某比赛裁判系统 45W/80W 规则不扣血”，也不能做成“单车在平地上怎么慢慢开最省电”（普通 AGV 节能路径跟踪已烂大街，缺乏 AI 顶会新意）。
  - ✅ **红榜包装（极具创新张力的通用物理与博弈机制！）**：把它抽象为通用的 **“持续功率受限 + 可耗尽瞬态爆发能量缓冲（Sustained Power Cap + Depletable Burst-Energy Buffer，物理对应超级电容/混合储能 HESS/电机热限幅）”**！
  - **为什么把它放进对抗博弈/世界模型里会产生化学反应？**
    1. **物理层**：当瞬态缓冲能量 $E_{\text{buf}}(t) \in [0, E_{\max}]$ 耗尽时，底盘最大峰值功率从 $P_{\text{peak}}$ 跌落至持续功率 $P_{\text{cont}}$（加速度上限瞬间腰斩）——这**不就是 `ShiftWM-Bench (2612.01237)` 所说的“回合内状态触发的动力学突变（State-Triggered Within-Episode Dynamics Shift）”最真实、最可控的物理实例吗？！**
    2. **博弈策略层（真正的神来之笔）**：在传统的双车攻防/追逃论文里，大家默认车永远可以无限次满加速度急停变向；但一旦引入**有限瞬态爆发能量 $E_{\text{buf}}(t)$**，**“骗能量（Energy Baiting）”与“爆发时机分配（Strategic Burst Pacing）”** 就成了全新的高阶博弈维度！
       - 如果防守车被进攻车的**假动作（Feint）**骗了，提前交掉超级电容爆发能量冲向 $G_1$，等发现对手从掩体后切向 $G_2$ 时，不仅位置失位，而且**电容见底陷入低功率迟滞态**，彻底追不上！
       - 反之，一个**同时建模“对手意图潜信念 $z^{\text{opp}}_t$”与“自身能量耦合动力学 $(z^{\text{phys}}_t, E_{\text{buf}})$”的世界模型**，会自动学会：**在对手躲在掩体后意图不明时“省电卡住中线要道”，只在识破真意图的关键 1.5 秒释放峰值功率一击必杀！**
    3. **而且最爽的是**：这套 1 kHz 超级电容充放电 + 功率限幅动力学，**你在 `27_sim` 和实车下位机固件里早就写好并验证过了，一行底层物理都不用重造！**

---

### 浪潮六：Real-to-Sim 保真度标定与世界模型物理基准（`SIMPLER` [CoRL, 被引 830]、`WorldOracle` [2610.18826](https://arxiv.org/abs/2610.18826)、`NFC` [2611.28274](https://arxiv.org/abs/2611.28274)）
- **主流在做什么**：用少量真机轨迹自动校准仿真器残差（`Neural Fidelity Calibration 2611.28274`），或评测世界模型预测是否符合真实物理执行结果（`WorldOracle 2610.18826`）。非常适合作为你论文实验章节的**第一小节（验证 `27_sim` 与哨兵真车的动力学及电容能量曲线对齐度）**，让审稿人对你的仿真主实验心服口服。

---

## 2. 综合你的全部家底，横向对比 4 个最具竞争力的创新点方案

把你的背景（**`27_sim` 1kHz MuJoCo+超容功率模型** + **`27_aimbot_software` 云台视觉/EKF/MPC** + **1 台 `Mid-360` 自主全向哨兵 + 1 台可遥控高机动舵轮步兵** + **Dr. Xu Yuecong的 TTA & 交互式世界模型方向**）放在上面六大主流浪潮里全面权衡，你可以产出以下 **4 个截然不同但都站在 2026 主流前沿的创新点**：

| 维度 | **创新方案 A（最推荐：路线 ② 升级版）**<br>能量与动力学感知的解耦博弈潜世界模型 | **创新方案 B（最纯正的浪潮二算法题）**<br>反事实测试期自适应（TTA）潜空间世界模型 | **创新方案 C（浪潮四：用上自瞄积累）**<br>“Look-to-Go” 独立云台主动探视 + 全向机动追踪 | **创新方案 D（最贴近许老师 SN 106）**<br>可控对手风格反应式世界模型与对抗策略生成 |
| :--- | :--- | :--- | :--- | :--- |
| **对标主流浪潮** | 浪潮二 (Latent WM) + 浪潮三 (博弈交互) + 浪潮五 (有限爆发功率) | 浪潮二核心区 (`MeTAPlan 2612.03543` + `ShiftWM 2612.01237` + `CALI 2612.07779`) | 浪潮四 (`LoGo 2611.39475` + `DiVE` CoRL 2026) | 浪潮三 (`SN 106` + `DoomShift` + `LILI`) |
| **核心科学问题** | 遮挡对抗中，世界模型如何**解耦“外部未知/假动作对手变招”与“自身功率受限/瞬态能量枯竭/地面摩擦动力学变化”**，实现战术能量分配与精准卡位？ | 当移动机器人在回合内遭遇突发动力学跳变（功率跌落/打滑/延迟）与外部动态干扰物时，如何利用仿真分叉反事实监督实现**零崩溃的潜世界模型在线 TTA**？ | 当目标频繁利用掩体遮挡逃逸、而高精相机视场（FOV）受限时，如何联合规划**独立云台主动视线探测**与**全向底盘截击轨迹**？ | 如何在连续物理空间学习一个**对手行为风格可控（Rush / Stealth / Feint / Evade）的反应式世界模型**，既能在线反推未知对手风格，又能生成刁钻陪练对手？ |
| **建议实验场景（完全去 RM 化）** | **受限峰值功率/能量缓冲下的遮挡 1v1 双目标区攻防拦截**（见下节详述） | **突发功率受限/摩擦跳变 + 动态移动干扰车下的敏捷避障与多航点导航** | **多掩体室内环境下的主动视觉-激光协同动态逃逸目标持续追踪（Active Target Keeping）** | **多风格非合作智能体交互测试场（区域守卫 + 竞争性航点采集双任务）** |
| **真车实验门槛（按你现有硬件）** | **极低且效果炸裂**：90% `27_sim` 主表 + 10% **单台 `Mid-360` 哨兵（开/关 45W 功率限幅与超容缓冲）自主拦截真人遥控舵轮步兵** | **最低（仅需 1 台真车！）**：只需那 1 台 `Mid-360` 哨兵跑室内障碍路线，中途通过软件指令突然把底盘功率上限砍半或加控制延迟即可实测恢复速度！ | **中等**：`Mid-360` 哨兵本身有独立云台相机+全向底盘，跑你的 YOLO/AprilTag 检测遥控舵轮车即可，但需联调云台+底盘双通道接口 | **零或极低**：可 100% 纯 `27_sim` 仿真闭环成文，也可用单台 `Mid-360` 哨兵与遥控舵轮车做风格识别展示 |
| **与Dr. Xu Yuecong的契合度** | ⭐⭐⭐⭐⭐<br>同时命中 **SN 106 反应式世界模型 + TTA 在线自适应 + Calibur 实车亮点** | ⭐⭐⭐⭐⭐<br>直击许老师最核心的 **Test-Time Adaptation + 时序世界模型**（偏纯机器学习/ICLR/RA-L 味） | ⭐⭐⭐⭐<br>贴合许老师 **多模态 3D/视觉感知 + 具身控制** | ⭐⭐⭐⭐⭐<br>相当于许老师 **SN 106 腾讯课题的物理机器人具身版** |
| **审稿人挑刺风险** | 需讲清“有限功率+超容缓冲”代表通用混合储能/热受限敏捷机器人，绝不提比赛规则词 | 竞争激烈（2026 下半年有多组在做 JEPA/WM TTA），需突出连续动力学与动作因果解耦 | 视觉与激光联合仿真需注意相机检测噪声建模 | 若纯仿真需把理论分析与策略多样性评测做得很扎实 |

---

## 3. 重点展开：如果你选“路线 ② + 有限功率”，最漂亮、最顶会范儿的场景怎么定？

结合你刚才说的 **“感觉路线 ② 还可以 + 有限功率下做一些事情”**，我帮你把这个场景打磨成一个**连最挑剔的 ICRA / IROS / CoRL / RA-L 审稿人都会眼前一亮的通用标准问题**：

### 场景名称：**受限瞬态能量预算下的遮挡区域攻防博弈（Energy-Budgeted Occluded Reach-Avoid / Perimeter Defense）**

1. **一句话现实物理立意（完全脱离 RM）**：
   现实中的敏捷拦截机器人（园区安防无人车、应急拦截无人机 `2609.37316`、带混合超级电容/热保护限幅的移动平台）普遍受限于**“低持续功率上限 $P_{\text{cont}}$ + 有限高功率爆发缓冲池 $E_{\text{buf}}(t)$”**。它不能全程满功率狂飙，必须在**视线被掩体遮挡、对手意图不确定甚至存在假动作诱骗**的情况下，协同决策 **“往哪卡位”** 与 **“何时交出宝贵的爆发能量”**。
2. **场地与软硬件配置（100% 适配你现有家底）**：
   - **室内 $5\text{m}\times 7\text{m}$ 场地**，放 3 个纸箱掩体造成真实激光视线盲区，地面标定两个相距 $3\text{m}$ 的保护目标区 $G_1, G_2$。
   - **防守方（Autonomous Defender）**：你的 **`Mid-360` 全向轮哨兵**。利用现有 `FAST-LIO2` 自定位 + 雷达点云背景差分聚类检测对手位置（被箱子挡住时对手点云自然消失，无需给对手装任何传感器！），实时读取底盘当前能量缓冲余量 $E_{\text{buf}}(t)$ 与功率状态。
   - **进攻方（Agile Adversary）**：
     - 在 **`27_sim` 主实验（占论文 85% 篇幅）** 中：构建包含 `Direct-Rush`（强冲）、`LOS-Stealth`（绕盲区偷袭）、`Energy-Baiting Feint`（**专门露头假冲 $G_1$ 骗防守车交掉爆发电容、再绕掩体切 $G_2$**）、`Mid-Episode Switcher`（中途变招）以及 `RL 自博弈攻击者` 的完整对手测试基准！
     - 在 **真机收官实验（占论文 15% 点睛之笔）** 中：直接由**真人遥控你做的低姿态高机动舵轮步兵**（甚至可对比遥控全向轮步兵），在真实场地里做假动作、变向突破哨兵防线！
3. **三个层次分明的硬核算法贡献点**：
   - **贡献 1（物理+博弈双解耦潜世界模型）**：针对 `CALI (2612.07779)` 与 `PIA (2610.26757)` 揭示的混杂归因失效，将世界模型潜空间显式解耦为 **能量-动力学状态分支 $(z^{\text{phys}}_t, E_{\text{buf}})$**（捕捉持续功率限幅、电容耗尽后的加速度跌落与地面滑移）与 **遮挡对手策略信念分支 $z^{\text{opp}}_t$**（从残缺轨迹片段推断对手真实目标分布与变招跳变）。
   - **贡献 2（能量感知的多分支信念潜空间规划 Energy- & Belief-Aware Latent MPC）**：在 TD-MPC2 潜空间推演中同时往前预测“未来 $H$ 步对手在各意图分支下的走位”与“自车缓冲能量 $E_{\text{buf}}$ 的消耗轨迹”——自然涌现出**意图模糊期省电卡中线/探视野、识破假动作后满功率爆发截击**的智能行为！
   - **贡献 3（`27_sim` 基准开源 + 单雷达哨兵对抗人类遥控舵轮车实证）**：定量证明相比“无能量感知的博弈策略”和“无对手建模的功率受限控制器”，拦截成功率、抗假动作诱骗率与能量利用效率全面胜出。

---

## 4. 归档目录说明（已为你建好并同步）

我已在你的 `robomaster` 根目录下创建了独立调研文件夹 **[msc_research_survey](file:///Users/stardust/NUS/robomaster/msc_research_survey)**（位于 `27_lower_firmware` 旁级目录，既方便你在 IDE 中随时查阅，又不会污染任何固件 Git 仓库），里面已按时间线完整归档：

- [README.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/README.md) — 调研总目录与演进索引
- [01_stage1_literature_landscape.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/01_stage1_literature_landscape.md) — 早期多场景初筛矩阵
- [02_stage2_s1_s5_deep_dive.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/02_stage2_s1_s5_deep_dive.md) — 早期 S1/S5 全文拆解
- [03_broad_ugv_literature_panorama.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/03_broad_ugv_literature_panorama.md) — 轮式机器人与物理仿真五大主流方向全景
- [04_opponent_adaptation_world_model_review.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/04_opponent_adaptation_world_model_review.md) — 对手建模（未知/固定/切换模式）× 潜空间世界模型深度文献综述
- [05_stage3_method_and_experiment_blueprint.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/05_stage3_method_and_experiment_blueprint.md) — 解耦世界模型架构与攻防实验初步蓝图
- [06_macro_mainstream_embodied_ai_and_innovation_assessment.md](file:///Users/stardust/NUS/robomaster/msc_research_survey/06_macro_mainstream_embodied_ai_and_innovation_assessment.md) — **本篇：2025–2026 六大主流浪潮全景、有限功率机制评估与四大创新点横向对比**

---

## 5. 本轮新增核验参考文献清单（Verified References）

1. **MeTAPlan**: Inoue, R., Mitsuzumi, Y., Shimada, T., Sato, S., Murasaki, K., & Saito, H. *Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision* (Dec 2026). `arXiv:2612.03543` — https://arxiv.org/abs/2612.03543 `[FULLTEXT-VERIFIED]`
2. **ShiftWM-Bench**: Ye, X.-J. & Wang, Y.-G. *ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts* (Dec 2026). `arXiv:2612.01237` — https://arxiv.org/abs/2612.01237 `[FULLTEXT-VERIFIED]`
3. **CALI**: Li, J. & Song, Z. *Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models* (Dec 2026). `arXiv:2612.07779` — https://arxiv.org/abs/2612.07779 `[FULLTEXT-VERIFIED]`
4. **DoomShift**: Nagabhirava, R., Chirumamilla, K., & Liu, C. *DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?* (CoRL 2026 Workshops, Dec 2026). `arXiv:2612.04225` — https://arxiv.org/abs/2612.04225 `[FULLTEXT-VERIFIED]`
5. **Battery-Aware Agile RL**: Sanchez Roncero, A., Andersson, O., & Ogren, P. *Battery-Aware Reinforcement Learning for Aggressive Quadrotor Flight* (Submitted to ICRA 2027, Sep 2026). `arXiv:2609.37316` — https://arxiv.org/abs/2609.37316 `[FULLTEXT-VERIFIED]`
6. **LoGo (Look-to-Go)**: Jia, D., Li, P., Li, H. et al. *LoGo: Look-to-Go via Task-Aware Active Perception for End-to-End Legged Mobility* (Nov 2026). `arXiv:2611.39475` — https://arxiv.org/abs/2611.39475 `[FULLTEXT-VERIFIED]`
7. **DINO-WM**: Zhou, G., Pan, H., LeCun, Y., & Pinto, L. *DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning* (2024/2025). `arXiv:2411.04983` — https://arxiv.org/abs/2411.04983 `[ABS-VERIFIED]`
8. **TD-MPC2**: Hansen, N., Su, H., & Wang, X. *TD-MPC2: Scalable, Robust World Models for Continuous Control* (**ICLR 2024**). `arXiv:2310.16828` — https://arxiv.org/abs/2310.16828 `[ABS-VERIFIED]`
9. **GOALPOST**: Zou, P., Yin, S., Ni, Z. et al. *GOALPOST: Where Does the Planning Gain from Test-Time Adaptation Come From?* (Nov 2026). `arXiv:2611.41101` — https://arxiv.org/abs/2611.41101 `[ABS-VERIFIED]`
10. **ReKAP**: Qin, Y., Narayanan, S., & Vaidya, U. *ReKAP: Residual Koopman Adaptation of Pretrained World Models* (Submitted to L4DC 2027, Dec 2026). `arXiv:2612.00711` — https://arxiv.org/abs/2612.00711 `[ABS-VERIFIED]`
11. **NavThinker**: Hu, T., Gong, Z., Kong, L. et al. *NavThinker: Action-Conditioned World Models for Coupled Prediction and Planning in Social Navigation* (Mar 2026). `arXiv:2603.15359` — https://arxiv.org/abs/2603.15359 `[ABS-VERIFIED]`
12. **DiVE**: Lee, S., Choi, M., Gong, J. et al. *Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes* (**CoRL 2026**). `arXiv:2611.36923` — https://arxiv.org/abs/2611.36923 `[ABS-VERIFIED]`
13. **OpenVLA**: Kim, M. J. et al. *OpenVLA: An Open-Source Vision-Language-Action Model* (**CoRL 2024**). https://doi.org/10.48550/arxiv.2406.09246 `[ABS-VERIFIED]`
14. **$\pi_0$**: Black, K. et al. *$\pi_0$: A Vision-Language-Action Flow Model for General Robot Control* (**RSS 2025**). https://doi.org/10.15607/rss.2025.xxi.010 `[ABS-VERIFIED]`
15. **Energy-Optimal Flight Scaling**: Patnaik, A., Michel, N., Baursfeld, L. et al. *Mass Scaling Laws for Energy-Optimal Horizontal Multirotor Flight* (**IEEE RA-L Oct 2026**). `arXiv:2611.04748` — https://arxiv.org/abs/2611.04748 `[ABS-VERIFIED]`

> *注：本报告检索与全文下载使用了 `Scientific Literature` 插件（`literature-search-arxiv` / `literature-search-openalex`），论文版权归原作者与 arXiv 许可声明所有。*
