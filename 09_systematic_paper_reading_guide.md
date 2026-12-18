# 系统化论文阅读指南：场景定方向 → 平台对照 → 方法深挖（v2，对齐 v4 汇报）

> [!NOTE]
> **适用范围与本次更新说明（2026-12-18）**
> - **研究者**：张方宇（NUS MSc CEG） | **导师**：`Dr. Xu Yuecong`（NUS ECE）
> - **对齐对象**：与 [MSc_Research_Proposal_DrXu_v4.pptx](./MSc_Research_Proposal_DrXu_v4.pptx) 完全同步——取消旧版“一主两备 + 方法论优先”的排序，改为 **A / B / C / D 四个平行方向 + 场景优先**（先看“在什么真实场景、用什么车、做什么任务”，定下方向后再啃公式与 Loss）。
> - **关键勘误（修正旧版问题）**：
>   1. `PIA`（`2610.26757`）的真机平台为**全尺寸无人赛车**（旧版误写为 F1TENTH）。
>   2. `27_nav_software` 实际定位主链路为 **`Point-LIO`**（非 `FAST-LIO2`），且自带 **Gazebo Harmonic + `ros2_livox_simulation` + `Nav2`**。
>   3. 按仓库现状区分了 **4 个方向的真实平台分工**（A/D 强复用 `27_sim`，B/C 应走 `27_nav_software` Gazebo 或开源 3D 基准，不再把所有方向都硬塞给 `27_sim`）。
> - **新增专题**：在 **方向 A** 下新增 **4WID-4WIS 舵轮与轮胎摩擦极限 / 打滑** 专题（5 篇），直接服务舵轮打滑 + 功率约束的选题评估。
> - **方法论隔离**：旧版中在 **2D / 玩具基准** 上验证的纯方法论文（`MeTAPlan`、`OpTTA`、`ShiftWM-Bench`、`CALI`、`ReKAP` 等）已统一移至 **第四部分（Stage 2 工具箱）**，**定方向前不用急着看**。
> - **清单规模**：**Stage 1 场景与任务篇 24 篇**（含 `v4` 第 9 页全部 19 篇 + 新增 5 篇舵轮/摩擦极限专题） + **Stage 2 方法论与底座延后清单 14 篇 + 1 篇综述**。
> - **核验标签**：`[FULLTEXT-VERIFIED]` = 已核验全文；`[ABS-VERIFIED]` = 经 `literature-search-arxiv` API 核验摘要与元数据。每篇提供 `abs` 与 `html` 链接（若个别较早或特殊源码论文暂无 HTML 页面，直接点 `abs` 查看 PDF）。

---

## 一、 阅读总地图：分两阶段，不要被方法论拖住

| 阶段 | 当前目标 | 单篇耗时 | 怎么读 | 产出 |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1（现在）**<br>场景与方向筛选 | 看清“宏观大场景 → 核心痛点 → 微缩实验” | **10–15 分钟** | 只看 **Abstract + Intro + Fig. 1 + Experiment Setup（什么车/场地）+ Limitations**；**直接跳过公式与消融表** | 选出最想做的 1–2 个方向；挑好 `v4` 第 5–8 页的**场景/任务示意图** |
| **Stage 2（定方向后）**<br>方法与基线深挖 | 拆解模型架构、Loss、规划/TTA 与评测指标 | **1.5–2 小时** | 精读目标方向带 `★` 的论文 + 第四部分“方法论工具箱” | 确定 Baseline、复现代码与创新点公式 |

### 四个平行方向与平台契合度速览

| 方向 | `v4` 页码 | 平台契合度 | 实际主力平台 | Stage 1 优先必翻（`★`） | 其余选读 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **A. 单车控制与摩擦/功率适应** | Slide 5 | ★★★★★ | `27_sim`（1 kHz 舵轮+功率/超电）+ `INFANTRY_3` | `PIA`、`Feel-WM`、`ISP-Dyn`（`2611.27932`） | `Battery-Aware RL`、`TERRA`、`D-res MPC`、`MS-AGV MPC`、`4WIS-LSTM-MPC`、`4WIS-VIWO` |
| **D. 多智能体对抗交互** | Slide 8 | ★★★★☆ | `27_sim`（多车/`nus2026_bt`）+ `SENTRY_1` vs. `INFANTRY_3` 遥控 + 可选 `27_aimbot_software` | `DRL-Guided MPC`、`AgilePE` | `Level-K`、`CrashDojo`、`OnCue` |
| **B. 动态交互导航** | Slide 6 | ★★★☆☆ | `27_nav_software`（Gazebo/`Point-LIO`/`Nav2`）或开源基准 + `SENTRY_1`（**非 `27_sim`**） | `OcclusionCBF`、`EleNav` | `NavThinker`、`Seeing Beyond`、`RCRA` |
| **C. 未知空间探索** | Slide 7 | ★★☆☆☆ | `27_nav_software`（Gazebo/`Mid-360`）或 Isaac Sim + `SENTRY_1`（**`27_sim` 基本不适用**） | `WOLF` | `ScanDreamer`、`Seen2Map`、`LoGo`、`OMEGA/OccMamba` |

> [!TIP]
> **如果你现在只有 1 小时（优先看平台契合度最高的 A & D）**：
> 按顺序每篇刷 10 分钟：`PIA` → `ISP-Dyn (2611.27932)` → `Feel-WM` → `Battery-Aware RL` → `DRL-Guided MPC` → `AgilePE`。重点看每篇的 **Fig. 1（任务场景）** 和 **Experiment Setup（真实实验怎么搭）**。

---

## 二、 Stage 1：真实场景与任务论文（24 篇，按 A / B / C / D 分组）

### 方向 A：单车动力学、轮胎摩擦极限与功率约束控制（9 篇）

> **对应 `v4` Slide 5** ｜ **平台定位**：最契合 `27_sim` 的 `INFANTRY_3` 1 kHz 舵轮控制链（功率二次缩放、缓冲能量、超电、载荷转移）。**注意**：`27_sim` 为刚性底盘（无悬挂/轮胎形变/原地转舵搓地力矩），且 `INFANTRY_3` 固件几何与部分摩擦/超电参数仍待标定；因此落脚点应是**硬质变摩擦地面打滑 + 刚性斜坡 + 载重 + 功率/超电约束**，而非松软沙坡下陷。

#### A1. 核心场景论文（4 篇，与 `v4` Slide 9 一一对应）

1. ★ **`PIA` — 仿真先验世界模型在真车换赛道/路面时的快速适应**
   - **信息**：Remonda, A., Xi, J., Hansen, N. et al. *Simulation Priors for Rapid Adaptation in Model-Based RL for Autonomous Racing* (Oct 2026) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2610.26757) ｜ [html](https://arxiv.org/html/2610.26757)
   - **真实场景与实验**：高保真赛车仿真 + **真实全尺寸无人赛车**（非 F1TENTH），换赛道与路面摩擦偏移，**少于 1 小时**实车交互完成在线适应。
   - **10 分钟速看重点**：把仿真轨迹当作**“有偏先验”**而非完美数字孪生，在线仅修正残差失配（不要求 `27_sim` 100% 精确）。**必看 Fig. 1 与真机实验设置**；可顺手留意文末对局限性的讨论。
   - **PPT 配图位**：`v4` Slide 5 框 1（无人赛车实车场景 / 离线-在线流程示意图）。

2. ★ **`Feel-WM` — 把“打滑/倾斜/颠簸”本体感受放进世界模型**
   - **信息**：Son, E.-I., Kim, D.-W., Hwang, J.-H. et al. *Feeling Terrain Before Crossing: World Models for Off-Road Navigation* (Sep 2026) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2609.19863) ｜ [html](https://arxiv.org/html/2609.19863)
   - **真实场景与实验**：Clearpath Husky 轮式车在真实**山地土路**越野导航（另含轮式/足式仿真与真实越野数据）。
   - **10 分钟速看重点**：为什么仅预测“相机看到什么”不够——必须同时预测“车体将**感受到多少打滑（slip）、倾斜（tilt）、颠簸（shake）**以及失败风险”。
   - **与你平台对照**：直接启发如何用 IMU、轮速、电流等本体历史序列去隐式感知打滑与功率过载。**PPT 配图位**：Slide 5 框 1（Husky 山地实景任务图）。

3. **`Battery-Aware RL` — “电源/功率/固件饱和约束”的顶会标准写法**
   - **信息**：Sanchez Roncero, A., Andersson, O., & Ogren, P. *Battery-Aware Reinforcement Learning for Aggressive Quadrotor Flight* (Sep 2026, Submitted to ICRA 2027) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2609.37316) ｜ [html](https://arxiv.org/html/2609.37316)
   - **真实场景与实验**：**38 g Crazyflie Brushless** 四旋翼在电池放电与负载压降下做高速敏捷飞行/绕圈（3.84 m/s，20 圈竞速）；仿真耦合了辨识过的负载瞬态电池模型、旋翼动力学与**固件饱和**。
   - **10 分钟速看重点**：**重点学它的立意与措辞**——如何完全不用比赛术语，把“保留底层固件功率/电压补偿 + 上层策略利用瞬时能量裕度”讲成一个干净的机器人控制问题。**PPT 配图位**：Slide 5 框 2（高速绕圈/任务示意图）。

4. **`TERRA` — “宏观大场景 → 实验室微缩沙坡”的范式样板**
   - **信息**：Levy, J., Bouton, A., Hassler, T. D. et al. *Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation* (**CoRL 2026**) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2610.38657) ｜ [html](https://arxiv.org/html/2610.38657)
   - **真实场景与实验**：宏观是行星探测车穿越松软陡坡；实车用 ERNEST 巡视车在**实验室火星模拟沙坡**上仅做 **3–5 次试错**完成适应。
   - **10 分钟速看重点**：学习 CoRL 论文如何用小场地少量试错证明在线适应效率；注意其“用 Loss 预测器主动试探最关键误差区域”的思想。*(平台提醒：我们不做松软下陷，只借鉴立意与实验范式。)* **PPT 配图位**：Slide 5 框 2。

#### A2. 新增专题：4WID-4WIS 舵轮与轮胎摩擦极限 / 打滑（5 篇）

5. ★ **`ISP-Dyn` — 摩擦极限下“物理参数 + 神经残差”交替在线学习**
   - **信息**：Kim, J., Nam, Y., & Kwon, C. *Interactive Semi-Parametric On-Track Learning for Vehicle Dynamics in Autonomous Racing* (Nov 2026) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2611.27932) ｜ [html](https://arxiv.org/html/2611.27932)
   - **真实场景与实验**：接近**轮胎摩擦极限（limits of handling）**的自主竞速，数值仿真 + 硬件实车验证。
   - **为什么必看**：直接解决一个和你 `27_sim` 痛点完全一致的问题——既有**标称物理参数不准**（如摩擦 μ、质量/惯量），又有**未建模残差**（如橡胶轮胎非线性），交替递归更新两者以防互相冲突。

6. **`D-res MPC` — 低附着/摩擦极限下的不确定性稳定包络收紧**
   - **信息**：Song, B. *Diffusion-Residual Model Predictive Steering Control for Vehicle Stabilization at the Limit of Handling under Model Uncertainty* (Jul 2026, Submitted to IEEE TCST) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2607.10243) ｜ [html](https://arxiv.org/html/2607.10243)
   - **真实场景与实验**：低摩擦路面 / 摩擦极限横摆稳定控制（7-DOF + CarMaker 联合仿真；Jetson AGX Xavier 上离线查表实现 100 Hz，最坏 4.08 ms）。
   - **为什么看**：不直接拿神经网络替掉控制律，而是用预测均值与不确定性去**动态修正参考值并收紧稳定包络**——可与你仓库中 `swervesim/envelope.py` 的功率包络思路对照。

7. **`MS-AGV Tire-Wear MPC` — 舵轮（Swerve-drive）轮胎滑移/磨损感知跟踪**
   - **信息**：Hu, T., Xu, X., Nguyen, T.-M. et al. *Tire Wear Aware Trajectory Tracking Control for Multi-axle Swerve-drive Autonomous Mobile Robots* (Jun 2025, *Journal of Automation and Intelligence*) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2506.04752) ｜ [html](https://arxiv.org/html/2506.04752)
   - **真实场景与实验**：多轴**舵轮（swerve-drive）**重载 AGV 弯道与**航向-轨迹偏角 60°** 跟踪，将魔术公式轮胎模型与简化磨损模型引入分层 MPC。
   - **为什么看**：了解工业界/学术界怎样把“舵轮搓地/侧偏”写进正规论文场景（重载/高机动舵轮 AGV，与 `INFANTRY_3` 机械构型直接相通）。

8. **`4WIS4WID-LSTM-MPC` — 路面突变下的 4WIS-4WID 轮胎力估计与控制**
   - **信息**：Lim, S., Sadiq, B., Jin, Y. et al. *Integrated Path Tracking with DYC and MPC using LSTM Based Tire Force Estimator for Four-wheel Independent Steering and Driving Vehicle* (Dec 2023) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2312.07826) ｜ [html](https://arxiv.org/html/2312.07826)
   - **真实场景与实验**：路面条件突变下的 **4WIS-4WID** 车辆路径跟踪（车辆动力学仿真），用 LSTM 估计各轮纵/侧向轮胎力，结合 MPC 与直接横摆力矩控制（DYC）。
   - **为什么看**：快速熟悉 4WIS-4WID 传统控制 + 轮胎力估计的经典建模与符号，方便写背景与对比基线。

9. **`4WIS4WID-VIWO` — 舵轮车四轮运动学约束与在线内参标定（工程参考）**
   - **信息**：Ćaran, B., Milić, V., Šekoranja, B. et al. *Observability Analysis and Online Calibration of Visual-Inertial-Wheel Odometry for 4WIS4WID Mobile Robots* (Sep 2026, Submitted to IEEE) `[ABS-VERIFIED]`
   - **链接**：[abs](https://arxiv.org/abs/2609.38462) ｜ [html](https://arxiv.org/html/2609.38462)
   - **真实场景与实验**：真实 **4WIS4WID** 移动机器人，同时利用四轮驱动轮速与舵角推导纵/横向约束里程计，分析 13 个轮系内参（含舵向零偏）的可观性与激励条件。
   - **为什么看**：如果你选方向 A，`INFANTRY_3` 实车需要做**轮径/减速比/舵角零偏标定**以及**打滑时的真实状态估计**，这篇是极好的工程参考。

---

### 方向 B：固定障碍与遮挡环境下的动态交互导航（5 篇）

> **对应 `v4` Slide 6** ｜ **平台定位**：若选此方向，主力应是 **`27_nav_software`（Gazebo Harmonic + `Point-LIO` + `Nav2`）或开源社交导航基准 + 单台 `SENTRY_1` 实车**。`27_sim` 缺少行人模型、视觉语义与真 `Nav2`，**不适合**拿来跑电梯/人群社交导航。

10. ★ **`OcclusionCBF` — 拐角盲区隐藏动态障碍安全过滤（最贴合你平台）**
    - **信息**：Kim, T., Park, H. K., Wada, R. et al. *Backup Control Barrier Functions for Safe Navigation Among Hidden Dynamic Obstacles* (Sep 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2609.06342) ｜ [html](https://arxiv.org/html/2609.06342)
    - **真实场景与实验**：随机基准、MetaUrban 仿真与**硬件实车**，针对视线遮挡区后可能突然出现的动态障碍，做毫秒级 Backup CBF QP 安全过滤。
    - **10 分钟速看重点**：方向 B 中**唯一不需要复杂真实人群和语义、靠 `Mid-360` + 纸箱拐角 + 真人/遥控车就能干净复现**的子场景。**PPT 配图位**：Slide 6 框 2。

11. ★ **`EleNav` — 真实大楼电梯厅窄门社交导航**
    - **信息**：Li, Y., Luo, Z., Mei, L. et al. *Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model* (Dec 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2612.07016) ｜ [html](https://arxiv.org/html/2612.07016)
    - **真实场景与实验**：Unitree A2-W 在真实大楼**电梯厅**（窄门 + 极短开关门窗口，相机 + LiDAR），480 个仿真测试世界零样本迁移至 60 次实车测试。
    - **10 分钟速看重点**：学习它如何把“人机共存”收口到“电梯口抢路权”这一极清晰的小场景；同时评估自身是否愿意承担在真实电梯口/密集人群测试的场地与安全成本。**PPT 配图位**：Slide 6 框 1（首选）。

12. **`NavThinker` — 耦合预测与规划的动态人群导航世界模型**
    - **信息**：Hu, T., Gong, Z., Kong, L. et al. *NavThinker: Action-Conditioned World Models for Coupled Prediction and Planning in Social Navigation* (Mar 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2603.15359) ｜ [html](https://arxiv.org/html/2603.15359)
    - **真实场景与实验**：Social-HM3D / Social-MP3D 仿真 + Unitree Go2 室内实车部署；在 Depth Anything V2 特征空间自回归预测未来深度与行人轨迹。
    - **10 分钟速看重点**：看 Fig. 1 理解“动作条件世界模型如何解决自车动作与行人反应相互耦合”。*(注意：强依赖视觉/RGB-D，而非纯激光。)*

13. **`Seeing Beyond` — 训练期把世界模型前瞻蒸馏进单步策略**
    - **信息**：Hong, S.-E., Hwang, J., Kim, J. et al. *Seeing Beyond the Next Step: World-Model-Guided Human-Like Navigation in Multi-Agent Scenes* (**NeurIPS 2026**) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2611.07730) ｜ [html](https://arxiv.org/html/2611.07730)
    - **真实场景与实验**：密集人群、窄通道、斑马线/车行道切入等 5 类保留评测场景。
    - **10 分钟速看重点**：看其核心观点——**不在部署期做昂贵的多步 rollout**，而是在训练期用世界模型当偏好裁判蒸馏进单步快策略。

14. **`RCRA` — 区分“礼让型 vs. 不礼让型”行人的在线残差适应**
    - **信息**：Santjoko, I. R., Cinun, B. C. G., Chen, J. et al. *Learning When to Adapt: Reactivity-Conditioned Residual Adaptation under Human-Robot Distribution Shift* (Oct 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2610.25419) ｜ [html](https://arxiv.org/html/2610.25419)
    - **真实场景与实验**：不同行人反应度（会礼让 vs. 忽略机器人）的动态导航仿真。
    - **10 分钟速看重点**：看它如何从短时轨迹推断他车/行人“配不配合”，再用门控在保守与高效策略间切换（思路也适用于方向 D 的对手风格切换）。

---

### 方向 C：无先验地图的未知空间主动探索与导航（5 篇）

> **对应 `v4` Slide 7** ｜ **平台定位**：若选此方向，**基本等于放弃 `27_sim`**（无 3D LiDAR/深度相机/随机房间生成器），需转用 **Gazebo Harmonic（`ros2_livox_simulation`）或 Isaac Sim + 单台 `SENTRY_1`**。另注意 `Mid-360` 是水平 360° 雷达，若强调“独立云台主动转头探视”，需在云台搭载窄 FoV 相机或做遮挡边缘/俯仰视角设计。

15. ★ **`WOLF` — 激光世界模型预测遮挡背后前沿与连通性**
    - **信息**：Tian, Y., Yang, P., Wu, P. et al. *WOLF: World Model Guided LiDAR Exploration with Predictive Frontiers* (Sep 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2609.23656) ｜ [html](https://arxiv.org/html/2609.23656)
    - **真实场景与实验**：LiDAR 无人机在未知**地下车库（Garage）与隧道（Tunnel）**仿真探索 + 真实飞行机载在线推理。
    - **10 分钟速看重点**：直接看“传统实测 Frontier vs. 世界模型预测 Frontier”的对比图，判断你对“预测未知几何空间”的兴趣。**PPT 配图位**：Slide 7 框 1（首选）。

16. **`ScanDreamer` — 窄视场深度相机建筑/隧道避障世界模型**
    - **信息**：Gao, Y., Shi, Y., Liu, Y. et al. *ScanDreamer: A Map-Grounded World Model for Quadrotor Navigation* (Nov 2026, Submitted to AICAP 2027) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2611.11605) ｜ [html](https://arxiv.org/html/2611.11605)
    - **真实场景与实验**：前向窄 FoV 深度相机四旋翼，在 NVIDIA Isaac Sim 的未知**建筑与隧道**杂乱环境中避障导航（1560 回合）。
    - **10 分钟速看重点**：看它如何把在线 2D 扫描记忆图和“前向视锥惩罚”结合进世界模型想象；注意开源代码已公布，可作 3D 导航参考。**PPT 配图位**：Slide 7 框 2。

17. **`Seen2Map` — 沿候选视锥生成未观测 3D 表面的主动建图**
    - **信息**：Zhang, J., Qiao, F., Rafique, M. U. et al. *Seen2Map: Generative 3D Scene Priors for Active Mapping* (Dec 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2612.12324) ｜ [html](https://arxiv.org/html/2612.12324)
    - **真实场景与实验**：室内外未知场景 3D 主动建图基准。
    - **10 分钟速看重点**：看 Fig. 1 了解“不解码整个稠密体素、只沿候选视锥用 Rectified Flow 生成未观测表面”的效率思路。

18. **`LoGo: Look-to-Go` — 主动视觉探视与移动耦合**
    - **信息**：Jia, D., Li, P., Li, H. et al. *LoGo: Look-to-Go via Task-Aware Active Perception for End-to-End Legged Mobility* (Nov 2026) `[FULLTEXT-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2611.39475) ｜ [html](https://arxiv.org/html/2611.39475)
    - **真实场景与实验**：端到端足式移动与主动视觉探视耦合（窄通道、拐角提前转头看路）。
    - **10 分钟速看重点**：看它如何把“往哪看”和“往哪走”联合学习（仅在你想利用哨兵独立云台 + 窄 FoV 相机时重点参考）。

19. **`OMEGA / OccMamba` — 遮挡区域实时 3D 占据预测**
    - **信息**：*OMEGA / OccMamba* (**IEEE RA-L**, Aug 2024) `[FULLTEXT-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2408.10618) ｜ [html](https://arxiv.org/html/2408.10618)
    - **10 分钟速看重点**：了解边缘端（Jetson）实时预测遮挡区 3D 占据的工程架构与速度标杆。

---

### 方向 D：多智能体非合作与对抗交互（5 篇）

> **对应 `v4` Slide 8** ｜ **平台定位**：与 **`27_sim` 多车物理/碰撞/视线/`nus2026_bt` 容器桥/故障注入** 以及 **双车实机（`SENTRY_1` 自主 vs. `INFANTRY_3` 遥控）** 高度契合，也是最贴合 `Dr. Xu Yuecong` 反应式世界模型方向的路线。**注意区分两条子线**：① 竞速卡位/追逃/拦截（最贴合你的双车）；② 自动驾驶数据集压力测试（`CrashDojo`/`OnCue`，若落地应改为压测 `nus2026_bt` 规划器，而非硬套 Waymo 数据）。

20. ★ **`DRL-Guided MPC` — 摩擦极限下的双车防守卡位（防超车）**
    - **信息**：Xi, Y., Liao, Y., & Ersal, T. *Deep Reinforcement-Learning-Guided Model Predictive Control for Preventing Overtakes in Autonomous Racing* (**IROS 2026**) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2607.20973) ｜ [html](https://arxiv.org/html/2607.20973)
    - **真实场景与实验**：**Thunderhill West** 赛道双车仿真，慢车在接近物理极限下阻止更快对手超车；把防守建模为**摩擦约束下的空间占用调控（spatial occupancy regulation）**，SAC 生成参考 + NMPC 执行（平均 33.3 ms）。
    - **为什么必看**：完美演示了**“不用任何比赛武器规则，仅靠空间占用与物理极限就能做出硬核双车对抗”**，而且直接桥接了方向 A（摩擦约束）与方向 D（防守卡位）！**PPT 配图位**：Slide 8 框 1（首选）。

21. ★ **`AgilePE` — 有限视场双机 1v1 敏捷追逃与真机部署**
    - **信息**：Tang, W., Chen, T., Cui, Z. et al. *AgilePE: Autonomous UAV Pursuit-Evasion via Self-Play Reinforcement Learning* (**IEEE RA-L 2026**, to be presented at ICRA 2027) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2608.14135) ｜ [html](https://arxiv.org/html/2608.14135)
    - **真实场景与实验**：双四旋翼在**室内无障碍动捕场**做 1v1 有限视场（FOV）追逃，硬件对齐仿真 + 双边自博弈，机载 60 Hz 运行，10 次实飞零碰撞。
    - **10 分钟速看重点**：重点看一篇 IEEE RA-L 是怎么用**1v1 有限视场追逃 + 硬件对齐仿真 + 零碰撞实机实验**讲完一个干净故事的（可联想用 `SENTRY_1` 独立云台 + `27_aimbot_software` 做目标持续盯防）。**PPT 配图位**：Slide 8 框 1。

22. **`Level-K Orchestration` — 带遮挡 1v1 追逃中“猜对手”的闭环震荡陷阱**
    - **信息**：*Orchestrating Level-K Policies Against Unknown Opponents in Partially-Observable Dynamic Games* (Oct 2026) `[FULLTEXT-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2610.04937) ｜ [html](https://arxiv.org/html/2610.04937)
    - **真实场景与实验**：带建筑遮挡的 2D 网格局部观测 1v1 追逃仿真（无真车）。
    - **10 分钟速看重点**：重点看一个反直觉洞察——用分类器“硬猜”对手属于哪种模式上线后会因**闭环分布偏移**反复误判震荡，需要带不确定性的调度/试探。

23. **`CrashDojo` — 把可控世界模型做成“闭环安全考官”**
    - **信息**：Jing, B., Tang, H., Hao, R. et al. *CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners* (Nov 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2611.35682) ｜ [html](https://arxiv.org/html/2611.35682)
    - **真实场景与实验**：nuScenes（100 场景）与 nuPlan（100 场景）上，用冻结交通世界模型 + 持久化请求引导控制，闭环压测 5 类自动驾驶规划器。
    - **10 分钟速看重点**：看它如何把“可控对手行为”做成**“安全压力测试考官”**（彻底去游戏化，同时与 `Dr. Xu Yuecong` 的 SN 106 高度共鸣；落地到你的平台可对接 `27_sim` 对 `nus2026_bt` 的闭环压测与故障注入）。**PPT 配图位**：Slide 8 框 2。

24. **`OnCue` — 遮挡下时间窗可控的高危对抗场景生成**
    - **信息**：Ma, K., Song, L., Ren, W. et al. *OnCue: Generating Safety-Critical Driving Scenarios under Occlusion with Temporal Control* (Nov 2026) `[ABS-VERIFIED]`
    - **链接**：[abs](https://arxiv.org/abs/2611.33439) ｜ [html](https://arxiv.org/html/2611.33439)
    - **真实场景与实验**：Waymo Open Motion 数据集，精确控制遮挡障碍物的“暴露时刻”与“参考接触时刻/反应窗口”。
    - **10 分钟速看重点**：看 Fig. 1 区分 `Reactive`（暴露后还能躲）与 `Anticipatory`（必须提前预判才能躲）两类遮挡突发场景，思路非常清晰。**PPT 配图位**：Slide 8 框 2。

---

## 三、 `v4` PPT 配图速查表（只截场景/任务图，不截数据柱状图）

| PPT 页码 | 虚线占位框 | 优先打开这篇（点 HTML） | 建议截取的图类型 |
| :--- | :--- | :--- | :--- |
| **Slide 5（方向 A）** | 框 1：复杂地面 / 赛道 | `Feel-WM`（`2609.19863`）或 `PIA`（`2610.26757`） | Husky 山地土路实景 / 全尺寸无人赛车实车或赛道适应概念图 |
| **Slide 5（方向 A）** | 框 2：沙坡打滑 / 能量受限 | `TERRA`（`2610.38657`）或 `Battery-Aware RL`（`2609.37316`） | 巡视车沙坡实景 / 四旋翼高速绕圈轨迹任务图 |
| **Slide 6（方向 B）** | 框 1：电梯口 / 人群导航 | `EleNav`（`2612.07016`）或 `NavThinker`（`2603.15359`） | 真实电梯厅窄门与行人交汇实景图 |
| **Slide 6（方向 B）** | 框 2：盲区遮挡避险 | `OcclusionCBF`（`2609.06342`） | 拐角遮挡区隐藏动态障碍轨迹/实车避险示意 |
| **Slide 7（方向 C）** | 框 1：车库 / 隧道探索 | `WOLF`（`2609.23656`）或 `Seen2Map`（`2612.12324`） | 未知隧道/车库实测前沿 vs. 预测前沿图 |
| **Slide 7（方向 C）** | 框 2：未知避障 / 主动探视 | `ScanDreamer`（`2611.11605`）或 `LoGo`（`2611.39475`） | 建筑隧道窄视场穿行 / 拐角主动转头探视示意 |
| **Slide 8（方向 D）** | 框 1：追逃 / 赛道卡位 | `DRL-Guided MPC`（`2607.20973`）或 `AgilePE`（`2608.14135`） | 赛道双车防守卡位示意 / 双机追逃轨迹实拍 |
| **Slide 8（方向 D）** | 框 2：高危对抗压力测试 | `CrashDojo`（`2611.35682`）或 `OnCue`（`2611.33439`） | 闭环对抗考官 / 遮挡突发时间窗任务示意图 |

---

## 四、 Stage 2 延后清单：定方向后再读的方法论与底座工具箱

> 下面这些论文**不是用来展示真实机器人场景的**（多篇仅在 2D 玩具或合成基准上验证），但等周会敲定具体方向、进入算法设计阶段时，它们是最核心的 **方法、Loss 与 Baseline 源码来源**。**现在可完全跳过。**

| 类别 | 简称 | 完整信息与核验状态 | 链接 | 定方向后看什么 |
| :--- | :--- | :--- | :--- | :--- |
| **世界模型综述** | `WM Survey` | Nguyen & Hong (2026), *World Models: A Comprehensive Survey*（74 页，你已上传） | 本地 PDF | `v4` Slide 2 三视角分类框架（Function × Realization × Domain）与开放挑战 |
| **通用底座** | `TD-MPC2` | Hansen, N. et al. (**ICLR 2024**) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2310.16828) | 隐式紧凑潜空间世界模型 5 大组件、SimNorm 与潜空间 MPPI 规划 |
| **通用底座** | `DINO-WM` | *World Models on Pre-trained Visual Features* (2024) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2411.04983) | 冻结预训练表征 + JEPA 潜动力学 + CEM 规划（`MeTAPlan`/`OpTTA`/`CALI` 母本） |
| **在线 TTA** | `MeTAPlan` | Inoue, R. et al. (Dec 2026) `[FULLTEXT-VERIFIED]` | [abs](https://arxiv.org/abs/2612.03543) | 反事实仿真分叉监督（适合 `27_sim` 的 `mj_getState/setState`）；*原实验为 2D 迷宫/视觉* |
| **在线 TTA** | `OpTTA` | Mete, A. et al. (**CoRL 2026 Workshop**) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2610.35636) | 面向规划而非仅面向预测的乐观 TTA 目标函数 |
| **在线 TTA** | `ShiftWM-Bench` | Ye, X.-J. & Wang, Y.-G. (Dec 2026) `[FULLTEXT-VERIFIED]` | [abs](https://arxiv.org/abs/2612.01237) | 回合内隐藏动力学突变定义与在线潜信念恢复；*原实验为合成基准* |
| **在线 TTA** | `CALI` | Li, J. & Song, Z. (Dec 2026) `[FULLTEXT-VERIFIED]` | [abs](https://arxiv.org/abs/2612.07779) | 动作因果锚定（Action-Grounding）防动态干扰物混杂；*原实验为 PushT / 2D Two-Room* |
| **在线 TTA** | `ReKAP` | *Residual Koopman Adaptation* (Dec 2026) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2612.00711) | 轻量递推最小二乘残差在长步长推演下的失效边界 |
| **策略 TTA** | `TEMPO` | Alfarra, M. et al. (**NeurIPS 2026**) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2610.20318) | 无奖励、边缘端困难样本优先回放 TTA；**含 Go2 加配重真机实验**（偏方向 A/B 参考） |
| **空间记忆** | `GLAM` | *Global Spatiotemporal Memory LWM* (Sep 2026) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2609.14561) | 建在全局时空地图 token 上的 JEPA 世界模型（方向 C 参考） |
| **空间记忆** | `ETH SRU` | *Spatially-Enhanced Recurrent Memory* (**IJRR 2025**) `[FULLTEXT-VERIFIED]` | [abs](https://arxiv.org/abs/2506.05997) | 结合自运动变换隐状态的循环空间记忆（方向 B/C 参考） |
| **安全偏差** | `Survivorship Bias` | *Breaking Survivorship Bias in Driving WMs* (Nov 2026) `[ABS-VERIFIED]` | [abs](https://arxiv.org/abs/2611.11516) | 仅用安全数据训世界模型为何会在撞车前“脑补安全画面”（方向 D 参考） |
| **对手建模** | `LILI` / `HOP` / `MBOM` | **CoRL 2020** / **ICML 2024** / **NeurIPS 2022** `[FULLTEXT-VERIFIED]` | [LILI](https://arxiv.org/abs/2011.06619) · [HOP](https://arxiv.org/abs/2406.08002) · [MBOM](https://arxiv.org/abs/2108.01843) | 对手风格潜变量、分层信念规划与基于模型的对手建模经典源头（方向 D 参考） |

---

## 五、 Stage 1 极简 5 行笔记模板（定方向阶段专用，每篇 3 分钟）

```markdown
### [论文简称] (Year, arXiv:xxxx.xxxxx) — 方向 A / B / C / D
1. **大场景 vs. 小实验**：它喊什么宏观场景？实际用什么车、什么场地验证？
2. **真实痛点**：传统方法在这个场景下具体怎么失效的？
3. **核心思路（1 句话）**：世界模型 / 学习模块干了什么（不抄公式）？
4. **我的平台能复现吗**：`27_sim` / `27_nav_software` / `INFANTRY_3` / `SENTRY_1` 缺什么？
5. **去留与配图**：感兴趣程度（高/中/低）+ 可用场景图 `Fig. X`
```

---

> *合规声明：本阅读指南所列全部 arXiv 文献均通过 `Scientific Literature` 插件（`literature-search-arxiv`）官方 API 检索核验，请留意遵守 [arXiv API Terms of Use](https://info.arxiv.org/help/api/index.html) 及各篇论文原始开源与版权许可协议。*
