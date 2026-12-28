严格依据 Nguyen & Hong (2026)（74 页全文）与 Hou et al. (2026)（43 页全文）两篇核心综述的分类坐标与开放挑战指引，已完成近五年（2022–2026）65 篇完整正文核验论文（[FULLTEXT-VERIFIED]，零摘要充数；另有 8 篇因全文访问受限仅获摘要的文献已单独隔离，不计入 65 篇额度） 的逐篇拆解。通过跳出单纯“机器人 MBRL”局部视角，横向拉通 控制导向潜世界模型与反事实 TTA（23 篇，含 3 篇综述）、极限摩擦/越野车辆半参数可微物理残差动力学（21 篇） 以及 过驱动 4WID-4WIS 舵轮容错分配 + 功率/能量包络安全采样规划 + 机器学习持续防遗忘测试期自适应 CTTA（21 篇），不仅准确定位了现有文献在过驱动全向底盘上的共性盲区，还提前揪出了前序 09 执行总纲（v4）初稿中 4 个一旦写代码或上真车就会崩盘的隐蔽方法论陷阱（如 EverAdapt 的 CBN 在 50–100 Hz 自相关轨迹流下的坍缩、在线梯度/LoRA 反向传播击穿 <5 ms 预算并污染反事实候选轨迹、天真放大功率认知方差引发的“概率稀释加速悖论”等），由此提炼出方向 A 真正站得住顶会审稿人拷问的精细化创新体系。

一、 两篇核心综述的顶层坐标映射与方向 A 选读罗盘

两篇核心综述连同具身世界模型架构综述共同划定了方向 A 在整个世界模型版图中的精确生态位，也解释了为什么主流视觉/视频生成路线在 50–100 Hz 过驱动底盘控制中注定失效：

1. Nguyen & Hong (2026) — World Models: A Comprehensive Survey [FULLTEXT-VERIFIED: Secs. 1–11, Eqs. 1–7, Tables 1–3, Fig. 1]
  ⚬ 三维正交分类坐标（Sec. 4, Fig. 1 & Sec. 7, Table 1）：将世界模型严格拆分为 View A 认知功能（Understanding 隐状态推断 / Predicting 显式未来生成 / Acting 决策耦合规划）、View B 架构实现（时间轴 Sequential 自回归 vs. Global 整段预测；空间轴 Global Latent Vector vs. Token Sequence vs. Spatial Grid/BEV vs. 3D NeRF/GS；生成基底 VAE/RSSM vs. Diffusion vs. AR Transformer vs. Joint-Embedding）与 View C 应用域。在 Prediction Triangle（Sec. 6, p. 21） 与 Evaluation Pyramid（Sec. 9.2, pp. 30–32） 中明确指出：Level 1 像素逼真度（FID/FVD）与物理规律正确性严重脱节（模型在 PhysBench / Physics-IQ 上频繁违背力学守恒），唯有 Level 2 状态动力学精度 与 Level 3 闭环任务成功率/违规率 才能检验控制型世界模型。
  ⚬ 对方向 A 的直接指引（Sec. 10.1–10.3 四大刚性缺口）：① 因果与物理外推脆弱（纯统计相关性在摩擦/负载突变下产生反物理幻觉，需引入因果干预与物理结构先验）；② 实时闭环效率瓶颈（扩散/Token 架构无法满足毫秒级控制，必须走免像素解码紧凑潜空间）；③ Sim-to-Real 信任边界缺失（何时信任仿真先验、何时用真实残差纠偏缺乏理论门控）；④ 不安全想象（Unsafe Simulation, Sec. 10.3, p. 34）（在失配梦境中规划会诱发高置信度违规动作，必须在想象推演中嵌入经校验的安全约束）。
2. Hou et al. (2026) — World Model for Robot Learning: A Comprehensive Survey [FULLTEXT-VERIFIED: Secs. 2.1.1 (Eq. 1), 3.1–3.6 (Eqs. 4–8, Table 1), 4.1–4.2 (Eqs. 16–19), 5 (Table 2), 7 (Tables 3–6), 8.1–8.6] (注：arXiv 2605.00080v1 预印本正文未标注 IJRR 刊名，引用时需核对正式出版卷期)
  ⚬ 策略–模型耦合分类与潜空间定位（Sec. 3.1–3.6, Table 1 & Sec. 4.1）：将机器人世界模型划分为逆动力学解耦生成（3.2）、单骨干联合生成（3.3）、MoE/MoT 路由（3.4）、统一 VLA（3.5）与 紧凑潜空间世界模型（3.6 Latent-Space WMs），并在 Sec. 4.1（Eqs. 16–19）总结了策略–模型闭环协同进化（Co-Evolution）以抑制分布漂移。
  ⚬ 对方向 A 的六大痛点锚定（Sec. 8.1–8.6 原文开放挑战）：
    ⚬ Sec. 8.1 因果条件化缺口：相关性预测在反事实候选动作查询（Counterfactual Queries）与隐藏混杂因子（如未知地面摩擦 \mu、单轮限流）下失效；
    ⚬ Sec. 8.2 高频推理效率瓶颈：视频扩散与多 Token ViT 比高频力控慢 2–4 个数量级；
    ⚬ Sec. 8.3 多模态物理盲区：纯视觉+粗粒度位姿无法观测接触摩擦、刚度与瞬态机电功率，高频物理瞬变极易被高维视觉 Token 淹没；
    ⚬ Sec. 8.4 与经典鲁棒/李雅普诺夫控制脱节：在线自适应与 MPC 采样开销难以兼顾稳定性与硬约束保证。
3. Li et al. (2025/2026) — A Comprehensive Survey on World Models for Embodied AI [FULLTEXT-VERIFIED: §II-B (Eqs. 1–5), §III (Table I), §IV-B, §VI]
  ⚬ 作为 Nguyen & Hong (2026) View B 的直接分类蓝本（原文文献 [253]），确立了 Decision-Coupled (Dec) × Sequential (Seq) × Global Latent Vector (GLV) 是唯一能够跑进高频边缘闭环的架构象限，但同时暴露出整个领域分类表（Table I）目前完全缺失“非平稳持续在线适应（Continual TTA）”、“混合能量/功率硬约束”与“过驱动执行器冗余分配”三大坐标轴——这恰恰构成了方向 A 的顶层立意锚点。

二、 近五年（2022–2026）65 篇全文精读全景台账与结构性缺陷审计

以下 62 篇技术论文（连同上述 3 篇综述共 65 篇 [FULLTEXT-VERIFIED]）均已完成正文公式、实验表与 Limitations 章节核对。为保证零信息压缩且对比直观，按三大专题分设五列对称矩阵表，并在每张表后深度拆解最关键代表作的数学机理与方向 A 失效根因。

2.1 专题一：控制导向潜空间/安全世界模型与反事实测试期自适应（#4–#23，共 20 篇全文 + 3 篇综述 = 23 篇）

编号与论文（全文链接）	双综述分类坐标	核心机制与关键公式	控制频率 / 实测延迟	在方向 A（8 电机舵轮 + 超容 + 循环突变）下的致命缺陷
#4 DreamerV3 (Nature 2025)	Acting / Seq-GLV / RSSM	Symlog 跨量纲压缩（Eq. 2）+ 32×32 离散潜变量 + KL 平衡	离线/高 UTD（64–1024），无实时 TTA	离散 GRU 隐状态对输出端残差修正“免疫”（ReKAP 实测 G_{24}\in[-0.08,0.19]）；强依赖奖励信号与大 FIFO 回放，循环工况必遗忘
#5 DayDreamer (CoRL 2022)	Acting / Seq-GLV / RSSM	异步 Actor-Learner 真机在线训练 RSSM，每 20 s 同步策略	A1 四足 20 Hz；适应外推需 10 min–5 hr	适应时间尺度慢 10^4 倍（20 s 同步滞后 + 分钟/小时级收敛），探索期无功率/电容安全保护
#6 TD-MPC2 (ICLR 2024)	Acting / Seq-GLV / Implicit	免解码器价值锚定潜动力学 + SimNorm（Eq. 5）+ MPPI（H=3）	~5M 参数可进毫秒级，但视界仅 H=3	无奖励即坍缩：潜表征完全绑定 Q/Reward，测试期无特权奖励时规划成功率跌至 0.00（DINO-WM Table 1 实证）；H=3 看不见电容耗尽
#7 SafeDreamer (ICLR 2024)	Acting / Seq-GLV / CMDP-RSSM	想象内 PID/增广拉格朗日安全约束规划（OSRP-Lag / BSRP-Lag）	视觉 action repeat=4；在线 CCEM 极慢	需设非零容忍阈值 b=2.0 吸收模型误差（App. A.2）；拉格朗日软惩罚无法保证瞬时功率/超电硬边界，且假设代价函数平稳
#8 HarmonyDream (ICML 2024)	Acting / Seq-GLV / RSSM	动态和谐损失 \sigma_i^{-1}\mathcal{L}_i + \log(1+\sigma_i) 平衡观测与奖励梯度冲突	离线训练（12 GB GPU 约 24 h）	强依赖奖励分支压制无关干扰（App. D.1）；测试期无奖励时失去平衡锚点，像素重建浪费边缘算力
#9 DINO-WM (ICML 2025)	Predicting+Acting / Seq-Token / JEPA	冻结 DINOv2 Patch 特征 + 因果 ViT 帧预测 + 零样本 CEM	H200 GPU 上单次重规划 9.53 s（0.1 Hz）	延迟超标 1,900 倍；纯视觉 Patch 无法观测摩擦系数、质心/转动惯量（未见物体跌至 0.34）、电机限扭与电容余量 E_{\text{buf}}
#10 V-JEPA 2 (2025)	Understanding+Acting / Glo-Token / JEPA	300M–1B 视频预训练 + 300M 动作条件预测器 V-JEPA 2-AC	RTX 4090 上单步规划 16 s（0.0625 Hz）	延迟超标 3,200 倍；4 fps 视觉帧率完全漏掉 11–49 W 高频转舵功率抢占与 -430 W 再生制动尖峰
#11 Robotic World Model (RWM) (ETH 2025)	Predicting+Acting / Seq-State / Dual-AR GRU	2×256 双自回归 GRU（历史 M=32, 预测 N=8, Eq. 2 多步损失）+ MBPO-PPO	50 Hz（策略推理 1 ms，RTX 4090 预训练 55 min）	原文 App. A.4.4 警告：直接在真机上做在线世界模型 RL 会因模型误差利用导致 每轮 >20 次碰撞！且依赖轮式车没有的特权接触真值标签
#12 LeWorldModel (Mar 2026)	Predicting+Acting / Seq-GLV / Pixel-JEPA	15M 端到端像素 JEPA + SIGReg 各向同性高斯防坍缩正则（Eq. 3）	L40S 上 <1 s（比 DINO-WM 快 48 倍，仍慢 200 倍）	致命旋转/速度盲区：原文 Table 4 线性探针显示关节速度 r=0.095、偏航角 r=0.062，根本抓不住高速自转平移耦合动态
#13 AdaJEPA (Jun 2026)	Acting / Seq-Token / JEPA-TTA	闭环 Plan-Execute-Adapt-Replan，最近 5 步缓冲跑 1 步 Adam 更新 predfirst	H200 上每次重规划 240–270 ms（仅 TTA 就 +30 ms）	仅靠最近 5 步已执行轨迹微调会严重过拟合局部动作方向，改坏 MPPI 反事实候选轨迹；每回合重置，零跨工况记忆
#14 Sandwich-Residuals (Sep 2026)	Acting / Seq-Token / Adapter-JEPA	冻结预测器，在前后插入零初始化残差（含 210 参数本体条件线性动作残差 r_\phi^a）	99.5K 参数，但反向传播仍需穿过冻结主干（>10 ms）	原文 Sec. VI-A 坦承：参数少 \neq 反向传播快（输入端适配器求导仍须穿越整个冻结网络）；每回合重置，无循环防遗忘
#15 JEPA-TTT (NeurIPS'26 W)	Acting / Seq-GLV / JEPA-TTT	冻结编码器与奖励头，跨 500 回合持久微调预测器 \theta（无限增长均匀回放池）	CEM 256×6；5 步自回归潜误差降 -83%	原文 Sec. 6 明确承认：仅测单一平稳偏移，完全未研究序列/循环工况切换（A->B->C->A）与灾难性遗忘；无限均匀池会稀释突发打滑响应
#16 CF-JEPA (Sep 2026)	Understanding+Acting / Seq-Factored / JEPA	潜空间解耦为可控 z^c\in\mathbb{R}^{128} 与不可控 z^u\in\mathbb{R}^{64}（梯度反转对抗损失）	CEM 300×30；双干扰物下保持 0.85–0.95 成功率	核心独立性假设在方向 A 彻底不成立（Sec. 5）：假设不可控外源变量绝不影响可控动力学，但地面摩擦 \mu 与电容余量 E_{\text{buf}} 直接调制底盘可控力矩！
#17 WorldOracle (Oct 2026)	Predicting (评测基准) / Video ACWM	评测 0.7B–16B 动作条件视频世界模型的物理保真度 S_{\text{phys}} 与动作对齐度 S_{\text{mv}}	离线评测（大模型远非实时）	铁证揭示 动作跟随好 \neq 物理规律对（GE-Sim 2.0 S_{\text{mv}}=96.96 但 S_{\text{phys}}=60.26，长程推演崩至 26.6），证明堆参数救不了物理守恒
#18 TEMPO (Oct 2026)	Acting (策略 TTA，非世界模型！)	冻结分布式 Critic Z_{\psi_0}，用 16k 困难样本优先回放池（3.05 MiB）更新 Actor	Unitree Go2 4 核 CPU 跑 4 分钟 适应腿部配重	重要纠偏：前序清单误将其归为世界模型 TTA，实则完全没有动力学模型！当单轮限流或 Split-\mu 改变物理可达集时，冻结 Critic 梯度直接指错方向
#19 OpTTA (Oct 2026)	Acting / Seq-GLV / Optimistic-TTA	RBMLE 乐观测试期适应：预测损失 + CEM 200 条想象轨迹的目标代价 \mathcal{L}_{\text{plan}}	RTX PRO 6000 上 LeWM 163 ms，DINO-WM 5.23 s	安全控制反面教材：人为向反事实推演注入乐观偏置（Optimistic Bias），会系统性低估功率消耗 P_{\text{total}} 与侧滑量，导致超级电容透支断电！
#20 Stall Diagnosis & Unstick (Nov 2026)	Acting / Seq-GLV / RBF-Memory JEPA	诊断出冻结 JEPA \ge 96\% 失败源于虚假进展幻觉停滞；提 Unstick-Mem RBF 残差记忆	50 并行环境单步 6.7–7.4 s	无需改权重即可恢复 84% 停滞，但视觉潜空间核记忆表无界膨胀、算力慢千倍，且无法处理功率与摩擦圆硬边界
#21 Neural Fidelity Calibration (NFC) (Nov 2026)	Predicting+Acting / Seq-State / Physics+CFM	物理仿真 + 条件流匹配残差（f_\psi + g_\phi）+ 孪生 TCN 异常触发 + 4096 并行重训策略	Jackal 断轴实测 SR 26%->70%；更新耗时 0.2–1.75 s	原文 Sec. VII 承认四大硬伤：① 更新慢 40–350 倍（0.2–1.75 s）；② 阈值触发漏掉舵角零偏慢漂移；③ 短轨迹参数不可辨识；④ 无历史工况恢复机制
#22 ReKAP (Dec 2026)	Predicting+Acting / Seq-State / Koopman-RLS	冻结循环 WM + 隐藏状态接口 [e,q,1] 零反向传播分块递推最小二乘（Block RLS） + 范数裁剪 \text{clip}_\gamma	50 Hz 状态更新极快（矩阵规模 45\times 103）；MPPI 为暂停仿真测试	指数遗忘因子 \lambda_{\text{block}}=(1-\Delta t/T)^{24}（T=3\text{–}100\text{ s}）在适应工况 B、C 后彻底擦除工况 A；冻结线性字典难以单独拟合强非对称摩擦饱和与功率跳变
#23 CALI (Dec 2026)	Understanding+Acting / Seq-GLV / JEPA	LeWM + 训练期 \Delta z 逆动力学动作因果锚定头 h_\Delta(z_{t+1}^v-z_t^v)\to \bar{a}_t	CEM 300×30；外部干扰下 SR 从 16.9% 拉回 90.2%	仅训练期辅助监督、部署期完全冻结；且 8 电机控制 3 平面自由度（5 冗余自由度）存在零空间内力，\Delta z \to a_t\in\mathbb{R}^8 逆映射天然病态不可逆！

专题一深度机理洞察：

⚬ 为什么前序设想的“在线 Adam/LoRA 微调潜世界模型”在 <5 ms 边缘控制中走不通？ Sandwich-Residuals（#14）与 AdaJEPA（#13）给出了定量铁证：哪怕把可训练适配器砍到 99.5K 参数，只要适配器放在预测器输入端，一阶梯度反向传播就必须穿越整个冻结主干（在 H200 上都要 +10–30 ms），而如果只放在循环模型输出端（ReKAP #22 测 DreamerV3），多步推演增益几乎为零（G_{24}\in[-0.08, 0.19]）。同时，Sandwich-Residuals Table V 揭示了一个极高价值的发现：仅 210 个参数的“本体状态条件线性动作残差 r_\phi^a([z_t^a; z_t^p])”就贡献了复合动力学偏移下 +10.0% 的核心增益！如果我们把这层输入端动作/扭量残差与状态端残差全部设计为对自适应参数呈线性（Linear-in-Parameters）的物理正交基展开，并用 ReKAP 式的闭式分块 RLS / 卡尔曼递推替代梯度反向传播，就能在 <0.3 ms 零自动求导下同时拿到输入端与隐藏端适配的高增益！

2.2 专题二：极限摩擦/越野车辆世界模型、半参数可微物理残差与快速适应（#24–#44，共 21 篇全文）

编号与论文（全文链接）	双综述分类坐标	物理先验 × 学习模块耦合方程	控制频率 / 硬件延迟	在方向 A（4WID-4WIS 过驱动 + 功率缓冲 + 循环退化）下的致命缺陷
#24 WayFAST (RA-L 2022)	Understanding+Acting / Spatial-Grid	单轮差速运动学乘双标量牵引系数 (\mu,\nu)\in[0,1]（离线 NMHE 标注）	~10 Hz（4000 rollouts, Xavier NX）	双标量 (\mu,\nu) 无视横向滑移 v_y、Split-\mu 左右附着差与 8 电机内力对抗；离线视觉对电机限扭等不可见故障全盲
#25 How Does It Feel? (ICRA 2023)	Understanding+Acting / Spatial-Grid	IMU 垂向 1–30 Hz 功率谱密度（PSD）自监督训练视觉粗糙度代价图	7–8 Hz（RTX 3080 Laptop）+ 单车运动学 MPPI	原文强把差速车假设为 Ackermann；垂向振动 PSD 测不出平滑冰面/PVC 低摩擦打滑与功率饱和，无在线适应
#26 TerrainNet (RSS 2023)	Understanding+Acting / BEV-Grid	深度软量化投影 + ConvGRU 预测多层几何/语义 BEV + 运动学自行车 MPPI	RTX 3090 推理 28–29 ms（机载 10–20 Hz）	几何建图与轮地动力学脱钩（雪地实测因车轮打滑里程计漂移触发 2 次人工接管），无不确定度与在线辨识
#27 Wild Visual Navigation (RSS 2023)	Understanding+Acting / Graph-MLP	DINO 超像素 + 速度跟踪误差自监督 + 重建异常置信度加权在线微调	Jetson Orin AGX 上仅 2.5 Hz（400 ms）	原文 Sec. V-D 明确承认未解决跨环境持续学习遗忘；标量速度误差无法区分地面打滑、单轮降额或功率受限
#28 Reaching the Limit (Sci. Robot. 2023)	Acting / Analytical vs RL	严格对比轨迹跟踪 MPC、轮廓控制（Contouring）与门进度无模型 PPO	100 Hz（真机四旋翼 12.58 g 极限竞速）	揭示 优化目标假说（MPC 败于僵化时间参数化跟踪与模型失配，无模型 RL 缺显式硬约束与秒级失配适应）
#29 EVORA (IEEE T-RO 2024)	Understanding+Acting / Dirichlet+Flow	证据深度学习 + 径向流分离牵引比 (\psi_1,\psi_2) 偶然/认知不确定性 + CVaR MPPI	RC 车 20 Hz（RTX 2060）；Spot 5 Hz（Orin）	标量牵引比在左右 Split-\mu 与 spin_translate 下彻底失效；依赖离线经验直方图，零在线持续动力学与故障修正
#30 Deep Dynamics (RA-L 2024)	Predicting+Acting / Physics-NN	GRU 预测单轨 Pacejka 17 维物理参数 + Sigmoid Physics Guard 边界层（Eq. 3）	推理 ~700 Hz（RTX 2080 Ti），离线训练	单轨模型无四轮独立载荷/舵角与内力；GRU 自由输出 17 参数存在严重参数共线性（\mu 与 B,C 互相抵消），无在线更新
#31 TartanDrive 2.0 (ICRA 2024)	Understanding (多模态数据集)	7 小时高速越野 ATV 多模态同步采集（双激光+双目+400 Hz IMU+轮速）	离线数据集（无闭环控制器）	内燃机 Ackermann 全地形车，无 8 电机过驱动舵轮电流、转舵摆动功耗或超级电容充放电包络数据
#32 AnyCar to Anywhere (ICRA 2025)	Predicting+Acting / Seq-Transformer	\le 200K 上下文动力学 Transformer + CoVO-MPC + L2 先验锚定微调	RTX 4090 上 50 Hz（20 ms）；真机需 10 min 微调	原文 Sec. VII 承认尚未实现机载边缘推理；二维动作 [\mathcal{T},\delta] 仅限 Ackermann，无在线权重更新与功率约束
#33 Meta-Adapt KF (RSS 2025)	Predicting+Acting / Physics+Basis KF	参数化轮胎刚体 ODE + 元学习末层线性基张量 \mathbf{W}，在线 5 Hz 多步卡尔曼滤波 + 速度激励门控 \gamma_t	真车 Polaris RZR MPPI 30 Hz，KF 适应 5 Hz	原文 Sec. VI-A 坦承需持续激励（直行时不可辨识）；随机游走 KF（\theta_{t+h}=\theta_t+w_t）零长期工况记忆，切回工况 A 须重头再学！
#34 HyperPM & HyperMPC (CoRL 2025)	Predicting+Acting / HyperNet+NMPC	HyperPM 根据历史与未来规划控制序列 \hat{u} 预测时变物理参数 B 样条轨迹 \theta[t_c,t_c+t_p] 注入 ODE	笔记本 CPU 上 acados 10.61 ms + 1.85 ms（免除求解器内 NN 雅可比！）	极妙的时变参数思想，但仅针对单轨 MF6.1 离线训练，无在线适应，未建模超级电容时变枯竭与 8 电机功率抢占
#35 Learning on the Fly (RA-L 2026)	Predicting+Acting / Diff-Sim+MLP	解析刚体 f_a + 3×谱归一化残差 MLP（5 s 滑窗更新），BPTT 仅对解析物理 f_a 求导	控制 50 Hz，但依赖 场外 RTX 4090 每 3–5 s 跑 1.5–2 s 更新	四旋翼平滑气动无轮地各向异性接触饱和；5 s 滑动窗口在 A->B->C->A 下100% 遗忘旧工况，且无约束 MLP 吞噬物理参数
#36 D-res MPC (Jul 2026)	Predicting+Acting / Physics+DDPM-LUT	2-DoF 线性自行车 + 条件扩散模型残差矩离线制表为 37 kB 双线性 LUT 收缩稳定包络	Jetson Xavier 单核 C 代码 WCET 4.08 ms（均值 3.11 ms, 100 Hz）	证明离线蒸馏包络可在 Jetson 上稳跑 <4.1 ms，但二维 LUT [v_x, δ] 在 8 电机空间遭遇维数灾难，且完全静态无法在线适应故障
#37 OptCar (Oct 2026)	Predicting+Acting / Factorized-FiLM	双向历史编码器压缩为单 [CTX] Token（64 维）经 FiLM 调制 2 层因果推演解码器	Jetson AGX Orin（FP16 TRT）37 Hz（27 ms），600 MPPI rollouts	历史编码与快速推演解耦架构极佳，但纯前馈上下文对训练分布外（如单轮 40% 限扭）无在线权重适应，且无功率缓冲模型
#38 Feel-WM (Sep 2026)	Understanding+Acting / DINOv2+FiLM	冻结 DINOv2 + Perceiver 32 tokens + 本体 1D-CNN FiLM 调制因果 Transformer	Jetson AGX Orin 上每 0.8 s 重规划（1.25 Hz），仅 16 条候选	延迟 800 ms（超标 160 倍）；零在线 TTA，标量滑移预测救不了 50–100 Hz 高速舵轮侧滑与功率过载
#39 Verti-WM (Sep 2026)	Predicting+Acting / Gated-Experts	仅 33.7K 参数 GRU 门控在 \mathrm{SE}(3) 切空间动态融合刚性地面专家与变形地面神经符号专家	10 Hz（比 Chrono 快 24.6 倍），~9.97M 参数	强依赖已知全局真值高程+语义地图（Sec. VI），专家完全离线冻结，无在线执行器退化适应与功率包络
#40 MAP2 (Oct 2026)	Predicting+Acting / MPC+LUT+SGP	运动学 Frenet MPC \to 稳态 AWD Pacejka LUT \to 离线稀疏 GP（200 诱导点，2 ms）转角残差补偿	Intel NUC 上总周期 ~9 ms	稳态侧向加速度查表在瞬态 spin_translate 与高频转舵摆动（11–49 W 抢占）下完全失准；稀疏 GP 为离线重训，无在线更新
#41 PIA (Oct 2026)	Predicting+Acting / Sim-Prior TD-MPC2	740h 赛车仿真先验预训练 + 50:50 混合回放退火 + Q 集成标准差不确定度惩罚	全尺寸真车需 累计 44 分钟（Stage s4） 实测才达 100% 完赛	44 分钟适应期在秒级突发路面/故障面前毫无招架之力；单轨假设 + 固定退火 \alpha:1\to 0.5 在循环非平稳工况下失效
#42 TERRA (CoRL 2026)	Predicting+Acting / LoRA-WM+MPPI	冻结 1.48M WM + 328k LoRA + 任务奖励梯度加权动力学损失（Eq. 2）+ 损失预测主动探索	Intel NUC + RTX 2060 上仅 2 Hz（500 ms）；真机配 4 个六维力传感器	原文 Sec. 6 承认假设部署期可直接对真实任务奖励 R^{\text{task}} 求导（特权陷阱！）；600 步 FIFO 必遗忘，且慢 25–50 倍
#43 ISP-Dyn (Nov 2026)	Predicting+Acting / Semi-Parametric	单轨 Pacejka \theta=[B,C,\mu,I_z] + 稀疏 GP 残差，R=6 轮残差相减交替投影（Theorem 1 单调下降）	FORCESPRO MPC 20 Hz；跑完整圈后离线跑 Ipopt + GP 交替优化	精准抓住了“神经网络残差吞噬物理参数”病灶，但 Ipopt + GP 圈间离线批处理无法流式运行，且单轨模型无视四轮非对称打滑与故障
#44 Coherent GP MPPI (Dec 2026)	Predicting+Acting / RFF-GP+CVaR	揭示逐步独立采样将跨步累积方差从 O(H^2) 严重低估为 O(H)（Eq. 13）！用 RFF + Matheron 抽样相干世界后验	RTX 2080 Ti 上 68.6 ms（10 Hz）	极其关键的数学警示（见下），但原文假设已知上帝地形类别标签切换 GP 数据池，且 RTX 2080 Ti 上耗时超标 13.7 倍

专题二深度机理洞察：

⚬ Coherent GP MPPI（#44 Eq. 13）+ HyperPM（#34）对方向 A 超级电容积分约束的决定性启示：超级电容缓冲能量 E_{\text{buf}, t+H} = E_{\text{buf}, t} + \sum_{k=0}^{H-1} (P_{\lim} - \hat{P}_{\text{total}, t+k})\Delta t 是一个时间积分状态！如果像传统概率集成（PETS）那样在每一步独立抽取高斯功率噪声 \epsilon_k \sim \mathcal{N}(0, \sigma_P^2)，正负误差在 H 步求和时互相抵消，方差仅按 O(H) 增长，严重低估了功率模型存在 1.3× 系统性失配时 O(H^2) 的真实透支风险！反之，若在 MPPI 采样时对低秩残差参数抽样 M 个跨视界恒定（Horizon-Coherent）的参数样本 \tilde{\Theta}^{(m)}，既不需要 68.6 ms 的 RFF-GP，能在 GPU 张量乘法中以 <1 ms 精确还原 O(H^2) 能量透支尾部风险！

2.3 专题三：过驱动 4WID-4WIS 舵轮容错分配、功率/能量安全屏障 MPPI 与持续防遗忘 CTTA（#45–#65，共 21 篇全文）

编号与论文（全文链接）	子领域与综述映射	核心控制/分配/适应方程	控制频率 / 算力开销	在方向 A 下的结构性盲区与跨界破局价值
#45 Swept-Volume Swerve MPC (NTU 2025)	3A 多轴舵轮规划跟踪	MINCO 扫掠体积优化 + 线性运动学 QP-MPC（A=I,B=TI）+ 代数逆运动学分轮（Eqs. 28–30）	规划 1.17 s；纯仿真	证明运动学 MPC + 代数逆解完全无视质量惯量、轮胎滑移与转舵功率上限，高速 spin_translate 下必触发四轮内力较劲
#46 4WIS4WID Agri-DRL (Dec 2024)	3A 四转四驱模式切换	硬编码对称转向、零半径（\pm 45^\circ）、横移（90^\circ）三模式运动学 + PPO	Gazebo 仿真（无硬件延迟）	离散模态硬切换彻底锁死了“边高速横移边自旋”的连续全向敏捷性，零动力学与能耗建模
#47 Tire-Wear Swerve MPC (NTU 2025)	3A 舵轮滑移与磨耗功率	Pacejka 魔术公式 + 三项轮胎损耗功率分解 $P_{tw} = P_s(\text{纵滑}) + P_\alpha(\text{侧偏}) + P_t(\text{原地转舵搓地 }	k_t F_N \dot{\delta}	)$
#48 Learning to Drift IWD (清华 2025)	3A 四轮独立驱动极限漂移	无坐标不变状态 [r,\beta,V]（横摆角速度、质心侧偏角、合速度）+ 自回归轮胎扰动先验 d_{t+1}=ad_t+w\varepsilon_t	Jetson Orin Nano 100 Hz（4.84 kg 真车 55° 大侧偏漂移）	前轮仍为耦合 Ackermann（非独立四转 4WIS）；Table III 证明静态域随机化（DR）在无在线适应时靠牺牲激进机动换鲁棒性
#49 4WISD DRL + Fuzzy (Aug 2025)	3A 四转四驱分层控制	上层 SAC 输出 (v_x,v_y,\omega_z) + 下层模糊逻辑切分 4 种离散转向模态	真车 10 Hz（仅模糊层就耗时 4.59 ms）	原文实验与未来工作亲口证实：直接让 RL 输出 8 电机指令引发剧烈轮间拖拽（Inter-wheel dragging），离散切模态也有瞬态错位
#50 Overactuated 4WIS Discontinuity Planes (Oct 2025)	3A 舵轮奇异与翻转不连续面	严格推导出 (v_x,v_y,\dot{\psi}) 空间中的 8 个舵角不连续超平面 \mathbf{B}\boldsymbol{v}=\mathbf{0}（划分 12 个连续区）与距离代价 e^{-\gamma d_{\min}}	真车底层 100 Hz / 局部规划 5 Hz	纯运动学且跨平面时需停车翻轮（敏捷机动不可接受），但不连续超平面距离 d_{\min}(\mathbf{B}\boldsymbol{v}) 恰好能从源头量化并规避无谓的 180° 翻舵功耗尖峰！
#51 4WIA EV Fault-Tolerant Control (IJPHM 2026)	3A 四轮独立执行器容错分配	含动态载荷转移比 \kappa=F_{zf}/F_{zr} 的三层分配 + 检测侧偏后主动向电机注入 \alpha=0.5 虚拟乘性故障隔离失效轮 \lambda_{ij}	Simulink 仿真；故障检测耗时 0.27–0.64 s（27–64 拍）	往正在功率极限边缘运行的真车主动注入 50% 虚拟故障极度危险！且漏掉舵角零偏（加性故障）与离线查表外工况
#52 Shield-MPPI (GaTech/MIT 2023)	3B 离散控制屏障安全 MPPI	双层 DCBF 护盾：① 采样代价惩罚 \max\{-h(x_{k+1})+\alpha h(x_k),0\}；② 局部 BFGS 梯度修复	AutoRally 真车 GPU 10^4 采样 55 Hz；CPU 20 采样 220 Hz	假设动力学 f(x,u) 与屏障函数 h(x) 100% 精确已知且确定；当功率边界 \hat{P}_{\text{total}} 存在 1.3× 未知偏移时护盾直接失效
#53 Energy-Constrained Hybrid Guard (Purdue 2025)	3B 能量守卫混合自动机	Theorem 1 推导最短恢复轨迹能量储备守卫条件 \sigma^{12}(s_k,x_k)\ge 0，确保任意时刻剩余能量够安全退回	10 Hz 单轮仿真	启发我们将方向 A 的静态缓冲下限 E_{\text{safe}} 升级为动能相关的最短安全减速能量守卫函数 E_{\text{guard}}(v_x,v_y,\omega_z)！
#54 PECTS CBF-MPC (NYU Apr 2026)	3B 认知不确定度紧缩神经 CBF	概率集成 + Lipschitz 不确定度紧缩 CBF h_\phi(\mu_e) - L_h\sqrt{\mathrm{tr}(\Sigma_e)} \ge \kappa h_\phi(\hat{s})（Eq. 29）+ 非平均安全前缀重连	50 Hz 仿真（6 任务 100% 零违规）	解决了多模态安全集上 MPPI 加权平均落入不安全区的问题，但假设动力学与 CBF 平稳，无跨工况在线持续适应
#55 DUCCT-MPPI (May 2026)	3B 机会约束风险校准	审计不确定度校准并发现惊人的 “概率稀释悖论（Paradox of Probability Dilution）”（Table III）	RTX 4090 上 20 Hz	核心排雷：当预测方差过度膨胀（欠自信）时，概率密度被摊平到机会约束阈值之下，机器人反而误判安全并加速猛冲（成功率从 95.4% 暴跌至 67.3%）！
#56 BC-NMPC (CTU Oct 2026)	3B 电池电路耦合高速 NMPC	基尔霍夫定律推导二次电流方程 i^2 r_b - i v_{\text{oc}} + p_{\text{in}}=0 与功率可行判别式 D = v_{\text{oc}}^2 - 4 p_{\text{in}} r_b \ge 0（Eq. 14）	Khadas Vim3 机载 100 Hz（均值 2.85 ms，峰值 18.1 ms）	最鲜活的审稿人铁证：原文台架标定的内阻 r_b 上真机因温差失配，被迫事后手调标量修正系数 K_t = 1.7（Eq. 19）！直接证明电功率模型必须在线自适应！
#57 Battery-Aware RL (KTH Sep 2026)	3B 压降瞬态与敏捷控制	免电流计多时间尺度负载瞬态滤波组 (\tau_d,\tau_r,\tau_z,\tau_h) + 负载突增项 -k_h\max(L_k^2-z_{h,k},0)（Eqs. 6–7）	Crazyflie 真机 50 Hz（圈速提 10.3%，误差减半）	无模型 RL 无在线参数自适应：注入失配电压曲线即退化，且 4.08 m/s 极限压测反输给基线；无超级电容双向能量缓冲状态
#58 CoTTA (CVPR 2022)	3C 持续测试期自适应奠基	EMA 教师伪标签 + 随机权重恢复 W_{t+1} = M\odot W_0 + (1-M)\odot W_{t+1}（p=0.01, Eqs. 7–8）	32 次数据增强极慢	随机恢复只往源域 W_0 拉回：虽保住了初始工况 A，但在 A->B->C->A->B 循环中会不断把刚学会的工况 B、C 抹除！
#59 EATA (ICML 2022)	3C 高效防遗忘 TTA	主动样本筛选（跳过高噪与余弦相似冗余样本，砍半反向传播）+ 对角 Fisher 防遗忘正则（Eqs. 3–9）	依赖 BatchNorm；Table 6 证明 BS=1 时准确率崩至 0.1%	启发我们：机器人在匀速直行（零激励冗余样本）时绝不能盲目更新动力学参数！但必须剥离其 BN 依赖
#60 SAR (ICLR 2023)	3C 动态野外流式稳定 TTA	严格证明 BN 在 BS=1 及时间自相关不平衡流下坍缩至 0.1%–2.3%！强制改用 LayerNorm/GroupNorm + 平坦极小值 SAM	每次更新需 2 次反向传播	救命级架构铁律：50–100 Hz 机器人轨迹流是极端时间自相关的 BS=1 数据流，彻底封杀在方向 A 在线模块中使用 CBN/BatchNorm！
#61 FC-STGNN (AAAI 2024 · 导师合著)	3C 多传感器异步时空图	Patch 分块 + 点积全连接跨传感器跨时刻图（DEDT）+ 时间衰减矩阵 \delta^{t-r} + 移动池化 GNN	仅 20,225 参数、0.856 MFLOPs，推理 2.03 ms！	完美放进 <5 ms 预算！只需将离散固定步长衰减 \delta^{t-r} 升级为连续时间间隔衰减 $\exp(-\alpha
#62 Transfer Score (ICLR 2024 · 导师合著)	3C 无目标标签自适应可靠性评估	结合超平面均匀度、Hopkins 聚类趋势与互信息构造无监督评分，并用饱和检测器 S_m=\sigma_m/\mu_m < \zeta 提前终止防负迁移	面向分类检查点离线评估	迁移其核心思想：用物理残差新息白化度与激励条件数构造连续动力学版“防负迁移门控”，杜绝直行噪声把参数改坏
#63 Edge TS Knowledge Pruning (2024 · 导师合著)	3C 边缘端锚点蒸馏回归	剪枝蒸馏为知识锚点（KAP）+ 锚点投票回归（AVS），仅 0.042M 参数、0.002 GFLOPs	极致契合微控制器/边缘算力	启发方向 A 构建 <0.05M 参数的超轻量工况原型锚点软投票检索器（Regime Anchor Voting）
#64 EverAdapt (MSSP 2025 · 导师合著)	3C 动态机器故障持续适应	源域固定 EMA 统计量的 CBN + 1% 极小代表样本回放缓冲 + 特征熵/MMD 对齐（BWT 提升 +7.73%）	1024 点长窗 + Batch=256 被动故障分类	原文假设被动分类 $P(y
#65 DiPA-WM (UC Davis/TRI Dec 2026)	3C 持续世界模型表征防漂移	原文 App. C 测出在线同步更新潜编码器导致每次更新 ~17% L2 表征漂移（Humanoid 回报从 5172 崩至 257）！解耦冻结上下文编码器 \phi + 仅在线适应动力学适配器 \theta	4×A100 重算力扩散策略，无毫秒级硬件约束	为方向 A 提供了最新实证背书：在线部署期必须冻结多传感器时空编码器 \phi，仅在低维物理正交残差空间内做快速适应！

透明隔离说明（未计入上述 65 篇全文额度的 8 篇仅摘要/访问受限种子文献）：
遵循学术诚信门禁（L3 Claim-Faithfulness），MeTAPlan (2612.03543)、ShiftWM-Bench (2612.01237)、GOALPOST (2611.41101)、4WIS4WID-LSTM-MPC (2312.07826)、4WIS4WID-VIWO (2609.38462)、4WID-4WIS Tire Allocation (2403.12487)、DreamerPro (2110.14565) 与 DreamingV2 (2203.00494) 在本轮检索中未拉取到完整 HTML/PDF 正文（其中 MeTAPlan 与 ShiftWM-Bench 仅在项目前序档案 06 中存有历史精读记录），故严格不计入本轮 65 篇全文精读基数。

三、 跨 65 篇全文提炼的六大领域空白与对前序 09 方案的四处关键排雷

把 65 篇全文放在同一张解剖台上交叉比对，不仅看清了整个 2022–2026 文献版图留给方向 A 的结构性真空，更直接挽救了前序 09_systematic_paper_reading_guide.md（v4）初稿中四个极易在实验阶段翻车的设计隐患：

1. 排雷一：废除 09 初稿中的 CBN（持续批归一化），确立 LayerNorm + 冻结 FC-STGNN 编码器 铁律
  ⚬ 隐患根因：09 初稿拟将 EverAdapt（#64）的 CBN 直接搬进潜世界模型在线适应。但 SAR（#60, Table 2–4）与 EATA（#59, Table 6）全文证实：在 BS=1 及高度时间自相关的数据流（恰如机器人在单一地面连续行驶 2 秒产生的 100–200 帧高度同质样本）下，批归一化统计量会瞬间崩盘；同时 DiPA-WM（#65, App. C）证明在线微调潜编码器会引发每次 ~17% 的表征漂移，直接摧毁下游规划器。
  ⚬ 修正方案：全网统一采用批无关的 LayerNorm / SimNorm；预训练后彻底冻结 FC-STGNN（#61，仅 20.2K 参数、2.03 ms）多传感器异步时空图编码器，仅在线更新下游低维物理与功率残差头。
2. 排雷二：废除在线梯度反向传播（Online Adam / LoRA Backprop），升级为 零反向传播双接口正交分块 RLS / 卡尔曼递推（<0.3 ms）
  ⚬ 隐患根因：09 初稿拟用 TERRA（#42）风格的在线 LoRA 微调。全文精读揭露：TERRA 不仅跑在 2 Hz（500 ms） 且偷用了测试期真实奖励梯度 \nabla R^{\text{task}}；AdaJEPA（#13）与 Sandwich-Residuals（#14）更证明即便只调输入端极小适配器，梯度反向传播穿过冻结主干在 H200 上仍需 10–30 ms（在 Jetson Orin NX 上必破 <5 ms 红线），且在最近几步已执行轨迹上做梯度下降会扭曲偏离当前动作方向的 MPPI 反事实候选推演（OpTTA #19 若加上规划目标损失更会引入致命功率低估乐观偏置）。
  ⚬ 修正方案：融合 Sandwich-Residuals（#14，210 参数输入端动作残差立大功）、ISP-Dyn（#43，物理与残差正交防吞噬）与 ReKAP（#22）/Meta-Adapt KF（#33）：在输入扭量接口与输出状态-功率残差接口采用对自适应权重呈线性的特征基展开，通过带持续激励门控（Excitation-Gated）的闭式分块 RLS / 卡尔曼更新实现 <0.3 ms 零反向传播精确适配，同时在数值上天然避免神经网络吞噬物理骨架参数。
3. 排雷三：破解所有流式方法在 A -> B -> C -> A 循环工况下的遗忘死结——从“单一覆盖权重”升级为 惊讶度-激励双门控工况原型字典（Regime Prototype Bank）
  ⚬ 领域空白：横扫全部 65 篇全文，没有任何一篇机器人动力学或世界模型论文在无工况标签、无测试奖励条件下解决了 A -> B -> C -> A 循环零遗忘恢复（ReKAP 指数遗忘抹除 A；Meta-Adapt KF 随机游走无记忆；Learning on the Fly 5 秒滑窗丢弃旧数据；NFC 与 JEPA-TTT 原文亲口承认无工况恢复或未测序列偏移；CoTTA 只往源域 W_0 拉回从而抹除新学的 B 和 C；Coherent GP 靠上帝给定地形标签作弊）。
  ⚬ 修正方案：构建固定内存上限（K \le 12 槽位、总内存 <0.5 MiB）的非参数化/半参数化工况原型槽字典。既能像 EverAdapt 保留源域正常工况锚点（Slot 0 永不覆写），又能在检测到新工况时分配独立残差权重槽 (\mathbf{c}_k, \Theta_k, \mathbf{P}_k)，切回旧路面时凭残差似然在 30–50 ms（3–5 个控制周期） 内实现软检索瞬时恢复，无需重新经历 3 秒试错收敛期！
4. 排雷四：堵死功率包络约束 MPPI 的三大数学漏洞——时间相干采样 + Lipschitz 紧缩动能守卫 DCBF + 舵轮不连续超平面平滑项
  ⚬ 三大漏洞：① 逐步独立采样将超级电容累计能量方差从 O(H^2) 低估为 O(H)（Coherent GP #44 Eq. 13）；② 机会约束下天真放大功率认知方差触发“概率稀释悖论”反而加速冲撞能量底线（DUCCT-MPPI #55 Table III）；③ 忽略 4WID-4WIS 的 8 个舵角不连续超平面 \mathbf{B}\mathbf{v}=\mathbf{0}（#50 Eq. 11）与固定静态 E_{\text{safe}}，导致 MPPI 采样频繁横跨翻舵奇异面激发出 11–49 W 无谓转舵功耗与 -430 W 反充尖峰。
  ⚬ 修正方案：在 MPPI 中采用跨视界相干参数扰动抽样（Coherent Rollout Draws） + 免概率稀释的 Lipschitz 不确定度紧缩离散控制屏障（DCBF）与动能相关减速能量守卫 E_{\text{guard}}(\mathbf{v}) + 舵角不连续面距离正则 d_{\min}(\mathbf{B}\mathbf{v})。

四、 方向 A 深度细化终极方案与三大硬核创新点重构（冲刺 IROS 2027 顶会版）

基于上述 65 篇全文精读证据链，我们将方向 A 正式细化升级为一套物理机理严丝合缝、算力延迟严格可控（Orin NX <4.2 ms @ 100 Hz）、每一处设计都能直接命中近五年顶会 Limitations 原文靶心的方法体系：PRISM-WM（Physics-Residual & Regime-Indexed Swerve World Model with Coherent Energy-Shielded Planning）。

flowchart LR
    subgraph S1["1. 冻结异步多传感器时空编码 (2.0 ms)"]
        O["8电机(电流/轮速/舵角误差)<br/>+ 6轴IMU + 总线功率 + E_buf"] --> LN["LayerNorm + Symlog<br/>(禁用CBN防BS=1坍缩)"]
        LN --> STG["冻结连续时间衰减 FC-STGNN<br/>(20.2K参数, exp(-α|Δt|))"]
        STG --> Z["紧凑物理上下文特征 φ_t (64维)"]
    end

    subgraph S2["2. 正交双接口半参数物理-功率世界模型"]
        A["高层候选扭量指令 u_t = (vx_cmd, vy_cmd, ωz_cmd)"] --> IA["接口I: 输入扭量/执行器健康适配器<br/>(210参数级线性基 + Physics Guard边界)"]
        IA --> NOM["可微 4WID-4WIS 标称骨架 f_nom<br/>(动态载荷转移κ + 三项滑移搓地功率 + 超电ODE)"]
        Z --> ORTH["接口II: 物理雅可比零空间正交残差头<br/>(不变状态 [r,β,V] 滑移残差 Δv_dot + 转舵/反充功率残差 ΔP)"]
        NOM & ORTH --> NEXT["下一拍状态预测 x_{t+1} & 缓冲能量 E_{buf,t+1}"]
    end

    subgraph S3["3. 零反向传播防遗忘持续适应 (<0.3 ms)"]
        ERR["一步真实观测新息 e_t"] --> GATE["持续激励 & 饱和门控<br/>(直行欠激励跳过更新防负迁移)"]
        GATE --> BANK["K槽工况原型字典 M = {(c_k, Θ_k, P_k)}<br/>(Slot-0永久锁定标称工况A, <0.5 MiB)"]
        BANK --> RLS["闭式分块 RLS / 卡尔曼递推更新活跃槽<br/>+ 跨槽马氏距离软检索 (30-50 ms瞬时切回)"]
        RLS -.->|"注入参数与后验协方差 (Θ, Σ)"| IA & ORTH
    end

    subgraph S4["4. 相干能量护盾实时 MPPI (<1.8 ms)"]
        NEXT --> COH["跨视界相干参数抽样 Θ^(m)<br/>(精确还原 O(H^2) 积分能量方差)"]
        COH --> DCBF["动能减速守卫 DCBF + Lipschitz紧缩<br/>+ 8不连续超平面距离 d_min(Bv) 抑翻舵功耗"]
        DCBF --> ACT["安全前缀重连输出最优动作 u_t* (50-100 Hz)"]
    end


4.1 升级版创新点一：面向 8 电机过驱动耦合的“正交双接口”半参数物理-功率潜世界模型（解决 #12, #14, #30, #43, #47, #56 的共性缺陷）

不再使用笼统的“物理模型 + 黑盒 MLP 残差”，而是针对 4WID-4WIS 8 电机控制 3 平面自由度（5 个冗余自由度）的独特机电耦合机理，建立结构可辨识且彻底免除测试期特征重编码的半参数动力学方程：

1. 融合动态载荷转移与三项滑移损耗的可微 4WID-4WIS 标称骨架 f_{\text{nom}}：
  ⚬ 运动与载荷骨架：将底盘状态表示为无坐标不变速度向量 \mathbf{v}_t = [v_x, v_y, \omega_z]^\top（等价转换自 [r, \beta, V]，借鉴 #48 2507.23339）、4 个舵角状态 \boldsymbol{\delta}_t \in \mathbb{R}^4 与超级电容缓冲能量 E_{\text{buf}, t} \in [0, E_{\max}]。在标称骨架中引入纵向/侧向加速度准静态载荷转移比 \kappa_i(\dot{v}_x, \dot{v}_y)（借鉴 #51 IJPHM'26，修正 swervesim 恒定法向力假设），计算四轮标称摩擦圆与广义合力 \mathbf{w}_{\text{nom}}(\mathbf{v}_t, \boldsymbol{\delta}_t, \mathbf{u}_t)。
  ⚬ 机电功率骨架：结合 M3508/GM6020 电机铜损+反电动势功率模型（呼应 #56 BC-NMPC 的二次电流功率平衡）与 #47 2506.04752 的三项轮胎机械损耗分解（纵滑功率 P_s + 侧偏功率 P_\alpha + 转舵原地搓地功率 P_t = \sum_{i=1}^4 |k_t F_{N,i} \dot{\delta}_i|）以及 #57 Battery-Aware RL 的负载突增瞬态项 \phi_{\text{onset}} = \max(\|\dot{\boldsymbol{\delta}}_t\|_2^2 - z_{h,t}, 0)，构成标称总线功率 P_{\text{nom}}(\mathbf{x}_t, \mathbf{u}_t)。
2. 异步多传感器连续时间衰减时空编码器（绑定导师 FC-STGNN / GAP-STGNN 脉络）：
  ⚬ 将过去 H_p = 25 拍（0.25 s @ 100 Hz）的 20+ 通道本体观测（4 驱动轮速/电流、4 舵角/角速度/电流、6 轴 IMU、总线功率、E_{\text{buf}}）经 Symlog 跨量纲压缩（#4 DreamerV3，统一处理弧度级舵偏与 -430 W 再生制动尖峰）与 LayerNorm（#60 SAR）后，送入连续时间间隔衰减 \exp(-\alpha |\Delta t_{tr}|) 改进的 FC-STGNN 编码器 \Phi_{\text{ST}}（#61，~20K 参数，捕获“舵机干摩擦滞后 15 ms \to 对角驱动轮电流激增 \to 横摆偏航”的跨传感器异步相位耦合），输出紧凑上下文向量 \boldsymbol{\phi}_t \in \mathbb{R}^{64} 与低秩基特征 \boldsymbol{\psi}(\mathbf{x}_t, \mathbf{u}_t, \boldsymbol{\phi}_t) \in \mathbb{R}^d（借鉴 #37 OptCar 的单 [CTX] 解耦范式，每个控制周期仅在历史观测上跑 1 次编码器，未来 H 步 MPPI 推演零编码开销！）。
3. 正交双接口线性基参数化（防止残差吞噬物理参数 + 免反向传播）：
  ⚬ 接口 I（输入扭量与执行器退化映射 \Theta^{\text{in}}）：借鉴 Sandwich-Residuals（#14）的 210 参数动作残差发现与 Deep Dynamics（#30）的 Physics Guard 边界约束，在标称骨架入口建模有效控制扭量修正：
    
    $$\tilde{\mathbf{u}}_t = \text{Guard}(\Lambda(\Theta^{\text{in}})) \mathbf{u}_t + \mathbf{b}(\Theta^{\text{in}}, \boldsymbol{\phi}_t)$$
    
    其中对角缩放 \Lambda \in [\underline{\lambda}, 1]^3 与偏置 \mathbf{b} 直接吸收单轮限扭降额、舵角零偏引起的等效横摆力矩偏置与转舵功率抢占导致的自转-平移相位滞后。
  ⚬ 接口 II（物理雅可比正交投影状态-功率残差 \Theta^{\text{out}}）：借鉴 ISP-Dyn（#43）防参数吞噬机理，令输出残差基 \tilde{\boldsymbol{\psi}}_t = (\mathbf{I} - \mathbf{J}_{\text{in}} \mathbf{J}_{\text{in}}^\dagger)\boldsymbol{\psi}_t 在局部数值上与接口 I 物理雅可比 \mathbf{J}_{\text{in}} 正交，联合预测平面加速度残差与未建模电功率残差（吸收 11–49 W 高频转舵摆动电损耗、1.3× 温升内阻漂移及 -430 W 反充尖峰）：
    
    $$\begin{bmatrix} \hat{\mathbf{v}}_{t+1} \\ \hat{E}_{\text{buf}, t+1} \end{bmatrix} = \begin{bmatrix} \mathbf{v}_t + \Delta t \cdot f_{\text{nom}, v}(\mathbf{x}_t, \tilde{\mathbf{u}}_t) \\ \text{clip}_{[0, E_{\max}]}\!\big(E_{\text{buf}, t} + \Delta t (P_{\lim} - P_{\text{nom}}(\mathbf{x}_t, \tilde{\mathbf{u}}_t))\big) \end{bmatrix} + \Delta t \begin{bmatrix} \Theta_v^{\text{out}} \tilde{\boldsymbol{\psi}}_t \\ -\Theta_P^{\text{out}} \tilde{\boldsymbol{\psi}}_t \end{bmatrix}$$

4.2 升级版创新点二：面向 A -> B -> C -> A 循环切换的“激励-惊讶度双门控”零反向传播原型字典持续适应（解决 #15, #21, #22, #33, #58–#65 的遗忘与延迟死结）

彻底抛弃在边缘端既慢又易遗忘的在线 SGD/LoRA 反向传播，将导师 EverAdapt（#64）、Transfer Score（#62）与 Anchor Voting（#63）的思想升华为闭环动作条件动力学下的毫秒级非参数+半参数混合记忆系统：

1. 防负迁移“持续激励 + 新息饱和”双门控（Excitation & Saturation Gate）：
  ⚬ 针对 #33 Meta-Adapt KF 指出的“直行欠激励参数发散”与 #59 EATA / #62 Transfer Score 的冗余噪声更新问题，定义瞬时激励度 \gamma_{\text{exc}, t} = \|\mathbf{v}_t\|_2^2 + \eta_\omega \omega_{z,t}^2 + \eta_\delta \|\dot{\boldsymbol{\delta}}_t\|_2^2 与归一化新息白化统计量。当机器人处于静止或低激励匀速直行（\gamma_{\text{exc}, t} < \epsilon_{\text{exc}}）或当前残差误差已落入传感器底噪带时，完全冻结参数更新（0 FLOPs 更新开销），从根源上杜绝欠激励漂移与负迁移。
2. 闭式分块 RLS / 卡尔曼秒级更新 + K 槽工况原型字典（Regime Prototype Bank \mathcal{M}）：
  ⚬ 维护至多 K=12 个工况槽 \mathcal{M} = \{(\mathbf{c}_k, \Theta_k, \mathbf{P}_k, n_k)\}_{k=0}^{K-1}（总占用 <0.5 MiB），其中 Slot 0 永久锁定仿真/标称干地先验 \Theta_0 不被覆写（修正 #58 CoTTA 只回退源域与 #22 ReKAP 指数遗忘抹除源域的双重缺陷）。
  ⚬ 每收到一步真实转移 (\mathbf{x}_t, \mathbf{u}_t, \mathbf{x}_{t+1}, P_{\text{meas}, t})，并行计算全部已激活槽的一步预测马氏惊讶度（Mahalanobis Surprise）：
    
    $$s_{k,t} = \mathbf{e}_{k,t}^\top (\mathbf{H}_t \mathbf{P}_k \mathbf{H}_t^\top + \mathbf{R})^{-1} \mathbf{e}_{k,t}, \quad w_{k,t} = \frac{\exp(-\frac{1}{2} s_{k,t})}{\sum_{j} \exp(-\frac{1}{2} s_{j,t})}$$
  ⚬ 三种无监督自适应动作（全程无需任何工况标签或任务奖励！）：
    ⚬ 瞬时切回恢复（Recall in 30–50 ms）：当机器人从工况 C（如单轮降额/湿滑垫）切回历史见过的工况 A 或 B 时，对应历史槽的马氏距离 s_{k^*, t} 瞬间跌至最低，软检索权重 w_{k^*, t} \to 1 在 3–5 拍（30–50 ms） 内直接激活旧槽参数 \bar{\Theta}_t = \sum_k w_{k,t} \Theta_k，向后迁移遗忘率（BWT）趋近于零！
    ⚬ 新工况开辟（Spawn）：若所有现有槽的短窗平均惊讶度 \bar{s}_{k,t} > \chi^2_{0.99} 且激励充足（\gamma_{\text{exc}, t} \ge \epsilon_{\text{exc}}），自动在空闲槽（或合并余弦距离最近的两个冗余槽）初始化新工况原型 (\mathbf{c}_{\text{new}} = \boldsymbol{\phi}_t, \Theta_{\text{new}}, \mathbf{P}_0)。
    ⚬ 活跃槽零反向传播递推更新（<0.25 ms）：仅对最大责任槽 k^* 执行带范数裁剪（#22 ReKAP \text{clip}_\gamma）的闭式分块 RLS / 卡尔曼增益矩阵更新 (\Theta_{k^*}, \mathbf{P}_{k^*})，在 1.5–3 秒内收敛至全新的未知摩擦或故障复合工况。

4.3 升级版创新点三：时间相干动能守卫 DCBF-MPPI 实时规划与 SwerveContinualBench 基准（解决 #36, #44, #50, #52–#55 的安全与算力矛盾）

在边缘端 Jetson Orin NX <5 ms（实测目标 3.2–4.2 ms，稳跑 100 Hz） 硬预算内，实现显式抗功率模型失配与抗翻舵尖峰的安全采样控制：

1. 跨视界时间相干不确定度抽样（Horizon-Coherent Rollout Sampling）：
  ⚬ 借鉴 #44 Coherent GP MPPI（Eq. 13）对积分方差 O(H^2) 的理论证明，将 N_{\text{pop}} = 512 条候选控制序列分成 M = 16 组相干参数世界，从当前混合后验 \mathcal{N}(\bar{\Theta}_t, \bar{\mathbf{P}}_t) 中抽取 M 个参数扰动 \tilde{\Theta}^{(m)} 并在未来 H = 25 步（0.5 s @ 50 Hz 或 0.25 s @ 100 Hz）整个推演视界内保持恒定。仅用一次批量矩阵乘即可精确捕获功率模型失配导致的缓冲能量累积透支风险，且完全免除了昂贵的 GP 采样开销。
2. 免概率稀释的“动能减速能量守卫”离散控制屏障（Kinetic-Guard Lipschitz DCBF）+ 舵角不连续面正则：
  ⚬ 摒弃会引发“概率稀释加速悖论”（#55 DUCCT-MPPI）的机会约束写法，融合 #52 Shield-MPPI、#53 Hybrid Energy Guard（Theorem 1）与 #54 PECTS（Eq. 29 Lipschitz 紧缩）：定义依赖当前动能与自转角动能的最短安全减速能量底线：
    
    $$E_{\text{guard}}(\mathbf{v}_k) = E_{\min} + \eta_{\text{kin}} \left(\frac{1}{2} m (v_{x,k}^2 + v_{y,k}^2) + \frac{1}{2} I_z \omega_{z,k}^2\right)$$
    
    并在相干推演上施加 Lipschitz 认知标准差紧缩的离散控制屏障函数（DCBF）：
    
    $$h_E(\mathbf{x}_k) = \mu_{\hat{E}_{\text{buf}, k}} - \beta_{\text{ucb}} \sigma_{\hat{E}_{\text{buf}, k}} - E_{\text{guard}}(\mathbf{v}_k), \quad \Delta_{\text{cbf}, k} = \max\!\big(0,\ -h_E(\mathbf{x}_{k+1}) + (1 - \alpha_{\text{cbf}}) h_E(\mathbf{x}_k)\big)$$
  ⚬ 同时在轨迹阶段代价中加入 #28 Reaching the Limit 推荐的轮廓进度目标（Contouring Progress Cost）与 #50 2510.19054 推导的 8 个舵角不连续超平面距离惩罚 \alpha_{\text{swerve}} \exp(-\gamma d_{\min}(\mathbf{B}\mathbf{v}_k))，并采用 #54 PECTS 的非平均安全前缀重连机制（Safe Prefix Rewiring）兜底——不仅保证超级电容缓冲能量零耗尽断电（Power Violation = 0%），而且从轨迹源头抑制了高速 spin_translate 跨越奇异面引起的 180° 猛烈翻舵功率抢占！

4.4 Jetson Orin NX 单步 <5 ms 边缘实时延迟拆解与核心消融设计

对照 #36 D-res MPC（Xavier 单核 3.11 ms）、#56 BC-NMPC（Vim3 2.85 ms）、#11 RWM（双 GRU 1.0 ms）与 #61 FC-STGNN（2.03 ms）的实测硬件基准，PRISM-WM 在 Jetson Orin NX（FP16 TensorRT / PyTorch torch.compile CUDA Graph）上的单周期时间预算完全闭合：

流水线阶段	调用频率（每控制周期）	参数量 / 矩阵规模	预期 Orin NX 耗时	对标全文实测依据
1. 冻结 FC-STGNN 历史编码	仅当前时刻跑 1 次（不随 H 步重复）	~20.2K 参数，0.86 MFLOPs	~0.8–1.2 ms	#61 FC-STGNN Table 6（2.03 ms @ 未编译 Python）+ #37 OptCar TRT FP16 加速
2. K 槽惊讶度软检索 + 分块 RLS 更新	仅在激励门控开启时跑 1 次	K\le 12，低秩维度 d \le 32 矩阵求逆	~0.15–0.25 ms	#22 ReKAP 45\times 103 零反向传播分块 RLS（无任何自动求导开销）
3. 相干参数半参数骨架 + DCBF-MPPI 采样	N_{\text{pop}}=512 \times H=25 步并行 CUDA 张量核	解析向量化 swervesim + 线性基点积	~1.6–2.2 ms	#11 RWM + #52 Shield-MPPI GPU 并行推演 + #34 HyperPM 免除 NN 雅可比
总单步闭环延迟（Total WCET）	100 Hz（10 ms 周期）或 50 Hz（20 ms 周期）	总参数 <150K，记忆字典 <0.5 MiB	~2.6–3.7 ms（严格 <5 ms）	比 TERRA（500 ms）快 140 倍，比 Feel-WM（800 ms）快 220 倍

直击顶会审稿人痛点的 6 组消融实验矩阵（可以直接写进 IROS 2027 Table II）：

1. w/o Physics Skeleton（退化为纯黑盒潜世界模型 TD-MPC2 / RWM）：验证在未见复合故障（Split-\mu + 单轮 40% 限扭）下的分布外泛化与物理可解释性；
2. w/o Orthogonal Dual-Interface（退化为无正交约束单输出残差或在线 Adam 微调）：复现 ISP-Dyn 指出的“残差吞噬物理参数”与 Sandwich-Residuals 指出的反向传播延迟超标/输入动作残差缺失退化；
3. CBN vs. Frozen-LN + Excitation Gate（直接验证排雷一与排雷二）：在 100 Hz 含长直道（欠激励自相关流）+ 急弯轨迹上，展示传统 CBN 的统计坍缩及无激励门控时的直道参数负迁移；
4. w/o Regime Prototype Bank（退化为 ReKAP 指数遗忘 RLS 或 Learning on the Fly 5 s 滑窗）：在 A (干地) -> B (左右 Split-μ) -> C (单轮降额+舵偏 12°) -> A (干地) 循环序列上，定量展示切回 A 瞬间的超调峰值与向后迁移指标 BWT（预期遗忘退化降低 80% 以上，恢复时间从 3.5 s 缩短至 <0.05 s）；
5. Independent Gaussian vs. Coherent Kinetic-Guard DCBF（直接验证排雷四）：在 1.3× 功率模型失配 + 高速 spin_translate 工况下，对比逐步独立噪声采样、机会约束（触发概率稀释悖论）与相干动能守卫 DCBF 的超级电容耗尽断电率（Power Violation %）及轨迹偏航角；
6. w/o Swerve Discontinuity Critic：定量统计高速自转平移机动中穿越 \mathbf{B}\mathbf{v}=\mathbf{0} 引发的无谓翻舵次数、11–49 W 舵机抢占功耗占比与 -430 W 反充尖峰抑制率。

是否确认采纳上述经 65 篇全文排雷后的 PRISM-WM 四项核心升级设计，由我将完整的 65 篇全文精读证据库同步归档为项目目录下的 11_direction_a_65paper_fulltext_audit_and_prism_wm.md 并对应修订 09_systematic_paper_reading_guide.md 的算法公式与子任务接口契约？
方向A深度细化方案（v5）：面向摩擦极限、功率缓冲约束与局部退化的过驱动4WID-4WIS半参数潜世界模型与防遗忘持续适应

基于 Hou et al. (2026) 与 Nguyen & Hong (2026) 两篇世界模型综述建立的评估坐标系，本报告对 2022–2026 年间 77 项核心条目（覆盖 82 篇代表性论文）进行了逐篇正文公式、传感器与控制频率假设、计算耗时及作者自述 Limitations 的穿透式核查，横跨具身潜世界模型、极限摩擦与半参数残差动力学、防遗忘持续测试时适应（CTTA）以及过驱动 4WID-4WIS 功率与安全约束控制四大领域，并据此对 09 号文档（v4）与 10 号文档锁定的方向 A（IROS 2027 冲刺，2027-03-01 截稿）完成反向排雷与 v5 级数学建模重构。审计结果表明：当前具身世界模型在敏捷轮式底盘落地时面临显著的“实时延迟墙”（主流视觉、扩散与 ViT 世界模型单步规划耗时处于 800 ms 至 221.97 s 区间，比 50–100 Hz 边缘控制周期慢 2 至 4 个数量级） 与“隐式分布漂移崩溃墙”（同回合内发生摩擦突变、执行器衰减或外源干扰时，冻结潜世界模型成功率从 77.5%–92.0% 跌至 7.8%–47.7%，而仅拟合已执行轨迹的在线梯度微调甚至会恶化未执行候选动作序列的反事实推演精度）。

将这 82 篇文献暴露出的六大未解决死穴投射回 INFANTRY_3（车重 17.4 kg，转向模组安装半径 0.2687 m，轮半径 0.055 m，4 驱 M3508 + 4 转 GM6020）的 1 kHz 机电耦合动力学，我们定位并修补了 09 号文档 v4 方案中潜藏的四处机制隐患。首先，若将 GAP-STGNN 的全连接传感器-时间块图编码器置于 512 条轨迹、15 步视界的 MPPI 想象推演内循环，单周期算力需求高达 75.26 GFLOPs，无法满足 <5 ms 边缘预算。其次，v4 仅预测底盘级整体速度/偏航与总母线功率残差 $(\Delta \dot{x}_t, \Delta P_t)$，在线性化灵敏度奇异值分析中，其对 13 维混合失配参数（4 轮扭矩有效率、4 轮转向零偏、3 维纵横/不对称摩擦、2 维驱转损耗倍率）的雅可比矩阵秩亏（秩仅为 10/13），易混淆外部单侧打滑与内部单轮限流降额。再次，EverAdapt 原生依赖离散故障类别伪标签与源域有标签样本同批重放，直接迁移至无标签连续回归控制存在接口断层，且侵入式主干微调会触发“观测者效应”破坏内化物理守恒结构，乐观规划适应损失（如 OpTTA）则会低估电容能耗并在典型失配算例下于 1.22 s 内耗尽 60 J 缓冲池引发欠压保护。最后，单向功率积分忽略了高速急刹（典型极限机动总动能约 81.5 J）反电动势倒灌的过压边界，且 MPPI 软代价惩罚在在线适应收敛前的 0.5–2.0 s 瞬态窗内难以阻止高斯采样尾部泄漏至掉电危险区。

针对上述隐患，本报告在不发散任何新场景、不采购任何额外硬件、严格遵守 27_sim/27_swerve_wm/ 代码隔离红线的前提下，提出迭代升级的 v5 架构（PAST-PhysWM + SR-CTTA + EC-LatentMPPI）：构建“每周期单次编码、推演内循环纯向量化”的 9 节点底盘物理拓扑平滑自适应图编码器（单次前向仅 0.353 MFLOPs）与轮组机电分解型双头物理残差接口，使 13 维混合失配灵敏度雅可比恢复满秩（13/13，条件数 506.60）；建立基于不变性时间尺度分层的非侵入式分层残差持续测试时适应机制（SR-CTTA），融合持续物理锚定层归一化（CPN）、新息卡方惊喜门控的低秩残差原型库（总内存 <64 KB，支持 A → B → C → A 循环工况 1 拍热切换召回）以及无需特权奖励的控制灵敏度加权与反事实方向激励正则；设计不确定性收紧的悲观离散时间能量控制障碍函数（Energy-DCBF）闭式前向投影潜空间 MPPI，以单周期 120.19 MFLOPs 的极低运算量（基于 Apple M5 / Jetson Orin NX 等效小批量吞吐与算子调度开销的理论估算耗时为 4.08 ms < 5.0 ms，支持 100 Hz 闭环）抑制母线欠压掉电与急刹过压风险。此外，本报告同步修正了 09 号文档中一处文献编号误植（arXiv:2409.18924 实为医疗智能体论文 AIPatient 而非机器人世界模型），并标注了相关近期预印本的撤稿状态，以保障 IROS 2027 投稿引文严谨无误。

第一章 双综述理论坐标系校准与方向A生态位锁定

1.1 两篇2026综述的核心分类学与闭环评估准则

Hou et al. (2026)（World Model for Robot Learning: A Comprehensive Survey，arXiv:2605.00080，09 号文档标注为 IJRR 2026 在审综述，由南洋理工大学 MARS 实验室联合 UC Berkeley、Stanford、ETH Zurich 等机构撰写） 与 Nguyen & Hong (2026)（World Models: A Comprehensive Survey of Understanding, Predicting, and Acting in the Physical and Social World，SSRN 6891338） 从互补维度确立了当前机器人世界模型的审稿评估标准。

Hou et al. (2026) 采取策略耦合中心视角（Policy-Centric Perspective），指出可行动世界模型（Actionable World Model）的核心任务并非合成高逼真像素视频，而是生成控制一致的未来状态演化（Control-Consistent Futures），从而提供前瞻预测（Foresight）、想象驱动规划（Imagination-Driven Planning）与合成数据增广三大能力。该综述沿耦合紧密度将策略与世界模型的交互架构划分为六类范式：解耦逆动力学（Predict-then-Act / IDM）、单主干统一生成（Single-backbone WAM）、专家混合主干（MoE/MoT）、统一 VLA、潜空间内化世界模型（Latent-Space Internalization）与符号抽象模型。在该综述第 8 节中，作者明确列出了制约具身世界模型落地的六大开放瓶颈：8.1 因果条件化鸿沟（Causal Conditioning Gaps）、8.2 计算效率与实时延迟瓶颈（Efficiency Bottlenecks）、8.3 多模态感知融合瓶颈（Multi-Modal Perception Bottlenecks）、8.4 与经典控制理论的深度集成（Classical Control Integration）、8.5 符号结构抽象与 8.6 闭环评估指标体系缺失（Open Challenges in Evaluation Metrics）。同期另一篇聚焦机器人操作的世界模型综述（arXiv:2606.00113）同样强调，世界模型无需重构环境的全部细节，只需准确预测决定候选动作是否物理可执行、是否符合安全边界以及能否支撑规划而不被策略利用模型漏洞作弊（Model Exploitation）的关键动态变量。

Nguyen & Hong (2026) 则构建了正交的双视图分类学（Two-Axis Taxonomy）与统一概率形式化框架。视图 A（认知功能，View A）将世界模型按职责划分为通过紧凑潜表征估计当前状态的理解（Understanding）、通过前向模拟预演动作后果的预测（Predicting）、以及通过模型搜索或想象轨迹优化决策的行动（Acting）。视图 B（架构实现，View B）沿时间建模（循环状态空间 RSSM、自回归 Transformer、扩散模型）、空间表征（潜向量、BEV、占据栅格）与生成基底（扩散解码器、自回归视频生成、联合嵌入预测 JEPA）三个独立设计轴展开。在部分可观测马尔可夫决策过程（POMDP）形式化下，该综述严格区分了两类核心条件分布的计算边界：一是滤波后验（Filtered Posterior） $q_\phi(z_t \mid z_{t-1}, a_{t-1}, o_t)$，仅在真实高频传感器观测 $o_t$ 到达时触发，用于融合观测并消除隐状态不确定性；二是动力学先验（Dynamics Prior） $p_\theta(z_t \mid z_{t-1}, a_{t-1})$，在无未来真实观测的规划想象期内独立前向滚动，支撑候选动作序列的反事实评估。

1.2 方向A在双综述坐标系中的精准定位与文献卫生核查

将方向 A 置于上述双综述坐标系中审视，其创新切入点恰好覆盖了当前具身世界模型最薄弱的交叉地带：在 Hou et al. (2026) 分类体系中，方向 A 同时回应了 8.1 因果条件化（解耦自身过驱动舵轮控制效应、内部功率限幅与外部非平稳路面扰动）、8.2 毫秒级边缘计算效率（<5 ms 机载闭环）与 8.4 经典物理动力学及能量控制约束集成三大挑战；在 Nguyen & Hong (2026) 体系中，方向 A 通过高频多通道机电拓扑图编码器实现 $q_\phi$ 的每周期单次实时隐状态滤波，并依托可微过驱动运动学与双向混合储能解析骨架耦合低秩自适应残差先验实现 $p_\theta$ 的高吞吐并行推演。

在展开文献矩阵核查前，本报告先行纠正了 09 号文档（v4）参考文献列表中的三处文献卫生问题，以消除 IROS 2027 盲审潜在风险：其一，09 号文档第 II-A 节第 4 条将 DWM (ICRA 2025, Wu, P., et al.) 标注为 arXiv:2409.18924，经核查原始记录，arXiv:2409.18924 实为电子病历大语言模型虚拟病人论文 AIPatient: Simulating Patients with EHRs and LLM Powered Agentic Workflow，而 Philipp Wu 等人的真机世界模型经典论文 DayDreamer 正确编号为 arXiv:2206.14176（CoRL 2023），正式投稿 LaTeX 须剔除 2409.18924；其二，arXiv:2605.00080 的准确题录标题为 World Model for Robot Learning: A Comprehensive Survey，第一作者为 Bohan Hou（而非 Hou, Y.）；其三，ShiftWM-Bench（arXiv:2612.01237）在 OpenReview 上登记为 ICLR 2027 撤稿提交记录，而 RoboAda（arXiv:2611.30209）在提交次日因合作者审阅未完由作者主动撤回 v2。因此，在 IROS 2027 论文正文中，应以同行评审正式发表的顶刊顶会文献（如 EverAdapt [MSSP 2025]、GAP-STGNN [TPAMI 2026]、TERRA [CoRL 2026]、TEMPO [NeurIPS 2026]、EVORA [T-RO 2024]、Learning on the Fly [RA-L 2026]）作为核心方法论基石，仅将未定稿预印本作为现象佐证。

第二章 近五年（2022–2026）77项（82篇）核心论文全文级精读与真实缺陷矩阵

本章严格遵循逐篇核查正文公式、传感器与控制频率假设、计算耗时、实验设置真相及 Limitations 原话的标准，按四大技术象限对 2022–2026 年间 77 项文献条目（共涵盖 82 篇核心论文）进行系统拆解。

2.1 第一象限：具身潜世界模型、循环状态模拟器与视觉-动作模型（16项 / 16篇）

编号与文献标识	核心方程与模型机制	传感器假设与控制频率	单步计算耗时与硬件	实验设置真相（仿真/真机）	正文 Limitations 与面向方向A的真实死穴
01. Hou et al. (2026)
arXiv:2605.00080
综述	统一定义动作条件预测分布 p(x_{t+1:t+H} \mid x_t, a_{t:t+H-1}, l)，梳理 IDM 至潜空间内化 6 大策略耦合范式	涵盖低频视觉 VLA（1–10 Hz）至本体控制（20–50 Hz）	视频生成范式为秒级；潜空间范式为十毫秒至秒级	汇总操作、导航、自动驾驶基准	Sec. 8.1–8.4 指出：缺乏因果条件化抗干扰能力、高频闭环推理延迟过高、多模态异步感知融合薄弱、未与经典控制物理约束集成
02. Nguyen & Hong (2026)
SSRN 6891338
综述	POMDP 滤波后验 q_\phi(z_t \mid z_{t-1},a_{t-1},o_t) 与想象先验 p_\theta(z_t \mid z_{t-1},a_{t-1}) 的 ELBO 变分下界	跨模态通用抽象，未绑定电机级 1 kHz 采样	指出现有自回归与扩散基底算力开销巨大	跨 6 大应用领域的宏观评估体系	归纳七大开放难题：缺乏因果与物理定律约束、长程滚转误差累积、规划器利用模型幻觉作弊（Exploitation）、Sim-to-Real 迁移脆弱
03. Manipulation WM Survey (2026)
arXiv:2606.00113	按预测功能而非模态定义世界模型：候选动作过滤、在线反事实搜索、学习环境与结果验证	视觉/触觉/几何特征流，典型操作频率 5–30 Hz	依赖表征维度，轨迹级预测受复合误差制约	聚焦机械臂接触丰富型操作评估	指出学习模拟器可用于策略排序，但若可被漏洞利用则用于策略优化并不安全；长预测序列使规划器面临严重的想象-现实状态漂移
04. DayDreamer
Wu et al., CoRL 2023
arXiv:2206.14176	RSSM 确定性循环态 h_t + 随机离散潜态 z_[span_43](start_span)[span_43](end_span)t，在潜空间想象轨迹上并发训练 Actor-Critic	本体关节角、姿态与角速度（Unitree A1 12 电机）；20 Hz PD 位置目标	异步解耦 Actor 交互线程与后台 Learner GPU 训练线程	真机 Unitree A1 从仰卧到行走需 1 小时在线试错，外加机械臂实验	20 Hz 频率不足以抑制舵轮高速打滑；在线探索期无硬安全或功率包络保护，依赖耐摔硬件承受跌倒；纯黑盒潜空间缺乏物理外推保证
05. DreamerV3
Hafner et al., Nature 2025
arXiv:2301.04104	32 \times 32 离散分类潜变量 + unimix (\varepsilon=0.01) + symlog 双热编码预测与 KL 平衡损失	视觉像素 + 低维本体向量，固定超参跨领域训练	全尺寸 h_{\text{dim}}=512 含像素解码器，计算与显存开销沉重	Atari、DMControl、Minecraft 等仿真基准为主	像素重构损失在存在外源视觉干扰噪声时严重退化；离线无奖励零样本规划表现较弱（DINO-WM 对比测试中 Push-T 仅 30%）；无部署期秒级适应
06. TD-MPC2
Hansen et al., ICLR 2024
arXiv:2310.16828	无解码器隐式潜动力学 z' = d(z,a,e) + SimNorm（8 维单纯形温度投影）+ 5 成员 Q 集成 + 潜空间 MPPI	本体状态或 RGB 编码；仿真环境典型步长 20–50 Hz	同类基准测得标准潜 MPPI 耗时 27.64 ms，叠加 10 步流策略先验升至 37.31 ms	104 个在线连续控制仿真任务（单模型最高 317M 参数）	依赖奖励塑造潜空间（移除奖励后离线规划成功率归零）；部署时权重冻结难以应对同回合突发动力学漂移；无约束高斯采样不保障硬能量边界
07. UniSim
Yang et al., ICLR 2024
arXiv:2310.06114	统一“动作输入-视频输出”条件视频扩散观测预测模型 p(o_t \mid o_{t-1}, a_{t-1})	文本高层指令或离散化低维末端位移 \Delta x, \Delta y + RGB 帧	多步视频扩散去噪为秒级耗时，无法高频闭环	互联网图文视频混合预训练 + Language Table 真机零样本策略迁移	作者访谈与后续评测指出生成视频仍存在物理幻觉（Hallucination）；缺失质量、摩擦系数与电机功率等显式物理量，实时性不支持敏捷底盘控制
08. DINO-WM
Zhou et al., 2024/2025
arXiv:2411.04983	冻结 DINOv2 提取 14 \times 14 \times 384 补丁网格 + 19M 因果 ViT 预测器 + CEM 规划（100 样本 × 10 轮迭代）	196×196 RGB 图像，刚体任务采用 frameskip = 5	技术评测综述记录其在 NVIDIA A6000 上单步规划耗时达 48–53 s	纯仿真评测（PointMaze、Push-T、绳索/颗粒操作），无真机实验	单步约 53 s 的耗时比 <5 ms 慢约 10,600 倍；据技术复盘，训练未见物体形状（PushObj）成功率仅 34% ，NavLWM 实测其室内导航仅 42.0%
09. NWM
Bar et al., CVPR 2025
arXiv:2412.03572	10 亿参数条件扩散 Transformer（CDiT），上下文 4 帧，目标帧自注意力 + 历史帧交叉注意力 + LPIPS CEM	第一视角 RGB 视频 + 3-DoF 平面位姿增量动作，生成帧率 1–4 FPS	64 张 H100 训练；LiteNWM 在 RTX 5090 实测 NoMaD+NWM-XL（H=4, K=16）单步耗时 221.97 s	录制数据集离线评测（RECON/SCAND/HuRoN），无真机闭环运行	Sec. 5 自承未知环境易发生模式坍塌（Mode Collapse，退化向训练分布）；上下文仅 4 帧缺乏长期空间一致性，HuRoN 独立规划 ATE（4.12）劣于 NoMaD（3.73）
10. RWM
Li, Krause, & Hutter, 2025
arXiv:2501.10100	双重自回归 GRU 架构（内循环 M=32 历史上下文更新，外循环 N=8 预测自回归回喂）+ MBPO-PPO	45 维四足本体状态（基座速度/重力投影 + 12 关节位置/速度/扭矩）；50 Hz	策略在 GPU 想象中训练完成，真机仅部署静态轻量策略网络	Isaac Lab 4,096 台并行仿真机器人预训练模型 + ANYmal D 真机零样本行走	Sec. 4 指出从零训练时策略会利用模型不准确区域导致不稳定，需依赖仿真预训练与特权接触/终止信息 c_{t+k}；部署期无在线适应与安全包络保护
11. RWM-O / RWM-U
Li, Krause, & Hutter, 2025
arXiv:2504.16680	共享 GRU 主干后接 5 个独立高斯头 Bootstrap 集成，分离偶然方差 \sigma^2 与认知不确定度 \text{Var}_b[\mu^b]	与 RWM 相同，45 维本体特征，50 Hz	训练 5 成员集成（每成员 batch 2000）需 24 GB 显存；真机运行离线策略	基于 10,000 步仿真数据离线策略优化后部署于 ANYmal D 与 Unitree G1	仅抑制离线固定数据集上的分布外过拟合，真机部署时模型与策略冻结，无法在线辨识突发电机退化或周期性路面摩擦跳变
12. PIN-WM
Li et al., RSS 2025	将可微刚体物理模拟器嵌入视觉世界模型，通过渲染损失反传辨识质量、摩擦与恢复系数	多视角 RGB 观测 + 机械臂动作序列	需执行可微刚体接触求解与渲染，不支持百赫兹边缘闭环	桌面非抓持推动（Non-prehensile Manipulation）仿真与真机实验	依赖预设几何资产与平滑化接触梯度近似；非平滑接触求解器的不连续性易阻碍长视界梯度传播
13. LingBot-VA
Li et al., 2026
arXiv:2601.21998	统一视频与动作 Token 的因果自回归扩散世界动作模型（WAM），利用 KV-Cache 维持跨块记忆（1.4T Token 预训练）	多视角 RGB 视频流 + 机械臂连续动作块	同行对比基准（LaWAM）实测其单次推理耗时高达 4,482 ms（4.48 s）	50 项仿真操作任务 + 真机长时程桌面操作微调	单步 4.48 s 的阻塞延迟导致机器人在等待指令期间无法高频反馈修正，不适用于毫秒级高动态移动底盘防侧滑控制
14. PiJEPA
2026
arXiv:2603.25981	利用反应式策略先验（Octo）热启动 V-JEPA 2 / DINOv2 潜空间 MPPI 采样轨迹优化	第一视角 RGB 图像序列，离散导航规划帧率	依赖大型冻结视觉编码器（V-JEPA 2 / DINOv2）与策略先验前向计算	离线视觉导航轨迹数据集 ATE/RPE 评测	实测表明无先验引导的纯 MPPI 在 V-JEPA 2 潜空间中位置误差最差（终点误差 3.29 m），因高维潜动力学优化地形复杂；缺失底层物理动力学与能量约束
15. LiteNWM
Oct 2026
arXiv:2610.12368	共享冻结 DINOv3 历史编码 + 联合多步动作条件潜预测，剔除 CDiT 候选级 RGB 扩散解码以加速评估	RGB 观测历史 + 视觉目标图，重排冻结 NoMaD 采样的 K=16, H=4 候选轨迹	在 RTX 5090 上较 NoMaD+NWM-XL（221.97 s）提速 128.00 倍，折算单步仍需 约 1.73 s（1,734 ms）	RECON/SCAND/SACSoN 数据集 + 室内外真机低速导航（成功率 83.3%）	即便剔除 RGB 渲染并在桌面旗舰 RTX 5090 上运行，约 1,734 ms 耗时仍超出方向 A <5 ms 边缘预算 346 倍，且无在线动力学适应能力
16. NavLWM
Dec 2026
arXiv:2612.27870	动作条件 JEPA 联合训练显式剩余距离头与碰撞受阻代价头，替代潜空间欧氏距离打分 + CEM	局部 RGB 图像历史 + 目标图像；每回合 120 步离散动作	8 步短视界（仅覆盖最多 2 m 前向行程）CEM 搜索	200 个固定室内图像目标导航仿真回合（成功率 71.0%）	仅支持离散动作空间与短视界几何导航；模型部署期冻结，未涉及轮地非线性摩擦、侧滑角或电机功率建模

2.2 第二象限：极限摩擦、越野动力学、半参数残差辨识与敏捷控制（21项 / 21篇）

编号与文献标识	核心方程与模型机制	传感器假设与控制频率	单步计算耗时与硬件	实验设置真相（仿真/真机）	正文 Limitations 与面向方向A的真实死穴
17. KNODE-MPC / Online
Chee & Jiahao et al., RA-L 2022 / L4DC 2023
arXiv:2109.04821	物理名义微分方程与神经常微分方程残差相加 \dot{x} = f[span_116](start_span)[span_116](end_span)(x,u) + \Delta_\theta(x,u)，经 RK4 离散化嵌入 MPC	外部动捕全状态位姿反馈；无线电平均通信率 500 Hz，控制指令约 20–30 Hz	依赖地面站 Intel i7 笔记本局域网离机计算（非机载边缘推理）	32 g Crazyflie 微型四旋翼低速（<1 m/s）圆周与八字跟踪	L4DC Sec. 7 明确指出：基本假设为连续时间确定性动力学，对随机与非平滑接触系统适用性受限；在线更新直接覆盖旧权重，无循环工况防遗忘机制
18. Neural-Fly
O'Connell, Shi et al., Science Robotics 2022
arXiv:2205.06908	离线对抗元学习（DAIML）共享风场基函数 \phi(q,\dot{q}) + 在线复合卡尔曼滤波/递推最小二乘更新线性系数 a(w)	动捕或机载 GPS-EKF 全状态估计；底层姿态环 4000 Hz，外环位置自适应控制	实测代码执行与通信总延迟达 15–30 ms	真机四旋翼在时变强风洞（最高 12.1 m/s）下以 2.7 m/s 穿门飞行	正文与复现文献指出三项局限：（1）尚未解决执行器饱和极限附近规划与学习控制的耦合；（2）离散数字卡尔曼协方差矩阵 P 存在数值稳定性隐患；（3）阻尼遗忘项 -\lambda \hat{A} 会抹除历史工况记忆
19. WayFAST
Gasparino et al., IEEE RA-L 2022	用在线牵引系数估计作自监督标签，训练 RGB-D 卷积网络预测可通行性图并输入牵引自适应 MPC	前视 RGB-D 相机 + EKF/MHE 状态估计	轻量 CNN + 运动学 MPC 车载实时运行	野外雪地、沙地与树林轮式机器人真机导航	正文明确假设“轮式机器人运动学/动力学模型已知，无需学习机器人模型”；仅凭视觉外观推断牵引，遇到视觉无明显差异的湿滑地面或内部电机降额时失效
20. TerrainNet
Meng et al., RSS 2023
arXiv:2303.15771	多相机 RGB-D 立体深度补全 + 软量化反向投影 BEV + ConvGRU 时序聚合 + 多头 U-Net 预测高程/语义图 + MPPI	多路 RGB-D 相机（离线用 10 Hz 300 帧激光雷达聚合真值训练）	需维持 128×128×32 三维体素网格（作者注明更高 Z 分辨率会导致显存过高）	全尺寸 Polaris 越野车完成 1.1 km 雪坡自主行驶	依赖静态“语义类别→经验代价函数”映射，缺乏在线本体残差闭环修正；无法感知电机电流限幅、转向高频摆动损耗或突发执行器退化
21. Wild Visual Navigation (WVN)
Frey et al., RSS 2023	利用机器人指令速度与实际跟踪速度误差在线自监督训练视觉可通行性网络，投影至局部导航地图	机载 RGB 相机 + 本体里程计（底层冻结运动策略 50 Hz）	正文 Limitations 原话：未优化代码在 NVIDIA Orin 板上仅以 2.5 Hz（400 ms）运行	四足与轮式机器人野外草地/森林在线适应部署	除 2.5 Hz 低更新率外，将速度跟踪误差统一归因于视觉地形——若因超级电容枯竭限功率或单轮电机衰减导致减速，易误判前方平坦地面不可通行
22. Reaching the Limit in Autonomous Racing
Scaramuzza Group, Science Robotics 2023	对比时间最优模型预测控制（OC/MPC）与强化学习（RL）在执行器物理极限处的闭环性能边界	高频动捕/视觉惯性状态估计，底层高频推力/角速率控制	机载毫秒级 MLP 策略推理 vs 数值优化 MPC	真机竞速四旋翼突破人类冠军飞行速度极限	揭示传统 MPC 在极限处受制于名义模型失配且缺乏长视界容错价值几何，而纯无模型预训练 RL 策略在部署期面对分布外未知硬件损伤时缺乏秒级在线适应机制
23. TartanDrive 2.0
Sivaprakasam et al., ICRA 2024
arXiv:2402.01913	多模态越野自监督学习数据集与采集基础设施（同步相机、LiDAR、IMU 与轮速）	多相机、多激光雷达、IMU 与轮编码器（10–50 Hz 同步插值）	离线数据集基准，无闭环实时控制约束	全尺寸阿克曼越野 ATV 野外高速驾驶数据采集 	仅面向阿克曼转向平台提供离线感知/动力学训练数据，不包含 4WID-4WIS 独立舵轮运动学近奇异摆动、持续功率上限或周期性非平稳退化闭环评测
24. Deep Dynamics
Chrosniak et al., IEEE RA-L 2024
arXiv:2312.04374	物理约束神经网络（PCNN）由历史状态动作窗口估计单轨模型 Pacejka 轮胎系数 \{B,C,D,E\}、传动系数与转动惯量 I_z，经 Physics Guard 层限制于物理有界区间	EKF 状态估计（50–100 Hz）：位置、航向、纵横速度 v_x, v_y 与横摆角速度 \omega	在桌面 RTX 2080 Ti 上网络单次推理约 700 Hz，在 MPC 预测视界内固定该组估计系数	赛车模拟器 + Indy Autonomous Challenge 全尺寸方程式赛车实测数据（>230 km/h）	三项局限：（1）纯离线训练，部署期无在线权重更新；（2）在 MPC 整个预测视界内假设轮胎与传动系数恒定；（3）绑定前轮转向单轨自行车模型，无法刻画 4WID-4WIS 四轮独立转向横向刮擦与母线功率耦合
25. EVORA
Cai, Roy, & How, IEEE T-RO 2024
arXiv:2311.06234	证据深度学习预测牵引力离散区间 Dirichlet 后验 \text{Dir}(\boldsymbol{\beta})，推导闭式平方推土机距离损失 \mathcal{L}_{\text{UEMD}^2}，分离偶然风险（左尾 CVaR 规划）与认知不确定度（潜特征密度 p_\lambda(z_o)）	机载局部高程/语义地形特征图 + 本体状态；规划频率 30 Hz	GPU 并行采样风险感知 MPPI，30 Hz 实时规划	仿真 + 差速轮式与四足机器人野外越野真机实验	部署期网络权重冻结：遇到分布外（OOD）未知湿滑表面时，认知密度 p_\lambda(z_o) \to 0 仅使后验退化为均匀平坦先验 \boldsymbol{\beta}^{\text{prior}}=\mathbf{1}_B 被动保守降速或绕行 ，无法通过数秒交互在线学习新摩擦动力学
26. AnyCar to Anywhere
Xiao, Dolan, & Shi, ICRA 2025
arXiv:2409.15783	3 层 8 头 512 维因果 Transformer 解码器处理最近 50 步历史轨迹，实现跨车型上下文（In-Context）通用动力学预测 + MPPI	车身平面位姿与速度状态估计历史（50 步窗口）	512 维因果 Transformer 在多步采样 MPPI 中并行自回归算力需求较高	多车型仿真随机化预训练 + 1/16 至 1/10 缩微阿克曼小车室内外真机实验 	正文 Table I/II 显示：未经微调直接上真机因状态估计误差导致高速跟踪误差从 0.57 m 恶化至 1.41 m，须预先采集目标车数据在 L2 约束与数据重放下做离线微调 ；无部署期持续在线更新与功率缓冲约束
27. DR-MPC
Han, Rhinehart, & Barfoot, IEEE RA-L 2025
arXiv:2410.10646	经典运动学 MPC 叠加深度残差模块，利用少于 4 小时真实人群交互数据学习残差修正	激光雷达/相机行人检测 + 差速底盘里程计	满足室内移动机器人局部实时规划	真实拥挤室内场景差速轮式机器人社交导航实验	面向低速差速底盘避障，底层为无滑移平面运动学模型，残差网络离线训练后静态部署，未涉及轮胎摩擦极限突变或过驱动电机功率退化
28. Onozuka et al. (IEEE IV 2025)
Physics-Informed Tire AMPC	融合物理先验的可学习轮胎模型嵌入自适应模型预测控制，应对未知可变形松软地形	车载 GNSS/IMU 与轮速状态估计	车载工控机准实时求解非线性轮胎 MPC	470 kg 大型阿克曼无人地面车辆野外测试	针对重型阿克曼地面力学参数化，未涉及全向舵轮 360° 高速自旋摆动功耗与混合储能母线缓冲限制
29. Learning on the Fly
Pan, Xing, & Scaramuzza, IEEE RA-L 2026
arXiv:2508.21065	机载以 50 Hz 运行最新策略并收集轨迹，后台每 约 5 s 交替训练残差动力学网络与通过可微物理仿真器反传梯度更新策略（2 轮即 10 s 收敛）	全状态反馈或无显式状态估计的视觉输入，50 Hz 控制输出	控制环 50 Hz；后台每次残差+可微仿真策略更新周期约 5 s	敏捷四旋翼在未知气动扰动与载荷失配下的真机悬停与轨迹跟踪（悬停误差较 \mathcal{L}_1-MPC 降 81%）	迁移至方向 A 面临两项障碍：（1）四旋翼气动连续可微，而 4WID-4WIS 库仑干摩擦粘滑切换与超级电容硬截断（E_{\text{buf}}=0）使长视界可微仿真解析梯度不连续；（2）每 5 s 直接覆盖权重，循环切换回原工况时缺乏防遗忘记忆库
30. Nonplanar Sparse GP MPC
Amine et al., IEEE IV 2026
arXiv:2602.16206	名义平面单轨自行车模型 + 局部切平面姿态 (\alpha,\gamma) 条件化的递推稀疏高斯过程（Sparse GP）残差（含遗忘因子 0<\lambda\le 1）+ MPPI	7 维车辆状态 (p_x,p_y,\psi,\delta,v,\beta,r) + 局部三维地形几何法向图	依赖固定诱导点集与权重空间近似加速 MPPI 采样查询	仅在自定义 Isaac Sim 三维起伏赛道仿真验证，无真机实验	GP 核超参数须在离线训练集确定后全程固定；标量遗忘因子 \lambda [span_305](start_span)[span_305](end_span)< 1 在进入新地形后会遗忘旧地形残差；仅支持阿克曼单轨模型
31. D-res MPC
Song, Jul 2026
arXiv:2607.10243	条件扩散模型离线学习 2-DOF 单轨模型状态导数残差 \mathbf{H}=[\dot{v}_y^m-\dot{v}_y^{\text{nom}}, \dot{r}^m-\dot{r}^{\text{nom}}]^\top 的均值与方差，收紧随机 MPC 机会约束包络并重缩放横摆参考	纵向车速 v_x、横摆角速度 r、侧向加速度 a_y；控制频率 100 Hz	将扩散模型 64 次采样矩离线制成静态查找表，在线仅增一次查表，嵌入式处理器最坏耗时 4.08 ms	CarSim 多车型（紧凑型轿车/跑车/SUV）与变附着极限转向仿真测试	其 4.08 ms 耗时源于彻底放弃在线网络推理与在线适应，将残差一阶/二阶矩离线网格化制表；在 4WID-4WIS 12 维以上状态与未知执行器退化空间中，离线网格制表存在维数灾难且对分布外故障无在线修正能力
32. WM-Centric Racing Agent
Shan, ..., & Lv, Aug 2026
arXiv:2608.10618	可微动力学骨架 + 残差网络 + 速度与路面自适应的 a_x\text{--}a_y 超椭圆可行加速度包络 (a_x/g_x(v_x))^2 + (a_y/g_y(v_x))^2 \le 1 + 博弈注意力预测	LiDAR + RTK-GNSS + IMU + 轮速高频多模态融合定位	全尺寸赛车车载高性能计算平台分层规划控制	全尺寸自动驾驶方程式赛车对抗博弈与极限圈速演进	依赖跨场次累积数据集 \mathcal{D} 渐进式更新模型与物理边界，而非同回合 2–5 s 流式防遗忘测试时适应；超椭圆包络仅约束质心加速度，未耦合 8 电机高频转向功耗与超级电容缓冲余量
33. Feel-WM
Son et al., Sep 2026
arXiv:2609.19863	冻结 DINOv2 ViT-B/14（256 视觉补丁）+ 1D-CNN 本体编码器经 FiLM 调制注入动力学 Transformer，自回归预测视觉特征、本体振动/滑移特征 \hat{p} 与失控风险 \hat{c} + CEM	双目相机（ZED 2i）+ IMU + 轮/关节编码器；重规划频率仅 1.25 Hz（周期 0.8 s）	在 Jetson AGX Orin 上用 CEM 仅评估 16 条候选轨迹耗时 800 ms	TartanDrive 2 / Gazebo / Isaac Sim + Clearpath Husky 山地越野真机（30 趟完成 24 趟，NoMaD 完成 14 趟）	全文核查暴露三项限制：（1）800 ms（1.25 Hz）周期无法支撑 50–100 Hz 敏捷防滑与母线功率抑制；（2）部署期零在线学习（真机前需预采 <1 h 实车数据离线微调 Gazebo 模型）；（3）依赖目标图像（Goal Image）输入
34. Verti-WM
Pan, Xu, & Xiao, Sep 2026
arXiv:2609.23118	物理辅助外感受世界模型：在想象推演每一步预测位姿处查询局部高程与语义地形块，供策略在学习模拟器内训练	局部高程与语义地图 + 底盘位姿；采集激励频率较低（转向/车速 0.1–0.5 Hz）	作为离线/想象策略训练模拟器使用，部署期运行静态 RL 策略	越野地形仿真与轮式平台测试（预测误差较数据驱动基线降 34.6%）	正文 Future Work 指出：在线地图更新与不确定度感知规划仍留待未来工作；聚焦低速起伏地形爬越，无高速侧滑或混合储能功率包络约束
35. PIA
Remonda, Hansen, & Wang, Oct 2026
arXiv:2610.26757	基于 TD-MPC2，利用异构粗糙仿真先验（36M Assetto Corsa + 3M ODE 样本）预训练，通过上下文混合重放与认知不确定度正则化潜规划适应目标域	车辆运动学/动力学低维状态估计（不含复杂车载相机/激光感知）	跨阶段混合缓冲区更新 + 车载实时潜空间规划	仿真 + 全尺寸赛车 4 个渐进阶段（s1–s4）实车赛道适应	Sec. VIII Limitations 指明三项限制：（1）需累计 s1–s4 约 44–45 min 真实赛道数据渐进迭代，早期曾因控制震荡被安全叫停；（2）未融合复杂车载视觉/激光感知；（3）适应期间缺乏闭环安全包络保证
36. TERRA
Levy et al., CoRL 2026
arXiv:2610.38657	冻结仿真预训练 Transformer 注意力层，仅在 MLP 层插入 LoRA \phi，用任务奖励梯度加权预测损失 \|\nabla_{o_{t+1}} R_{\text{task}} \odot (\hat{o}_{t+1}-o_{t+1})\|_2^2 + \|\Delta W_\phi\| 在线更新，并训练损失预测器引导探索	本体姿态 + 轮端 4 个六维力/力矩传感器 + 高程图；控制频率仅 2 Hz	2 Hz 慢速蠕行下运行 MPPI 与单批次 LoRA 更新	75 kg ERNEST 火星车在松软模拟沙坡经 3–5 次真机试验恢复主动悬架协调攀爬	Sec. 6 Limitations 揭示三项瓶颈：（1）假设真实任务奖励对观测的梯度 \nabla_{o_{t+1}} R_{\text{task}} 在部署期机载可直接计算且可微；（2）依赖固定损失分箱阈值；（3）单组 LoRA 权重配合各向同性 L2 正则在循环切换地形时易覆盖历史工况
*37. ISP-Dyn*
Kim, Nam, & Kwon, Nov 2026
arXiv:2611.27932	共享一步预测误差目标下，递归交替执行物理参数非线性最小二乘辨识（Ipopt NLS）与非参数残差学习（M 诱导点 Sparse GP），仅当目标函数单调不增时接受更新	平面单轨状态（纵向/侧向速度 v_x, v_y 与横摆角速度 r）	圈间离线批处理优化（跑完赛道后执行 R=6 轮 Ipopt + Sparse GP 交替优化）	数值仿真 + 3 kg 1/10 阿克曼缩微赛车赛道采集更新硬件实验（硬件一步误差降 54.0% 与 59.4%）	属于圈间批优化而非流式在线测试时适应（Streaming TTA），无法应对同回合中途突发结冰或单轮故障；且仅针对 3 kg 阿克曼单轨模型，无 4WID-4WIS 8 电机冗余分配与防遗忘记忆库

2.3 第三象限：防遗忘持续测试时适应（CTTA）、世界模型在线修正与多传感器时空编码（26项 / 28篇）

编号与文献标识	核心方程与模型机制	传感器假设与控制频率	单步计算耗时与硬件	实验设置真相（仿真/真机）	正文 Limitations 与面向方向A的真实死穴
38. EATA
Niu et al., ICML 2022
arXiv:2204.02610	低熵可靠与非冗余样本筛选 + 基于 Fisher 信息矩阵（FIM）的权重重要性二次正则，缓解源域遗忘	独立同分布（i.i.d.）图像流，仅更新 BN 仿射参数	筛选样本后减少反向传播次数，轻量级	CIFAR-10-C / ImageNet-C/R 图像分类腐败基准	依赖分类预测熵筛选（连续动力学回归无离散类别熵）；且 Anand et al. (2026) 指出 FIM/EWC 仅保护过去敏感参数，不支持多工况原型的挂起与快速重召回
39. CoTTA
Wang et al., CVPR 2022	EMA 教师模型 + 多数据增强平均伪标签抑制误差累积 + 每步随机将小部分神经元恢复为源预训练权重	连续变化非平稳图像流（假设批内样本独立采样）	更新全网络所有参数且大域偏移时需多次增强前向传播，计算开销较高	4 项图像分类与 1 项语义分割持续域适应基准	随机神经元权重重置会周期性干扰刚拟合的精细动力学残差；在强时间相关的单车连续控制流下标准 BN 统计量严重偏移
40. SAR
Niu et al., ICLR 2023 Oral
arXiv:2302.12400	揭示小批量与相关流下 BN 失效机理，改用 GN/LN + 可靠样本过滤 E(x;\Theta)<E_0 + 锐度感知熵最小化（SAM 对偶范数扰动 \hat{\epsilon}(\Theta)）	混合域偏移、小批量（batch=1）或类别不平衡图像流	SAM 每次更新需两次前向-反向梯度计算 	ImageNet-C 动态野生分类基准 	仅验证了分类熵最小化代理损失（OpenReview 审稿明确指出未覆盖其他代理损失）；无多工况显式记忆槽，循环切换回旧域时仍需重新梯度迭代
41. RoTTA
Yuan et al., CVPR 2023
arXiv:2303.13899	实用测试时适应（PTTA：时变分布 + 时间相关采样）：鲁棒批归一化（RBN）+ 兼顾时效性与不确定度的类别平衡记忆库（CSTU）	时间高度相关的连续无标签分类流	仅更新归一化层仿射参数，计算高效	CIFAR-10/100-C 与 DomainNet 相关流基准	CSTU 记忆库严格按离散伪标签类别 \hat{y} \in \{1,\dots,C\} 均分槽位——在摩擦系数、转向零偏与功率损耗连续叠加的物理回归空间中不存在预设离散类别标签
42. FC-STGNN
Wang, Xu et al., AAAI 2024
arXiv:2309.05305	将 N 传感器序列切分为固定大小时间块，点积相似度乘以时间距离衰减矩阵 e_{tr,ij} \cdot c_{tr,ij} 构建跨传感器异时（DEDT）全连接时空图 + 滑动池化 GNN	离线同步多变量时间序列（MTS）样本 X \in \mathbb{R}^{N \times L}	全连接时空图边数为 (N \cdot \hat{L})^2，复杂度随通道与时间块数呈二次方增长	多变量时间序列故障诊断与分类预测数据集	导师团队在后续 GAP-[span_406](start_span)[span_406](end_span)STGNN 中指出其核心局限：固定尺寸分块会截断跨尺度的局部瞬态模式（如毫秒级电流尖峰与较慢的横摆漂移）
43. EverAdapt
Edward, Ragab, Wu, Xu et al., MSSP 2025
arXiv:2407.17117	持续批归一化（CBN，用源域固定 EMA 均值方差标准化所有目标域） + 类别条件分布对齐（CCA）+ 历史目标域伪标签重放 + 条件熵最小化	工业机械多工况传感器流（顺序目标域 \mathcal{D}_{T_1}\dots\mathcal{D}_{T_K}）	域级批处理多轮优化，非毫秒级控制环内嵌	真实工业机械故障诊断多工况连续迁移数据集	反向审计识别出三项接口差异：（1）Alg. 1 每步需同步输入源域有标签样本批次 \mathcal{D}_S 计算源分类损失与 CCA；（2）依赖离散故障类别概率计算条件熵；（3）面向分阶段域输入而非无标签连续控制流
44. ACCUP
Gong, Ragab, Wu et al., KDD 2025
arXiv:2501.01472	幅值扭曲（Magnitude Warping）数据增强集成 + 每类筛选 Top-K 低熵支持样本构建不确定度感知原型 + 多视图监督对比聚类（SupCon）	多通道传感器时间序列分类流（EEG/FD/HAR）	仅更新 BN 与少量卷积层，支持在线批适应 	3 个真实世界时间序列分类数据集	幅值扭曲增强会破坏物理动力学与功率守恒的量纲一致性（拉伸电流信号幅值会非线性扭曲铜损 I^2 R 与牵引力平衡关系）；同样依赖离散类别原型划分
45. ReservoirTTA
NeurIPS 2025	证明引理 1：单模型在线 SGD 更新参数方差随步数线性增长 \text{Var}[\theta_t] \propto \eta^2 t，终将越过稳定半径 \beta；提出基于深度风格特征在线聚类的多专有模型池检测并复用历史域模型	循环回归/突发重现图像流（CSC D_1\to D_2\to D_3\looparrowright D_1、CDC、CCC）	需克隆并维护多个域专有模型参数及风格池互信息优化	长时程循环视觉腐败分类基准	理论引理切中要害，但其域聚类依赖视觉卷积特征的风格统计量（Style Vector），无法辨识不可见的执行器扭矩衰减或摩擦跳变；克隆完整大模型亦增加机载内存负担
46. GAP-STGNN
Wang, Wu, Xu et al., IEEE TPAMI Oct 2026	高斯自适应感受野分块（GAP）+ 可学习硬阈值截断（配合直通估计器 STE 保留原始信号幅值）+ 自适应软衰减冗余块 + 时间衰减全连接图与滑动池化 GNN	多传感器多变量时间序列（MTS），捕捉跨传感器异时相关性（DEDT）	22 通道×10 块全连接图含 48,400 条边（单次 9.80 MFLOPs）；若置于 512×15 推演内循环则高达 75.26 GFLOPs	多个多变量时间序列分类与预测基准	（1）不可直接放入 MPPI 多步推演内循环，否则算力超出 <5 ms 预算两个数量级；（2）STE 硬阈值二值化在 100 Hz 在线梯度更新中易引入伪梯度抖动；（3）全连接图未利用底盘 4 轮模块的已知物理几何拓扑
47. Observer Effect in WMs
Internò et al., Feb 2026
arXiv:2602.12218	推导自监督误差 \epsilon 与泛函曲率 K_\Phi 对物理量线性可解码性的理论界，提出非侵入式冻结线性物理探针（PhyIP）	流体辐射湍流与轨道力学连续状态序列	离线物理表征探测与符号回归验证	能量守恒（E \approx 1.5 P）与引力定律恢复实验	核心机理警示：对预训练世界模型主干做微调（侵入式适应）会使深层表征 CKA 跌至 <0.2、物理结构相关性坍塌至 \rho \approx 0.05，微调过程会擦除动态状态变量与内化物理守恒律；明确呼吁子空间约束的非侵入式适应
48. AdaWorldPolicy
Yuan, Qiao, & Xu, Feb 2026
arXiv:2602.20057	2B 参数视频世界模型（Cosmos-Predict2）+ 两个 0.4B DiT（动作与力预测），在线以 VAE 潜空间预测误差 \mathcal{L}_{\text{AdaOL}}=\|E(o_{t+1})-E(\hat{o}_{t+1})\|_2 自监督微调	多视角 RGB 相机 + 六维力/力矩传感器	总计 2.8B 参数，在线微调依赖单张 48 GB 显存的 NVIDIA RTX 5880 工作站 GPU	仿真基准 + 4 项桌面机械臂光照/物体替换真机任务（成功率 76.3%）	2.8B 扩散模型在机载边缘端无法实现 <5 ms 控制；单模型持续梯度微调无循环工况防遗忘记忆机制
49. SLowRL
Daneshmand et al., Mar 2026
arXiv:2603.17092	冻结仿真预训练主策略，在全连接层并联 Rank-1 LoRA，外挂状态监测安全滤波器在危险时硬切换至保守恢复策略 \pi_r	四足机器人本体传感器，底层高频关节跟踪	前向推理极快（Rank-1 降低高频动作抖动率达 88.9%），但在线 PPO 采集训练周期较长	四足机器人小跑与跳跃 Sim-to-Sim 及 Sim-to-Real 真机微调	真机 PPO 在线微调仍需 数十至 60 分钟级交互（而非 2–5 s）；单一 Rank-1 适配器无多工况记忆库；触发保守恢复策略会中断敏捷轨迹跟踪
50. AdaJEPA
Wang, Bounou, LeCun, & Ren, Jun 2026
arXiv:2606.32026	闭环 MPC “规划-执行-适应-重规划”：每步在最近 N 条已执行转移缓冲 \mathcal{B} 上对一步潜预测误差做梯度更新，每个任务回合结束后重置回预训练权重并清空缓冲	高维图像 o_t 经 ResNet 编码 + Transformer 预测器	仅更新局部块（每步 1 次梯度），配合 CEM/梯度规划	Push-T、PushObj、Medium/Diverse Maze 仿真目标到达基准	后续多篇文献实证暴露其三项缺陷：（1）回合末强制重置参数，跨回合零记忆保留；（2）仅拟合已执行转移会劣化未执行候选轨迹预测（MeTAPlan）；（3）在动作衰减/旋转动力学偏移下失灵（PAIRS 实测 8 任务平均 42.3%，略低于冻结模型 42.6%）
51. Continual-RL on RoboRacer
Siegert et al., ICRA 2026
arXiv:2607.24320	将持续反向传播（CBP，重置死神经元维持可塑性）引入 SAC，顺序在不同赛道与地板组合上持续强化学习	1/10 F1TENTH 车载 2D LiDAR（Hokuyo）+ VESC 电调里程计	车载 Jetson Orin 实时推理与在线持续 RL 训练	仿真 + 1/10 RoboRacer 真机跨赛道-地板组合实验	在未见赛道-地板组合上仍需 *10–15 min 真机微调*才能稳定超越传统 MAP 控制器（清空重放缓冲会导致性能急剧跌落）；无世界模型前瞻与能量缓冲约束
52. Replay Retention in MBRL
Yang, Thompson, & Konidaris, Sep 2026
arXiv:2609.18167	量化动力学突变幅度与年龄-过时性（Age-Staleness AUC）对世界模型重放缓冲保留策略均方误差的影响	连续控制本体状态流（Walker 等运动控制基准）	跨万帧窗口的回溯执行器响应分析	永久执行器增益衰减 vs 周期性重现增益衰减对照仿真实验	关键定量结论：近期滑动窗口（Recency）在永久大幅偏移下提升回报 +146±38，但在周期性重现工况下年龄-过时性 AUC 跌至 0.54，回报反比被动全保留低 -191±17；说明简单滑动窗口必在循环工况受损，需构建工况索引记忆机制
53. Sandwich-Residuals
Soni et al., Sep 2026
arXiv:2609.21740	完全冻结预训练编码器与预测器，在预测器输入侧（含本体条件化动作残差）与输出侧包裹零初始化轻量残差模块（仅占 AdaJEPA 更新参数的 1.0%–2.7%）	图像 + 本体特征（每 5 个仿真步观测 1 帧图像，上下文 K=3）	参数极少（线性/微型 MLP），在线自监督一步预测误差更新	AdaJEPA 21 项主条件 + 7 项复合偏移仿真基准 + DINO-WM 仿真机械臂	每回合开始时残差初始化为零以回退至冻结模型，不具备 A → B → C →[span_519](start_span)[span_519](end_span) A 循环跨阶段持续记忆与瞬时召回能力；且在抽象潜向量进出口修正，未嵌入电机功率与运动学物理结构
54. Stratified Retention for WMs
Anand, Duraiswami, & Manocha, NeurIPS 2026 Wkshp
arXiv:2610.03713	区分世界模型的灾难性遗忘（丢失仍为真的规律）与知识过时（Obsolescence，保留已失效的环境事实）；提出按不变性时间尺度 \tau 分层保留（\tau=\infty 物理定律永不退化，周期规律挂起复用，瞬态立即修订）	概念与评测协议论文，提出“差异化保留（Differential Retention）”双指标：不变量回归探针 + 修正延迟 	无具体机器人控制器实现	理论立场与评估框架（Position/Protocol Paper）	Sec. 5 末尾指出：“学习到的世界模型中物理不变量是否局部化尚属未知，若与瞬态知识纠缠则需专门的架构级支撑”——方向 A 的半参数骨架+分层残差恰好为其提供了高频机器人控制架构落地
55. TEMPO
Alfarra et al., NeurIPS 2026
arXiv:2610.20318	无奖励机载策略 TTA：以冻结的预训练分布式 Critic 作部署期性能代理，最大化价值期望并叠加 Critic 分布熵正则 \mathcal{L}_{\text{TEMPO}} = -\frac{1}{B}\sum [Q_{\psi_0}(o_i,a_i) + \lambda \mathcal{H}(Z_{\psi_0})] + 低价值难样本优先回放	四足/人形本体观测流，在机载边缘芯片（Snapdragon / Unitree Go2 板载算力）闭环运行	仅更新轻量 Actor，符合机载实时内存与延迟预算	MuJoCo Playground（Go1/Go2/G1 四类偏移）+ Unitree Go2 小腿加配重真机机载适应	前提脆弱性：依赖冻结的源域 Critic Q_{\psi_0}(o,a) 在动力学突变后仍能提供可靠的价值梯度方向；当功率上限缩水、电容见底或单轮降额改变可达集边界时，冻结源域 Critic 易将策略推向断电或失稳动作
56. OpTTA
Mete, Kalathil, & Kumar, CoRL 2026 Wkshp
arXiv:2610.35636	受乐观最大似然估计（RBMLE）启发，在一步预测损失上叠加候选想象轨迹的目标到达乐观损失：\mathcal{L}_{\text{OpTTA}}(\mathcal{B}, \mathcal{P}_\theta) = \mathcal{L}_{\text{pred}}(\mathcal{B}) + \alpha_k \mathcal{L}_{\text{plan}}(\mathcal{P}_\theta)	视觉目标图像 o_g + 潜空间世界模型（LeWM）+ CEM/梯度规划	每步重规划需计算候选动作推演对预测器参数 \theta 的梯度；任务结束后重置权重	PushT、Reacher、TwoRoom 视觉腐败与环境偏移仿真（TwoRoom 上略低于冻结模型）	在安全与能量受限系统中存在机理风险：驱使世界模型参数向“让想象轨迹更容易低代价到达目标”的乐观方向偏移，会诱使模型*低估轮胎侧滑阻力与低估超级电容功率消耗*，在真机上加剧过冲与母线欠压掉电风险
57. LoH (Library of Hands)
Nov 2026
arXiv:2611.12678	完全冻结世界模型 f，每 5 步对观测变化反向求逆 f 推断实际生效动作，拟合连续线性动作映射与延迟，并以 95% 分位惊喜阈值 \theta 从手部映射库中召回历史执行器或新增条目	2D 平面动作 + 图像观测（LeWM / DINO-WM / JEPA-WM），每 5 步为一个动作块	无需训练神经网络，仅对 2D 动作块做反向动作求逆与线性映射匹配	PushT、Reacher、2-Room 及 RoboCasa 执行器偏转（90° 偏转下冻结仅 7.8%；全排程冻结 28.6% 升至 LoH 62.3%，回归工况高 +33.9 pp）	Sec. 6 Limitations 自承三项边界：（1）“Changes of the world”——假设外部世界动力学 f 保持正确不变，仅动作线性映射改变，面对非线性摩擦饱和与电容非线性压降时求逆不再适用；（2）首块 5 步处于盲窗期；（3）主要在 2D 动作空间验证
58. Few-Shot Dual-Site Residual WMs
Suliga, ..., Burgard, & Lioutikov, Nov 2026
arXiv:2611.13592	冻结多视角 JEPA 世界模型，同时在预测器每个内部块之后（25.6M 参数）与预测器输出端（3.7M MLP）注入残差适配器，用自监督预测误差微调	多视角图像编码缓存至重放缓冲，子采样频率仅 4 Hz	可训练适配器参数达 29.2M（占预测器 4.53%），4 Hz 慢速更新 + CEM	机械臂桌面推物 2 类动力学偏移少样本适应实验	Sec. 5 Limitations 原话指出：“每种动力学设置仅学习单一修正，损失通用动力学性能，且在仿真与真机之间迁移较差”；29.2M 可调参数无法满足 100 Hz 边缘毫秒级更新
59. PEA
Liu et al., Nov 2026
arXiv:2611.28308	任务执行前主动发送 30 步单轴逐一探测指令，闭式辨识单轴增益 g_i、延迟 \delta 与常值漂移 \beta_i（\Delta x_{t,i} \approx k_i g_i a_{t-\delta,i} + \beta_i）并做逆补偿，配合可拆卸 LoRA 修正视觉偏移	6 轴机械臂末端/关节位移反馈 + 相机视觉（针对 Cosmos-Policy 等 VLA/WAM）	闭式辨识本身快速，但每回合开始前须消耗 30 个控制步执行单轴分离探测动作	LIBERO 仿真基准测试控制器失调、延迟与负载偏移（成功率从 61.0% 恢复至 89.7%）	Sec. 4.1 & 5.6 明确指出：跨轴耦合与时变载荷超出该线性单轴模型范围，且无法处理同回合行驶中途突发的变化；高速舵轮底盘不可能在入弯打滑瞬间停机做 30 步单轴标定
60. ReKAP
Qin et al., Dec 2026
arXiv:2612.00711	在冻结循环世界模型（RWM / DreamerV3）上外接因果误差反馈修正器，采用固定多项式/仿射/Koopman 字典并通过带遗忘因子 \lambda_{\text{block}}（记忆尺度 3–100 s）的分块递推最小二乘（RLS）每 24 步在线更新线性读出层	四足 45 维本体状态（50 Hz）或单机械臂变负载状态（0.1/0.2 s 重规划）	正文原话：“规划期间仿真暂停（Simulation pauses during planning），因此未评估计算延迟”	ANYmal / Go1 湿滑地面（\mu=0.3, 0.5）想象策略适应仿真 + 机械臂 1.5–3 kg 负载碰撞仿真；无真机实验	正文 Lim[span_607](start_span)[span_607](end_span)itations 坦承四项不足：（1）真机验证留待未来，且规划时暂停仿真未测延迟；（2）切换与修正均不保证安全性或精度（Go1 上初始策略反而摔倒更少）；（3）源域固定字典未在线适应；（4）RLS 标量指数遗忘会冲刷旧摩擦工况参数
61. ShiftWM-Bench
Ye & Wang, Dec 2026
arXiv:2612.01237（ICLR 2027 撤稿记录）	针对同回合隐式动力学突变（动作缩放、PushT 摩擦、Cube 动作旋转、TwoRoom 指令延迟），不改世界模型权重，从近期预测残差推断响应假设潜信念并引导候选搜索	2D/桌面视觉潜空间世界模型（LeWM）观测流	潜空间信念恢复 + 响应条件化采样搜索	4 个仿真任务同回合中途突变基准（冻结模型从 80%+ 跌至 47.7%，完整栈恢复至 72.7%）	如 LoH Table 1 对比所示：该方法将动力学变化归入少数固定粗糙类别（Coarse Shift Classifier），难以表达连续混合的不对称摩擦、任意角度舵轮零偏与连续电容压降；且指令延迟收益依赖特定轨迹与移交协议
62. MeTAPlan
Inoue et al., Dec 2026
arXiv:2612.03543	揭示已执行转移梯度更新会劣化候选动作序列预测；在元训练期利用仿真器分叉（Simulator Branching）生成反事实未来真值，按参数组元学习测试时梯度缩放因子	视觉潜世界模型（AdaJEPA 基底）观测与动作序列	测试时由轻量缩放模型预测各参数组更新步长，配合 CEM 规划	未见物体形状、视觉偏移与未见迷宫布局仿真（较基线 TTA 提升 +1.1、+3.0、+5.6 个百分点）	（1）依赖元训练期可任意分叉重置的特权仿真器与预设偏移分布；（2）提升幅度温和（+1.1–5.6 pp），无跨工况防遗忘记忆库；（3）无开源代码、无实时延迟验证与真机部署
63. PAIRS / Diagnosis / CALI
Dec 2026 因果与诊断三联组（3 篇）：
2612.06903  / 2612.07580 / 2612.07779	PAIRS 用同上下文配对反事实执行结果适配动作头 ；2612.07580 用五步外部探针分离编码器与预测器故障；CALI 用潜变化动作解码 \Delta z 剥离外源运动干扰	均基于 LeWM 风格 2D 视觉潜空间世界模型（PushT / TwoRoom / OGBench-Cube 等）	均运行于纯仿真环境 CEM 规划器	外源精灵干扰使 LeWM 从 92.0% 跌至 16.9%；质心偏移未被一步误差探针检出，且仅微调编码器会虚假吸收约一半动力学退化	PAIRS 需从同一决策上下文执行多条替代动作获取配对结果（单次实时高速行驶无法回退重来）；CALI 仅测无遮挡合成干扰且无真机验证；2612.07580 印证单靠整体预测误差无法定位故障源（“Detection is free, diagnosis is not”），佐证了物理分解型残差的必要性

2.4 第四象限：过驱动4WID-4WIS容错控制、功率/超级电容能量缓冲与安全约束MPPI（14项 / 17篇）

编号与文献标识	核心方程与模型机制	传感器假设与控制频率	单步计算耗时与硬件	实验设置真相（仿真/真机）	正文 Limitations 与面向方向A的真实死穴
64. Shield-MPPI
Yin, Dawson, Fan, & Tsiotras, IEEE RA-L 2023
arXiv:2302.11719	将离散时间控制障碍函数（DCBF）违规惩罚 C_{\text{cbf}} = C\max\{-h(x_k)+\alpha h(x_{k-1}),0\} 注入 MPPI 轨迹代价，并对输出序列做局部梯度修复	赛道全状态位姿与速度反馈（AutoRally 阿克曼越野赛车平台）	GPU 并行采样（标准仿真对比采样 10^4 条轨迹；真机可降至 0.2%–0.5% 样本量实时运行）	AutoRally 仿真与高速赛道真机实验（速度提升 10.78% 且降低碰撞）	两项局限：（1）后续 NS-VIMPC (RSS 2025) 指出，在 MPPI 软代价中加 DCBF 不能保证高斯近似分布 q(u) 在违规集上密度为零，高速随机扰动下仍可能越界；（2）局部梯度修复依赖固定名义模型 f(x,v)，当功率模型存在 1.3× 失配时修复盾失准
65. Zhang et al. (IEEE TVT 2023)
4WID 极限协同控制	平方根容积卡尔曼滤波（SRCKF）在线修正轮胎侧偏刚度自适应 MPC + 归一化稳定指数协调滑模附加横摆力矩 + 附着潜力扭矩分配	车载 IMU、轮速、前轮转角与侧向力滤波估计	HIL 硬件在环实时求解（同类分层协同控制耗时约 5–15 ms）	CarSim-Simulink 联合仿真 + 硬件在环（HIL）与实车工况测试	针对前轮转向 + 四轮独立驱动（AFS + 4WID）乘用车架构，不存在四轮独立 360° 全向舵轮（4WIS）“边平移边小陀螺”高频转向功耗与近奇异摆速耦合，亦无总母线功率上限约束
66. Lu et al. (IEEE TVT 2023/2024)
4WID 随机 MPC 容错控制	考虑模型参数不确定性的随机模型预测控制（SMPC），针对单轮或双轮轮毂电机失效重构四轮扭矩分配以维持横摆稳定	车辆 7-DoF 状态估计 + 电机故障状态输入	机会约束确定性转化以支撑车载控制器实时求解	CarSim 仿真与分布式电驱实验平台单轮/双轮失效验证	依赖故障辨识因子或预设参数不确定度分布，缺乏针对未知非线性复合失配（如单轮降额 + 左右不对称摩擦 + 转向编码器零偏）的自监督潜残差学习与循环工况原型记忆能力
67. 4WIS4WID-LSTM-MPC
Lim et al., Dec 2023
arXiv:2312.07826	离线训练 LSTM 网络估计四轮轮胎力，输入直接横摆力矩控制（DYC）与路径跟踪 MPC	车辆运动状态与四轮转角/轮速序列	车辆动力学仿真器离线/准实时运行	纯车辆动力学软件仿真，无真机实验	离线训练的静态 LSTM 轮胎力估计器在遭遇训练未见的电机限流或转向零偏时易产生系统偏差；仅针对公路常规转向，无全向平移自旋耦合与超级电容功率包络
68. Dai et al. (IEEE TIM 2024)
4WID 多永磁同步电机协同诊断	跨 4 台驱动 PMSM 电流与转速特征交互的深度学习协同故障诊断网络	多电机电枢电流与转速采样	仅执行故障分类推理，不参与轨迹规划优化	工业过程与多电机驱动系统故障诊断对比测试	属于被动开环故障分类器（输出离散故障标签），未与前瞻预测动力学和超级电容能量约束闭环打通
69. NS-VIMPC (RSS 2025) & GS-MPPI (CDC 2025)（2 篇）
arXiv:2502.15006 / 2410.02154	NS-VIMPC 学习神经控制障碍盾修正变分推断 MPC；GS-MPPI 用可微软最小值 h_\rho(x)=-\frac{1}{\rho}\ln\sum e^{-\rho b_j(x)} 合成多约束 CBF 嵌入采样动力学	全状态高频观测，实时采样控制	CPU/GPU 实时并行采样推演	AutoRally 高速 15 m/s 抗扰仿真与硬件实验	Exact-Safe MPPI (2026) 证明：GS-MPPI 的软最小值平滑在双约束平局处会将认证安全集收缩 \ln 2/\rho，可能封死狭窄可行走廊（或增大 \rho 引发 34–53 次安全违规），且假设名义动力学已知
70. MS-AGV Tire-Wear MPC
Hu et al., JAI 2025
arXiv:2506.04752	在速度层引入魔术公式轮胎磨损功模型（含滑移率功 W_s、侧偏角功 W_\alpha 与转向摩擦功 W_t），以转向角速度与轮速为控制量建立 MPC	多轴舵轮 AGV 位姿、航向偏差（含 60° 偏置斜行场景）与各轮转角	采用模拟退火（Simulated Annealing）启发式搜索求解 MPC	纯 PC 端数值仿真（重型工业 AGV，车轮半径达 0.5 m），无真机实验	模拟退火随机优化耗时波动大，难以提供 <5 ms 硬实时最坏延迟保证；面向重载 AGV 降磨损，未建模高速自旋相位滞后、反电动势回充及超级电容掉电保护
71. DA-MPPI
Jun 2025	将扰动观测器（DOBC）估计的外部集总扰动注入 Girsanov 路径积分方差修正后的 MPPI 推演动力学	连续状态导数估计与名义模型残差	GPU 并行路径积分采样，毫秒级	多旋翼与地面移动机器人抗扰轨迹跟踪	将未建模动态近似为当前时刻观测到的集总加性扰动——但舵轮高速自旋的 11–49 W 转向功耗 \Delta P_t(\dot{\delta}_{t+k}) 强依赖于未来候选动作序列激发的转向摆速，常值外推在多步视界内失准
72. HESS / SC-MPVC 瞬态功率控制（2 篇）
Lin et al., CSEE JPES 2026 (2601.01170) & IJLCT 2026	建立含等效串联内阻 R_{\text{ES}} 焦耳热与压降、电压相关电容 C_{\text{SC}}(U_{\text{SC}}) 及双向 DC-DC 占空比约束的超级电容混合储能模型预测电压/功率分配控制	母线电压、超级电容端电压 U_{\text{SC}}（SOC 限制于 0.25–0.95）与电流，20 kHz 开关级功率环	底层电力电子控制器实时闭环	HIL 硬件在环与电驱动再生制动（反充电峰值电流约 23 A）仿真验证	纯底层电气母线调节器，与上层机器人运动轨迹规划解耦：当电容濒临枯竭或再生制动逼近过压时，底层只能被动限流或切除电制动，无法提前在 0.3–1.0 s 规划视界内引导底盘主动降低小陀螺自旋以平滑削峰
73. MC-MPPI & AWS Barrier-MPPI（2 篇）
Lee & Kim (2605.24813) / Zhang et al. (May 2026)	MC-MPPI 通过单次求解修正流形偏差满足非线性硬等式约束；Zhang et al. 将侧翻安全障碍代价嵌入全轮转向分布式电驱重载车 MPPI	机械臂关节/全轮转向运输车全状态反馈	MC-MPPI 单步预算达 2 ms（500 Hz）	动态避障流形约束仿真/真机验证与全轮转向重载运输仿真	MC-MPPI 面向精确已知的几何流形等式约束（不含未知耗散功率在线学习）；Zhang et al. 面向防侧翻协同重载运输，无全向高频自旋与超级电容缓冲池约束
74. DRL-Guided NMPC
Xi et al., IROS 2026
arXiv:2607.20973	上层 Frenet 坐标系 SAC 强化学习生成防御空间参考点集，经配点对齐嵌入下层笛卡尔非线性单轨动力学 NMPC（发挥 83.4% 可用轮胎力）	自车与对手车精确赛道状态估计	NMPC 平均求解耗时达 33.3 ms（标准差 13.9 ms） 	F1TENTH 物理仿真器高速对抗防超车测试	33.3 ± 13.9 ms 的非线性数值规划耗时超出方向 A <5 ms 边缘预算 6.6 倍以上；且下层 NMPC 采用固定参数单轨动力学，无在线摩擦或退化学习能力
75. Battery-Aware Agile RL
Sanchez Roncero et al., Sep 2026（投 ICRA 2027）
arXiv:2609.37316	建模高负载瞬态电池压降、飞控滤波电压 V_c 占空比补偿与混控器饱和（Desaturation），将 10 s 低通滤波电压 V_f 输入无模型前馈 PPO 策略并放宽推力上限	动捕状态 + 机载无电流传感器的单路滤波电池电压输入	微型前馈 MLP 策略机载高频实时运行	仿真 + Crazyflie Brushless 真机极限圆周跟踪与竞速（圈速提升 10.3%，跟踪误差减半）	Sec. V 指出未来工作才考虑结合运动历史在线适应与电流/功率预测 ：当前采用 10 s 慢速电压滤波的无模型冻结 PPO，而敏捷底盘 60 J 超级电容在 1.3× 功率失配算例下 1.22 s 即耗尽，10 s 慢滤波静态策略来不及做秒级能量前瞻与故障适应
76. 4WIS4WID-VIWO
Ćaran et al., Sep 2026
arXiv:2609.38462	基于 MSCKF 紧耦合视觉-惯性-轮速里程计，利用四轮 8 个冗余平面运动学约束在线标定舵轮转向零偏 \delta_{oi}、轮径与外参	相机 + IMU + 4 路驱动编码器 \omega_{di} + 4 路转向编码器 \delta_{mi}	滤波器级机载实时状态估计与参数自标定	仿真 + 4WIS4WID 移动机器人真机里程计标定实验	提供关键可观性定理但不覆盖极限动力学控制：证明了“仅靠驱动轮模型会使所有转向零偏不可观”，但推导基于理想纯滚动无滑移约束 u_i = d_i v_i；在高速边平移边自旋动态相位滞后与打滑下，纯运动学在线标定残余 >3.8° 斜向漂移，且不含电流与功率控制
77. Exact-Safe MPPI
Coker & Cui, Oct 2026
arXiv:2610.07369	用精确最小值 h_{\min}(x)=\min_j b_j(x) 的 Clarke 广义梯度替代软最小值，在 MPPI 每条采样轨迹的每一步及执行端同时求解 \delta-激活多约束 CBF-QP 安全滤波器	连续控制仿射系统全状态精确反馈	规划推演内每条候选轨迹每一步均需调用二次规划（QP）求解器	双障碍窄缝穿行与 9 约束地图 4,950 次随机种子数值仿真（零违规 vs 软最小值 34–53 次违规）	虽消除了软最小值安全集收缩，但在 K=512, H=15 共 7,680 个推演步内逐步调用通用多约束 QP 求解器难以满足 <5 ms Python/PyTorch 边缘预算；且假设障碍函数李导数精确已知（未计入功率失配不确定度收紧）

2.5 跨82篇核心文献的六大未解决死穴综合提炼

将上述四个象限的定量实测数据与作者自述 Limitations 交叉印证，可以清晰梳理出阻碍现有世界模型与自适应控制器在方向 A（高速过驱动舵轮底盘 + 功率与超级电容约束 + 局部退化循环工况）落地的六大结构性死穴。

第一重死穴是表征维度与采样推演耦合导致的“百倍实时延迟死锁”。以 NoMaD+NWM-XL（221.97 s）、DINO-WM（技术综述记录 A6000 上约 48–53 s）、LingBot-VA（4,482 ms）、LiteNWM（RTX 5090 上提速 128 倍后仍需约 1.73 s）以及 Feel-WM（Jetson AGX Orin 上仅采样 16 条轨迹仍耗时 800 ms，即 1.25 Hz）为代表的视觉潜世界模型，将绝大多数算力消耗在数百个视觉 Patch Token 的自回归演化上 。即便转向低维状态空间，叠加流先验的 TD-MPC2（37.31 ms）与非线性单轨 DRL-Guided NMPC（平均 33.3 ms）依然超出 5.0 ms 红线 6 倍以上；而矩阵中少数跑进 4.08 ms 量级的 D-res MPC，则是以放弃在线网络推理、将残差矩离线固化为二维静态查找表为代价。同时，第二重死穴体现为“检测容易诊断难”的整体潜残差物理混淆。Detection Is Free, Diagnosis Is Not（arXiv:2612.07580）通过受控干预探针揭示：单步预测误差虽能触发偏移警报，但整体潜空间微调会将外部接触变化、质心偏移与内部执行器降速混杂（仅微调编码器即可表面吸收约一半动力学退化，却破坏了规划代价排序）。在 4WID-4WIS 底盘上，不深入单轮电流-轮速-舵角的机电耦合层，模型便难以区分“单侧车轮踩冰空转”与“单轮电机限流降额”。

第三重与第四重死穴集中于在线适应动力学本身：侵入式微调的“观测者效应”叠加循环工况“过时-遗忘悖论”，以及“已执行轨迹过拟合”与“乐观规划致死”的双重陷阱。Internò et al. (2026) 证明全模型梯度微调会破坏预训练世界模型内化的线性物理守恒几何（深层 CKA <0.2）；ReservoirTTA 证明单模型在线 SGD 方差随步数线性增长终将越过稳定半径；Yang et al. (2026) 与 Anand et al. (2026) 则定量证明近期滑动窗口重放在周期重现工况下会使回报较全保留暴跌 -191±17 分，但被动保留过时数据又引发知识过时（Obsolescence）。现有世界模型 TTA（AdaJEPA、OpTTA、Sandwich-Residuals）均采取“每回合结束重置回预训练参数”的策略回避跨阶段遗忘（注：LoH 实验中，单独 90° 偏转下冻结规划器从 77.5% 跌至 7.8%，而在包含多手切换与重现的全排程下冻结平均为 28.6%，LoH 借手部记忆库恢复至 62.3%）。更严峻的是，MeTAPlan 与 PAIRS 共同揭露：仅在最近已执行转移上做一步预测梯度更新（如 AdaJEPA），在 8 项动力学偏移任务上平均成功率仅 42.3%（未能超越冻结模型的 42.6%），因为共线轨迹微调扭曲了未执行候选动作序列的反事实推演；而试图引入目标代价引导适应的 OpTTA 采用乐观主义损失 $\mathcal{L}_{\text{plan}}$，在能量与摩擦受限底盘上会诱导模型低估功率损耗与侧滑风险，加剧母线掉电风险。

第五重与第六重死穴则暴露在工程部署前提与全向舵轮机电物理耦合的断层。一方面，TERRA 依赖机载可微真实任务奖励 $\nabla_{o_{t+1}} R_{\text{task}}$ 与轮端六维力传感器在 2 Hz 下蠕行，TEMPO 依赖动力学突变后可能失准的冻结源域 Critic，PIA、Continual-RL 与 SLowRL 分别需要约 44–45 min、10–15 min 与数十至 60 min 真机交互，ISP-Dyn 依赖圈间停机跑 Ipopt + GP，PEA 要求每回合前停机执行 30 步单轴探测，均无法在无特权奖励且不中断高速行驶的前提下实现 2–5 s 在线收敛。另一方面，现有 4WID/4WIS 文献或局限于乘用车小转角转向，或基于理想纯滚动无滑移假设做里程计标定，或用慢速模拟退火优化重载 AGV 轮胎磨损，均未联合建模全向舵轮高速边平移边小陀螺自旋时的极端转向角速度摆动、相位滞后、11–49 W 未建模转向损耗以及超级电容双向充放电（欠压掉电与急刹反电动势过压）安全包络。

第三章 基于缺陷矩阵反向审计09号文档（v4）三大创新点

对照第二章归纳的六大死穴，我们基于 INFANTRY_3 硬件参数（车重 17.4 kg，模组安装半径 0.2687 m，轮半径 0.055 m，减速比 268/17，未建模转向功耗 11–49 W，功率模型失配 1.3×），构建了典型高速“平移 + 小陀螺自旋”机动算例（设定世界系平移速度 2.2 m/s、自旋角速度 7.0 rad/s、估算横摆惯量约 0.85 kg·m²、有效转向闭环相位延迟 18 ms、代表性超级电容缓冲上限 60 J 与持续功率上限 70 W）进行运动学、参数灵敏度奇异值谱与边缘 FLOPs 核算。审计表明，09 号文档 v4 草案在顶层立意上切中空白，但在具体数学接口上存在四处需要重构的机制隐患。

3.1 反向审计创新点一：全连接图推演爆炸、底盘级残差秩亏与单向电容盲区

导师团队发表于 IEEE TPAMI 2026 的 GAP-STGNN 利用高斯自适应感受野分块与跨传感器异时（DEDT）时间衰减图，能够有效刻画舵轮底盘“电枢电流超前、轮速响应滞后、IMU 横摆角速度再次滞后”的跨通道异步耦合 。然而，若沿用常规循环世界模型做法，将包含 22 个原始传感器通道、10 个时间块（共 220 个时空节点、48,400 条全连接边，单次前向约 9.80 MFLOPs）的图网络放入 512 条候选轨迹、15 步视界的 MPPI 推演内循环，单控制周期运算量将膨胀至 75.26 GFLOPs，彻底击穿 <5 ms 机载预算。同时，原版 GAP-STGNN 为防止高斯加权扭曲信号幅值，采用了硬阈值二值化配合直通估计器（STE） ，在 100 Hz 在线梯度适应中易引入非平滑梯度噪声。因此，v5 必须严格执行 Nguyen & Hong (2026) 的滤波后验与推演先验解耦原则：按底盘已知物理几何将 22 维通道聚合为 9 节点稀疏-核心拓扑图（4 驱动模组 + 4 转向模组 + 1 底盘/母线枢纽），改用无限阶可微的平滑平顶高斯核，且每控制周期仅在真实观测到达时运行 1 次（算力压缩至 0.353 MFLOPs）提取当前物理上下文 $z_t^{\text{ctx}}$，使 MPPI 内循环退化为纯向量化代数与轻量 MLP 推演。对于 09 号文档提及的 90 fps 前视视觉模块（受 Feel-WM 启发），鉴于原版 Feel-WM 在 Jetson AGX Orin 上周期长达 800 ms（1.25 Hz），v5 明确将其限定为独立异步线程的非阻塞地面 ROI 先验输入，确保主控制环仅凭 1 kHz 本体感知即可在 100 Hz 下完备闭环。

更关键的数学缺陷在于 v4 的底盘级集总残差接口存在结构性秩亏。v4 令潜网络直接输出底盘级速度/偏航残差 $\Delta \dot{x}_t \in \mathbb{R}^3$ 与母线总功率残差 $\Del[span_602](start_span)[span_602](end_span)ta P_t \in \mathbb{R}$。在线性化灵敏度奇异值分析中，面对 4 轮驱动扭矩有效率 $\gamma_{1:4}$、4 轮转向编码器零偏 $\delta_{o,1:4}$、纵/横/左右不对称摩擦系数 $(\mu_x, \mu_y, \mu_{\text{asym}})$ 与驱/转损耗倍率 $(\kappa_d, \kappa_s)$ 组成的 13 维隐式物理失配向量，即便在多组边平移边自旋激励下，仅观测底盘级整体残差的雅可比矩阵奇异值仍在第 11 至 13 模态坍塌为 0.0（秩仅为 10/13）。这一结果与 4WIS4WID-VIWO 及 Detection Is Free, Diagnosis Is Not 的结论高度一致：左前轮踩上低摩擦带（Split-$\[span_444](start_span)[span_444](end_span)mu$）与左前轮电机限流降额 40% 在底盘层均表现为相同的向右偏航力矩亏损，但在单轮机电层符号完全相反——踩冰空转时阻力矩骤降导致编码器轮速超调高于车体运动学投影轮速，控制器应当削减该轮驱动力；而电机限流降额时实测 CAN 电流与轮速同步偏低，控制器应当由其余健康轮补偿横摆力矩。当 v5 将残差下沉分解至轮组级纵横向接触/执行残差与驱-转分离功耗残差，并联合 1 kHz CAN 驱动电流、轮速与反映回正力矩的转向电流共同约束时，13 维失配灵敏度矩阵恢复 13/13 满秩（最小奇异值 0.3162，条件数改善至 506.60）。

此外，运动学核算揭示了近奇异高速甩头与双向超级电容过压盲区。在 2.2 m/s 平移叠加 7.0 rad/s 自旋算例中，模组圆周线速度（$\omega_z R_{\text{mod}} \approx 1.88\text{ m/s}$）逼近中心平移速度，顺风侧舵轮对地合速度瞬时跌至 0.32 m/s，迫使转向电机以 2,763.4°/s（48.23 rad/s）的峰值角速度急速摆动；在 18 ms 等效闭环滞后下会产生高达 49.74° 的峰值舵角相位误差（均值 7.24°），诱发横向轮胎刮擦与 11–49 W 未建模转向功耗。在 1.3× 损耗失配叠加 28 W 转向损耗时（总耗电 119 W，相对 70 W 上限净亏空 -49.0 W），60 J 电容缓冲池仅需 1.22 s 即耗尽掉电；反之，当底盘从 2.5 m/s 平移与 8.0 rad/s 自旋（总动能约 81.5 J）紧急制动且电容处于高水位时，再生制动电流倒灌存在母线过压保护风险。因此，v4 的单向理想能量积分必须升级为含内阻耗散效率与上下双边硬钳位的双向混合储能方程。

3.2 反向审计创新点二：EverAdapt分类假设断层、观测者效应与反事实退化

精读导师合作论文 EverAdapt（MSSP 2025，arXiv:2407.17117）正文 Algorithm 1 与公式 (3)、(10)、(11) 可见，其防遗忘机制由持续批归一化（CBN）、依赖各故障类别特征分布匹配的类别条件对齐（CCA）、源域有标签批次 $\mathcal{D}_S$ 同步输入以及目标特征条件熵最小化共同构成。在 INFANTRY_3 的 100 Hz 连续控制流中，既不存在离散工况类别伪标签以计算 CCA 和分类熵，也不宜在机载端持续重放庞大源域仿真集，更不能套用 ACCUP（KDD 2025）会破坏焦耳热平方物理尺度的幅值扭曲数据增强 。因此，v5 提炼保留 EverAdapt 最核心的源域固定统计量特征锚定思想，将其升级为零批大小依赖的持续物理锚定层归一化（CPN），并以连续机电失配签名索引的低秩残差参数原型库取代原始轨迹缓冲与离散 CCA。

与此同时，为化解 Internò et al. (2026) 揭示的侵入式微调擦除物理守恒律危机，并首次在高频机器人控制中实现 Anand et al. (NeurIPS 2026 Wkshp) 呼吁的按不变性时间尺度 $\tau$ 分层保留架构 ，v5 将模型参数物理隔离为三个时间尺度层：$\tau = \infty$ 层（解析运动学/能量骨架 + 预训练拓扑图编码器 + 基础残差主干）全程严格冻结；$\tau_{\t[span_354](start_span)[span_354](end_span)ext{regime}}$ 层（最多 8 个工况专有低秩残差原型，总内存 <64 KB）在检测到工况跳变时封存挂起而非覆写，重返历史地面时 1 拍热切换召回；$\tau_{\text{fast}}$ 层（当前激活的双头 Rank-4 LoRA）在 2–5 s 内快速拟合新失配。在此基础上，用名义解析骨架与能量障碍函数的已知控制代价雅可比取代 TERRA 不可得的机载特权任务奖励梯度 $\nabla R_{\text{task}}$，并引入未激励正交子空间各向异性精度先验取代 MeTAPlan 昂贵的元训练仿真分叉，防止直线共线适应数据破坏未执行急转弯候选动作的反事实推演。

3.3 反向审计创新点三：软能量惩罚分布泄漏与单标量分配缺陷

如 NS-VIMPC、Exact-Safe MPPI 与 PIA 的审计所示，仅在 MPPI 代价中加入 $\hat{E}_{\text{buf}, t+k} < E_{\text{safe}}$ 软惩罚，在工况刚突变、在线 LoRA 尚未收敛的 0.5–2.0 s 瞬态窗内，由于模型暂时低估实际功耗，高斯采样分布仍可能输出超限指令导致电容归零；反之，若仿照 Exact-Safe MPPI 在 7,680 个推演步内逐步调用通用多约束 QP 求解器，则会超出 <5 ms 边缘算力预算。v5 采用与 OpTTA 乐观微调相反的悲观功率上置信界（Pessimistic Power UCB），并将 v4 的单标量分配因子 $\eta_{\text{alloc}}$ 拆解为双自由度平移包络因子与自旋包络因子 $(\eta_{\text{trans}[span_413](start_span)[span_413](end_span)}, \eta_{\text{spin}})$，利用一维双向能量障碍不等式对包络因子的单调二次结构，在每步并行推演张量内执行零 QP 迭代的 $O(1)$ 解析闭式“保平抑旋”投影——当超级电容逼近安全下界时优先压缩耗电高达 11–49 W 的小陀螺自旋角速度，保全底盘质心平移跟踪机动性。

第四章 方向A（v5深度细化版）创新机制突破与严谨数学建模

方向 A v5 闭环系统在工程实现上严格按三个解耦的执行速率与数据流协同运作（可直接映射至 /Users/stardust/NUS/robomaster/27_sim/27_swerve_wm/ 代码目录并支撑 IROS 2027 论文 Section III 与 Section IV）：

闭环子系统与运行频率	输入接口与核心模块组成	输出接口与单周期时间/空间复杂度
流一：单次物理拓扑滤波编码
（100 Hz，每 10 ms 执行 1 次）	读取 1 kHz CAN 8 电机电流/轮速/舵角、IMU 与超级电容遥测窗口（及可选异步非阻塞前视地形 ROI 先验），经 9 节点平滑 GAP 拓扑图编码器 + CPN 锚定归一化	输出 32 维滤波物理上下文 z_t^{\text{ctx}} 与 16 维失配签名 \mathbf{e}_t^{\text{sig}}；单次前向仅 0.353 MFLOPs
流二：向量化能量投影潜空间 MPPI
（100 Hz，直接驱动 1 kHz 固件 IK）	固定当前拍 z_t^{\text{ctx}}，并行滚动 K=512,[span_683](start_span)[span_683](end_span) H=15 条轨迹穿过冻结舵轮-双向电容骨架 + 双头 Rank-4 LoRA 残差 + 闭式 Energy-DCBF 保平抑旋投影	输出包络调制旋量指令 a_t^\star 至 1 kHz 下位机分配链；推演共 119.84 MFLOPs，单周期总估算耗时 4.08 ms（<5 ms）
流三：非侵入式分层残差适应 SR-CTTA
（异步/每拍轻量旁路更新）	监测一步物理预测残差的新息卡方惊喜门控 S_t，检索 *<64 KB 低秩残差原型库*并执行激励子空间正则化单步梯度更新	重现旧工况时 1 拍（10 ms）热切换零样本召回；未知新工况 2–5 s 快速收敛且不触碰 \tau=\infty 冻结主干

4.1 问题形式化：过驱动舵轮机电状态空间与双向超级电容包络

考虑车重 $m$ 为 17.4 kg、横摆转动惯量为 $I_z$、配备 4 组全向舵轮模组 $i \in \{1,2,3,4\}$（车体系安装坐标 $\mathbf{r}_i = [r_{ix}, r_{iy}]^\top$，模组安装半径 $\|\mathbf{r}_i\|_2 = R_{\text{mod}}$ 为 0.2687 m，轮半径 $r_w$ 为 0.055 m）的 4WID-4WIS 平台。在离散规划步长 $\Delta t$ 取 0.02 s（50 Hz）或 0.01 s（100 Hz）下，定义 12 维显式物理状态向量为：


$$x_t^{\text{phys}} = \left[ v_x, \; v_y, \; \omega_z, \; \delta_1, \dots, \delta_4, \; \dot{\delta}_1, \dots, \dot{\delta}_4, \; E_{\text{buf}} \right]^\top \in \mathbb{R}^{12}$$


其中 $\boldsymbol{\xi}_t = [v_x, v_y, \omega_z]^\top$ 为车体系平面运动旋量，$\delta_i \in (-\pi, \pi]$ 与 $\dot{\delta}_i$ 分别为第 $i$ 个 GM6020 转向模组的实际舵角与转向角速度（显式纳入转向动态以捕捉高速边平移边自旋时的相位滞后与高摆速功耗），$E_{\text{buf}}(t) \in [0, E_{\max[span_422](start_span)[span_422](end_span)[span_426](start_span)[span_426](end_span)}]$ 为超级电容混合储能缓冲池瞬时可用能量。

高层规划器在时刻 $t$ 输出的 5 维包络调制控制动作为：


$$a_t = \left[ v_x^{\text{cmd}}, \; v_y^{\text{cmd}}, \; \omega_z[span_438](start_span)[span_438](end_span)^{\text{cmd}}, \; \eta_{\text{trans}}, \; \eta_{\text{spin}} \right]^\top \in \mathcal{A}$$


式中 $(v_x^{\text{cmd}}, v_y^{\text{cmd}}, \omega_z^{\text{cmd}})$ 为目标车体旋量，$(\eta_{\text{trans}}, \eta_{\text{spin}}) \in [\eta_{\min}, 1]^2$ 为解耦的平移功率包络缩放因子与小陀螺自旋包络缩放因子。送入底层 1 kHz 逆运动学与功率分配链的生效旋量指令为 $\tilde{\boldsymbol{\xi}}_t^{\text{cmd}} = [\eta_{\text{trans}} v_x^{\text{cmd}}, \; \eta_{\text{trans}} v_y^{\text{cmd}}, \; \eta_{\text{spin}} \omega_z^{\text{cmd}}]^\top$。

修正 v4 的单向理想能量积分，建立考虑等效串联内阻 $R_{\text{ES}}$ 焦耳热压降损耗、非对称再生制动回充效率与上下双边硬钳位的双向超级电容缓冲动力学：


$$E_{\text{buf}, t+1} = \Pi_{[0, E_{\max}]} \left( E_{\text{buf}, t} + \Delta t \cdot \Phi_{\text{hess}}\!\left(P_{\lim} - P_{\text{total}, t}, \; E_{\text{buf}, t}\right) \right)$$

$$\Phi_{\text{hess}}(\Delta P_{\text{net}}, E_{\text{buf}}) = \begin{cases} \dfrac{1}{\eta_{\text{dis}}(E_{\text{buf}})} \Delta P_{\text{net}}, & \text{if } \Delta P_{\text{net}} < 0 \;\; (\text{超功率放电}, \; \eta_{\text{dis}} \in (0,1]) \\[8pt] \eta_{\text{chg}}(E_{\text{buf}}) \Delta P_{\text{net}}, & \text{if } \Delta P_{\text{net}} \ge 0 \;\; (\text{富余功率或再生制动回充}) \end{cases}$$


其中 $\Pi_{[0, E_{\max}]}(\cdot)$ 为区间饱和算子，$\eta_{\text{dis}}(E_{\text{buf}})$ 随电容端电压 $U_{\text{SC}} = \sqrt{2(E_{\text{buf}} + E_0)/C_{\text{SC}}}$ 降低而单调递减，以刻画低电量区维持恒功率所需的更大放电电流及 $I_{\text{SC}}^2 R_{\text{ES}}$ 内阻损耗。当 $E_{\text{buf}, t} \le 0$ 时触发严苛母线功率削顶或欠压掉电；当高速急刹反电动势使 $P_{\text{total}, t} < 0$ 且 $E_{\text{buf}, t} \to E_{[span_53](start_span)[span_53](end_span)\max}$ 时面临母线过压保护风险。机载高频本体观测窗口 $o_{t-H_p:t}^{\text{prop}} \in \mathbb{R}^{22 \times L_p}$（1 kHz 采样，窗口长度 $L_p$ 取 64 ms）涵盖 4 路驱动轮速 $\omega_{w,1:4}$ 与电枢电流 $I_{d,1:4}$、4 路转向编码器角度 $\delta_{1:4}^{\text{enc}}$、角速度 $\dot{\delta}_{1:4}^{\text{enc}}$ 与转向电流 $I_{s,1:4}$、IMU 测量 $(a_x, a_y, \omega_z, \dot{\omega}_z)$ 以及瞬时缓冲能量与母线功率 $(E_{\text{buf}}, P_{\text{bus}}^{\text{meas}})$。

4.2 创新点一精修：单次物理拓扑编码与轮组机电分解半参数潜世界模型（PAST-PhysWM）

1. 底盘几何拓扑引导的平滑高斯自适应分块图编码器

为避免 GAP-STGNN 在推演内循环中的算力爆炸与 STE 二值化梯度噪声，我们将 22 维原始通道按物理结构聚合为 $V = 9$ 个节点：4 个驱动机电节点 $\{v_i^{\text{drv}}\}_{i=1}^4$（绑定 $[\omega_{w,i}, I_{d,i}, u_{d,i}^{\text{cmd}}]$）、4 个转向机电节点 $\{v_i^{\text{str}}\}_{i=1}^4$（绑定 $[\sin\delta_i^{\text{enc}}, \cos\delta_i^{\text{enc}}, \dot{\delta}_i^{\text{enc}}, I_{s,i}]$）以及 1 个底盘-母线中心枢纽节点 $v_0^{\text{hub}}$（绑定 $[a_x, a_y, \omega_z, \dot{\omega}_z, E_{\text{buf}}, P_{\text{bus}}^{\text{meas}}]$）。在时间窗 $[0, L_p]$ 上配置 $P = 6$ 个自适应多尺度时间块，第 $p$ 个块的中心 $\mu_p \in [0, L_p]$、尺度宽度 $\sigma_p > 0$ 与平顶半宽 $\tau_p > 0$ 为可学习连续参数，采用无限阶可微的双 Sigmoid 平顶高斯核替代硬阈值 STE 截断：


$$w_p(\tau) = \operatorname{sigmoid}\!\left(\frac{\tau - (\mu_p - \tau_p)}{\kappa_s}\right) \cdot \operatorname{sigmoid}\!\left(\frac{(\mu_p + \tau_p) - \tau}{\kappa_s}\right) \cdot \exp\!\left( -\frac{\max(0, \; |\tau - \mu_p| - \tau_p)^2}{2\sigma_p^2} \right)$$


该核函数在核心感受野 $[\mu_p - \tau_p, \mu_p + \tau_p]$ 内保持近似为 1 以无损保留电流尖峰与滑移瞬态的真实物理幅值 ，在边界处平滑可微衰减，并配合软重要性门控 $\alpha_p(o^{\text{prop}}) \in (0.05, 1]$ 衰减冗余时间块 。

在构建跨节点异时（DEDT）时空图时，引入底盘物理拓扑掩码矩阵 $\mathbf{M}_{\text{topo}} \in \{0,1\}^{9 \times 9}$（仅连接同模组驱-转耦合边 $v_i^{\text{drv}} \leftrightarrow v_i^{\text{str}}$、四轮驱动协同边 $v_i^{\text{drv}} \leftrightarrow v_j^{\text{drv}}$ 以及各模组至中心枢纽 $v_0^{\text{hub}}$ 的星型边），结合时间距离指数衰减项调制跨时刻关联权重：


$$e_{pq, nm} = \mathbf{M}_{\text{topo}}(n, m) \cdot \exp\!\left(-\gamma_{\text{dec}} |\mu_p - \mu_q|\right) \cdot \frac{\left(\mathbf{z}_{p,n} \mathbf{W}_s\right)\left(\mathbf{z}_{q,m} \mathbf{W}_s\right)^\top}{\sqrt{d_h}}$$


经滑动池化图卷积（Moving-Pooling GNN） 聚合后，编码器在每控制周期仅运行单次前向推理（0.353 MFLOPs），输出当前滤波物理上下文潜态 $z_t^{\text{ctx}} \in \mathbb{R}^{32}$（若启用异步前视相机线程，则通过非阻塞门控残差叠加地形先验 $z_t^{\text{ctx}} \leftarrow z_t^{\text{ctx}} + g_{\text{vis}} \odot \mathbf{W}_{\text{vis}} f_{\text{terrain}}(o_{t-\delta_{\text{vis}}}^{\text{vis}})$）以及专用于原型匹配的 16 维归一化机电失配签名 $\mathbf{e}_t^{\text{sig}} \in \mathbb{R}^{16}$。

2. 轮组机电分解型半参数动力学与热力学下界约束功率残差接口

在 MPPI 规划的 $k = 0, \dots, H-1$ 前向推演步内，$z_t^{[span_19](start_span)[span_19](end_span)\text{ctx}}$ 作为当前拍局部上下文常量传入，无需重复执行图编码。对每步状态 $(x_{t+k}^{\text{phys}}, a_{t+k})$，源自 27_swervesim_tool 的无参数可微名义解析骨架 $f_{\text{nom}}$ 先行解算各轮期望舵角 $\delta_{i,k}^{\text{des}} = \operatorname{atan2}(\tilde{v}_{y,k}^{\text{cmd}} + \tilde{\omega}_{z,k}^{\text{cmd}} r_{ix},[span_24](start_span)[span_24](end_span) \; \tilde{v}_{x,k}^{\text{cmd}} - \tilde{\omega}_{z,k}^{\text{cmd}} r_{iy})$、转向闭环动态响应 $(\hat{\delta}_{i,k+1}^{\text{nom}}, \hat{\dot{\delta}}_{i,k+1}^{\text{nom}})$、各轮名义纵向驱动力 $F_{\parallel, i, k}^{\text{nom}}$ 与名义 8 电机电功率 $P_{\text{nom}, k}$。

随后，冻结基础权重 $\theta_0$ 并挂载低秩适配头 $\Phi_t$ 的紧凑双头残差 MLP（输入维度 36，两层 64 维隐藏层）输出轮组分解的纵横向接触/执行力残差与驱-转功率损耗残差分布：


$$\left\{ \Delta F_{\parallel, i, k}, \; \Delta F_{\perp, i, k} \right\}_{i=1}^4 = g_{\theta_0^{\text{kin}} + \Delta W_t^{\text{kin}}}^{\text{kin}}\!\left( x_{t+k}^{\text{phys}}, \; a_{t+k}, \; z_t^{\text{ctx}} \right)$$

$$\left( \mu_{\Delta P, k}, \; \sigma_{\Delta P, k} \right) = g_{\theta_0^{\text{pwr}} + \Delta W_t^{\text{pwr}}}^{\text{pwr}}\!\left( x_{t+k}^{\text{phys}}, \; a_{t+k}, \; \left\{\hat{\dot{\delta}}_{i,k}^2\right\}_{i=1}^4, \; z_t^{\text{ctx}} \right)$$各轮在转向指向 $\hat{\delta}_{i,k}$ 下的修正纵向牵引力 $F_{\parallel, i, k} = F_{\parallel, i, k}^{\text{nom}} + \Delta F_{\parallel, i, k}$ 与相位滞后/零偏诱发的横向刮擦侧偏力 $\Delta F_{\perp, i, k}$，经已知刚体平面动力学矩阵精确映射为车体加速度：$$\begin{bmatrix} m \dot{v}_{x, k} - m v_{y, k} \omega_{z, k} \\ m \dot{v}_{y, k} + m v_{x, k} \omega_{z, k} \\ I_z \dot{\omega}_{z, k} \end{bmatrix} = \sum_{i=1}^4 \begin{bmatrix} \cos\hat{\delta}_{i,k} & -\sin\hat{\delta}_{i,k} \\ \sin\hat{\delta}_{i,k} & \cos\hat{\delta}_{i,k} \\ r_{ix}\sin\hat{\delta}_{i,k} - r_{iy}\cos\hat{\delta}_{i,k} & r_{ix}\cos\hat{\delta}_{i,k} + r_{iy}\sin\hat{\delta}_{i,k} \end{bmatrix} \begin{bmatrix} F_{\parallel, i, k} \\ \Delta F_{\perp, i, k} \end{bmatrix}$$为确保总电功率预测遵守热力学非负耗散物理下界（防止分布外外推产生虚构发电幻觉）[span_792](start_span)[span_792](end_span)[span_793](start_span)[span_793](end_span)[span_794](start_span)[span_794](end_span)，总预测电功率均值在理论机械功率 $P_{\text{mech}, k} = \sum_{i=1}^4 F_{\parallel, i, k} v_{\parallel, i, k}$ 之上施加 `Softplus` 耗散下界约束：$$\hat{P}_{\text{total}, k} = P_{\text{mech}, k} + \operatorname{softplus}\!\left( P_{\text{loss,nom}, k} + \mu_{\Delta P, k} \right) \ge P_{\text{mech}, k}$$

4.3 创新点二精修：分层时间尺度非侵入式防遗忘持续在线适应（SR-CTTA）

1. 持续物理锚定层归一化（CPN）

借鉴并改造 EverAdapt 的 CBN 统计量锚定机制 与 SAR 对小批量相关流归一化的分析 ，在 27_sim 多工况预训练阶段统计并永久冻结各物理输入组与残差隐藏层的源域均值与标准差 $(\boldsymbol{\mu}_{\text{src}}^{(l)}, \boldsymbol{\sigma[span_414](start_span)[span_414](end_span)}_{\text{src}}^{(l)})$。在机载连续流部署期，所有归一化层不再重算测试批统计量（防止匀速直行段低方差除零放大噪声或异常冲击扭曲物理量纲），统一按固定源域物理尺度标准化：


$$\operatorname{CPN}\!\left(\mathbf{h}^{(l)}\right) = \boldsymbol{\gamma}_0^{(l)} \odot \frac{\mathbf{h}^{(l)} - \boldsymbol{\mu}_{\text{src}}^{(l)}}{\sqrt{\left(\boldsymbol{\sigma}_{\text{src}}^{(l)}\right)^2 + \epsilon}} + \boldsymbol{\beta}_0^{(l)}$$


其中仿射参数 $(\boldsymbol{\gamma}_0^{(l)}, \boldsymbol{\beta}_0^{(l)})$ 随 $\tau = \infty$ 基础主干一同冻结，确保输入残差头与原型库的特征处于恒定物理坐标系。

2. 新息卡方惊喜门控与低秩残差原型库热切换路由

仅在双残差头隐藏层并联非侵入式低秩矩阵 $\Delta W_t^{\text{kin}} = B_t^{\text{kin}} A_t^{\text{kin}}$ 与 $\Delta W_t^{\text{pwr}} = B_t^{[span_416](start_span)[span_416](end_span)\text{pwr}} A_t^{\text{pwr}}$（秩 $r = 4$，单组双头参数约 1,824 个浮点数，折合内存约 7.3 KB）。系统在内存中维护容量上限 $M_{\max} = 8$（总内存 <64 KB）的工况残差原型库：
$$\mathcal{M}{\text{proto}} = \left{ \left( \mathbf{c}m, ; \Sigma_m^{-1}, ; \Phi_m, ; u_m, ; t_m^{\text{last}} \right) \right}{m=1}^{M \le M{\max}}, \quad \Phi_m = \left(\Delta W_m^{\text{kin}}, \Delta W_m^{\text{pwr}}\right)$$式中 $\mathbf{c}_m \in \mathbb{R}^{16}$ 与对角精度矩阵 $\Sigma_m^{-1}$ 为第 $m$ 种已适应物理工况在机电失配签名空间中的高斯原型质心，$u_m$ 为原型预测置信度，$t_m^{\text{last}}$ 为最近激活时间戳。在每个控制周期 $t$，计算最近 $W_s = 10$ 拍（100 ms）一步物理预测残差 $\mathbf{r}_\tau = x_\tau^{\text{phys,meas}} - \hat{x}_\tau^{\text{phys}}$ 的归一化新息平方（NIS）惊喜度：

$$S_t = \frac{1}{W_s} \sum_{\tau=t-W_s+1}^t \mathbf{r}_\tau^\top \hat{\Sigma}_r^{-1} \mathbf{r}_\tau$$


当 $S_t > \chi_{d_r, 0.99}^2$ 指示同回合突发动力学漂移时，按顺序执行以下两步非破坏性路由：

1. 封存突变前干净原型：若突变窗口前的工况已平稳收敛（$S_{t-W_s} < \chi_{d_r, 0.50}^2$），将未受突变瞬态污染的权重快照 $\Phi_{t-W_s}$ 存入当前激活原型槽 $m_{\text{act}}$，并清空局部工况滑动缓冲 $\mathcal{B}_{\text{local}}$ 以阻断跨工况过时数据混杂。

2. 1 拍零样本召回或开辟新槽：计算当前失配签名 $\mathbf{e}_t^{\text{sig}}$ 与库中各原型的马氏距离 $d_M(m) = (\mathbf{e}_t^{\text{sig}} - \mathbf{c}_m)^\top \Sigma_m^{-1} (\mathbf{e}_t^{\text{sig}} - \mathbf{c}_m)$。若最小距离 $\min_m d_M(m) < \tau_{\text{match}}$（判定为重返历史已遇工况），在 1 个控制周期（10 ms）内热切换加载对应原型 $\Phi_t \leftarrow \Phi_{m^\star}$；否则，在满槽时按 RoTTA 启发的时效性-不确定度启发分 淘汰最陈旧低置信槽位，以零初始化 $\Phi_{\text{init}} = \mathbf{0}$（平滑回退至冻结物理名义模型）开辟新槽进入快速适应。

3. 无特权奖励的控制灵敏度加权与反事实方向激励正则

在平稳适应期，从仅包含当前工况最近 128 拍无污染转移的局部缓冲 $\mathcal{B}_{\text{local}}$ 采样微批量（batch = 32），以单步梯度更新 $\Phi_t$ 以最小化自监督分解适应损失：


$$\mathcal{L}_{\text{SR-CTTA}}(\Phi_t) = \frac{1}{|\mathcal{B}_{\text{local}}|} \sum_{j \in \mathcal{B}_{\text{local}}} \left[ \left\| \mathbf{W}_{\text{ctrl}, j}^{1/2} \left( \hat{x}_{j+1}^{\text{phys}}(\Phi_t) - x_{j+1}^{\text{phys}} \right) \right\|_2^2 + \lambda_{\text{wheel}} \sum_{i=1}^4 \ell_{\text{em}, i, j}(\Phi_t^{\text{kin}}) + \lambda_{\text{pwr}} \ell_{\text{nll}}\!\left(P_{\text{bus}, j}^{\text{meas}}; \mu_{\Delta P, j}, \sigma_{\Delta P, j}\right) \right] + \mathcal{R}_{\text{cf}}(\Phi_t)$$式中利用规划器自身已知的名义轨迹与能量障碍代价 $J_{\text{nom}}(x^{\text{phys}})$ 对物理状态的解析偏导幅值构造自监督灵敏度权重矩阵 $\mathbf{W}_{\text{ctrl}, j} = \mathbf{I} + \kappa_c \operatorname{diag}\!\left( \left| \nabla_{x^{\text{phys}}} J_{\text{nom}}(\hat{x}_{j+1}^{\text{nom}}) \right| \right)$，无需任何外部环境奖励即可在电容逼近枯竭或侧滑增大时自动放大能量与横摆维度的拟合优先级（克服 `TERRA` 的特权奖励依赖）[span_797](start_span)[span_797](end_span)。同时，维护当前局部缓冲输入特征 $\boldsymbol{\psi}_j$ 的经验激励协方差 $\hat{\mathbf{C}[span_12](start_span)[span_12](end_span)}_{\text{exc}} = \frac{1}{|\mathcal{B}_{\text{local}}|} \sum_j \boldsymbol{\psi}_j \boldsymbol{\psi}_j^\top$，构造互补正交阻尼矩阵 $\boldsymbol{\Lambda}_{\perp} = (\h[span_423](start_span)[span_423](end_span)[span_427](start_span)[span_427](end_span)at{\mathbf{C}}_{\text{exc}} + \nu \mathbf{I})^{-1}$ 与反事实锚定正则：$$

\mathcal{R}{\text{cf}}(\Phi_t) = \lambda{\text{cf}} \operatorname{Tr}!\left( \left(\Delta W_t - \Delta W_{\text{anchor}}\right) \boldsymbol{\Lambda}{\perp} \left(\Delta W_t - \Delta W{\text{anchor}}\right)^\top \right)$$
该正则项仅在近期轨迹已充分激励的状态-动作方向上放开参数自由度，而在尚未被激励的正交方向（如直线行驶时的急转弯与自旋候选子空间）施加高阻尼先验锚定，从而在不依赖仿真器分叉元学习的条件下抑制反事实候选推演退化。

4.4 创新点三精修：不确定性收紧闭式能量障碍投影潜空间MPPI（EC-LatentMPPI）

1. 悲观功率上置信界与零 QP 闭式双向能量控制障碍投影

在时刻 $t$，并行采样 $K = 512$ 条长度为 $H = 15$ 的候选控制序列 $\{\mathbf{a}_{0:H-1}^{(k)}\}_{k=1}^K$。为避免瞬态适应期因低估耗电引发欠压保护（摒弃 OpTTA 式乐观偏移），构造计入预测标准差 $\sigma_{\Delta P}$ 的悲观功率消耗上置信界：


$$\hat{P}_{\text{ucb}, h}^{(k)} = P_{\text{mech}, h}^{(k)} + \operatorname{softplus}\!\left( P_{\text{loss,nom}, h}^{(k)} + \mu_{\Delta P, h}^{(k)} + \beta_{\text{ucb}} \sigma_{\Delta P, h}^{(k)} \right)$$定义超级电容安全下界离散控制障碍函数 $h_{\text{low}}(E_{\text{buf}}) = E_{\text{buf}} - E_{\text{safe}} \ge 0$ 与防过压上界障碍[span_509](start_span)[span_509](end_span)函数 $h_{\text{high}}(E_{\text{buf}}) = E_{\max} - E_{\text{margin}} - E_{\text{buf}} \ge 0$（$\alpha_e \in (0, 1]$ 为障碍衰减率）[span_798](start_span)[span_798](end_span)[span_799](start_span)[span_799](end_span)。推演第 $h$ 步满足欠压安全障碍约束的允许最大净电功率上界为：$$\hat{P}_{\text{ucb}, h}^{(k)} \le P_{\max, h}^{(k)} \triangleq P_{\lim} + \eta_{\text{dis}}\!\left(E_{\text{buf}, h}^{(k)}\right) \frac{\alpha_e}{\Delta t} \max\!\left(0, \; E_{\text{buf}, h}^{(k)} - E_{\text{safe}}\right)$$


利用舵轮电功率对包络缩放因子 $(\eta_{\text{trans}}, \eta_{\text{spin}})$ 的单调二次近似结构，当候选步出现 $\hat{P}_{\text{ucb}, h}^{(k)} > P_{\max, h}^{(k)}$ 时，无需调用数值 QP 求解器，直接在向量化推演张量内按字典序执行以下两步闭式解析投影：

1. 保平抑旋削峰：固定平移因子 $\eta_{\text{trans}, h}^{(k)}$，求解关于自旋因子 $\eta_{\text{spin}, h}^{(k)}$ 的一元二次功率上界根并截断至 $[\eta_{\text{spin,min}}, \eta_{\text{spin}, h}^{(k)}]$，优先削减高耗电小陀螺自旋。

2. 联合比例钳位：若自旋压至 $\eta_{\text{spin,min}}$ 后总功率仍超出 $P_{\max, h}^{(k)}$，则计算联合比例缩放系数 $\rho_h^{(k)} = \sqrt{P_{\max, h}^{(k)} / (\hat{P}_{\text{ucb}, h}^{(k)} + \epsilon)}$，执行 $(\tilde{\eta}_{\text{trans}, h}^{(k)}, \tilde{\eta}_{\text{spin}, h}^{(k)}) \leftarrow \rho_h^{(k)} \cdot (\eta_{\text{trans}, h}^{(k)}, \eta_{\text{spin,min}})$（同理在高电容水位急刹时对再生回充制动幅值执行对称上界钳位）。

在悲观功率上置信界覆盖真实损耗的条件下，全部 512 条候选轨迹在预测视界内均满足双向能量控制障碍不等式，避免了软惩罚近似下的采样尾部泄漏。

2. 多先验混合热启动采样与边缘 <5 ms 算力账单

借鉴 PiJEPA 与 Biased-MPPI 的混合提议采样策略，将 512 条并行轨迹配置为 436 条（85%）围绕上一周期热启动均值的高斯探索序列与 76 条（15%）确定性辅助先验序列（涵盖名义固件 IK 序列、解析自旋衰减序列与纯平移安全制动序列）。每条投影后轨迹 $\tau^{(k)}$ 的评估代价综合位置/航向跟踪误差、底盘侧滑角 $\beta_h = \operatorname{atan2}(v_{y,h}, |v_{x,h}|+v_0)$ 抑制、转向角速度平滑项与目标能量储备边际：


$$J\!\left(\tau^{(k)}\right) = \sum_{h=0}^{H-1} \gamma^h \left[ \left\| \mathbf{p}_h^{(k)} - \mathbf{p}_h^{\text{ref}} \right\|_{\mathbf{Q}_p}^2 + q_\beta \left(\beta_h^{(k)}\right)^2 + q_{\dot{\delta}} \sum_{i=1}^4 \left(\dot{\delta}_{i,h}^{(k)}\right)^2 + q_E \max\!\left(0, E_{\text{target}} - E_{\text{buf}, h+1}^{(k)}\right)^2 \right] + \phi_{\text{term}}\!\left(x_{t+H}^{\text{phys},(k)}\right)$$


按路径积分指数加权合成首步动作 $a_t^\star = \sum_{k=1}^K \omega_k \tilde{a}_0^{(k)} / \sum_{k=1}^K \omega_k$ 下发至 1 kHz 底层。按浮点运算量核算：单控制周期内，9 节点拓扑图编码器单次前向为 0.353 MFLOPs，7,680 步向量化半参数骨架 + 双头 Rank-4 LoRA 残差 + 闭式能量投影共 119.84 MFLOPs，合计仅 120.19 MFLOPs；按 Apple M5 或车载 Jetson Orin NX 等效小批量张量吞吐（约 35 GFLOPS）叠加 0.65 ms PyTorch 算子调度开销折算，理论单周期规划耗时约为 4.08 ms（满足 <5.0 ms / 100 Hz 预算，具体实测值将在 Phase 3 板载基准中锁定）。

第五章 实验体系升级：SwerveContinualBench v2、七大基线、八维消融与67天冲刺校准

5.1 SwerveContinualBench v2 基准协议与差异化保留评估指标

依托 27_sim 的 1 kHz 3D MuJoCo 刚体接触与混合储能仿真底座（RMUL/SwerveNav-v0），我们将实验基准升级为覆盖单一失配、复合突发失配与循环重现协议的 SwerveContinualBenc[span_487](start_span)[span_487](end_span)h v2（对齐 ReservoirTTA [NeurIPS 2025] 与 Anand et al. [NeurIPS 2026] 持续评估规范）。基准轨迹包含两类强耦合机动：一是高速八字平移叠加 7.0 rad/s 小陀螺自旋（Lemniscate + Spin），用于持续激发峰值 2,763.4°/s 舵轮甩头与 11–49 W 转向摆动功耗；二是60° 大偏角急折返斜行接紧急制动（Sharp Chicane + Hard Braking），用于激发载荷转移、侧偏刮擦与约 81.5 J 动能再生回充过压冲击。在 09 号文档 6 类物理失配（C0 干地高附着、C1 全局低附着、C2 左右对开路面 Split-$\mu$、C3 斜坡与偏心载荷转移、C4 单轮扭矩降额 40% + 转向零偏 12°、C5 电机损耗倍率 1.3× + 功率上限收紧） 之上，设置周期结构循环流（CSC：C0 → C1 → C4 → C0 → C2 → C1 → C0）、同回合突发复合故障流（CDC：入弯瞬间并发注入 C2 + C4 + C5）与状态触发电容枯竭流三组测试协议。

评估指标在位置跟踪均方根误差（Tracking RMSE）与峰值质心侧滑角（Peak Sideslip $\beta_{\max}$）基础上，整合四项机理诊断指标：统计 $E_{\text{buf}} \to 0$ 欠压削顶次数与急刹过压违规时长的母线掉电次数与过压违规率；衡量重返历史工况精度的反向迁移率（BWT）与突变恢复时间 $\tau_{\text{rec}}$；采纳 Anand et al. (2026) 协议在每轮适应后测试固定自由滑行/能量守恒探针的不变量回归探针误差（Invariant Regression Probe Error） ；以及采纳 MeTAPlan 协议在直线适应后评估正交急转弯候选动作 15 步预测精度的反事实候选推演误差（Counterfactual Rollout Error） 。

5.2 基线阵容扩充建议：七大对标基线矩阵

在复用同一套 SwerveContinualBench v2 评估外环的前提下，建议将 09 号文档原有的 4 个基线（B1–B4）扩展为正面覆盖 2025–2026 最新世界模型 TTA 与递推自适应控制的 7 大对标基线：

基线代号与名称	对标代表文献与核心机制	在实验矩阵中承担的科学对照使命
B1: Nominal Firmware Ctrl	实车下位机固件 Python 移植（级联 PID + 标准逆运动学 + 等比例功率缩放）	建立未建模 11–49 W 转向功耗与相位滞后下的斜向漂移（>3.8°）与掉电基准
B2: Analytical Envelope Ctrl	27_swervesim_tool 解析功率平衡包络 + 自旋优先削减（无在线学习）	验证纯解析模型在遭遇 1.3× 功率失配、Split-\mu 或单轮 40% 降额时因模型失配产生的掉电与侧滑
B3: Frozen Sim-Prior Latent WM	对标 TD-MPC2 (ICLR 2024) / RWM-U (ETH 2025)：域随机化预训练冻结潜世界模型 + 不确定度惩罚 MPPI	复现 ShiftWM-Bench 同回合突变性能退化现象 ，检验单靠离线域随机化的泛化边界
B4: Naive Online LoRA / AdaJEPA-TTA	对标 AdaJEPA (2026)：无原型库、无反事实正则的近期窗口一步预测误差在线微调	定量检验 A → B → C → A 循环切换时的灾难性遗忘（BWT 退化） 及直线适应后的反事实转向发散
B5: OpTTA-Style Optimistic WM（新增）	对标 OpTTA (CoRL 2026 Wkshp, arXiv:2610.35636)：一步预测损失叠加乐观目标规划损失 \mathcal{L}_{\text{pred}} + \alpha_k \mathcal{L}_{\text{plan}}	直接对比乐观适应与悲观 Energy-DCBF：检验乐观微调是否因低估功耗而在高负载机动中诱发高频母线掉电
B6: RLS / Koopman Forgetting Adapter（新增）	对标 Neural-Fly (Sci. Robot. 2022) / ReKAP (Dec 2026, arXiv:2612.00711)：冻结主干 + 指数遗忘因子 \lambda_{\text{block}} 递推最小二乘线性读出修正	对比线性读出与双头低秩非线性残差对高速转向刮擦损耗的拟合能力，以及指数遗忘对重现工况记忆的冲刷效应
B7: Action-Only Sandwich / LoH（新增）	对标 Sandwich-Residuals (2609.21740) / LoH (2611.12678)：冻结内部物理预测，仅在外部动作指令端做仿射/残差缩放	验证仅缩放高层旋量指令无法在内部 4 轮间差异化重分配扭矩，在单轮降额与 Split-\mu 下劣于轮组机电分解残差

5.3 八维正交组件消融实验矩阵

为确保 v5 每一项数学设计均具备独立实证支撑，设计以下单变量控制消融序列：

1. 去除轮组机电分解（退化回 v4 底盘级集总残差）：在 C2 (Split-μ) 与 C4 (单轮降额) 下检验 10/13 秩亏引发的扭矩错配与侧滑角变化。

2. 替换 9 节点拓扑平滑 GAP 编码器（对比普通 MLP 拼接、固定窗口 1D-CNN 与 220 节点全连接 STE-GAP）：评测跨通道异步相位预测精度与单周期推理耗时差异。

3. 去除 CPN 持续物理锚定归一化（替换为在线更新统计量的 BatchNorm 或无锚定 LayerNorm）：验证长直道强相关测试流下的统计量漂移现象。

4. 解冻主干侵入式微调（Invasive Backbone FT）：利用不变量回归探针定量检验 Observer Effect 物理守恒结构退化程度。

5. 记忆策略对比（无记忆 vs FIFO 队列 vs 近期窗口 Recency vs 惊喜门控原型库 $\mathcal{M}_{\text{proto}}$）：在 CSC 循环序列上对比 BWT 与重返恢复时间 $\tau_{\text{rec}}$。

6. 去除自监督控制灵敏度加权与反事实激励正则（令 $\mathbf{W}_{\text{ctrl}}=\mathbf{I}, \lambda_{\text{cf}}=0$）：对比低电容余量工况掉电率以及直线适应后的反事实转向推演误差。

7. 能量约束机制对比（v4 软代价惩罚 vs 不含 $\beta_{\text{ucb}}\sigma_{\Delta P}$ 的均值 DCBF 投影 vs 完整悲观闭式 Energy-DCBF 投影）：聚焦工况突变后前 2.0 s 瞬态窗内的母线欠压/过压保护效果。

8. 纯本体 100 Hz 主环 vs 叠加异步前视地形先验：评估在视觉纹理显著跳变交界处的提前减速增益，同时验证纯本体配置在视觉不可辨暗冰或内部电机降额下的独立鲁棒性。

5.4 INFANTRY_3 真机微缩验证协议与67天IROS 2027冲刺甘特校准

全流程严格执行 09 号文档锁定的代码隔离与只读红线：27_lower_firmware/、27_upper_firmware/、nus2026_bt/、27_nav_software/、27_aimbot_software/ 与 27_sim/rules/ 保持只读零修改；27_swervesim_tool/tests/（41 项单元测试）与 27_mujocosim_tool/tests/ 保持 100% 通过；所有新增研究代码隔离于 /Users/stardust/NUS/robomaster/27_sim/27_swerve_wm/，统一使用 /Users/stardust/NUS/robomaster/27_sim/27_mujocosim_tool/.venv/bin/python（Python 3.12 + MuJoCo 3.14），实验权重与日志存入 27_sim/runs/iros2027_dir_a/，论文源码与图表存入 msc_research_survey/paper_iros2027/。

在 Phase 4（2027.02.05 – 2027.02.18） 的 INFANTRY_3 微缩实车验证中，全程无需修改底层单片机固件，仅通过车载 Jetson Orin NX 高层旋量包络接口与 1 kHz CAN 遥测流依次执行三项安全的物理验证步骤：

1. 1 kHz 实车高速平移叠加自旋录波对拍：在室内标准场地采集 INFANTRY_3 八字平移叠加小陀螺自旋下的 8 电机电流、编码器轮速/舵角、IMU 与超级电容电压波形，定量核验 PAST-PhysWM 对 11–49 W 未建模转向摆动功耗及动态相位滞后的多步预测精度。

2. 室内变摩擦带 A → B → C → A 循环无标签适应实测：铺设“高附着地胶（A）→ 低摩擦滑带（[span_555](start_span)[span_555](end_span)[span_558](start_span)[span_558](end_span)B）→ 左右非对称对开滑带 Split-$\mu$（C）→ 高附着地胶（A）”连续闭环轨迹，对比 B1（固件）、B3（冻结世界模型）、B4（无防遗忘在线 LoRA）与 v5（SR-CTTA）首次驶入低附着区的 2–5 s 收敛速度，以及重返高附着地面瞬间的 1 拍原型召回抗过冲表现。

3. 软件虚拟功率包络收紧与单轮限流容错实测：为保护实车电气安全，在上位机控制接口层注入可精确复现的软件虚拟功率上限（如收紧虚拟持续功率 $P_{\lim}$ 至 55 W、虚拟缓冲池上限 $E_{\max}$ 至 40 J，并在运行中途动态注入左前轮 40% 软件指令限幅或 10° 虚拟舵角偏置），直接对比 B5（OpTTA 乐观适应）、v4（软惩罚 MPPI）与 v5（悲观闭式 Energy-DCBF EC-LatentMPPI）的缓冲能量轨迹 $E_{\text{buf}}(t)$，验证 v5 在突发失配瞬态期通过主动“保平抑旋”消除虚拟母线欠压掉电并维持高精度轨迹跟踪的工程有效性。




