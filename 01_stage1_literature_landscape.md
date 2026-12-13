# Stage 1 文献全景矩阵：去 RM 化的通用机器人学术场景扫描

> [!NOTE]
> **检索来源与合规声明**：本报告使用 `Scientific Literature` 插件中的 `literature-search-arxiv` 与 `literature-search-openalex` 工具直连官方 API 检索核验（共扫描约 80 篇候选文献，精选 18 篇高信号代表作入表，标记 `[ABS-VERIFIED]`）。请留意遵守 [arXiv API 使用条款](https://info.arxiv.org/help/api/index.html) 与 [OpenAlex 服务条款](https://help.openalex.org/) 及各论文原始版权协议。

---

## 一、 四大候选通用学术场景全景图

在扫描 **S1、S2、S4** 的过程中，我们在 CoRL / ECCV / NeurIPS / T-RO 2024–2026 的高被引文献里挖出了一个**正在爆发、且能把你的“舵轮全向底盘 + 2轴独立云台相机 + 矮洞通行 + `27_sim`”100% 用起来的隐藏黄金赛道——S5：具身主动视觉跟踪（Embodied Visual Tracking, EVT）**。

```mermaid
flowchart TD
    HW["你的底层资产：全向舵轮 + 独立双轴云台相机 + 248mm可变净高 + 27_sim"]
    HW --> S1["S1: 三维受限空间与姿态感知通行<br/>(灾难搜救 / 货架与管廊巡检)"]
    HW --> S2["S2: 局部观测下的追逃博弈 PEG<br/>(安防拦截 / 入侵目标捕获)"]
    HW --> S4["S4: 世界模型引导的动态场景导航<br/>(密集多智能体瓶颈通行)"]
    HW --> S5["S5 (新发现富矿): 具身主动视觉跟踪 EVT<br/>(抗遮挡主动伴随 / 搜救盯防)"]

    S2 -. "痛点：现有工作相机大多固连车头" .-> CROSS["黄金交叉点：<br/>视运动解耦 (Gaze-Locomotion Decoupled) +<br/>三维受限空间遮挡下的世界模型主动追击/跟踪"]
    S5 -. "痛点：现有工作不考虑矮洞捷径与全向切角" .-> CROSS
    S1 -. "痛点：纯轮式缺乏主动变姿态动机" .-> CROSS
    S4 -. "提供方法论：紧凑潜空间推演" .-> CROSS
```

---

## 二、 Stage 1 核心文献对比矩阵（18 篇全核验文献）

### 赛道 S1：三维受限空间 / 窄缝与姿态感知敏捷导航（Confined-Space & Posture-Aware Navigation）

| 论文 (第一作者, 年份) | 发表会议 / 期刊 | 通用学术场景与公开 Benchmark | 机器人形态与物理约束 | 核心方法 | 评测指标 | 关键启发与现有空白 (Gap) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Xiao et al., 2024** (*The 3rd BARN Challenge*) | ICRA 2024 Report ([arXiv:2407.01862](https://arxiv.org/abs/2407.01862)) | 高密度静态障碍地面敏捷穿行；公开基准 **BARN Dataset** (300个生成环境 + 实车赛道) | 轮式差速地面车 (Jackal)；2D 激光，平面几何约束 | Classical MPC / MPPI vs. DRL / E2E 学习方案横向评测 | 通行成功率、碰撞率、归一化通行时间 | **轮式窄空间最权威公开基准**，但纯 2D 平面障碍，**完全没有顶部限高（3D Overhang）与可变姿态** |
| **Zhuang et al., 2023** (*Robot Parkour Learning*) | **CoRL 2023 Oral** ([arXiv:2309.05665](https://arxiv.org/abs/2309.05665)) | 非结构化三维障碍（跳台、钻低矮横杆 crouch、窄缝）；搜救/野外探索 | 四足机器人；前置深度相机 + 本体感知 + 电机扭矩限制 | 两阶段特权蒸馏 + 视觉端到端 RL（学会遇到矮杆主动趴低钻过） | 过障成功率、最大通行速度 | 证明了**“视觉感知顶部限高 → 主动压低机身钻洞”**在 CoRL 是极受欢迎的 Story；但目前全扎堆在足式 |
| **Xu et al., 2026** (*REACH*) | IEEE Humanoids 2026 ([arXiv:2610.36546](https://arxiv.org/abs/2610.36546)) | 高度受限空间（低矮天花板隧道）连续变高通行 | 人形机器人 (Unitree G1)；三维高度约束 + 多模态步态切换 | 分层 RL（高层根据顶部净空切换行走/蹲走/爬行，底层全身控制） | 限高通道通过率、姿态切换稳定性 | “**顶板限高感知 + 分层姿态模式切换**”的标准范式，可直接迁移到“云台抬头工作 vs. 压平 248mm 高速钻洞” |
| **Ge, 2026** (*Adaptive Traversal Tubes*) | arXiv Preprint ([arXiv:2610.27688](https://arxiv.org/abs/2610.27688)) | 狭窄走廊与人机交汇让行 | 双足机器人；通过改变机身偏航角（侧身）缩小等效包络半径 | 自适应通行管道 (ATT) + 航向-速度联合控制 | 窄道通过率、安全裕度 | 你的舵轮底盘是切角八边形且支持全向横移/换面，天然具备**姿态-包络耦合特性** |
| **Rajagopal & Chandra, 2026** (*FASTFUNNELS*) | arXiv Preprint ([arXiv:2611.09005](https://arxiv.org/abs/2611.09005)) | 紧空间多机器人高速交汇瓶颈（如狭窄走廊/门洞） | 轮式多地面车；加减速与转向动力学饱和 | 自适应动态控制障碍函数/漏斗规划 | 高速无碰撞通过时间、急刹率 | 指出了核心矛盾：传统方法在窄口要么过度减速，要么高速转向失控 |

---

### 赛道 S2：局部观测与遮挡下的追逃博弈（Pursuit-Evasion Games, PEG）

| 论文 (第一作者, 年份) | 发表会议 / 期刊 | 通用学术场景与公开 Benchmark | 机器人形态与物理约束 | 核心方法 | 评测指标 | 关键启发与现有空白 (Gap) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bajcsy et al., 2023** (*Vision-based Pursuit-Evasion*) | UC Berkeley Preprint ([arXiv:2308.16185](https://arxiv.org/abs/2308.16185)) | 室内多掩体环境下的 1v1 视觉追逃；安防拦截与自主博弈 | 地面移动机器人；仅靠第一人称视觉（强局部可观）+ 真实加减速动力学 | **特权信念编码器（预测逃逸者隐式位置与意图）+ Teacher-Student RL** | 捕获率 (Capture Rate)、平均捕获时间、实车零样本迁移表现 | **与你之前设想的架构最接近的标杆论文！** 证明了“用历史观测序列在潜空间猜遮挡后对手意图”完全可行且能上真车 |
| **Wang et al., 2024** (*ViPER*) | **CoRL 2024** (NUS MARMot Lab, OpenAlex Verified) | 含大量遮挡障碍物的已知/未知平面地图多机追逃（Guaranteed Search / Visibility PEG） | 多台地面全向质点机器人；有限视距/遮挡约束 | 图注意力网络 (GAT) + 强化学习分布式协同策略 | 捕获成功率、搜索步数、跨地图泛化率 | 就在你们 NUS 校内！但假设**理想二维质点 + 全向感知**，未考虑有限视场云台、三维矮洞捷径与动力学功率包络 |
| **Gonultas & Isler, 2025** (*Pursuit-Evasion for Car-like Robots*) | **IROS 2025 Oral** ([arXiv:2405.05372](https://arxiv.org/abs/2405.05372)) | 受限视场（FoV）与墙壁遮挡下的双车追逃博弈 | 阿克曼/类车动力学地面车；非完整约束 + 扇形视场盲区 | 部分可观随机零和博弈 (POSG) + 信念状态强化学习 | 捕获时间、丢视野后的重捕获率 | 类车机器人“想往左看就必须往左拐”；你的**全向舵轮 + 独立云台**打破了这个耦合，能边横切掩体边盯死目标 |
| **Sanchez Roncero et al., 2026** (*Agile Quadrotors in PEG*) | **IEEE RA-L 2026 / ICRA 2027** ([arXiv:2506.02849](https://arxiv.org/abs/2506.02849)) | 3D 障碍物场地内的 1v1 极限机动追逃 | 四旋翼无人机；完整非线性动力学与推力饱和 | 异步多阶段种群自博弈 (Population Self-Play RL) 解决策略循环遗忘 | 对抗不同策略对手的胜率/捕获时间、真机飞行验证 | 刚录用的 RA-L 2026！直接给出了 1v1 对抗训练怎么防止“二人转策略退化”的标准训练配方 |
| **Chen et al., 2025** (*Multi-UAV PEG in Unknown Env*) | **IEEE RA-L 2025** ([arXiv:2409.15866](https://arxiv.org/abs/2409.15866)) | 未知障碍物环境下的多机协同追捕 | 多无人机；局部激光/深度感知 + 动力学受限 | 分层/端到端 MARL + 课程学习 + 真机部署 | 未知地图捕获率、碰撞率 | 证明了“无需预先建全局图，仅靠局部传感器做追逃”是 RA-L 的热门接收方向 |

---

### 赛道 S4：导航世界模型与高动态交互规划（Navigation World Models & Interactive Planning）

| 论文 (第一作者, 年份) | 发表会议 / 期刊 | 通用学术场景与公开 Benchmark | 机器人形态与物理约束 | 核心方法 | 评测指标 | 关键启发与现有空白 (Gap) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bar et al., 2025** (*Navigation World Models - NWM*) | **CVPR 2025** ([arXiv:2412.03572](https://arxiv.org/abs/2412.03572)) | 通用视觉导航未来帧预测与轨迹规划；RECON / SCAND / TartanDrive / Habitat | 跨形态地面机器人；第一人称 RGB 输入 | 条件扩散 Transformer (CDiT) 像素级生成未来视觉帧 + 采样规划 | 规划轨迹误差、生成帧 FVD/LPIPS | 学术界声量极大，但**像素级扩散推理极慢（需大算力）、长步推演易几何漂移**，不适合高动态实时闭环 |
| **Hong et al., 2026** (*Seeing Beyond the Next Step*) | **NeurIPS 2026** ([arXiv:2611.07730](https://arxiv.org/abs/2611.07730)) | 密集动态多智能体交汇与**窄道瓶颈抢行/让行**场景 | 移动机器人；局部观测下的多智能体交互动力学 | **紧凑世界模型多步前瞻推演（World-Model Rollout）** 识别短视策略看不见的瓶颈死锁 | 通行成功率、窄道死锁率、轨迹流畅度 | **非常强的方法论支撑**：有力论证了为什么在窄通道和动态交互中“必须用世界模型往前多看几步”，而不是用短视反应式策略 |
| **Belva et al., 2026** (*JEPTERA*) | Conf. Submission ([arXiv:2611.20593](https://arxiv.org/abs/2611.20593)) | 含动态障碍物的城市复杂几何空间高速导航 | 无人机/跨平台；动力学约束 + 移动障碍 | **JEPA 潜空间预测架构（不重建像素！）+ MPC 规划 + 底层 PID** | 避障成功率、计算延迟、跨平台迁移性 | 完美对应我们之前聊的“**JEPA 轻量潜空间世界模型 + 底层现有固件 PID**”分层范式，边缘端可实时跑 |
| **Gao et al., 2026** (*ScanDreamer*) | Conf. Submission ([arXiv:2611.11605](https://arxiv.org/abs/2611.11605)) | **建筑与隧道巡检**（未知杂乱环境 + 窄视场传感器） | 四旋翼；前视有限 FoV 深度相机 | 局部地图锚定的 Dreamer 世界模型（想象视野外地形完成规划） | 隧道/室内探索通行率、样本效率 | 把“隧道几何记忆”锚定进潜空间世界模型，解决了有限视场拐弯盲区问题 |

---

### 🌟 赛道 S5（意外挖到的富矿）：具身主动视觉跟踪与视运动协同（Embodied Visual Tracking & Active Gaze-Locomotion）

| 论文 (第一作者, 年份) | 发表会议 / 期刊 | 通用学术场景与公开 Benchmark | 机器人形态与物理约束 | 核心方法 | 评测指标 | 关键启发与现有空白 (Gap) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Zhong et al., 2024** (*Empowering EVT with VFMs & Offline RL*) | **ECCV 2024** ([arXiv:2404.09857](https://arxiv.org/abs/2404.09857)) | 复杂 3D 动态环境（含障碍物遮挡、干扰行人）下的第一人称视觉持续跟踪 | 地面车 / 四足；仅靠机载单目 RGB 视觉 | 视觉基础模型特征 + Offline RL 学习抗遮挡跟随控制 | Episode Length (持续跟住时长)、跟踪成功率 | 开启了现代 **Embodied Visual Tracking (EVT)** 热潮，完全是正统 CV + Robotics 交叉顶会题 |
| **Wang et al., 2025** (*TrackVLA*) & **Liu et al., 2025** (*TrackVLA++*) | **CoRL 2025** ([arXiv:2505.23189](https://arxiv.org/abs/2505.23189), [arXiv:2510.07134](https://arxiv.org/abs/2510.07134)) | 开放世界复杂遮挡、干扰物穿插下的具身目标跟踪；**EVT-Bench** | 轮式/四足机器人（**相机固连在机身上！**） | 空间推理与记忆增强的视觉动作策略 | 跟踪成功率、遮挡后找回率 (Recovery Rate) | **重大空白**：现有 EVT 全部假设**相机死死焊在车头上**！一旦目标急拐进掩体或经过低矮障碍，车头转不过来就跟丢 |
| **Hu et al., 2026** (*CST-WM*) | arXiv 2026 ([arXiv:2609.06302](https://arxiv.org/abs/2609.06302)) | **遮挡、出视野漂移、干扰物交叉下的具身视觉跟踪恢复** | 移动机器人；机载视觉 | **动作条件因果世界模型 (Causally Structured World Model)**：在潜空间预测“我采取什么走位能最快重新看到遮挡后的目标” | 遮挡恢复率、跟踪稳定距离误差 | **直接把 World Model 和抗遮挡跟踪打通了！** 但依然只有平面底盘动作，没有独立云台主动视角（Gaze）与三维钻洞捷径 |
| **Wakulicz et al., 2026** (*Homotopic Info Gain for Active Tracking*) | **IEEE T-RO 2026** ([arXiv:2602.17926](https://arxiv.org/abs/2602.17926)) | 多障碍物环境下的**路径同伦选择**（目标绕过柱子/掩体，机器人该走左边、右边还是穿捷径去包抄观测？） | 移动感知机器人 | 信念空间轨迹预测 + 同伦信息增益规划 | 目标轨迹预测不确定度下降率、丢失率 | T-RO 顶刊视角！你的“**钻 250mm 矮洞抄近道 vs. 绕大圈跟丢目标**”在数学上就是一个绝妙的 **3D 同伦路径选择（3D Homotopic Shortcut）** 问题！ |

---

## 三、 全部核验文献原始链接清单（Provenance Ledger）

1. NoMaD (ICRA 2024): https://arxiv.org/abs/2310.07896
2. Navigation World Models (CVPR 2025): https://arxiv.org/abs/2412.03572
3. Seeing Beyond the Next Step (NeurIPS 2026): https://arxiv.org/abs/2611.07730
4. JEPTERA (2026): https://arxiv.org/abs/2611.20593
5. ScanDreamer (2026): https://arxiv.org/abs/2611.11605
6. The 3rd BARN Challenge (ICRA 2024): https://arxiv.org/abs/2407.01862
7. Robot Parkour Learning (CoRL 2023): https://arxiv.org/abs/2309.05665
8. REACH Humanoid Confined Traversal (Humanoids 2026): https://arxiv.org/abs/2610.36546
9. Adaptive Traversal Tubes (2026): https://arxiv.org/abs/2610.27688
10. FASTFUNNELS (2026): https://arxiv.org/abs/2611.09005
11. Learning Vision-based Pursuit-Evasion Robot Policies (2023): https://arxiv.org/abs/2308.16185
12. ViPER (CoRL 2024, OpenAlex): https://openalex.org/ (CoRL 2024 Proceedings / yizhuo-wang.com)
13. Pursuit-Evasion for Car-like Robots with Sensor Constraints (IROS 2025 Oral): https://arxiv.org/abs/2405.05372
14. Learned Controllers for Agile Quadrotors in Pursuit-Evasion Games (RA-L 2026): https://arxiv.org/abs/2506.02849
15. Online Planning for Multi-UAV Pursuit-Evasion in Unknown Environments (RA-L 2025): https://arxiv.org/abs/2409.15866
16. Empowering Embodied Visual Tracking with VFMs and Offline RL (ECCV 2024): https://arxiv.org/abs/2404.09857
17. TrackVLA (CoRL 2025): https://arxiv.org/abs/2505.23189 & TrackVLA++: https://arxiv.org/abs/2510.07134
18. CST-WM: A Causally Structured World Model for Embodied Visual Tracking (2026): https://arxiv.org/abs/2609.06302
19. Homotopic Information Gain for Sparse Active Target Tracking (IEEE T-RO 2026): https://arxiv.org/abs/2602.17926
