# 近五年（2022–2026）具身世界模型与移动机器人文献深度复盘：既有四方向盲区审计、遗漏场景补全与立项重构报告

> [!IMPORTANT]
> **审计定位与核验标准（2026-12-20 · Carbon 深度复盘版）**
> - **研究者**：张方宇（Zhang Fangyu, NUS MSc in Computer Engineering）｜ **导师**：`Dr. Xu Yuecong`（NUS ECE & NUS Calibur Robotics Staff Supervisor）
> - **审计范围**：对前序工作（`01`–`09` 调研文档与 `MSc_Research_Proposal_DrXu_v4.pptx` 汇报稿）进行不留情面的顶会审稿人级（`IEEE T-RO` / `IJRR` / `Science Robotics` / `RSS` / `CoRL` / `ICRA` / `IROS` / `IEEE RA-L` / `NeurIPS` / `ICLR`）全面重审。
> - **文献与代码证据底座**：
>   1. **近五年（2022–2026）双库系统拉网**：通过 `Scientific Literature` 插件官方 API（`literature-search-openalex` + `literature-search-arxiv`）定向扫描 `T-RO`、`IJRR`、`Science Robotics`、`RA-L`、`RSS`、`CoRL`、`CVPR`、`ICCV`、`NeurIPS`、`ICLR` 等顶刊顶会近五年高引基石与前沿文献，并完整拉取 **`Dr. Xu Yuecong`（OpenAlex Author ID: `A5046490305`）2022–2026 年全部 40 条发表记录** 及 NUS MSc CEG 课题册 **`SN 106`–`SN 113`** 原文。
>   2. **24 篇代表论文全文逐页核验（`[FULLTEXT-VERIFIED]`）**：直接下载并拆解 24 篇关键论文全文（含前序被引核心论文与 2022–2026 顶会标杆），核对每一篇的传感器假设、算法真身、控制频率、硬件平台与 `Limitations` 原话；其余全部顶会基石均经 API 元数据与摘要核验（`[ABS-VERIFIED]`），**零虚构引用**。
>   3. **三大兄弟工程仓库与个人简历代码级对齐**：逐文件核对 `27_sim`（`control.md`、`spin_lead.md`、`envelope.py`、`faults.py`、`FW_SYNC.md`）、`27_nav_software`（`Point-LIO` + Gazebo Harmonic + `Nav2`）、`27_aimbot_software`（C++17 独立双轴云台 `YOLO -> 11-state EKF -> TinyMPC`）以及个人简历中的 `STM32H723` 舵轮防侧滑/省功率控制与外骨骼在线贝叶斯自适应经历。
> - **硬性红线遵守**：① 不做轮腿平衡/步态 RL；② 绝不绑定任何 RoboMaster 比赛规则（弹丸、装甲板、血量、增益区）；③ 不将固定约 248 mm 低矮舵轮底盘（`INFANTRY_3`）夸大为“可变构型/变形机器人”。

---

## 一、 全局总诊断：前序总结（`08` / `09` / `v4.pptx`）的六大系统性局限与硬伤

前序工作（Neon 阶段）完成了“从纯公式推演转向按 A/B/C/D 场景组织汇报”的初步搭建，但站在近五年（2022–2026）机器人顶会 Area Chair 的视角并逐篇核对论文全文后，现有框架存在 **六个极其关键的盲区、事实失真与战略错配**。如果不提前捅破这六层窗户纸，无论在同 `Dr. Xu Yuecong` 的深度讨论中，还是在 2027 年正式投稿时，都会踩到大雷。

### 硬伤 1：严重的“arXiv 近因偏差（Recency Bias）”，丢掉了 2022–2025 年真正定规矩的顶刊顶会基石与标准开源基准
- **病灶表现**：`MSc_Research_Proposal_DrXu_v4.pptx` 第 9 页列出的 19 篇代表性论文中，**18 篇高度集中在 2026 年 3–12 月刚挂上 arXiv 的预印本**（多篇尚未经过同行评审、引用数为 0）。这种“按 `submittedDate` 倒序抓最新词条”的检索方式，导致前序视野缺失了 **2022–2025 年发表在 *Nature*、*Science Robotics*、*IEEE T-RO*、*IJRR*、*RSS*、*CoRL*、*CVPR* 上真正奠定问题定义与评测标准的必引坐标**：
  - **世界模型机器人底座**：漏掉了 `DreamerV3`（*Nature* 2025, 3271 引）、`DayDreamer`（*CoRL* 2023, 712 引，真机世界模型在线学习开山基石）、`Navigation World Models (NWM)`（*CVPR* 2025, 533 引，FAIR/LeCun 团队视觉导航世界模型基准）、ETH Hutter 组 `Robotic World Model (RWM)`（2025, `arXiv:2501.10100`，神经物理仿真器标杆）、`Causal World Modeling for Robot Control`（*RSS* 2026, 725 引）以及机器人学习世界模型权威综述 `Hou et al.`（*IJRR* 2026, `10.1177/02783649261488980`, 103 引）。
  - **方向 A（高速摩擦极限与越野动力学）**：漏掉了 Scaramuzza 组 *Science Robotics* 2023 `Reaching the Limit in Autonomous Racing`（441 引）与 *IEEE RA-L* 2026 `Learning on the Fly`（**仅需 5 秒在线适应气动与模型失配**）、MIT Jonathan How 组 *IEEE T-RO* 2024 `EVORA`（110 引，分离摩擦偶然不确定性与认知 OOD 不确定性的黄金基线）、CMU `TartanDrive 2.0`（*ICRA* 2024）、*RSS* 2023 `TerrainNet`（131 引）与 `Wild Visual Navigation`（155 引）、CMU Shi Guanya 组 `AnyCar to Anywhere`（*ICRA* 2025, 44 引）以及 `Deep Dynamics`（*RA-L* 2024, 92 引）。
  - **方向 B（动态交互与遮挡导航）**：漏掉了 `SCAND`（*RA-L* 2022, 319 引）、*IJRR* 2024 社交导航综述 `Singamaneni et al.`（231 引）、ROS 2 + Gazebo 标准行人交互仿真器 **`HuNavSim`**（*RA-L* 2023, 68 引）、多伦多大学双层优化 MPC 标杆 **`SICNav`**（*IEEE T-RO* 2024, 68 引）及其残差强化学习升级版 **`DR-MPC`**（*IEEE RA-L* 2025）。
  - **方向 C（未知空间探索）**：漏掉了 DARPA SubT 冠军总结 **`CERBERUS`**（*Science Robotics* 2022, 401 引）、SubT 极端环境 SLAM 权威综述 **`Ebadi et al.`**（*IEEE T-RO* 2023, 400 引）、*IEEE T-RO* 2023 `Active SLAM Survey`（530 引）、CMU 张佳鹏组 **`TARE`**（*Science Robotics* 2023, 130 引，自带开源 3D LiDAR 轮式车探索仿真基准！）、港科大/中山大学 **`FAEL`**（*RA-L* 2023, 129 引）与 **`FALCON`**（*IEEE T-RO* 2024, 106 引）。
  - **方向 D（非合作博弈与闭环压力测试）**：漏掉了周界防卫经典 **`Velhal et al.`**（*IEEE T-RO* 2022, 71 引——正是 `CARE` 全文对比的核心基线 `DMRST-MTA`！）、多机抗干扰主动追踪 **`Zhou & Kumar`**（*IEEE T-RO* 2023, 65 引）、CMU 赵鼎组安全关键场景生成权威综述 **`Ding et al.`**（*IEEE T-ITS* 2023, 480 引）、闭环神经仿真器 **`UniSim`**（*CVPR* 2023, 536 引）与 **`KING`**（*ECCV* 2022, 213 引）、博弈交互预测 **`GameFormer`**（*ICCV* 2023, 363 引），以及**近五年最贴近你双车实机配置的真车追逃论文**：**`Gonultas & Isler`**（*IROS* 2025 Oral, `arXiv:2405.05372`）与 UC Berkeley **`Bajcsy, Loquercio, Kumar & Malik`**（`arXiv:2308.16185`）。

---

### 硬伤 2：“泛世界模型标签滥用”与全文事实失真（4 个一旦被导师深问就会当场卡壳的雷区）
经逐页核验 24 篇论文全文（`[FULLTEXT-VERIFIED]`），`v4.pptx` 中被摆在“世界模型核心角色”位置的多篇代表作，**不仅完全没有训练神经网络世界模型，甚至其真实任务假设与 PPT 上的描述截然相反**：

| 被误标/失真论文 | `v4.pptx` 中的现有表述 | 全文逐页核验揭露的真实内幕（`[FULLTEXT-VERIFIED]`） | 汇报与立项风险 |
| :--- | :--- | :--- | :--- |
| **`CoSeek`**<br>(`arXiv:2612.18679`) | 列为 **方向 D（多智能体对抗交互）第 1 篇**，用于支撑“对手意图未知且会实时响应或变向诱骗；世界模型在遮挡期预测目标多模式动向” | 全文 `Sec. III-A` 原话：**`"The targets are assumed stationary"`（搜索目标是完全静止的物体！）**。算法用 VLM 场景分类 + LLM 常识关联分 + 广义贝叶斯对数几率更新区域状态（`TSR`），**零移动对手、零博弈对抗、零动力学世界模型**。 | 把“多机找静止椅子/消防栓”当成“多机对抗变向诱骗对手”的头号文献，一旦导师点开摘要或问目标运动模型，直接构成硬伤。 |
| **`CARE`**<br>(`arXiv:2611.40618`) | 列为 **方向 D 第 2 篇**，支撑“遮挡与通信受限下预测目标多模式反应并协同拦截” | 全文 `Sec. II-A` 明确四大强假设：① **全平面无任何障碍物与视线遮挡**；② 防守者被严格限制在一维圆弧边界 $\partial\mathcal{T}$ 上切向移动；③ **`"Intruders neither react to the defenders nor cooperate"`（入侵者沿出生时固定的径向直线匀速运动，完全不反应）**；④ 探测半径 $r_d$ 内**零噪声、零漏检、零碰撞**，且全算法是 **17 行纯几何解析公式（零神经网络、零学习型世界模型）**。 | `CARE` 是极好的“零通信几何分配启发式基线”，但绝不能包装成“遮挡下预测对手意图的世界模型”。 |
| **`EleNav`**<br>(`arXiv:2612.07016`) | 列为 **方向 B（动态交互导航）第 1 篇**，支撑“世界模型联合预测不同自车动作会如何影响周围动态体的未来运动” | 全文 `Sec. IV` 原话：**`"The policy` $\pi_\theta$`, the only learned component"`（全系统唯一学习模块只是模仿学习策略 $\pi_\theta$！）**。它所谓的 `Code World Model` 在训练期是离线生成仿真行人轨迹的 Python 剧本程序，在部署期（`Sec. IV-C`）只是**手写匀速直线外推 $\hat{p}_j(\tau) = p_j + v_j \tau$ + 5 档固定速度缩放碰撞几何校验（`×1, ×0.6, ×0.3, stop, back-off`）**；且 480 个真实轨迹回放测试明确注明 **`"never give way to the robot"`（行人根本不与机器人交互反应）**！ | 如果 `Dr. Xu Yuecong`（做 `SN 106` 反应式世界模型的行家）问你：“`EleNav` 的世界模型是怎么建模行人对机器人的反应式让路的？”，按 PPT 讲就会当场露怯。 |
| **`OcclusionCBF`** (`2609.06342`) / **`Battery-Aware RL`** (`2609.37316`) / **`DRL-Guided MPC`** (`2607.20973`) | 均与世界模型混列于 `v4` Slide 4–9 的“核心问题与世界模型角色”对应文献中 | `OcclusionCBF` 的遮挡预测只是**已知最大速度上界 $\bar{v}_o$ 的多面体几何膨胀 + Backup CBF QP**；`Battery-Aware RL` 是**无模型 RL（辨识电池压降写进仿真器）**；`DRL-Guided MPC` 是**无模型 SAC 提供参考 + 单轨解析动力学 NMPC**。 | 这三篇都是极佳的**物理场景锚点与控制/安全基线**，汇报时必须坦诚点明：“它们定义了高价值物理场景与控制基线，但尚未引入在线自适应潜世界模型——这正是我们的切入点”。 |

---

### 硬伤 3：对真世界模型代表作的“传感器前提、控制频率与适应时间尺度”把关不严
即便在真正使用了学习型世界模型的论文中，前序总结也忽略了几个决定**你的硬件能不能跑通**的致命细节：
1. **`Feel-WM`（`arXiv:2609.19863`）`[FULLTEXT-VERIFIED]` 不能直接套在 `INFANTRY_3` 上**：
   - 全文 `Sec. III-B` 与 `Sec. IV-D` 显示：`Feel-WM` 的核心输入是 **前视双目相机（`ZED 2i`）经冻结 `DINOv2 ViT-B/14` 提取的 256 个视觉 patch tokens**（用本体感受向量做 FiLM 调制），输出目标是向一张**目标图像（Goal Image）**对齐；它在部署期**不做任何在线自适应**（需提前采 `<1 小时` 真车越野数据离线微调），且机载 Jetson AGX Orin 上 CEM 每次仅评估 16 条候选轨迹、**重规划周期长达 `0.8 s`（`1.25 Hz`）**！
   - **平台冲突**：你的高机动舵轮车 `INFANTRY_3` **目前既没有相机也没有激光雷达**，且敏捷底盘防侧滑与功率控制需要 **50–200 Hz** 的控制频率，`1.25 Hz` 的视觉选路器根本救不了高速侧滑！
2. **`PIA`（`arXiv:2610.26757`）`[FULLTEXT-VERIFIED]` 并非“真车跑几秒的毫秒级 TTA”**：
   - 全文实验表揭示：`PIA` 在全尺寸赛车上需要 **渐进式 4 个阶段累计约 44–45 分钟（Stage `s4`）的真实赛道数据**，与 `36M` Assetto Corsa + `3M` ODE 仿真样本混合训练（采样权重 $\alpha$ 从 $1.0$ 退火至 $0.5$）。
   - 更重要的是，`PIA` 全文 `Sec. VIII Limitations` 亲口写出了三个它没解决的痛点：① 融合复杂机载感知（图像/LiDAR）；② **存在赛道对手等强外源随机性（`"strong exogenous stochasticity, such as opponents on track"`）**；③ 在线适应过程中的安全包络保障。这恰好为我们指明了超越 `PIA` 的突破口！
3. **`TERRA`（`arXiv:2610.38657`, CoRL 2026）`[FULLTEXT-VERIFIED]` 的特权奖励陷阱**：
   - `TERRA` 用 LoRA 在线微调世界模型 + 奖励梯度加权动力学损失 $\|\nabla_{o_{t+1}} R_{\text{task}} \odot (\hat{o}_{t+1} - o_{t+1})\|_2^2$ 非常漂亮，但全文 `Sec. 6 Limitations` 坦承：**它假设部署期机载可直接计算并求导真实任务奖励 $R_{\text{task}}$**（且真机 ERNEST 是一台带 4 个六维力/力矩轮系传感器、运行在 `2 Hz` 慢速蠕行爬坡的 75 kg 星球车）。若迁移到高速轮式车，必须把“特权奖励梯度”替换为**纯机载自监督物理风险/跟踪残差敏感度**。
4. **`ISP-Dyn`（`arXiv:2611.27932`）`[FULLTEXT-VERIFIED]` 的离线圈间更新与单轨局限**：
   - 全文 `Sec. IV-C` 与 `Sec. VII` 明确指出：`ISP-Dyn` 是跑完一圈采集数据后离线执行 $R=6$ 轮 `Ipopt NLS + Sparse GP` 块坐标交替优化（文末 `Future Work` 才计划扩展到流式在线学习），且只针对 **3 kg 1/10 Ackermann 单轨自行车模型**，完全没有涉及 **4WID-4WIS 舵轮 8 电机过驱动力分配与功率限幅耦合**。

---

### 硬伤 4：`v4.pptx` 至今残留严重的仿真平台张冠李戴，且雪藏了你最稀缺的两大独门工程壁垒
1. **`v4.pptx` Slide 6 与 Slide 7 的硬伤未除**：尽管 `09` 阅读指南文字里已经意识到 `27_sim` 不适合方向 B/C，但核查 `MSc_Research_Proposal_DrXu_v4.pptx` XML 原文可见，**Slide 6（方向 B）和 Slide 7（方向 C）的第 3 节正文依然白纸黑字写着 `▪ 仿真平台（27_sim）：搭建带固定墙体/拐角/窄门的室内通道...` 和 `▪ 仿真平台（27_sim）：程序化生成多种未知走廊、房间与随机杂乱障碍地图...`**！实际上 `27_sim` 只有 2D 射线距离与平面状态，**完全没有 3D `Livox Mid-360` 点云、RGB-D 相机、反应式行人模型与随机多房间三维建筑生成器**（这些能力实际位于 `27_nav_software` 的 Gazebo Harmonic + `ros2_livox_simulation` 或开源 `HuNavSim` / `TARE` / Isaac Sim 中）。
2. **你简历与代码库中最硬核的三大独有资产被严重低估或雪藏**：
   - **独门资产 ①（来自简历 + `27_sim/docs/archive/spin_lead.md`）**：你本人亲手编写了 `STM32H723 + FreeRTOS` 舵轮底盘固件（优劣弧翻转、运动过渡状态机防高速侧滑、等价正面切换节省功率），且 `27_sim` 代码库中已经实测揭示了两个**极具发表价值的真实非线性物理现象**：
     1. **旋转-平移同时进行（`spin_translate`）时的 `6°–32°` 轨迹偏航（“走斜线”）**：由 `GM6020` 舵向电机干摩擦死区相位滞后与 `75–90 W` 总功率二次缩放在四轮间非均匀耦合引起；
     2. **退出超电爆发瞬间高达 `−430 W` 的再生制动反充功率尖峰**，以及 **8 电机控制 3 平面自由度（5 个冗余自由度！）在单轮打滑或电机退化时的内力打架**。
     - 前序 `v4` Slide 5 把这些极具特色的硬核物理问题泛化成了“铺块地毯绕圈”，丢掉了你最大的工程护城河！
   - **独门资产 ②（`27_aimbot_software` 独立双轴云台主动视觉栈）**：在整个 `v4.pptx` 的 A/B/C/D 四个方向里，你在 Jetson Orin NX 上已经跑通的 **`YOLO -> 11-state EKF -> TinyMPC` 高带宽独立双轴云台视觉追踪系统几乎完全隐身**！而在学术界，绝大多数轮式 UGV 的相机都是死死固连在底盘上的，**“全向/高机动底盘 + 独立双轴高速云台解耦视运动控制（Active Sensorimotor Coordination）”** 恰恰是一片极易出彩的蓝海（详见第四章 Direction E）。
   - **独门资产 ③（`27_sim` M4 已建好的 `nus2026_bt` 容器桥 + `swervesim/faults.py` 4 类故障注入 + `.rmrec` 确定性回放）**：这是现成的“真机 ROS 2 自主栈闭环压力测试台”，比硬蹭自动驾驶 `Waymo/nuPlan` 数据集自然百倍。

---

### 硬伤 5：从 `06`/`07` 演进到 `v4` 时“过度去耦合”，把最具顶会辨识度的交叉空白拆散成了四个拥挤红海
- 2022–2026 年的顶会审稿现实是：**单一维度的经典场景已经高度内卷**：
  - 只做“单车在平坦赛道辨识轮胎摩擦系数” $\rightarrow$ F1TENTH 社区五年发了 50+ 篇（`Deep Dynamics`、`LLA-MPC`、`On-Track SysID in Under a Minute`、`ISP-Dyn`）；
  - 只做“室内走廊人群避障” $\rightarrow$ 社交导航社区五年发了 100+ 篇（`SCAND`、`SACSoN`、`SICNav`、`DR-MPC`）；
  - 只做“干净点云下的未知隧道/室内探索” $\rightarrow$ 高斯/港科大/CMU 卷到了极致（`TARE`、`FAEL`、`FALCON`、`EPIC`）；
  - 只做“空旷无障碍场地的 1v1 追逃或圆周拦截” $\rightarrow$ 微分博弈与无人机社区已经做透（`Velhal T-RO'22`、`Gonultas IROS'25`、`AgilePE RA-L'26`）。
- **真正的顶会破局点恰恰在“双物理约束交叉口”**（如：**过驱动 8 电机动力学 $\times$ 功率缓冲/局部故障持续适应**；或 **机载局部视场 + 障碍物遮挡 $\times$ 有限爆发能量预算的非合作博弈**；或 **独立云台主动注视 $\times$ 高机动底盘遮挡追踪**）。`v4` 为了方便向导师做初步科普做成了四个平行单维卡片是可以理解的，但你心里必须清楚：**定题时绝不能只选一个单薄的平庸子场景，而要选“别人受限于硬件或假设没法做、而你的平台天然具备”的交叉点**。

---

### 硬伤 6：只盯住了 `Dr. Xu Yuecong` 的 `SN 106`（游戏 NPC），却漏掉了他 2022–2026 年发顶刊最多的另外两大主力支柱！
前序报告几乎只把导师对齐建立在 `SN 106`（腾讯合作游戏世界模型）和泛泛的“TTA”三个字母上。当我们拉出 `Dr. Xu Yuecong` 近五年全部 40 条发表记录与全部 8 个 MSc 课题（`SN 106`–`SN 113`）后，才发现之前漏掉了他极其重要的**多变量传感器时空图 + 机器持续故障诊断（`TPAMI 2026` + `MSSP 2025 EverAdapt`）**、**恶劣/遮挡环境下 3D 点云多模态自适应（`ICCV'23` / `ICRA'24` / `ECCV'24` / `IROS'25` / `2× RA-L'25`）** 以及 **Calibur Robotics 负载与能耗约束运动规划（`SN 110/111`）**！

---

## 二、 导师（`Dr. Xu Yuecong`）2022–2026 真实学术版图与你个人背景的精准碰撞

通过 `literature-search-openalex` 检索 `Dr. Xu Yuecong`（`A5046490305`）2022–2026 年代表作并交叉核对 `MSc_CEG_Project_Proposals_Term_2610.pdf`（第 112–119 页），导师的真实研究基因由**三大硬核支柱**构成，每一条都与你的既有工程履历有比之前深得多的连接方式：

### 支柱 I：多变量传感器时空图建模与动态工况/机器故障下的“无遗忘持续自适应”（最被前序忽视的金矿！）
- **导师近五年核心代表作（均经 OpenAlex / arXiv 核验）**：
  1. **`GAP-STGNN`（*IEEE TPAMI* 2026）** `[ABS-VERIFIED]`：Wang, Y., Wu, M., **Xu, Y.**, Yang, J. et al., *Gaussian Adaptive Patching Powered Fully-Connected Spatial-Temporal Graph for Multivariate Time-Series Data* ([DOI: 10.1109/tpami.2026.3693569](https://doi.org/10.1109/tpami.2026.3693569)) —— 解决多传感器高频时间序列中**“不同传感器在不同时刻（Different-Sensors-at-Different-Times）”的异步跨通道物理耦合**（前序工作 `FC-STGNN`, *AAAI* 2024 已获 **239 次引用**；另有 `SEA++` / *AAAI* 2023 多传感器域对齐与 `arXiv:2406.08765` 边缘设备时序模型知识剪枝）。
  2. **`EverAdapt`（*Mechanical Systems and Signal Processing*, JCR Q1 顶刊, 2025, 24 引）** `[FULLTEXT-VERIFIED]`：Edward, Ragab, M., Wu, M., **Xu, Y.** et al., *EverAdapt: Continuous adaptation for dynamic machine fault diagnosis environments* ([arXiv:2407.17117](https://arxiv.org/abs/2407.17117) / [DOI: 10.1016/j.ymssp.2025.112317](https://doi.org/10.1016/j.ymssp.2025.112317)) —— 全文精读揭示：针对机电系统在运行工况负载连续漂移（如 `0 HP -> 1 HP -> 2 HP -> 3 HP`）时的模型失效与**灾难性遗忘（Catastrophic Forgetting，旧 TTA 方法遗忘率高达 28%–35%）**，提出 `Continual Batch Normalization (CBN)` + 极小代表性源域回放缓冲 + 变换一致性正则，实现跨工况的持续适应且不丢失历史工况能力！
- **与你简历及方向 A 的惊人化学反应**：
  - 你的 `INFANTRY_3` 舵轮底盘拥有 **8 个独立电机（4 驱动轮 + 4 转向舵）+ 6 轴 IMU + 超级电容功率链路**，天然产生 **20+ 通道 200 Hz–1 kHz 强耦合多变量时间序列**（例如左前舵角滞后 15 ms 会在 30 ms 后引发右后驱动轮电流突增与横摆角速度漂移——正是 `GAP-STGNN` 所建模的“不同传感器跨时刻耦合”！）；
  - 当车辆在 **高摩擦地砖 $\rightarrow$ 低摩擦湿滑垫 $\rightarrow$ 斜坡/载重变化 $\rightarrow$ 某轮限扭/舵偏退化 $\rightarrow$ 回到地砖** 之间连续切换时，普通在线微调世界模型会立刻**遗忘地砖动力学**（改坏原有参数），而把 `Dr. Xu Yuecong` 的 **`EverAdapt` 防遗忘持续自适应 + 多传感器时空图编码器** 引入 **过驱动轮式机器人潜空间动力学世界模型**，既能跟你在简历里的 **华西-商汤外骨骼 23 分钟在线参数自适应** 和 **`nRF5340` 1 ms 边缘时序推理** 完美串成一条线，又能直击导师刚发 `TPAMI 2026` 的心头好！

### 支柱 II：3D 激光点云与多模态感知在恶劣/退化/遮挡环境下的持续测试期自适应（Continual TTA / UDA）
- **导师近五年核心代表作**：
  1. **`Multi-Modal Continual TTA`（*ICCV* 2023, 60 引）** `[ABS-VERIFIED]`：Cao, H., **Xu, Y.** et al. ([DOI: 10.1109/iccv51070.2023.01724](https://doi.org/10.1109/iccv51070.2023.01724)) & **`Reliable Spatial-Temporal Voxels`（*ECCV* 2024, 16 引）** ([DOI: 10.1007/978-3-031-73390-1_14](https://doi.org/10.1007/978-3-031-73390-1_14)) —— 3D 点云 + 图像在动态变化环境下的持续测试期自适应与可靠时空体素构建。
  2. **`MoPA`（*ICRA* 2024, 33 引）** `[ABS-VERIFIED]` ([DOI: 10.1109/icra57147.2024.10610316](https://doi.org/10.1109/icra57147.2024.10610316))、**`Overlap-Aware 3D UDA`（*IROS* 2025）** ([DOI: 10.1109/iros60139.2025.11246725](https://doi.org/10.1109/iros60139.2025.11246725)) 与 **两篇 *IEEE RA-L* 2025**（对抗攻击下鲁棒 3D 点云域自适应 [DOI: 10.1109/lra.2025.3619750](https://doi.org/10.1109/lra.2025.3619750)；增量 3D 点云分割 `ProtoGuard-Guided PROPEL` [DOI: 10.1109/lra.2025.3619793](https://doi.org/10.1109/lra.2025.3619793)）。
  3. **恶劣光照与视线遮挡重建**：*IJCV* 2023 暗光环境视觉基准 ([DOI: 10.1007/s11263-023-01932-5](https://doi.org/10.1007/s11263-023-01932-5)) 与 2026 单光子 LiDAR 被遮挡隐藏场景重建 ([arXiv:2610.01206](https://arxiv.org/abs/2610.01206))；外加 *ICLR* 2024 **无目标域标签条件下如何在线评估自适应模型可靠性**（[arXiv:2305.18712](https://arxiv.org/abs/2305.18712), 33 引）。
- **对方向 B / C / E 的战略启示**：如果你做带 `Livox Mid-360` + 相机的哨兵平台（`SENTRY_1`），千万不要只做“干净明亮房间的纯几何探索”——一旦引入 **跨模态退化（如暗光/强眩光相机失效、玻璃长廊/烟雾水雾点云噪点、遮挡时空体素置信度估计）下的世界模型在线自适应**，就立刻从一个“和导师主业无关的传统导航课题”变成了导师最擅长指导并改论文的强项领域！

### 支柱 III：可控反应式世界模型、长时序交互一致性与负载/能耗感知的移动机器人规划（MSc 课题册 `SN 106`–`SN 113` 原文核验）
核对 `MSc_CEG_Project_Proposals_Term_2610.pdf` 原文，`Dr. Xu Yuecong` 本学期名下共有 8 个课题，其中与具身世界模型和机器人直接相关的核心信息有两点：
1. **`SN 106`（`Reactive World Models for Controllable NPC Behaviour in Games`）& `SN 108`（`Consistency in World Models`）**：
   - `SN 106` 原文核心目标：**`"model player control signals and NPC behaviour control signals separately, improving the controllability, stability, and interpretability of interactive world generation... chase, evade, defend, attack, patrol, or cooperate"`**（将自车控制信号与他车高级行为指令 `追击/规避/防守/巡逻/协作` 解耦建模，分析世界模型对双方控制信号的响应可控性与稳定性）。
   - `SN 108` 原文核心目标：解决长时序连续交互中的 **时间一致性、空间一致性与交互一致性（temporal, spatial, and interaction consistency）**，明确点名探索 `memory mechanisms, state representations, trajectory constraints, feature alignment, or consistency losses`。
2. **`SN 110 & SN 111`（`Load-Aware Route Planning and Motion Simulation ... in Obstacle-Rich Environments`，明确标注面向 `NUS Calibur Robotics`！）**：
   - *(注：严格遵守我们的红线，我们**绝不选轮腿步态控制 RL**)*，但必须敏锐捕捉导师在 `SN 110/111` 原文中流露出的 **Calibur 机器人课题审美**：导师高度关注 **物理负载/动力学状态如何显著改变机器人的能耗（energy consumption）、稳定性（stability）、动作可行边界以及上层路径/机动策略选择（route & motion strategy selection based on distance, energy, time, and risk）**，且明确认可 **100% 基于 MuJoCo / Isaac Sim / Gazebo 构建高水平物理仿真与分析系统**！这说明你在方向 A 与方向 D 中引入 **“功率上限 + 超级电容缓冲能量预算 + 载重/摩擦约束改变上层机动决策”**，百分之百符合他对 Calibur 平台科研化的预期！

---

## 三、 既有四大方向（A / B / C / D）近五年（2022–2026）深度复盘、遗漏场景与重构方案

下面按 **① 近五年顶会谱系补全 $\rightarrow$ ② 前序遗漏的高价值真实场景 $\rightarrow$ ③ 现有方案隐藏坑点纠偏 $\rightarrow$ ④ Robotics Literature Matrix** 逐一解剖四个方向。

---

### 3.1 方向 A：单车动力学、摩擦极限与能量/执行器约束下的预测控制与在线适应

#### （1）近五年（2022–2026）顶会真实演进脉络（补齐前序断代）
近五年轮式移动机器人在“突破纯运动学控制、走向物理极限与复杂地面”上经历了四代清晰跃迁：
1. **第一代（2022–2023）：自监督牵引力/可通行性代价图（Costmap / Point-Estimate Traction）**
   - `WayFAST`（*IEEE RA-L* 2022, 119 引）用相机/深度自监督预测线速度与角速度牵引系数（滑移率代理）；CMU `How Does It Feel?`（*ICRA* 2023 / `arXiv:2209.10788`）与 `TartanDrive 2.0`（*ICRA* 2024, `2402.01913` `[FULLTEXT-VERIFIED]`）通过 IMU 垂向振动、轮速与视觉跨模态自监督学习地形粗糙度；ETH `Wild Visual Navigation`（*RSS* 2023, 155 引）与华盛顿大学 `TerrainNet`（*RSS* 2023, 131 引）实现在线快速可通行性估计。
2. **第二代（2023–2024）：极限操控下的最优控制 vs. RL 之争，以及双重不确定性量化**
   - 苏黎世大学 Scaramuzza 组在 *Science Robotics* 2023 发表里程碑论文 `Reaching the Limit in Autonomous Racing: Optimal Control versus Reinforcement Learning`（441 引），指出 RL 赢在利用长时价值处理未建模非线性，而 MPC 赢在显式约束但受困于模型失配；
   - MIT Jonathan How 组在 *IEEE T-RO* 2024 发表 **`EVORA`**（`2311.06234` `[FULLTEXT-VERIFIED]`, 110 引），用证据深度学习（Dirichlet 分布 + Normalizing Flow 潜特征密度 + 闭式 `UEMD²` 损失）同时分离**地面摩擦的偶然不确定性（用左尾 `CVaR` 最坏期望牵引力做 MPPI 前向推演）**与**未见地形的认知 OOD 不确定性**；弗吉尼亚大学 `Deep Dynamics`（*RA-L* 2024, 92 引）用物理约束神经网络辨识 Pacejka 魔术公式轮胎参数。
3. **第三代（2025–2026 初）：神经物理世界模型（Neural Simulator）与秒级在线动力学自适应**
   - ETH Marco Hutter 组提出 **`Robotic World Model (RWM)`**（2025, `arXiv:2501.10100` `[FULLTEXT-VERIFIED]`）：纯自回归神经网络世界模型在 GPU 上充当快速鲁棒物理仿真器训练策略并零样本上真机；
   - CMU Shi Guanya 组提出 **`AnyCar to Anywhere`**（*ICRA* 2025, 44 引）：跨车型尺寸与地面摩擦的通用Transformer动力学模型与在线适应；
   - Scaramuzza 组提出 **`Learning on the Fly`**（*IEEE RA-L* 2026, `arXiv:2508.21065` `[FULLTEXT-VERIFIED]`, 41 引）：将参数化物理模型与残差神经网络放进**可微仿真（Differentiable Simulation）**做联合在线学习与短期解析策略梯度更新，**真机仅需 5 秒在线飞行交互即可适应强风扰动、负载偏移与高达 50% 的执行器效率衰减**！
4. **第四代（2026 最新）：仿真先验潜世界模型 + 任务/物理结构化部署期适应**
   - `Verti-WM`（`2609.23118` `[FULLTEXT-VERIFIED]`，在潜世界模型中嵌入物理先验解码器，加速 56 倍）、`Feel-WM`（`2609.19863` `[FULLTEXT-VERIFIED]`）、`PIA`（`2610.26757` `[FULLTEXT-VERIFIED]`）、`TERRA`（*CoRL* 2026, `2610.38657` `[FULLTEXT-VERIFIED]`）、`ISP-Dyn`（`2611.27932` `[FULLTEXT-VERIFIED]`）。

#### （2）前序方向 A 严重遗漏的三大高价值真实场景（比“铺地毯绕桩”深刻得多！）
1. **遗漏场景 A-New-1：过驱动四轮独立转向/驱动（4WID-4WIS 舵轮）移动机器人在“局部执行器退化/舵角滞后 + 左右非对称路面附着（Split-$\mu$ / 单轮打滑）”下的在线容错与力分配自适应**
   - **真实工业与野外大场景**：重载全向/舵轮仓储 AGV（如海康/极智嘉/港口多轴舵轮平板车）、核电/矿井巡检车、特种救援移动平台。这类底盘是典型的**强过驱动系统（`INFANTRY_3` 用 8 个电机控制平面 $v_x, v_y, \omega$ 共 3 个自由度，存在 5 个冗余自由度！）**。
   - **核心科学痛点**：一旦单侧车轮压上油污/积水（Split-$\mu$ 非对称摩擦）、搬运偏心重物导致四轮垂向载荷 $N_i$ 不均，或者某一个转向舵机发热退化/零偏漂移/限流降额（4WID 容错控制是 `IEEE TVT` / `TTE` / `TIM` 近五年大热门：`Zhang et al.` *TVT* 2023 cit=109；`Lu et al.` *TVT* 2023 cit=52；`Dai et al.` *TIM* 2024 cit=38），传统对称逆运动学控制链会让四个轮子**互相较劲搓地（Internal Force Fighting）**，瞬间触发总功率饱和并产生剧烈横摆失稳！
   - **为什么它是你的王牌**：① 100% 契合你的 `INFANTRY_3` 硬件与 `27_sim`；② **无需破坏真车**——在实车软件层限制某一轮最大电流 40% 或注入 8° 舵角偏置 + 地面半边铺低摩擦 PVC 膜，就能做出极其干净、安全、可重复的“工况突变 + 故障容错在线适应”实验；③ 直接命中 `Dr. Xu Yuecong` 的 **`TPAMI 2026 GAP-STGNN`（8 电机传感器时空图）+ `MSSP 2025 EverAdapt`（动态机器故障/工况无遗忘持续适应）**！
2. **遗漏场景 A-New-2：全向车“高速平移耦合自旋/急变向机动（ Coupled Spin-Translation）”与“双向瞬态功率/超级电容能量缓冲（含再生制动尖峰）”前瞻控制**
   - **代码级实证依据**：在你的 `27_sim/docs/archive/spin_lead.md` 与 `swervesim/envelope.py` 中，团队已经用 1 kHz 物理仿真发现了传统控制器解决不了的硬骨头——高速边平移边旋转或大角度变向时，因 `GM6020` 舵向摩擦死区相位滞后与 `75–90 W` 总功率二次缩放在 4 驱动+4 转向电机间非线性抢占功率，底盘会出现 **6°–32° 的系统性轨迹偏航（“走斜线”）**；而在超电释放后切回功率受限瞬间还会爆出 **`−430 W` 再生制动功率尖峰**！
   - **学术升华**：传统单轨赛车论文（`PIA`、`ISP-Dyn`、`Deep Dynamics`）全部是 **Ackermann 自行车模型（不能横向蟹行、不能边走边转、无全局电功率总线耦合与超电缓冲状态 $E_{\text{buf}}$）**！把“过驱动全向动力学 + 双向功率/能量缓冲动态”放进半参数化潜世界模型做前瞻 MPPI / 残差策略优化，在学术上具有极强的不可替代性（且完美呼应导师 `SN 110/111` 的能量-负载-机动耦合思想）。
3. **遗漏场景 A-New-3：用 GPU 可微潜世界模型充当“毫秒级神经接触物理代理（Neural Physics Surrogate）”并实现 5 秒级在线适应**
   - `27_sim` 目前用 Python 调 1 kHz MuJoCo + 固件循环，单核吞吐仅 **`~220 control steps/s`**，无法在机载 Jetson 上直接用 MuJoCo 做实时 MPPI 多轨迹并行采样，大规模 RL 训练也偏慢。借鉴 ETH `RWM`（`2501.10100`）+ `Verti-WM`（`2609.23118`，比物理仿真快 56 倍）+ Scaramuzza `Learning on the Fly`（`2508.21065`，**5 秒在线适应**），把 `27_sim` 蒸馏成 **可微半参数化世界模型**，既能在机载 Orin NX 上以 100 Hz 并行推演上千条轨迹，又能在实车遭遇摩擦/负载/故障突变后 **3–10 秒内完成在线残差修正**（彻底摆脱 `PIA` 需要 45 分钟实车采数据的笨重范式！）。

#### （3）方向 A 传感器路线纠偏（汇报前必须拎清！）
- **路线 A-Proprio（纯本体感受，直接上 `INFANTRY_3` 舵轮车，零额外硬件改装）**：输入 8 电机（转速、电流、舵角误差）+ IMU + 超电功率状态历史窗口 $\rightarrow$ 解决**接触发生后的秒级摩擦适应、旋转平移解耦防偏航、功率分配与局部执行器退化容错**（对标 `Learning on the Fly`、`AnyCar to Anywhere`、`ISP-Dyn`、`EverAdapt`）。*注意：纯本体感受无法在压上冰面之前“提前绕开冰面”（`Verti-WM` 全文已证明纯本体在预判前方地形上的局限）。*
- **路线 A-Extero（外感受 + 本体融合，用 `SENTRY_1` 或给 `INFANTRY_3` 加装 1 颗前视 USB/RealSense 相机）**：才能讲 `EVORA` / `Feel-WM` / `Verti-WM` 式的 **“看清前方不同地面材质 $\rightarrow$ 预测压上去会打滑多少 $\rightarrow$ 提前减速或绕行”**。汇报时务必把这两条子线讲清楚，切忌混为一谈！

#### （4）方向 A 近五年核心文献对比矩阵（Robotics Literature Matrix）
| 论文与出处 | 核验状态 | 机器人平台与传感器 | 核心方法 | 关键局限 / 留给你的突破口 |
| :--- | :---: | :--- | :--- | :--- |
| **`Reaching the Limit`**<br>Song et al., *Science Robotics* 2023 (441 引)<br>[DOI](https://doi.org/10.1126/scirobotics.adg1462) | `[ABS-VERIFIED]` | 高速无人机竞速（机载状态估计） | 系统对比极限机动下 Optimal Control/MPC 与 RL 的本质优劣 | 指出 MPC 受困于极限非线性模型失配，而纯无模型 RL 缺在线适应与硬约束保证 |
| **`EVORA`**<br>Cai et al., *IEEE T-RO* 2024 (110 引)<br>[arXiv:2311.06234](https://arxiv.org/abs/2311.06234) | `[FULLTEXT-VERIFIED]` | Clearpath Husky / Spot / RC 车（RGB + LiDAR） | 证据深度学习（Dirichlet + Flow + 闭式 `UEMD²`）量化牵引力偶然/认知不确定性 + `CVaR` MPPI | 仅用简化的单轮/自行车运动学牵引比 $\psi_1,\psi_2$，离线采集 10 分钟建语义高程图，无在线持续动力学修正与功率耦合 |
| **`AnyCar to Anywhere`**<br>Xiao et al., *ICRA* 2025 (44 引)<br>[DOI](https://doi.org/10.1109/icra55743.2025.11128396) | `[ABS-VERIFIED]` | 多尺度 Ackermann 轮式车跨地形敏捷机动 | Transformer 通用车辆动力学模型预训练 + 在线快速适应 | 局限于 Ackermann 转向构型，未建模 4WID-4WIS 八电机过驱动耦合与功率/能量缓冲约束 |
| **`Robotic World Model (RWM)`**<br>Li, Krause & Hutter, ETH 2025<br>[arXiv:2501.10100](https://arxiv.org/abs/2501.10100) | `[FULLTEXT-VERIFIED]` | ANYmal 四足等复杂动力学真机（纯本体历史） | 双自回归神经网络世界模型充当 GPU 神经仿真器 + `MBPO-PPO` 鲁棒策略优化 | 侧重离线/周期性世界模型训练替代慢物理引擎，未结合电机级功率包络与秒级在线故障容错 |
| **`EverAdapt`**<br>Edward, ..., **Xu, Y.** et al., *MSSP* 2025 (24 引)<br>[arXiv:2407.17117](https://arxiv.org/abs/2407.17117) | `[FULLTEXT-VERIFIED]` | 多负载动态旋转机械（高频振动传感器时序） | `Continual Batch Norm` + 源域小回放缓冲 + 变换一致性，防跨工况灾难性遗忘 | 仅用于被动故障分类诊断，尚未闭环嵌入过驱动机器人的动作条件控制世界模型！ |
| **`Learning on the Fly`**<br>Pan, ..., Scaramuzza, *IEEE RA-L* 2026 (41 引)<br>[arXiv:2508.21065](https://arxiv.org/abs/2508.21065) | `[FULLTEXT-VERIFIED]` | 真实四旋翼（强风、偏心负载、单桨效率衰减 50%） | 可微仿真内联合在线更新物理参数 + 残差网络 + 短视界解析梯度微调策略（**5 秒适应**） | 旋翼动力学，无轮地各向异性轮胎摩擦圆饱和与超级电容双向充放电约束 |
| **`Feel-WM`** (`2609.19863`) / **`PIA`** (`2610.26757`) / **`TERRA`** (`2610.38657`) / **`ISP-Dyn`** (`2611.27932`) | `[FULLTEXT-VERIFIED]` | Husky（`1.25 Hz` 相机）/ 全尺寸赛车（45 min 适应）/ 星球车（`2 Hz` 特权奖励）/ F1TENTH（圈间离线） | 见硬伤 3 逐篇拆解 | 均未实现 **50–100 Hz 过驱动全向/舵轮车在“非对称摩擦 + 功率缓冲 + 执行器退化”下的秒级无遗忘在线适应** |

---

### 3.2 方向 B：固定障碍与视线遮挡环境下的动态交互安全导航

#### （1）近五年（2022–2026）顶会真实演进脉络
前序把两类物理本质完全不同的文献混在了一起——近五年顶会实际上严格分成了**两条独立赛道**：
- **子赛道 B1：开放/受限空间中的“双向反应式人群社交导航（Reciprocal Social Navigation）”**
  - 核心假设：**行人能看见机器人，且大概率会与机器人产生双向博弈/礼让交互**，痛点是“冻结机器人问题（Freezing Robot Problem）”与社交礼仪合规。
  - 五年基准线：`SCAND` 数据集（*RA-L* 2022, 319 引）$\rightarrow$ `SEAN 2.0`（*RA-L* 2022, 96 引）与 **`HuNavSim`**（*RA-L* 2023, 68 引，**原生基于 ROS 2 + Gazebo 的标准行人行为仿真器！**）$\rightarrow$ `SACSoN`（*RA-L* 2023, 149 引）与 *IJRR* 2024 综述 `Singamaneni et al.`（231 引）$\rightarrow$ **`SICNav`**（*IEEE T-RO* 2024, 68 引，将 ORCA 行人反应作为下层约束嵌入双层优化 MPC，彻底超越需要假设机器人对行人“隐形”的旧 RL 方法）$\rightarrow$ **`DR-MPC`**（*IEEE RA-L* 2025, `2410.10646` `[FULLTEXT-VERIFIED]`，在 `HuNavSim` 中训练深度残差策略修正 `SICNav`，零样本迁移至 Clearpath Jackal 穿过密集人群走廊与十字交叉流！）$\rightarrow$ `NavThinker`（`2603.15359`）/ `Seeing Beyond`（*NeurIPS* 2026）/ `EleNav`（`2612.07016` `[FULLTEXT-VERIFIED]`）。
- **子赛道 B2：仓储/园区/走廊盲区下的“视线遮挡潜在动态风险规避（Occlusion-Aware Contingency & Safety-Critical Navigation）”**
  - 核心假设：**墙角/货架/大车背后的行人或叉车在暴露前根本看不见你，也不会提前让路**！一旦冒进越过“不可恢复边界（Point of No Return）”，受限于底盘最大制动减速度与轮胎附着极限，暴露后再刹车必撞无疑。
  - 五年基准线：`Foresee the Unseen`（*IEEE IV* 2022）与 `Trauth et al.`（*IEEE OJ-ITS* 2023, 56 引）$\rightarrow$ `OMEGA / OccMamba`（*IEEE RA-L* 2024, `2408.10618` `[FULLTEXT-VERIFIED]`，Jetson 端实时 3D 遮挡占据预测）$\rightarrow$ Stanford Schwager 组 `OA-MPC`（*IEEE TCST* 2025）与 `OACP`（*IEEE T-CYB* 2026）$\rightarrow$ Honda Research `AH-Polyhedrons`（`2606.15046`）与 Michigan Panagou 组 **`OcclusionCBF`**（`2609.06342` `[FULLTEXT-VERIFIED]`，毫秒级 QP 备份控制屏障函数，ROS 2 + TurtleBot 4 vs. TurtleBot 3 盲区十字路口真机验证）。

#### （2）前序方向 B 遗漏的高价值场景与纠偏建议
1. **果断降级“真实大楼电梯厅抢路权（`EleNav`）”，聚焦 B2 升级版：“仓储/医院/校园盲区路口的主动探头（Active Peeking）+ 学习型遮挡占据世界模型 + `OcclusionCBF` 安全兜底”**
   - **为什么要避开电梯场景**：① 全文核验已证实 `EleNav` 根本没有学习型世界模型（只是行为克隆 + 匀速外推校验）；② 真机去学校/办公楼电梯厅做 60 次真人混流实验涉及极高的物业审批与撞人安全风险；③ 你的哨兵底盘宽大低矮且无机械按键交互机构。
   - **为什么 B2 升级版才是顶会好题**：全文精读 `OcclusionCBF`（`2609.06342`）暴露出它最大的软肋——它对所有盲区一律按固定最坏速度 $\bar{v}_o$ 做均匀多面体膨胀，在多盲区狭窄货架/走廊里**极易过度保守（寸步难行）或触发终端集松弛失真**；而纯学习型 3D 占据预测世界模型（如 `OccMamba`）虽能根据走廊结构与历史人流线索预测“盲区后大概率有/没有人”，却**没有硬安全保证**。
   - **你的创新切入点**：① 将 **3D 点云时空潜世界模型（衔接 `Dr. Xu Yuecong` 的 `ECCV 2024` 可靠时空体素 + `2610.01206` 隐藏场景推断）** 与 **`OcclusionCBF` 备份安全过滤器** 结合，用校准后的置信占据收紧/放松盲区风险包络；② 更绝的是，利用 `SENTRY_1` **全向横向平移探头（无需原地掉头即可微幅侧移扩大视线切角）+ 独立云台相机提前瞄准盲区边缘**，实现 **“主动降险探视（Game-Theoretic / World-Model Active Peeking）”**！
2. **仿真平台必须立刻纠正**：在 `v4.pptx` Slide 6 中，仿真底座绝不能写 `27_sim`，必须改为 **`27_nav_software`（ROS 2 + Gazebo Harmonic + `ros2_livox_simulation` + `Nav2`）接入开源 `HuNavSim`（*RA-L* 2023）或 `MetaUrban`（*ICLR* 2025）**！`DR-MPC`（*RA-L* 2025）全文已经证明：`HuNavSim` 训练的策略可以直接零样本上轮式真车！

---

### 3.3 方向 C：无先验地图的未知空间主动探索与导航

#### （1）近五年（2022–2026）顶会真实演进脉络
- **几何与分层拓扑探索巅峰（2022–2024）**：ETH 等联队 **`CERBERUS`**（*Science Robotics* 2022, 401 引，DARPA SubT 地下隧道/洞穴/废墟总冠军）$\rightarrow$ CMU **`TARE`**（*Science Robotics* 2023, 130 引，局部精细+全局粗粒度分层表征，开源全套 Gazebo 3D LiDAR 轮式车探索环境）$\rightarrow$ **`FAEL`**（*IEEE RA-L* 2023, 129 引，面向大型环境地面移动机器人的快速激光探索）$\rightarrow$ 港科大沈劭劼组 **`FALCON`**（*IEEE T-RO* 2024, 106 引，在线覆盖路径引导快速探索）与 `EPIC`。
- **预测式世界模型与无地图空间记忆探索（2025–2026）**：FAIR **`Navigation World Models`**（*CVPR* 2025, `2412.03572` `[FULLTEXT-VERIFIED]`, 533 引；但注意单条轨迹桌面 GPU 推演耗时 **30 秒**，根本跑不了实时探索！）$\rightarrow$ ETH Hutter 组 **`SRU` 空间增强循环记忆**（*IJRR* 2025, `2506.05997`，不建显式全局栅格地图，仅凭自运动变换循环隐状态走出大型死胡同迷宫）$\rightarrow$ **`WOLF`**（`2609.23656` `[FULLTEXT-VERIFIED]`，在 `DreamerV3` RSSM 上用 2D BEV 激光切片做单步 `3 m` 预测前沿生成，在未知 `Tunnel` 中把覆盖率从 `EPIC` 的 42.12% 暴拉至 **98.35%**！）。

#### （2）前序方向 C 遗漏的两大顶级场景（把“最弱契合方向”救活的关键！）
在 `09` 中方向 C 被评为契合度最低（★★☆☆☆），原因在于前序只看到了“无人机在干净几何车库里飞”（`WOLF` / `ScanDreamer`）。但近五年顶会里，地面轮式 UGV 探索真正发 *Science Robotics* 和 *IEEE T-RO* 的核心痛点其实是以下两个**前序完全遗漏的场景**：
1. **遗漏场景 C-New-1：极端/感知退化未知环境（烟雾、粉尘、黑暗、玻璃反光长廊、传感器局部失效）下的跨模态韧性自主探索（DARPA SubT 核心遗产 $\times$ `Dr. Xu Yuecong` 第一研究主线！）**
   - **顶会铁证**：JPL/MIT/ETH 联合撰写的 *IEEE T-RO* 2023 权威综述 `Present and Future of SLAM in Extreme Environments: The DARPA SubT Challenge`（**400 次引用**）以及 `CERBERUS`（*Science Robotics* 2022, **401 次引用**）、`RELEAD`（`2402.18934`）、`TripleMixer`（`2408.13802`）一致指出：真实地下车库、灾后废墟与现代楼宇探索失败的头号元凶**根本不是前沿排序慢了 10%，而是烟尘/水雾在 LiDAR 中产生大量虚假占据点、长直走廊几何退化导致 `Point-LIO` 漂移、暗光/眩光导致视觉失效、落地玻璃导致激光穿透误判为自由通路**！
   - **为什么这能直接打动 `Dr. Xu Yuecong`**：`WOLF`（`2609.23656`）全文假设激光占据栅格 `{unk, free, occ}` 100% 干净准确，一旦遇到烟雾噪点或玻璃反射，它的 RSSM 会立刻脑补出错误的预测前沿！而 `Dr. Xu Yuecong` 2023–2025 年连发 `ICCV'23`、`ICRA'24 MoPA`、`ECCV'24`、`IROS'25`、`2× RA-L'25` 全部聚焦 **3D 点云与多模态在恶劣退化/噪声/暗光下的测试期自适应**！如果你提出 **“退化感知自适应的激光-视觉潜空间探索世界模型”**（在实验室用暗光 + 透明亚克力挡板/水雾加湿器/点云噪声注入 + `SENTRY_1` 实测），导师与你的知识互补度瞬间拉满！
2. **遗漏场景 C-New-2：SLAM 退化/无全局度量地图依赖的“局部空间记忆导航（Mapless Spatial-Memory World Model Navigation）”**
   - 对标 ETH *IJRR* 2025 (`arXiv:2506.05997`)：当机器人在结构高度重复的地下管廊或动态杂乱环境中定位漂移、无法维护全局一致体素地图时，依靠世界模型的自运动对齐隐记忆（Ego-Motion-Aligned Recurrent Latent Memory）避免反复钻进同一个死胡同。
3. **工程底座纠偏**：彻底弃用 `27_sim` 做方向 C；直接复用 **`27_nav_software`（Gazebo Harmonic + `Livox Mid-360` + `Point-LIO`）+ CMU 开源 `TARE` 轮式移动机器人探索基准（原生 ROS 2 支持！）**。同时注意 `WOLF` 全文其实把 3D 点云投影成了 **水平切片 2D BEV 栅格（`96×96`, `50 m × 50 m`）**，因此从无人机迁移到你的 `Mid-360` 全向地面车几乎零维度障碍！

---

### 3.4 方向 D：多智能体非合作博弈、周界拦截与自主系统闭环压力测试

#### （1）近五年（2022–2026）顶会真实演进脉络与正本清源
先把前面查出失真的 `CoSeek`（静止语义搜物）移出对抗主线，将 `CARE` 还原为“无遮挡非反应入侵者的零通信几何分配基线”。近五年机器人与智能车顶会在方向 D 上真正有统治力的三条学术主线是：
1. **主线 D1：机载受限感知下的物理机器人非合作追逃与区域攻防（Onboard-Sensor Physical Pursuit-Evasion & Reach-Avoid）**
   - `Velhal et al.`（*IEEE T-RO* 2022, 71 引，时空多任务拍卖周界防卫 `DMRST-MTA`）& `Bajaj et al.`（*IEEE T-RO* 2024，锥形受限区域多车周界防卫）$\rightarrow$ **`Zhou & Kumar`**（*IEEE T-RO* 2023, 65 引，**感知与通信受攻击/失效下的鲁棒多机主动目标追踪**）$\rightarrow$ UC Berkeley **`Bajcsy, Loquercio, Kumar & Malik`**（2023, `arXiv:2308.16185` `[FULLTEXT-VERIFIED]`，特权自博弈蒸馏机载 RGB-D 视觉追逃策略，Unitree A1 四足真机对抗真人/遥控机器人！）$\rightarrow$ **`Gonultas & Isler`**（*IROS* 2025 Oral, `arXiv:2405.05372` `[FULLTEXT-VERIFIED]`，**受限视场下 1 台自主 F1TENTH 轮式车在室内对抗 1 台真人遥控或学习策略 JetRacer，最高 2 m/s 真车实验！**）$\rightarrow$ 清华余超组 `Chen et al.`（*IEEE RA-L* 2025, 50 引，未知障碍环境多机在线追逃）$\rightarrow$ `DRL-Guided MPC`（*IROS* 2026, `2607.20973`，摩擦极限双车空间占用防超车卡位）& `AgilePE`（*IEEE RA-L* 2026, `2608.14135`，有限视场 1v1 真机零碰撞追逃）。
2. **主线 D2：对手在线潜风格建模与非平稳变招适应（Opponent Latent Style Inference & Intra-Episode Adaptation）**
   - `LILI`（*CoRL* 2020）$\rightarrow$ `MBOM`（*NeurIPS* 2022，在世界模型内递归想象高阶适应对手）$\rightarrow$ `GameFormer`（*ICCV* 2023, 363 引，层次化 Level-$k$ Transformer 交互预测与规划）$\rightarrow$ `HOP`（*ICML* 2024，基于对手假设库的贝叶斯信念规划）$\rightarrow$ `Level-K Orchestration`（`2610.04937` `[FULLTEXT-VERIFIED]`，揭示局部观测带遮挡博弈中硬分类切换引发的闭环分布偏移震荡）。
3. **主线 D3：可控世界模型作为自主规划栈的“闭环对抗安全考官”（Adversarial Closed-Loop Safety Examiners）**
   - CMU `Ding et al.` 权威综述（*IEEE T-ITS* 2023, `2202.02215` `[FULLTEXT-VERIFIED]`, 480 引，确立数据驱动/对抗式/知识引导三大范式及保真度-可控性-多样性矛盾）$\rightarrow$ `KING`（*ECCV* 2022, 213 引，利用运动学梯度在闭环中生成逼出模仿学习规划器漏洞的对抗智能体）$\rightarrow$ Waabi/UofT **`UniSim`**（*CVPR* 2023, 536 引，可控闭环神经传感器仿真器）$\rightarrow$ UIUC `ChatScene`（*CVPR* 2024, 265 引）$\rightarrow$ `OnCue`（`2611.33439`，控制遮挡突发暴露时间窗区分 `Reactive` vs. `Anticipatory` 场景）& **`CrashDojo`**（`2611.35682` `[FULLTEXT-VERIFIED]`，冻结世界模型 + 持久化机制请求引导 + 在线接触压力调制，降低附带误撞与冲出路面率）。

#### （2）全文精读挖出的“黄金无人区”（直接写在 *IROS 2025 Oral*、*UC Berkeley* 与 *PIA* 的 `Limitations` 原文里！）
这是本次整晚精读最令人兴奋的发现——请看这三篇重量级论文在正文末尾亲口承认的未解空白：
1. **`Gonultas & Isler`（*IROS* 2025 Oral, `arXiv:2405.05372`, Page 7 `Conclusions` 原话）`[FULLTEXT-VERIFIED]`**：
   > *"One main limitation is that **our current work does not model obstacles in the environment**. The presence of obstacles affects both visibility and motion constraints which increases the complexity significantly."*（它和你的实车设置几乎一模一样——室内 `1 台自主车 vs. 1 台真人遥控车`，但它完全不敢放任何障碍物掩体！）
2. **UC Berkeley `Bajcsy, Loquercio, Kumar & Malik`（`arXiv:2308.16185`, Page 8 `Limitations` 原话）`[FULLTEXT-VERIFIED]`**：
   > *"First, our teacher-student training architecture **only occurs in flat, obstacle-free simulation rooms**..."*（同样假设无障碍平坦空地，且未建模对手利用掩体视野盲区做假动作绕后与爆发能量博弈！）
3. **TRI & UCSD `PIA`（`arXiv:2610.26757`, `Sec. VIII Limitations` 原话）`[FULLTEXT-VERIFIED]`**：
   > 明确承认现有基于仿真先验的动力学世界模型尚未解决 **存在同场竞争对手等强外源随机性（`"strong exogenous stochasticity, such as opponents on track"`）** 下的在线规划与适应！

> [!TIP]
> **这意味着什么？**
> 你之前在 `06` / `07` 中构思、后来做 `v4.pptx` 时因为担心不熟悉赛车防超车而差点弱化掉的——**“带物理掩体视线遮挡 + 机载受限视场 + 底盘摩擦/爆发能量预算（$E_{\text{buf}}$）约束下的 1v1 / 多机 Reach-Avoid 拦截与可控风格反应式世界模型”**——**根本不是小众比赛套壳，而是 *IROS 2025 Oral*、*UC Berkeley* 和 *TRI/UCSD* 三拨顶尖团队在各自论文结尾共同指向的下一站真机公开空白！**

#### （3）把 D3“闭环安全考官”从自动驾驶彻底拉回你自己的机器人平台
- **千万别去跑 `nuScenes` / `nuPlan` 自动驾驶车道线切入**（那是 `CrashDojo` 200 个场景做完的事，跟你的实物机器人毫无关系）。
- **真正该做的“具身机器人版 `CrashDojo` + `SN 106`”**：你的 `27_sim` M4 已经把真实的 **ROS 2 哨兵行为树与导航决策栈（`nus2026_bt`）** 接进了 1 kHz MuJoCo 闭环，还写好了 `swervesim/faults.py` 故障注入与 `.rmrec` 回放！你可以直接训练一个**以行为风格指令 $z_{\text{style}}$（如 `遮挡盲区突然闪出 / 假动作诱骗变向 / 卡位封堵 / 趁你超电耗尽反扑`——完全对应 `Dr. Xu Yuecong` `SN 106` 的 `chase, evade, defend, attack`！）为条件的物理合规反应式对手世界模型**，一方面用来**自动挖掘并闭环压测移动机器人导航/追踪栈的安全死角**，另一方面在真机测试中反过来通过历史轨迹快速推断未知真人遥控车（`INFANTRY_3`）的意图并实施零碰撞虚拟拦截！

#### （4）方向 D 近五年核心文献对比矩阵（修正 `v4` 失真后的权威版）
| 论文与出处 | 核验状态 | 场景、平台与感知设置 | 核心方法 | 关键局限 / 留给你的突破口 |
| :--- | :---: | :--- | :--- | :--- |
| **`Velhal et al. (DMRST-MTA)`**<br>*IEEE T-RO* 2022 (71 引)<br>[DOI](https://doi.org/10.1109/tro.2022.3158198) | `[ABS-VERIFIED]` | 多机周界防卫（圆周受限一阶质点，全向无遮挡） | 时空多任务包拍卖（共识竞标分配拦截顺序） | 强依赖多轮通信共识（断联时捕获率暴跌 16.5%），无障碍遮挡，入侵者匀速直线不反应 |
| **`Zhou & Kumar`**<br>*IEEE T-RO* 2023 (65 引)<br>[DOI](https://doi.org/10.1109/tro.2022.3233341) | `[ABS-VERIFIED]` | 多机器人主动目标追踪（遭受传感器失效与通信攻击） | 次模优化与最坏情况鲁棒主动追踪规划 | 偏组合保障与几何视场优化，未学习高机动对手的多模态反应动力学 |
| **`Vision-Based Pursuit-Evasion`**<br>Bajcsy, Loquercio, Kumar, Malik (UC Berkeley 2023)<br>[arXiv:2308.16185](https://arxiv.org/abs/2308.16185) | `[FULLTEXT-VERIFIED]` | Unitree A1 四足机载窄视场 RGB-D 室内外追逃（含对抗真人遥控车） | 非对称自博弈特权教师 $\rightarrow$ 循环历史机载视觉学生蒸馏 | **全文 Limitations 承认训练完全基于无障碍空地**，无静态掩体几何遮挡推理，无能量爆发预算博弈 |
| **`Car-like PE with Sensor Constraints`**<br>Gonultas & Isler, *IROS* 2025 Oral<br>[arXiv:2405.05372](https://arxiv.org/abs/2405.05372) | `[FULLTEXT-VERIFIED]` | **1 台自主 F1TENTH vs. 1 台真人遥控 JetRacer**（室内 2 m/s，受限 FoV） | 循环 PPO 自博弈 + 课程学习 + 隐状态信念恢复实验 | **全文 Conclusions 明确承认未建模环境障碍物（无掩体遮挡与防撞耦合）**，无摩擦/功率动态适应 |
| **`DRL-Guided MPC`**<br>Xi et al., *IROS* 2026<br>[arXiv:2607.20973](https://arxiv.org/abs/2607.20973) | `[ABS-VERIFIED]` | 双车赛道极限摩擦防超车卡位（纯仿真） | 无模型 SAC 生成空间占用防守参考 + 非线性单轨 MPC 执行（33.3 ms） | 无学习型对手世界模型，无视线遮挡，未做实车验证 |
| **`CrashDojo`**<br>Jing et al., Nov 2026<br>[arXiv:2611.35682](https://arxiv.org/abs/2611.35682) | `[FULLTEXT-VERIFIED]` | `nuScenes` / `nuPlan` 自动驾驶规划器闭环安全考官 | 冻结交通流匹配世界模型 + 事故类型持久化机制请求 + 在线接触压力调制 | 绑定结构化道路车道线数据集，无三维遮挡传感器物理仿真与真实移动机器人硬件闭环 |
| **`CARE`** (`2611.40618`) & **`CoSeek`** (`2612.18679`) | `[FULLTEXT-VERIFIED]` | `CARE`: Crazyflie 圆弧无遮挡拦截非反应目标；`CoSeek`: 通信受限多轮式车搜**静止语义物体** | 均无学习型动力学世界模型（`CARE` 为纯几何解析启发式；`CoSeek` 为 VLM+广义贝叶斯区域分配） | 仅可分别作为“零通信任务分配启发式参考”与“区域信念传递参考”，**不可作为对抗世界模型主支撑** |

---

## 四、 被彻底遗漏的第五大黄金方向（Direction E）：独立双轴云台-高机动全向底盘解耦的主动视运动感知与动态遮挡目标持续追踪（“动中看、动中跟”）

在审视完 A/B/C/D 四个既有方向后，作为审稿人最感到惋惜的，是前序汇报**完全遗漏了你手头最具硬件稀缺性的一套成熟系统——`SENTRY_1` 全向移动底盘 + 独立高带宽双轴稳定云台 + `27_aimbot_software`（Jetson Orin NX 上已工程跑通的 C++17 `YOLO -> 11-state EKF -> TinyMPC` 视觉预测控制链）**！

### 4.1 为什么“全向底盘 + 独立高速云台”在正规机器人顶会里是稀缺硬件壁垒？
翻遍近五年（2022–2026）*IEEE T-RO*、*IJRR*、*ICRA*、*IROS*、*RA-L* 的主动感知（Active Perception）与目标持续追踪（Active Target Tracking）文献，现有工作几乎全部被困在两类受限载体上：
1. **传感器固连底盘的地面车/四足（Chassis-Fixed Camera UGVs / Quadrupeds）**：如 *IJRR* 2026 最新基准 **`TPT-Bench`**（`10.1177/02783649261447308` `[ABS-VERIFIED]`）、`OA-NBV`（`arXiv:2603.11072` `[FULLTEXT-VERIFIED]`，相机固连在 Unitree Go2 机身，视角俯仰与机身高度强耦合）以及 `LoGo: Look-to-Go`（`arXiv:2611.39475` `[FULLTEXT-VERIFIED]`）。这类机器人的致命痛点是 **“往哪走”与“往哪看”死死耦合**——为了看清侧方拐角或紧盯横向切过的目标，整个车体必须减速转弯，既损失机动速度又极易因车体颠簸导致目标出画丢失！
2. **欠驱动四旋翼跟踪无人机（Underactuated Aerial Trackers）**：如浙大高飞组经典 **`Elastic Tracker`**（*ICRA* 2022, 84 引 `[ABS-VERIFIED]`）与首尔大学 **`DMVC-Tracker`**（*IEEE RA-L* 2025, `arXiv:2411.18086` `[FULLTEXT-VERIFIED]`）。无人机滚转加速时相机光轴必然随姿态倾斜，且留空续航仅 10–15 分钟，无法在室内走廊、医院病房、仓储窄巷长期伴随运行（注：`DMVC-Tracker` 全文甚至假设**已知全局静态点云地图与目标精确实时位置**，完全跳过了视觉遮挡丢失后的信念恢复！）。

而你的 **`SENTRY_1` + `27_aimbot_software`** 恰恰拥有 **`3 DoF 全向平面机动 (v_x, v_y, \omega_{\text{base}})` $\oplus$ `2 DoF 独立高速稳定云台 (\psi_{\text{gimbal}}, \theta_{\text{gimbal}})`** 的 **5 自由度解耦主动视运动构型（Decoupled Foveated Sensorimotor Architecture）**！完全不需要任何比赛规则（零弹丸、零装甲板），直接对应以下 **三大正规顶会刚需场景**：

### 4.2 完全脱离比赛语境的三大正规真实应用场景
1. **场景 E1：杂乱动态遮挡环境下的长时移动人员/关键资产伴随追踪（Long-Term Dynamic Person / Asset Tracking in Cluttered Warehouses, Hospitals & Campuses）**
   - **直接对标顶刊基准**：香港科技大学（广州）/深大团队刚在 ***IJRR* 2026** 发表 **`TPT-Bench: A large-scale, long-term and robot-egocentric dataset for benchmarking target person tracking`**（[DOI: 10.1177/02783649261447308](https://doi.org/10.1177/02783649261447308), 17 引 `[ABS-VERIFIED]`），专门评测移动机器人在真实室内外长时跟随目标行人时遭遇**频繁柱子/货架/路人遮挡、光照突变（呼应 `Dr. Xu Yuecong` 的 `IJCV 2023` 暗光视觉！）、急转弯丢失与外观相似干扰**时的追踪鲁棒性。
   - **世界模型核心角色**：当被追踪人员或遥控引导车闪入货架/纸箱掩体后方 1–3 秒（前端 `YOLO` 观测彻底中断，传统 `11-state EKF` 协方差迅速发散），**视运动潜世界模型**融合局部 `Mid-360` 障碍几何与历史运动轨迹，预测目标在掩体哪一侧出口重现的多模态概率分布，并**协同规划“底盘横向抢位绕过遮挡角（抢占最佳无遮挡视点，即动态版 `OA-NBV`）+ 云台提前预瞄高概率重现出口”**！
2. **场景 E2：高速移动导航中的“主动注视调度与盲区预探（Active Gaze Scheduling & Foveated Blind-Corner Probing）”**
   - **真实痛点**：`Livox Mid-360` 点云稀疏难辨远距语义，而高分辨率窄视场 RGB 相机视野仅 $60^\circ\text{–}80^\circ$。当全向机器人在仓储十字通道以 $2\text{–}3\text{ m/s}$ 高速穿行时，底盘无需停顿或偏航，**云台可像人类驾驶员转头看路口一样，在左前盲区拐角、正前方行进方向与右侧动态靠近行人之间做基于世界模型信息增益（Expected Risk / Uncertainty Reduction）的高频注视切换调度**！
3. **场景 E3：底盘剧烈加减速/打滑扰动下的视运动前馈补偿与多目标优先级盯防**
   - 将方向 A（底盘动力学预测）与 `27_aimbot_software` 的 `TinyMPC` 云台控制打通：世界模型提前预测底盘过坎/急刹/侧滑带来的姿态角冲击，前馈补偿云台视线，并在多移动目标出现时动态调度云台驻留时间以最小化全局目标位置熵。

### 4.3 Direction E 近五年核心文献矩阵
| 论文与出处 | 核验状态 | 场景与载体 | 核心方法 | 你的独立云台+全向车优势 |
| :--- | :---: | :--- | :--- | :--- |
| **`Elastic Tracker`**<br>Ji, Pan, Xu, Gao, *ICRA* 2022 (84 引)<br>[DOI](https://doi.org/10.1109/icra46639.2022.9811688) | `[ABS-VERIFIED]` | 单四旋翼在静态障碍丛林中防遮挡跟踪移动目标 | 弹性时空可见区域多面体走廊 + 轨迹优化 | 无人机航向与推力耦合、续航短；你用全向底盘抢视点 + 高带宽云台锁视角，零姿态倾转模糊 |
| **`DMVC-Tracker`**<br>Lee, Park, Kim, *IEEE RA-L* 2025<br>[arXiv:2411.18086](https://arxiv.org/abs/2411.18086) | `[FULLTEXT-VERIFIED]` | 多无人机在数十个障碍物中无互遮挡协同跟踪动态目标 | 动态缓冲 Voronoi 元胞 (`DBVC`) + 动态互可见性元胞 (`DIVC`) + Bernstein 基元 | 全文假设已知静态地图且目标当前位置始终可观测，仅用 EKF 匀速预测，未解决遮挡期丢失后的世界模型信念恢复 |
| **`TPT-Bench`**<br>Ye et al., *IJRR* 2026 (17 引)<br>[DOI](https://doi.org/10.1177/02783649261447308) | `[ABS-VERIFIED]` | 移动机器人第一视角长时动态行人追踪大型基准 | 系统评测重遮挡、暗光、急转弯下的检测-重识别-运动跟随瓶颈 | 为你提供完全非比赛化的 *IJRR* 级公开应用场景定义、指标体系与真实退化评测维度 |
| **`OA-NBV`**<br>Hu et al., JHU 2026<br>[arXiv:2603.11072](https://arxiv.org/abs/2603.11072) | `[FULLTEXT-VERIFIED]` | Unitree Go2 四足在灾后杂乱遮挡中单步选最优观测位姿 | 局部可见部位网格配准 + 高程图可达采样 + 遮挡/尺度/完整度评分（遮挡权重占 `0.83`！） | `OA-NBV` 只针对**静止假人**做单步慢速挪位且怕暗光；你可将其升级为**动态移动目标的连续时空视点追踪** |
| **`LoGo: Look-to-Go`**<br>Jia et al., Nov 2026<br>[arXiv:2611.39475](https://arxiv.org/abs/2611.39475) | `[FULLTEXT-VERIFIED]` | 足式机器人拐角/窄道端到端主动转头看路 | 移动策略与相机朝向任务感知端到端联合学习 | 直接证明“往哪看 + 往哪走”联合学习是 2026–2027 具身热点，且你的独立双轴云台比足式扭机身自由度更高、响应快一个数量级 |

---

## 五、 顶会审稿人视角的终极选题重排：3 套最具命中率与落地可行性的“升级版研究立项包”

综合 **近五年（2022–2026）顶会真实空白 + `Dr. Xu Yuecong` 三大主力研究支柱 + 你个人简历与三大代码仓库（`27_sim` / `27_nav_software` / `27_aimbot_software`）的真实成熟度**，建议不要停留在单薄的“铺地毯”或“电梯口”，而是将以下 **三套升级版方案（Upgraded Pitch Packages）** 作为你与导师敲定最终课题的核心筹码：

```mermaid
flowchart TD
    Assets["你的独门软硬件资产<br/>1. 27_sim (1kHz 8电机舵轮 + 超电功率 + nus2026_bt + 故障注入)<br/>2. INFANTRY_3 (STM32H723 过驱动舵轮真车)<br/>3. SENTRY_1 (Livox Mid-360 + Orin NX + 27_nav_software + 27_aimbot_software 独立双轴云台)"]
    Xu["Dr. Xu Yuecong 三大真实学术支柱<br/>P1: 多传感器时空图 & EverAdapt 持续故障/工况自适应 (TPAMI'26 / MSSP'25)<br/>P2: 3D点云/多模态恶劣退化与遮挡环境 TTA (ICCV'23 / ICRA'24 / IROS'25 / RA-L'25)<br/>P3: 反应式可控世界模型 & 负载/能量约束规划 (SN 106 / 108 / 110)"]

    P1["★ 升级方案 I（硬核控制与持续适应王牌 · 强化版 A）<br/>过驱动舵轮机器人的物理-功率耦合潜世界模型<br/>与非对称打滑/执行器退化的秒级无遗忘持续适应"]
    P2["★ 升级方案 II（交互博弈与安全考官王牌 · 融合版 D+A）<br/>障碍遮挡与爆发能量约束下的风格可控反应式世界模型：<br/>面向非合作追逃拦截与机器人导航栈闭环压力测试"]
    P3["★ 升级方案 III（独门硬件主动感知王牌 · 全新融合版 E+B）<br/>独立双轴云台-全向底盘解耦的视运动预测世界模型：<br/>动态遮挡与感知退化下的敏捷目标持续追踪与盲区安全导航"]

    Assets --> P1 & P2 & P3
    Xu --> P1 & P2 & P3
```

### ★ 升级方案 I（强化版方向 A · 首推稳健冲顶方案）：过驱动全向/舵轮机器人的物理-功率耦合潜世界模型与秒级无遗忘持续在线适应
- **英文拟定题目方向**：*Continual Semi-Parametric World Model Adaptation for Over-Actuated Swerve-Drive Robots under Asymmetric Friction, Power Buffers, and Actuator Degradation*
- **宏观应用场景**：重载全向仓储/港口舵轮 AGV、野外巡检与应急移动机器人在**湿滑非对称地面（Split-$\mu$）、偏心负载、持续功率/热限幅及局部电机/舵机退化**下的高速高稳定机动。
- **核心科学问题（为什么超越 `PIA` / `ISP-Dyn` / `Feel-WM`）**：
  1. 突破单轨 Ackermann 假设，首次针对 **8 电机过驱动 4WID-4WIS 旋转-平移耦合（`spin_translate` 偏航）+ 超级电容双向功率缓冲动态** 构建可微半参数化潜世界模型（GPU 推理速度比 1 kHz MuJoCo 快 50 倍以上，支持机载 50–100 Hz MPPI / 短视界策略微调）；
  2. 将 **8 电机电流/转速/舵角 + IMU + 功率总线序列** 编码为**多传感器时空耦合特征（衔接导师 `TPAMI 2026 GAP-STGNN`）**，并引入 **`EverAdapt` 式无遗忘持续在线适应机制**，在 **5–10 秒内**适应单侧打滑、载重突变或单轮限流/舵角零偏故障（彻底解决 `PIA` 需 45 分钟数据且工况切回即遗忘的痛点）。
- **微缩实验设计（100% 复用 `27_sim` + 单台 `INFANTRY_3`，零撞人风险）**：
  - *仿真（85%）*：`27_sim` 构建 4 类连续切换工况基准（对称变摩擦 $\rightarrow$ 左右 Split-$\mu$ 半冰半砖 $\rightarrow$ 刚性斜坡+偏心载重 $\rightarrow$ 功率上限收紧+单轮限扭/舵偏软件故障注入）；
  - *真车（15%）*：室内外单台 `INFANTRY_3` 跑 8 字高速边转边移（Spin-Translation）与急变向绕桩，地面铺设 PVC 低摩擦带 + 代码注入单轮 40% 限流或 $8^\circ$ 舵偏，对比传统运动学 PID、无适应世界模型、普通微调（遗忘）与本方案。
- **目标投稿出口**：*IEEE RA-L*（冲 *ICRA / IROS* 报告）、*CoRL 2027*、*IROS 2027*、*IEEE/ASME T-MECH*。

---

### ★ 升级方案 II（融合版方向 D + A · 最贴合导师 `SN 106` 且直击 *IROS 2025 Oral* 公开空白）：障碍遮挡与爆发能量约束下的风格可控反应式世界模型
- **英文拟定题目方向**：*Style-Controllable and Energy-Aware Reactive World Models for Occluded Multi-Robot Reach-Avoid and Closed-Loop Autonomy Stress-Testing*
- **宏观应用场景**：① 园区/仓储受保护区域的**遮挡环境非合作入侵目标拦截（Reach-Avoid）**；② 面向真实移动机器人导航/行为树自主栈的**物理闭环对抗安全压力测试器（Embodied Safety Examiner）**。
- **核心科学问题（为什么一箭三雕击穿 *IROS'25 Oral*、*UC Berkeley* 与 *CrashDojo* 的空白）**：
  1. 正面攻克 **`Gonultas & Isler` (*IROS* 2025 Oral)** 与 **`Bajcsy et al.` (UC Berkeley)** 在 `Limitations` 中明确留白的**“含物理掩体几何遮挡 + 防撞约束”机载受限感知追逃/拦截**，并将双方**有限超级电容爆发能量窗口 $E_{\text{buf}}$** 引入博弈状态（何时攒能卡位、何时开爆发封堵盲区出口）；
  2. 直接承接 `Dr. Xu Yuecong` **`SN 106` + `SN 108`**：在潜空间将**自车控制动作 $a_t$** 与**对手可控行为风格潜向量 $z_{\text{style}}$（如 `Rush / Feint / Flank-Behind-Occluder / Block`）** 显式解耦——正向固定 $z_{\text{style}}$ 时可作为**神经对抗安全考官**在 `27_sim` 中闭环压测 `nus2026_bt` 导航行为树（彻底把 `CrashDojo` 具身机器人化）；反向在线贝叶斯推断 $\hat{z}_{\text{style}}$ 时可在真机上快速反制未知风格对手并消除 `Level-K` 硬分类切换震荡！
- **微缩实验设计（90% `27_sim` 多车/`nus2026_bt` 闭环 + 10% 室内双车安全实测）**：
  - *仿真（90%）*：`27_sim` 带掩体 1v1 / 2v2 Reach-Avoid 拦截基准 + 对 `nus2026_bt` 规划栈的闭环对抗漏洞挖掘评测；
  - *真车（10%）*：室内摆放 3–4 个纸箱掩体，`1 台自主 SENTRY_1（机载 Mid-360 / 云台视觉）` 对抗 `1 台真人遥控 INFANTRY_3`（设定 `0.8 m` 虚拟捕获/安全刹停半径，全程零物理接触）。
- **目标投稿出口**：*CoRL 2027*、*NeurIPS 2027*、*ICRA 2028*、*IEEE RA-L*。

---

### ★ 升级方案 III（全新融合版 Direction E + B · 独门硬件差异化王牌）：独立双轴云台-全向底盘解耦的主动预测感知世界模型
- **英文拟定题目方向**：*Look Ahead While Moving Fast: Decoupled Gimbal-Chassis Predictive World Models for Occlusion-Aware Active Target Tracking and Safe Navigation*
- **宏观应用场景**：医院/大型仓储/校园杂乱动态环境中，服务或安防巡检机器人对**特定引导人员或高优先级移动资产的长时无丢失伴随追踪（对标 *IJRR* 2026 `TPT-Bench`）**，以及**多盲区十字走廊高速穿行时的主动转头探险（Active Peeking）**。
- **核心科学问题**：
  1. 打破传统地面机器人“传感器固连车体”的视运动死锁，在世界模型中联合推演 **底盘全向轨迹 $(v_x, v_y, \omega)$**（负责避障与绕开遮挡物抢占未来最佳视点）与 **独立双轴云台注视动作 $(\dot{\psi}_g, \dot{\theta}_g)$**（负责盲区预探、跨遮挡重现锁定与多风险源信息增益调度）；
  2. 结合 `OcclusionCBF` 安全屏障与 `Dr. Xu Yuecong` 的 **多模态感知退化自适应（暗光/局部点云遮挡置信度）**，在目标躲入掩体 1–3 秒盲区或走廊存在隐藏动态体时，同时保证**重现捕获率**与**盲区零碰撞形式化安全**。
- **微缩实验设计（盘活 `27_nav_software` + `27_aimbot_software` + 单台 `SENTRY_1`）**：
  - *仿真（80%）*：在 Gazebo Harmonic（`27_nav_software`）中构建多掩体走廊与移动目标/盲区交叉行人场景；
  - *真车（20%）*：单台 `SENTRY_1` 在实验室纸箱掩体群或教学楼 T 型走廊中，一边高速移动避障，一边用独立双轴云台持续锁定反复进出遮挡区的真人或遥控 `INFANTRY_3`。
- **目标投稿出口**：*IEEE RA-L*、*IROS 2027*、*ICRA 2028*、*IJRR / AURO*（长文系统扩展）。

---

## 六、 `MSc_Research_Proposal_DrXu_v4.pptx` 汇报前外科手术级纠偏与防追问备忘单

你如果先拿现有的 `v4.pptx` 去和 `Dr. Xu Yuecong` 讨论定大方向，整体“宏观场景 $\rightarrow$ 核心痛点 $\rightarrow$ 微缩实验”的四方向骨架完全可以保留，但**以下 5 处细节建议你在微调 PPT 或口头汇报时主动校准**（不仅不会扣分，反而会让导师觉得你读论文极深、极其严谨）：

1. **修正 Slide 6（方向 B）与 Slide 7（方向 C）第 3 节的仿真平台标注**：
   - 将两页中的 `仿真平台（27_sim）` 改为 **`仿真平台（27_nav_software Gazebo 3D 激光仿真 / 开源 HuNavSim & TARE 基准）`**，把 `27_sim` 明确留给最吃 1 kHz 物理与多车博弈的 **方向 A 与方向 D**。
2. **校准 Slide 8 / Slide 9（方向 D）中 `CoSeek` 与 `CARE` 的定性话术**：
   - 口头点明：“`CoSeek` 主要借用它在通信受限下的**区域信念（Regional Belief）表征与去中心化分配框架**（原论文搜的是静止语义目标）；`CARE` 借用它的**零通信自适应交战半径任务分配机制**（原论文无障碍物且入侵者不反应）。而真正的**障碍遮挡 + 反应式对抗对手预测**，正是连 *IROS 2025 Oral*（`Gonultas & Isler`）和 UC Berkeley（`Bajcsy et al.`）在 `Limitations` 里都明确指出尚未解决的空白，也是我们要用世界模型补上的核心一环！”——**这一句话讲出来，水平直接拉高两个档次！**
3. **校准 Slide 6（方向 B）中 `EleNav` 与 `OcclusionCBF` 的定性话术**：
   - 口头点明：“`EleNav` 和 `OcclusionCBF` 分别给出了非常好的窄口交互基准和毫秒级盲区安全过滤器，但它们在部署期用的其实还是**匀速直线外推**或**固定最坏速度圆球膨胀**，并没有真正训练动作条件下的学习型交互/占据世界模型——如果我们选 B，核心就是用学习到的潜世界模型去替代它们粗糙的匀速/最坏几何假设。”
4. **校准 Slide 5（方向 A）中 `PIA` 与 `Feel-WM` 的细节，并主动亮出你的舵轮硬核痛点**：
   - 别把 `PIA` 说成“几秒钟 TTA”（它是 45 分钟实车数据混合训练；真正 5 秒在线适应的是 Scaramuzza 组的 `Learning on the Fly`, *RA-L* 2026）；
   - 主动补充一句：“除了越野地形，我们的 **8 电机过驱动舵轮车** 在高速边转边移（Spin-Translation）、左右非对称湿滑地面（Split-$\mu$）和单轮电机退化/功率受限下有非常独特的耦合失稳现象，这还能和许老师您在 `TPAMI 2026` 的多传感器时空图以及 `EverAdapt` 持续机器故障适应直接结合！”
5. **口头抛出“隐藏彩蛋（Direction E：独立云台主动追踪）”试探导师兴趣**：
   - 在讲完 B/C/D 的视线遮挡痛点后顺带提一句：“另外我们的全向车上还有一套已经在 Orin NX 上跑通的**独立双轴高速云台主动视觉追踪系统**，不管最后定做盲区安全导航（B）还是遮挡追逃拦截（D），都可以把**‘底盘往哪走’和‘独立云台往哪看’的解耦主动感知**作为我们的独门硬件特色加进去。”

---

## 七、 近五年（2022–2026）核心核验文献总台账（Verified Provenance Ledger）

以下所有文献均已通过 `Scientific Literature` 插件（`literature-search-openalex` 与 `literature-search-arxiv`）官方 API 检索核验；其中 **24 篇已完成 PDF 全文下载与正文逐页核对（`[FULLTEXT-VERIFIED]`）**，其余顶刊顶会基石与导师论文均已完成元数据与摘要核验（`[ABS-VERIFIED]`）。

### 7.1 已完成全文逐页精读核验文献（24 篇 `[FULLTEXT-VERIFIED]`）
1. **Wu, P., Escontrela, A., Hafner, D., Abbeel, P., & Goldberg, K.** (2023). *DayDreamer: World Models for Physical Robot Learning*. **CoRL 2023** (OpenAlex 712 引). https://arxiv.org/abs/2206.14176 `[FULLTEXT-VERIFIED]`
2. **Ding, W., Xu, C., Arief, M., Lin, H., Li, B., & Zhao, D.** (2023). *A Survey on Safety-Critical Driving Scenario Generation—A Methodological Perspective*. **IEEE T-ITS** (OpenAlex 480 引). https://arxiv.org/abs/2202.02215 ｜ https://doi.org/10.1109/tits.2023.3259322 `[FULLTEXT-VERIFIED]`
3. **Bajcsy, A., Loquercio, A., Kumar, A., & Malik, J.** (2023). *Learning Vision-based Pursuit-Evasion Robot Policies*. UC Berkeley. https://arxiv.org/abs/2308.16185 `[FULLTEXT-VERIFIED]`
4. **Cai, X., Ancha, S., Sharma, L., ..., Roy, N., & How, J. P.** (2024). *EVORA: Deep Evidential Traversability Learning for Risk-Aware Off-Road Autonomy*. **IEEE T-RO** (OpenAlex 110 引). https://arxiv.org/abs/2311.06234 ｜ https://doi.org/10.1109/tro.2024.3431828 `[FULLTEXT-VERIFIED]`
5. **Sivaprakasam, M., Maheshwari, P., Castro, M. G., ..., Wang, W., & Scherer, S.** (2024). *TartanDrive 2.0: More Modalities and Better Infrastructure to Further Self-Supervised Learning Research in Off-Road Driving Tasks*. **ICRA 2024**. https://arxiv.org/abs/2402.01913 `[FULLTEXT-VERIFIED]`
6. **Gonultas, B. M., & Isler, V.** (2025). *Pursuit-Evasion for Car-like Robots with Sensor Constraints*. **IROS 2025 (Oral)**. https://arxiv.org/abs/2405.05372 `[FULLTEXT-VERIFIED]`
7. **Edward, Ragab, M., Wu, M., Xu, Y., Chen, Z., & Li, X.** (2025). *EverAdapt: Continuous adaptation for dynamic machine fault diagnosis environments*. **Mechanical Systems and Signal Processing (MSSP)** (OpenAlex 24 引，**导师合著**). https://arxiv.org/abs/2407.17117 ｜ https://doi.org/10.1016/j.ymssp.2025.112317 `[FULLTEXT-VERIFIED]`
8. **Han, J. R., Thomas, H., Zhang, J., Rhinehart, N., & Barfoot, T. D.** (2025). *DR-MPC: Deep Residual Model Predictive Control for Real-World Social Navigation*. **IEEE RA-L 2025**. https://arxiv.org/abs/2410.10646 ｜ https://doi.org/10.1109/lra.2025.3546106 `[FULLTEXT-VERIFIED]`
9. **Lee, Y., Park, J., & Kim, H. J.** (2025). *DMVC-Tracker: Distributed Multi-Agent Trajectory Planning for Target Tracking Using Dynamic Buffered Voronoi and Inter-Visibility Cells*. **IEEE RA-L 2025**. https://arxiv.org/abs/2411.18086 `[FULLTEXT-VERIFIED]`
10. **Bar, A., Zhou, G., Tran, D., Darrell, T., & LeCun, Y.** (2025). *Navigation World Models*. **CVPR 2025** (OpenAlex 533 引). https://arxiv.org/abs/2412.03572 ｜ https://doi.org/10.1109/cvpr52734.2025.01472 `[FULLTEXT-VERIFIED]`
11. **Li, C., Krause, A., & Hutter, M.** (2025). *Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics*. ETH Zurich. https://arxiv.org/abs/2501.10100 `[FULLTEXT-VERIFIED]`
12. **Pan, J., Xing, J., Reiter, R., Zhai, Y., & Scaramuzza, D.** (2026). *Learning on the Fly: Rapid Policy Adaptation via Differentiable Simulation*. **IEEE RA-L 2026** (OpenAlex 41 引). https://arxiv.org/abs/2508.21065 ｜ https://doi.org/10.1109/lra.2026.3655300 `[FULLTEXT-VERIFIED]`
13. **Hu, B., Chang, C., Ge, J., ..., Krieger, A., & Mohsenin, T.** (2026). *OA-NBV: Occlusion-Aware Next-Best-View Planning for Human-Centered Active Perception on Mobile Robots*. https://arxiv.org/abs/2603.11072 `[FULLTEXT-VERIFIED]`
14. **Kim, T., Park, H. K., Wada, R., Atanasov, N., Koga, S., & Panagou, D.** (2026). *OcclusionCBF: Backup Control Barrier Functions for Safe Navigation Among Hidden Dynamic Obstacles*. https://arxiv.org/abs/2609.06342 `[FULLTEXT-VERIFIED]`
15. **Son, E.-I., Kim, D.-W., Hwang, J.-H., ..., & Seo, S.-W.** (2026). *Feeling Terrain Before Crossing: World Models for Off-Road Navigation (Feel-WM)*. https://arxiv.org/abs/2609.19863 `[FULLTEXT-VERIFIED]`
16. **Pan, C., Xu, T., & Xiao, X.** (2026). *Verti-WM: A Physics-Aided Exteroceptive World Model for Off-Road Reinforcement Learning*. https://arxiv.org/abs/2609.23118 `[FULLTEXT-VERIFIED]`
17. **Tian, Y., Yang, P., Wu, P., ..., Zhao, B., & Li, X.** (2026). *WOLF: World Model Guided LiDAR Exploration with Predictive Frontiers*. https://arxiv.org/abs/2609.23656 `[FULLTEXT-VERIFIED]`
18. **Remonda, A., Xi, J., Hansen, N., ..., & Wang, X.** (2026). *Simulation Priors for Rapid Adaptation in Model-Based RL for Autonomous Racing (PIA)*. https://arxiv.org/abs/2610.26757 `[FULLTEXT-VERIFIED]`
19. **Levy, J., Bouton, A., Hassler, T. D., Nayar, H., & Fridovich-Keil, D.** (2026). *Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation (TERRA)*. **CoRL 2026**. https://arxiv.org/abs/2610.38657 `[FULLTEXT-VERIFIED]`
20. **Kim, J., Nam, Y., & Kwon, C.** (2026). *Interactive Semi-Parametric On-Track Learning for Vehicle Dynamics in Autonomous Racing (ISP-Dyn)*. https://arxiv.org/abs/2611.27932 `[FULLTEXT-VERIFIED]`
21. **Jing, B., Tang, H., Hao, R., Ge, C., Zhou, W., & Yu, H.** (2026). *CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners*. https://arxiv.org/abs/2611.35682 `[FULLTEXT-VERIFIED]`
22. **Vijay, P., Gurumurthy, V., Vaidya, V., ..., Velhal, S., & Sundaram, S.** (2026). *CARE: Communication-Free Planning using Adaptive Regions of Engagement for Perimeter Defense*. https://arxiv.org/abs/2611.40618 `[FULLTEXT-VERIFIED]`
23. **Li, Y., Luo, Z., Mei, L., ..., & Yang, R.** (2026). *EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model*. https://arxiv.org/abs/2612.07016 `[FULLTEXT-VERIFIED]`
24. **Mao, Z., Li, Y., Chen, S., ..., Fu, M., & Song, W.** (2026). *CoSeek: Belief-Guided Regional Coordination for Decentralized Multi-Robot Target Search under Limited Communication*. https://arxiv.org/abs/2612.18679 `[FULLTEXT-VERIFIED]`

*(注：前序会话已全文核验的 `OMEGA/OccMamba` `arXiv:2408.10618`、`ETH SRU` `arXiv:2506.05997`、`Level-K Orchestration` `arXiv:2610.04937`、`LoGo` `arXiv:2611.39475`、`MeTAPlan` `arXiv:2612.03543`、`ShiftWM-Bench` `arXiv:2612.01237`、`CALI` `arXiv:2612.07779` 详见 `06` 与 `09`。)*

---

### 7.2 近五年（2022–2026）顶刊顶会必知基石与导师核心代表作（`[ABS-VERIFIED]` via OpenAlex / arXiv API）

#### A. 世界模型底座与综述
- **Hafner, D. et al.** (2025). *Mastering diverse control tasks through world models (DreamerV3)*. **Nature** (3271 引). https://doi.org/10.1038/s41586-025-08744-2 `[ABS-VERIFIED]`
- **Hansen, N., Su, H., & Wang, X.** (2024). *TD-MPC2: Scalable, Robust World Models for Continuous Control*. **ICLR 2024** (1082 引). https://arxiv.org/abs/2310.16828 `[ABS-VERIFIED]`
- **Li, L., Zhang, Q., Luo, Y. et al.** (2026). *Causal World Modeling for Robot Control*. **RSS 2026** (725 引). https://doi.org/10.15607/rss.2026.xxii.016 `[ABS-VERIFIED]`
- **Hou, B., Li, G. K., Jia, J. et al.** (2026). *World model for robot learning: A comprehensive survey*. **IJRR** (103 引). https://doi.org/10.1177/02783649261488980 `[ABS-VERIFIED]`

#### B. 导师 `Dr. Xu Yuecong`（`A5046490305`）近五年核心关联论文
- **Wang, Y., Wu, M., Xu, Y., Yang, J. et al.** (2026). *Gaussian Adaptive Patching Powered Fully-Connected Spatial-Temporal Graph for Multivariate Time-Series Data (GAP-STGNN)*. **IEEE TPAMI**. https://doi.org/10.1109/tpami.2026.3693569 `[ABS-VERIFIED]`
- **Wang, Y., Xu, Y., Yang, J., Wu, M. et al.** (2024). *Fully-Connected Spatial-Temporal Graph for Multivariate Time-Series Data (FC-STGNN)*. **AAAI 2024** (239 引). https://doi.org/10.1609/aaai.v38i14.29500 `[ABS-VERIFIED]`
- **Cao, H., Xu, Y., Yang, J., Yin, P. et al.** (2023). *Multi-Modal Continual Test-Time Adaptation for 3D Semantic Segmentation*. **ICCV 2023** (60 引). https://doi.org/10.1109/iccv51070.2023.01724 `[ABS-VERIFIED]`
- **Cao, H., Xu, Y., Yang, J., Yin, P. et al.** (2024). *MoPA: Multi-Modal Prior Aided Domain Adaptation for 3D Semantic Segmentation*. **ICRA 2024** (33 引). https://doi.org/10.1109/icra57147.2024.10610316 `[ABS-VERIFIED]`
- **Cao, H., Xu, Y., Yang, J., Yin, P. et al.** (2024). *Reliable Spatial-Temporal Voxels For Multi-modal Test-Time Adaptation*. **ECCV 2024** (16 引). https://doi.org/10.1007/978-3-031-73390-1_14 `[ABS-VERIFIED]`
- **Yang, J., Qian, H., Xu, Y. et al.** (2024). *Can We Evaluate Domain Adaptation Models Without Target-Domain Labels?*. **ICLR 2024** (33 引). https://arxiv.org/abs/2305.18712 `[ABS-VERIFIED]`
- **Chen, J., Xu, Y., Li, H., & Ding, K.** (2025). *Overlap-Aware Feature Learning for Robust Unsupervised Domain Adaptation for 3D Semantic Segmentation*. **IROS 2025**. https://doi.org/10.1109/iros60139.2025.11246725 `[ABS-VERIFIED]`
- **Li, H., Chen, J., Xu, Y., & Ding, K.** (2025). *Robust Unsupervised Domain Adaptation for 3D Point Cloud Segmentation Under Source Adversarial Attacks*. **IEEE RA-L 2025**. https://doi.org/10.1109/lra.2025.3619750 `[ABS-VERIFIED]`
- **Li, H., Xu, Y., Chen, J., & Ding, K.** (2025). *ProtoGuard-Guided PROPEL: Class-Aware Prototype Enhancement and Progressive Labeling for Incremental 3D Point Cloud Segmentation*. **IEEE RA-L 2025**. https://doi.org/10.1109/lra.2025.3619793 `[ABS-VERIFIED]`
- **Xu, Y., Cao, H., Yin, J. et al.** (2023). *Going Deeper into Recognizing Actions in Dark Environments: A Comprehensive Benchmark Study*. **IJCV**. https://doi.org/10.1007/s11263-023-01932-5 `[ABS-VERIFIED]`

#### C. 方向 A / B / C / D / E 补齐的 2022–2026 顶刊顶会基石
- **方向 A（极限动力学、越野与 4WID-4WIS 容错）**：
  - Song, Y. et al. (2023). *Reaching the limit in autonomous racing: Optimal control versus reinforcement learning*. **Science Robotics** (441 引). https://doi.org/10.1126/scirobotics.adg1462 `[ABS-VERIFIED]`
  - Frey, J. et al. (2023). *Fast Traversability Estimation for Wild Visual Navigation*. **RSS 2023** (155 引). https://doi.org/10.15607/rss.2023.xix.054 `[ABS-VERIFIED]`
  - Meng, X. et al. (2023). *TerrainNet: Visual Modeling of Complex Terrain for High-speed, Off-road Navigation*. **RSS 2023** (131 引). https://doi.org/10.15607/rss.2023.xix.103 `[ABS-VERIFIED]`
  - Gasparino, M. V. et al. (2022). *WayFAST: Navigation With Predictive Traversability in the Field*. **IEEE RA-L** (119 引). https://doi.org/10.1109/lra.2022.3193464 `[ABS-VERIFIED]`
  - Chrosniak, J., Ning, J., & Behl, M. (2024). *Deep Dynamics: Vehicle Dynamics Modeling With a Physics-Constrained Neural Network for Autonomous Racing*. **IEEE RA-L** (92 引). https://doi.org/10.1109/lra.2024.3388847 `[ABS-VERIFIED]`
  - Xiao, W., Xue, H., Tao, T., Kalaria, D., Dolan, J. M., & Shi, G. (2025). *AnyCar to Anywhere: Learning Universal Dynamics Model for Agile and Adaptive Mobility*. **ICRA 2025** (44 引). https://doi.org/10.1109/icra55743.2025.11128396 `[ABS-VERIFIED]`
  - Zhang, Z. et al. (2023). *Cooperative Strategy of Trajectory Tracking and Stability Control for 4WID Autonomous Vehicles Under Extreme Conditions*. **IEEE TVT** (109 引). https://doi.org/10.1109/tvt.2022.3216486 `[ABS-VERIFIED]`
  - Lu, Y. et al. (2023). *Four-Wheel Independent Drive Vehicle Fault Tolerant Strategy Using Stochastic MPC With Model Parameter Uncertainties*. **IEEE TVT** (52 引). https://doi.org/10.1109/tvt.2023.3321779 `[ABS-VERIFIED]`
  - Dai, Y. et al. (2024). *Development of Deep Learning-Based Cooperative Fault Diagnosis Method for Multi-PMSM Drive System in 4WID-EVs*. **IEEE TIM** (38 引). https://doi.org/10.1109/tim.2023.3342858 `[ABS-VERIFIED]`
- **方向 B（动态人群与盲区遮挡导航）**：
  - Karnan, H. et al. (2022). *Socially CompliAnt Navigation Dataset (SCAND)*. **IEEE RA-L** (319 引). https://doi.org/10.1109/lra.2022.3184025 `[ABS-VERIFIED]`
  - Singamaneni, P. T. et al. (2024). *A survey on socially aware robot navigation: Taxonomy and future challenges*. **IJRR** (231 引). https://doi.org/10.1177/02783649241230562 `[ABS-VERIFIED]`
  - Pérez-Higueras, N. et al. (2023). *HuNavSim: A ROS 2 Human Navigation Simulator for Benchmarking Human-Aware Robot Navigation*. **IEEE RA-L** (68 引). https://doi.org/10.1109/lra.2023.3316072 `[ABS-VERIFIED]`
  - Samavi, S., Han, J. R., Shkurti, F., & Schoellig, A. P. (2024). *SICNav: Safe and Interactive Crowd Navigation Using Model Predictive Control and Bilevel Optimization*. **IEEE T-RO** (68 引). https://doi.org/10.1109/tro.2024.3484634 `[ABS-VERIFIED]`
- **方向 C（未知极端环境与分层探索）**：
  - Placed, J. A. et al. (2023). *A Survey on Active Simultaneous Localization and Mapping: State of the Art and New Frontiers*. **IEEE T-RO** (530 引). https://doi.org/10.1109/tro.2023.3248510 `[ABS-VERIFIED]`
  - Tranzatto, M. et al. (2022). *CERBERUS in the DARPA Subterranean Challenge*. **Science Robotics** (401 引). https://doi.org/10.1126/scirobotics.abp9742 `[ABS-VERIFIED]`
  - Ebadi, K. et al. (2023). *Present and Future of SLAM in Extreme Environments: The DARPA SubT Challenge*. **IEEE T-RO** (400 引). https://doi.org/10.1109/tro.2023.3323938 `[ABS-VERIFIED]`
  - Cao, C., Zhu, H., Ren, Z., Choset, H., & Zhang, J. (2023). *Representation granularity enables time-efficient autonomous exploration in large, complex worlds (TARE)*. **Science Robotics** (130 引). https://doi.org/10.1126/scirobotics.adf0970 `[ABS-VERIFIED]`
  - Huang, J., Zhou, B. et al. (2023). *FAEL: Fast Autonomous Exploration for Large-scale Environments With a Mobile Robot*. **IEEE RA-L** (129 引). https://doi.org/10.1109/lra.2023.3236573 `[ABS-VERIFIED]`
  - Zhang, Y., Chen, X., ..., Zhou, B., & Shen, S. (2024). *FALCON: Fast Autonomous Aerial Exploration Using Coverage Path Guidance*. **IEEE T-RO** (106 引). https://doi.org/10.1109/tro.2024.3522148 `[ABS-VERIFIED]`
- **方向 D & E（非合作博弈、闭环仿真考官与主动目标追踪）**：
  - Yang, Z. et al. (2023). *UniSim: A Neural Closed-Loop Sensor Simulator*. **CVPR 2023** (536 引). https://doi.org/10.1109/cvpr52729.2023.00140 `[ABS-VERIFIED]`
  - Huang, Z., Liu, H., & Lv, C. (2023). *GameFormer: Game-theoretic Modeling and Learning of Transformer-based Interactive Prediction and Planning*. **ICCV 2023** (363 引). https://doi.org/10.1109/iccv51070.2023.00361 `[ABS-VERIFIED]`
  - Hanselmann, N. et al. (2022). *KING: Generating Safety-Critical Driving Scenarios for Robust Imitation via Kinematics Gradients*. **ECCV 2022** (213 引). https://doi.org/10.1007/978-3-031-19839-7_20 `[ABS-VERIFIED]`
  - Velhal, S., Sundaram, S., & Sundararajan, N. (2022). *A Decentralized Multirobot Spatiotemporal Multitask Assignment Approach for Perimeter Defense*. **IEEE T-RO** (71 引). https://doi.org/10.1109/tro.2022.3158198 `[ABS-VERIFIED]`
  - Zhou, L., & Kumar, V. (2023). *Robust Multi-Robot Active Target Tracking Against Sensing and Communication Attacks*. **IEEE T-RO** (65 引). https://doi.org/10.1109/tro.2022.3233341 `[ABS-VERIFIED]`
  - Chen, J., Yu, C. et al. (2025). *Online Planning for Multi-UAV Pursuit-Evasion in Unknown Environments Using Deep Reinforcement Learning*. **IEEE RA-L** (50 引). https://doi.org/10.1109/lra.2025.3583620 `[ABS-VERIFIED]`
  - Ji, J., Pan, N., Xu, C., & Gao, F. (2022). *Elastic Tracker: A Spatio-temporal Trajectory Planner for Flexible Aerial Tracking*. **ICRA 2022** (84 引). https://doi.org/10.1109/icra46639.2022.9811688 `[ABS-VERIFIED]`
  - Ye, H., Yu, Z., Situ, W. et al. (2026). *TPT-Bench: A large-scale, long-term and robot-egocentric dataset for benchmarking target person tracking*. **IJRR** (17 引). https://doi.org/10.1177/02783649261447308 `[ABS-VERIFIED]`

---

> *数据来源与学术合规声明：本报告全部文献元数据、引用统计与全文 PDF 均通过 `Scientific Literature` 插件（`literature-search-openalex` 与 `literature-search-arxiv`）调用官方 API 检索核验；OpenAlex 数据遵循 CC0 许可与 [OpenAlex Terms of Use](https://help.openalex.org/)（项目许可副本已归档于 `.licenses/literature_search_openalex_LICENSE.txt`），arXiv 预印本检索与下载遵循 [arXiv API Terms of Use](https://info.arxiv.org/help/api/index.html) 及各篇论文原始版权协议。*
