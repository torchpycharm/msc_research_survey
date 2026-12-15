# 系统化论文阅读指南：紧凑潜空间世界模型 × 真机快速适应 × 未知空间与闭环安全

> [!NOTE]
> **适用范围与阅读原则**
> - **研究者**：张方宇（NUS MSc CEG） | **导师**：`Dr. Xu Yuecong`（NUS ECE）
> - **目标框架**：以 **紧凑潜空间世界模型（TD-MPC2 / JEPA）** 为统一引擎，主攻 **方向 1（仿真先验 + 真车部署期快速在线自适应，涵盖地形打滑、瞬态功率/超容缓冲突变与动态人机混行）**，同步掌握 **方向 2（未知与遮挡空间 3D 激光世界模型）** 与 **方向 3（物理闭环对抗安全考官）**。
> - **总清单规模**：精选 **9 篇精读（Deep Reading） + 18 篇泛读（Broad Reading）**（全部 27 篇均经 arXiv / OpenAlex API 核验，零虚构引文）。
> - **标签说明**：`[FULLTEXT-VERIFIED]` 表示此前已核验全文；`[ABS-VERIFIED]` 表示经 API 核验摘要与元数据。点开 arXiv 链接后，2025–2026 论文优先点击右侧 **`HTML (experimental)`** 在线阅读与截图，效率最高。

---

## 一、 怎么读才不困、不迷路？（3 周系统阅读总地图）

不要按年份或字母表乱读，也不要每一篇都从第一页逐字啃到附录！请严格按下面 **4 个阶段（先底座 → 再主攻 → 后两翼）** 推进，配合**“精读啃骨头、泛读画地图”**的节奏：

| 阶段与周期 | 核心目标 | 精读清单（每篇 1.5–2.5h） | 泛读清单（每篇 15–25min） | 阶段产出 |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 0：底座筑基**<br>（Day 1–3） | 吃透潜空间世界模型训练、MPPI 规划与 Sim-to-Real 迁移全链路 | `TD-MPC2`、`PIA` | `DINO-WM` | 读懂后续所有论文的符号、Loss 与真车部署范式 |
| **Phase 1：主推方向 1 攻坚**<br>（Day 4–12） | 彻底掌握潜世界模型在线 TTA、反事实监督、回合内功率/物理突变与动态干扰解耦 | `MeTAPlan`、`OpTTA`、`ShiftWM-Bench`、`CALI`、`TERRA` | `TEMPO`、`ReKAP`、`Feel-WM`、`Battery-Aware RL`、`Seeing Beyond`、`EleNav`、`RCRA` | 补齐 PPT Slide 6 截图；形成方向 1 的精确公式与基线列表 |
| **Phase 2：备选方向 2 拓展**<br>（Day 13–16） | 掌握激光世界模型如何预测遮挡盲区与指导主动探索/安全避险 | `WOLF` | `OcclusionCBF`、`Seen2Map`、`LoGo`、`GLAM`、`OccMamba`、`ETH SRU` | 补齐 PPT Slide 8 截图；判断是否融合盲区安全模块 |
| **Phase 3：备选方向 3 拓展**<br>（Day 17–20） | 掌握“去游戏化”的闭环对抗安全考官与“以考促训”策略加固范式 | `CrashDojo` | `OnCue`、`Survivorship Bias`、`LILI`、`HOP` | 补齐 PPT Slide 9 截图；打通与 `Dr. Xu Yuecong` 反应式世界模型的联系 |

---

## 二、 精读文献指南（9 篇核心必啃：逐模块、逐公式、逐实验拆解）

> **精读铁律**：每篇花 **1.5–2.5 小时**，重点读 **Introduction + Method（数学符号与损失函数）+ Key Experiment Setup + Limitations**，跳过冗长的附录证明。必须带着下方给出的 **Reading Questions** 去读，并在读完后填完文末的【6 行笔记卡】。

---

### Phase 0：统一潜空间世界模型底座（2 篇精读）

#### 🔥 精读 #1：`TD-MPC2` — 紧凑潜空间世界模型的代码与算法母本
- **完整信息**：Hansen, N., Su, H., & Wang, X. *TD-MPC2: Scalable, Robust World Models for Continuous Control* (**ICLR 2024**) `[ABS-VERIFIED]`
- **链接**：https://arxiv.org/abs/2310.16828 （附官方开源 PyTorch 仓库，读完论文直接对照源码）
- **为什么必精读**：你的统一底座就是 `TD-MPC2` 这类隐式（不重建像素）潜空间世界模型。不搞懂它的 5 个网络组件和 MPPI 规划细节，后面看 `PIA`、写自己的解耦分支与在线 TTA 都会卡壳。
- **阅读路线图**：
  - **精读**：Sec. 2（背景与符号）、Sec. 3（核心 5 大组件：Encoder $h$、Latent Dynamics $d$、Reward $R$、Terminal Value $Q$、Policy Prior $\pi$，以及 SimNorm 归一化与训练目标）、Sec. 3.2（潜空间 MPPI 推理规划流程）。
  - **略读**：多任务 80-task 大规模扩展实验（你只需要单/多场景连续移动机器人控制）。
- **带着这 3 个问题去读**：
  1. 为什么 `TD-MPC2` 不重建原始观测 $o_t$，只用自洽潜状态预测损失（Consistency Loss）就能学出稳定的潜动力学？SimNorm 在防表征坍缩里起了什么作用？
  2. 测试期 MPPI 是怎么结合策略先验 $\pi$ 采样候选动作序列、并在潜空间 rollout $H$ 步打分的？单步规划耗时为什么能压到 $<5\text{ ms}$？
  3. 如果我想把**瞬态功率上限 $P_{\text{lim}}$ 和超级电容剩余缓冲 $E_{\text{buf}}(t)$** 塞进这个世界模型，应该放在状态 $s_t$、潜变量 $z_t$ 还是显式物理动力学约束层里？
- **重点看图表**：Method 章节的整体组件公式表与训练/推理伪代码。

#### 🔥 精读 #2：`PIA` — 仿真先验潜世界模型上真车在线适应的工程范本
- **完整信息**：Remonda, A., Xi, J., Hansen, N. et al. *Simulation Priors for Rapid Adaptation in Model-Based RL for Autonomous Racing* (Oct 2026) `[FULLTEXT-VERIFIED]`
- **链接**：https://arxiv.org/abs/2610.26757
- **为什么必精读**：这是和你课题骨架最接近的一篇直接前作！它把仿真里预训练的 `TD-MPC2` 当作先验，直接迁到真实 F1TENTH 高速轮式车上做快速动力学适应——**既是你的最强 Baseline，又是你论文找 Gap 的靶子**。
- **阅读路线图**：
  - **精读**：Sec. III–IV（如何从低保真仿真过渡到真机在线微调、如何用集成不确定性惩罚防止模型在未见状态胡乱乐观）、Sec. VI（真机实验设置与圈速适应曲线）、**Sec. VIII Limitations（必逐字细读！）**。
- **带着这 3 个问题去读**：
  1. 真车上只采了几分钟数据，为什么直接微调 `TD-MPC2` 会灾难性遗忘或过拟合？`PIA` 是怎么把仿真经验池和真机在线数据混合回放的？
  2. 对比 `27_sim`（1 kHz MuJoCo + 超容功率）和 `PIA` 用的低保真赛车仿真，我们的高保真仿真先验能额外提供哪些物理结构信息？
  3. **核心 Gap 定位**：`PIA` 原文 Sec. VIII 亲口承认哪两大局限（机载复杂几何传感器、存在动态对手/外部强随机扰动）？这正好如何引出你的方向 1 创新点？
- **重点图表与 PPT 截图位**：System Overview 架构图；真机在线适应圈数曲线；Sec. VIII 局限性原话。

---

### Phase 1：主推方向 1 核心攻坚（5 篇精读）

#### 🔥 精读 #3：`MeTAPlan` — 为什么普通在线 TTA 会把潜世界模型“改坏”？
- **完整信息**：Inoue, R. et al. *Meta-Learned Test-Time Adaptation of Latent World Models via Counterfactual Supervision* (Dec 2026, NTT & Keio) `[FULLTEXT-VERIFIED]`
- **链接**：https://arxiv.org/abs/2612.03543
- **为什么必精读**：**2026 年底世界模型 TTA 领域极具洞察力的算法论文**！它直接揭示了“部署期拿真实轨迹微调世界模型反而让规划掉点”的反直觉机制，并提出了完美适配你 `27_sim` MuJoCo 的**状态分叉反事实监督（Simulator Branching）**。
- **阅读路线图**：
  - **精读**：Sec. 1–2（Figure 1 痛点实证：已执行动作 vs 未执行候选动作的预测误差分化）、Sec. 3（如何用仿真器状态快照分叉出反事实未来，元学习不同参数组的在线自适应更新率）、Sec. 4 消融实验。
- **带着这 3 个问题去读**：
  1. 为什么在部署期用刚走过的轨迹 $(z_t, a_t, z_{t+1})$ 做一步梯度下降后，模型对规划器正在评估的其他候选动作 $\tilde{a}_t \neq a_t$ 反而预测更差了？
  2. `MeTAPlan` 元训练期利用仿真器分叉（Simulator Branching）构造反事实监督的具体损失函数怎么写？在你的 `27_sim` MuJoCo 里调用 `mj_getState / mj_setState` 是否能一行代码复现？
  3. 它在推理期只微调哪些参数组？计算延迟能否满足你 Orin NX 上 20–50 Hz 的实时控制周期？
- **重点图表与 PPT 截图位**：**Figure 1（必看，强烈建议截进 PPT Slide 6 框 2）**；Simulator Branching 流程图。

#### 🔥 精读 #4：`OpTTA` — 面向“规划”而非仅面向“预测”的在线世界模型 TTA
- **完整信息**：Mete, A., Kalathil, D., & Kumar, P. R. *Adapt for Planning, Not just Prediction: Optimistic Test-Time World Model Adaptation* (**CoRL 2026 Workshop on Pretrain to Adapt**) `[ABS-VERIFIED]`
- **链接**：https://arxiv.org/abs/2610.35636
- **为什么必精读**：和 `MeTAPlan` 形成绝佳双星互补！`MeTAPlan` 从“反事实训练监督”解决闭环 TTA 退化，`OpTTA` 则从**自适应控制理论（Reward-Biased MLE）**直接改造部署期的在线 TTA 损失函数——非常轻巧、零额外交互样本，且直接呼应 `Dr. Xu Yuecong` 对理论严谨 TTA 的偏好！
- **阅读路线图**：
  - **精读**：Problem Formulation（为什么闭环规划中的 TTA 与离线监督学习本质不同）、OpTTA 两项联合目标函数（Observed Transition Prediction Loss + Optimistic Goal-Reaching Planning Cost）、与 `AdaJEPA`（纯预测 TTA）的对比实验。
- **带着这 3 个问题去读**：
  1. 为什么“模型预测 MSE 更低”不一定等于“规划成功率更高”？（提示：规划器只关心通向目标那条路上的模型是否准确，而不是在失败原地打转的区域拟合得多准！）
  2. 目标函数里加上“乐观规划代价项”会不会让世界模型出现幻觉（把本来撞障的动作脑补成能到达目标）？作者怎么平衡两项权重？
  3. 能否把 `OpTTA` 的“规划导向在线更新”和 `MeTAPlan` 的“反事实元初始化”结合，用在你的移动机器人功率/摩擦偏移场景里？

#### 🔥 精读 #5：`ShiftWM-Bench` — 回合内隐藏动力学/功率突变的标准问题定义
- **完整信息**：Ye, X.-J. & Wang, Y.-G. *ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts* (Dec 2026) `[FULLTEXT-VERIFIED]`
- **链接**：https://arxiv.org/abs/2612.01237
- **为什么必精读**：这是为你**把“超级电容缓冲耗尽 / 功率骤降 / 临时载重 / 地面突滑”包装成顶级学术问题**提供完美数学定义和评测范式的论文！
- **阅读路线图**：
  - **精读**：Benchmark 设计（三种回合内隐藏突变：执行器出力缩放、控制延迟、物理摩擦）、冻结世界模型暴跌分析、作者提出的**不改权重的在线潜信念恢复（Latent Belief Recovery）**算法。
- **带着这 3 个问题去读**：
  1. 对比“改权重 TTA”（如 `MeTAPlan`/`OpTTA`）和“不改权重、只在线更新潜信念状态”（如 `ShiftWM-Bench`），两者在**响应速度（秒级 vs 毫秒级）**与**应对剧烈 OOD 偏移上限**上各自有什么优缺点？
  2. 你在 `27_sim` 里的“持续功率上限 $P_{\text{cont}}$ + 瞬态缓冲 $E_{\text{buf}}(t)$ 耗尽触发加速度骤降”，在数学上是不是恰好构成一种**状态触发的回合内动力学突变（State-Triggered Within-Episode Shift）**？
  3. 它的评测指标（成功率、恢复延迟、突变前后曲线）有哪些可以直接搬进你的实验章节？
- **重点图表与 PPT 截图位**：Within-Episode Shift 分类图；冻结模型 47.7% → 在线恢复 72.7% 对比柱状图（**建议截进 PPT Slide 6 框 1**）。

#### 🔥 精读 #6：`CALI` — 为什么出现移动行人/干扰车会让潜世界模型彻底崩盘？
- **完整信息**：Li, J. & Song, Z. *Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models* (Dec 2026) `[FULLTEXT-VERIFIED]`
- **链接**：https://arxiv.org/abs/2612.07779
- **为什么必精读**：当你把世界模型从静态空地搬到**动态人机混行走廊或多车环境**时，这是最致命的一道暗礁！`CALI` 用铁一般的实验数据（92.0% → 16.9%）证明了为什么必须显式把“自车动作引起的物理变化”和“外部物体的独立运动”解耦。
- **阅读路线图**：
  - **精读**：Sec. 1–2（为什么仅靠数据增强/不变性表征不够，什么是潜空间混杂归因）、Sec. 3（$\Delta z$ Action-Grounding 因果锚定损失与架构设计）、Sec. 4 动态干扰物实验。
- **带着这 3 个问题去读**：
  1. 论文标题“Invariance Is Not Enough（光靠不变性不够）”到底在批判什么？为什么把干扰物直接丢进数据增强里训，JEPA 还是会崩？
  2. 它的动作因果锚定（Action-Grounding）具体是怎么强制潜空间只响应自车控制输入 $a_t$ 的？
  3. **关键跃升思考**：`CALI` 是把外部移动物体当成“纯干扰噪声”滤掉；但在机器人走廊混行避障里，行人虽然不受我直接控制，却**不能滤掉**（撞到就失败了！）——这不正是你提出**双分支解耦（$z^{\text{phys}}_t$ 锚定自车物理/功率 + $z^{\text{int}}_t$ 独立建模外部动态体交互）**的最强动机吗？！
- **重点图表与 PPT 截图位**：**Figure 1 失败动机图 + 92.0% → 16.9% 掉点柱状图（极佳的 PPT Slide 6 框 1 素材！）**。

#### 🔥 精读 #7：`TERRA` — 仿真世界模型迁移到轮式真车仅需 3–5 次试错的巅峰示范
- **完整信息**：Levy, J. et al. *Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation* (**CoRL 2026**) `[ABS-VERIFIED]`
- **链接**：https://arxiv.org/abs/2610.38657
- **为什么必精读**：CoRL 2026 正会录用！如果你想知道“仿真训世界模型 + 轮式真车快速在线适应”发顶会时，**故事怎么讲、实车实验怎么设计、审稿人最买账什么指标**，这篇就是教科书级样板。
- **阅读路线图**：
  - **精读**：Reward-Weighted World Model Adaptation（为什么不平等拟合所有转移，而要按任务回报加权）、Loss Predictor 引导 MPC 主动试探（Targeted Exploration）、ERNEST 轮式真车在松软陡坡上 3–5 次试错恢复的实验设计。
- **带着这 3 个问题去读**：
  1. 在真车部署期，机器人怎么知道“哪些动作最能暴露当前世界模型的致命误差”，从而主动去试探最关键的物理参数，而不是盲目随机探索浪费时间？
  2. 对比 `TERRA`（主动试探暴露误差）和 `OpTTA`（乐观规划更新），两者有没有统一之处？
  3. 它的真机实验指标（完成时间、达到首次成功消耗的能量 Energy to First Success、3–5 次尝试恢复曲线）如何复制到你的 `Mid-360` 哨兵地面/功率突变实测里？
- **重点图表与 PPT 截图位**：真机 3–5 次尝试快速恢复曲线图（**极佳的 PPT Slide 6 框 2 素材**）。

---

### Phase 2 & Phase 3：两大备选方向各自 1 篇必精读标杆（2 篇精读）

#### 🔥 精读 #8（备选方向 2 标杆）：`WOLF` — 用激光世界模型“看穿”遮挡盲区
- **完整信息**：*WOLF: World Model Guided LiDAR Exploration with Predictive Frontiers* (Sep 2026) `[ABS-VERIFIED]`
- **链接**：https://arxiv.org/abs/2609.23656
- **为什么必精读**：这是你关心的“03 文档流派 3 & 5（未知空间感知）”在 2026 年最惊艳的世界模型化代表作！而且它用的传感器就是 **LiDAR**（直接对口你的 `Livox Mid-360`），且跑通了机载实时在线推理。
- **阅读路线图**：
  - **精读**：Recurrent LiDAR World Model 的输入输出表征（如何把局部激光扫描编码进循环空间记忆，根据候选动作预测遮挡区后的占据与可见性）、Predictive Frontier 融合机制（置信度、分支一致性）、机载计算耗时与真机部署架构。
- **带着这 3 个问题去读**：
  1. 它没有用笨重的 3D 像素扩散，那它的循环世界模型到底预测的是什么维度的占据/可见性网格？推理频率能到多少 Hz？
  2. 怎么区分“模型瞎编的未知通道”和“高置信度值得探索的预测前沿”？（重点看它的 Confidence & Branch Agreement 机制！）
  3. 如果我们不拼大隧道建图，而是把这套“预测遮挡区背后局部占据”的模块搬到走廊拐角高速避险上，能怎么和你的全向底盘 + 独立云台结合？
- **重点图表与 PPT 截图位**：激光测量前沿 vs 预测前沿对比图 + 隧道覆盖率 42.1% → 98.4% 对比表（**建议截进 PPT Slide 8 框**）。

#### 🔥 精读 #9（备选方向 3 标杆）：`CrashDojo` — 把可控反应式世界模型做成“闭环安全考官”
- **完整信息**：Jing, B. et al. *CrashDojo: Accident-Grounded World Models as Closed-Loop Safety Examiners for Autonomous Driving Planners* (Nov 2026) `[ABS-VERIFIED]`
- **链接**：https://arxiv.org/abs/2611.35682
- **为什么必精读**：你对“神经对抗模拟器”有浓厚兴趣，同时又希望彻底摆脱“游戏 AI”的割裂感——`CrashDojo` 就是把这套思想搬进正统物理机器人/自动驾驶安全领域的满分范本！同时它的“可控角色与操纵风格”底层思想与 `Dr. Xu Yuecong` 的 SN 106 高度共鸣。
- **阅读路线图**：
  - **精读**：Introduction（为什么仅有碰撞目标的对抗生成器不够，固定回放 vs 无约束重规划的两难困境）、Request-Guided Control of Frozen World Model（如何在闭环响应自车的同时，忠实保持预设的高危对抗意图与时机）、多规划器对比压力测试协议。
- **带着这 3 个问题去读**：
  1. 在闭环对抗测试里，如果自车提前刹车躲开了，对抗智能体怎么既能合理响应（不穿模、不乱撞墙），又继续施加逼真的测试压力？
  2. 它如何定义和量化“一个对抗考官生成的高危场景既够刁钻，又符合真实物理合理性”？（参考它的 Target-Background Contact 与 Off-Road 指标！）
  3. 在 `27_sim` 里，我们能否用类似机制训练一个风格可控的对抗干扰车/行人世界模型，专门用来给方向 1 的在线 TTA 策略做极限压力测试？
- **重点图表与 PPT 截图位**：**Figure 1 闭环安全考官架构示意图（强烈建议截进 PPT Slide 9 框）**。

---

## 三、 泛读文献指南（18 篇拓宽视野：每篇 15–25 分钟，抓核心与截图）

> **泛读三步法（每篇限时 20 分钟）**：① 读 Abstract + Introduction 最后一段（Contribution 列表）；② 精看 **Figure 1 + Method 框图 + 主实验表（Table 1）**；③ 瞄一眼 **Limitations / Conclusion**，记下“它和我的区别”以及“有没有值得放进 PPT 的图”，立刻停手换下一篇！

---

### A. 底座对照与方向 1 泛读组（8 篇：地形、功率、机载 TTA、人机混行）

1. **`DINO-WM`** (*World Models on Pre-trained Visual Features enable Zero-shot Planning*, 2024/2025, LeCun 组) `[ABS-VERIFIED]` — https://arxiv.org/abs/2411.04983
   - **泛读重点**：看 Method 框图即可，理解“冻结预训练表征 + 潜空间动力学预测 + CEM 规划”这套 JEPA 范式（`MeTAPlan`、`OpTTA`、`CALI` 都是在此底座上改进的）。
2. **`TEMPO`** (*Efficient Test-Time Adaptation For Robot Policies*, **NeurIPS 2026**) `[ABS-VERIFIED]` — https://arxiv.org/abs/2610.20318
   - **泛读重点**：看它如何在**边缘算力受限、完全没有外部奖励信号**的情况下，用优先回放“困难样本”稳定自监督在线 TTA，并重点看它的 **Unitree Go2 加配重真机实验设计**（可直接借鉴到你哨兵加配重测试！）。
3. **`ReKAP`** (*Residual Koopman Adaptation of Pretrained World Models*, Dec 2026, 投递 L4DC 2027) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.00711
   - **泛读重点**：看 Abstract 和结论总结表！它很诚实地回答了一个关键工程问题：**“遇到摩擦/载重/地形偏移时，只用一个极轻量的递推最小二乘残差修正到底什么时候有效、什么时候在长推演步长下反而有害？”**——帮你避免走弯路，还能写进 Related Work 论证为什么简单线性残差不够。
4. **`Feel-WM`** (*Feeling Terrain Before Crossing: World Models for Off-Road Navigation*, Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.19863
   - **泛读重点**：看 Figure 1 和 Husky 真车山地实验！学习它如何把**本体感知（打滑、倾斜、震动）与失败风险预测**跟外部观测一起塞进导航世界模型，而不是只预测外部画面。
5. **`Battery-Aware Agile RL`** (*Battery-Aware Reinforcement Learning for Aggressive Quadrotor Flight*, Sep 2026, KTH, 投递 ICRA 2027) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2609.37316
   - **泛读重点**：**专门学习“功率/能量约束”的顶会标准学术写法！** 看它怎么用通用物理语言描述电压骤降/功率限幅、怎么画能量-敏捷度权衡曲线，确保你在论文里把 `27_sim` 的超容功率模型讲得 100% 通用严谨、绝不带比赛术语。
6. **`Seeing Beyond the Next Step`** (*World-Model-Guided Human-Like Navigation in Multi-Agent Scenes*, **NeurIPS 2026**) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.07730
   - **泛读重点**：看它揭示的**窄通道死锁与切入人流**失败案例（Figure 1），并注意它提出的另一条部署思路：**把世界模型的前瞻能力在训练期蒸馏进轻量单步策略**（可在论文 Discussion 中对比“在线规划推演” vs “训练期前瞻蒸馏”的优劣）。
7. **`EleNav`** (*Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model*, Dec 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.07016
   - **泛读重点**：看它的 **真机电梯口人机混行实验范式**（60 次真机实测成功率与礼让合规率指标），参考如何在教学楼走廊/电梯口设计干净、可量化的动态人机混行实测。
8. **`RCRA`** (*Learning When to Adapt: Reactivity-Conditioned Residual Adaptation under Human-Robot Distribution Shift*, Oct 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2610.25419
   - **泛读重点**：看它如何用 Transformer 从短时运动历史推断**行人反应度（会礼让 vs 死不让路）**，并门控 LoRA 残差在“合作高效”与“保守安全”间在线平滑切换——和你的动态交互分支 $z^{\text{int}}_t$ 高度同构！

---

### B. 方向 2 泛读组（6 篇：盲区安全、生成式 3D 探索、主动视运动耦合）

9. **`OcclusionCBF`** (*Backup Control Barrier Functions for Safe Navigation Among Hidden Dynamic Obstacles*, Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.06342
   - **泛读重点**：**强烈建议翻看它的硬件拐角避险图（适合截进 PPT Slide 8）！** 理解它如何针对盲区“鬼探头”做毫秒级 QP 安全过滤——哪怕你主攻方向 1，这套 Backup CBF 也可以作为你真车实测的**底层硬安全护栏**。
10. **`Seen2Map`** (*Generative 3D Scene Priors for Active Mapping*, Dec 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2612.12324
    - **泛读重点**：看 Figure 1！理解为什么它不解码整个稠密 3D 体素，而是只沿候选视锥用 Rectified Flow 生成未观测表面来打分（计算效率思路非常巧妙，可截进 Slide 8）。
11. **`LoGo: Look-to-Go`** (*Task-Aware Active Perception for End-to-End Legged Mobility*, Nov 2026) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2611.39475
    - **泛读重点**：看它如何联合“往哪看（头部/云台视角）”与“往哪走（底盘移动）”，在不手写信息增益奖励的情况下自然涌现拐角提前探视行为——如果你想用上哨兵的独立云台，这篇必翻。
12. **`GLAM`** (*Training a latent world model over global spatiotemporal memory for active exploration and navigation*, Sep 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2609.14561
    - **泛读重点**：看架构图即可，了解如何把 JEPA 潜世界模型直接建在全局时空地图 token 上，而不是原始单帧图像上。
13. **`OMEGA / OccMamba`** (*IEEE RA-L*, Aug 2024) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2408.10618
    - **泛读重点**：看 Mamba 状态空间模型在 Jetson 上 22 FPS 实时预测遮挡区 3D 占据的工程架构，作为边缘实时部署的参考标杆。
14. **`ETH SRU`** (*Spatially-Enhanced Recurrent Memory for Long-Range Mapless Navigation via End-to-End RL*, **IJRR 2025**, Marco Hutter 组) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2506.05997
    - **泛读重点**：重点看 **为什么普通 GRU/LSTM 记不住空间位置，以及 SRU 如何根据里程计自运动变换隐状态**——这是把空间几何记忆做进循环世界模型时的绝妙小技巧。

---

### C. 方向 3 泛读组（4 篇：可控对抗时间窗、幸存者偏差、风格潜变量谱系）

15. **`OnCue`** (*Generating Safety-Critical Driving Scenarios under Occlusion with Temporal Control*, Nov 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.33439
    - **泛读重点**：**必看 Figure 1 与主实验表（适合截进 PPT Slide 9）！** 重点看它如何精确控制遮挡物的“暴露时刻”和“反应时间窗”，以及用这些生成的对抗样本反过来训练规划器、将碰撞率狂降 **54.8 个百分点**的完整“以考促训”故事线。
16. **`Breaking Survivorship Bias in Driving World Models`** (Nov 2026) `[ABS-VERIFIED]` — https://arxiv.org/abs/2611.11516
    - **泛读重点**：看 Figure 1 对比图（常规世界模型在即将撞车时仍脑补安全画面 vs 修正后的中性世界模型），极其适合用来在 PPT / Introduction 里解释“为什么不能只拿日常安全数据训世界模型”。
17. **`LILI`** (*Learning Latent Representations to Influence Multi-Agent Interaction*, **CoRL 2020**, Stanford Sadigh & Finn 组) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2011.06619 & **`HOP`** (*Hierarchical Opponent Modeling and Planning*, **ICML 2024**) `[FULLTEXT-VERIFIED]` — https://arxiv.org/abs/2406.08002
    - **泛读重点**：两篇打包 20 分钟速览，重点看 `LILI` 的**连续风格潜空间聚类可视化图**和 `HOP` 的**分层目标信念 + 树搜索规划框架**，帮你彻底理清“对手风格潜变量 $z_{\text{style}}$”的经典学术源头。

---

## 四、 实操附赠：单篇论文 6 行结构化笔记模板（防无效阅读）

每读完一篇精读或泛读，强迫自己用 **不超过 10 分钟** 填完下面 6 行（建议建在 Notion / Obsidian 或本仓库新建 `reading_notes/` 目录），读完 27 篇后，你论文的 **Related Work** 和 **Baseline 设计表** 就已经自动写完 80% 了：

```markdown
### [论文简称] (Venue Year, arXiv:xxxx.xxxxx) — 精读 / 泛读
1. **解决的核心痛点（1 句话）**：现有方法在什么具体场景/偏移下失效了？掉点多少？
2. **核心机制与关键公式**：输入/输出是什么？模型结构或 Loss 最核心的 1 处改动是什么？
3. **验证平台与最硬核的指标**：用什么仿真/真车？关键对比基线与提升幅度？
4. **作者坦承或我发现的致命局限（Gap）**：它没解决什么？（物理？功率？遮挡？动态干扰？实时性？）
5. **与我 `27_sim` / `Mid-360` 课题的直接连接**：可复用的模块 / 可当 Baseline / 可写进 Related Work 哪一节？
6. **已截取图表**：`Fig. X`（用途：PPT Slide X / 论文对比参考）
```

---

> *合规声明：本阅读指南所列全部 27 篇文献均通过 `Scientific Literature` 插件（`literature-search-arxiv` / `literature-search-openalex`）官方 API 检索核验，请留意遵守 [arXiv API Terms of Use](https://info.arxiv.org/help/api/index.html) 及各篇论文原始开源与版权协议。*
