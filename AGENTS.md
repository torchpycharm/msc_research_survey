# AGENTS.md — NUS MSc CEG Research Workspace (`msc_research_survey`)

## 1. Project & Researcher Context
- **Researcher**: 张方宇 (Zhang Fangyu), NUS MSc in Computer Engineering (starting Aug 2026), UESTC BEng Software Engineering.
- **Supervisor**: Dr. Xu Yuecong (`yc.xu@nus.edu.sg`, NUS ECE Lecturer & NUS Calibur Robotics Staff Supervisor).
  - Core research areas: Interactive/Reactive World Models (MSc Proposals SN 106–109, 113), Test-Time & Domain Adaptation (IEEE RA-L 2025, IROS 2025, TPAMI 2024), Multivariate Time-Series Representation (TPAMI 2026), Sim + Embodiment-Aware Learning.
- **Available Sibling Engineering Assets** (under `/Users/stardust/NUS/robomaster/`):
  - `27_sim`: 1 kHz MuJoCo physics simulator (chassis dynamics, supercapacitor energy buffer & power limit, raycast sensors, Gymnasium RL interface) + Godot 4 client + ROS 2 BehaviorTree bridge (`nus2026_bt`).
  - `27_aimbot_software`: Active gimbal vision (`YOLO -> 11-state EKF -> TinyMPC`) on Jetson Orin NX.
  - `27_nav_software`: `Livox Mid-360` + `FAST-LIO2` localization & navigation stack.
  - **Physical Robot Fleet**: 1 Autonomous Omni Sentry (with `Livox Mid-360` + independent gimbal + Orin NX), 1 Low-Profile Swerve Infantry (`INFANTRY_3`, fixed ~248 mm height, high agility, RC/odom), 1 Omni Infantry (`INFANTRY_1`), 1 Wheel-Legged Infantry.

## 2. Hard Scope & Research Integrity Rules
1. **Excluded Directions**:
   - Do **NOT** propose wheel-legged locomotion RL.
   - Do **NOT** bind problem formulations to RoboMaster competition rules (bullets, armor plates, HP, buff zones). Frame all problems as standard, generalizable robotics/AI benchmarks.
   - Do **NOT** exaggerate fixed low-profile chassis geometry (~248 mm swerve infantry) as "shape-shifting / posture-morphing".
2. **Literature Integrity (`robotics-lit-research` + `Scientific Literature` Plugin)**:
   - Always activate `robotics-lit-research` and verify every cited paper via `literature-search-arxiv` or `literature-search-openalex` CLI scripts.
   - Zero fabricated citations. Explicitly distinguish `[FULLTEXT-VERIFIED]` vs `[ABS-VERIFIED]`.
   - Maintain an objective, critical top-venue reviewer perspective (ICRA / IROS / IEEE RA-L / CoRL / NeurIPS / ICLR) and confirm step-by-step with the user.

## 3. Current Progress & Key Files
- Read `README.md` first for the chronological document index (`01` through `07`).
- **Latest Macro Panorama**: `06_macro_mainstream_embodied_ai_and_innovation_assessment.md` (6 mainstream 2025–2026 waves + 4 candidate innovation directions).
- **Latest Supervisor Pitch & Proposal Outline**: `07_stage4_chinese_proposal_and_xu_playbook.md`
  - **Primary A**: Energy- & Dynamics-Aware Disentangled Latent World Models for Partially Observable Multi-Robot Reach-Avoid Games (90% `27_sim` benchmark + 10% single `Mid-360` Sentry vs. human-RC Swerve Infantry zero-collision demo).
  - **Backup B**: Counterfactual Test-Time Adaptation (TTA) of Latent World Models under Within-Episode Shifts (single-robot hardware validation).
  - **Backup D**: Controllable Behavior-Style Reactive World Models (embodied physics bridge to Dr. Xu's SN 106).
- **Reference PDFs**: `references/MSc_CEG_Project_Proposals_Term_2610.pdf` and `references/Zhang_Fangyu_Resume.pdf`.
