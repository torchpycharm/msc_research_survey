# 导师立项汇报 PPT（v1）配套大纲、应用场景拆解与核心论文截图贴图指南

> [!NOTE]
> **对应已生成的可编辑 PPT 文件**
> - **[MSc_Research_Proposal_Pitch_DrXu_v1.pptx](./MSc_Research_Proposal_Pitch_DrXu_v1.pptx)**（14 页 16:9 宽屏，已内置 5 张 300 DPI 学术架构/文献坐标/甘特/2027 投稿时间轴图、全部 14 页演讲者备注讲稿，以及多处虚线截图占位框供你直接粘贴论文原图）。
> - **核心定位（校准版）**：以**紧凑潜空间世界模型（TD-MPC2 / JEPA）**为统一底座（自然兼容底盘动力学、瞬态功率/超容缓冲、3D 遮挡几何与动态交互），**方向 1 为主推、方向 2 & 3 为同底座备选**；彻底去比赛化、去游戏化。

---

## 第一部分：14 页 PPT 结构与贴图位速查表

| 页码 | 章节与标题 | 核心内容与设计重点 | 需手动替换的占位图（可选） |
| :--- | :--- | :--- | :--- |
| **Slide 1** | 封面页 | 主标题 + 英文副题 + 右侧 1 主 2 备核心布局卡片 | 无需改图（可直接改日期/姓名） |
| **Slide 2** | 工程底座与定位 | `27_sim` 1 kHz 物理+超容仿真、`Mid-360` 哨兵与云台栈、与组内轮腿课题上下层互补 | 右侧 2 框：`27_sim` 界面/功率曲线图 + 哨兵实车照 |
| **Slide 3** | 统一世界模型底座 | 为何避开 2B 视频扩散/7B VLA + **内置高清架构图（`fig1`）**展示功率/物理/几何/交互统一底座 | 已内置高清图，无需替换 |
| **Slide 4** | 选题全局总览矩阵 | 原生可编辑对比表：横向对比方向 1（主推）、方向 2（备选）、方向 3（备选） | 原生表格，可直接双击改字 |
| **Slide 5** | **主推·方向 1 应用场景** | 三大宽广刚需场景：① 非结构化/突变地形；② 突发载重/压降与超容功率受限；③ 走廊/电梯动态人机混行 | 无需改图 |
| **Slide 6** | **主推·方向 1 前沿痛点** | 2026 顶会揭示的 3 大失效机制（回合内突变掉点、动态干扰混杂归因、普通 TTA 改坏规划） | 右侧 2 框：`CALI`/`ShiftWM-Bench` 掉点图 + `MeTAPlan`/`TERRA` 机制图 |
| **Slide 7** | **主推·方向 1 技术架构与验证** | **内置双阶段架构图（`fig2`）** + `27_sim` 基准测试与单台 `Mid-360` 哨兵实测方案 | 已内置高清图，无需替换 |
| **Slide 8** | **备选·方向 2 未知与遮挡空间** | 升级版流派 3+5：仓储/走廊盲区“鬼探头”安全高速通行 + 未知受限空间预测式主动探索 | 右下 1 框：`WOLF` / `Seen2Map` / `OcclusionCBF` 原图 |
| **Slide 9** | **备选·方向 3 闭环安全考官** | 去游戏化！打破“幸存者偏差”的自动化压力测试器 + “以考促训”策略加固闭环 | 右下 1 框：`CrashDojo` / `OnCue` / `Survivorship Bias` 原图 |
| **Slide 10** | 2D 文献定位与研究空白 | **内置 2D 散点象限图（`fig3`）** + 三段式 Research Gap 精准剖析 | 已内置高清图，无需替换 |
| **Slide 11** | 核心文献精选索引 | 三列平衡排版，列出 24 篇经 arXiv / OpenAlex 核验的 2024–2026 顶会代表作 | 原生文本卡片，可直接增删 |
| **Slide 12** | 15 周执行路线与产出 | **内置 15 周甘特图（`fig4`）** + 开源基准、真机实证与投稿产出卡片 | 已内置高清图，无需替换 |
| **Slide 13** | **2027 高对口投稿时间轴** | **内置双轨+滚动期刊时间轴（`fig5`）**：上轨顶会（CoRL/ICRA/ICLR/L4DC/RSS）+ 下轨二档 IEEE（RCAR/ICMA/ROBIO/SII/SSRR/IV）+ 底部滚动 SCI（RA-L/RAS/AURO/T-MECH）+ 3 套梯度投稿策略卡片 | 已内置高清图，无需替换 |
| **Slide 14** | 总结与请导师定调问题 | 深蓝收尾页：4 点共识 + 3 个请 Dr. Xu Yuecong 把关拍板的精准问题（Q1/Q2/Q3） | 无需改图 |

---

## 第二部分：各方向核心论文链接与截图导览（一一对应 PPT 占位框）

> [!TIP]
> 打开 arXiv 链接后，优先点击页面右侧的 **HTML (experimental)** 在浏览器直接滑动找图截图，速度远快于下载 PDF。标注 `[FULLTEXT-VERIFIED]` 为此前已全文精读拆解，`[ABS-VERIFIED]` 为摘要级 API 核验。

### 1. 主推 · 方向 1（Sim-Prior 世界模型 + 地形/功率/混行快速在线自适应）— 对应 Slide 5–7
- **TERRA** — *Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation* (**CoRL 2026**) `[ABS-VERIFIED]` — https://arxiv.org/abs/2610.38657
  - *截图推荐（贴 Slide 6 框 2）*：轮式巡视车在严重 OOD 变形/陡坡地形上 **3–5 次真机试错**即快速恢复爬坡成功率的曲线图。
- **MeTAPlan** — *Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision* (Dec 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2612.03543
  - *截图推荐（贴 Slide 6 框 2）*：Figure 1（普通在线 TTA 只拟合已执行动作反而改坏候选动作预测）+ MuJoCo 状态分叉流程图。
- **CALI** — *Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models* (Dec 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2612.07779
  - *截图推荐（贴 Slide 6 框 1）*：存在动态干扰物时标准 JEPA 成功率从 **92.0% 暴跌至 16.9%** 的核心对比图/表。
- **ShiftWM-Bench** — *Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts* (Dec 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2612.01237
  - *截图推荐（贴 Slide 6 框 1）*：回合内动力学突变（出力下降/延迟/摩擦变化）导致成功率跌至 **47.7%** 及在线恢复至 **72.7%** 的柱状图。
- **OpTTA** — *Adapt for Planning, Not just Prediction: Optimistic Test-Time World Model Adaptation* (**CoRL 2026 Workshop**) `[ABS-VERIFIED]` — https://arxiv.org/abs/2610.35636
- **TEMPO** — *Efficient Test-Time Adaptation For Robot Policies* (**NeurIPS 2026**) `[ABS-VERIFIED]` — https://arxiv.org/abs/2610.20318
- **ReKAP** — *Residual Koopman Adaptation of Pretrained World Models* (Dec 2026, 投递 L4DC 2027) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.00711
- **Feel-WM** — *Feeling Terrain Before Crossing: World Models for Off-Road Navigation* (Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.19863
- **PIA** (Oct 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2610.26757 & **Battery-Aware Agile RL** (Sep 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2609.37316
- **动态混行组**：**Seeing Beyond the Next Step** (**NeurIPS 2026**, https://arxiv.org/abs/2611.07730)、**EleNav** (Dec 2026, https://arxiv.org/abs/2612.07016)、**RCRA** (Oct 2026, https://arxiv.org/abs/2610.25419) `[ABS-VERIFIED]`

### 2. 备选 · 方向 2（未知与遮挡空间的 3D 激光世界模型）— 对应 Slide 8
- **WOLF** — *World Model Guided LiDAR Exploration with Predictive Frontiers* (Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.23656
  - *截图推荐（贴 Slide 8 框）*：传统测量前沿 vs 激光世界模型预测前沿对比图（隧道覆盖率 42.12% → 98.35%）。
- **Seen2Map** — *Generative 3D Scene Priors for Active Mapping* (Dec 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.12324
  - *截图推荐（贴 Slide 8 框）*：Figure 1（未观测区域的生成式 3D 表面补全与视锥评分）。
- **OcclusionCBF** — *Backup Control Barrier Functions for Safe Navigation Among Hidden Dynamic Obstacles* (Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.06342
  - *截图推荐（贴 Slide 8 框）*：盲区拐角隐藏动态障碍物的安全可达集与实机避险轨迹图。
- **GLAM** (Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.14561
- **LoGo** (Nov 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2611.39475 & **OMEGA/OccMamba** (IEEE RA-L) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2408.10618 & **DiVE** (CoRL 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.36923 & **ETH SRU** (IJRR 2025) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2506.05997

### 3. 备选 · 方向 3（物理闭环对抗世界模型 / 安全考官）— 对应 Slide 9
- **CrashDojo** — *Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners* (Nov 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.35682
  - *截图推荐（贴 Slide 9 框）*：Figure 1（可控世界模型作为闭环安全考官对规划器施压测试的示意图）。
- **OnCue** — *Generating Safety-Critical Driving Scenarios under Occlusion with Temporal Control* (Nov 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.33439
  - *截图推荐（贴 Slide 9 框）*：遮挡下暴露时间窗精确控制图 + “以考促训”加固后碰撞率降低 54.8 个百分点柱状图。
- **Breaking Survivorship Bias in Driving World Models** (Nov 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.11516
- **Bi-level Trajectory Optimization and Robustness Evaluation** (Dec 2026, L4DC 2027) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.16277
- **经典底座**：`TD-MPC2` (ICLR 2024, https://arxiv.org/abs/2310.16828)、`LILI` (CoRL 2020, https://arxiv.org/abs/2011.06619)、`HOP` (ICML 2024, https://arxiv.org/abs/2406.08002)、`Level-K` (Oct 2026, https://arxiv.org/abs/2610.04937)。
