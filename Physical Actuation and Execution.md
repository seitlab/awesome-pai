<a id="3-physical-actuation-and-execution"></a>
<a id="physical-actuation-and-execution"></a>

# 6. Physical Actuation and Execution

[← Awesome-PAI](README.md#table-of-contents) · 155 survey references

The actuator sets the force, speed, and range of motion available to a controller. The papers below connect those constraints to control policies and their execution on hardware.

<p align="center">
  <a href="figures/actuation.png"><img src="figures/actuation.png" width="880" alt="Actuators and end-effectors, control methods, and closed-loop tasks from locomotion to human–robot collaboration."></a>
</p>

## Table of Contents

- [6.1 Actuators and End-Effectors](#actuators-and-end-effectors)
  - [6.1.1 Taxonomy of Actuators](#taxonomy-of-actuators)
  - [6.1.2 Representative Actuator Families](#representative-actuator-families)
  - [6.1.3 End-Effectors and Grippers](#end-effectors-and-grippers)
  - [6.1.4 Actuation Constraints as Priors for PAI](#actuation-constraints-as-priors-for-pai)
- [6.2 Physical Control](#physical-control)
  - [6.2.1 Classical and Optimization-Based Control](#classical-and-optimization-based-control)
  - [6.2.2 Learning-Based Control for Physical Embodiments](#learning-based-control-for-physical-embodiments)
  - [6.2.3 Foundation-Model-Based Action Generation](#foundation-model-based-action-generation)
- [6.3 Closed-Loop Execution and Interaction](#closed-loop-execution-and-interaction)
  - [6.3.1 Locomotion and Navigation](#locomotion-and-navigation)
  - [6.3.2 Manipulation and Grasping](#manipulation-and-grasping)
  - [6.3.3 Physical Human–Robot Interaction and Collaboration](#physical-humanrobot-interaction-and-collaboration)
  - [6.3.4 Active Perception and Environment Exploration](#active-perception-and-environment-exploration)
  - [6.3.5 Language-Conditioned and Human-in-the-Loop Execution](#language-conditioned-and-human-in-the-loop-execution)
- [6.4 Future Directions](#future-directions-actuation)
- [Further reading](#further-reading-6)

<a id="actuators-and-end-effectors"></a>

## 6.1 Actuators and End-Effectors

- **[Proc. R. Soc. A 1997]** [The selection of mechanical actuators based on performance indices](https://doi.org/10.1098/rspa.1997.0117)
- **[arXiv 2026]** [Terrestrial Soft Mobile Robots: A Review](https://arxiv.org/abs/2605.20304)
- **[Nature Medicine 2024]** [Continuous neural control of a bionic limb restores biomimetic gait after amputation](https://doi.org/10.1038/s41591-024-02994-9)
- **[Nature Biomedical Engineering 2023]** [Opportunities and challenges in the development of exoskeletons for locomotor assistance](https://doi.org/10.1038/s41551-022-00984-1)
- **[arXiv 2026]** [Human Centric Embodied Intelligence for Soft Wearable Robotics](https://arxiv.org/abs/2608.03556)

<a id="foundations-and-taxonomy"></a>
<a id="taxonomy-of-actuators"></a>

### 6.1.1 Taxonomy of Actuators

- **[arXiv 2026]** [Passivity-Guaranteed Variable Impedance and Compliance Control via Online Parameter Optimization](https://arxiv.org/abs/2611.10778)
- **[Current Robotics Reports 2023]** [Bioinspired Soft Robotics: State of the Art, Challenges, and Future Directions](https://doi.org/10.1007/s43154-023-00102-2) · [arXiv](https://arxiv.org/abs/2312.12312)
- **[IEEE TIE 2022]** [Performance-Driven Cascade Controller Tuning With Bayesian Optimization](https://doi.org/10.1109/tie.2021.3050356) · [arXiv](https://arxiv.org/abs/2007.12536)
- **[arXiv 2024]** [Development of a Novel Impedance-Controlled Quasi-Direct-Drive Robotic Hand](https://arxiv.org/abs/2405.18730)
- **[IEEE RA-L 2020]** [An Open Torque-Controlled Modular Robot Architecture for Legged Locomotion Research](https://doi.org/10.1109/lra.2020.2976639) · [arXiv](https://arxiv.org/abs/1910.00093) · [Code](https://github.com/open-dynamic-robot-initiative/solo) · [Project](https://open-dynamic-robot-initiative.github.io/)
- **[IEEE/ASME T-Mech 2026]** [Design and Control of a Compact Series Elastic Actuator Module for Robots in MRI Scanners](https://doi.org/10.1109/TMECH.2026.3658501) · [arXiv](https://arxiv.org/abs/2406.07670)
- **[arXiv 2026]** [Design and Experimental Validation of a 3D Printed Torsional Series Elastic Actuator for Safe Human Robot Interaction](https://arxiv.org/abs/2609.19367)
- **[Robotics and Autonomous Systems 2013]** [Variable impedance actuators: A review](https://doi.org/10.1016/j.robot.2013.06.009)

<a id="representative-actuator-families"></a>

### 6.1.2 Representative Actuator Families

#### Electrical and electromagnetic actuation

- **[IEEE RA-L 2026]** [BiPathCPG: A Novel Load-Sharing Design Architecture for Compound Planetary Gearboxes](https://arxiv.org/abs/2611.24142)
- **[Journal of Computing 2009]** [Modeling and Application of Series Elastic Actuators for Force Control Multi Legged Robots](https://arxiv.org/abs/0912.3956)
- **[IROS 1995]** [Series elastic actuators](https://doi.org/10.1109/iros.1995.525827)

#### Hydraulic actuation

- **[arXiv 2025]** [Full-Dynamics Real-Time Nonlinear Model Predictive Control of Heavy-Duty Hydraulic Manipulator for Trajectory Tracking Tasks](https://arxiv.org/abs/2510.23386)
- **[RSS 2026]** [High Precision Hydraulic Excavator Control for Heavy-Duty Grading](https://arxiv.org/abs/2605.09465)
- **[Humanoid Robotics: A Reference 2019]** [The PETMAN and Atlas Robots at Boston Dynamics](https://doi.org/10.1007/978-94-007-6046-2_15) · [Project](https://bostondynamics.com/atlas/)
- **[MED 2020]** [Hybrid Position/Force Control for Hydraulic Actuators](https://doi.org/10.1109/MED48518.2020.9183305)

#### Pneumatic actuation

- **[J. Intell. Mater. Syst. Struct. 2012]** [Modelling of the McKibben artificial muscle: A review](https://doi.org/10.1177/1045389x11435435)
- **[arXiv 2026]** [Soft Pneumatic Actuators for Robotics: From Motion Generation to Performance Optimization](https://arxiv.org/abs/2605.25109)

#### Tendon and cable drives

- **[Annu. Rev. Control Robot. Auton. Syst. 2019]** [A Century of Robotic Hands](https://doi.org/10.1146/annurev-control-060117-105003)
- **[arXiv 2026]** [PACT: Pose-Robust Actuation Co-Design for Tendon-Driven Robotic Hands](https://arxiv.org/abs/2611.05302)
- **[arXiv 2026]** [Ruka-v2: Tendon Driven Open-Source Dexterous Hand with Wrist and Abduction for Robot Learning](https://arxiv.org/abs/2603.26660)

#### Compliance and variable impedance

- **[IEEE/ASME T-Mech 2023]** [Design and Control of a Novel Variable Stiffness Series Elastic Actuator](https://doi.org/10.1109/TMECH.2022.3232471)
- **[arXiv 2019]** [A Dynamic Robotic Actuator with Variable Physical Stiffness and Damping](https://arxiv.org/abs/1906.07669v2)
- **[ICRA 2026]** [Safe and Optimal Variable Impedance Control via Certified Reinforcement Learning](https://arxiv.org/abs/2511.16330)

#### Soft and emerging actuation

- **[IEEE RAM 2026]** [A Survey on Soft Robot Adaptability: Implementations, Applications, and Prospects](https://doi.org/10.1109/mra.2025.3584346) · [arXiv](https://arxiv.org/abs/2506.19397)
- **[Nature 2015]** [Design, fabrication and control of soft robots](https://doi.org/10.1038/nature14543)
- **[arXiv 2021]** [Hydraulically Amplified Self-Healing ELectrostatic (HASEL) Inspired Actuators](https://arxiv.org/abs/2102.13039)
- **[Biomimetics 2025]** [Review of Electrohydraulic Actuators Inspired by the HASEL Actuator](https://doi.org/10.3390/biomimetics10030152)
- **[arXiv 2026]** [Nonlinear Spectral Modeling and Control of Soft-Robotic Muscles from Data](https://arxiv.org/abs/2601.03247)
- **[Materials & Design (1980-2015) 2014]** [A review of shape memory alloy research, applications and opportunities](https://doi.org/10.1016/j.matdes.2013.11.084)
- **[Review of Scientific Instruments 2012]** [Invited Review Article: High-Speed Flexure-Guided Nanopositioning: Mechanical Design and Control Issues](https://doi.org/10.1063/1.4765048)
- **[Book 2004]** [Electroactive Polymer (EAP) Actuators as Artificial Muscles: Reality, Potential, and Challenges](https://doi.org/10.1117/3.547465)
- **[npj Robotics 2026]** [Advancing soft robotics: recent progress in dielectric elastomer and fluid actuators](https://doi.org/10.1038/s44182-026-00074-3)
- **[arXiv 2026]** [Modeling, Control and Self-sensing of Dielectric Elastomer Soft Actuators: A Review](https://arxiv.org/abs/2604.17199)
- **[Soft Robotics 2026]** [A Stiffness-Tunable Soft Actuator with Adjustable Jamming for Dexterous Manipulation](https://doi.org/10.1177/21695172251405996)
- **[IFAC-PapersOnLine 2025]** [Unified Manipulability and Compliance Analysis of Modular Soft-Rigid Hybrid Fingers](https://doi.org/10.1016/j.ifacol.2025.12.259) · [arXiv](https://arxiv.org/abs/2504.13800)
- **[ACM Computing Surveys 2024]** [A Survey on Robotic Prosthetics: Neuroprosthetics, Soft Actuators, and Control Strategies](https://doi.org/10.1145/3648355) · [arXiv](https://arxiv.org/abs/2408.01729)
- **[Nature Reviews Bioengineering 2025]** [Soft robotics for personalized and sustainable wearables](https://doi.org/10.1038/s44222-025-00359-6)

<a id="end-effectors-and-grippers"></a>

### 6.1.3 End-Effectors and Grippers

- **[RSS 2023]** [LEAP Hand: Low-Cost, Efficient, and Anthropomorphic Hand for Robot Learning](https://doi.org/10.15607/RSS.2023.XIX.089) · [Paper](https://www.roboticsproceedings.org/rss19/p089.pdf) · [Code](https://github.com/leap-hand/LEAP_Hand_API) · [Project](https://leaphand.com/)
- **[arXiv 2026]** [Dexterous Robotic Hands in the Foundation-Model Era: A Full-Stack Survey of Hardware, Data, Cross-Embodiment Transfer, Learning, and Evaluation](https://arxiv.org/abs/2611.06724)
- **[Science Advances 2025]** [Biomimetic rigid-soft finger design for highly dexterous and adaptive robotic hands](https://doi.org/10.1126/sciadv.adu2018)
- **[ICRA 2025]** [D(R, O) Grasp: A Unified Representation of Robot and Object Interaction for Cross-Embodiment Dexterous Grasping](https://doi.org/10.1109/icra55743.2025.11127754) · [Code](https://github.com/zhenyuwei2003/DRO-Grasp) · [Project](https://nus-lins-lab.github.io/drograspweb/)
- **[arXiv 2026]** [T(R,O) Grasp++: Cross-Embodiment Dexterous Grasping in Cluttered Environments at Scale](https://arxiv.org/abs/2610.25410)
- **[CVPR 2025]** [DexGrasp Anything: Towards Universal Robotic Dexterous Grasping with Physics Awareness](https://doi.org/10.1109/cvpr52734.2025.02103) · [Code](https://github.com/4DVLab/DexGrasp-Anything) · [Project](https://dexgraspanything.github.io/)
- **[CoRL 2025]** [Robust Dexterous Grasping of General Objects](https://proceedings.mlr.press/v305/zhang25h.html) · [Code](https://github.com/zdchan/robust_dexgrasp) · [Project](https://zdchan.github.io/Robust_DexGrasp/)
- **[Advanced Materials 2018]** [Soft Robotic Grippers](https://doi.org/10.1002/adma.201707035)
- **[Soft Robotics 2026]** [Everything-Grasping Gripper: A Universal Gripper with Synergistic Suction–Grasping Capabilities for Cross-Scale and Cross-State Manipulation](https://doi.org/10.1177/21695172251400144)
- **[npj Robotics 2026]** [Tactile-reactive gripper with an active palm for dexterous manipulation](https://doi.org/10.1038/s44182-026-00079-y) · [Demo](https://www.youtube.com/watch?v=C6EQ-J-9wrs)
- **[IJRR 2010]** [The Highly Adaptive SDM Hand: Design and Performance Evaluation](https://doi.org/10.1177/0278364909360852)
- **[Humanoids 2026]** [A Quasi-Direct-Drive Underactuated Asymmetric Hand for Dexterous and Efficient Grasping and Manipulation](https://arxiv.org/abs/2609.27240)
- **[ICRA 2025]** [PolyTouch: A Robust Multi-Modal Tactile Sensor for Contact-Rich Manipulation Using Tactile-Diffusion Policies](https://doi.org/10.1109/icra55743.2025.11128816) · [arXiv](https://arxiv.org/abs/2504.19341)
- **[IEEE RA-L 2026]** [DexWrist: A Robotic Wrist for Constrained and Dynamic Manipulation](https://doi.org/10.1109/LRA.2026.3739560) · [arXiv](https://arxiv.org/abs/2507.01008) · [Project](https://dexwrist.csail.mit.edu/)
- **[Nature Communications 2026]** [Hand-like autonomous flying robot for airborne grasping and interaction](https://doi.org/10.1038/s41467-026-68967-3)

<a id="actuation-constraints-as-priors-for-pai"></a>

### 6.1.4 Actuation Constraints as Priors for PAI

- **[arXiv 2026]** [Actuator Reality Shaping for Zero-Shot Sim-to-Real Robot Learning](https://arxiv.org/abs/2607.02205)
- **[arXiv 2026]** [DAS-Sim2Real: A Decoupled Actuator–Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators](https://arxiv.org/abs/2612.28140)
- **[ICRA 2019]** [Quasi-Direct Drive for Low-Cost Compliant Robotic Manipulation](https://doi.org/10.1109/icra.2019.8794236) · [Project](https://berkeleyopenarms.github.io/)
- **[ICRA 2019]** [Mini Cheetah: A Platform for Pushing the Limits of Dynamic Quadruped Control](https://doi.org/10.1109/ICRA.2019.8793865) · [Code](https://github.com/mit-biomimetics/Cheetah-Software)

<a id="physical-control"></a>

## 6.2 Physical Control

<a id="classical-and-optimization-based-control"></a>

### 6.2.1 Classical and Optimization-Based Control

- **[IEEE Journal on Robotics and Automation 1987]** [A unified approach for motion and force control of robot manipulators: The operational space formulation](https://doi.org/10.1109/jra.1987.1087068)
- **[ASME JDSMC 1985]** [Impedance Control: An Approach to Manipulation: Part I—Theory](https://doi.org/10.1115/1.3140702)
- **[IJRR 2007]** [A Unified Passivity-based Control Framework for Position, Torque and Impedance Control of Flexible Joint Robots](https://doi.org/10.1177/0278364907073776)
- **[Book chapter 2009]** [Efficient Numerical Methods for Nonlinear MPC and Moving Horizon Estimation](https://doi.org/10.1007/978-3-642-01094-1_32)
- **[IROS 2026]** [Learning-Based Dynamics Modeling and Robust Control for Tendon-Driven Continuum Robots](https://arxiv.org/abs/2604.25691)
- **[Int. J. Control Autom. Syst. 2026]** [Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions](https://arxiv.org/abs/2605.25546)
- **[arXiv 2026]** [Full-Body Dynamic Safety for Robot Manipulators: 3D Poisson Safety Functions for CBF-Based Safety Filters](https://arxiv.org/abs/2604.21189)

<a id="learning-based-control-for-physical-embodiments"></a>

### 6.2.2 Learning-Based Control for Physical Embodiments

#### Reinforcement learning for feedback control

- **[RSS 2021]** [RMA: Rapid Motor Adaptation for Legged Robots](https://doi.org/10.15607/RSS.2021.XVII.011) · [Paper](https://www.roboticsproceedings.org/rss17/p011.html) · [arXiv](https://arxiv.org/abs/2107.04034) · [Project](https://ashish-kmr.github.io/rma-legged-robots/)
- **[ICRA 2025]** [HOVER: Versatile Neural Whole-Body Controller for Humanoid Robots](https://doi.org/10.1109/icra55743.2025.11128549) · [Code](https://github.com/NVlabs/HOVER) · [Project](https://hover-versatile-humanoid.github.io/)
- **[Science Robotics 2026]** [SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control](https://doi.org/10.1126/scirobotics.aed4592)
- **[IJRR 2020]** [Learning Dexterous In-Hand Manipulation](https://doi.org/10.1177/0278364919887447) · [arXiv](https://arxiv.org/abs/1808.00177) · [Project](https://openai.com/index/learning-dexterity/)
- **[arXiv 2026]** [DexMimicAnything: Learning Generalizable In-Hand Manipulation Skills from Human Demonstrations](https://arxiv.org/abs/2611.39288)
- **[IEEE Transactions on Automatic Control 2017]** [Control Barrier Function Based Quadratic Programs for Safety Critical Systems](https://doi.org/10.1109/tac.2016.2638961)
- **[arXiv 2026]** [A Control Barrier Function-Constrained Model Predictive Control Framework for Safe Reinforcement Learning](https://arxiv.org/abs/2604.06463v2)
- **[IROS 2026]** [Safe Execution of RL Policies Via Acceleration-Based CBF-QP Constraint Enforcement for Real-World Robotic Deployments](https://arxiv.org/abs/2607.14488)
- **[arXiv 2026]** [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962)

#### Imitation learning and behavior cloning

- **[RSS 2024]** [Tilde: Teleoperation for Dexterous In-Hand Manipulation Learning with a DeltaHand](https://doi.org/10.15607/RSS.2024.XX.128) · [arXiv](https://arxiv.org/abs/2405.18804) · [Code](https://github.com/iamlab-cmu/DeltaHands)
- **[ICRA 2025]** [DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning](https://doi.org/10.1109/icra55743.2025.11127809) · [Code](https://github.com/NVlabs/dexmimicgen) · [Project](https://dexmimicgen.github.io/)
- **[arXiv 2026]** [Reinforcement Learning for Real-Time Vision-Language-Action Policies](https://arxiv.org/abs/2609.18207)
- **[arXiv 2026]** [Res-HIL: Human-Guided Residual Reinforcement Learning for Sample-Efficient Dexterous Manipulation](https://arxiv.org/abs/2609.30023)
- **[Science Robotics 2025]** [Precise and dexterous robotic manipulation via human-in-the-loop reinforcement learning](https://doi.org/10.1126/scirobotics.ads5033) · [Code](https://github.com/rail-berkeley/hil-serl) · [Project](https://hil-serl.github.io/)

#### Residual and hybrid learning

- **[ICRA 2019]** [Residual Reinforcement Learning for Robot Control](https://doi.org/10.1109/ICRA.2019.8794127) · [arXiv](https://arxiv.org/abs/1812.03201)
- **[arXiv 2026]** [VLaRL: Augmenting Vision-Language-Action Models with Simulation-Trained Latent-Conditioned Residual RL](https://arxiv.org/abs/2609.30868)
- **[arXiv 2026]** [Residual Compliant Policy: Learning Compliant Policies from Few Demonstrations](https://arxiv.org/abs/2610.14035)
- **[IROS 2023]** [Real-Time Model-Free Deep Reinforcement Learning for Force Control of a Series Elastic Actuator](https://doi.org/10.1109/IROS55552.2023.10341751) · [arXiv](https://arxiv.org/abs/2304.04911)

#### Diffusion, flow, and action chunking

- **[NeurIPS 2020]** [Denoising Diffusion Probabilistic Models](https://papers.nips.cc/paper_files/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) · [arXiv](https://arxiv.org/abs/2006.11239) · [Code](https://github.com/hojonathanho/diffusion) · [Project](https://hojonathanho.github.io/diffusion/)
- **[RSS 2023]** [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://doi.org/10.15607/rss.2023.xix.026) · [Code](https://github.com/real-stanford/diffusion_policy) · [Project](https://diffusion-policy.cs.columbia.edu/)
- **[ICLR 2021]** [Denoising Diffusion Implicit Models](https://iclr.cc/virtual/2021/poster/2804) · [arXiv](https://arxiv.org/abs/2010.02502) · [Code](https://github.com/ermongroup/ddim)
- **[RSS 2023]** [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://doi.org/10.15607/RSS.2023.XIX.016) · [Code](https://github.com/tonyzhaozh/act) · [Project](https://tonyzhaozh.github.io/aloha/)
- **[ICLR 2023]** [Flow Matching for Generative Modeling](https://iclr.cc/virtual/2023/poster/11309) · [arXiv](https://arxiv.org/abs/2210.02747) · [Code](https://github.com/atong01/conditional-flow-matching)
- **[RSS 2026]** [Action-to-Action Flow Matching](https://doi.org/10.15607/RSS.2026.XXII.209) · [arXiv](https://arxiv.org/abs/2602.07322) · [Project](https://lorenzo-0-0.github.io/A2A_Flow_Matching)
- **[NeurIPS 2025]** [Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2506.07339)
- **[ICLR 2026]** [Action Chunking and Data Augmentation Yield Exponential Improvements in Behavior Cloning for Continuous Spaces](https://openreview.net/forum?id=jiWXDvw1Lf)

<a id="foundation-model-based-action-generation"></a>

### 6.2.3 Foundation-Model-Based Action Generation

- **[arXiv 2026]** [G0.7: Scaling Up a Fast World Action Model with Long Context](https://arxiv.org/abs/2611.31822)
- **[CVPR 2026]** [ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation](https://arxiv.org/abs/2603.15169)
- **[IEEE Access 2025]** [Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications](https://doi.org/10.1109/ACCESS.2025.3609980)
- **[arXiv 2026]** [Vision-Language-Action Models: A Life-Cycle Survey of Design, Training and Deployment](https://arxiv.org/abs/2611.18372)
- **[ICML 2023]** [PaLM-E: An Embodied Multimodal Language Model](https://proceedings.mlr.press/v202/driess23a.html) · [Project](https://palm-e.github.io/)
- **[CoRL 2023]** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://proceedings.mlr.press/v229/zitkovich23a.html) · [arXiv](https://arxiv.org/abs/2307.15818) · [Project](https://robotics-transformer2.github.io/) · [Blog](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- **[CoRL 2024]** [OpenVLA: An Open-Source Vision-Language-Action Model](https://proceedings.mlr.press/v270/kim25c.html) · [arXiv](https://arxiv.org/abs/2406.09246) · [Code](https://github.com/openvla/openvla) · [Project](https://openvla.github.io/)
- **[CoRL 2026]** [CompVLA: A Variable Compliance Vision-Language-Action Model for Contact-rich Manipulation](https://arxiv.org/abs/2609.23614)
- **[NeurIPS 2025]** [VLA-OS: Structuring and Dissecting Planning Representations and Paradigms in Vision-Language-Action Models](https://neurips.cc/virtual/2025/poster/118219) · [arXiv](https://arxiv.org/abs/2506.17561) · [Code](https://github.com/HeegerGao/VLA-OS) · [Project](https://nus-lins-lab.github.io/vlaos/)
- **[arXiv 2026]** [Green-VLA: Staged Vision-Language-Action Model for Generalist Robots](https://arxiv.org/abs/2602.00919v2) · [Code](https://github.com/greenvla/GreenVLA) · [Project](https://greenvla.github.io/)
- **[arXiv 2026]** [RoboForge: Physically Optimized Text-guided Whole-Body Locomotion for Humanoids](https://arxiv.org/abs/2603.17927v2) · [Project](https://theroboforge.github.io/)

<a id="closed-loop-execution-and-interaction"></a>

## 6.3 Closed-Loop Execution and Interaction

<a id="locomotion-and-navigation"></a>

### 6.3.1 Locomotion and Navigation

#### Legged locomotion

- **[Science Robotics 2020]** [Learning quadrupedal locomotion over challenging terrain](https://doi.org/10.1126/scirobotics.abc5986) · [Code](https://github.com/leggedrobotics/learning_quadrupedal_locomotion_over_challenging_terrain_supplementary)
- **[IJRR 2025]** [Learning-Based Legged Locomotion: State of the Art and Future Perspectives](https://doi.org/10.1177/02783649241312698)
- **[arXiv 2026]** [Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching](https://arxiv.org/abs/2602.15827)
- **[RSS 2025]** [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://doi.org/10.15607/RSS.2025.XXI.066) · [arXiv](https://arxiv.org/abs/2502.01143) · [Code](https://github.com/LeCAR-Lab/ASAP) · [Project](https://agile.human2humanoid.com/)
- **[Science Robotics 2022]** [Learning robust perceptive locomotion for quadrupedal robots in the wild](https://doi.org/10.1126/scirobotics.abk2822) · [Project](https://leggedrobotics.github.io/rl-perceptiveloco/)
- **[IROS 2025]** [Humanoid Whole-Body Locomotion on Narrow Terrain via Dynamic Balance and Reinforcement Learning](https://doi.org/10.1109/IROS60139.2025.11246060) · [arXiv](https://arxiv.org/abs/2502.17219) · [Project](https://whole-body-loco.github.io/)

#### Wheeled and mobile navigation

- **[IROS 2020]** [The Marathon 2: A Navigation System](https://doi.org/10.1109/IROS45743.2020.9341207) · [Code](https://github.com/ros-navigation/navigation2)
- **[arXiv 2026]** [Learning Agile Navigation in Crowded Environments for Quadruped Robots](https://arxiv.org/abs/2607.15036)
- **[arXiv 2026]** [Causality-Aware End-to-End Autonomous Driving via Ego-Centric Joint Scene Modeling](https://arxiv.org/abs/2605.13646)

<a id="manipulation-and-grasping"></a>

### 6.3.2 Manipulation and Grasping

#### Grasp planning

- **[ICRA 2000]** [Robotic Grasping and Contact: A Review](https://doi.org/10.1109/ROBOT.2000.844081)
- **[arXiv 2026]** [GraspGen-X: Cross-Embodiment 6-DOF Diffusion-based Grasping](https://arxiv.org/abs/2606.00998)
- **[CVPR 2020]** [GraspNet-1Billion: A Large-Scale Benchmark for General Object Grasping](https://doi.org/10.1109/cvpr42600.2020.01146) · [Code](https://github.com/graspnet/graspnet-baseline) · [Project](https://graspnet.net/)
- **[ICRA 2021]** [Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes](https://doi.org/10.1109/icra48506.2021.9561877) · [Code](https://github.com/NVlabs/contact_graspnet)
- **[ICARCV 2026]** [GraspBench: Execution-Aware Cross-Robot Evaluation of 6-DoF Grasp Generation in MuJoCo](https://arxiv.org/abs/2611.07651)

#### Dexterous and in-hand manipulation

- **[arXiv 2026]** [Learning Dexterous Manipulation: Hands, Simulators, Training, and Evaluation](https://arxiv.org/abs/2610.33486)
- **[arXiv 2019]** [Solving Rubik's Cube with a Robot Hand](https://arxiv.org/abs/1910.07113) · [Project](https://openai.com/index/solving-rubiks-cube/)
- **[CoRL 2025]** [Reasoning Grasping via Multimodal Large Language Model](https://proceedings.mlr.press/v270/jin25a.html) · [arXiv](https://arxiv.org/abs/2402.06798)

#### Bimanual manipulation

- **[arXiv 2026]** [BiDex-100: A Comprehensive Benchmark for Bimanual Dexterous Manipulation Across 100+ Simulation Tasks](https://arxiv.org/abs/2610.25459)
- **[arXiv 2026]** [Bench2Dex: Benchmarking Visuo-Tactile Bimanual Dexterous Manipulation Across Dexterous Hands](https://arxiv.org/abs/2609.15726)
- **[CVPR 2025]** [ManipTrans: Efficient Dexterous Bimanual Manipulation Transfer via Residual Learning](https://doi.org/10.1109/cvpr52734.2025.00656) · [Code](https://github.com/ManipTrans/ManipTrans) · [Project](https://maniptrans.github.io/)

<a id="physical-humanrobot-interaction-and-collaboration"></a>

### 6.3.3 Physical Human–Robot Interaction and Collaboration

- **[arXiv 2026]** [Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport](https://arxiv.org/abs/2611.39356)
- **[arXiv 2026]** [COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking](https://arxiv.org/abs/2611.35808)
- **[IJIDeM 2025]** [Safe physical human–robot interaction through variable impedance control based on ISO/TS 15066](https://doi.org/10.1007/s12008-024-02074-9)
- **[ICORR 2023]** [Comparison of Admittance Control Dynamic Models for Transparent Free-Motion Human-Robot Interaction](https://doi.org/10.1109/icorr58425.2023.10304709)
- **[IEEE T-ASE 2025]** [A Cooperation Control Framework Based on Admittance Control and Time-Varying Passive Velocity Field Control for Human-Robot Co-Carrying Tasks](https://doi.org/10.1109/TASE.2025.3628318)
- **[IEEE/ASME T-Mech 2025]** [Musculoskeletal Model-Based Adaptive Variable Impedance Control With Flexible Prescribed Performance for Rehabilitation Robots](https://doi.org/10.1109/tmech.2025.3562670)
- **[Results in Engineering 2026]** [Physical Human-Robot Interaction: A Critical Review of Safety Constraints](https://doi.org/10.1016/j.rineng.2026.111079) · [arXiv](https://arxiv.org/abs/2601.19462)
- **[Results in Engineering 2026]** [Evolution of Safety Requirements in Industrial Robotics: Comparative Analysis of ISO 10218-1/2 (2011 vs. 2025) and Integration of ISO/TS 15066](https://doi.org/10.1016/j.rineng.2026.110486)
- **[ICLR 2026]** [REI-Bench: Can Embodied Agents Understand Vague Human Instructions in Task Planning?](https://arxiv.org/abs/2505.10872) · [Project](https://jcx0110.github.io/rei-bench-project)
- **[CVPR 2026]** [When Robots Should Say “I Don't Know”: Benchmarking Abstention in Embodied Question Answering](https://doi.org/10.1109/CVPR54509.2026.01426) · [arXiv](https://arxiv.org/abs/2512.04597) · [Project](https://abstaineqa.github.io/)

<a id="active-perception-and-environment-exploration"></a>

### 6.3.4 Active Perception and Environment Exploration

- **[arXiv 2026]** [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636)
- **[IROS 2023]** [Push to know!-visuo-tactile based active object parameter inference with dual differentiable filtering](https://doi.org/10.1109/iros55552.2023.10341832)
- **[IEEE T-RO 2025]** [Predictive visuo-tactile interactive perception framework for object properties inference](https://doi.org/10.1109/tro.2025.3531816)
- **[CoRL 2023]** [Leveraging 3D Reconstruction for Mechanical Search on Cluttered Shelves](https://proceedings.mlr.press/v229/kim23a.html) · [Code](https://github.com/seungyeon-k/Search-for-Grasp-public)
- **[IROS 2026]** [Beyond Episodic Evaluation: Memory Architectural Bottlenecks in Sequential Embodied Question Answering](https://arxiv.org/abs/2607.21571)
- **[CVPR 2024]** [OpenEQA: Embodied Question Answering in the Era of Foundation Models](https://doi.org/10.1109/cvpr52733.2024.01560) · [Code](https://github.com/facebookresearch/open-eqa)
- **[ICLR 2026]** [AnyTouch 2: General Optical Tactile Representation Learning For Dynamic Tactile Perception](https://arxiv.org/abs/2602.09617) · [Code](https://github.com/GeWu-Lab/AnyTouch2)

<a id="language-conditioned-and-human-in-the-loop-execution"></a>

### 6.3.5 Language-Conditioned and Human-in-the-Loop Execution

- **[ICML 2025]** [Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models](https://proceedings.mlr.press/v267/shi25d.html)
- **[RSS 2024]** [Octo: An Open-Source Generalist Robot Policy](https://doi.org/10.15607/RSS.2024.XX.090) · [Code](https://github.com/octo-models/octo) · [Project](https://octo-models.github.io/)
- **[arXiv 2026]** [LAP: Language-Action Pre-Training Enables Zero-shot Cross-Embodiment Transfer](https://arxiv.org/abs/2602.10556)
- **[IEEE/ASME T-Mech 2025]** [Aligning Cyber Space With Physical World: A Comprehensive Survey on Embodied AI](https://doi.org/10.1109/tmech.2025.3574943) · [arXiv](https://arxiv.org/abs/2407.06886) · [Code](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List)

<a id="future-directions-actuation"></a>

## 6.4 Future Directions

How should the robot body, controller, and learned policy share responsibility for compliance and stability when a mobile robot grasps an object while moving?

- **[arXiv 2026]** [BRIDGE: An Open-Source Humanoid Platform via Morphology-Control Co-Design for Physical AI](https://arxiv.org/abs/2609.03497)
- **[arXiv 2026]** [COSMIC: Concurrent Optimization of Structure, Material, and Integrated Control for robotic systems](https://arxiv.org/abs/2605.12654)
- **[ICRA 2025]** [Adaptive Compliance Policy: Learning Approximate Compliance for Diffusion Guided Control](https://doi.org/10.1109/ICRA55743.2025.11128452)
- **[IROS 2026]** [VLSA: Vision-Language-Action Models with Plug-and-Play Safety Constraint Layer](https://doi.org/10.1109/IROS61738.2026.11777618) · [arXiv](https://arxiv.org/abs/2512.11891)
- **[arXiv 2026]** [VLPSA: Vision-Language-Poisson-Safe Actions for Full-Body Safety of Learned Policies](https://arxiv.org/abs/2609.22462)
- **[IEEE/ASME T-Mech 2026]** [Humanoid Locomotion and Manipulation: Current Progress and Challenges in Control, Planning, and Learning](https://doi.org/10.1109/TMECH.2025.3579247)
- **[arXiv 2026]** [Ctrl-F: Force as an Interface for Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.05507)
- **[arXiv 2026]** [Towards Trustworthy Embodied Intelligence: A Systems Framework and Graded Trustworthiness Levels](https://arxiv.org/abs/2607.26121)
- **[arXiv 2026]** [Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems](https://arxiv.org/abs/2612.27056)

<a id="further-reading-6"></a>

## Further reading

- **[ICRA 2021]** [ReLMoGen: Integrating Motion Generation in Reinforcement Learning for Mobile Manipulation](https://doi.org/10.1109/ICRA48506.2021.9561315) · [Project](https://svl.stanford.edu/projects/relmogen/)
- **[Soft Robotics 2024]** [A Comparison of Pneumatic Actuators for Soft Growing Vine Robots](https://doi.org/10.1089/soro.2023.0169)

---

[↑ Contents](#table-of-contents) · [All sections](README.md#table-of-contents) · [Next → §7 Building PAI](README.md#building-pai)
