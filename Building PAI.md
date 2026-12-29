<a id="4-building-pai"></a>
<a id="citation-organization"></a>
<a id="building-pai"></a>

# 7. Building PAI: From Simulation to Physical Deployment

[← Awesome-PAI](README.md#table-of-contents) · 180 survey references

A simulator supplies training experience. Measurements from hardware reveal where the model falls short and guide the next round of calibration, adaptation, and testing.

## Table of Contents

- [7.1 Simulation Platforms](#simulation-platforms)
  - [7.1.1 General-Purpose Simulators](#general-purpose-simulators)
  - [7.1.2 Real-Scene Based Simulators](#real-scene-based-simulators)
  - [7.1.3 Domain-Specific Simulators](#domain-specific-simulators)
- [7.2 Data Collection](#data-collection)
  - [7.2.1 Real-World Robot Data Acquisition](#real-world-robot-data-acquisition)
  - [7.2.2 Simulation-Based Data Generation](#simulation-based-data-generation)
  - [7.2.3 Human Video and Web-Scale Data](#human-video-and-web-scale-data)
- [7.3 Sim-to-Real Training](#sim-to-real-training)
  - [7.3.1 Domain Randomization](#domain-randomization)
  - [7.3.2 Domain Adaptation](#domain-adaptation)
  - [7.3.3 System Identification](#system-identification)
  - [7.3.4 Real2Sim2Real Pipelines](#real2sim2real-pipelines)
  - [7.3.5 Real-World Adaptation and Fine-Tuning](#real-world-adaptation-and-fine-tuning)
  - [7.3.6 World-Model-Assisted Training](#world-model-assisted-training)
- [7.4 Validation and Benchmarks](#validation-and-benchmarks)
  - [7.4.1 Simulation Benchmarks](#simulation-benchmarks)
  - [7.4.2 Real-World Validation Protocols](#real-world-validation-protocols)
- [7.5 Digital Twins](#digital-twins)
  - [7.5.1 Concept and Architecture](#concept-and-architecture)
  - [7.5.2 Role in PAI Development](#role-in-pai-development)
  - [7.5.3 From Offline Simulation to Online Synchronization](#from-offline-simulation-to-online-synchronization)
- [7.6 Future Direction](#future-directions-deployment)
- [Further reading](#further-reading-7)

## Synthetic data for pre-training

- **[arXiv 2025]** [InternData-A1: Pioneering High-Fidelity Synthetic Data for Pre-training Generalist Policy](https://arxiv.org/abs/2511.16651)

<a id="simulators"></a>
<a id="simulation-platforms"></a>

## 7.1 Simulation Platforms

<a id="general-purpose-simulators"></a>

### 7.1.1 General-Purpose Simulators

- **[Software 2024]** [Genesis: A Generative and Universal Physics Engine for Robotics and Beyond](https://github.com/Genesis-Embodied-AI/genesis-world)
- **[RSS 2025]** [Demonstrating MuJoCo Playground](https://doi.org/10.15607/RSS.2025.XXI.020) · [arXiv](https://arxiv.org/abs/2502.08844)
- **[Software 2023]** [NVIDIA Isaac Sim: Robotics Simulation and Synthetic Data](https://developer.nvidia.com/isaac-sim) · [Code](https://github.com/isaac-sim/IsaacSim)
- **[NeurIPS 2021]** [Isaac Gym: High Performance GPU Based Physics Simulation For Robot Learning](https://openreview.net/forum?id=fgFBtYgJQX_) · [arXiv](https://arxiv.org/abs/2108.10470) · [Code](https://github.com/isaac-sim/IsaacGymEnvs) · [Project](https://sites.google.com/view/isaacgym-nvidia)
- **[IROS 2004]** [Design and use paradigms for gazebo, an open-source multi-robot simulator](https://doi.org/10.1109/iros.2004.1389727) · [Code](https://github.com/gazebosim/gz-sim) · [Project](https://gazebosim.org/)
- **[Software 2016]** [PyBullet, a Python module for physics simulation for games, robotics and machine learning](https://pybullet.org) · [Code](https://github.com/bulletphysics/bullet3)
- **[IROS 2012]** [MuJoCo: A physics engine for model-based control](https://doi.org/10.1109/iros.2012.6386109) · [Code](https://github.com/google-deepmind/mujoco) · [Project](https://mujoco.org/)
- **[International Journal of Advanced Robotic Systems 2004]** [Webots: Professional Mobile Robot Simulation](https://doi.org/10.5772/5618) · [arXiv](https://arxiv.org/abs/cs/0412052) · [Code](https://github.com/cyberbotics/webots) · [Project](https://cyberbotics.com/)
- **[FSR 2017]** [AirSim: High-Fidelity Visual and Physical Simulation for Autonomous Vehicles](https://doi.org/10.1007/978-3-319-67361-5_40) · [arXiv](https://arxiv.org/abs/1705.05065) · [Code](https://github.com/microsoft/AirSim) · [Project](https://microsoft.github.io/AirSim/)
- **[arXiv 2018]** [Unity: A General Platform for Intelligent Agents](https://arxiv.org/abs/1809.02627v2) · [Code](https://github.com/Unity-Technologies/ml-agents) · [Docs](https://unity-technologies.github.io/ml-agents/)
- **[IROS 2013]** [V-REP: A versatile and scalable robot simulation framework](https://doi.org/10.1109/iros.2013.6696520)

<a id="real-scene-based-simulators"></a>

### 7.1.2 Real-Scene Based Simulators

- **[RSS 2026]** [PolaRiS: Scalable Real-to-Sim Evaluations for Generalist Robot Policies](https://doi.org/10.15607/RSS.2026.XXII.062) · [arXiv](https://arxiv.org/abs/2512.16881)
- **[arXiv 2017]** [AI2-THOR: An Interactive 3D Environment for Visual AI](https://arxiv.org/abs/1712.05474v4) · [Code](https://github.com/allenai/ai2thor) · [Project](https://ai2thor.allenai.org/)
- **[3DV 2017]** [Matterport3D: Learning from RGB-D Data in Indoor Environments](https://doi.org/10.1109/3dv.2017.00081) · [arXiv](https://arxiv.org/abs/1709.06158) · [Project](https://niessner.github.io/Matterport/)
- **[CVPR 2018]** [VirtualHome: Simulating Household Activities via Programs](https://doi.org/10.1109/cvpr.2018.00886) · [arXiv](https://arxiv.org/abs/1806.07011) · [Code](https://github.com/xavierpuigf/virtualhome) · [Demo](https://colab.research.google.com/github/xavierpuigf/virtualhome/blob/master/demo/unity_demo.ipynb)
- **[ICCV 2019]** [Habitat: A Platform for Embodied AI Research](https://doi.org/10.1109/iccv.2019.00943) · [arXiv](https://arxiv.org/abs/1904.01201) · [Code](https://github.com/facebookresearch/habitat-lab) · [Project](https://aihabitat.org/)
- **[CVPR 2020]** [SAPIEN: A SimulAted Part-based Interactive ENvironment](https://doi.org/10.1109/cvpr42600.2020.01111) · [arXiv](https://arxiv.org/abs/2003.08515) · [Code](https://github.com/haosulab/SAPIEN) · [Docs](https://sapien-sim.github.io/docs/index.html)
- **[IROS 2021]** [iGibson 1.0: a Simulation Environment for Interactive Tasks in Large Realistic Scenes](https://doi.org/10.1109/iros51168.2021.9636667) · [arXiv](https://arxiv.org/abs/2012.02924) · [Code](https://github.com/StanfordVL/iGibson) · [Project](https://svl.stanford.edu/igibson/)
- **[CoRL 2021]** [iGibson 2.0: Object-Centric Simulation for Robot Learning of Everyday Household Tasks](https://proceedings.mlr.press/v164/li22b.html) · [arXiv](https://arxiv.org/abs/2108.03272) · [Code](https://github.com/StanfordVL/iGibson) · [Project](https://svl.stanford.edu/igibson/)
- **[NeurIPS 2021]** [ThreeDWorld: A Platform for Interactive Multi-Modal Physical Simulation](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/735b90b4568125ed6c3f678819b6e058-Abstract-round1.html) · [arXiv](https://arxiv.org/abs/2007.04954) · [Code](https://github.com/threedworld-mit/tdw) · [Tutorial](https://ocw.mit.edu/courses/res-9-008-brain-and-cognitive-sciences-computational-tutorials/pages/threedworld-tdw-tutorial/)
- **[NeurIPS 2022]** [ProcTHOR: Large-Scale Embodied AI Using Procedural Generation](https://doi.org/10.52202/068431-0433) · [arXiv](https://arxiv.org/abs/2206.06994) · [Code](https://github.com/allenai/procthor) · [Project](https://procthor.allenai.org/)
- **[ICML 2024]** [RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation](https://proceedings.mlr.press/v235/wang24cc.html) · [arXiv](https://arxiv.org/abs/2311.01455) · [Code](https://github.com/Genesis-Embodied-AI/RoboGen) · [Project](https://robogen-ai.github.io/)
- **[CVPR 2024]** [Holodeck: Language Guided Generation of 3D Embodied AI Environments](https://doi.org/10.1109/cvpr52733.2024.01536) · [arXiv](https://arxiv.org/abs/2312.09067) · [Code](https://github.com/allenai/Holodeck) · [Project](https://yueyang1996.github.io/holodeck/)
- **[CVPR 2024]** [PhyScene: Physically Interactable 3D Scene Synthesis for Embodied AI](https://doi.org/10.1109/cvpr52733.2024.01539) · [arXiv](https://arxiv.org/abs/2404.09465) · [Project](https://physcene.github.io/)
- **[ICML 2026]** [SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes](https://arxiv.org/abs/2602.09153)

<a id="domain-specific-simulators"></a>

### 7.1.3 Domain-Specific Simulators

#### Autonomous vehicles

- **[arXiv 2024]** [HUGSIM: A Real-Time, Photo-Realistic and Closed-Loop Simulator for Autonomous Driving](https://arxiv.org/abs/2412.01718)
- **[Web 2026]** [The Waymo World Model: A New Frontier For Autonomous Driving Simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)
- **[CoRL 2017]** [CARLA: An Open Urban Driving Simulator](https://proceedings.mlr.press/v78/dosovitskiy17a.html) · [arXiv](https://arxiv.org/abs/1711.03938) · [Code](https://github.com/carla-simulator/carla) · [Project](https://carla.org/)
- **[ITSC 2018]** [Microscopic Traffic Simulation using SUMO](https://doi.org/10.1109/itsc.2018.8569938) · [Code](https://github.com/eclipse-sumo/sumo) · [Project](https://eclipse.dev/sumo/)
- **[arXiv 2021]** [NuPlan: A closed-loop ML-based planning benchmark for autonomous vehicles](https://arxiv.org/abs/2106.11810v4) · [Code](https://github.com/motional/nuplan-devkit) · [Project](https://www.nuscenes.org/nuplan)
- **[NeurIPS 2023]** [Waymax: An Accelerated, Data-Driven Simulator for Large-Scale Autonomous Driving Research](https://doi.org/10.52202/075280-0339) · [arXiv](https://arxiv.org/abs/2310.08710) · [Code](https://github.com/waymo-research/waymax) · [Project](https://waymo.com/research/waymax/)

#### Non-visual and multimodal sensing

- **[IEEE RA-L 2022]** [TACTO: A Fast, Flexible, and Open-Source Simulator for High-Resolution Vision-Based Tactile Sensors](https://doi.org/10.1109/lra.2022.3146945) · [arXiv](https://arxiv.org/abs/2012.08456) · [Code](https://github.com/facebookresearch/tacto) · [Project](https://ai.meta.com/research/publications/tacto-a-fast-flexible-and-open-source-simulator-for-high-resolution-vision-based-tactile-sensors/)
- **[ECCV 2020]** [SoundSpaces: Audio-Visual Navigation in 3D Environments](https://doi.org/10.1007/978-3-030-58539-6_2) · [arXiv](https://arxiv.org/abs/1912.11474) · [Code](https://github.com/facebookresearch/sound-spaces) · [Project](https://soundspaces.org/)
- **[Software 2026]** [Wireless InSite](https://www.remcom.com/wireless-insite-propagation-software)
- **[ICC 2017]** [A novel millimeter-wave channel simulator and applications for 5G wireless communications](https://doi.org/10.1109/icc.2017.7996792) · [Project](https://wireless.engineering.nyu.edu/nyusim/)
- **[IPSN 2011]** [IMUSim: A Simulation Environment for Inertial Sensing Algorithm Design and Evaluation](https://ieeexplore.ieee.org/document/5779038) · [Code](https://github.com/martinling/imusim)
- **[arXiv 2025]** [The Sound of Simulation: Learning Multimodal Sim-to-Real Robot Policies with Generative Audio](https://arxiv.org/abs/2507.02864)
- **[arXiv 2026]** [Demo: Closed-Loop Sionna-Isaac Sim Co-Simulation Framework for Wireless-Aware Robot Navigation over ROS 2](https://arxiv.org/abs/2610.08618)

<a id="data-collection"></a>

## 7.2 Data Collection

- **[ICLR 2025]** [Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://arxiv.org/abs/2410.18647)
- **[arXiv 2026]** [HumanNet: Scaling Human-centric Video Learning to One Million Hours](https://arxiv.org/abs/2605.06747)
- **[RSS 2026]** [π⁎₀.₆: a VLA That Learns From Experience](https://doi.org/10.15607/RSS.2026.XXII.087) · [arXiv](https://arxiv.org/abs/2511.14759) · [Code](https://github.com/Physical-Intelligence/openpi) · [Project](https://www.pi.website/blog/pistar06)

<a id="real-world-robot-data-acquisition"></a>

### 7.2.1 Real-World Robot Data Acquisition

- **[arXiv 2026]** [Teleopit: A Full-Embodiment Humanoid Teleoperation System](https://arxiv.org/abs/2608.01834)
- **[CoRL 2024]** [Mobile ALOHA: Learning Bimanual Mobile Manipulation using Low-Cost Whole-Body Teleoperation](https://proceedings.mlr.press/v270/fu25b.html) · [arXiv](https://arxiv.org/abs/2401.02117) · [Code](https://github.com/MarkFzp/mobile-aloha) · [Project](https://mobile-aloha.github.io/)
- **[RSS 2024]** [Universal manipulation interface: In-the-wild robot teaching without in-the-wild robots](https://doi.org/10.15607/RSS.2024.XX.045) · [arXiv](https://arxiv.org/abs/2402.10329) · [Code](https://github.com/real-stanford/universal_manipulation_interface) · [Project](https://umi-gripper.github.io/)
- **[RSS 2023]** [AnyTeleop: A General Vision-Based Dexterous Robot Arm-Hand Teleoperation System](https://arxiv.org/abs/2307.04577) · [Project](https://www.dexhands.org/projects/anyteleop/)
- **[ICRA 2025]** [Human-Agent Joint Learning for Efficient Robot Manipulation Skill Acquisition](https://doi.org/10.1109/ICRA55743.2025.11127637) · [arXiv](https://arxiv.org/abs/2407.00299)
- **[ECCV 2026]** [Twin-DAgger: Synergizing Digital Twins and Human Corrections for Efficient Robot Manipulation](https://arxiv.org/abs/2612.33920)
- **[arXiv 2025]** [RoboCOIN: An Open-Sourced Bimanual Robotic Data Collection for Integrated Manipulation](https://arxiv.org/abs/2511.17441)
- **[arXiv 2026]** [Scalable Behavior Cloning with Open Data, Training, and Evaluation](https://arxiv.org/abs/2606.27375)
- **[RSS 2024]** [DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset](https://www.roboticsproceedings.org/rss20/p120.html) · [arXiv](https://arxiv.org/abs/2403.12945) · [Code](https://github.com/droid-dataset/droid) · [Project](https://droid-dataset.github.io/)
- **[ICRA 2024]** [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://doi.org/10.1109/ICRA57147.2024.10611477) · [arXiv](https://arxiv.org/abs/2310.08864) · [Project](https://robotics-transformer-x.github.io/)
- **[IROS 2025]** [AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems](https://doi.org/10.1109/IROS60139.2025.11247088) · [arXiv](https://arxiv.org/abs/2503.06669)
- **[arXiv 2024]** [All Robots in One: A New Standard and Unified Dataset for Versatile, General-Purpose Embodied Agents](https://arxiv.org/abs/2408.10899)
- **[CVPR 2020]** [GraspNet-1Billion: A Large-Scale Benchmark for General Object Grasping](https://doi.org/10.1109/cvpr42600.2020.01146) · [Code](https://github.com/graspnet/graspnet-baseline) · [Project](https://graspnet.net/)
- **[CVPR 2026]** [M³A Policy: Mutable Material Manipulation Augmentation Policy through Photometric Re-rendering](https://doi.org/10.1109/CVPRF71909.2026.00299) · [arXiv](https://arxiv.org/abs/2512.01446)

<a id="simulation-based-data-generation"></a>

### 7.2.2 Simulation-Based Data Generation

- **[arXiv 2026]** [MolmoB0T: Large-Scale Simulation Enables Zero-Shot Manipulation](https://arxiv.org/abs/2603.16861)
- **[CoRL 2021]** [CLIPort: What and Where Pathways for Robotic Manipulation](https://proceedings.mlr.press/v164/shridhar22a.html) · [arXiv](https://arxiv.org/abs/2109.12098) · [Code](https://github.com/cliport/cliport) · [Project](https://cliport.github.io/)
- **[CoRL 2021]** [Transporter Networks: Rearranging the Visual World for Robotic Manipulation](https://proceedings.mlr.press/v155/zeng21a.html) · [arXiv](https://arxiv.org/abs/2010.14406) · [Project](https://transporternets.github.io/)
- **[CVPR 2023]** [GAPartNet: Cross-Category Domain-Generalizable Object Perception and Manipulation via Generalizable and Actionable Parts](https://doi.org/10.1109/cvpr52729.2023.00684) · [arXiv](https://arxiv.org/abs/2211.05272) · [Code](https://github.com/PKU-EPIC/GAPartNet) · [Project](https://pku-epic.github.io/GAPartNet/)
- **[ECCV 2024]** [SemGrasp: Semantic Grasp Generation via Language Aligned Discretization](https://doi.org/10.1007/978-3-031-72627-9_7) · [arXiv](https://arxiv.org/abs/2404.03590)
- **[arXiv 2026]** [GN0: Toward a Unified Paradigm for Generation, Evaluation, and Policy Learning in Visual-Language Navigation](https://arxiv.org/abs/2606.03682)
- **[CVPR 2018]** [Vision-and-Language Navigation: Interpreting Visually-Grounded Navigation Instructions in Real Environments](https://doi.org/10.1109/cvpr.2018.00387) · [arXiv](https://arxiv.org/abs/1711.07280) · [Project](https://bringmeaspoon.org/)
- **[CVPR 2020]** [REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments](https://doi.org/10.1109/cvpr42600.2020.01000) · [Code](https://github.com/YuankaiQi/REVERIE)
- **[EMNLP 2020]** [Room-Across-Room: Multilingual Vision-and-Language Navigation with Dense Spatiotemporal Grounding](https://doi.org/10.18653/v1/2020.emnlp-main.356) · [arXiv](https://arxiv.org/abs/2010.07954)
- **[RSS 2025]** [NaVILA: Legged Robot Vision-Language-Action Model for Navigation](https://doi.org/10.15607/RSS.2025.XXI.018) · [arXiv](https://arxiv.org/abs/2412.04453)
- **[ICRA 2026]** [StreamVLN: Streaming Vision-and-Language Navigation via SlowFast Context Modeling](https://doi.org/10.1109/ICRA57385.2026.11696190) · [arXiv](https://arxiv.org/abs/2507.05240)
- **[arXiv 2026]** [ScheduleGen: Demonstration Generation via Skill Scheduling for Multi-Arm Imitation Learning](https://arxiv.org/abs/2610.39429)
- **[arXiv 2026]** [DemoStream: Batched Task-and-Motion-Plan Optimization for Automated Learning from Demonstration](https://arxiv.org/abs/2610.22020)
- **[CoRL 2023]** [MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations](https://proceedings.mlr.press/v229/mandlekar23a.html) · [arXiv](https://arxiv.org/abs/2310.17596) · [Code](https://github.com/NVlabs/mimicgen_environments) · [Project](https://mimicgen.github.io/)
- **[ICRA 2025]** [DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning](https://doi.org/10.1109/icra55743.2025.11127809) · [Code](https://github.com/NVlabs/dexmimicgen) · [Project](https://dexmimicgen.github.io/)
- **[ICLR 2024]** [GenSim: Generating Robotic Simulation Tasks via Large Language Models](https://arxiv.org/abs/2310.01361v2) · [Code](https://github.com/liruiw/GenSim) · [Project](https://gen-sim.github.io/)
- **[RSS 2024]** [RoboCasa: Large-Scale Simulation of Household Tasks for Generalist Robots](https://doi.org/10.15607/RSS.2024.XX.050) · [arXiv](https://arxiv.org/abs/2406.02523) · [Code](https://github.com/robocasa/robocasa) · [Project](https://robocasa.ai/)
- **[CoRL 2023]** [BEHAVIOR-1K: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation](https://proceedings.mlr.press/v205/li23a.html) · [arXiv](https://arxiv.org/abs/2403.09227) · [Code](https://github.com/StanfordVL/BEHAVIOR-1K) · [Project](https://behavior.stanford.edu/)

<a id="human-video-and-web-scale-data"></a>

### 7.2.3 Human Video and Web-Scale Data

- **[Journal of Artificial Intelligence Research 2025]** [Towards Generalist Robot Learning from Internet Video: A Survey](https://doi.org/10.1613/jair.1.17400)
- **[CoRL 2026]** [LAPT-Scale: Scaling Embodied Policies with Latent Action Pre-Training on Human Videos](https://arxiv.org/abs/2610.13732)
- **[ICLR 2026]** [EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video](https://arxiv.org/abs/2505.11709)
- **[CoRL 2026]** [EgoScale: Scaling Dexterous Manipulation with Diverse Egocentric Human Data](https://openreview.net/forum?id=WF4X17Al2r)
- **[CVPR 2022]** [Ego4D: Around the World in 3,000 Hours of Egocentric Video](https://doi.org/10.1109/cvpr52688.2022.01842) · [arXiv](https://arxiv.org/abs/2110.07058) · [Code](https://github.com/facebookresearch/Ego4d) · [Project](https://ego4d-data.org/)
- **[CVPR 2024]** [Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html) · [arXiv](https://arxiv.org/abs/2311.18259) · [Project](https://ego-exo4d-data.org/)
- **[International Journal of Computer Vision 2022]** [Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100](https://doi.org/10.1007/s11263-021-01531-2) · [arXiv](https://arxiv.org/abs/2006.13256) · [Project](https://epic-kitchens.github.io/2021)
- **[ICCV 2023]** [HoloAssist: an Egocentric Human Interaction Dataset for Interactive AI Assistants in the Real World](https://doi.org/10.1109/ICCV51070.2023.01854) · [arXiv](https://arxiv.org/abs/2309.17024) · [Project](https://holoassist.github.io/)
- **[ICCV 2017]** [The “Something Something” Video Database for Learning and Evaluating Visual Common Sense](https://doi.org/10.1109/iccv.2017.622) · [arXiv](https://arxiv.org/abs/1706.04261) · [Project](https://developer.qualcomm.com/software/ai-datasets/something-something)
- **[ICCV 2019]** [HowTo100M: Learning a Text-Video Embedding by Watching Hundred Million Narrated Video Clips](https://doi.org/10.1109/iccv.2019.00272) · [arXiv](https://arxiv.org/abs/1906.03327) · [Code](https://github.com/antoine77340/howto100m) · [Project](https://www.di.ens.fr/willow/research/howto100m/)
- **[CoRL 2023]** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://proceedings.mlr.press/v229/zitkovich23a.html) · [arXiv](https://arxiv.org/abs/2307.15818) · [Project](https://robotics-transformer2.github.io/) · [Blog](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- **[arXiv 2024]** [GR-2: A Generative Video-Language-Action Model with Web-Scale Knowledge for Robot Manipulation](https://arxiv.org/abs/2410.06158v1) · [Project](https://gr2-manipulation.github.io/)
- **[Computer Vision – ECCV 2026 2026]** [Fast SAM 3D Body: Accelerating SAM 3D Body for Real-Time Full-Body Human Mesh Recovery](https://doi.org/10.1007/978-3-032-37044-0_15) · [arXiv](https://arxiv.org/abs/2603.15603) · [Code](https://github.com/yangtiming/Fast-SAM-3D-Body) · [Project](https://yangtiming.github.io/Fast-SAM-3D-Body-Page/)

<a id="sim-to-real-training"></a>

## 7.3 Sim-to-Real Training

- **[RSS 2025]** [Sim-and-Real Co-Training: A Simple Recipe for Vision-Based Robotic Manipulation](https://doi.org/10.15607/rss.2025.xxi.109) · [arXiv](https://arxiv.org/abs/2503.24361)

<a id="domain-randomization"></a>

### 7.3.1 Domain Randomization

- **[ICLR 2022]** [Understanding Domain Randomization for Sim-to-real Transfer](https://arxiv.org/abs/2110.03239)
- **[IROS 2017]** [Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://doi.org/10.1109/iros.2017.8202133)
- **[IJRR 2020]** [Learning Dexterous In-Hand Manipulation](https://doi.org/10.1177/0278364919887447) · [arXiv](https://arxiv.org/abs/1808.00177) · [Project](https://openai.com/index/learning-dexterity/)
- **[CoRL 2018]** [Sim-to-real reinforcement learning for deformable object manipulation](https://proceedings.mlr.press/v87/matas18a.html)
- **[arXiv 2026]** [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888)
- **[ICLR 2027]** [HORIZON: Recoverable Physical-Domain Expansion for Policy Generalization](https://arxiv.org/abs/2606.05143)
- **[arXiv 2026]** [How Should a Simulation-to-Reality Transfer Budget Be Spent?](https://arxiv.org/abs/2606.22062)
- **[arXiv 2019]** [Solving Rubik's Cube with a Robot Hand](https://arxiv.org/abs/1910.07113) · [Project](https://openai.com/index/solving-rubiks-cube/)
- **[RSS 2019]** [BayesSim: Adaptive Domain Randomization Via Probabilistic Inference for Robotics Simulators](https://doi.org/10.15607/rss.2019.xv.029)
- **[Software 2025]** [Newton: GPU-accelerated physics simulation for robotics and simulation research](https://github.com/newton-physics/newton)
- **[arXiv 2024]** [Humanoid-Gym: Reinforcement Learning for Humanoid Robot with Zero-Shot Sim2Real Transfer](https://arxiv.org/abs/2404.05695)
- **[CoRR 2025]** [Isaac Lab: A GPU-Accelerated Simulation Framework for Multi-Modal Robot Learning](https://arxiv.org/abs/2511.04831v1)
- **[ICRA 2025]** [HOVER: Versatile Neural Whole-Body Controller for Humanoid Robots](https://doi.org/10.1109/icra55743.2025.11128549) · [Code](https://github.com/NVlabs/HOVER) · [Project](https://hover-versatile-humanoid.github.io/)

<a id="domain-adaptation"></a>

### 7.3.2 Domain Adaptation

- **[arXiv 2026]** [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](https://arxiv.org/abs/2610.09254)
- **[arXiv 2026]** [A Mechanistic Analysis of Sim-and-Real Co-Training in Generative Robot Policies](https://arxiv.org/abs/2604.13645)

#### Pixel-level adaptation

- **[CVPR 2017]** [Learning from Simulated and Unsupervised Images through Adversarial Training](https://doi.org/10.1109/cvpr.2017.241)
- **[ICCV 2017]** [Unpaired Image-to-Image Translation Using Cycle-Consistent Adversarial Networks](https://doi.org/10.1109/iccv.2017.244)
- **[CVPR 2020]** [RL-CycleGAN: Reinforcement Learning Aware Simulation-to-Real](https://doi.org/10.1109/cvpr42600.2020.01117)
- **[CVPR 2019]** [Sim-To-Real via Sim-To-Sim: Data-Efficient Robotic Grasping via Randomized-To-Canonical Adaptation Networks](https://doi.org/10.1109/cvpr.2019.01291)

#### Feature-level adaptation

- **[NeurIPS 2025]** [Generalizable Domain Adaptation for Sim-and-Real Policy Co-Training](https://arxiv.org/abs/2509.18631)
- **[arXiv 2026]** [BIFROST: Bridging Invariant Feature Representation for Observation-space Sim2Real Transfer](https://arxiv.org/abs/2607.01410)
- **[JMLR 2016]** [Domain-Adversarial Training of Neural Networks](https://jmlr.org/papers/v17/15-239.html)

#### Progressive and hybrid transfer

- **[ICRA 2018]** [Using Simulation and Domain Adaptation to Improve Efficiency of Deep Robotic Grasping](https://doi.org/10.1109/icra.2018.8460875)

<a id="system-identification"></a>

### 7.3.3 System Identification

- **[arXiv 2026]** [Informationally Decoupled Trajectory Design for Sim-to-Real System Identification](https://arxiv.org/abs/2610.10905)
- **[arXiv 2026]** [World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700)
- **[RSS 2017]** [Preparing for the Unknown: Learning a Universal Policy with Online System Identification](https://doi.org/10.15607/RSS.2017.XIII.048)
- **[IROS 2020]** [Sim2Real Transfer for Reinforcement Learning without Dynamics Randomization](https://doi.org/10.1109/IROS45743.2020.9341260)
- **[arXiv 2026]** [Same Physics, Different Gradients: A State-of-the-Art Report on Differentiable Physics Simulation](https://arxiv.org/abs/2611.12162)
- **[arXiv 2026]** [RigPI: Dynamic Parameter Identification of Rigid Body via VLM-Seeded Differentiable Simulation](https://arxiv.org/abs/2606.25212)
- **[ICML 2021]** [Efficient Differentiable Simulation of Articulated Bodies](https://proceedings.mlr.press/v139/qiao21a.html)
- **[RSS 2021]** [Fast and Feature-Complete Differentiable Physics Engine for Articulated Rigid Bodies with Contact Constraints](https://doi.org/10.15607/RSS.2021.XVII.034)
- **[arXiv 2026]** [Contact-UAN: Unsupervised Actuator Networks as a Residual World Model for Humanoid Control](https://arxiv.org/abs/2610.18991)

<a id="real2sim2real-pipelines"></a>

### 7.3.4 Real2Sim2Real Pipelines

- **[arXiv 2026]** [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930)
- **[arXiv 2026]** [SimFoundry: Modular and Automated Scene Generation for Policy Learning and Evaluation](https://arxiv.org/abs/2606.28276)
- **[CASE 2023]** [A Real2Sim2Real Method for Robust Object Grasping with Neural Surface Reconstruction](https://doi.org/10.1109/CASE56687.2023.10260554)
- **[ICRA 2025]** [RL-GSBridge: 3D Gaussian Splatting Based Real2Sim2Real Method for Robotic Manipulation Learning](https://doi.org/10.1109/ICRA55743.2025.11128103) · [arXiv](https://arxiv.org/abs/2409.20291)
- **[ICRA 2026]** [Re³Sim: Generating High-Fidelity Simulation Data via 3D-Photorealistic Real-to-Sim for Robotic Manipulation](https://doi.org/10.1109/ICRA57385.2026.11695858) · [arXiv](https://arxiv.org/abs/2502.08645)
- **[arXiv 2025]** [GaussGym: An Open-Source Real-to-Sim Framework for Learning Locomotion from Pixels](https://arxiv.org/abs/2510.15352)
- **[arXiv 2026]** [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144)

<a id="real-world-adaptation-and-fine-tuning"></a>

### 7.3.5 Real-World Adaptation and Fine-Tuning

- **[arXiv 2026]** [Beyond Domain Randomization: Real-World Policy Adaptation in Learned Dynamics for Legged Robots](https://arxiv.org/abs/2611.30784)

#### Online adaptation

- **[CoRL 2025]** [LocoFormer: Generalist Locomotion via Long-context Adaptation](https://arxiv.org/abs/2509.23745)
- **[CoRL 2026]** [Scouting the Dynamics Gap: Test-Time Policy Adaptation via Action-Outcome Feedback](https://arxiv.org/abs/2609.36107)
- **[RSS 2021]** [RMA: Rapid Motor Adaptation for Legged Robots](https://doi.org/10.15607/RSS.2021.XVII.011) · [Paper](https://www.roboticsproceedings.org/rss17/p011.html) · [arXiv](https://arxiv.org/abs/2107.04034) · [Project](https://ashish-kmr.github.io/rma-legged-robots/)

#### Real-world fine-tuning

- **[arXiv 2026]** [Learning While Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies](https://arxiv.org/abs/2605.00416)
- **[arXiv 2026]** [Find Something You Can't Do: Agentic Real-World Reinforcement Learning for Self-Improving VLA Models](https://arxiv.org/abs/2609.32069)
- **[ICRA 2024]** [Robot fine-tuning made easy: Pre-training rewards and policies for autonomous real-world reinforcement learning](https://doi.org/10.1109/icra57147.2024.10610421)
- **[ICLR Workshop 2025]** [Policy Agnostic RL: Offline RL and Online RL Fine-Tuning of Any Class and Backbone](https://arxiv.org/abs/2412.06685)
- **[ICRA 2026]** [RM-RL: Role-Model Reinforcement Learning for Precise Robot Manipulation](https://doi.org/10.1109/ICRA57385.2026.11696065)
- **[CoRL 2024]** [TRANSIC: Sim-to-Real Policy Transfer by Learning from Online Correction](https://proceedings.mlr.press/v270/jiang25a.html)
- **[ECCV 2026]** [Domain Arithmetic: One-Shot VLA Adaptation under Environmental Shifts](https://arxiv.org/abs/2607.00666)
- **[arXiv 2026]** [BORA: Bridging Offline Reinforcement Learning and Online Residual Adaptation for Real-World Dexterous VLA Models](https://arxiv.org/abs/2605.30226)
- **[CoRL 2020]** [Meta-World: A Benchmark and Evaluation for Multi-Task and Meta Reinforcement Learning](https://proceedings.mlr.press/v100/yu20a.html) · [arXiv](https://arxiv.org/abs/1910.10897) · [Code](https://github.com/Farama-Foundation/Metaworld) · [Project](https://meta-world.github.io/)

<a id="world-model-assisted-training"></a>

### 7.3.6 World-Model-Assisted Training

- **[arXiv 2026]** [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080)

#### Imagined rollouts

- **[ICLR 2020]** [Dream to Control: Learning Behaviors by Latent Imagination](https://openreview.net/forum?id=S1lOTC4tDS) · [Code](https://github.com/google-research/dreamer) · [Project](https://dreamrl.github.io/)
- **[Nature 2025]** [Mastering diverse control tasks through world models](https://doi.org/10.1038/s41586-025-08744-2)
- **[arXiv 2025]** [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527)
- **[ICLR 2024]** [TD-MPC2: Scalable, Robust World Models for Continuous Control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html)
- **[arXiv 2026]** [URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.29055)

#### Video generation

- **[ICLR 2026]** [Ctrl-World: A Controllable Generative World Model for Robot Manipulation](https://arxiv.org/abs/2510.10125)
- **[arXiv 2025]** [WMPO: World Model-based Policy Optimization for Vision-Language-Action Models](https://arxiv.org/abs/2511.09515)
- **[ICLR 2024]** [Learning Interactive Real-World Simulators](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c4d66eae503694424123b93ac0fbaf17-Abstract-Conference.html)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)

#### Model-based planning and safety

- **[arXiv 2026]** [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735)
- **[arXiv 2026]** [JEPA-Shield: Safe Diffusion Planning with Latent World Models via Conformal Shielding](https://arxiv.org/abs/2611.29609)
- **[ICCV 2025]** [IRASim: A Fine-Grained World Model for Robot Manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Zhu_IRASim_A_Fine-Grained_World_Model_for_Robot_Manipulation_ICCV_2025_paper.html) · [Project](https://gen-irasim.github.io/)
- **[arXiv 2024]** [MuDreamer: Learning Predictive World Models without Reconstruction](https://arxiv.org/abs/2405.15083)

<a id="validation-and-benchmarks"></a>

## 7.4 Validation and Benchmarks

- **[CoRL 2025]** [RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies](https://arxiv.org/abs/2506.18123)
- **[arXiv 2026]** [RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild](https://arxiv.org/abs/2611.02497)

<a id="simulation-benchmarks"></a>

### 7.4.1 Simulation Benchmarks

- **[ICLR 2026]** [RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://arxiv.org/abs/2603.04356)
- **[arXiv 2026]** [NavSafe-∞: Benchmarking Closed-Loop Driving Safety in Photorealistic Environments](https://arxiv.org/abs/2609.26618)
- **[arXiv 2026]** [LADDER: A Long-Horizon Robot Manipulation Benchmark](https://arxiv.org/abs/2610.18053)
- **[IEEE RA-L 2020]** [RLBench: The Robot Learning Benchmark & Learning Environment](https://doi.org/10.1109/LRA.2020.2974707) · [arXiv](https://arxiv.org/abs/1909.12271) · [Code](https://github.com/stepjam/RLBench) · [Project](https://sites.google.com/view/rlbench)
- **[IEEE RA-L 2022]** [CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks](https://doi.org/10.1109/lra.2022.3180108) · [arXiv](https://arxiv.org/abs/2112.03227) · [Code](https://github.com/mees/calvin) · [Project](https://lukashermann.github.io/publication/calvin/)
- **[NeurIPS 2021]** [ManiSkill: Generalizable Manipulation Skill Benchmark with Large-Scale Demonstrations](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/eda80a3d5b344bc40f3bc04f65b7a357-Abstract-round2.html) · [arXiv](https://arxiv.org/abs/2107.14483) · [Code](https://github.com/haosulab/ManiSkill) · [Project](https://maniskill.ai/)
- **[CVPR 2020]** [ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks](https://doi.org/10.1109/cvpr42600.2020.01075) · [arXiv](https://arxiv.org/abs/1912.01734) · [Code](https://github.com/askforalfred/alfred) · [Project](https://askforalfred.com/)
- **[CVPR 2018]** [Embodied Question Answering](https://doi.org/10.1109/cvpr.2018.00008) · [arXiv](https://arxiv.org/abs/1711.11543) · [Code](https://github.com/facebookresearch/EmbodiedQA) · [Project](https://embodiedqa.org/)
- **[CVPR 2020]** [nuScenes: A Multimodal Dataset for Autonomous Driving](https://doi.org/10.1109/cvpr42600.2020.01164) · [arXiv](https://arxiv.org/abs/1903.11027) · [Code](https://github.com/nutonomy/nuscenes-devkit) · [Project](https://www.nuscenes.org/)
- **[CVPR 2020]** [Scalability in Perception for Autonomous Driving: Waymo Open Dataset](https://doi.org/10.1109/cvpr42600.2020.00252) · [arXiv](https://arxiv.org/abs/1912.04838) · [Code](https://github.com/waymo-research/waymo-open-dataset) · [Project](https://waymo.com/open/)

<a id="real-world-validation-protocols"></a>

### 7.4.2 Real-World Validation Protocols

- **[Annu. Rev. Control Robot. Auton. Syst. 2026]** [The Reality Gap in Robotics: Challenges, Solutions, and Best Practices](https://doi.org/10.1146/annurev-control-031924-100130) · [arXiv](https://arxiv.org/abs/2510.20808)
- **[RSS 2025]** [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://doi.org/10.15607/RSS.2025.XXI.066) · [arXiv](https://arxiv.org/abs/2502.01143) · [Code](https://github.com/LeCAR-Lab/ASAP) · [Project](https://agile.human2humanoid.com/)
- **[RSS 2024]** [Reconciling Reality through Simulation: A Real-to-Sim-to-Real Approach for Robust Manipulation](https://www.roboticsproceedings.org/rss20/p015.pdf)

<a id="digital-twin"></a>
<a id="digital-twins"></a>

## 7.5 Digital Twins

<a id="concept-and-architecture"></a>

### 7.5.1 Concept and Architecture

- **[Transdisciplinary Perspectives on Complex Systems 2017]** [Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems](https://doi.org/10.1007/978-3-319-38756-7_4)
- **[IEEE Access 2017]** [Digital Twin Shop-Floor: A New Shop-Floor Paradigm Towards Smart Manufacturing](https://doi.org/10.1109/access.2017.2756069)
- **[arXiv 2026]** [Integrating Machine Learning and Uncertainty Quantification for Real-Time Decision-Making in Digital Twins: A System-Centric Review and Perspective](https://arxiv.org/abs/2611.04269)
- **[ICRA 2026]** [GaussTwin: Unified Simulation and Correction with Gaussian Splatting for Robotic Digital Twins](https://arxiv.org/abs/2603.05108)

<a id="role-in-pai-development"></a>

### 7.5.2 Role in PAI Development

- **[Journal of Manufacturing Systems 2021]** [Review of digital twin about concepts, technologies, and industrial applications](https://doi.org/10.1016/j.jmsy.2020.06.017)
- **[arXiv 2026]** [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](https://arxiv.org/abs/2612.12095)
- **[IEEE Access 2020]** [Digital Twin: Values, Challenges and Enablers From a Modeling Perspective](https://doi.org/10.1109/access.2020.2970143)
- **[Software 2023]** [NVIDIA Omniverse Platform](https://www.nvidia.com/en-us/omniverse/) · [Code](https://github.com/NVIDIA-Omniverse)

<a id="from-offline-simulation-to-online-synchronization"></a>

### 7.5.3 From Offline Simulation to Online Synchronization

- **[ICRA 2026]** [Real-is-Sim: Bridging the Sim-to-Real Gap with a Dynamic Digital Twin](https://doi.org/10.1109/ICRA57385.2026.11697400) · [arXiv](https://arxiv.org/abs/2504.03597)
- **[IEEE RA-L 2027]** [SyncTwin: Fast Digital Twin Construction and Synchronization for Safe Robotic Manipulation](https://doi.org/10.1109/LRA.2026.3752338) · [arXiv](https://arxiv.org/abs/2601.09920)
- **[Nature Computational Science 2021]** [A probabilistic graphical model foundation for enabling predictive digital twins at scale](https://doi.org/10.1038/s43588-021-00069-0)

<a id="future-directions-deployment"></a>

## 7.6 Future Direction

Vary the simulated conditions, calibrate the model against measurements, and test the resulting policy on hardware. Measurements from deployment can guide the next training cycle.

<a id="further-reading-7"></a>

## Further reading

- **[arXiv 2024]** [ALOHA 2: An Enhanced Low-Cost Hardware for Bimanual Teleoperation](https://arxiv.org/abs/2405.02292) · [Code](https://github.com/tonyzhaozh/aloha) · [Project](https://aloha-2.github.io/)

---

[↑ Contents](#table-of-contents) · [All sections](README.md#table-of-contents) · [Next → §8 Applications of Physical AI](README.md#applications)
