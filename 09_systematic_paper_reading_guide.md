# 阶段性科研预研总结与方向 A（IROS 2027 冲刺）执行总纲（v4 · 多智能体协同底座）

> [!IMPORTANT]
> **文档定位升级说明（2026-12-24 · 周会拍板定调版）**
> - **研究者**：张方宇（Zhang Fangyu, NUS MSc CEG） ｜ **导师**：`Dr. Xu Yuecong`（NUS ECE & NUS Calibur Robotics Staff Supervisor）
> - **核心决议**：经 `2026-12-21` 周会汇报（基于 [MSc_Research_Proposal_DrXu_v4.pptx](./MSc_Research_Proposal_DrXu_v4.pptx)），正式敲定 **方向 A（复杂地面、功率/能量缓冲约束与局部退化下的过驱动单车潜世界模型控制与防遗忘持续适应）** 作为主攻课题，全力冲刺 **IROS 2027（截稿死线：`2027-03-01`，剩余 67 天）**。
> - **多智能体（Orchestrator）单一事实源（Single Source of Truth）**：本文档既是前期文献调研与选题论证的**阶段性总结**，也是后续使用 **Orchestrator（`orca`）/ `/teamwork` / `/goal`** 调度多 Agent 自动并行推进环境搭建、基线复现、核心算法研发、消融实验与论文撰写的**总任务书与权威文献库**。所有新启动的协调器与执行子 Agent 均须以本文档及 `AGENTS.md`、`27_sim/CLAUDE.md` 的边界契约为准。

---

## 一、 前期预研阶段性工作小结（2026.12 闭环成果）

### 1.1 已完成的核心工作脉络（文档 `01` → `10` & `v4.pptx`）
1. **近五年（2022–2026）顶刊顶会全景拉网与事实纠偏**：
   - 依托 `Scientific Literature` 插件（OpenAlex + arXiv 官方 API）检索筛查 300+ 篇机器人与具身智能文献，对 **27+ 篇核心论文完成 PDF 全文下载与逐页核验（`[FULLTEXT-VERIFIED]`）**（详见 [10_five_year_critical_review_and_scenario_audit.md](./10_five_year_critical_review_and_scenario_audit.md)）。
   - 彻底清除了早期仅凭摘要误判的伪世界模型或非对抗文献（如 `EleNav`、`CoSeek`、`CARE`），明确区分了 **`[WM]` 学习型动力学世界模型** 与 **`[可微物理适应 / 安全控制基线 / 物理功率控制基线]`**。
2. **确立具身机器人世界模型分类坐标轴**：
   - 精读并融合 NTU MARS Lab **`Hou et al. (IJRR 2026, arXiv:2605.00080)`** 43 页综述全文，在受限机载边缘算力约束下，明确放弃慢速高维像素/视频扩散路线，锁定 **“紧凑潜空间世界模型（Latent-Space WM）× 策略–模型在线协同进化（Co-Evolution & Continual TTA）× 物理结构与功率包络先验融合”** 的技术交集。
3. **完成四大平行方向（A / B / C / D）多维度论证与周会拍板**：
   - 对单车动力学适应（A）、盲区主动视运动交互导航（B）、未知退化环境预测探索（C）与遮挡追逃及安全考官（D）完成了真实场景、科学痛点、仿真底座与实车成本的全面比选，最终在周会中锁定 **方向 A** 作为冲击 `2027-03-01` IROS 2027 的最优突击方向（B / C / D 封存为后续长线储备，3 月 1 日前不再分散精力）。

### 1.2 为什么最终锁定“方向 A”冲刺 `3.1` IROS 2027？（三大决定性优势）
1. **仿真与控制工程资产成熟度最高（零冷启动损耗）**：
   - 兄弟仓库 `/Users/stardust/NUS/robomaster/27_sim` 已现成跑通 **1 kHz 双层仿真底座**——既有纯 Python 极速解析舵轮+功率包络模型（`27_swervesim_tool`，含 41 项单元测试与 C 导出），又有基于新车 CAD 的 **MuJoCo 3.14 三维刚体接触仿真（`27_mujocosim_tool`，含超级电容模型、载荷转移、斜坡台阶与 Gymnasium 接口 `RMUL/SwerveNav-v0`，在 Apple M5 上单核超 2 倍实时）**。无需从零搭建复杂三维渲染场景或外部人群插件，今天即可直接写算法跑实验。
2. **物理痛点真实硬核、已在现有代码库中实测复现，且 100% 天然去竞赛化**：
   - 无需涉及任何比赛弹丸、血量或规则，直接聚焦**过驱动四轮独立驱动/独立转向移动机器人（4WID-4WIS Omnidirectional Wheeled Mobile Robot，8 电机执行器）**在敏捷机动中的四大共性物理瓶颈（均已在 `27_sim` 实测暴露）：
     - **旋转–平移强耦合（Spin-While-Translating）与未建模转舵功耗抢占**：高速自转同时平移时，4 个舵向电机持续高频摆动消耗 **11–49 W** 未建模功率，导致相位滞后、走斜线偏航（现有在线标定残余偏差仍 `>3.8°`）乃至总线功率过载断电；
     - **非对称与突变摩擦地面（Low-$\mu$ / Split-$\mu$ / 坡度载荷转移）**：左右轮附着系数不一致或急加速载荷转移时，传统运动学逆解与固定比例功率缩放引发严重侧滑与横摆失稳；
     - **持续功率上限（$P_{\lim}$）+ 超级电容缓冲能量（$E_{\text{buf}}$）包络约束及模型失配**：当真实电机损耗比标称功率模型高 `30%`（`1.3×`）时，传统开环功率控制会耗尽缓冲能量触发保护性断电；
     - **局部执行器退化与多工况循环切换下的“灾难性遗忘”**：面对单轮限扭/降额、舵角零偏漂移或路面干湿交替（工况 `A → B → C → A`），普通在线梯度/LoRA 微调在适应新工况后会覆盖旧工况参数，切回原路面时产生剧烈超调。
3. **与导师 `Dr. Xu Yuecong` 核心研究方向深度契合**：
   - 8 电机（电流/转速/舵角）+ IMU + 功率总线的高频多变量异步传感器耦合编码直通导师 **`IEEE TPAMI 2026 GAP-STGNN`**；
   - 动态机电工况与局部退化下的无遗忘持续在线自适应直通导师 **`MSSP 2025 EverAdapt`**；
   - 仿真有偏先验潜世界模型 + 可选 `90 fps` 前视相机跨模态地形预判直通具身世界模型与测试期自适应（TTA）主线。

---

## 二、 IROS 2027 目标论文立项蓝图（6–8 页 `ieeeconf` 双栏标准架构）

### 2.1 暂定工作标题（Working Title）
- **英文**：*Physics-Residual Latent World Models with Anti-Forgetting Continual Adaptation for Agile Over-Actuated Wheeled Robots under Power and Friction Limits*
- **中文**：面向摩擦极限与功率缓冲约束的过驱动轮式机器人半参数潜世界模型及防遗忘持续在线适应

### 2.2 标准机器人学问题形式化（严禁出现任何竞赛术语）
- **被控对象**：过驱动 4WID-4WIS 全向轮式移动平台（质量 $m=17.4\text{ kg}$，4 个驱动电机 + 4 个独立舵向电机），受限于持续电源总线功率上限 $P_{\lim}$ 与超级电容混合能量缓冲池 $E_{\text{buf}}(t) \in [0, E_{\max}]$（满足 $\dot{E}_{\text{buf}} = P_{\lim} - P_{\text{total}}(t)$，当 $E_{\text{buf}} \to 0$ 时触发严苛功率钳位或保护停机）。
- **观测与控制接口**：
  - 高频本体观测窗口 $o_{t-H_p:t}^{\text{prop}}$：4 轮轮速、4 舵角与角速度、驱动/舵向电流估计、机身 IMU 角速度/线加速度、瞬时缓冲能量 $E_{\text{buf}}$（可选拼接前视 `90 fps` 相机地面纹理特征 $o_t^{\text{vis}}$）；
  - 控制动作 $a_t$：高层期望机身扭量指令或包络修正量 $(v_x^{\text{cmd}}, v_y^{\text{cmd}}, \omega_z^{\text{cmd}}, \eta_{\text{alloc}})$，接入底层 1 kHz 逆运动学与功率分配链。
- **非平稳工况转移**：回合内隐藏环境与机体参数 $c_t \in \{\text{Dry High-}\mu,\ \text{Low-}\mu,\ \text{Split-}\mu,\ \text{Ramp/Payload},\ \text{Single-Wheel Derating / Steer Offset},\ \text{Power-Model Mismatch}\}$ 发生未知突变与循环重现（`A → B → C → A`）。

### 2.3 三大核心创新点设计（对应论文 3 条 Contributions）
1. **Contribution 1 — 耦合功率与滑移物理先验的半参数潜空间世界模型（Semi-Parametric Physics-Residual Latent WM）**：
   - 保留可微平面 4WID-4WIS 运动学与电机功率平衡方程作为**标称物理骨架（Nominal Skeleton，源自 `swervesim`）**，仅用紧凑潜空间网络学习**未建模速度/横摆滑移残差 $\Delta \dot{x}_t$** 与**含舵向摆动损耗的总线功率残差 $\Delta P_t$**。
   - 引入轻量多传感器时空耦合编码器（受 `GAP-STGNN` 启发）提取 8 电机与 IMU 间的跨通道异步相位特征（如单侧打滑时的电流-轮速背离）；支持可选挂载前视视觉地形特征头（受 `Feel-WM` 启发）实现材质跳变前瞻。
2. **Contribution 2 — 面向循环工况切换的防遗忘秒级在线适应机制（Anti-Forgetting Continual Test-Time Adaptation）**：
   - 借鉴 `ISP-Dyn` 与 `TERRA`，采用**低秩残差适配（LoRA / 轻量双头解耦更新）**在 **2–5 秒交互数据内** 快速对齐当前摩擦、载重或单轮退化残差；
   - 针对普通在线微调的灾难性遗忘，引入 `EverAdapt` 风格的**工况惊讶度门控原型回放池（Surprise-Gated Prototype Replay Buffer）+ 持续统计归一化（Continual Normalization）**，无需人工提供工况标签即可在切回历史路面/正常工况时瞬间恢复原性能（显著提升 Backward Transfer `BWT`）。
3. **Contribution 3 — 功率包络安全约束潜空间前瞻规划与 `SwerveContinualBench` 基准**：
   - 在半参数潜世界模型上运行 **包络约束潜空间 MPPI / 残差策略优化**（显式惩罚未来 $H$ 步预测缓冲能量透支风险 $\hat{E}_{\text{buf}, t+k} < E_{\text{safe}}$ 与横摆侧滑角，单步推理耗时严格控制在 **`< 5 ms`（`50–100 Hz` 边缘实时）**）。
   - 构建首个面向过驱动 4WID-4WIS 机器人的多工况连续切换基准 **`SwerveContinualBench`**（基于 1 kHz 3D MuJoCo，覆盖 6 类物理失配与循环工况序列），并辅以 `INFANTRY_3` 实车微缩验证（或实车录波对拍 + 室内变摩擦带/软件限流实验）。

---

## 三、 现有工程代码资产地图与多智能体红线契约

> [!CAUTION]
> **所有执行 Agent 必须遵守的仓库读写边界（源自 `/Users/stardust/NUS/robomaster/27_sim/CLAUDE.md` 与 `msc_research_survey/AGENTS.md`）**
> 1. **严禁修改只读仓库（一行都不许改）**：`/Users/stardust/NUS/robomaster/27_lower_firmware/`、`27_upper_firmware/`、`nus2026_bt/`、`27_nav_software/`、`27_aimbot_software/`、`27_sim/rules/`。
> 2. **严禁破坏 `27_sim` 现有基准测试**：`27_swervesim_tool/tests/`（41 项单测）与 `27_mujocosim_tool/tests/` 必须保持全绿；**所有新增科研代码必须模块化隔离**（建议统一放在新建目录 `/Users/stardust/NUS/robomaster/27_sim/27_swerve_wm/` 下，通过 `import swervesim` 与 `import mjsim` 调用底层能力，不污染原有比赛平台业务代码）。
> 3. **Python 运行环境**：统一使用现成配好的 MuJoCo 3.14 环境 `/Users/stardust/NUS/robomaster/27_sim/27_mujocosim_tool/.venv/bin/python`（Python 3.12）；如需新装深度学习依赖（如 `torch`），须遵循 `uv pip install --python ...` 规范并记录依赖清单。
> 4. **产物落盘规范**：大体积训练权重、TensorBoard/CSV 实验轨迹统一写入 `/Users/stardust/NUS/robomaster/27_sim/runs/iros2027_dir_a/`（不进 git）；汇总指标表、论文高分辨率矢量图（PDF/PNG）与 IROS `ieeeconf` LaTeX 源码统一写入 `/Users/stardust/NUS/robomaster/msc_research_survey/paper_iros2027/`。
> 5. **不自动 `git commit / push`**：保留干净工作区改动与验证报告供用户审阅。

### 核心可复用底层模块速查表

| 模块路径（位于 `/Users/stardust/NUS/robomaster/27_sim/`） | 已有能力（可直接复用） | 在方向 A 论文中的角色 |
| :--- | :--- | :--- |
| `27_swervesim_tool/swervesim/params.py` | Infantry 27 新车 CAD 几何（模块半径 `0.2687 m`、轮半径 `0.055 m`、减速比 `268/17`、整车 `17.4 kg`）、电机与超电常数 | 物理标称先验参数源（可在此基础上在 `27_swerve_wm` 中构造参数失配实验，不直接乱改原文件默认值） |
| `27_swervesim_tool/swervesim/plant.py` & `power.py` | 1 kHz 平面刚体 + 4 驱动 + 4 舵向摩擦圆滑移模型、M3508 功率模型与缓冲能量结算 | 改写为 PyTorch 可微标称物理骨架 $f_{\text{nom}}(x_t, a_t)$ 的精确数学参照 |
| `27_swervesim_tool/swervesim/controller.py` | 实车固件控制链逐行 Python 移植（含跟随环、运动状态机、逆运动学、翻转与统一功率缩放） | **Baseline 1（`Nominal Firmware Ctrl`）** |
| `27_swervesim_tool/swervesim/envelope.py` & `envelope_ctrl.py` | 解析功率平衡包络求解、自转优先分配与缓冲能量闭环功率预算控制器 | **Baseline 2（`Analytical Envelope-Aware Ctrl`，无在线地形/退化学习能力）** |
| `27_mujocosim_tool/mjsim/model.py` & `robot.py` & `supercap.py` | MuJoCo 三维刚体接触、载荷转移、1 拍延迟、反电动势、GM6020 舵机动态与超电充放电模型 | **高保真 1 kHz 3D 评测真值物理环境（Ground-Truth Plant）** |
| `27_mujocosim_tool/mjsim/env.py` & `spin.py` & `lead.py` | Gymnasium 环境 `RMUL/SwerveNav-v0` 及自转平移耦合超前补偿基线 | 封装非平稳连续切换基准 **`SwerveContinualBench`** 的直接入口 |

---

## 四、 `2026.12.24 → 2027.03.01`（67 天）IROS 2027 倒排冲刺时间表

| 冲刺阶段 | 时间窗口 | 核心交付物（Deliverables） | 硬性验收门禁（Gate Criteria） |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br>基准环境与四大基线 | **W1–W2**<br>`12.24 – 01.07` | 1. 在 `27_sim/27_swerve_wm/envs/` 建成 `SwerveContinualBench`（支持高敏捷 8 字/急弯+自转耦合轨迹，动态注入 Low-$\mu$、Split-$\mu$、斜坡、偏心载重、功率系数 `1.3×` 失配、单轮限扭 `40%` / 舵偏 `12°` 及 `A→B→C→A` 循环序列）。<br>2. 跑通 4 个标准基线：`B1 固件基线`、`B2 解析包络控制器`、`B3 冻结仿真先验潜世界模型 (TD-MPC2 style)`、`B4 无防遗忘在线微调 (Naive Online LoRA/SGD)`。 | 4 个基线在全部工况下的跟踪误差（RMSE）、横摆漂移角、缓冲能量耗尽率（Power Violation %）与遗忘率（BWT）汇总进首张基准 CSV 表，清晰复现“B1/B2/B3 失配崩溃、B4 切回遗忘”现象。 |
| **Phase 2**<br>核心方法与全量消融 | **W3–W5**<br>`01.08 – 01.28` | 1. 实现**半参数物理残差潜世界模型 + 多传感器时空编码 + 防遗忘持续在线适应（原型回放 + 持续归一化 + 解耦低秩更新）+ 包络约束 MPPI/Actor**。<br>2. 完成 5 随机种子主实验对比表 + 4 项核心消融实验（去物理骨架、去功率残差头、去防遗忘机制、不同适应窗口步长）+ 边缘端推理延迟剖析（确保 `< 5 ms`）。 | 新方法在未知工况切入后 **`< 3–5 s`** 收敛，缓冲能量零耗尽（Violation = `0%`），且在 `A→B→C→A` 循环后对工况 A 的遗忘退化比 `B4` 降低 **70% 以上**。 |
| **Phase 3**<br>视觉前瞻扩展与实车微缩 | **W6–W7**<br>`01.29 – 02.14` | 1. *（可选加分模块）* 在仿真中加入前方地面摩擦区视觉特征前瞻头（对标 `Feel-WM`），证明提前看到材质边界比纯本体事后适应进一步降低瞬态超调。<br>2. **`INFANTRY_3` 单车微缩硬件验证**（称重与功率系数标定；室内铺设干地→低摩擦 PVC/湿滑垫过渡带 + 软件注入功率上限与单轮限流，记录机载实时轨迹与功率曲线；若硬件排期受阻，至少完成实车架空/平地录波数据的半物理回放验证）。 | 获得至少 **2–3 组干净安全的单车实测对比曲线与俯拍视频片段**（无碰撞风险），验证仿真到实车的一致性。 |
| **Phase 4**<br>论文定稿与视频投稿 | **W8–W9.5**<br>`02.15 – 02.28` | 1. 完成 `paper_iros2027/` 下 IEEE `ieeeconf` 6–8 页英文论文全文、架构图、相图/功率包络曲线图与消融表。<br>2. 调用 `citation-checker` 全文核验每一条参考文献（零幻觉引用），剪辑 2 分钟高清仿真+实车对比补充视频，交导师审阅润色后于 **`2027-03-01` 前完成提交**。 | 论文数据与 `runs/` 原始 CSV 100% 对应，编译零警告，页数与格式符合 IROS 2027 官方模板要求。 |

---

## 五、 多智能体（Orchestrator / `orca`）自动并行分工架构与启动指南

为了让你无需在中间频繁手动传话，后续切换到 **Orchestrator 模式**（配合 `/goal` 长时自主闭环或 `/teamwork` 多智能体协作）时，可按以下 **5 个模块解耦、文件零冲突的子 Agent 角色** 并行派发任务：

### 5.1 五大子 Agent 职责与文件所有权隔离表

| 子 Agent 角色 | 独占可写目录（防合并冲突） | 核心职责与交付标准 |
| :--- | :--- | :--- |
| **`Agent-1`<br>Env & Benchmark Engineer** | `27_sim/27_swerve_wm/envs/`<br>`27_sim/27_swerve_wm/metrics/` | 封装 1 kHz MuJoCo `SwerveContinualBench` Gymnasium 接口；实现 Split-$\mu$ 地面区域、坡度、功率模型失配、单轮限扭/舵偏的回合内无重启热切换调度器；统一输出标准评测指标字典（`pos_rmse`, `heading_err`, `drift_deg`, `min_buffer_J`, `power_violation_rate`, `adapt_time_s`, `bwt_score`）。 |
| **`Agent-2`<br>Baselines Engineer** | `27_sim/27_swerve_wm/baselines/` | 将现有 `FirmwareController`（B1）、`EnvelopeController`（B2）封装为统一 Policy 接口；实现纯黑盒紧凑潜世界模型 `FrozenLatentWM_MPPI`（B3，参考 `TD-MPC2`）与无防遗忘在线微调 `NaiveOnlineTTA_WM`（B4，参考 `TERRA`/`Learning on the Fly`），确保超参与评测协议完全公平。 |
| **`Agent-3`<br>Core Method Architect** | `27_sim/27_swerve_wm/models/`<br>`27_sim/27_swerve_wm/adaptation/`<br>`27_sim/27_swerve_wm/planners/` | 实现 PyTorch 可微 4WID-4WIS 运动学与功率标称骨架、多传感器异步时空残差编码器（8 电机 + IMU + 超容）、防灾难性遗忘持续适应模块（惊喜度门控原型回放 + 持续归一化 + 低秩残差更新）以及功率包络约束实时 MPPI 规划器（单步 `<5 ms`）。 |
| **`Agent-4`<br>Experiment & Plot Runner** | `27_sim/27_swerve_wm/scripts/`<br>`27_sim/runs/iros2027_dir_a/`<br>`msc_research_survey/paper_iros2027/figs/` | 编写多随机种子批量评测与消融脚本；生成结构化 JSON/CSV 实验台账；绘制 IEEE 顶会出版级矢量图（轨迹漂移对比图、功率与缓冲能量包络时序图、`A→B→C→A` 持续适应无遗忘误差收敛曲线、延迟与参数敏感度柱状图）。 |
| **`Agent-5`<br>Paper & Audit Reviewer** | `msc_research_survey/paper_iros2027/` | 搭建 IEEE IROS 2027 `ieeeconf` LaTeX 工程；基于本文档第六部分核验文献库撰写 Introduction / Related Work / Problem Formulation / Method / Experiments；严格对照 `Agent-4` 的真实 CSV 数据填表（**严禁编造任何实验数字**），并用 `citation-checker` 核验全部 `.bib` 条目。 |

### 5.2 一键喂给 Orchestrator（`orca`）的开局总指令模板（可直接复制使用）

当你开启新的 **Orchestrator** 会话（如果希望它连续深耕直到跑出阶段闭环，可同时配合 `/goal` 或 `/teamwork`）时，直接发送下面这段话即可启动全自动流水线：

```text
请先完整阅读 /Users/stardust/NUS/robomaster/msc_research_survey/AGENTS.md、/Users/stardust/NUS/robomaster/msc_research_survey/09_systematic_paper_reading_guide.md 以及 /Users/stardust/NUS/robomaster/27_sim/CLAUDE.md。
我们已经正式敲定“方向 A（过驱动 4WID-4WIS 轮式机器人在复杂摩擦、功率/能量缓冲约束与局部退化下的半参数潜世界模型与防遗忘持续在线适应）”，目标是在 2027-03-01 前完成 IEEE IROS 2027 投稿。

请严格遵守 09 文档第三部分的仓库读写红线（严禁修改只读固件仓库，严禁破坏 27_sim 现有单测，所有新增算法代码统一建在 /Users/stardust/NUS/robomaster/27_sim/27_swerve_wm/，Python 环境使用 27_mujocosim_tool/.venv/bin/python），按照 09 文档第四、五部分的冲刺路线与五大子 Agent 职责隔离方案，自主协调并行推进 Phase 1 与 Phase 2：
1. 先搭建 SwerveContinualBench 1kHz MuJoCo 非平稳连续工况切换评测环境与统一指标库（含单元测试）；
2. 并行封装 B1（固件基线）、B2（解析包络控制器）、B3（冻结潜世界模型+MPPI）、B4（无防遗忘在线微调）四大 Baseline 并跑出基准对比数据；
3. 实现我们的核心方法（可微平面舵轮/功率标称先验 + 多传感器时空残差潜世界模型 + 防灾难性遗忘原型回放/持续归一化在线适应 + 包络约束实时规划），完成多随机种子主实验与核心消融实验，把真实 CSV 结果与出版级图表输出到指定目录，并同步初始化 paper_iros2027/ 下的 IROS LaTeX 初稿。
每完成一个里程碑请先把代码、测试结果和 CSV 数据落盘验证，不要用任何虚构数字。
```

---

## 六、 方向 A 权威核验文献作战手册（写论文 & 查公式直接取用，零幻觉）

> 以下文献均已经过 OpenAlex / arXiv 官方 API 核验，其中核心精读与骨干文献均已完成全文核对（`[FULLTEXT-VERIFIED]`）。在撰写 IROS 2027 论文 Related Work 与设计算法公式时，请直接按此表精准引用。

### 6.1 世界模型综述与紧凑潜空间底座（Related Work Sec. II-A）
1. **`Hou et al. (NTU MARS Lab et al., IJRR 2026)`** `[FULLTEXT-VERIFIED]`：Hou, B., Li, G., Jia, J., ..., Abbeel, P., Malik, J., Du, Y., & Yang, J. (2026). *World Model for Robot Learning: A Comprehensive Survey*. **IJRR**. https://doi.org/10.1177/02783649261488980 ｜ https://arxiv.org/abs/2605.00080
   - **引用要点**：支撑我们在引言中将方法定位为 `Latent-Space WM` 与 `Policy–Model Co-Evolution`，论证受限机载算力下免像素重建潜动力学与在线残差修正的必要性（Sec. 3, Sec. 4.2, Sec. 8）。
2. **`TD-MPC2`（ICLR 2024）** `[ABS-VERIFIED]`：Hansen, N., Su, H., & Wang, X. (2024). *TD-MPC2: Scalable, Robust World Models for Continuous Control*. **ICLR 2024**. https://arxiv.org/abs/2310.16828
   - **代码与公式借鉴**：SimNorm 潜向量归一化、无解码器潜空间多步一致性损失与实时 MPPI 采样规划标准实现（Baseline B3 骨干）。
3. **`DreamerV3`（Nature 2025）& `DayDreamer`（CoRL 2023）** `[FULLTEXT-VERIFIED]`：Hafner, D. et al. (**Nature**, 2025, https://doi.org/10.1038/s41586-025-08744-2)；Wu, P. et al. (**CoRL 2023**, https://arxiv.org/abs/2206.14176).
   - **代码与公式借鉴**：Symlog 跨量纲数值稳定变换（非常适合同时预测不同量纲的速度、角速度与几十瓦的电机功率！）以及真机在线世界模型强化学习基石。
4. **`ETH Robotic World Model`（2025）** `[FULLTEXT-VERIFIED]`：Li, C., Krause, A., & Hutter, M. (2025). *Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics*. https://arxiv.org/abs/2501.10100
   - **代码与公式借鉴**：高频机器人状态-动作自回归预测中抑制多步滚雪球误差（Compounding Error）的多步训练目标设计。

### 6.2 车辆/越野地形世界模型与快速在线适应（Related Work Sec. II-B · 核心对标组）
5. ★ **`TERRA`（CoRL 2026）** `[WM]` `[FULLTEXT-VERIFIED]`：Levy, J., Bouton, A., Hassler, T. D., Nayar, H., & Fridovich-Keil, D. (2026). *Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation*. **CoRL 2026**. https://arxiv.org/abs/2610.38657
   - **借鉴与超越点**：借鉴其对仿真预训练潜世界模型使用轻量 **LoRA 低秩适配器** 实现 3–5 次试错快速微调；**指明其局限**：仅针对低速巡视车单向适应沙坡，缺乏功率包络约束且未解决跨地形反复切换时的灾难性遗忘。
6. ★ **`Learning on the Fly`（IEEE RA-L 2026）** `[可微混合适应]` `[FULLTEXT-VERIFIED]`：Pan, J., Xing, J., Reiter, R., Zhai, Y., & Scaramuzza, D. (2026). *Learning on the Fly: Rapid Policy Adaptation via Differentiable Simulation*. **IEEE RA-L 2026**. https://doi.org/10.1109/lra.2026.3655300 ｜ https://arxiv.org/abs/2508.21065
   - **借鉴与超越点**：借鉴“解析刚体物理骨架 + 小型 MLP 残差网络 + 5 秒滑动窗口梯度适应”的极速样本效率；将其推广至具有复杂舵向-驱动耦合与混合能量缓冲约束的过驱动地面轮式底盘，并补齐持续抗遗忘能力。
7. ★ **`ISP-Dyn`（2026）** `[半参数在线学习]` `[FULLTEXT-VERIFIED]`：Kim, J., Nam, Y., & Kwon, C. (2026). *Interactive Semi-Parametric On-Track Learning for Vehicle Dynamics in Autonomous Racing*. https://arxiv.org/abs/2611.27932
   - **借鉴与超越点**：借鉴摩擦极限下“物理参数估计”与“神经网络非参数残差”交替投影解耦更新策略，防止残差网络吞噬物理参数导致分布外泛化崩塌。
8. ★ **`Feel-WM`（2026）** `[多模态越野 WM]` `[FULLTEXT-VERIFIED]`：Son, E.-I., Kim, D.-W., Hwang, J.-H., ..., & Seo, S.-W. (2026). *Feeling Terrain Before Crossing: World Models for Off-Road Navigation*. https://arxiv.org/abs/2609.19863
   - **借鉴点**：若在 Phase 3 启用 `90 fps` 前视相机扩展模块，直接采用其“视觉特征预测未来本体滑移/颠簸”的跨模态监督头设计。
9. **`PIA`（2026）** `[仿真先验竞速 WM]` `[FULLTEXT-VERIFIED]`：Remonda, A., Xi, J., Hansen, N., ..., & Wang, X. (2026). *Simulation Priors for Rapid Adaptation in Model-Based RL for Autonomous Racing*. https://arxiv.org/abs/2610.26757
   - **对比定位**：证明将不完美仿真作为有偏先验（50:50 混合回放）的价值，但指出其实车适应仍需约 **45 分钟交互数据**，无法满足回合内突发路面/退化的秒级在线适应需求。
10. **`EVORA`（IEEE T-RO 2024）& `Verti-WM`（2026）& `AnyCar to Anywhere`（ICRA 2025）**：
    - Cai, X., ..., Roy, N., & How, J. P. (**IEEE T-RO 2024**, https://doi.org/10.1109/tro.2024.3431828 `[FULLTEXT-VERIFIED]`)：牵引力偶然与认知不确定性分离经典基石；
    - Pan, C., Xu, T., & Xiao, X. (`Verti-WM`, https://arxiv.org/abs/2609.23118 `[FULLTEXT-VERIFIED]`)：物理运动学辅助越野世界模型；
    - Xiao, W., ..., & Shi, G. (`AnyCar`, **ICRA 2025**, https://doi.org/10.1109/icra55743.2025.11128396 `[ABS-VERIFIED]`)：基于短历史上下文序列的跨轮式车辆动力学自适应。

### 6.3 防遗忘持续测试期自适应与多传感器时空表征（Related Work Sec. II-C · 导师脉络强绑定）
11. ★ **`EverAdapt`（MSSP 2025 · 导师合著）** `[防遗忘持续适应]` `[FULLTEXT-VERIFIED]`：Edward, Ragab, M., Wu, M., **Xu, Y.**, Chen, Z., & Li, X. (2025). *EverAdapt: Continuous adaptation for dynamic machine fault diagnosis environments*. **Mechanical Systems and Signal Processing (MSSP)**. https://doi.org/10.1016/j.ymssp.2025.112317 ｜ https://arxiv.org/abs/2407.17117
    - **核心迁移机制**：将动态机电工况/故障演化下的**代表样本轻量回放缓冲（Replay Memory）+ 持续批归一化统计对齐（Continual Normalization）**首次引入过驱动移动机器人世界模型闭环控制，解决工况循环切换与执行器局部退化下的灾难性遗忘。
12. ★ **`GAP-STGNN`（IEEE TPAMI 2026 · 导师合著）** `[多变量传感器时空图]` `[ABS-VERIFIED]`：Wang, Y., Wu, M., **Xu, Y.**, Yang, J. et al. (2026). *Gaussian Adaptive Patching Powered Fully-Connected Spatial-Temporal Graph for Multivariate Time-Series Data*. **IEEE TPAMI**. https://doi.org/10.1109/tpami.2026.3693569
    - **核心迁移机制**：支撑我们将 4 驱动电机 + 4 舵向电机 + IMU + 功率总线的多通道高频异构信号按局部时间块（Patch）建模跨通道异步物理相关性。
13. **潜世界模型在线 TTA 最新方法论参照（`MeTAPlan` / `ShiftWM-Bench` / `CALI` / `TEMPO`）**：
    - `ShiftWM-Bench`（Ye & Wang, 2026, https://arxiv.org/abs/2612.01237 `[FULLTEXT-VERIFIED]`）：回合内隐物理参数突变的评测指标（适应恢复步数、渐近误差）定义参考；
    - `MeTAPlan`（Inoue et al., 2026, https://arxiv.org/abs/2612.03543 `[FULLTEXT-VERIFIED]`）与 `CALI`（Li & Song, 2026, https://arxiv.org/abs/2612.07779 `[FULLTEXT-VERIFIED]`）：反事实分叉监督与动作因果锚定；
    - `TEMPO`（Alfarra et al., **NeurIPS 2026**, https://arxiv.org/abs/2610.20318 `[ABS-VERIFIED]`）：边缘算力下基于高误差困难样本优先回放的无奖励在线适应。

### 6.4 4WID-4WIS 过驱动舵轮控制与电源/功率包络约束（Related Work Sec. II-D）
14. ★ **`Battery-Aware RL`（2026）** `[电源压降与功率饱和规范表述]` `[FULLTEXT-VERIFIED]`：Sanchez Roncero, A., Andersson, O., & Ogren, P. (2026). *Battery-Aware Reinforcement Learning for Aggressive Quadrotor Flight*. https://arxiv.org/abs/2609.37316
    - **写作范本**：学习其完全脱离特定竞赛语境，将“瞬时电源/缓冲能量动态 + 底层固件饱和保护 + 高层能量感知敏捷规划”表述为通用机器人控制问题的标准写法。
15. **`MS-AGV Tire-Wear MPC`（2025）& `4WIS4WID-LSTM-MPC`（2023）& `4WIS4WID-VIWO`（2026）& `D-res MPC`（2026）** `[ABS-VERIFIED]`：
    - Hu, T. et al. (*J. Autom. Intell.*, 2025, https://arxiv.org/abs/2506.04752)：舵轮（Swerve-drive）大偏角航向-轨迹解耦跟踪与轮胎侧偏滑移建模；
    - Lim, S. et al. (2023, https://arxiv.org/abs/2312.07826)：路面突变下 4WIS-4WID 四轮轮胎力估计与直接横摆力矩控制（DYC）经典基线；
    - Ćaran, B. et al. (2026, https://arxiv.org/abs/2609.38462)：4WIS-4WID 四轮运动学约束里程计与舵角零偏/轮径在线标定（Phase 3 实车标定直接参考）；
    - Song, B. (`D-res MPC`, 2026, https://arxiv.org/abs/2607.10243)：低附着极限下基于残差不确定性动态收缩稳定包络并实现 Jetson 100 Hz 实时控制。

---

> *学术规范与 API 合规声明：本执行总纲所列全部文献均通过 `Scientific Literature` 插件（`literature-search-openalex` 与 `literature-search-arxiv`）官方 API 检索核验，零虚构引用。数据检索遵循 [OpenAlex CC0](https://openalex.org/) 与 [arXiv API Terms of Use](https://info.arxiv.org/help/api/index.html)（Thank you to arXiv for use of its open access interoperability）。*
