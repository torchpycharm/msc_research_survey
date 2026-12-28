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
3. **Critical Mentorship, Anti-Sycophancy & Anti-Bloat Stance**:
   - **Challenge the User Directly**: The researcher explicitly requests rigorous pushback. Never blindly agree with flawed intuitions, scope creep, or unrealistic workflows; point out blind spots, trade-offs, and timeline risks candidly.
   - **Occam's Razor over "Kitchen-Sink" Stitching**: Reject multi-module Franken-architectures and jargon inflation. Every proposed method must center on ONE sharp, memorable scientific insight with minimal coupled hyperparameters.
   - **General Formulation, Focused Testbed**: Formulate problems and theory for a general class of embodied/control systems (never as a narrow vehicle-specific engineering report), while keeping primary physical experiments focused on one clean hardware/sim testbed.

## 3. Current Progress & Key Files (Updated 2026-12-24 — Post-Meeting Lock-in)
- Read `README.md` first for the chronological document index (`01` through `10`).
- **ACTIVE SINGLE SOURCE OF TRUTH (Locked-in Direction A for IROS 2027)**: `09_systematic_paper_reading_guide.md`
  - **Supervisor Decision (Dec 21 Weekly Meeting)**: Officially locked in **Direction A — Physics-Residual Latent World Models with Anti-Forgetting Continual Adaptation for Over-Actuated 4WID-4WIS Wheeled Robots under Power-Buffer and Friction Limits**, targeting **IEEE IROS 2027 (hard submission deadline: `2027-03-01`)**.
  - **Execution Codebase & Guardrails**: Reuse `/Users/stardust/NUS/robomaster/27_sim` (`27_swervesim_tool` 1 kHz planar swerve/power-envelope + `27_mujocosim_tool` 1 kHz 3D MuJoCo 3.14 & `.venv/bin/python`), placing all new research code cleanly under `/Users/stardust/NUS/robomaster/27_sim/27_swerve_wm/`, logs under `27_sim/runs/iros2027_dir_a/`, and LaTeX/figures under `msc_research_survey/paper_iros2027/`. Strictly respect `27_sim/CLAUDE.md` read-only firmware/BT repo rules and preserve all existing unit tests.
  - Directions B, C, and D (documented in `10_five_year_critical_review_and_scenario_audit.md` and `MSc_Research_Proposal_DrXu_v4.pptx`) are archived as post-IROS reserve topics.
- **5-Year Critical Audit & Full-Text Provenance Ledger**: `10_five_year_critical_review_and_scenario_audit.md`
- **Reference PDFs**: `references/MSc_CEG_Project_Proposals_Term_2610.pdf` and `references/Zhang_Fangyu_Resume.pdf`.
