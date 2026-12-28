# NUS MSc CEG 科研预研与选题文献档案库 (`msc_research_survey`)

- **研究者**：张方宇 (Zhang Fangyu, NUS MSc in Computer Engineering)
- **导师**：Dr. Xu Yuecong (许悦聪, NUS ECE)
- **依托软硬件资产**：
  - `27_sim`：1 kHz MuJoCo 物理仿真（含超级电容充放电、功率限幅与级联 PID 动力学）+ Godot 4 + ROS 2 / Gymnasium 接口
  - `27_aimbot_software`：主动云台视觉 + 11 维 EKF + TinyMPC (Jetson Orin NX)
  - 实车队列：1 台配备 `Livox Mid-360` 自主导航的全向轮哨兵 + 1 台高机动舵轮步兵 (`INFANTRY_3`) + 1 台全向轮步兵 (`INFANTRY_1`)

---

## 文档演进目录（按预研阶段排序）

1. **[01_stage1_literature_landscape.md](./01_stage1_literature_landscape.md)**
   - Stage 1 初筛：受限空间机动、不确定感知追踪、功率分配与多智能体对抗 18 篇 API 核验文献概览。
2. **[02_stage2_s1_s5_deep_dive.md](./02_stage2_s1_s5_deep_dive.md)**
   - 早期 S1/S5 赛道 7 篇全文精读拆解。
3. **[03_broad_ugv_literature_panorama.md](./03_broad_ugv_literature_panorama.md)**
   - 轮式机器人（UGV）× 物理仿真五大主流赛道全景扫描（140+ 篇筛查，6 篇全文拆解）。
4. **[04_opponent_adaptation_world_model_review.md](./04_opponent_adaptation_world_model_review.md)**
   - 对手建模（固定模式库 / 未知对手 / 动态变招）× 潜空间世界模型深度文献综述（8 篇核心全文拆解）。
5. **[05_stage3_method_and_experiment_blueprint.md](./05_stage3_method_and_experiment_blueprint.md)**
   - 双时间尺度解耦潜世界模型初步架构、Devil's Advocate 理论死结分析与 1v1 遮挡攻防实验方案。
6. **[06_macro_mainstream_embodied_ai_and_innovation_assessment.md](./06_macro_mainstream_embodied_ai_and_innovation_assessment.md)** ⭐ **最新总览（重点阅读）**
   - 跳出局部视角的 **2025–2026 具身智能与机器人上层算法六大主流浪潮全景**（新增 100+ 篇检索 + 6 篇最新全文拆解：含 `MeTAPlan`、`ShiftWM-Bench`、`CALI`、`DoomShift`、`Battery-Aware Agile RL`、`LoGo`）、**“有限爆发功率/能量预算”机制审稿人评估**，以及 **四大候选创新方向横向对比矩阵**。
7. **[07_stage4_chinese_proposal_and_xu_playbook.md](./07_stage4_chinese_proposal_and_xu_playbook.md)** 🎯 **立项汇报终稿（面谈直接可用）**
   - “一主两备”中文科研立项大纲（主推方案 A：能量与动力学感知的解耦博弈潜世界模型；备选旋钮 B：反事实 TTA 潜世界模型；备选旋钮 D：贴合 SN 106 的可控行为风格反应式世界模型）、10 分钟面谈开场话术、6 个导师高频尖锐追问满分应答卡，以及约见消息模板。
8. **[08_supervisor_ppt_outline_and_paper_guide.md](./08_supervisor_ppt_outline_and_paper_guide.md)** 📊 **导师汇报 PPT（v1）配套大纲与论文截图贴图指南**
   - 对应可编辑演示文稿 **[MSc_Research_Proposal_Pitch_DrXu_v1.pptx](./MSc_Research_Proposal_Pitch_DrXu_v1.pptx)**（14 页，以方向 1“仿真先验世界模型 + 真车快速在线自适应”为主推，方向 2“未知/遮挡空间 3D 激光世界模型”与方向 3“物理闭环对抗安全考官”为备选；含 5 张高清架构/定位/甘特/2027 投稿时间轴图、全页演讲者备注与论文截图预留框）。
9. **[09_systematic_paper_reading_guide.md](./09_systematic_paper_reading_guide.md)** 🎯 **阶段性科研预研总结与方向 A（IROS 2027 `2027-03-01` 冲刺）执行总纲（v4 · 多智能体协同底座）**
   - `12.21` 周会拍板定调后的**当前唯一活跃执行总纲**：总结前期预研闭环成果，正式锁定**方向 A（过驱动 4WID-4WIS 单车在复杂摩擦、功率/超级电容包络约束与局部退化下的半参数潜世界模型及防遗忘持续在线适应）**冲刺 **IROS 2027（`2027-03-01` 截稿）**；包含三大核心贡献数学设计、`/Users/stardust/NUS/robomaster/27_sim` 可复用模块与只读红线契约、67 天倒排甘特门禁、**5 大子 Agent（Orchestrator / `orca`）零冲突并行分工表与一键启动 Prompt**，以及方向 A 全部已核验参考文献库。
10. **[10_five_year_critical_review_and_scenario_audit.md](./10_five_year_critical_review_and_scenario_audit.md)** 🔥 **近五年（2022–2026）顶会文献批判性重审、盲区审计与立项重构报告（最新必读）**
   - 基于 2022–2026 五年顶刊顶会拉网（`Nature` / `Science Robotics` / `IEEE T-RO` / `IJRR` / `RSS` / `CoRL` / `CVPR` / `RA-L` + `Dr. Xu Yuecong` 近五年 40 条发表记录与 `SN 106–113` 课题册）及 **24 篇核心论文全文逐页核验（`[FULLTEXT-VERIFIED]`）**，深度复盘前序工作的六大系统性局限（含 `CoSeek`/`CARE`/`EleNav`/`Feel-WM`/`PIA` 等关键事实纠偏）、补齐各方向遗漏的高价值工业/野外场景、新增被雪藏的 **第五大黄金方向（Direction E：独立双轴云台-全向底盘解耦主动感知与持续追踪，盘活 `27_aimbot_software`）**，并给出 3 套升级版冲顶立项方案与 `v4.pptx` 汇报防追问备忘单。
11. **[11_world_model_open_problems_and_scenario_guide.md](./11_world_model_open_problems_and_scenario_guide.md)** 🧭 **世界模型双综述（2026）深度缺口剖析、前序文献死穴汇总与“顶会场景叙事”破局指南**
   - 直接基于 `Hou et al. (2026)`（43 页全文）与 `Nguyen & Hong (2026)`（74 页全文）PDF 逐节核对，补齐前序草稿遗漏的四大战略级盲区（故障恢复与临界态数据匮乏、`Unsafe Simulation` 有瑕梦境自信致死、Sim-to-Real 信任边界缺失、评估器排序失真），汇总 35+ 篇已读论文在五大真实场景下的未解死穴，并系统解答“如何讲出极具画面感的顶会大考场景（Crucible Scenario）而绝不退化为单一车型专题报告”。
