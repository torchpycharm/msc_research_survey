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
9. **[09_systematic_paper_reading_guide.md](./09_systematic_paper_reading_guide.md)** 📚 **系统化论文阅读指南（精读 + 泛读 3 周路线图）**
   - 精选 9 篇必啃精读 + 18 篇拓宽泛读（共 27 篇 API 核验顶会文献），按 Phase 0–3 循序渐进排布；每篇给出阅读重点、必带问题（Reading Questions）、PPT 截图位与 6 行结构化读书笔记模板。
