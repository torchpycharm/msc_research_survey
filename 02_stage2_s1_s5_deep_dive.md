# Stage 2 深度方法论拆解矩阵：S1（受限空间姿态通行）× S5（具身主动视觉跟踪）

> [!IMPORTANT]
> **本阶段全部结论均为全文核验（`[FULLTEXT-VERIFIED]`）**：我们通过 `literature-search-arxiv` 下载并解析了以下 7 篇 2025–2026 最核心竞争论文的全文源码（含公式、实验表与作者自述 Limitations），彻底摸清了别人代码里到底输入什么、输出什么、在什么公开环境测、以及卡在哪里。

---

## 一、 核心竞争论文全文拆解矩阵（Methodological Deep-Dive Matrix）

| 论文与发表状态 | 观测输入 (Obs Space) | 动作输出 (Action Space) & 底层控制 | 核心网络 / 世界模型架构 | 实验环境 & 公开 Benchmark | 作者在全文中亲口承认的死穴 (Verbatim Gap) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TrackVLA** ([arXiv:2505.23189](https://arxiv.org/abs/2505.23189), **CoRL 2025**) `[FULLTEXT]` | 历史+当前第一人称 RGB 帧序列 $\mathcal{O}_T$ + 语言目标描述 $\mathcal{I}$（**相机焊死在车头，固定 90° FoV**） | 平面路点 $\to a_T = (v, \omega)$（仅前进线速度+偏航角速度） | EVA-CLIP + Grid Pooling + **Vicuna-7B 大模型** + Diffusion Action Head | **EVT-Bench** & **Gym-UnrealCV** (SimpleRoom, ParkingLot 暗光遮挡, UrbanCity)；Unitree 四足真机 vs DJI 无人机 | **Sec. 7 原话**：① 依赖窄视场（90° FoV）固连相机，大机动易丢目标；② 仅输出慢速路点，缺乏敏捷底层运动控制器扩展可达区域；③ 7B 模型推理重 |
| **CST-WM** ([arXiv:2609.06302](https://arxiv.org/abs/2609.06302), 2026.09) `[FULLTEXT]` | 单帧第一人称 RGB $O_\ell$ (224×224) + GroundingDINO 目标置信度与框面积 $H_\ell = [H^{\text{vis}}, H^{\text{area}}]$ | $a_\ell = (v_{x}, v_{y}, \omega_{z}) \in \mathbb{R}^3$（平面底盘速度，**无独立云台视角**） | 冻结 SD-VAE (84M) + **因果掩码三分支世界模型**（切断动作到目标证据的伪因果捷径）+ CEM 采样规划 | **EVT-Bench (STT)** + **Habitat 3.0**（短/长遮挡恢复、出视野漂移、干扰人穿插）+ Unitree Go2 30次真机测试 | **Sec. 5 & App. E 原话**：① 只根据单帧推演，遮挡超规划步数后无目标隐状态轨迹记忆；② 缺乏目标身份保持；③ 扩散逐步去噪导致规划视野与实时性冲突；④ 视角与机身绑死 |
| **TrackWAM** ([arXiv:2611.39292](https://arxiv.org/abs/2611.39292), 2026.11) `[FULLTEXT]` | 过去 32 帧 RGB 窗口 + 初始目标框裁剪模板 $\text{Crop}(I_0, B_0)$ + 历史动作 | 局部坐标系下的短时平面路点序列 $\to (v_x, v_y, \omega_z)$ | **Track Perceiver (3层时序记忆压缩) + World Expert (预测下一帧视觉特征与目标空间坐标) + Action Expert** | **EVT-Bench** + 自建 **ForkTrack-Bench**（专门测岔路口遮挡分叉与相似行人干扰） | 轻量紧凑（远快于 7B VLA），证明了**“潜空间特征级 World Expert（不生成像素）”**是目前打赢 7B 大模型的最佳架构；但依然局限于**平面开阔地面 + 固连相机** |
| **AdaTracker** ([arXiv:2604.20305](https://arxiv.org/abs/2604.20305), 2026.04) `[FULLTEXT]` | 历史交互轨迹 $(o_{t-k:t}, a_{t-k:t-1})$ + 当前视觉输入 | 统一中层底盘速度指令 + 各平台自带底层控制器 | **Embodiment Context Encoder**（从历史轨迹自监督推断相机高度与速度上限隐变量）+ 条件循环策略 | **Gym-UnrealCV / EVT 5大场景** × 16种不同相机高度与速度上限的异构机器人真机零样本迁移 | 证明了**“中层速度接口 + 历史上下文在线推断物理约束”**能完美解决 Sim-to-Real；但高度在单次任务中是静态参数，不能动态主动变形钻低矮障碍 |
| **LoGo (Look-to-Go)** ([arXiv:2611.39475](https://arxiv.org/abs/2611.39475), 2026.11) `[FULLTEXT]` | 主动头部深度相机图像（70°×48°）+ 本体状态 | 全身运动控制 + **独立双轴云台/头部视角控制（Active Gaze）** | 三模块注意力：**本体状态 (BSM) + 空间记忆 (SMM) + 即时周边 (ISM)** 端到端 RL 协同学习“看哪+去哪” | Isaac Sim 29m 多障碍地形 + 人形真机（对比固定视角、210°广角基线） | **Sec. 5 Conclusion 原话直接给你指路**：*"However, our evaluation does not include... environments with low overhead clearance. Future work will explore how to better coordinate active perception and whole-body control for... adaptive adjustments of body height and posture."* |
| **Visibility-Aware** ([arXiv:2605.02487](https://arxiv.org/abs/2605.02487), NUS David Hsu 组, 2026.05) `[FULLTEXT]` | 局部维护的三维地图 $M_t$ + 独立 Pan-Tilt 头部 RGB-D 相机 | 移动底盘轨迹 $\xi_t$ + **独立双轴云台视角指令 $a_v \in \mathcal{A}_v$** | 提出**双重视线冲突公式**：目标保持可见约束 $\phi_{\text{objvis}}$ vs. 行进扫掠体积安全可见约束 $\phi_{\text{colvis}}$ | **ManiSkill3 + ReplicaCAD** 室内动态未知障碍场景 + Fetch 移动机械臂真机 | 数学形式化极其漂亮（而且就在 NUS 本校！），但它的目标物体在抓取前是**静止**的，且采用传统采样规划，未解决高动态移动目标遮挡预测 |
| **REACH** ([arXiv:2610.36546](https://arxiv.org/abs/2610.36546), Humanoids 2026) & **EXACT-MPPI** ([arXiv:2605.29663](https://arxiv.org/abs/2605.29663)) `[FULLTEXT]` | 局部 3D 点云 + 5步历史本体观测 | 平面速度 $(v_x, v_y, \omega_z)$ + **目标高度/姿态模式 $h^{\text{cmd}}$** | 点云三维净空规划 + 历史隐状态自适应（DreamWaQ风格）+ 精确非凸几何包络碰撞评估 | **Isaac Lab** 40cm–80cm 限高矮洞连续穿越 + 室内外杂乱窄道真机测试 | 解决了“看点云调高度过矮洞”和“精确几何包络”，但只是**盲目的点到点过障**，没有感知与姿态冲突（压低姿态会损失感知视野）的主动权衡 |

---

## 二、 文献共性规律总结：现在顶会到底怎么玩？

看完这 7 篇全文，你会发现做这个方向其实**非常清晰、一点都不玄学**：

1. **大家都怎么彻底“去 RM 化”？**
   * **场景名字**：叫 **Warehouse / Industrial Aisle（仓储货架通道，天然有 25cm–40cm 货架底横梁限高和立柱遮挡！）**、**Parking Lot / Underground Tunnel（地下车库与管廊，天然暗光+柱子遮挡+限高杆！）**、**Cluttered Office / Search-and-Rescue（室内杂乱搜救伴随）**。
   * **任务目标**：不打弹丸、不扣血！任务就是标准的 **Persistent Active Tracking（保持在移动目标 1.5–3.5m 距离且将目标维持在相机视野中心，被墙/柱子挡住后在 50 步内重新找回）** 或 **Confined-Space Agile Traversal（最快无碰撞到达目标点）**。
2. **世界模型到底长什么样？（看 *TrackWAM* 和 *CST-WM*）**
   * 最新趋势正在**抛弃 7B 大语言模型（太慢）和像素扩散生成（太重）**，转向 **轻量级多分支潜空间预测器（< 50M 参数，单卡训练，Orin 实时跑）**：把状态拆成 **【自身运动分支 + 局部三维障碍记忆分支 + 目标隐状态预测分支】**，往前推演几步（Rollout），算“哪条动作序列既不撞头顶矮梁、又能最快看到掩体后的目标”。
3. **底层电控怎么接？（看 *AdaTracker* 和 *TrackWAM*）**
   * 顶会论文全部采用 **Mid-level Velocity + Mode Interface（中层速度与模式接口）**！上层网络每 50ms 吐出 `[vx, vy, wz, pan_rate, tilt_or_crouch]`，底层直接交给平台自带的高频控制器（即你的 1kHz 舵轮固件 + `27_sim`），再配一个 *AdaTracker/RMA* 风格的历史上下文编码器解决地面打滑 Sim-to-Real。

---

## 三、 从文献空白提炼出的 3 个精准立项方案（供你三选一拍板）

为了让你能和Dr. Xu Yuecong精准对齐，我把 S1 和 S5 拆成了 **“融合版（2A）”、“纯 S5 跟踪版（2B）”、“纯 S1 过障版（2C）”** 三个具体可执行方案：

### 方案 2A：【S1 × S5 黄金交叉 · 最独一无二】三维限高与多遮挡环境下的“视-姿-动”协同世界模型跟踪
* **一句话故事**：当移动目标在充满立柱遮挡和低矮横梁（如仓储货架区、坍塌废墟、工业管廊）的环境中穿梭时，传统跟踪机器人只能绕远路从而彻底跟丢目标；而我们的全向云台机器人能通过**潜空间世界模型**权衡**“感知-通行冲突（Visibility-Traversability Trade-off）”**：平时全向切角+独立云台锁死目标，关键时刻主动**压平云台（短暂牺牲俯仰视野换取 248mm 极限净高）高速钻过低矮近道**，在出口重新截获目标！
* **直接暴打的对手**：`TrackVLA` / `CST-WM` / `TrackWAM`（相机焊死车头 + 绕不过三维限高障碍）+ `LoGo`（刚在正文结尾点名急需解决 Low Overhead Clearance！）。
* **你的动作空间**：`[vx, vy, wz (全向底盘), gimbal_yaw_rate, gimbal_pitch / crouch_mode (云台视角与248mm压平切换)]`。

### 方案 2B：【纯 S5 · 最贴合许老师 CV 背景与主流公开榜】视运动全解耦（Gaze-Locomotion Decoupled）的因果世界模型具身视觉跟踪
* **一句话故事**：暂时不强调“钻 250mm 矮洞”（或只作实车附加展示），正面强攻 CoRL'25 `TrackVLA` 和 `CST-WM` 的主战场（**EVT-Bench / ForkTrack-Bench**）。指出当前所有具身跟踪论文都忽视了**“机身运动方向与相机注视方向锁死”**带来的急弯跟丢与避障盲区冲突（呼应 NUS David Hsu 组的双重视线冲突 $\phi_{\text{objvis}}$ vs. $\phi_{\text{colvis}}$），提出轻量级**视运动解耦潜空间世界模型 + 在线动力学自适应**，实现边高速横移避障、边独立甩头锁死/搜索遮挡目标。
* **优势**：能直接在公开 Benchmark（如 EVT-Bench 改独立云台相机）上和 SOTA 硬碰硬刷榜，许老师（CV + Adaptation 出身）改这篇论文会极其顺手。

### 方案 2C：【纯 S1 · 硬核机器人机动】基于主动视觉探路（Look-to-Squeeze）的三维受限空间高速敏捷导航
* **一句话故事**：完全不做“跟踪移动的人/车”，只做**未知三维狭窄环境的高速点到点穿越**（直接认领 `LoGo` 论文结尾留下的 Future Work + 3D 版 BARN Challenge）。机器人在未知杂乱工业场景高速穿行时，利用独立双轴云台**提前转头探测拐角与头顶悬空障碍净高**，结合历史打滑自适应与精确八边形包络约束，在高速奔跑中丝滑切换“抬头巡航”与“压平 248mm 贴地穿洞”。
* **优势**：不需要搞移动靶标或行人仿真，环境纯粹（点云/深度 + 本体状态），纯正 ICRA / IROS / RA-L 风格。
