SAC:无模型的强化学习 dreamerv3（MBPO，MOPO，TD-MPC2）：基于模型的强化学习：MBRL PIA：在结构化的仿真数据上预训练一个世界模型再用有限目标域来做自适应 （ test-time adaptation (TTA) ）
自适应和离线强化学习？
TD-MPC2的应用场景：
四个任务域：
DMControl：运动控制，四足机器人行走、Humanoid 运动、跳跃、平衡等。
Meta-World：机械臂操作，推动、抓取、开门、装配等任务。
ManiSkill2：复杂物体操作抓取物体、操作不同形状的物品。
MyoSuite：肌肉骨骼控制，模拟肌肉驱动系统的复杂连续控制。
仿真是先验信息