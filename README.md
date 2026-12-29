<div align="center">

# Physical AI: A Comprehensive Survey of Enabling Technologies From A Systems Perspective

[![Website](https://img.shields.io/badge/Website-Link-0A66C2.svg)](https://seit.egr.msu.edu/pai-survey/) [![GitHub](https://img.shields.io/badge/GitHub-Repo-181717.svg?logo=github)](https://github.com/seitlab/awesome-pai)

<p align="center">
  Shengding Liu<sup>1,*</sup>,
  Zhanwei Zhang<sup>1,*</sup>,
  Yudi Lin<sup>2,*</sup>,
  Zhiying Li<sup>1</sup>,
  Ruxin Lin<sup>1</sup>,
  Xiaoqun Liu<sup>1</sup>,<br>
  Khang Nguyen<sup>1</sup>,
  Ziran Gao<sup>1</sup>,
  Guopeng Liao<sup>3</sup>,
  Jingxiang Mo<sup>4</sup>,
  Linshan Jiang<sup>2</sup>,
  Jianfei Yang<sup>2</sup>,<br>
  Osher Azulay<sup>5</sup>,
  Stella X. Yu<sup>5</sup>,
  Philip S. Yu<sup>6</sup>,
  Qiben Yan<sup>1,†</sup>
</p>

<p align="center">
  <sup>1</sup>Michigan State University,
  <sup>2</sup>Nanyang Technological University,
  <sup>3</sup>Meta,<br>
  <sup>4</sup>Gradient Robotics,
  <sup>5</sup>University of Michigan,
  <sup>6</sup>University of Illinois Chicago<br>
  <sup>*</sup>Equal Contribution &nbsp;&nbsp;
  <sup>†</sup>Corresponding Author
</p>

</div>

**Awesome-PAI** collects papers, code, datasets, and simulators for our physical AI survey. We trace the links between **perception**, **cognition**, and **actuation** across the physical and digital worlds.

## Table of Contents

The ten sections cover **842 distinct references**. Each work appears once per section that cites it. *Further reading* lists additional resources from the original collection.

| § | Survey section | Topics |
| ---: | --- | --- |
| 1 | **[Introduction](#introduction)** | [Three-layer architecture](#introduction) · [Industrial systems](#industrial-systems-and-platforms) · [Surveys and perspectives](#surveys-and-perspectives) |
| 2 | **[Foundations of Physical AI](#foundations-of-physical-ai)** | [Taxonomy](#foundations-of-physical-ai) · [Architecture](#pai-system-architecture) · [PAI, embodied AI, and agentic AI](#pai-eai-and-agentic-ai) |
| 3 | **[Embodiments and System Substrates](#embodiments)** | [Robots](#robots) · [Autonomous vehicles](#autonomous-vehicles) · [Smart edge systems](#smart-edge-systems) |
| 4 | **[Physical Perception](#physical-perception)** | [Modalities](#perception-modalities) · [Physics-informed methods](#physics-informed-perception) · [Data-driven methods](#data-driven-perception) · [Generative methods](#generative-perception) · [Sensor fusion](#sensor-fusion-and-multimodal-perception) · [Tasks](#perception-tasks) · [Future directions](#future-directions-perception) |
| 5 | **[Physical Cognition](#physical-cognition)** | [State representation](#state-representation-and-abstraction) · [World models](#world-models) · [Reasoning and planning](#reasoning-and-planning) · [VLA models](#vision-language-action-and-action-representations) · [Memory](#memory) · [Alignment](#alignment) · [Future directions](#future-directions-cognition) |
| 6 | **[Physical Actuation and Execution](#physical-actuation-and-execution)** | [Actuators and end-effectors](#actuators-and-end-effectors) · [Control](#physical-control) · [Closed-loop execution](#closed-loop-execution-and-interaction) · [Future directions](#future-directions-actuation) |
| 7 | **[Building PAI](#building-pai)** | [Simulation platforms](#simulation-platforms) · [Data collection](#data-collection) · [Sim-to-real training](#sim-to-real-training) · [Validation and benchmarks](#validation-and-benchmarks) · [Digital twins](#digital-twins) · [Future directions](#future-directions-deployment) |
| 8 | **[Applications of Physical AI](#applications)** | [Manufacturing and logistics](#manufacturing-and-logistics) · [Mobility](#autonomous-mobility) · [Assistance and healthcare](#assistance-and-healthcare) · [Extreme environments](#extreme-environments-and-high-risk-operations) · [Space](#space-infrastructure) · [General-purpose PAI](#toward-general-purpose-pai) |
| 9 | **[Challenges and Research Frontiers](#challenges)** | [Integration](#interdisciplinary-integration) · [Co-design](#hardware-software-co-design) · [Multimodal grounding](#multi-modal-grounding-and-robustness) · [Training](#learning-and-training) · [Transfer](#generalization-and-transferability) · [Dexterity](#manipulation-and-dexterity) · [Privacy, security, and safety](#privacy-security-and-safety) |
| 10 | **[Conclusion](#conclusion)** | [Citation](#citation) · [Contributing](#contributing) · [Acknowledgements](#acknowledgements) |

---

<a id="introduction"></a>

## 1. Introduction

A warehouse robot estimates the pose of an item, plans a grasp, and closes its gripper. The next observation tells it whether to lift the item or try again.

<p align="center">
  <a href="figures/architecture.png"><img src="figures/architecture.png" width="445" alt="Perception, cognition, and actuation form a feedback loop between the digital and physical worlds."></a>
</p>

### Physical AI and related fields

- **[Journal of Artificial Intelligence Research 2025]** [Agentic Large Language Models, a Survey](https://doi.org/10.1613/jair.1.18675)
- **[ICLR 2025]** [PhysBench: Benchmarking and Enhancing Vision-Language Models for Physical World Understanding](https://arxiv.org/abs/2501.16411)
- **[Nature Machine Intelligence 2020]** [Skills for physical artificial intelligence](https://doi.org/10.1038/s42256-020-00258-y)
- **[arXiv 2026]** [Physical AI: A Survey of Models, Learning, Systems, and Open Challenges](https://arxiv.org/abs/2610.21171)
- **[arXiv 2026]** [Physical AI: Concepts, Techniques, and Challenges](https://arxiv.org/abs/2610.27045)

### Industrial systems and platforms

- **[Keynote 2025]** [GTC Keynote with NVIDIA CEO Jensen Huang](https://www.rev.com/transcripts/gtc-keynote-with-nvidia-ceo-jensen-huang)
- **[Web 2025]** [Transforming the physical world with AI: the next frontier in intelligent automation](https://aws.amazon.com/blogs/machine-learning/transforming-the-physical-world-with-ai-the-next-frontier-in-intelligent-automation/)
- **[arXiv 2025]** [Stow: Robotic Packing of Items into Fabric Pods](https://arxiv.org/abs/2505.04572)
- **[arXiv 2025]** [DeepFleet: Multi-Agent Foundation Models for Mobile Robots](https://arxiv.org/abs/2508.08574)
- **[Web 2024]** [Siemens & PhysicsX collaborate to build AI-based deep physics simulation](https://news.siemens.com/en-us/siemens-physicsx/)
- **[The Economic Times 2026]** [Arm launches “Physical AI” unit, joining rush to robotics by tech and automakers](https://economictimes.indiatimes.com/tech/artificial-intelligence/arm-launches-physical-ai-unit-joining-rush-to-robotics-by-tech-and-automakers/articleshow/126405615.cms)
- **[Web 2025]** [What is Physical AI?](https://www.nvidia.com/en-us/glossary/generative-physical-ai/)

### Learning and interacting with the physical world

- **[arXiv 2026]** [Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation](https://arxiv.org/abs/2610.38266)
- **[arXiv 2026]** [An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond](https://arxiv.org/abs/2609.24170)
- **[ICRA 2026]** [OmniVLA: Physically-Grounded Multimodal VLA with Unified Multi-Sensor Perception for Robotic Manipulation](https://arxiv.org/abs/2511.01210)
- **[arXiv 2023]** [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774v6)
- **[CVPR Workshops 2025]** [A Survey of State of the Art Large Vision Language Models: Alignment, Benchmark, Evaluations and Challenges](https://doi.org/10.1109/CVPRW67362.2025.00147) · [arXiv](https://arxiv.org/abs/2501.02189)
- **[IEEE TPAMI 2024]** [Vision-Language Models for Vision Tasks: A Survey](https://doi.org/10.1109/tpami.2024.3369699)
- **[NeurIPS 2018]** [Recurrent World Models Facilitate Policy Evolution](https://proceedings.neurips.cc/paper/2018/hash/2de5d16682c3c35007e4e92982f1a2ba-Abstract.html) · [Code](https://github.com/hardmaru/WorldModelsExperiments) · [Project](https://worldmodels.github.io/)
- **[arXiv 2025]** [World Models in Artificial Intelligence: Sensing, Learning, and Reasoning Like a Child](https://arxiv.org/abs/2503.15168v1)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)
- **[CoRL 2022]** [DayDreamer: World Models for Physical Robot Learning](https://proceedings.mlr.press/v205/wu23c.html) · [Code](https://github.com/danijar/daydreamer) · [Project](https://www.escontrela.me/daydreamer/)
- **[CoRL 2026]** [MobiAgent: Dual-Loop Recursive Policy Self-Improvement for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2610.03476)

### Surveys and perspectives

- **[IEEE TNNLS 2026]** [A Survey on Vision-Language-Action Models for Embodied AI](https://doi.org/10.1109/TNNLS.2025.3650584) · [arXiv](https://arxiv.org/abs/2405.14093)
- **[IEEE Access 2025]** [Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications](https://doi.org/10.1109/ACCESS.2025.3609980)
- **[IEEE TETCI 2022]** [A Survey of Embodied AI: From Simulators to Research Tasks](https://doi.org/10.1109/tetci.2022.3141105)
- **[arXiv 2025]** [A Survey: Learning Embodied Intelligence from Physical Simulators and World Models](https://arxiv.org/abs/2507.00917v3) · [Code](https://github.com/NJU3DV-LoongGroup/Embodied-World-Models-Survey)
- **[IEEE/ASME T-Mech 2025]** [Aligning Cyber Space With Physical World: A Comprehensive Survey on Embodied AI](https://doi.org/10.1109/tmech.2025.3574943) · [arXiv](https://arxiv.org/abs/2407.06886) · [Code](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List)
- **[IEEE Internet of Things Journal 2026]** [A Comprehensive Review of Generative Physical Artificial Intelligence](https://doi.org/10.1109/JIOT.2026.3671268)
- **[arXiv 2025]** [Generative Physical AI in Vision: A Survey](https://arxiv.org/abs/2501.10928v2)
- **[Machine Learning for Computational Science and Engineering 2026]** [Physical AI: bridging the sim-to-real divide toward embodied, ethical, and autonomous intelligence](https://doi.org/10.1007/s44379-025-00050-y)
- **[IEEE TPAMI 2026]** [Aligning Perception, Reasoning, Modeling and Interaction: A Survey on Physical AI](https://doi.org/10.1109/TPAMI.2026.3703038) · [arXiv](https://arxiv.org/abs/2510.04978) · [Code](https://github.com/AI4Phys/Awesome-AI-for-Physics)
- **[Annu. Rev. Control Robot. Auton. Syst. 2026]** [The Reality Gap in Robotics: Challenges, Solutions, and Best Practices](https://doi.org/10.1146/annurev-control-031924-100130) · [arXiv](https://arxiv.org/abs/2510.20808)
- **[Neurocomputing 2027]** [Large Model Empowered Embodied AI: A Survey on Decision-Making and Embodied Learning](https://doi.org/10.1016/j.neucom.2026.135458) · [arXiv](https://arxiv.org/abs/2508.10399)

[↑ Contents](#table-of-contents)

<a id="foundations-of-physical-ai"></a>

## 2. Foundations of Physical AI

The survey identifies four properties of physical AI (PAI). A system closes the perception–cognition–actuation loop, interacts with the physical world, accounts for physical constraints, and can adapt through feedback after deployment.

<p align="center">
  <a href="figures/taxonomy.png"><img src="figures/taxonomy.png" width="850" alt="Survey taxonomy linking the three layers to embodiments, simulation, deployment, applications, and research challenges."></a>
</p>

<a id="pai-system-architecture"></a>

### 2.1 PAI System Architecture

- **[ICRA 2025]** [Beyond Sight: Finetuning Generalist Robot Policies with Heterogeneous Sensors via Language Grounding](https://doi.org/10.1109/ICRA55743.2025.11127987)
- **[arXiv 2026]** [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080)
- **[arXiv 2026]** [World Models for Embodied Intelligence: From Plausible to Controllable to Actionable](https://arxiv.org/abs/2609.16697)
- **[IROS 2026]** [VLSA: Vision-Language-Action Models with Plug-and-Play Safety Constraint Layer](https://doi.org/10.1109/IROS61738.2026.11777618) · [arXiv](https://arxiv.org/abs/2512.11891)
- **[arXiv 2026]** [EmbodiX: Robot morphology bridges task intent and robot-native action for embodied intelligence](https://arxiv.org/abs/2612.07456)
- **[arXiv 2026]** [When Delay Meets Drift: Physical Safety of Robot Foundation Models Is a Cross-Layer Problem](https://arxiv.org/abs/2611.02101)
- **[RSS 2025]** [Sim-and-Real Co-Training: A Simple Recipe for Vision-Based Robotic Manipulation](https://doi.org/10.15607/rss.2025.xxi.109) · [arXiv](https://arxiv.org/abs/2503.24361)
- **[arXiv 2026]** [Grounding Sim-to-Real Generalization in Robotic Manipulation: An Empirical Study with Vision-Language-Action Models](https://arxiv.org/abs/2603.22876)

<a id="pai-eai-and-agentic-ai"></a>

### 2.2 Conceptual Relationship among PAI, EAI, and Agentic AI

- **[Artificial Life 2005]** [The Development of Embodied Cognition: Six Lessons from Babies](https://doi.org/10.1162/1064546053278973)
- **[Technologies 2026]** [Physical AI: A Data-Driven Survey of Foundations, Technologies, and Applications](https://doi.org/10.3390/technologies14090588)
- **[ICLR 2026]** [RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://arxiv.org/abs/2603.04356)
- **[arXiv 2026]** [Embodied First Exam](https://arxiv.org/abs/2611.12177)
- **[IEEE Access 2025]** [Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications](https://doi.org/10.1109/ACCESS.2025.3609980)
- **[ICRA 2026]** [OmniVLA: Physically-Grounded Multimodal VLA with Unified Multi-Sensor Perception for Robotic Manipulation](https://arxiv.org/abs/2511.01210)
- **[arXiv 2026]** [The Evolution of Tool Use in LLM Agents: From Single-Tool Call to Multi-Tool Orchestration](https://arxiv.org/abs/2603.22862)
- **[Transactions on Machine Learning Research 2026]** [A Survey of Agentic Reasoning for Large Language Models: Towards Recursively Self-Improving and Collective Agents](https://arxiv.org/abs/2601.12538)
- **[arXiv 2026]** [RoboARCade: Benchmarking Agentic Robot Control](https://arxiv.org/abs/2611.08209)
- **[arXiv 2026]** [Towards Trustworthy Physical Intelligence: From Theory to Practice Across Life Cycle](https://arxiv.org/abs/2607.22877)
- **[ICML 2025]** [Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models](https://proceedings.mlr.press/v267/shi25d.html)
- **[arXiv 2026]** [What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents](https://arxiv.org/abs/2606.10267)

[↑ Contents](#table-of-contents)

<a id="embodiments"></a>

## 3. Physical AI Embodiments and System Substrates

A robot arm acts through its joints, a vehicle through steering and braking, and a smart building through connected devices. Each embodiment determines what the system can sense and how it can act.

<p align="center">
  <a href="figures/embodiments.png"><img src="figures/embodiments.png" width="850" alt="Examples of manipulators, mobile robots, autonomous vehicles, smart buildings, and wearables."></a>
</p>

<a id="robots"></a>

### 3.1 Robots

- **[IEEE RAM 2024]** [The Franka Emika Robot: A Standard Platform in Robotics Research](https://doi.org/10.1109/MRA.2024.3451788)
- **[CoRL 2024]** [Mobile ALOHA: Learning Bimanual Mobile Manipulation using Low-Cost Whole-Body Teleoperation](https://proceedings.mlr.press/v270/fu25b.html) · [arXiv](https://arxiv.org/abs/2401.02117) · [Code](https://github.com/MarkFzp/mobile-aloha) · [Project](https://mobile-aloha.github.io/)
- **[Science Robotics 2026]** [Agile perceptive multiskill locomotion for quadrupedal robots in the wild](https://doi.org/10.1126/scirobotics.adz7397) · [arXiv](https://arxiv.org/abs/2607.13579)
- **[Science Robotics 2026]** [Bridging vision-language reasoning and learned control for legged navigation in the wild](https://doi.org/10.1126/scirobotics.aee1549) · [arXiv](https://arxiv.org/abs/2611.25215)
- **[Web 2026]** [Unitree Go2: New Creature of Embodied AI](https://www.unitree.com/go2)
- **[Web 2026]** [Unitree G1 Humanoid Robot](https://www.unitree.com/g1)
- **[Web 2026]** [MetaFly by Bionic Bird - The first insect drone able to fly!](https://www.bionicbird.com/world/shop/metafly/?v=0b3b97fa6688)

<a id="autonomous-vehicles"></a>

### 3.2 Autonomous Vehicles

- **[Web 2025]** [Apollo Go – Autonomous Ride-Hailing Service](https://ir.baidu.com/baidu-general-business)
- **[Web 2026]** [Baidu Announces Third Quarter 2026 Results](https://ir.baidu.com/news-releases/news-release-details/baidu-announces-third-quarter-2026-results/)
- **[Web 2026]** [Safety Impact (data through September 2026)](https://waymo.com/safety/impact/)
- **[Web 2021]** [How Meituan is redefining food delivery in China with drones](https://techcrunch.com/2021/12/29/meituan-food-drone-delivery-china/)

<a id="smart-edge-systems"></a>

### 3.3 Smart Edge Systems

- **[Proceedings of the IEEE 2019]** [Edge Intelligence: Paving the Last Mile of Artificial Intelligence With Edge Computing](https://doi.org/10.1109/JPROC.2019.2918951)
- **[ACM Computing Surveys 2026]** [Network Edge Inference for Large Language Models: Principles, Techniques, and Opportunities](https://doi.org/10.1145/3809166) · [arXiv](https://arxiv.org/abs/2604.22906)
- **[CCWC 2026]** [Large Language Model Deployment on Resource-Constrained Edge Devices: A Practitioner's Survey](https://doi.org/10.1109/CCWC67433.2026.11393769) · [arXiv](https://arxiv.org/abs/2611.09075)
- **[arXiv 2026]** [What changes after deployment? A survey on On-device Learning in TinyML](https://arxiv.org/abs/2605.31226)
- **[Web 2026]** [A Smarter Home App, Built Around You](https://home.google.com/us/about-google-home?hl=en)
- **[Web 2026]** [Google updates Gemini for Home with AI-powered camera automations](https://www.engadget.com/2182342/google-updates-gemini-for-home-with-ai-powered-camera-automations/)
- **[arXiv 2026]** [Embodied AI in 6G Networks: From Intelligent Connectivity to Physical Intelligence](https://arxiv.org/abs/2606.20592)
- **[Web 2026]** [Transform Your Wireless Network With AI-RAN](https://www.nvidia.com/en-us/industries/telecommunications/ai-ran/)
- **[arXiv 2026]** [Smart Glasses for Ubiquitous Computing: A Layered Survey and the Road Ahead](https://arxiv.org/abs/2611.23534)
- **[Web 2026]** [Meta Ray-Ban Display](https://www.meta.com/ai-glasses/meta-ray-ban-display/)
- **[Web 2025]** [Apple debuts Apple Watch Series 11, featuring groundbreaking health insights](https://www.apple.com/newsroom/2025/09/apple-debuts-apple-watch-series-11-featuring-groundbreaking-health-insights/)
- **[Nature 2025]** [A generic non-invasive neuromotor interface for human-computer interaction](https://doi.org/10.1038/s41586-025-09255-w)
- **[Web 2025]** [OpenAI Hardware Partnership: Impact on E-Commerce](https://eva.guru/blog/openai-ai-hardware-transform-ecommerce/)

[↑ Contents](#table-of-contents)

<a id="1-physical-perception"></a>
<a id="4-physical-perception-in-pai"></a>
<a id="physical-perception"></a>

## 4. Physical Perception

The choice of sensor determines what a system can observe. This section follows signals from their physical origin through estimation and fusion to the perception of objects, scenes, and people.

[Browse §4 on its own](Physical%20Perception.md) · 185 survey references

<p align="center">
  <a href="figures/perception.png"><img src="figures/perception.png" width="850" alt="Wireless, acoustic, visual, tactile, and other signals support object, scene, and human perception."></a>
</p>

<a id="perception-modalities"></a>

### 4.1 Perception Modalities

#### Optical

- **[MobiCom 2022]** [MobiDepth: Real-Time Depth Estimation Using On-Device Dual Cameras](https://doi.org/10.1145/3495243.3560517)
- **[MobiCom 2023]** [MobiSpectral: Hyperspectral Imaging on Mobile Devices](https://doi.org/10.1145/3570361.3613296)
- **[MobiSys 2025]** [MobiChem: A Ubiquitous Smartphone-Based Toolkit for Practical Fruit Monitoring and Analysis](https://doi.org/10.1145/3711875.3729135)
- **[MobiCom 2026]** [Detecting Liquid Food Adulteration with Mobile Hyperspectral Analysis based on RGB Camera](https://doi.org/10.1145/3795866.3796676)
- **[MobiCom 2026]** [When Mobile ToF Meets Micro-Vibration: Multi-Point kHz-Frequency Sensing using Laser Speckle](https://doi.org/10.1145/3795866.3796680)

#### Acoustic

- **[IMWUT 2022]** [Enabling Contact-free Acoustic Sensing under Device Motion](https://doi.org/10.1145/3550329)
- **[SenSys 2025]** [RAM-Hand: Robust Acoustic Multi-Hand Pose Reconstruction Using a Microphone Array](https://doi.org/10.1145/3715014.3722055)
- **[MobiSys 2026]** [Phonotonos: Through-Skin Ultrasonic Blood Flow Sensing Using Smartphones](https://doi.org/10.1145/3745756.3809246)
- **[MobiSys 2026]** [ZA-SLAM: Leveraging Vision-Language Model for Zero-Shot Acoustic SLAM](https://doi.org/10.1145/3745756.3809218)

#### Tactile

- **[Frontiers in Robotics and AI 2022]** [Tactile Sensing for Minimally Invasive Surgery: Conventional Methods and Potential Emerging Tactile Technologies](https://doi.org/10.3389/frobt.2021.705662)
- **[UIST 2024]** [HandPad: Make Your Hand an On-the-go Writing Pad via Human Capacitance](https://doi.org/10.1145/3654777.3676328)
- **[MobiCom 2026]** [MoiréSkin: Ultra-Sensitive Sensor-Actuator Visuo-Tactile Skin using Moiré Patterns](https://doi.org/10.1145/3795866.3844463)
- **[arXiv 2026]** [N₀-Foundation: Towards the Age of Tactile Intelligence](https://arxiv.org/abs/2608.29601)

#### RF

- **[MobiCom 2021]** [Millimetro: mmWave retro-reflective tags for accurate, long range localization](https://doi.org/10.1145/3447993.3448627)
- **[MobiCom 2024]** [Around the Corner mmWave Imaging in Practical Environments](https://doi.org/10.1145/3636534.3690671)
- **[SenSys 2025]** [Proteus: Enhanced mmWave Leaf Wetness Detection with Cross-Modality Knowledge Transfer](https://doi.org/10.1145/3715014.3722052)
- **[MobiSys 2026]** [MuPose: Breaking the Scalability Barrier of mmWave Multi-User Pose Estimation in the Wild](https://doi.org/10.1145/3745756.3809227)

#### Thermal

- **[IMWUT 2023]** [FeverPhone: Accessible Core-Body Temperature Sensing for Fever Monitoring Using Commodity Smartphones](https://doi.org/10.1145/3580850)
- **[IPSN 2020]** [LOCI: Privacy-aware, Device-free, Low-power Localization of Multiple Persons using IR Sensors](https://doi.org/10.1109/ipsn48710.2020.00018)
- **[CHI 2023]** [HotFoot: Foot-Based User Identification Using Thermal Imaging](https://doi.org/10.1145/3544548.3580924)
- **[MobiSys 2026]** [TIPS: Thermal Image based Plastics Sorting](https://doi.org/10.1145/3745756.3809202)
- **[MobiCom 2026]** [TAP3D: Thermal-Assisted 3D Human Point Clouds](https://doi.org/10.1145/3795866.3844491)

#### Magnetic

- **[IMWUT 2024]** [MagDesk: Interactive Tabletop Workspace Based on Passive Magnetic Tracking](https://doi.org/10.1145/3699756)
- **[MobiCom 2023]** [Magnetic Backscatter for In-body Communication and Localization](https://doi.org/10.1145/3570361.3613301)
- **[MobiCom 2022]** [Automatic calibration of magnetic tracking](https://doi.org/10.1145/3495243.3567653)
- **[MobiCom 2024]** [Polaris: Accurate, Vision-free Fiducials for Mobile Robots with Magnetic Constellation](https://doi.org/10.1145/3636534.3690711)
- **[IMWUT 2023]** [MagDot: Drift-free, wearable joint angle tracking at low cost](https://doi.org/10.1145/3631423)
- **[SenSys 2026]** [MagTach: Non-Intrusive Long-Range Magnetic Tachometry via Harmonic-Aware Inductive Sensing](https://doi.org/10.1145/3774906.3802772)
- **[arXiv 2026]** [A Tightly Coupled Magnetic-Inertial SLAM System for Field Robots](https://arxiv.org/abs/2611.03106)

#### Inertial

- **[ACM TOCHI 2023]** [SparseIMU: Computational Design of Sparse IMU Layouts for Sensing Fine-grained Finger Microgestures](https://doi.org/10.1145/3569894)
- **[UIST 2023]** [SmartPoser: Arm Pose Estimation with a Smartphone and Smartwatch Using UWB and IMU Data](https://doi.org/10.1145/3586183.3606821)
- **[IMWUT 2023]** [Optimization-Free Test-Time Adaptation for Cross-Person Activity Recognition](https://doi.org/10.1145/3631450)
- **[IMWUT 2023]** [SF-Adapter: Computational-Efficient Source-Free Domain Adaptation for Human Activity Recognition](https://doi.org/10.1145/3631428)
- **[MobiCom 2026]** [ViPoser: Sparse-IMU Based Human Pose Estimation with Distilled Vision Foundation Priors](https://doi.org/10.1145/3795866.3844462)
- **[MobiSys 2026]** [Physical Self-Supervised Learning: IMU Sensing without Manual Labels](https://doi.org/10.1145/3745756.3809252)

#### Sensing across modalities

- **[ICRA 2026]** [OmniVLA: Physically-Grounded Multimodal VLA with Unified Multi-Sensor Perception for Robotic Manipulation](https://arxiv.org/abs/2511.01210)
- **[arXiv 2025]** [Wave-Former: Through-Occlusion 3D Reconstruction via Wireless Shape Completion](https://arxiv.org/abs/2511.14152)
- **[arXiv 2026]** [Learning Physical Interaction: A Survey of Tactile- and Force-aware Robot Learning](https://arxiv.org/abs/2608.07558)
- **[NeurIPS 2026]** [MITO: A Millimeter-Wave Dataset and Simulator for Non-Line-of-Sight Perception](https://openreview.net/forum?id=hJlnaYhXuZ)

[↑ Contents](#table-of-contents)

<a id="physics-informed-perception"></a>

### 4.2 Physics-Informed Perception

<a id="signal-propagation-modeling"></a>

#### 4.2.1 Signal Propagation Modeling

- **[MobiCom 2026]** [XRLoc3D: Single UWB Receiver Array for Real-Time 3D Localization](https://doi.org/10.1145/3795866.3844454)
- **[SenSys 2026]** [Millimeter-Scale Absolute Carrier Phase-Based Localization in Multi-Band Systems](https://doi.org/10.1145/3774906.3800494)
- **[MobiCom 2020]** [Voice localization using nearby wall reflections](https://doi.org/10.1145/3372224.3380884)
- **[SenSys 2024]** [Locating Your Smart Devices with a Single Speaker](https://doi.org/10.1145/3666025.3699320)
- **[MobiSys 2024]** [Enabling 6D Pose Tracking on Your Acoustic Devices](https://doi.org/10.1145/3643832.3661875)
- **[MobiSys 2023]** [Hawkeye: Hectometer-range Subcentimeter Localization for Large-scale mmWave Backscatter](https://doi.org/10.1145/3581791.3596869)
- **[MobiCom 2025]** [Scalable and Low Power Localization for Underwater Robots](https://doi.org/10.1145/3680207.3765265)

<a id="phase-and-frequency-dynamics-modeling"></a>

#### 4.2.2 Phase and Frequency Dynamics Modeling

- **[SenSys 2026]** [GigaFlex: Contactless Monitoring of Muscle Vibrations During Exercise with a Chaos-Inspired Radar](https://doi.org/10.1145/3774906.3802776)
- **[MobiCom 2020]** [mmVib: micrometer-level vibration measurement with mmwave radar](https://doi.org/10.1145/3372224.3419202)
- **[MobiSys 2023]** [DF-Sense: Multi-user Acoustic Sensing for Heartbeat Monitoring with Dualforming](https://doi.org/10.1145/3581791.3596867)
- **[arXiv 2026]** [RT-VSS: In-House Ray Tracing for Vital Signs Sensing in FR3 Band](https://arxiv.org/abs/2609.15310)
- **[IPSN 2023]** [Platypus: Sub-mm Micro-Displacement Sensing with Passive Millimeter-wave Tags As “Phase Carriers”](https://doi.org/10.1145/3583120.3586965)
- **[IPSN 2023]** [Addressing Practical Challenges in Acoustic Sensing To Enable Fast Motion Tracking](https://doi.org/10.1145/3583120.3586954)

<a id="physical-interaction-and-transduction-modeling"></a>

#### 4.2.3 Physical Interaction and Transduction Modeling

- **[MobiSys 2026]** [Surface Characterization with mmWave Signals](https://doi.org/10.1145/3745756.3809230)
- **[SenSys 2026]** [Towards Practical Bi-Static Polarimetric Imaging Using Commodity mmWave Radars for Material Sensing](https://doi.org/10.1145/3774906.3800470)
- **[MobiCom 2023]** [AgriTera: Accurate Non-Invasive Fruit Ripeness Sensing via Sub-Terahertz Wireless Signals](https://doi.org/10.1145/3570361.3613275)
- **[MobiCom 2024]** [Fine-grained Textile Moisture Sensing with Commodity UWB](https://doi.org/10.1145/3636534.3690679)
- **[MobiSys 2025]** [Non-Line-of-Sight 3D Object Reconstruction via mmWave Surface Normal Estimation](https://doi.org/10.1145/3711875.3729138)
- **[NSDI 2021]** [WiForce: Wireless Sensing and Localization of Contact Forces on a Space Continuum](https://www.usenix.org/conference/nsdi21/presentation/gupta)
- **[MobiCom 2026]** [RF-LEGO: Modularized Signal Processing-Deep Learning Co-Design for RF Sensing via Deep Unrolling](https://doi.org/10.1145/3795866.3796683)

<a id="data-driven-perception"></a>

### 4.3 Data-Driven Perception

<a id="task-specific-discriminative-perception"></a>

#### 4.3.1 Task-Specific Discriminative Perception

- **[IMWUT 2020]** [DeepRange: Acoustic ranging via deep learning](https://doi.org/10.1145/3432195)
- **[SenSys 2022]** [SiFall: Practical online fall detection with RF sensing](https://doi.org/10.1145/3560905.3568517)
- **[MobiSys 2023]** [mm3DFace: Nonintrusive 3D Facial Reconstruction Leveraging mmWave Signals](https://doi.org/10.1145/3581791.3596839)
- **[arXiv 2026]** [RaSTAR: Joint Multi-Person Tracking and Interaction-Aware Activity Recognition in Motion with mmWave Radar](https://arxiv.org/abs/2612.11655)
- **[MobiCom 2020]** [Towards 3D human pose construction using wifi](https://doi.org/10.1145/3372224.3380900)
- **[SenSys 2023]** [Egocentric Human Pose Estimation using Head-mounted mmWave Radar](https://doi.org/10.1145/3625687.3625799)
- **[SenSys 2025]** [Improving mmWave based Hand Hygiene Monitoring through Beam Steering and Combining Techniques](https://doi.org/10.1145/3715014.3722085)
- **[SenSys 2026]** [Towards Generalizable Wireless Sensing Models via Pre-training on Multi-Source Datasets](https://doi.org/10.1145/3774906.3802759)

<a id="data-efficient-perception"></a>

#### 4.3.2 Data-Efficient Perception

- **[arXiv 2025]** [Scale What Counts, Mask What Matters: Evaluating Foundation Models for Zero-Shot Cross-Domain Wi-Fi Sensing](https://arxiv.org/abs/2511.18792)
- **[MobiCom 2022]** [Cosmo: contrastive fusion learning with small data for multimodal human activity recognition](https://doi.org/10.1145/3495243.3560519)
- **[MobiCom 2024]** [ADMarker: A Multi-Modal Federated Learning System for Monitoring Digital Biomarkers of Alzheimer's Disease](https://doi.org/10.1145/3636534.3649370)
- **[SenSys 2025]** [mmET: mmWave Radar-Based Eye Tracking on Smart Glasses](https://doi.org/10.1145/3715014.3722050)
- **[MobiCom 2026]** [Breaking Coordinate Overfitting: Geometry-Aware WiFi Sensing for Cross-Layout 3D Pose Estimation](https://doi.org/10.1145/3795866.3796697)
- **[SenSys 2020]** [RF-net: A unified meta-learning framework for RF-enabled one-shot human activity recognition](https://doi.org/10.1145/3384419.3430735)
- **[SenSys 2021]** [OneFi: One-Shot Recognition for Unseen Gesture via COTS WiFi](https://doi.org/10.1145/3485730.3485936)
- **[SenSys 2023]** [Construct 3D Hand Skeleton with Commercial WiFi](https://doi.org/10.1145/3625687.3625812)
- **[SenSys 2024]** [BSENSE: In-vehicle Child Detection and Vital Sign Monitoring with a Single mmWave Radar and Synthetic Reflectors](https://doi.org/10.1145/3666025.3699352)

<a id="generative-perception"></a>

### 4.4 Generative Perception

- **[arXiv 2026]** [Foundation Models Defining A New Era In Sensor-based Human Activity Recognition: A Survey And Outlook](https://arxiv.org/abs/2604.02711)

<a id="semantic-world-understanding"></a>

#### 4.4.1 Semantic World Understanding

- **[arXiv 2026]** [Beyond Omni: A Unified MLLM for Embodied Sensory Understanding](https://arxiv.org/abs/2610.26751)
- **[Findings of ACL 2024]** [Penetrative AI: Making LLMs Comprehend the Physical World](https://doi.org/10.18653/v1/2024.findings-acl.437)
- **[HotMobile 2025]** [ContextLLM: Meaningful Context Reasoning from Multi-Sensor and Multi-Device Data Using LLMs](https://doi.org/10.1145/3708468.3711892)
- **[UbiComp/ISWC Adjunct 2025]** [LLaSA: A Sensor-Aware LLM for Natural Language Reasoning of Human Activity from IMU Data](https://doi.org/10.1145/3714394.3756187) · [arXiv](https://arxiv.org/abs/2406.14498)
- **[NeurIPS 2025]** [HoloLLM: Multisensory Foundation Model for Language-Grounded Human Sensing and Reasoning](https://doi.org/10.52202/085713-2464)
- **[IEEE TMC 2026]** [TENT: Connect Language Models with IoT Sensors for Zero-Shot Activity Recognition](https://doi.org/10.1109/tmc.2025.3650710)
- **[MobiSys 2025]** [High-resolution mmWave Imaging using Metasurface and Diffusion](https://doi.org/10.1145/3711875.3729162)
- **[CVPR 2024]** [DiffusionPoser: Real-Time Human Motion Reconstruction From Arbitrary Sparse Sensors Using Autoregressive Diffusion](https://doi.org/10.1109/cvpr52733.2024.00243)
- **[ECCV 2024]** [Diffusion Model is a Good Pose Estimator from 3D RF-Vision](https://arxiv.org/abs/2403.16198)
- **[arXiv 2026]** [Teaching Foundation Models to Read mmWave: Pose-Guided Kinematic Representation for Human Behavior Understanding](https://arxiv.org/abs/2608.04127)

<a id="sensor-grounded-reasoning"></a>

#### 4.4.2 Sensor-grounded Reasoning

- **[arXiv 2026]** [TRACE-TS: Attribution-Grounded and Traceable Sensor-Language Reasoning for Human Activity Understanding](https://arxiv.org/abs/2608.00200)
- **[FMSys 2024]** [HARGPT: Are LLMs Zero-Shot Human Activity Recognizers?](https://doi.org/10.1109/fmsys62467.2024.00011) · [Code](https://github.com/aiot-lab/HARGPT)
- **[SenSys-ML 2024]** [LLMSense: Harnessing LLMs for High-level Reasoning Over Spatiotemporal Sensor Traces](https://doi.org/10.1109/SenSys-ML62579.2024.00007) · [arXiv](https://arxiv.org/abs/2403.19857)
- **[EMNLP 2025]** [RAVEN: Query-Guided Representation Alignment for Question Answering over Audio, Video, Embedded Sensors, and Natural Language](https://doi.org/10.18653/v1/2025.emnlp-main.96)
- **[IMWUT 2025]** [SensorChat: Answering Qualitative and Quantitative Questions during Long-term Multimodal Sensor Interactions](https://doi.org/10.1145/3749496)
- **[Patterns 2026]** [IoT-LLM: A framework for enhancing large language model reasoning from real-world sensor data](https://doi.org/10.1016/j.patter.2025.101429)
- **[HumanSys 2026]** [RadarAgent: Agentic Tool Utilization for Radar-to-Language Understanding](https://arxiv.org/abs/2612.32980)

<a id="sensor-data-synthesis"></a>

#### 4.4.3 Sensor Data Synthesis

- **[arXiv 2026]** [VSMP-IMU: Video-Grounded Semantic Motion Programs for Sensor-Aware Synthetic IMU Generation](https://arxiv.org/abs/2608.05782)
- **[IMWUT 2024]** [IMUGPT 2.0: Language-Based Cross Modality Transfer for Sensor-Based Human Activity Recognition](https://doi.org/10.1145/3678545)
- **[CVPR 2022]** [High-Resolution Image Synthesis with Latent Diffusion Models](https://doi.org/10.1109/cvpr52688.2022.01042)
- **[MobiCom 2024]** [RF-Diffusion: Radio Signal Generation via Time-Frequency Diffusion](https://doi.org/10.1145/3636534.3649348)
- **[SenSys 2023]** [RF Genesis: Zero-Shot Generalization of mmWave Sensing through Simulation-Based Data Synthesis and Generative Diffusion Models](https://doi.org/10.1145/3625687.3625798)
- **[IEEE Access 2023]** [Synthetic ECG Signal Generation Using Probabilistic Diffusion Models](https://doi.org/10.1109/access.2023.3296542)
- **[ICASSP 2025]** [RF Distillation Diffusion Model: An Efficient RFF Data Augmentation Method](https://doi.org/10.1109/icassp49660.2025.10889299)
- **[Computer Vision – ECCV 2026 2026]** [HybridSim: A Physics-Learning Hybrid Digital Twin for mmWave Human Sensing](https://arxiv.org/abs/2607.15806)

<a id="sensor-fusion-and-multimodal-perception"></a>

### 4.5 Sensor Fusion and Multimodal Perception

- **[arXiv 2025]** [A survey of multi-sensor fusion perception for embodied AI: Background, methods, challenges and prospects](https://arxiv.org/abs/2506.19769)
- **[arXiv 2022]** [Multi-modal sensor fusion for auto driving perception: A survey](https://arxiv.org/abs/2202.02703)
- **[arXiv 2025]** [Forging Spatial Intelligence: A Roadmap of Multi-Modal Data Pre-Training for Autonomous Systems](https://arxiv.org/abs/2512.24385)

<a id="architectural-fusion-strategies"></a>

#### 4.5.1 Architectural Fusion Strategies

- **[CVPR 2018]** [PointFusion: Deep Sensor Fusion for 3D Bounding Box Estimation](https://doi.org/10.1109/cvpr.2018.00033)
- **[CVPR 2020]** [PointPainting: Sequential Fusion for 3D Object Detection](https://doi.org/10.1109/cvpr42600.2020.00466)
- **[NeurIPS 2021]** [Multimodal Virtual Point 3D Detection](https://proceedings.neurips.cc/paper_files/paper/2021/hash/895daa408f494ad58006c47a30f51c1f-Abstract.html)
- **[CVPR 2022]** [DeepFusion: LiDAR-Camera Deep Fusion for Multi-Modal 3D Object Detection](https://doi.org/10.1109/cvpr52688.2022.01667)
- **[CVPR 2021]** [PointAugmenting: Cross-Modal Augmentation for 3D Object Detection](https://doi.org/10.1109/cvpr46437.2021.01162)
- **[WACV 2021]** [CenterFusion: Center-Based Radar and Camera Fusion for 3D Object Detection](https://doi.org/10.1109/WACV48630.2021.00157)
- **[IROS 2018]** [Joint 3D Proposal Generation and Object Detection from View Aggregation](https://doi.org/10.1109/iros.2018.8594049)
- **[CVPR 2022]** [TransFusion: Robust LiDAR-Camera Fusion for 3D Object Detection with Transformers](https://doi.org/10.1109/cvpr52688.2022.00116)
- **[ICRA 2019]** [MVX-Net: Multimodal VoxelNet for 3D Object Detection](https://doi.org/10.1109/ICRA.2019.8794195)
- **[ECCV 2018]** [Deep Continuous Fusion for Multi-Sensor 3D Object Detection](https://openaccess.thecvf.com/content_ECCV_2018/html/Ming_Liang_Deep_Continuous_Fusion_ECCV_2018_paper.html) · [Paper](https://www.ecva.net/papers/eccv_2018/papers_ECCV/html/Ming_Liang_Deep_Continuous_Fusion_ECCV_2018_paper.php)
- **[CVPR 2017]** [Multi-View 3D Object Detection Network for Autonomous Driving](https://doi.org/10.1109/CVPR.2017.691)
- **[CVPR 2018]** [Frustum PointNets for 3D Object Detection from RGB-D Data](https://openaccess.thecvf.com/content_cvpr_2018/papers/Qi_Frustum_PointNets_for_CVPR_2018_paper.pdf) · [arXiv](https://arxiv.org/abs/1711.08488)
- **[IROS 2019]** [Frustum convnet: Sliding frustums to aggregate local point-wise features for amodal 3d object detection](https://doi.org/10.1109/IROS40897.2019.8968513)
- **[arXiv 2026]** [TacVLA: Contact-Aware Tactile Fusion for Robust Vision-Language-Action Manipulation](https://arxiv.org/abs/2603.12665)
- **[ICRA 2026]** [Multi-Modal Manipulation via Multi-Modal Policy Consensus](https://doi.org/10.1109/ICRA57385.2026.11697268) · [arXiv](https://arxiv.org/abs/2509.23468)

<a id="cross-modal-association-and-robustness"></a>

#### 4.5.2 Cross-Modal Association and Robustness

- **[SenSys 2026]** [mTrack: Enabling Long-Term Mouse Social Behavior Analysis through RFID-Vision Hybrid Tracking](https://doi.org/10.1145/3774906.3800473)
- **[arXiv 2026]** [Can BEV Perception Gracefully Degrade under Sensor Failures?](https://arxiv.org/abs/2605.30983)
- **[IPSN 2022]** [Vi-Fi: Associating Moving Subjects across Vision and Wireless Sensors](https://doi.org/10.1109/ipsn54338.2022.00024)
- **[IPSN 2023]** [CMA: Cross-Modal Association Between Wearable and Structural Vibration Signal Segments for Indoor Occupant Sensing](https://doi.org/10.1145/3583120.3586960)
- **[SenSys 2024]** [Mission: mmWave Radar Person Identification with RGB Cameras](https://doi.org/10.1145/3666025.3699340)
- **[MobiSys 2021]** [Low-latency speculative inference on distributed multi-modal data streams](https://doi.org/10.1145/3458864.3467884)
- **[SenSys 2023]** [XGait: Cross-Modal Translation via Deep Generative Sensing for RF-based Gait Recognition](https://doi.org/10.1145/3625687.3625792)
- **[IPSN 2022]** [VMA: Domain Variance- and Modality-Aware Model Transfer for Fine-Grained Occupant Activity Recognition](https://doi.org/10.1109/ipsn54338.2022.00028)
- **[MobiCom 2021]** [RFID and camera fusion for recognition of human-object interactions](https://doi.org/10.1145/3447993.3483244)
- **[arXiv 2026]** [SARFusion: Scene-Aware Routing Fusion for Robust Camera-LiDAR 3D Object Detection](https://arxiv.org/abs/2609.29235)
- **[Computer Vision – ECCV 2026 2026]** [RAF: Reliability-Aware Fusion of Camera, LiDAR, and 4D RADAR for Robust 3D Object Detection in Adverse Weather](https://arxiv.org/abs/2607.04587)

<a id="spatiotemporal-collaborative-and-foundation-model-fusion"></a>

#### 4.5.3 Spatiotemporal, Collaborative, and Foundation-Model Fusion

- **[arXiv 2026]** [Multi-Agent Embodied Autonomous Driving (MAEAD): From V2X Information Exchange to Shared World Models](https://arxiv.org/abs/2606.13840)
- **[arXiv 2026]** [ViCo3D: Empowering LiDAR-based Collaborative 3D Object Detection with Vision Foundation Models](https://arxiv.org/abs/2607.12959)
- **[ECCV 2020]** [V2VNet: Vehicle-to-Vehicle Communication for Joint Perception and Prediction](https://doi.org/10.1007/978-3-030-58536-5_36)
- **[CoRL 2022]** [CoBEVT: Cooperative Bird's Eye View Semantic Segmentation with Sparse Transformers](https://proceedings.mlr.press/v205/xu23a.html)
- **[ICCV 2023]** [HM-ViT: Hetero-Modal Vehicle-to-Vehicle Cooperative Perception with Vision Transformer](https://openaccess.thecvf.com/content/ICCV2023/html/Xiang_HM-ViT_Hetero-Modal_Vehicle-to-Vehicle_Cooperative_Perception_with_Vision_Transformer_ICCV_2023_paper.html) · [arXiv](https://arxiv.org/abs/2304.10628) · [Code](https://github.com/XHwind/HM-ViT)
- **[CVPR 2020]** [When2com: Multi-Agent Perception via Communication Graph Grouping](https://doi.org/10.1109/cvpr42600.2020.00416)
- **[ICRA 2020]** [Who2com: Collaborative Perception via Learnable Handshake Communication](https://doi.org/10.1109/icra40945.2020.9197364)
- **[BMVC 2026]** [ExQuery: Explicit Structured Query Priors for Temporal 3D Object Detection](https://arxiv.org/abs/2611.09527)
- **[IEEE TPAMI 2025]** [BEVFormer: Learning Bird’s-Eye-View Representation From LiDAR-Camera via Spatiotemporal Transformers](https://doi.org/10.1109/TPAMI.2024.3515454)
- **[ICCV 2023]** [Exploring Object-Centric Temporal Modeling for Efficient Multi-View 3D Object Detection](https://doi.org/10.1109/iccv51070.2023.00335)
- **[arXiv 2023]** [Sparse4D v3: Advancing End-to-End 3D Detection and Tracking](https://arxiv.org/abs/2311.11722)
- **[CVPR 2023]** [Planning-oriented Autonomous Driving](https://openaccess.thecvf.com/content/CVPR2023/html/Hu_Planning-Oriented_Autonomous_Driving_CVPR_2023_paper.html) · [arXiv](https://arxiv.org/abs/2212.10156) · [Code](https://github.com/OpenDriveLab/UniAD)
- **[arXiv 2023]** [FusionAD: Multi-Modality Fusion for Prediction and Planning Tasks of Autonomous Driving](https://arxiv.org/abs/2308.01006)
- **[CVPR 2024]** [RCBEVDet: Radar-Camera Fusion in Bird's Eye View for 3D Object Detection](https://doi.org/10.1109/CVPR52733.2024.01414)
- **[arXiv 2026]** [OmniSenMo: A Unified Multisensory Language Model for Generalizable Human Motion Estimation, Understanding, and Prediction](https://arxiv.org/abs/2611.30176)
- **[ECCV 2024]** [DriveLM: Driving with Graph Visual Question Answering](https://doi.org/10.1007/978-3-031-72943-0_15) · [arXiv](https://arxiv.org/abs/2312.14150)
- **[AAAI 2025]** [LiDAR-LLM: Exploring the Potential of Large Language Models for 3D LiDAR Understanding](https://doi.org/10.1609/aaai.v39i9.33001)
- **[ICLR 2025]** [X-Fi: A Modality-Invariant Foundation Model for Multimodal Human Sensing](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f25602918e8a0d0c86e3c752ecfbbaa1-Abstract-Conference.html)
- **[NeurIPS 2023]** [MM-Fi: Multi-Modal Non-Intrusive 4D Human Dataset for Versatile Wireless Sensing](https://doi.org/10.52202/075280-0822)
- **[Patterns 2023]** [SenseFi: A library and benchmark on deep-learning-empowered WiFi human sensing](https://doi.org/10.1016/j.patter.2023.100703)

<a id="perception-tasks"></a>

### 4.6 Perception Tasks

<a id="object-perception"></a>

#### 4.6.1 Object Perception

- **[NeurIPS 2025]** [Towards 3D Objectness Learning in an Open World](https://arxiv.org/abs/2510.17686)
- **[CVPR 2022]** [Multimodal Material Segmentation](https://doi.org/10.1109/cvpr52688.2022.01918)
- **[arXiv 2026]** [Efficient mmWave Perception for Through-Occlusion Robotic Retrieval](https://arxiv.org/abs/2612.16163)
- **[MobiSys 2023]** [Contactless Material Identification with Millimeter Wave Vibrometry](https://doi.org/10.1145/3581791.3596850)
- **[ICLR 2026]** [RF-MatID: Dataset and Benchmark for Radio Frequency Material Identification](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d2eb69b5b07dd88e8dd86f1cb4e059db-Abstract-Conference.html)
- **[IoTDI 2021]** [milliEye: A Lightweight mmWave Radar and Camera Fusion System for Robust Object Detection](https://doi.org/10.1145/3450268.3453532)
- **[SenSys 2021]** [RFusion: Robotic Grasping via RF-Visual Sensing and Learning](https://doi.org/10.1145/3485730.3485944)
- **[arXiv 2026]** [GaMi: Geometry-Agnostic Material Identification via Cross-Modal Subtractive Disentanglement](https://arxiv.org/abs/2605.30818)

<a id="scene-perception"></a>

#### 4.6.2 Scene Perception

- **[NeurIPS 2025]** [VGGT-SLAM: Dense RGB SLAM Optimized on the SL(4) Manifold](https://arxiv.org/abs/2505.12549)
- **[Entropy 2023]** [A Survey on Deep Learning Based Segmentation, Detection and Classification for 3D Point Clouds](https://doi.org/10.3390/e25040635)
- **[Communications of the ACM 2022]** [NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis](https://doi.org/10.1145/3503250)
- **[ACM Transactions on Graphics 2023]** [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://doi.org/10.1145/3592433)
- **[CVPR 2024]** [PhyScene: Physically Interactable 3D Scene Synthesis for Embodied AI](https://doi.org/10.1109/cvpr52733.2024.01539) · [arXiv](https://arxiv.org/abs/2404.09465) · [Project](https://physcene.github.io/)
- **[ECCV 2024]** [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://doi.org/10.1007/978-3-031-72624-8_4) · [arXiv](https://arxiv.org/abs/2311.16038) · [Code](https://github.com/wzzheng/OccWorld) · [Project](https://wzzheng.net/OccWorld/)
- **[CVPR 2020]** [REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments](https://doi.org/10.1109/cvpr42600.2020.01000) · [Code](https://github.com/YuankaiQi/REVERIE)
- **[ICML 2026]** [Future Dynamic 3D Reconstruction: Toward 3D World Modeling with Disentangled Ego-Motion](https://arxiv.org/abs/2606.18250)
- **[MobiCom 2024]** [Enabling Visual Recognition at Radio Frequency](https://doi.org/10.1145/3636534.3649369)
- **[MobiCom 2022]** [VIPS: Real-Time Perception Fusion for Infrastructure-Assisted Autonomous Driving](https://doi.org/10.1145/3495243.3560539)
- **[SenSys 2024]** [Boosting Collaborative Vehicular Perception on the Edge with Vehicle-to-Vehicle Communication](https://doi.org/10.1145/3666025.3699328)
- **[IEEE Vehicular Technology Magazine 2025]** [Generative Artificial Intelligence-Enhanced MultiModal Semantic Communication in Internet of Vehicles: System Design and Methodologies](https://doi.org/10.1109/MVT.2025.3545399) · [arXiv](https://arxiv.org/abs/2409.15642)

<a id="human-perception"></a>

#### 4.6.3 Human Perception

- **[CVPR 2025]** [DynPose: Largely Improving the Efficiency of Human Pose Estimation by a Simple Dynamic Framework](https://doi.org/10.1109/cvpr52734.2025.00116)
- **[CVPR 2023]** [SVFormer: Semi-supervised Video Transformer for Action Recognition](https://doi.org/10.1109/cvpr52729.2023.01804)
- **[arXiv 2026]** [mmHRI: Towards Privacy-Preserving Human-Robot Interaction with Millimeter-Wave Radar](https://arxiv.org/abs/2609.34220)
- **[MobiCom 2023]** [AccessWear: Making Smartphone Applications Accessible to Blind Users](https://doi.org/10.1145/3570361.3592495)
- **[MobiCom 2023]** [SignQuery: A Natural User Interface and Search Engine for Sign Languages with Wearable Sensors](https://doi.org/10.1145/3570361.3613286)
- **[MobiCom 2023]** [Sign-to-911: Emergency Call Service for Sign Language Users with Assistive AR Glasses](https://doi.org/10.1145/3570361.3613260)
- **[NeurIPS 2026]** [AnyMo: Geometry-Aware Setup-Agnostic Modeling of Human Motion in the Wild](https://arxiv.org/abs/2605.22715)
- **[Findings of ACL 2025]** [ProMind-LLM: Proactive Mental Health Care via Causal Reasoning with Sensor Data](https://doi.org/10.18653/v1/2025.findings-acl.1033)
- **[Findings of ACL 2025]** [MEIT: Multimodal Electrocardiogram Instruction Tuning on Large Language Models for Report Generation](https://doi.org/10.18653/v1/2025.findings-acl.749) · [Code](https://github.com/AIoT-MLSys-Lab/MEIT)

<a id="future-directions-perception"></a>

### 4.7 Future Directions

How can a system choose which sensors to trust when visibility, contact, or signal quality changes? Progress depends on datasets that capture these changes across modalities and tasks.

- **[Computer Vision – ECCV 2026 2026]** [UniTac: A Unified Multimodal Model for Cross-Sensor Tactile Understanding and Generation](https://arxiv.org/abs/2606.31451)
- **[MobiSys 2026]** [ADL-CLIP: Text-Aligned RF Representation for Continuous ADL Detection in Home Environments](https://doi.org/10.1145/3745756.3809194)
- **[arXiv 2026]** [Tartan\*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data](https://arxiv.org/abs/2612.14077)
- **[arXiv 2026]** [Can Multimodal Fusion MakeSense for Embodied Vision in Degraded Sensing?](https://arxiv.org/abs/2611.30836)
- **[arXiv 2026]** [Doppler-aided Position-Velocity Tracking of Hidden Objects using mmWave Radar](https://arxiv.org/abs/2610.34085)

<a id="further-reading-4"></a>

### Further reading

- **[MobiCom 2021]** [Shrimp: a robust underwater visible light communication system](https://doi.org/10.1145/3447993.3448616)
- **[MobiSys 2024]** [Practical Optical Camera Communication Behind Unseen and Complex Backgrounds](https://doi.org/10.1145/3643832.3661866)
- **[Frontiers in Robotics and AI 2024]** [Soft touchless sensors and touchless sensing for soft robots](https://doi.org/10.3389/frobt.2024.1224216)
- **[Sensors 2020]** [PeriSense: Ring-Based Multi-Finger Gesture Interaction Utilizing Capacitive Proximity Sensing](https://doi.org/10.3390/s20143990)
- **[IMWUT 2023]** [MoCaPose: Motion Capturing with Textile-Integrated Capacitive Sensors in Loose-Fitting Smart Garments](https://doi.org/10.1145/3580883)
- **[IMWUT 2023]** [Feeling the temperature of the room: Unobtrusive thermal display of engagement during group communication](https://doi.org/10.1145/3580820)
- **[ECCV 2022]** [BEVFormer: Learning Bird's-Eye-View Representation from Multi-Camera Images via Spatiotemporal Transformers](https://doi.org/10.1007/978-3-031-20077-9_1) · [arXiv](https://arxiv.org/abs/2203.17270) · [Code](https://github.com/fundamentalvision/BEVFormer)

[↑ Contents](#table-of-contents)

<a id="2-physical-cognition"></a>
<a id="4-physical-cognition-in-pai"></a>
<a id="physical-cognition"></a>

## 5. Physical Cognition

A robot deciding where to place an object needs to represent the scene, predict how it will change, and recall what happened on earlier attempts. This section connects those decisions to planning and action generation.

[Browse §5 on its own](Physical%20Cognition.md) · 226 survey references

<p align="center">
  <a href="figures/cognition.png"><img src="figures/cognition.png" width="830" alt="State representations feed world models, memory, reasoning, and planning, with physical and human alignment."></a>
</p>

### Surveys and position papers

- **[arXiv 2025]** [Physical AI Agents: Integrating Cognitive Intelligence with Real-World Action](https://arxiv.org/abs/2501.08944v1)
- **[IEEE TPAMI 2026]** [Aligning Perception, Reasoning, Modeling and Interaction: A Survey on Physical AI](https://doi.org/10.1109/TPAMI.2026.3703038) · [arXiv](https://arxiv.org/abs/2510.04978) · [Code](https://github.com/AI4Phys/Awesome-AI-for-Physics)
- **[arXiv 2025]** [A Survey: Learning Embodied Intelligence from Physical Simulators and World Models](https://arxiv.org/abs/2507.00917v3) · [Code](https://github.com/NJU3DV-LoongGroup/Embodied-World-Models-Survey)

<a id="state-representation-and-abstraction"></a>

### 5.1 State Representation and Abstraction

- **[CVPR 2021]** [MP3: A Unified Model to Map, Perceive, Predict and Plan](https://doi.org/10.1109/cvpr46437.2021.01417) · [Project](https://sergiocasas.github.io/publication/mp3/)

<a id="state-abstraction"></a>

#### 5.1.1 State Abstraction

- **[ICLR 2026]** [Capturing Visual Environment Structure Correlates with Control Performance](https://arxiv.org/abs/2602.04880)
- **[ICML 2025]** [DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983)
- **[ICML 2020]** [CURL: Contrastive Unsupervised Representations for Reinforcement Learning](https://proceedings.mlr.press/v119/laskin20a.html) · [Code](https://github.com/MishaLaskin/curl) · [Project](https://mishalaskin.github.io/curl/)
- **[arXiv 2026]** [V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning](https://arxiv.org/abs/2603.14482)
- **[CVPR 2020]** [VectorNet: Encoding HD Maps and Agent Dynamics From Vectorized Representation](https://doi.org/10.1109/cvpr42600.2020.01154)
- **[IROS 2026]** [Spotlighting Task-Relevant Features: Object-Centric Representations for Better Generalization in Robotic Manipulation](https://doi.org/10.1109/IROS61738.2026.11776062) · [arXiv](https://arxiv.org/abs/2601.21416)
- **[arXiv 2026]** [GAVEL: Graph World Models for Verified and Efficient Long-Horizon LLM Task Planning](https://arxiv.org/abs/2609.19315)

<a id="structured-world-representations"></a>

#### 5.1.2 Structured World Representations

- **[IEEE TPAMI 2025]** [BEVFormer: Learning Bird’s-Eye-View Representation From LiDAR-Camera via Spatiotemporal Transformers](https://doi.org/10.1109/TPAMI.2024.3515454)
- **[ICLR 2026]** [GaussianFusion: Unified 3D Gaussian Representation for Multi-Modal Fusion Perception](https://arxiv.org/abs/2607.00746)
- **[ECCV 2026]** [BEVLM: Distilling Semantic Knowledge from LLMs into Bird's-Eye View Representations](https://arxiv.org/abs/2603.06576)
- **[CVPR 2023]** [Implicit Occupancy Flow Fields for Perception and Prediction in Self-Driving](https://doi.org/10.1109/CVPR52729.2023.00139) · [Project](https://waabi.ai/research/implicito)
- **[ECCV 2024]** [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://doi.org/10.1007/978-3-031-72624-8_4) · [arXiv](https://arxiv.org/abs/2311.16038) · [Code](https://github.com/wzzheng/OccWorld) · [Project](https://wzzheng.net/OccWorld/)
- **[arXiv 2026]** [SparseWorld: Enhancing End-to-End Autonomous Driving via World Models with Sparse Scene Representation](https://arxiv.org/abs/2605.24354)
- **[arXiv 2026]** [ChronoGraph: Functional 4D Scene Graphs with Vision-Language Models for Interaction Understanding and Grounded Planning](https://arxiv.org/abs/2609.39665)

<a id="world-models"></a>

### 5.2 World Models

- **[ACM Computing Surveys 2026]** [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://doi.org/10.1145/3746449) · [Code](https://github.com/tsinghua-fib-lab/World-Model)
- **[NeurIPS 2018]** [Recurrent World Models Facilitate Policy Evolution](https://proceedings.neurips.cc/paper/2018/hash/2de5d16682c3c35007e4e92982f1a2ba-Abstract.html) · [Code](https://github.com/hardmaru/WorldModelsExperiments) · [Project](https://worldmodels.github.io/)
- **[OpenReview 2022]** [A Path Towards Autonomous Machine Intelligence](https://openreview.net/forum?id=BZ5a1r-kVsf)
- **[arXiv 2026]** [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080)
- **[arXiv 2026]** [World Action Models: A Survey](https://arxiv.org/abs/2606.20781)

<a id="latent-predictive-world-models"></a>

#### 5.2.1 Latent Predictive World Models

- **[arXiv 2025]** [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527)
- **[arXiv 2026]** [H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning](https://arxiv.org/abs/2610.06805)
- **[ICML 2019]** [Learning Latent Dynamics for Planning from Pixels](https://proceedings.mlr.press/v97/hafner19a.html) · [Code](https://github.com/google-research/planet) · [Project](https://planetrl.github.io/)
- **[ICLR 2020]** [Dream to Control: Learning Behaviors by Latent Imagination](https://openreview.net/forum?id=S1lOTC4tDS) · [Code](https://github.com/google-research/dreamer) · [Project](https://dreamrl.github.io/)
- **[CoRL 2022]** [DayDreamer: World Models for Physical Robot Learning](https://proceedings.mlr.press/v205/wu23c.html) · [Code](https://github.com/danijar/daydreamer) · [Project](https://www.escontrela.me/daydreamer/)
- **[CVPR 2023]** [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://doi.org/10.1109/cvpr52729.2023.01499) · [Code](https://github.com/facebookresearch/ijepa)
- **[Transactions on Machine Learning Research 2024]** [Revisiting Feature Prediction for Learning Visual Representations from Video](https://openreview.net/forum?id=QaCCuDfBk2) · [arXiv](https://arxiv.org/abs/2404.08471) · [Code](https://github.com/facebookresearch/jepa)
- **[arXiv 2025]** [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985v1) · [Code](https://github.com/facebookresearch/vjepa2) · [Project](https://ai.meta.com/research/vjepa/)

<a id="generative-and-interactive-world-models"></a>

#### 5.2.2 Generative and Interactive World Models

- **[ICLR 2026]** [Ctrl-World: A Controllable Generative World Model for Robot Manipulation](https://arxiv.org/abs/2510.10125)
- **[Web 2025]** [Genie 3: A new frontier for world models](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)
- **[Report 2024]** [Video Generation Models as World Simulators](https://openai.com/index/video-generation-models-as-world-simulators/)
- **[ICML 2024]** [Genie: Generative Interactive Environments](https://proceedings.mlr.press/v235/bruce24a.html) · [Project](https://sites.google.com/view/genie-2024/home)
- **[ICLR 2025]** [Diffusion Models Are Real-Time Game Engines](https://proceedings.iclr.cc/paper_files/paper/2025/file/b71ecea210f7159f31e46631fe5c838f-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2408.14837) · [Project](https://gamengen.github.io/)
- **[arXiv 2023]** [GAIA-1: A Generative World Model for Autonomous Driving](https://arxiv.org/abs/2309.17080v1) · [Project](https://anthonyhu.github.io/gaia1)
- **[ECCV 2024]** [DriveDreamer: Towards Real-World-Driven World Models for Autonomous Driving](https://doi.org/10.1007/978-3-031-73195-2_4) · [arXiv](https://arxiv.org/abs/2309.09777) · [Code](https://github.com/JeffWang987/DriveDreamer) · [Project](https://drivedreamer.github.io/)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)

<a id="geometric-and-structured-world-models"></a>

#### 5.2.3 Geometric and Structured World Models

- **[arXiv 2026]** [OccWAM: Occupancy World-Action Models with Joint Scene-to-Ego Flow Matching](https://arxiv.org/abs/2610.17688)
- **[arXiv 2026]** [VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB](https://arxiv.org/abs/2612.40194)
- **[AAAI 2025]** [Driving in the Occupancy World: Vision-Centric 4D Occupancy Forecasting and Planning via World Models for Autonomous Driving](https://doi.org/10.1609/aaai.v39i9.33010) · [Code](https://github.com/yuyang-cloud/Drive-OccWorld) · [Project](https://drive-occworld.github.io/)
- **[arXiv 2025]** [Occupancy World Model for Robots](https://arxiv.org/abs/2505.05512v1)
- **[ICML 2024]** [3D-VLA: A 3D Vision-Language-Action Generative World Model](https://proceedings.mlr.press/v235/zhen24a.html) · [Paper](https://peihaochen.github.io/files/publications/3DVLA.pdf) · [arXiv](https://arxiv.org/abs/2403.09631) · [Code](https://github.com/UMass-Embodied-AGI/3D-VLA)
- **[arXiv 2026]** [WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation](https://arxiv.org/abs/2611.25251)
- **[arXiv 2026]** [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592)

<a id="reasoning-and-planning"></a>

### 5.3 Reasoning and Planning

<a id="task-specification-and-problem-formulation"></a>

#### 5.3.1 Task Specification and Problem Formulation

- **[Artificial Intelligence 1971]** [Strips: A new approach to the application of theorem proving to problem solving](https://doi.org/10.1016/0004-3702(71)90010-5)
- **[Book 2006]** [Planning Algorithms](https://lavalle.pl/planning/)
- **[ISRR 2026]** [Actively Resolving Contextual Uncertainty for Underspecified Tasks in Natural Language](https://arxiv.org/abs/2609.30428)

<a id="motion-planning"></a>

#### 5.3.2 Motion Planning

##### Sampling-based planning

- **[Technical report 1998]** [Rapidly-Exploring Random Trees: A New Tool for Path Planning](https://msl.cs.uiuc.edu/~lavalle/papers/Lav98c.pdf)
- **[IJRR 2011]** [Sampling-based algorithms for optimal motion planning](https://doi.org/10.1177/0278364911406761)
- **[ICRA 2024]** [Motions in Microseconds via Vectorized Sampling-Based Planning](https://doi.org/10.1109/ICRA57147.2024.10611190)
- **[IROS 2026]** [Fast Asymptotically Optimal Kinodynamic Planning via Vectorization](https://arxiv.org/abs/2607.03987)
- **[IEEE T-RO 1996]** [Probabilistic roadmaps for path planning in high-dimensional configuration spaces](https://doi.org/10.1109/70.508439)
- **[Journal of Software Engineering for Robotics 2014]** [Reducing the Barrier to Entry of Complex Robotic Software: A MoveIt! Case Study](https://doi.org/10.6092/JOSER_2014_05_01_p3) · [arXiv](https://arxiv.org/abs/1404.3785) · [Code](https://github.com/moveit/moveit1)

##### Optimization-based planning

- **[arXiv 2023]** [cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation](https://arxiv.org/abs/2310.17274)
- **[arXiv 2026]** [cuRoboV2-Fast: Fast Torque-Limited Collision-Free Motion Planning](https://arxiv.org/abs/2611.06913)
- **[ICRA 2009]** [CHOMP: Gradient optimization techniques for efficient motion planning](https://doi.org/10.1109/robot.2009.5152817)
- **[IJRR 2014]** [Motion planning with sequential convex optimization and convex collision checking](https://doi.org/10.1177/0278364914528132) · [Code](https://github.com/joschu/trajopt) · [Project](https://rll.berkeley.edu/trajopt/ijrr/)
- **[RSS 2018]** [Differentiable Physics and Stable Modes for Tool-Use and Manipulation Planning](https://doi.org/10.15607/rss.2018.xiv.044) · [Code](https://github.com/MarcToussaint/18-RSS-PhysicalManipulation)

##### Task and motion planning

- **[Annu. Rev. Control Robot. Auton. Syst. 2021]** [Integrated Task and Motion Planning](https://doi.org/10.1146/annurev-control-091420-084139)
- **[ICAPS 2020]** [PDDLStream: Integrating Symbolic Planners and Blackbox Samplers via Optimistic Adaptive Planning](https://doi.org/10.1609/ICAPS.V30I1.6739) · [Code](https://github.com/caelan/pddlstream)
- **[RSS 2020]** [Deep Visual Reasoning: Learning to Predict Action Sequences for Task and Motion Planning from an Initial Scene Image](https://doi.org/10.15607/rss.2020.xvi.003)
- **[arXiv 2026]** [Imagine-TAMP: Imagination-Guided Task and Motion Planning in Partial Observability](https://arxiv.org/abs/2609.20396)
- **[CoRL 2023]** [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://proceedings.mlr.press/v205/huang23c.html) · [Project](https://innermonologue.github.io/)
- **[CoRL 2023]** [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) · [Code](https://github.com/google-research/google-research/tree/master/saycan) · [Project](https://say-can.github.io/)
- **[arXiv 2026]** [Evidence-Gated Task and Motion Planning with Vision-Language Models](https://arxiv.org/abs/2608.20084)
- **[IJRR 2025]** [LLM-GROP: Visually grounded robot task and motion planning with large language models](https://doi.org/10.1177/02783649251378196) · [Code](https://github.com/bu-air-lab/llm-grop)
- **[ICRA 2026]** [Manual2Skill++: Connector-Aware General Robotic Assembly from Instruction Manuals via Vision-Language Models](https://doi.org/10.1109/ICRA57385.2026.11696095) · [arXiv](https://arxiv.org/abs/2510.16344) · [Project](https://nus-lins-lab.github.io/Manual2SkillPP/)

##### Learning-based planning

- **[ICRA 2019]** [Motion Planning Networks](https://doi.org/10.1109/icra.2019.8793889) · [Code](https://github.com/ahq1993/MPNet) · [Project](https://sites.google.com/view/mpnet/home)
- **[arXiv 2026]** [MoMa-NMP: Scene-Scale Neural Motion Planning for Mobile Manipulators](https://arxiv.org/abs/2611.29913)
- **[ICML 2022]** [Planning with Diffusion for Flexible Behavior Synthesis](https://proceedings.mlr.press/v162/janner22a.html) · [Code](https://github.com/jannerm/diffuser) · [Project](https://diffusion-planning.github.io/)
- **[arXiv 2026]** [Function-Space Diffusion for Motion Planning](https://arxiv.org/abs/2607.02977)
- **[arXiv 2026]** [Learning Agile Navigation in Crowded Environments for Quadruped Robots](https://arxiv.org/abs/2607.15036)
- **[ICRA 2025]** [PRESTO: Fast Motion Planning Using Diffusion Models Based on Key-Configuration Environment Representation](https://doi.org/10.1109/icra55743.2025.11128590) · [Code](https://github.com/kiwi-sherbet/PRESTO) · [Project](https://kiwi-sherbet.github.io/PRESTO/)
- **[IROS 2025]** [RRT\*former: Environment-Aware Sampling-Based Motion Planning using Transformer](https://doi.org/10.1109/IROS60139.2025.11247457) · [arXiv](https://arxiv.org/abs/2511.15414) · [Code](https://github.com/fengmingyang666/RRTformer)
- **[arXiv 2025]** [SafeFlow: Safe Robot Motion Planning with Flow Matching via Control Barrier Functions](https://arxiv.org/abs/2504.08661v3) · [Code](https://github.com/SafeFlowMatching/SafeFlow) · [Project](https://safeflowmatching.github.io/)
- **[CoRL 2025]** [ManiFlow: A General Robot Manipulation Policy via Consistency Flow Training](https://openreview.net/forum?id=a6I9P5V6u7) · [Code](https://github.com/geyan21/ManiFlow_Policy) · [Project](https://maniflow-policy.github.io/)
- **[Frontiers in Robotics and AI 2026]** [FRMD: Fast Robot Motion Diffusion via Trajectory-Level Consistency Distillation](https://doi.org/10.3389/frobt.2026.1751688) · [Earlier version](https://arxiv.org/abs/2503.02048)

<a id="foundation-model-based-reasoning-and-planning"></a>

#### 5.3.3 Foundation Model–Based Reasoning and Planning

- **[arXiv 2026]** [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)

##### Vision-language models

- **[ICML 2021]** [Learning Transferable Visual Models From Natural Language Supervision](https://proceedings.mlr.press/v139/radford21a.html) · [Code](https://github.com/openai/CLIP)
- **[NeurIPS 2022]** [Flamingo: A Visual Language Model for Few-Shot Learning](https://doi.org/10.52202/068431-1723)
- **[ICML 2023]** [BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models](https://proceedings.mlr.press/v202/li23q.html)
- **[NeurIPS 2023]** [Visual Instruction Tuning](https://doi.org/10.52202/075280-1516)
- **[System card 2023]** [GPT-4V(ision) System Card](https://openai.com/index/gpt-4v-system-card/)
- **[CVPR Workshops 2025]** [A Survey of State of the Art Large Vision Language Models: Alignment, Benchmark, Evaluations and Challenges](https://doi.org/10.1109/CVPRW67362.2025.00147) · [arXiv](https://arxiv.org/abs/2501.02189)
- **[IEEE TPAMI 2024]** [Vision-Language Models for Vision Tasks: A Survey](https://doi.org/10.1109/tpami.2024.3369699)
- **[Information Fusion 2026]** [From Structure to Synergy: A Survey of Vision-Language Perception Paradigm Evolution in Multimodal Large Language Models](https://doi.org/10.1016/j.inffus.2026.104285) · [arXiv](https://arxiv.org/abs/2606.26196)
- **[RSS 2023]** [CLIP-Fields: Weakly Supervised Semantic Fields for Robotic Memory](https://doi.org/10.15607/rss.2023.xix.074)
- **[CVPR 2024]** [SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities](https://doi.org/10.1109/cvpr52733.2024.01370)
- **[arXiv 2025]** [Scaling Spatial Intelligence with Multimodal Foundation Models](https://arxiv.org/abs/2511.13719)
- **[CoRL 2023]** [VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models](https://proceedings.mlr.press/v229/huang23b.html) · [arXiv](https://arxiv.org/abs/2307.05973) · [Code](https://github.com/huangwl18/VoxPoser) · [Project](https://voxposer.github.io/)
- **[NeurIPS 2026]** [UniRAP: Towards Unified Part-level Physical Affordance Reasoning and Actionable Perception](https://arxiv.org/abs/2610.29768)
- **[arXiv 2026]** [RynnBrain: Open Embodied Foundation Models](https://arxiv.org/abs/2602.14979v1)

##### Audio foundation models

- **[arXiv 2026]** [Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics](https://arxiv.org/abs/2612.28126)
- **[arXiv 2026]** [MOSS-Audio Technical Report](https://arxiv.org/abs/2606.01802)
- **[NeurIPS 2022]** [Masked Autoencoders that Listen](https://doi.org/10.52202/068431-2081)
- **[ICASSP 2023]** [CLAP Learning Audio Concepts from Natural Language Supervision](https://doi.org/10.1109/icassp49357.2023.10095889)
- **[ICLR 2024]** [SALMONN: Towards Generic Hearing Abilities for Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/hash/476ab8f369e489c04187ba84f68cfa68-Abstract-Conference.html)
- **[arXiv 2023]** [Qwen-Audio: Advancing Universal Audio Understanding via Unified Large-Scale Audio-Language Models](https://arxiv.org/abs/2311.07919)
- **[RO-MAN 2026]** [BCNav: Bearing-Conditioned Depth Policies for Sound Source Navigation](https://arxiv.org/abs/2609.37084)
- **[ECCV 2020]** [SoundSpaces: Audio-Visual Navigation in 3D Environments](https://doi.org/10.1007/978-3-030-58539-6_2) · [arXiv](https://arxiv.org/abs/1912.11474) · [Code](https://github.com/facebookresearch/sound-spaces) · [Project](https://soundspaces.org/)
- **[NeurIPS 2022]** [SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning](https://doi.org/10.52202/068431-0647)
- **[ICML 2025]** [Teaching Physical Awareness to LLMs through Sounds](https://proceedings.mlr.press/v267/wang25ca.html)
- **[AAAI 2027]** [Sound2Place: Learning Gentle and Stable Robotic Placement from Contact Audio Rewards](https://arxiv.org/abs/2612.18391)

##### Foundation models for sensor data

- **[arXiv 2026]** [IMUDINO: Self-distilled Foundation Model for Inertial Sensing](https://arxiv.org/abs/2611.07437)
- **[arXiv 2026]** [Evaluating Tactile Foundation Models for End-to-End Imitation Learning in Contact-Rich Manipulation](https://arxiv.org/abs/2611.00957)
- **[arXiv 2026]** [Inertia-1: An Open Exploration of Wearable Motion Foundation Models](https://arxiv.org/abs/2607.06617)
- **[arXiv 2026]** [SOTER: A Generative Time-Series Foundation Model for Wearable Human Physiological Signals](https://arxiv.org/abs/2609.16804)
- **[UbiComp/ISWC Adjunct 2023]** [Towards LLMs for Sensor Data: Multi-Task Self-Supervised Learning](https://doi.org/10.1145/3594739.3610745)
- **[SenSys-ML 2024]** [LLMSense: Harnessing LLMs for High-level Reasoning Over Spatiotemporal Sensor Traces](https://doi.org/10.1109/SenSys-ML62579.2024.00007) · [arXiv](https://arxiv.org/abs/2403.19857)

<a id="vision-language-action-and-action-representations"></a>

#### 5.3.4 Vision-Language-Action and Action Representations

- **[arXiv 2026]** [LAP: Language-Action Pre-Training Enables Zero-shot Cross-Embodiment Transfer](https://arxiv.org/abs/2602.10556)

##### Representative systems

- **[NeurIPS 2024]** [RoboMamba: Efficient Vision-Language-Action Model for Robotic Reasoning and Manipulation](https://doi.org/10.52202/079017-1266) · [arXiv](https://arxiv.org/abs/2406.04339)
- **[NeurIPS 2024]** [BricksRL: A Platform for Democratizing Robotics and Reinforcement Learning Research and Education with LEGO](https://doi.org/10.52202/079017-2394) · [arXiv](https://arxiv.org/abs/2406.17490)
- **[arXiv 2025]** [Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer](https://arxiv.org/abs/2510.03342)
- **[arXiv 2026]** [Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories](https://arxiv.org/abs/2607.15330)
- **[CoRL 2023]** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://proceedings.mlr.press/v229/zitkovich23a.html) · [arXiv](https://arxiv.org/abs/2307.15818) · [Project](https://robotics-transformer2.github.io/) · [Blog](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- **[CoRL 2024]** [OpenVLA: An Open-Source Vision-Language-Action Model](https://proceedings.mlr.press/v270/kim25c.html) · [arXiv](https://arxiv.org/abs/2406.09246) · [Code](https://github.com/openvla/openvla) · [Project](https://openvla.github.io/)
- **[Web 2024]** [MiniVLA: A Better VLA with a Smaller Footprint](https://ai.stanford.edu/blog/minivla/)
- **[RSS 2025]** [π₀: A Vision-Language-Action Flow Model for General Robot Control](https://doi.org/10.15607/RSS.2025.XXI.010) · [arXiv](https://arxiv.org/abs/2410.24164)
- **[CoRL 2025]** [π₀.₅: a Vision-Language-Action Model with Open-World Generalization](https://proceedings.mlr.press/v305/black25a.html) · [arXiv](https://arxiv.org/abs/2504.16054)
- **[RSS 2026]** [π⁎₀.₆: a VLA That Learns From Experience](https://doi.org/10.15607/RSS.2026.XXII.087) · [arXiv](https://arxiv.org/abs/2511.14759) · [Code](https://github.com/Physical-Intelligence/openpi) · [Project](https://www.pi.website/blog/pistar06)
- **[arXiv 2026]** [π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483)
- **[arXiv 2025]** [GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734v2) · [Code](https://github.com/NVIDIA/Isaac-GR00T)
- **[Web 2026]** [GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation](https://research.nvidia.com/labs/gear/gr00t-2/assets/gr00t2_whitepaper.pdf)
- **[arXiv 2025]** [Alpamayo-R1: Bridging Reasoning and Action Prediction for Generalizable Autonomous Driving in the Long Tail](https://arxiv.org/abs/2511.00088)

##### Action representation and decoding

- **[arXiv 2026]** [Kinematic MeanFlow: One-Step Action Generation Policy for Robotic Foundation Models](https://arxiv.org/abs/2610.00864)
- **[RSS 2023]** [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://doi.org/10.15607/rss.2023.xix.026) · [Code](https://github.com/real-stanford/diffusion_policy) · [Project](https://diffusion-policy.cs.columbia.edu/)
- **[RSS 2026]** [Action-to-Action Flow Matching](https://doi.org/10.15607/RSS.2026.XXII.209) · [arXiv](https://arxiv.org/abs/2602.07322) · [Project](https://lorenzo-0-0.github.io/A2A_Flow_Matching)
- **[RSS 2023]** [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://doi.org/10.15607/RSS.2023.XIX.016) · [Code](https://github.com/tonyzhaozh/act) · [Project](https://tonyzhaozh.github.io/aloha/)
- **[RSS 2025]** [FAST: Efficient Action Tokenization for Vision-Language-Action Models](https://doi.org/10.15607/RSS.2025.XXI.012) · [arXiv](https://arxiv.org/abs/2501.09747)
- **[IEEE TNNLS 2026]** [A Survey on Vision-Language-Action Models for Embodied AI](https://doi.org/10.1109/TNNLS.2025.3650584) · [arXiv](https://arxiv.org/abs/2405.14093)
- **[RSS 2025]** [Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://doi.org/10.15607/RSS.2025.XXI.017) · [Paper](https://roboticsproceedings.org/rss21/p017.html)

<a id="computational-brain-models"></a>

#### 5.3.5 Computational Brain Models

- **[Science 2012]** [A Large-Scale Model of the Functioning Brain](https://doi.org/10.1126/science.1225266)
- **[Frontiers in Neurorobotics 2024]** [Brain-inspired biomimetic robot control: a review](https://doi.org/10.3389/fnbot.2024.1395617)
- **[Eng. Appl. Artif. Intell. 2023]** [Neuromorphic electronics for robotic perception, navigation and control: A survey](https://doi.org/10.1016/j.engappai.2023.106838)
- **[Book 1982]** [Vision: A Computational Investigation into the Human Representation and Processing of Visual Information](https://mitpress.mit.edu/9780262514620/vision/)
- **[Philos. Trans. R. Soc. B 1986]** [The structure of the nervous system of the nematode Caenorhabditis elegans](https://doi.org/10.1098/rstb.1986.0056)
- **[Nature Reviews Neuroscience 2006]** [The Blue Brain Project](https://doi.org/10.1038/nrn1848)
- **[PLOS Biology 2019]** [The Human Brain Project—Synergy between neuroscience, computing, informatics, and brain-inspired technologies](https://doi.org/10.1371/journal.pbio.3000344)
- **[Nature 2024]** [Neuronal wiring diagram of an adult brain](https://doi.org/10.1038/s41586-024-07558-y)
- **[Nature 2024]** [A Drosophila computational brain model reveals sensorimotor processing](https://doi.org/10.1038/s41586-024-07763-9)
- **[Nature 2024]** [Connectome-constrained networks predict neural activity across the fly visual system](https://doi.org/10.1038/s41586-024-07939-3)
- **[Nature 2026]** [Distributed control circuits across a brain-and-cord connectome](https://doi.org/10.1038/s41586-026-10735-w)
- **[Nature 2026]** [Connectome simulations identify a central pattern generator for fly walking](https://doi.org/10.1038/s41586-026-11195-y)
- **[Science Robotics 2023]** [Brain-inspired multimodal hybrid neural network for robot place recognition](https://doi.org/10.1126/scirobotics.abm6996)

<a id="memory"></a>

### 5.4 Memory

- **[Information Fusion 2026]** [AI Agents vs. Agentic AI: A Conceptual Taxonomy, Applications and Challenges](https://doi.org/10.1016/j.inffus.2025.103599) · [arXiv](https://arxiv.org/abs/2505.10468)
- **[ACM Transactions on Information Systems 2025]** [A Survey on the Memory Mechanism of Large Language Model-based Agents](https://doi.org/10.1145/3748302) · [Code](https://github.com/nuster1128/LLM_Agent_Memory_Survey)
- **[arXiv 2025]** [State and Memory is All You Need for Robust and Reliable AI Agents](https://arxiv.org/abs/2507.00081v1)
- **[Web 2025]** [What is the Role of Memory in Agentic AI Systems? Unlocking Smarter, Human-Like Intelligence](https://datasciencedojo.com/blog/what-is-the-role-of-memory-in-agentic-ai/)
- **[Transactions on Machine Learning Research 2025]** [The AI Hippocampus: How Far are We From Human Memory?](https://arxiv.org/abs/2601.09113)
- **[HRI 2025]** [From Interaction to Relationship: The Role of Memory, Learning, and Emotional Intelligence in AI-Embodied Human Engagement](https://doi.org/10.1109/hri61500.2025.10973813)
- **[Space, Time, and Memory 2025]** [Memory and Planning in Brains and Machines: Multiscale Predictive Representations](https://doi.org/10.1093/oso/9780192882547.003.0012) · [arXiv](https://arxiv.org/abs/2401.09491)
- **[RSS 2026]** [Long-Context Robot Imitation Learning by Focusing on Key History Frames](https://doi.org/10.15607/RSS.2026.XXII.201) · [arXiv](https://arxiv.org/abs/2602.15010)
- **[Humanoids 2024]** [Robots Can Multitask Too: Integrating a Memory Architecture and LLMs for Enhanced Cross-Task Robot Action Generation](https://doi.org/10.1109/humanoids58906.2024.10769803)
- **[Nature Machine Intelligence 2025]** [Embodied large language models enable robots to complete complex tasks in unpredictable environments](https://doi.org/10.1038/s42256-025-01005-x) · [Code](https://github.com/ruaridhmon/ELLMER)

<a id="short-term-memory"></a>

#### 5.4.1 Short-Term Memory

- **[Psychological Bulletin 2018]** [Benchmarks for models of short-term and working memory.](https://doi.org/10.1037/bul0000153)
- **[Frontiers in Computational Neuroscience 2024]** [Design and evaluation of a global workspace agent embodied in a realistic multimodal environment](https://doi.org/10.3389/fncom.2024.1352685) · [Code](https://github.com/arayabrain/multimodal-global-workspace-agent)
- **[PLOS ONE 2021]** [Embodied working memory during ongoing input streams](https://doi.org/10.1371/journal.pone.0244822)
- **[CoRL 2026]** [MEM: Multi-Scale Embodied Memory for Vision Language Action Models](https://openreview.net/forum?id=5TiiTY1fK3)
- **[ICLR 2026]** [MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation](https://arxiv.org/abs/2508.19236)
- **[Journal of Cognitive Neuroscience 2026]** [Synergistic short-term synaptic plasticity mechanisms for working memory](https://doi.org/10.1162/jocn.a.2582) · [Preprint](https://doi.org/10.1101/2025.05.07.652583)
- **[PLOS Computational Biology 2022]** [Robust and brain-like working memory through short-term synaptic plasticity](https://doi.org/10.1371/journal.pcbi.1010776)
- **[Communications Biology 2025]** [Recurrent neural networks with transient trajectory explain working memory encoding mechanisms](https://doi.org/10.1038/s42003-024-07282-3)
- **[The Journal of Neuroscience 2017]** [A Spiking Working Memory Model Based on Hebbian Short-Term Potentiation](https://doi.org/10.1523/jneurosci.1989-16.2016)
- **[arXiv 2014]** [Neural Turing Machines](https://arxiv.org/abs/1410.5401)

<a id="long-term-memory"></a>

#### 5.4.2 Long-Term Memory

- **[Proceedings of the IEEE 2026]** [Human-Inspired Perspectives: A Survey on AI Long-Term Memory](https://doi.org/10.1109/JPROC.2026.3713201) · [arXiv](https://arxiv.org/abs/2411.00489)
- **[Neural Networks 2019]** [Continual lifelong learning with neural networks: A review](https://doi.org/10.1016/j.neunet.2019.01.012)
- **[arXiv 2025]** [Personalized Artificial General Intelligence (AGI) via Neuroscience-Inspired Continuous Learning Systems](https://arxiv.org/abs/2504.20109v1)
- **[Nature Communications 2025]** [Hybrid neural networks for continual learning inspired by corticohippocampal circuits](https://doi.org/10.1038/s41467-025-56405-9) · [Code](https://github.com/qqish/CH-HNN)
- **[ICRA 2025]** [KARMA: Augmenting Embodied AI Agents with Long-and-short Term Memory Systems](https://doi.org/10.1109/icra55743.2025.11128047) · [arXiv](https://arxiv.org/abs/2409.14908)

##### Episodic memory

- **[arXiv 2020]** [A Proposal for Intelligent Agents with Episodic Memory](https://arxiv.org/abs/2005.03182v1)
- **[ICLR 2026]** [Scaling up Memory for Robotic Control via Experience Retrieval](https://openreview.net/forum?id=1dH4ARGdwD)
- **[ICRA 2025]** [ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation](https://doi.org/10.1109/icra55743.2025.11127706) · [arXiv](https://arxiv.org/abs/2409.13682)
- **[IEEE RA-L 2018]** [Deep Episodic Memory: Encoding, Recalling, and Predicting Episodic Experiences for Robot Action Execution](https://doi.org/10.1109/lra.2018.2860057) · [Code](https://github.com/jonasrothfuss/DeepEpisodicMemory)
- **[Nature Communications 2021]** [Robust high-dimensional memory-augmented neural networks](https://doi.org/10.1038/s41467-021-22364-0)
- **[eLife 2022]** [A neural network model of when to retrieve and encode episodic memories](https://doi.org/10.7554/eLife.74445) · [Code](https://github.com/qihongl/learn-hippo)
- **[Scientific Reports 2025]** [A scalable reinforcement learning framework inspired by hippocampal memory mechanisms for efficient contextual and sequential decision making](https://doi.org/10.1038/s41598-025-10586-x)
- **[CoRL 2026]** [Chameleon: Control-Indexed Prospective Memory for Visuomotor Manipulation](https://openreview.net/forum?id=TTJ3uxLcxL) · [arXiv](https://arxiv.org/abs/2603.24576) · [Code](https://github.com/gxyes/MARS_Chameleon)
- **[SaTML 2025]** [Episodic Memory in AI Agents Poses Risks that Should be Studied and Mitigated](https://doi.org/10.1109/satml64287.2025.00024) · [arXiv](https://arxiv.org/abs/2501.11739)

##### Semantic memory

- **[arXiv 2026]** [GAM: Hierarchical Graph-based Agentic Memory for LLM Agents](https://arxiv.org/abs/2604.12285)
- **[ACL 2026]** [StructMem: Structured Memory for Long-Horizon Behavior in LLMs](https://arxiv.org/abs/2604.21748)
- **[arXiv 2025]** [Decentralizing AI Memory: SHIMI, a Semantic Hierarchical Memory Index for Scalable Agent Reasoning](https://arxiv.org/abs/2504.06135v1)
- **[EACL 2026]** [H-MEM: Hierarchical Memory for High-Efficiency Long-Term Reasoning in LLM Agents](https://doi.org/10.18653/v1/2026.eacl-long.15) · [Paper](https://aclanthology.org/2026.eacl-long.15/) · [arXiv](https://arxiv.org/abs/2507.22925)
- **[IJCAI 2025]** [AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents](https://doi.org/10.24963/ijcai.2025/2) · [Code](https://github.com/AIRI-Institute/AriGraph)
- **[arXiv 2025]** [MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957v1) · [Code](https://github.com/Mirix-AI/MIRIX) · [Docs](https://docs.mirix.io/)
- **[ECAI 2025]** [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://doi.org/10.3233/FAIA251160) · [arXiv](https://arxiv.org/abs/2504.19413) · [Code](https://github.com/mem0ai/mem0) · [Project](https://mem0.ai/)
- **[IEEE Access 2026]** [PersonalAI: A Systematic Comparison of Knowledge Graph Storage and Retrieval Approaches for Personalized LLM agents](https://doi.org/10.1109/ACCESS.2026.3682941) · [arXiv](https://arxiv.org/abs/2506.17001)

<a id="memory-access-and-retrieval-rag"></a>

##### Memory retrieval and RAG

- **[arXiv 2024]** [Embodied-RAG: General Non-parametric Embodied Memory for Retrieval and Generation](https://arxiv.org/abs/2409.18313)
- **[CISCE 2025]** [Context-Guided Dynamic Retrieval for Improving Generation Quality in RAG Models](https://doi.org/10.1109/CISCE65916.2025.11065272) · [arXiv](https://arxiv.org/abs/2504.19436)
- **[Findings of ACL 2025]** [Towards Adaptive Memory-Based Optimization for Enhanced Retrieval-Augmented Generation](https://doi.org/10.18653/v1/2025.findings-acl.418)
- **[NeurIPS 2020]** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)
- **[EMNLP 2025]** [Retrieval-Augmented Generation with Hierarchical Knowledge](https://doi.org/10.18653/v1/2025.findings-emnlp.321) · [Paper](https://aclanthology.org/2025.findings-emnlp.321/) · [arXiv](https://arxiv.org/abs/2503.10150) · [Code](https://github.com/hhy-huang/HiRAG)
- **[Information and Communication Technology 2025]** [Enhancing Retrieval Augmented Generation with Hierarchical Text Segmentation Chunking](https://doi.org/10.1007/978-981-96-4288-5_17)
- **[ICML 2026]** [Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents](https://arxiv.org/abs/2606.06036)

##### Procedural memory

- **[Journal of Intelligent & Robotic Systems 2024]** [A Procedural Constructive Learning Mechanism with Deep Reinforcement Learning for Cognitive Agents](https://doi.org/10.1007/s10846-024-02064-9)
- **[Topics in Cognitive Science 2021]** [Reinforcement Learning for Production‐Based Cognitive Models](https://doi.org/10.1111/tops.12546)
- **[ICRA 2024]** [LOTUS: Continual Imitation Learning for Robot Manipulation Through Unsupervised Skill Discovery](https://arxiv.org/abs/2311.02058)
- **[CoRL 2026]** [MobiAgent: Dual-Loop Recursive Policy Self-Improvement for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2610.03476)

<a id="alignment"></a>

### 5.5 Alignment

- **[ICRA 2025]** [Jailbreaking LLM-Controlled Robots](https://doi.org/10.1109/icra55743.2025.11128119) · [arXiv](https://arxiv.org/abs/2410.13691)
- **[International Journal of Social Robotics 2025]** [LLM-Driven Robots Risk Enacting Discrimination, Violence, and Unlawful Actions](https://doi.org/10.1007/s12369-025-01301-x) · [arXiv](https://arxiv.org/abs/2406.08824)

<a id="alignment-with-physical-world"></a>

#### 5.5.1 Alignment with Physical World

- **[ICRA 2024]** [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://doi.org/10.1109/ICRA57147.2024.10611477) · [arXiv](https://arxiv.org/abs/2310.08864) · [Project](https://robotics-transformer-x.github.io/)
- **[arXiv 2026]** [BridgeVLA++: A Data-Efficient, Generalizable, and Memory-Augmented Vision-Language-Action Framework for 3D Manipulation](https://arxiv.org/abs/2608.05042)
- **[ICML 2024]** [RoboDreamer: Learning Compositional World Models for Robot Imagination](https://proceedings.mlr.press/v235/zhou24f.html) · [arXiv](https://arxiv.org/abs/2404.12377)
- **[arXiv 2025]** [Intuitive physics understanding emerges from self-supervised pretraining on natural videos](https://arxiv.org/abs/2502.11831)
- **[ICRA 2023]** [ProgPrompt: Generating Situated Robot Task Plans using Large Language Models](https://doi.org/10.1109/icra48891.2023.10161317) · [Code](https://github.com/NVlabs/progprompt-vh) · [Project](https://progprompt.github.io/)
- **[arXiv 2024]** [EmbodiedRAG: Dynamic 3D Scene Graph Retrieval for Efficient and Scalable Robot Task Planning](https://arxiv.org/abs/2410.23968v1)
- **[CVPR 2024]** [Retrieval-Augmented Embodied Agents](https://doi.org/10.1109/cvpr52733.2024.01703)
- **[ACM MM 2024]** [P-RAG: Progressive Retrieval Augmented Generation For Planning on Embodied Everyday Task](https://doi.org/10.1145/3664647.3680661) · [arXiv](https://arxiv.org/abs/2409.11279) · [Code](https://github.com/xwy-bit/P-RAG)
- **[ICLR 2023]** [Mind's Eye: Grounded Language Model Reasoning through Simulation](https://openreview.net/forum?id=4rXMRuoJlai) · [arXiv](https://arxiv.org/abs/2210.05359)

<a id="alignment-with-human-value"></a>

#### 5.5.2 Alignment with Human Value

- **[arXiv 2026]** [Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI](https://arxiv.org/abs/2612.21936)
- **[IROS 2026]** [StARS: Socially Appropriate Robot Actions via a Recommender System-Driven Approach](https://arxiv.org/abs/2607.21802)
- **[arXiv 2025]** [SocialNav: Training Human-Inspired Foundation Model for Socially-Aware Embodied Navigation](https://arxiv.org/abs/2511.21135)
- **[ICRA 2026]** [GRAPE: Generalizing Robot Policy via Preference Alignment](https://doi.org/10.1109/ICRA57385.2026.11695972) · [arXiv](https://arxiv.org/abs/2411.19309) · [Code](https://github.com/aiming-lab/GRAPE) · [Project](https://grape-vla.github.io/)
- **[NeurIPS 2025]** [Human-assisted Robotic Policy Refinement via Action Preference Optimization](https://openreview.net/forum?id=dlQ1iUpQNf) · [arXiv](https://arxiv.org/abs/2506.07127) · [Code](https://github.com/GeWu-Lab/Action-Preference-Optimization) · [Project](https://gewu-lab.github.io/action_preference_optimization/)
- **[ICML 2023]** [Constrained Decision Transformer for Offline Safe Reinforcement Learning](https://proceedings.mlr.press/v202/liu23m.html) · [arXiv](https://arxiv.org/abs/2302.07351)
- **[arXiv 2026]** [ShieldVLA: Feasibility-Aware Safety Alignment for Vision-Language-Action Models](https://arxiv.org/abs/2609.13231)
- **[NeurIPS 2025]** [SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning](https://doi.org/10.52202/085713-5128) · [Paper](https://openreview.net/forum?id=dt940loCBT) · [arXiv](https://arxiv.org/abs/2503.03480) · [Code](https://github.com/PKU-Alignment/SafeVLA) · [Project](https://pku-safevla.github.io/)
- **[IEEE RA-L 2026]** [Safety Guardrails for LLM-Enabled Robots](https://doi.org/10.1109/lra.2026.3667488) · [arXiv](https://arxiv.org/abs/2503.07885)
- **[CoRR 2024]** [AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents](https://arxiv.org/abs/2401.12963)
- **[CoRL 2025]** [Generating Robot Constitutions & Benchmarks for Semantic Safety](https://proceedings.mlr.press/v305/sermanet25a.html) · [arXiv](https://arxiv.org/abs/2503.08663) · [Code](https://github.com/asimov-benchmark/code) · [Project](https://asimov-benchmark.github.io/v1/)
- **[arXiv 2025]** [ARRC: Advanced Reasoning Robot Control - Knowledge-Driven Autonomous Manipulation Using Retrieval-Augmented Generation](https://arxiv.org/abs/2510.05547v1)
- **[ICRA 2023]** [Code as Policies: Language Model Programs for Embodied Control](https://doi.org/10.1109/icra48891.2023.10160591) · [Code](https://github.com/google-research/google-research/tree/master/code_as_policies) · [Project](https://code-as-policies.github.io/)
- **[arXiv 2026]** [Contextual Safety Reasoning and Grounding for Open-World Robots](https://arxiv.org/abs/2602.19983)

<a id="future-directions-cognition"></a>

### 5.6 Future Directions

How can an agent compare possible actions before execution, retain useful experience across tasks, and adapt its plans to physical constraints and human feedback?

- **[ICML 2026]** [RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies](https://arxiv.org/abs/2603.04639)
- **[arXiv 2026]** [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272)

<a id="further-reading-5"></a>

### Further reading

- **[ECCV 2022]** [BEVFormer: Learning Bird's-Eye-View Representation from Multi-Camera Images via Spatiotemporal Transformers](https://doi.org/10.1007/978-3-031-20077-9_1) · [arXiv](https://arxiv.org/abs/2203.17270) · [Code](https://github.com/fundamentalvision/BEVFormer)
- **[arXiv 2018]** [World Models](https://arxiv.org/abs/1803.10122) · [Project](https://worldmodels.github.io/)
- **[AI 1998]** [Planning and Acting in Partially Observable Stochastic Domains](https://doi.org/10.1016/S0004-3702(98)00023-X)
- **[ICRA 2021]** [ReLMoGen: Integrating Motion Generation in Reinforcement Learning for Mobile Manipulation](https://doi.org/10.1109/ICRA48506.2021.9561315) · [Project](https://svl.stanford.edu/projects/relmogen/)
- **[Cell 2020]** [A Thalamic Orphan Receptor Drives Variability in Short-Term Memory](https://doi.org/10.1016/j.cell.2020.09.011)
- **[Sensors 2021]** [Spatial Memory in a Spiking Neural Network with Robot Embodiment](https://doi.org/10.3390/s21082678)
- **[Eng. App. AI 2022]** [Compound Short- and Long-Term Memory for Memory Augmented Neural Networks](https://doi.org/10.1016/j.engappai.2022.105450)
- **[IEEE TAI 2024]** [Memory-Augmented Graph Neural Networks: A Brain-Inspired Review](https://doi.org/10.1109/tai.2023.3329454)
- **[JAMIA 2025]** [MMRAG: Multi-Mode Retrieval-Augmented Generation with Large Language Models for Biomedical In-Context Learning](https://doi.org/10.1093/jamia/ocaf128)
- **[Sci. Rep. 2023]** [A Generalized Reinforcement Learning Based Deep Neural Network Agent Model for Diverse Cognitive Constructs](https://doi.org/10.1038/s41598-023-32234-y)
- **[npj Digit. Med. 2022]** [Continuous Monitoring of Surgical Bimanual Expertise Using Deep Neural Networks in Virtual Reality Simulation](https://doi.org/10.1038/s41746-022-00596-8)
- **[Front. Neurorobot. 2018]** [Lifelong Learning of Spatiotemporal Representations with Dual-Memory Recurrent Self-Organization](https://doi.org/10.3389/fnbot.2018.00078)
- **[Auton. Robots 2023]** [Text2Motion: From Natural Language Instructions to Feasible Plans](https://doi.org/10.1007/s10514-023-10131-7)
- **[F1000Research 2025]** [A Review of Agentic AI in Cybersecurity: Cognitive Autonomy, Ethical Governance, and Quantum-Resilient Defense](https://doi.org/10.12688/f1000research.169337.1)
- **[Future Internet 2025]** [The Rise of Agentic AI: A Review of Definitions, Frameworks, Architectures, Applications, Evaluation Metrics, and Challenges](https://doi.org/10.3390/fi17090404)
- **[Cognition 2021]** [Early Is Left and Up: Saccadic Responses Reveal Horizontal and Vertical Spatial Associations of Serial Order in Working Memory](https://doi.org/10.1016/j.cognition.2021.104908)
- **[NCA 2023]** [Explainable Reinforcement Learning for Broad-XAI: A Conceptual Framework and Survey](https://doi.org/10.1007/s00521-023-08423-1)
- **[Sensors 2022]** [A Systematic Review on Machine Learning and Deep Learning Models for Electronic Information Security in Mobile Networks](https://doi.org/10.3390/s22052017)

[↑ Contents](#table-of-contents)

<a id="3-physical-actuation-and-execution"></a>
<a id="physical-actuation-and-execution"></a>

## 6. Physical Actuation and Execution

The actuator sets the force, speed, and range of motion available to a controller. The papers below connect those constraints to control policies and their execution on hardware.

[Browse §6 on its own](Physical%20Actuation%20and%20Execution.md) · 155 survey references

<p align="center">
  <a href="figures/actuation.png"><img src="figures/actuation.png" width="880" alt="Actuators and end-effectors, control methods, and closed-loop tasks from locomotion to human–robot collaboration."></a>
</p>

<a id="actuators-and-end-effectors"></a>

### 6.1 Actuators and End-Effectors

- **[Proc. R. Soc. A 1997]** [The selection of mechanical actuators based on performance indices](https://doi.org/10.1098/rspa.1997.0117)
- **[arXiv 2026]** [Terrestrial Soft Mobile Robots: A Review](https://arxiv.org/abs/2605.20304)
- **[Nature Medicine 2024]** [Continuous neural control of a bionic limb restores biomimetic gait after amputation](https://doi.org/10.1038/s41591-024-02994-9)
- **[Nature Biomedical Engineering 2023]** [Opportunities and challenges in the development of exoskeletons for locomotor assistance](https://doi.org/10.1038/s41551-022-00984-1)
- **[arXiv 2026]** [Human Centric Embodied Intelligence for Soft Wearable Robotics](https://arxiv.org/abs/2608.03556)

<a id="foundations-and-taxonomy"></a>
<a id="taxonomy-of-actuators"></a>

#### 6.1.1 Taxonomy of Actuators

- **[arXiv 2026]** [Passivity-Guaranteed Variable Impedance and Compliance Control via Online Parameter Optimization](https://arxiv.org/abs/2611.10778)
- **[Current Robotics Reports 2023]** [Bioinspired Soft Robotics: State of the Art, Challenges, and Future Directions](https://doi.org/10.1007/s43154-023-00102-2) · [arXiv](https://arxiv.org/abs/2312.12312)
- **[IEEE TIE 2022]** [Performance-Driven Cascade Controller Tuning With Bayesian Optimization](https://doi.org/10.1109/tie.2021.3050356) · [arXiv](https://arxiv.org/abs/2007.12536)
- **[arXiv 2024]** [Development of a Novel Impedance-Controlled Quasi-Direct-Drive Robotic Hand](https://arxiv.org/abs/2405.18730)
- **[IEEE RA-L 2020]** [An Open Torque-Controlled Modular Robot Architecture for Legged Locomotion Research](https://doi.org/10.1109/lra.2020.2976639) · [arXiv](https://arxiv.org/abs/1910.00093) · [Code](https://github.com/open-dynamic-robot-initiative/solo) · [Project](https://open-dynamic-robot-initiative.github.io/)
- **[IEEE/ASME T-Mech 2026]** [Design and Control of a Compact Series Elastic Actuator Module for Robots in MRI Scanners](https://doi.org/10.1109/TMECH.2026.3658501) · [arXiv](https://arxiv.org/abs/2406.07670)
- **[arXiv 2026]** [Design and Experimental Validation of a 3D Printed Torsional Series Elastic Actuator for Safe Human Robot Interaction](https://arxiv.org/abs/2609.19367)
- **[Robotics and Autonomous Systems 2013]** [Variable impedance actuators: A review](https://doi.org/10.1016/j.robot.2013.06.009)

<a id="representative-actuator-families"></a>

#### 6.1.2 Representative Actuator Families

##### Electrical and electromagnetic actuation

- **[IEEE RA-L 2026]** [BiPathCPG: A Novel Load-Sharing Design Architecture for Compound Planetary Gearboxes](https://arxiv.org/abs/2611.24142)
- **[Journal of Computing 2009]** [Modeling and Application of Series Elastic Actuators for Force Control Multi Legged Robots](https://arxiv.org/abs/0912.3956)
- **[IROS 1995]** [Series elastic actuators](https://doi.org/10.1109/iros.1995.525827)

##### Hydraulic actuation

- **[arXiv 2025]** [Full-Dynamics Real-Time Nonlinear Model Predictive Control of Heavy-Duty Hydraulic Manipulator for Trajectory Tracking Tasks](https://arxiv.org/abs/2510.23386)
- **[RSS 2026]** [High Precision Hydraulic Excavator Control for Heavy-Duty Grading](https://arxiv.org/abs/2605.09465)
- **[Humanoid Robotics: A Reference 2019]** [The PETMAN and Atlas Robots at Boston Dynamics](https://doi.org/10.1007/978-94-007-6046-2_15) · [Project](https://bostondynamics.com/atlas/)
- **[MED 2020]** [Hybrid Position/Force Control for Hydraulic Actuators](https://doi.org/10.1109/MED48518.2020.9183305)

##### Pneumatic actuation

- **[J. Intell. Mater. Syst. Struct. 2012]** [Modelling of the McKibben artificial muscle: A review](https://doi.org/10.1177/1045389x11435435)
- **[arXiv 2026]** [Soft Pneumatic Actuators for Robotics: From Motion Generation to Performance Optimization](https://arxiv.org/abs/2605.25109)

##### Tendon and cable drives

- **[Annu. Rev. Control Robot. Auton. Syst. 2019]** [A Century of Robotic Hands](https://doi.org/10.1146/annurev-control-060117-105003)
- **[arXiv 2026]** [PACT: Pose-Robust Actuation Co-Design for Tendon-Driven Robotic Hands](https://arxiv.org/abs/2611.05302)
- **[arXiv 2026]** [Ruka-v2: Tendon Driven Open-Source Dexterous Hand with Wrist and Abduction for Robot Learning](https://arxiv.org/abs/2603.26660)

##### Compliance and variable impedance

- **[IEEE/ASME T-Mech 2023]** [Design and Control of a Novel Variable Stiffness Series Elastic Actuator](https://doi.org/10.1109/TMECH.2022.3232471)
- **[arXiv 2019]** [A Dynamic Robotic Actuator with Variable Physical Stiffness and Damping](https://arxiv.org/abs/1906.07669v2)
- **[ICRA 2026]** [Safe and Optimal Variable Impedance Control via Certified Reinforcement Learning](https://arxiv.org/abs/2511.16330)

##### Soft and emerging actuation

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

#### 6.1.3 End-Effectors and Grippers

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

#### 6.1.4 Actuation Constraints as Priors for PAI

- **[arXiv 2026]** [Actuator Reality Shaping for Zero-Shot Sim-to-Real Robot Learning](https://arxiv.org/abs/2607.02205)
- **[arXiv 2026]** [DAS-Sim2Real: A Decoupled Actuator–Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators](https://arxiv.org/abs/2612.28140)
- **[ICRA 2019]** [Quasi-Direct Drive for Low-Cost Compliant Robotic Manipulation](https://doi.org/10.1109/icra.2019.8794236) · [Project](https://berkeleyopenarms.github.io/)
- **[ICRA 2019]** [Mini Cheetah: A Platform for Pushing the Limits of Dynamic Quadruped Control](https://doi.org/10.1109/ICRA.2019.8793865) · [Code](https://github.com/mit-biomimetics/Cheetah-Software)

<a id="physical-control"></a>

### 6.2 Physical Control

<a id="classical-and-optimization-based-control"></a>

#### 6.2.1 Classical and Optimization-Based Control

- **[IEEE Journal on Robotics and Automation 1987]** [A unified approach for motion and force control of robot manipulators: The operational space formulation](https://doi.org/10.1109/jra.1987.1087068)
- **[ASME JDSMC 1985]** [Impedance Control: An Approach to Manipulation: Part I—Theory](https://doi.org/10.1115/1.3140702)
- **[IJRR 2007]** [A Unified Passivity-based Control Framework for Position, Torque and Impedance Control of Flexible Joint Robots](https://doi.org/10.1177/0278364907073776)
- **[Book chapter 2009]** [Efficient Numerical Methods for Nonlinear MPC and Moving Horizon Estimation](https://doi.org/10.1007/978-3-642-01094-1_32)
- **[IROS 2026]** [Learning-Based Dynamics Modeling and Robust Control for Tendon-Driven Continuum Robots](https://arxiv.org/abs/2604.25691)
- **[Int. J. Control Autom. Syst. 2026]** [Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions](https://arxiv.org/abs/2605.25546)
- **[arXiv 2026]** [Full-Body Dynamic Safety for Robot Manipulators: 3D Poisson Safety Functions for CBF-Based Safety Filters](https://arxiv.org/abs/2604.21189)

<a id="learning-based-control-for-physical-embodiments"></a>

#### 6.2.2 Learning-Based Control for Physical Embodiments

##### Reinforcement learning for feedback control

- **[RSS 2021]** [RMA: Rapid Motor Adaptation for Legged Robots](https://doi.org/10.15607/RSS.2021.XVII.011) · [Paper](https://www.roboticsproceedings.org/rss17/p011.html) · [arXiv](https://arxiv.org/abs/2107.04034) · [Project](https://ashish-kmr.github.io/rma-legged-robots/)
- **[ICRA 2025]** [HOVER: Versatile Neural Whole-Body Controller for Humanoid Robots](https://doi.org/10.1109/icra55743.2025.11128549) · [Code](https://github.com/NVlabs/HOVER) · [Project](https://hover-versatile-humanoid.github.io/)
- **[Science Robotics 2026]** [SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control](https://doi.org/10.1126/scirobotics.aed4592)
- **[IJRR 2020]** [Learning Dexterous In-Hand Manipulation](https://doi.org/10.1177/0278364919887447) · [arXiv](https://arxiv.org/abs/1808.00177) · [Project](https://openai.com/index/learning-dexterity/)
- **[arXiv 2026]** [DexMimicAnything: Learning Generalizable In-Hand Manipulation Skills from Human Demonstrations](https://arxiv.org/abs/2611.39288)
- **[IEEE Transactions on Automatic Control 2017]** [Control Barrier Function Based Quadratic Programs for Safety Critical Systems](https://doi.org/10.1109/tac.2016.2638961)
- **[arXiv 2026]** [A Control Barrier Function-Constrained Model Predictive Control Framework for Safe Reinforcement Learning](https://arxiv.org/abs/2604.06463v2)
- **[IROS 2026]** [Safe Execution of RL Policies Via Acceleration-Based CBF-QP Constraint Enforcement for Real-World Robotic Deployments](https://arxiv.org/abs/2607.14488)
- **[arXiv 2026]** [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962)

##### Imitation learning and behavior cloning

- **[RSS 2024]** [Tilde: Teleoperation for Dexterous In-Hand Manipulation Learning with a DeltaHand](https://doi.org/10.15607/RSS.2024.XX.128) · [arXiv](https://arxiv.org/abs/2405.18804) · [Code](https://github.com/iamlab-cmu/DeltaHands)
- **[ICRA 2025]** [DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning](https://doi.org/10.1109/icra55743.2025.11127809) · [Code](https://github.com/NVlabs/dexmimicgen) · [Project](https://dexmimicgen.github.io/)
- **[arXiv 2026]** [Reinforcement Learning for Real-Time Vision-Language-Action Policies](https://arxiv.org/abs/2609.18207)
- **[arXiv 2026]** [Res-HIL: Human-Guided Residual Reinforcement Learning for Sample-Efficient Dexterous Manipulation](https://arxiv.org/abs/2609.30023)
- **[Science Robotics 2025]** [Precise and dexterous robotic manipulation via human-in-the-loop reinforcement learning](https://doi.org/10.1126/scirobotics.ads5033) · [Code](https://github.com/rail-berkeley/hil-serl) · [Project](https://hil-serl.github.io/)

##### Residual and hybrid learning

- **[ICRA 2019]** [Residual Reinforcement Learning for Robot Control](https://doi.org/10.1109/ICRA.2019.8794127) · [arXiv](https://arxiv.org/abs/1812.03201)
- **[arXiv 2026]** [VLaRL: Augmenting Vision-Language-Action Models with Simulation-Trained Latent-Conditioned Residual RL](https://arxiv.org/abs/2609.30868)
- **[arXiv 2026]** [Residual Compliant Policy: Learning Compliant Policies from Few Demonstrations](https://arxiv.org/abs/2610.14035)
- **[IROS 2023]** [Real-Time Model-Free Deep Reinforcement Learning for Force Control of a Series Elastic Actuator](https://doi.org/10.1109/IROS55552.2023.10341751) · [arXiv](https://arxiv.org/abs/2304.04911)

##### Diffusion, flow, and action chunking

- **[NeurIPS 2020]** [Denoising Diffusion Probabilistic Models](https://papers.nips.cc/paper_files/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) · [arXiv](https://arxiv.org/abs/2006.11239) · [Code](https://github.com/hojonathanho/diffusion) · [Project](https://hojonathanho.github.io/diffusion/)
- **[RSS 2023]** [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://doi.org/10.15607/rss.2023.xix.026) · [Code](https://github.com/real-stanford/diffusion_policy) · [Project](https://diffusion-policy.cs.columbia.edu/)
- **[ICLR 2021]** [Denoising Diffusion Implicit Models](https://iclr.cc/virtual/2021/poster/2804) · [arXiv](https://arxiv.org/abs/2010.02502) · [Code](https://github.com/ermongroup/ddim)
- **[RSS 2023]** [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://doi.org/10.15607/RSS.2023.XIX.016) · [Code](https://github.com/tonyzhaozh/act) · [Project](https://tonyzhaozh.github.io/aloha/)
- **[ICLR 2023]** [Flow Matching for Generative Modeling](https://iclr.cc/virtual/2023/poster/11309) · [arXiv](https://arxiv.org/abs/2210.02747) · [Code](https://github.com/atong01/conditional-flow-matching)
- **[RSS 2026]** [Action-to-Action Flow Matching](https://doi.org/10.15607/RSS.2026.XXII.209) · [arXiv](https://arxiv.org/abs/2602.07322) · [Project](https://lorenzo-0-0.github.io/A2A_Flow_Matching)
- **[NeurIPS 2025]** [Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2506.07339)
- **[ICLR 2026]** [Action Chunking and Data Augmentation Yield Exponential Improvements in Behavior Cloning for Continuous Spaces](https://openreview.net/forum?id=jiWXDvw1Lf)

<a id="foundation-model-based-action-generation"></a>

#### 6.2.3 Foundation-Model-Based Action Generation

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

### 6.3 Closed-Loop Execution and Interaction

<a id="locomotion-and-navigation"></a>

#### 6.3.1 Locomotion and Navigation

##### Legged locomotion

- **[Science Robotics 2020]** [Learning quadrupedal locomotion over challenging terrain](https://doi.org/10.1126/scirobotics.abc5986) · [Code](https://github.com/leggedrobotics/learning_quadrupedal_locomotion_over_challenging_terrain_supplementary)
- **[IJRR 2025]** [Learning-Based Legged Locomotion: State of the Art and Future Perspectives](https://doi.org/10.1177/02783649241312698)
- **[arXiv 2026]** [Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching](https://arxiv.org/abs/2602.15827)
- **[RSS 2025]** [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://doi.org/10.15607/RSS.2025.XXI.066) · [arXiv](https://arxiv.org/abs/2502.01143) · [Code](https://github.com/LeCAR-Lab/ASAP) · [Project](https://agile.human2humanoid.com/)
- **[Science Robotics 2022]** [Learning robust perceptive locomotion for quadrupedal robots in the wild](https://doi.org/10.1126/scirobotics.abk2822) · [Project](https://leggedrobotics.github.io/rl-perceptiveloco/)
- **[IROS 2025]** [Humanoid Whole-Body Locomotion on Narrow Terrain via Dynamic Balance and Reinforcement Learning](https://doi.org/10.1109/IROS60139.2025.11246060) · [arXiv](https://arxiv.org/abs/2502.17219) · [Project](https://whole-body-loco.github.io/)

##### Wheeled and mobile navigation

- **[IROS 2020]** [The Marathon 2: A Navigation System](https://doi.org/10.1109/IROS45743.2020.9341207) · [Code](https://github.com/ros-navigation/navigation2)
- **[arXiv 2026]** [Learning Agile Navigation in Crowded Environments for Quadruped Robots](https://arxiv.org/abs/2607.15036)
- **[arXiv 2026]** [Causality-Aware End-to-End Autonomous Driving via Ego-Centric Joint Scene Modeling](https://arxiv.org/abs/2605.13646)

<a id="manipulation-and-grasping"></a>

#### 6.3.2 Manipulation and Grasping

##### Grasp planning

- **[ICRA 2000]** [Robotic Grasping and Contact: A Review](https://doi.org/10.1109/ROBOT.2000.844081)
- **[arXiv 2026]** [GraspGen-X: Cross-Embodiment 6-DOF Diffusion-based Grasping](https://arxiv.org/abs/2606.00998)
- **[CVPR 2020]** [GraspNet-1Billion: A Large-Scale Benchmark for General Object Grasping](https://doi.org/10.1109/cvpr42600.2020.01146) · [Code](https://github.com/graspnet/graspnet-baseline) · [Project](https://graspnet.net/)
- **[ICRA 2021]** [Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes](https://doi.org/10.1109/icra48506.2021.9561877) · [Code](https://github.com/NVlabs/contact_graspnet)
- **[ICARCV 2026]** [GraspBench: Execution-Aware Cross-Robot Evaluation of 6-DoF Grasp Generation in MuJoCo](https://arxiv.org/abs/2611.07651)

##### Dexterous and in-hand manipulation

- **[arXiv 2026]** [Learning Dexterous Manipulation: Hands, Simulators, Training, and Evaluation](https://arxiv.org/abs/2610.33486)
- **[arXiv 2019]** [Solving Rubik's Cube with a Robot Hand](https://arxiv.org/abs/1910.07113) · [Project](https://openai.com/index/solving-rubiks-cube/)
- **[CoRL 2025]** [Reasoning Grasping via Multimodal Large Language Model](https://proceedings.mlr.press/v270/jin25a.html) · [arXiv](https://arxiv.org/abs/2402.06798)

##### Bimanual manipulation

- **[arXiv 2026]** [BiDex-100: A Comprehensive Benchmark for Bimanual Dexterous Manipulation Across 100+ Simulation Tasks](https://arxiv.org/abs/2610.25459)
- **[arXiv 2026]** [Bench2Dex: Benchmarking Visuo-Tactile Bimanual Dexterous Manipulation Across Dexterous Hands](https://arxiv.org/abs/2609.15726)
- **[CVPR 2025]** [ManipTrans: Efficient Dexterous Bimanual Manipulation Transfer via Residual Learning](https://doi.org/10.1109/cvpr52734.2025.00656) · [Code](https://github.com/ManipTrans/ManipTrans) · [Project](https://maniptrans.github.io/)

<a id="physical-humanrobot-interaction-and-collaboration"></a>

#### 6.3.3 Physical Human–Robot Interaction and Collaboration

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

#### 6.3.4 Active Perception and Environment Exploration

- **[arXiv 2026]** [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636)
- **[IROS 2023]** [Push to know!-visuo-tactile based active object parameter inference with dual differentiable filtering](https://doi.org/10.1109/iros55552.2023.10341832)
- **[IEEE T-RO 2025]** [Predictive visuo-tactile interactive perception framework for object properties inference](https://doi.org/10.1109/tro.2025.3531816)
- **[CoRL 2023]** [Leveraging 3D Reconstruction for Mechanical Search on Cluttered Shelves](https://proceedings.mlr.press/v229/kim23a.html) · [Code](https://github.com/seungyeon-k/Search-for-Grasp-public)
- **[IROS 2026]** [Beyond Episodic Evaluation: Memory Architectural Bottlenecks in Sequential Embodied Question Answering](https://arxiv.org/abs/2607.21571)
- **[CVPR 2024]** [OpenEQA: Embodied Question Answering in the Era of Foundation Models](https://doi.org/10.1109/cvpr52733.2024.01560) · [Code](https://github.com/facebookresearch/open-eqa)
- **[ICLR 2026]** [AnyTouch 2: General Optical Tactile Representation Learning For Dynamic Tactile Perception](https://arxiv.org/abs/2602.09617) · [Code](https://github.com/GeWu-Lab/AnyTouch2)

<a id="language-conditioned-and-human-in-the-loop-execution"></a>

#### 6.3.5 Language-Conditioned and Human-in-the-Loop Execution

- **[ICML 2025]** [Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models](https://proceedings.mlr.press/v267/shi25d.html)
- **[RSS 2024]** [Octo: An Open-Source Generalist Robot Policy](https://doi.org/10.15607/RSS.2024.XX.090) · [Code](https://github.com/octo-models/octo) · [Project](https://octo-models.github.io/)
- **[arXiv 2026]** [LAP: Language-Action Pre-Training Enables Zero-shot Cross-Embodiment Transfer](https://arxiv.org/abs/2602.10556)
- **[IEEE/ASME T-Mech 2025]** [Aligning Cyber Space With Physical World: A Comprehensive Survey on Embodied AI](https://doi.org/10.1109/tmech.2025.3574943) · [arXiv](https://arxiv.org/abs/2407.06886) · [Code](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List)

<a id="future-directions-actuation"></a>

### 6.4 Future Directions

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

### Further reading

- **[ICRA 2021]** [ReLMoGen: Integrating Motion Generation in Reinforcement Learning for Mobile Manipulation](https://doi.org/10.1109/ICRA48506.2021.9561315) · [Project](https://svl.stanford.edu/projects/relmogen/)
- **[Soft Robotics 2024]** [A Comparison of Pneumatic Actuators for Soft Growing Vine Robots](https://doi.org/10.1089/soro.2023.0169)

[↑ Contents](#table-of-contents)

<a id="4-building-pai"></a>
<a id="citation-organization"></a>
<a id="building-pai"></a>

## 7. Building PAI: From Simulation to Physical Deployment

A simulator supplies training experience. Measurements from hardware reveal where the model falls short and guide the next round of calibration, adaptation, and testing.

[Browse §7 on its own](Building%20PAI.md) · 180 survey references

- **[arXiv 2025]** [InternData-A1: Pioneering High-Fidelity Synthetic Data for Pre-training Generalist Policy](https://arxiv.org/abs/2511.16651)

<a id="simulators"></a>
<a id="simulation-platforms"></a>

### 7.1 Simulation Platforms

<a id="general-purpose-simulators"></a>

#### 7.1.1 General-Purpose Simulators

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

#### 7.1.2 Real-Scene Based Simulators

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

#### 7.1.3 Domain-Specific Simulators

##### Autonomous vehicles

- **[arXiv 2024]** [HUGSIM: A Real-Time, Photo-Realistic and Closed-Loop Simulator for Autonomous Driving](https://arxiv.org/abs/2412.01718)
- **[Web 2026]** [The Waymo World Model: A New Frontier For Autonomous Driving Simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)
- **[CoRL 2017]** [CARLA: An Open Urban Driving Simulator](https://proceedings.mlr.press/v78/dosovitskiy17a.html) · [arXiv](https://arxiv.org/abs/1711.03938) · [Code](https://github.com/carla-simulator/carla) · [Project](https://carla.org/)
- **[ITSC 2018]** [Microscopic Traffic Simulation using SUMO](https://doi.org/10.1109/itsc.2018.8569938) · [Code](https://github.com/eclipse-sumo/sumo) · [Project](https://eclipse.dev/sumo/)
- **[arXiv 2021]** [NuPlan: A closed-loop ML-based planning benchmark for autonomous vehicles](https://arxiv.org/abs/2106.11810v4) · [Code](https://github.com/motional/nuplan-devkit) · [Project](https://www.nuscenes.org/nuplan)
- **[NeurIPS 2023]** [Waymax: An Accelerated, Data-Driven Simulator for Large-Scale Autonomous Driving Research](https://doi.org/10.52202/075280-0339) · [arXiv](https://arxiv.org/abs/2310.08710) · [Code](https://github.com/waymo-research/waymax) · [Project](https://waymo.com/research/waymax/)

##### Non-visual and multimodal sensing

- **[IEEE RA-L 2022]** [TACTO: A Fast, Flexible, and Open-Source Simulator for High-Resolution Vision-Based Tactile Sensors](https://doi.org/10.1109/lra.2022.3146945) · [arXiv](https://arxiv.org/abs/2012.08456) · [Code](https://github.com/facebookresearch/tacto) · [Project](https://ai.meta.com/research/publications/tacto-a-fast-flexible-and-open-source-simulator-for-high-resolution-vision-based-tactile-sensors/)
- **[ECCV 2020]** [SoundSpaces: Audio-Visual Navigation in 3D Environments](https://doi.org/10.1007/978-3-030-58539-6_2) · [arXiv](https://arxiv.org/abs/1912.11474) · [Code](https://github.com/facebookresearch/sound-spaces) · [Project](https://soundspaces.org/)
- **[Software 2026]** [Wireless InSite](https://www.remcom.com/wireless-insite-propagation-software)
- **[ICC 2017]** [A novel millimeter-wave channel simulator and applications for 5G wireless communications](https://doi.org/10.1109/icc.2017.7996792) · [Project](https://wireless.engineering.nyu.edu/nyusim/)
- **[IPSN 2011]** [IMUSim: A Simulation Environment for Inertial Sensing Algorithm Design and Evaluation](https://ieeexplore.ieee.org/document/5779038) · [Code](https://github.com/martinling/imusim)
- **[arXiv 2025]** [The Sound of Simulation: Learning Multimodal Sim-to-Real Robot Policies with Generative Audio](https://arxiv.org/abs/2507.02864)
- **[arXiv 2026]** [Demo: Closed-Loop Sionna-Isaac Sim Co-Simulation Framework for Wireless-Aware Robot Navigation over ROS 2](https://arxiv.org/abs/2610.08618)

<a id="data-collection"></a>

### 7.2 Data Collection

- **[ICLR 2025]** [Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://arxiv.org/abs/2410.18647)
- **[arXiv 2026]** [HumanNet: Scaling Human-centric Video Learning to One Million Hours](https://arxiv.org/abs/2605.06747)
- **[RSS 2026]** [π⁎₀.₆: a VLA That Learns From Experience](https://doi.org/10.15607/RSS.2026.XXII.087) · [arXiv](https://arxiv.org/abs/2511.14759) · [Code](https://github.com/Physical-Intelligence/openpi) · [Project](https://www.pi.website/blog/pistar06)

<a id="real-world-robot-data-acquisition"></a>

#### 7.2.1 Real-World Robot Data Acquisition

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

#### 7.2.2 Simulation-Based Data Generation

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

#### 7.2.3 Human Video and Web-Scale Data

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

### 7.3 Sim-to-Real Training

- **[RSS 2025]** [Sim-and-Real Co-Training: A Simple Recipe for Vision-Based Robotic Manipulation](https://doi.org/10.15607/rss.2025.xxi.109) · [arXiv](https://arxiv.org/abs/2503.24361)

<a id="domain-randomization"></a>

#### 7.3.1 Domain Randomization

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

#### 7.3.2 Domain Adaptation

- **[arXiv 2026]** [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](https://arxiv.org/abs/2610.09254)
- **[arXiv 2026]** [A Mechanistic Analysis of Sim-and-Real Co-Training in Generative Robot Policies](https://arxiv.org/abs/2604.13645)

##### Pixel-level adaptation

- **[CVPR 2017]** [Learning from Simulated and Unsupervised Images through Adversarial Training](https://doi.org/10.1109/cvpr.2017.241)
- **[ICCV 2017]** [Unpaired Image-to-Image Translation Using Cycle-Consistent Adversarial Networks](https://doi.org/10.1109/iccv.2017.244)
- **[CVPR 2020]** [RL-CycleGAN: Reinforcement Learning Aware Simulation-to-Real](https://doi.org/10.1109/cvpr42600.2020.01117)
- **[CVPR 2019]** [Sim-To-Real via Sim-To-Sim: Data-Efficient Robotic Grasping via Randomized-To-Canonical Adaptation Networks](https://doi.org/10.1109/cvpr.2019.01291)

##### Feature-level adaptation

- **[NeurIPS 2025]** [Generalizable Domain Adaptation for Sim-and-Real Policy Co-Training](https://arxiv.org/abs/2509.18631)
- **[arXiv 2026]** [BIFROST: Bridging Invariant Feature Representation for Observation-space Sim2Real Transfer](https://arxiv.org/abs/2607.01410)
- **[JMLR 2016]** [Domain-Adversarial Training of Neural Networks](https://jmlr.org/papers/v17/15-239.html)

##### Progressive and hybrid transfer

- **[ICRA 2018]** [Using Simulation and Domain Adaptation to Improve Efficiency of Deep Robotic Grasping](https://doi.org/10.1109/icra.2018.8460875)

<a id="system-identification"></a>

#### 7.3.3 System Identification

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

#### 7.3.4 Real2Sim2Real Pipelines

- **[arXiv 2026]** [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930)
- **[arXiv 2026]** [SimFoundry: Modular and Automated Scene Generation for Policy Learning and Evaluation](https://arxiv.org/abs/2606.28276)
- **[CASE 2023]** [A Real2Sim2Real Method for Robust Object Grasping with Neural Surface Reconstruction](https://doi.org/10.1109/CASE56687.2023.10260554)
- **[ICRA 2025]** [RL-GSBridge: 3D Gaussian Splatting Based Real2Sim2Real Method for Robotic Manipulation Learning](https://doi.org/10.1109/ICRA55743.2025.11128103) · [arXiv](https://arxiv.org/abs/2409.20291)
- **[ICRA 2026]** [Re³Sim: Generating High-Fidelity Simulation Data via 3D-Photorealistic Real-to-Sim for Robotic Manipulation](https://doi.org/10.1109/ICRA57385.2026.11695858) · [arXiv](https://arxiv.org/abs/2502.08645)
- **[arXiv 2025]** [GaussGym: An Open-Source Real-to-Sim Framework for Learning Locomotion from Pixels](https://arxiv.org/abs/2510.15352)
- **[arXiv 2026]** [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144)

<a id="real-world-adaptation-and-fine-tuning"></a>

#### 7.3.5 Real-World Adaptation and Fine-Tuning

- **[arXiv 2026]** [Beyond Domain Randomization: Real-World Policy Adaptation in Learned Dynamics for Legged Robots](https://arxiv.org/abs/2611.30784)

##### Online adaptation

- **[CoRL 2025]** [LocoFormer: Generalist Locomotion via Long-context Adaptation](https://arxiv.org/abs/2509.23745)
- **[CoRL 2026]** [Scouting the Dynamics Gap: Test-Time Policy Adaptation via Action-Outcome Feedback](https://arxiv.org/abs/2609.36107)
- **[RSS 2021]** [RMA: Rapid Motor Adaptation for Legged Robots](https://doi.org/10.15607/RSS.2021.XVII.011) · [Paper](https://www.roboticsproceedings.org/rss17/p011.html) · [arXiv](https://arxiv.org/abs/2107.04034) · [Project](https://ashish-kmr.github.io/rma-legged-robots/)

##### Real-world fine-tuning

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

#### 7.3.6 World-Model-Assisted Training

- **[arXiv 2026]** [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080)

##### Imagined rollouts

- **[ICLR 2020]** [Dream to Control: Learning Behaviors by Latent Imagination](https://openreview.net/forum?id=S1lOTC4tDS) · [Code](https://github.com/google-research/dreamer) · [Project](https://dreamrl.github.io/)
- **[Nature 2025]** [Mastering diverse control tasks through world models](https://doi.org/10.1038/s41586-025-08744-2)
- **[arXiv 2025]** [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527)
- **[ICLR 2024]** [TD-MPC2: Scalable, Robust World Models for Continuous Control](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html)
- **[arXiv 2026]** [URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes](https://arxiv.org/abs/2612.29055)

##### Video generation

- **[ICLR 2026]** [Ctrl-World: A Controllable Generative World Model for Robot Manipulation](https://arxiv.org/abs/2510.10125)
- **[arXiv 2025]** [WMPO: World Model-based Policy Optimization for Vision-Language-Action Models](https://arxiv.org/abs/2511.09515)
- **[ICLR 2024]** [Learning Interactive Real-World Simulators](https://proceedings.iclr.cc/paper_files/paper/2024/hash/c4d66eae503694424123b93ac0fbaf17-Abstract-Conference.html)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)

##### Model-based planning and safety

- **[arXiv 2026]** [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735)
- **[arXiv 2026]** [JEPA-Shield: Safe Diffusion Planning with Latent World Models via Conformal Shielding](https://arxiv.org/abs/2611.29609)
- **[ICCV 2025]** [IRASim: A Fine-Grained World Model for Robot Manipulation](https://openaccess.thecvf.com/content/ICCV2025/html/Zhu_IRASim_A_Fine-Grained_World_Model_for_Robot_Manipulation_ICCV_2025_paper.html) · [Project](https://gen-irasim.github.io/)
- **[arXiv 2024]** [MuDreamer: Learning Predictive World Models without Reconstruction](https://arxiv.org/abs/2405.15083)

<a id="validation-and-benchmarks"></a>

### 7.4 Validation and Benchmarks

- **[CoRL 2025]** [RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies](https://arxiv.org/abs/2506.18123)
- **[arXiv 2026]** [RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild](https://arxiv.org/abs/2611.02497)

<a id="simulation-benchmarks"></a>

#### 7.4.1 Simulation Benchmarks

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

#### 7.4.2 Real-World Validation Protocols

- **[Annu. Rev. Control Robot. Auton. Syst. 2026]** [The Reality Gap in Robotics: Challenges, Solutions, and Best Practices](https://doi.org/10.1146/annurev-control-031924-100130) · [arXiv](https://arxiv.org/abs/2510.20808)
- **[RSS 2025]** [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://doi.org/10.15607/RSS.2025.XXI.066) · [arXiv](https://arxiv.org/abs/2502.01143) · [Code](https://github.com/LeCAR-Lab/ASAP) · [Project](https://agile.human2humanoid.com/)
- **[RSS 2024]** [Reconciling Reality through Simulation: A Real-to-Sim-to-Real Approach for Robust Manipulation](https://www.roboticsproceedings.org/rss20/p015.pdf)

<a id="digital-twin"></a>
<a id="digital-twins"></a>

### 7.5 Digital Twins

<a id="concept-and-architecture"></a>

#### 7.5.1 Concept and Architecture

- **[Transdisciplinary Perspectives on Complex Systems 2017]** [Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems](https://doi.org/10.1007/978-3-319-38756-7_4)
- **[IEEE Access 2017]** [Digital Twin Shop-Floor: A New Shop-Floor Paradigm Towards Smart Manufacturing](https://doi.org/10.1109/access.2017.2756069)
- **[arXiv 2026]** [Integrating Machine Learning and Uncertainty Quantification for Real-Time Decision-Making in Digital Twins: A System-Centric Review and Perspective](https://arxiv.org/abs/2611.04269)
- **[ICRA 2026]** [GaussTwin: Unified Simulation and Correction with Gaussian Splatting for Robotic Digital Twins](https://arxiv.org/abs/2603.05108)

<a id="role-in-pai-development"></a>

#### 7.5.2 Role in PAI Development

- **[Journal of Manufacturing Systems 2021]** [Review of digital twin about concepts, technologies, and industrial applications](https://doi.org/10.1016/j.jmsy.2020.06.017)
- **[arXiv 2026]** [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](https://arxiv.org/abs/2612.12095)
- **[IEEE Access 2020]** [Digital Twin: Values, Challenges and Enablers From a Modeling Perspective](https://doi.org/10.1109/access.2020.2970143)
- **[Software 2023]** [NVIDIA Omniverse Platform](https://www.nvidia.com/en-us/omniverse/) · [Code](https://github.com/NVIDIA-Omniverse)

<a id="from-offline-simulation-to-online-synchronization"></a>

#### 7.5.3 From Offline Simulation to Online Synchronization

- **[ICRA 2026]** [Real-is-Sim: Bridging the Sim-to-Real Gap with a Dynamic Digital Twin](https://doi.org/10.1109/ICRA57385.2026.11697400) · [arXiv](https://arxiv.org/abs/2504.03597)
- **[IEEE RA-L 2027]** [SyncTwin: Fast Digital Twin Construction and Synchronization for Safe Robotic Manipulation](https://doi.org/10.1109/LRA.2026.3752338) · [arXiv](https://arxiv.org/abs/2601.09920)
- **[Nature Computational Science 2021]** [A probabilistic graphical model foundation for enabling predictive digital twins at scale](https://doi.org/10.1038/s43588-021-00069-0)

<a id="future-directions-deployment"></a>

### 7.6 Future Direction

Vary the simulated conditions, calibrate the model against measurements, and test the resulting policy on hardware. Measurements from deployment can guide the next training cycle.

<a id="further-reading-7"></a>

### Further reading

- **[arXiv 2024]** [ALOHA 2: An Enhanced Low-Cost Hardware for Bimanual Teleoperation](https://arxiv.org/abs/2405.02292) · [Code](https://github.com/tonyzhaozh/aloha) · [Project](https://aloha-2.github.io/)

[↑ Contents](#table-of-contents)

<a id="applications"></a>

## 8. Applications of Physical AI

The deployment setting determines which failures matter. A warehouse robot has to handle varied objects, a vehicle has to anticipate other road users, and a space robot may have to act with long communication delays.

<a id="manufacturing-and-logistics"></a>

### 8.1 Manufacturing and Logistics

- **[RSS 2023]** [Demonstrating Large-Scale Package Manipulation via Learned Metrics of Pick Success](https://doi.org/10.15607/RSS.2023.XIX.023) · [arXiv](https://arxiv.org/abs/2305.10272)
- **[arXiv 2025]** [Stow: Robotic Packing of Items into Fabric Pods](https://arxiv.org/abs/2505.04572)
- **[arXiv 2026]** [FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback](https://arxiv.org/abs/2612.04960)
- **[ICLR 2026]** [AnyTouch 2: General Optical Tactile Representation Learning For Dynamic Tactile Perception](https://arxiv.org/abs/2602.09617) · [Code](https://github.com/GeWu-Lab/AnyTouch2)
- **[IROS 2026]** [From Reach to Insert: Tactile-Augmented Precision Assembly under Sub-Millimeter Tolerances](https://arxiv.org/abs/2605.04649)
- **[Science Robotics 2025]** [Precise and dexterous robotic manipulation via human-in-the-loop reinforcement learning](https://doi.org/10.1126/scirobotics.ads5033) · [Code](https://github.com/rail-berkeley/hil-serl) · [Project](https://hil-serl.github.io/)
- **[Sensors 2025]** [AI-Driven Digital Twins for Manufacturing: A Review Across Hierarchical Manufacturing System Levels](https://doi.org/10.3390/s26010124)
- **[MobiSys 2025]** [Non-Line-of-Sight 3D Object Reconstruction via mmWave Surface Normal Estimation](https://doi.org/10.1145/3711875.3729138)
- **[CoRL 2023]** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://proceedings.mlr.press/v229/zitkovich23a.html) · [arXiv](https://arxiv.org/abs/2307.15818) · [Project](https://robotics-transformer2.github.io/) · [Blog](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- **[arXiv 2026]** [A Factory-Floor Deployment Case Study of VLA Pipelines for Industrial Packaging Task: Workflow, Failures, and Lessons](https://arxiv.org/abs/2605.27461)

<a id="autonomous-mobility"></a>

### 8.2 Autonomous Mobility

- **[IEEE TPAMI 2025]** [BEVFormer: Learning Bird’s-Eye-View Representation From LiDAR-Camera via Spatiotemporal Transformers](https://doi.org/10.1109/TPAMI.2024.3515454)
- **[CVPR 2023]** [Planning-oriented Autonomous Driving](https://openaccess.thecvf.com/content/CVPR2023/html/Hu_Planning-Oriented_Autonomous_Driving_CVPR_2023_paper.html) · [arXiv](https://arxiv.org/abs/2212.10156) · [Code](https://github.com/OpenDriveLab/UniAD)
- **[CVPR 2026]** [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](https://arxiv.org/abs/2603.15185)
- **[ECCV 2024]** [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://doi.org/10.1007/978-3-031-72624-8_4) · [arXiv](https://arxiv.org/abs/2311.16038) · [Code](https://github.com/wzzheng/OccWorld) · [Project](https://wzzheng.net/OccWorld/)
- **[arXiv 2023]** [GAIA-1: A Generative World Model for Autonomous Driving](https://arxiv.org/abs/2309.17080v1) · [Project](https://anthonyhu.github.io/gaia1)
- **[ECCV 2024]** [DriveDreamer: Towards Real-World-Driven World Models for Autonomous Driving](https://doi.org/10.1007/978-3-031-73195-2_4) · [arXiv](https://arxiv.org/abs/2309.09777) · [Code](https://github.com/JeffWang987/DriveDreamer) · [Project](https://drivedreamer.github.io/)
- **[arXiv 2025]** [GAIA-2: A Controllable Multi-View Generative World Model for Autonomous Driving](https://arxiv.org/abs/2503.20523)
- **[ICCV 2023]** [HM-ViT: Hetero-Modal Vehicle-to-Vehicle Cooperative Perception with Vision Transformer](https://openaccess.thecvf.com/content/ICCV2023/html/Xiang_HM-ViT_Hetero-Modal_Vehicle-to-Vehicle_Cooperative_Perception_with_Vision_Transformer_ICCV_2023_paper.html) · [arXiv](https://arxiv.org/abs/2304.10628) · [Code](https://github.com/XHwind/HM-ViT)
- **[SenSys 2024]** [Boosting Collaborative Vehicular Perception on the Edge with Vehicle-to-Vehicle Communication](https://doi.org/10.1145/3666025.3699328)
- **[IEEE RA-L 2026]** [WAND: Learning Robust Navigation under Complex Wind Disturbances and Dense Obstacles for Quadrotors](https://doi.org/10.1109/LRA.2026.3730214) · [arXiv](https://arxiv.org/abs/2610.11809)
- **[IROS 2026]** [Flatness-Preserving Residual Learning for Real-Time Tight Quadrotor Formation Flight](https://arxiv.org/abs/2607.12275)
- **[IEEE T-RO 2023]** [RACER: Rapid Collaborative Exploration with a Decentralized Multi-UAV System](https://doi.org/10.1109/tro.2023.3236945)
- **[arXiv 2026]** [Communication-Aware Multi-Agent Reinforcement Learning for Decentralized Cooperative UAV Deployment](https://arxiv.org/abs/2603.16141)
- **[Remote Sensing 2026]** [A Systematic Review of Available Multispectral UAV Image Datasets for Precision Agriculture Applications](https://doi.org/10.3390/rs18040659)
- **[Computers and Electronics in Agriculture 2023]** [A soft, sensorized gripper for delicate harvesting of small fruits](https://doi.org/10.1016/j.compag.2023.108202)
- **[IEEE Geoscience and Remote Sensing Magazine 2025]** [Foundation Models for Remote Sensing and Earth Observation: A survey](https://doi.org/10.1109/mgrs.2025.3576766)

<a id="assistance-and-healthcare"></a>

### 8.3 Human-centered Assistance and Healthcare

- **[CoRL 2023]** [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) · [Code](https://github.com/google-research/google-research/tree/master/saycan) · [Project](https://say-can.github.io/)
- **[arXiv 2026]** [MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377)
- **[arXiv 2026]** [When Robots Do the Chores: A Benchmark and Agent for Long-Horizon Household Task Execution](https://arxiv.org/abs/2605.14504)
- **[SenSys 2022]** [SiFall: Practical online fall detection with RF sensing](https://doi.org/10.1145/3560905.3568517)
- **[arXiv 2026]** [Generalizable Hip Exoskeleton Control for Community Ambulation via Sim-to-real Reinforcement Learning and Online Optimization](https://arxiv.org/abs/2612.36710)
- **[arXiv 2026]** [Soft impedance learning in musculoskeletal simulation enables versatile knee exoskeleton control](https://arxiv.org/abs/2612.16077)
- **[IEEE/ASME T-Mech 2025]** [Musculoskeletal Model-Based Adaptive Variable Impedance Control With Flexible Prescribed Performance for Rehabilitation Robots](https://doi.org/10.1109/tmech.2025.3562670)
- **[Nature Biomedical Engineering 2023]** [Opportunities and challenges in the development of exoskeletons for locomotor assistance](https://doi.org/10.1038/s41551-022-00984-1)

<a id="extreme-environments-and-high-risk-operations"></a>

### 8.4 Extreme Environments and High-Risk Operations

- **[IROS 2025]** [Opti-Acoustic Scene Reconstruction in Highly Turbid Underwater Environments](https://doi.org/10.1109/IROS60139.2025.11247733) · [arXiv](https://arxiv.org/abs/2508.03408)
- **[Ocean Engineering 2024]** [CFD-based hydrodynamic performance investigation of autonomous underwater vehicles: A survey](https://doi.org/10.1016/j.oceaneng.2024.117911)
- **[INFOCOM 2026]** [VULCAN: Vision-Language-Model Enhanced Multi-Agent Cooperative Navigation for Indoor Fire-Disaster Response](https://doi.org/10.1109/INFOCOM59046.2026.11680073) · [arXiv](https://arxiv.org/abs/2604.12831)
- **[Science Robotics 2022]** [CERBERUS in the DARPA Subterranean Challenge](https://doi.org/10.1126/scirobotics.abp9742)
- **[arXiv 2025]** [Electronic Warfare Cyberattacks, Countermeasures and Modern Defensive Strategies of UAV Avionics: A Survey](https://arxiv.org/abs/2504.07358)
- **[ION ITM 2022]** [Carrier-phase and IMU based GNSS Spoofing Detection for Ground Vehicles](https://arxiv.org/abs/2203.00140)
- **[npj Digital Medicine 2024]** [Levels of autonomy in FDA-cleared surgical robots: a systematic review](https://doi.org/10.1038/s41746-024-01102-y)
- **[IEEE RA-L 2026]** [Failure Detection for Surgical Robot Imitation Policies via Flow-Matching World Modeling](https://arxiv.org/abs/2607.27511)
- **[arXiv 2025]** [Medical Hallucinations in Foundation Models and Their Impact on Healthcare](https://arxiv.org/abs/2503.05777v2)
- **[arXiv 2026]** [HalluCXR: Benchmarking and Mitigating Hallucinations in Medical Vision-Language Models for Chest Radiograph Interpretation](https://arxiv.org/abs/2605.20469)
- **[Frontiers in Robotics and AI 2020]** [Radiation Tolerance Testing Methodology of Robotic Manipulator Prior to Nuclear Waste Handling](https://doi.org/10.3389/frobt.2020.00006)
- **[Results in Engineering 2024]** [A review on fault detection and diagnosis of industrial robots and multi-axis machines](https://doi.org/10.1016/j.rineng.2024.102397)
- **[Progress in Nuclear Energy 2019]** [A review of ground-based robotic systems for the characterization of nuclear environments](https://doi.org/10.1016/j.pnucene.2018.10.023)

<a id="space-infrastructure"></a>

### 8.5 Space Infrastructure

- **[Science Robotics 2026]** [The Mars 2020 OnBoard Planner: Increasing autonomy mission productivity of the Perseverance rover](https://doi.org/10.1126/scirobotics.aeh2947)
- **[Web 2026]** [NASA's Perseverance Now Autonomously Pinpoints Its Location on Mars](https://www.jpl.nasa.gov/news/nasas-perseverance-now-autonomously-pinpoints-its-location-on-mars/)
- **[IEEE Transactions on Nuclear Science 2020]** [Single-event effects in pinned photodiode CMOS image sensors: SET and SEL](https://doi.org/10.1109/tns.2020.3000275)
- **[Electronics 2024]** [Synergistic Effects of Total Ionizing Dose and Single-Event Upset in 130 nm 7T Silicon-on-Insulator Static Random Access Memory](https://doi.org/10.3390/electronics13152997)
- **[arXiv 2026]** [A Radiation-Hardened, Fault-Aware Quantized Neural Network That Self-Heals](https://arxiv.org/abs/2610.27621)
- **[DATE 2027]** [relSpatz: A Low-Cost End-to-End Fault-Tolerant RISC-V Vector Cluster for AI in Space](https://arxiv.org/abs/2612.23366)
- **[Advanced Intelligent Systems 2023]** [Advances in space robots for on-orbit servicing: A comprehensive review](https://doi.org/10.1002/aisy.202200397)
- **[iSpaRo 2026]** [More than a Manipulator: Planning Propellant-Free Attitude Maneuvers for Free-Floating Spacecraft](https://arxiv.org/abs/2607.12130)
- **[Journal of Field Robotics 2015]** [Interaction mechanics model for rigid driving wheels of planetary rovers moving on sandy terrain with consideration of multiple physical effects](https://doi.org/10.1002/rob.21533)
- **[iSpaRo 2025]** [Crossing the Sim2Real Gap Between Simulation and Ground Testing to Space Deployment of Autonomous Free-flyer Control](https://doi.org/10.1109/iSpaRo66239.2025.11436888) · [arXiv](https://arxiv.org/abs/2512.03736)

<a id="toward-general-purpose-pai"></a>

### 8.6 Toward General-Purpose PAI

- **[Web 2026]** [Global Sales of Professional Service Robots Surge 24%](https://ifr.org/ifr-press-releases/news/global-sales-of-professional-service-robots-surge-24-percent)
- **[arXiv 2026]** [Robotic Foundation Models for Industrial Control: A Comprehensive Survey and Readiness Assessment Framework](https://arxiv.org/abs/2603.06749)
- **[IJRR 2025]** [Foundation Models in Robotics: Applications, Challenges, and the Future](https://doi.org/10.1177/02783649241281508)
- **[Advanced Robotics 2024]** [Real-World Robot Applications of Foundation Models: A Review](https://doi.org/10.1080/01691864.2024.2408593)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)

[↑ Contents](#table-of-contents)

<a id="challenges"></a>

## 9. Cross-Cutting Challenges and Research Frontiers

A sensor, model, and controller share the same physical constraints. These papers examine how design choices affect robustness, transfer, dexterity, privacy, security, and safety across the system.

<a id="interdisciplinary-integration"></a>

### 9.1 Interdisciplinary Integration

- **[Nature 2015]** [Design, fabrication and control of soft robots](https://doi.org/10.1038/nature14543)
- **[Current Robotics Reports 2023]** [Bioinspired Soft Robotics: State of the Art, Challenges, and Future Directions](https://doi.org/10.1007/s43154-023-00102-2) · [arXiv](https://arxiv.org/abs/2312.12312)
- **[IEEE RAM 2026]** [A Survey on Soft Robot Adaptability: Implementations, Applications, and Prospects](https://doi.org/10.1109/mra.2025.3584346) · [arXiv](https://arxiv.org/abs/2506.19397)
- **[Eng. Appl. Artif. Intell. 2023]** [Neuromorphic electronics for robotic perception, navigation and control: A survey](https://doi.org/10.1016/j.engappai.2023.106838)
- **[arXiv 2026]** [Spike-driven Vision-Language-Action Model](https://arxiv.org/abs/2609.39514)
- **[arXiv 2026]** [Spiking World-Action Models for Robotic Manipulation](https://arxiv.org/abs/2611.30041)
- **[Science Robotics 2023]** [Brain-inspired multimodal hybrid neural network for robot place recognition](https://doi.org/10.1126/scirobotics.abm6996)
- **[Nature Communications 2025]** [Hybrid neural networks for continual learning inspired by corticohippocampal circuits](https://doi.org/10.1038/s41467-025-56405-9) · [Code](https://github.com/qqish/CH-HNN)
- **[Nature Machine Intelligence 2020]** [Skills for physical artificial intelligence](https://doi.org/10.1038/s42256-020-00258-y)

<a id="hardware-software-co-design"></a>

### 9.2 Hardware–Software Co-design

- **[Book 1988]** [Mind children: The future of robot and human intelligence](https://books.google.com/books/about/Mind_children.html?id=56mb7XuSx3QC)
- **[Science Robotics 2024]** [Fully neuromorphic vision and control for autonomous drone flight](https://doi.org/10.1126/scirobotics.adi0591)
- **[arXiv 2026]** [BRIDGE: An Open-Source Humanoid Platform via Morphology-Control Co-Design for Physical AI](https://arxiv.org/abs/2609.03497)
- **[arXiv 2025]** [A Survey: Learning Embodied Intelligence from Physical Simulators and World Models](https://arxiv.org/abs/2507.00917v3) · [Code](https://github.com/NJU3DV-LoongGroup/Embodied-World-Models-Survey)
- **[IEEE TPAMI 2026]** [A Survey on Efficient Vision-Language-Action Models](https://doi.org/10.1109/TPAMI.2026.3734740)

<a id="multi-modal-grounding-and-robustness"></a>

### 9.3 Multi-modal Grounding and Robustness

- **[IROS 2024]** [The power of the senses: Generalizable manipulation from vision and touch through masked multimodal learning](https://doi.org/10.1109/iros58592.2024.10802719)
- **[ICLR 2026]** [AnyTouch 2: General Optical Tactile Representation Learning For Dynamic Tactile Perception](https://arxiv.org/abs/2602.09617) · [Code](https://github.com/GeWu-Lab/AnyTouch2)
- **[ICRA 2025]** [PolyTouch: A Robust Multi-Modal Tactile Sensor for Contact-Rich Manipulation Using Tactile-Diffusion Policies](https://doi.org/10.1109/icra55743.2025.11128816) · [arXiv](https://arxiv.org/abs/2504.19341)
- **[CVPR 2022]** [TransFusion: Robust LiDAR-Camera Fusion for 3D Object Detection with Transformers](https://doi.org/10.1109/cvpr52688.2022.00116)
- **[arXiv 2026]** [Can BEV Perception Gracefully Degrade under Sensor Failures?](https://arxiv.org/abs/2605.30983)
- **[ICRA 2024]** [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://doi.org/10.1109/ICRA57147.2024.10611477) · [arXiv](https://arxiv.org/abs/2310.08864) · [Project](https://robotics-transformer-x.github.io/)
- **[RSS 2024]** [Universal manipulation interface: In-the-wild robot teaching without in-the-wild robots](https://doi.org/10.15607/RSS.2024.XX.045) · [arXiv](https://arxiv.org/abs/2402.10329) · [Code](https://github.com/real-stanford/universal_manipulation_interface) · [Project](https://umi-gripper.github.io/)
- **[CoRL 2023]** [Leveraging 3D Reconstruction for Mechanical Search on Cluttered Shelves](https://proceedings.mlr.press/v229/kim23a.html) · [Code](https://github.com/seungyeon-k/Search-for-Grasp-public)
- **[IoTDI 2021]** [milliEye: A Lightweight mmWave Radar and Camera Fusion System for Robust Object Detection](https://doi.org/10.1145/3450268.3453532)
- **[CVPR 2026]** [LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models](https://doi.org/10.1109/CVPR54509.2026.03597) · [Earlier version](https://arxiv.org/abs/2510.13626)
- **[IEEE T-RO 2025]** [Predictive visuo-tactile interactive perception framework for object properties inference](https://doi.org/10.1109/tro.2025.3531816)
- **[CoRL 2018]** [Sim-to-real reinforcement learning for deformable object manipulation](https://proceedings.mlr.press/v87/matas18a.html)
- **[COPA 2026]** [Particle-Based Conformal Prediction for Contact-Aware Uncertainty Calibration in Stratified Configuration Spaces](https://arxiv.org/abs/2608.09166)

<a id="learning-and-training"></a>

### 9.4 Learning and Training

- **[ICLR 2025]** [Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://arxiv.org/abs/2410.18647)
- **[CoRL 2023]** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://proceedings.mlr.press/v229/zitkovich23a.html) · [arXiv](https://arxiv.org/abs/2307.15818) · [Project](https://robotics-transformer2.github.io/) · [Blog](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- **[ICML 2023]** [On Pre-Training for Visuo-Motor Control: Revisiting a Learning-from-Scratch Baseline](https://proceedings.mlr.press/v202/hansen23c.html)
- **[arXiv 2026]** [Spark-0: Scaling Spatially Aligned Tactile Pretraining for Robot Dexterous Manipulation](https://arxiv.org/abs/2610.22342)

<a id="generalization-and-transferability"></a>

### 9.5 Generalization and Transferability

- **[NeurIPS 2021]** [ManiSkill: Generalizable Manipulation Skill Benchmark with Large-Scale Demonstrations](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/eda80a3d5b344bc40f3bc04f65b7a357-Abstract-round2.html) · [arXiv](https://arxiv.org/abs/2107.14483) · [Code](https://github.com/haosulab/ManiSkill) · [Project](https://maniskill.ai/)
- **[CVPR 2023]** [GAPartNet: Cross-Category Domain-Generalizable Object Perception and Manipulation via Generalizable and Actionable Parts](https://doi.org/10.1109/cvpr52729.2023.00684) · [arXiv](https://arxiv.org/abs/2211.05272) · [Code](https://github.com/PKU-EPIC/GAPartNet) · [Project](https://pku-epic.github.io/GAPartNet/)
- **[ICRA 2025]** [D(R, O) Grasp: A Unified Representation of Robot and Object Interaction for Cross-Embodiment Dexterous Grasping](https://doi.org/10.1109/icra55743.2025.11127754) · [Code](https://github.com/zhenyuwei2003/DRO-Grasp) · [Project](https://nus-lins-lab.github.io/drograspweb/)
- **[ICRA 2026]** [Retargeting Matters: General Motion Retargeting for Humanoid Motion Tracking](https://doi.org/10.1109/ICRA57385.2026.11697263)
- **[ICRA 2026]** [OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation and Scene Interaction](https://doi.org/10.1109/ICRA57385.2026.11696487) · [arXiv](https://arxiv.org/abs/2509.26633)

<a id="manipulation-and-dexterity"></a>

### 9.6 Manipulation and Dexterity

- **[ASME JDSMC 1985]** [Impedance Control: An Approach to Manipulation: Part I—Theory](https://doi.org/10.1115/1.3140702)
- **[RSS 2018]** [Differentiable Physics and Stable Modes for Tool-Use and Manipulation Planning](https://doi.org/10.15607/rss.2018.xiv.044) · [Code](https://github.com/MarcToussaint/18-RSS-PhysicalManipulation)
- **[CVPR 2026]** [ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation](https://arxiv.org/abs/2603.15169)
- **[CoRL 2024]** [Mobile ALOHA: Learning Bimanual Mobile Manipulation using Low-Cost Whole-Body Teleoperation](https://proceedings.mlr.press/v270/fu25b.html) · [arXiv](https://arxiv.org/abs/2401.02117) · [Code](https://github.com/MarkFzp/mobile-aloha) · [Project](https://mobile-aloha.github.io/)
- **[IEEE RA-L 2022]** [CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks](https://doi.org/10.1109/lra.2022.3180108) · [arXiv](https://arxiv.org/abs/2112.03227) · [Code](https://github.com/mees/calvin) · [Project](https://lukashermann.github.io/publication/calvin/)
- **[CoRL 2026]** [Chameleon: Control-Indexed Prospective Memory for Visuomotor Manipulation](https://openreview.net/forum?id=TTJ3uxLcxL) · [arXiv](https://arxiv.org/abs/2603.24576) · [Code](https://github.com/gxyes/MARS_Chameleon)
- **[ICRA 2025]** [DexMimicGen: Automated Data Generation for Bimanual Dexterous Manipulation via Imitation Learning](https://doi.org/10.1109/icra55743.2025.11127809) · [Code](https://github.com/NVlabs/dexmimicgen) · [Project](https://dexmimicgen.github.io/)
- **[NeurIPS 2025]** [SAFE: Multitask Failure Detection for Vision-Language-Action Models](https://arxiv.org/abs/2506.09937)
- **[IJRR 2020]** [Learning Dexterous In-Hand Manipulation](https://doi.org/10.1177/0278364919887447) · [arXiv](https://arxiv.org/abs/1808.00177) · [Project](https://openai.com/index/learning-dexterity/)
- **[RSS 2024]** [Tilde: Teleoperation for Dexterous In-Hand Manipulation Learning with a DeltaHand](https://doi.org/10.15607/RSS.2024.XX.128) · [arXiv](https://arxiv.org/abs/2405.18804) · [Code](https://github.com/iamlab-cmu/DeltaHands)
- **[npj Robotics 2026]** [Tactile-reactive gripper with an active palm for dexterous manipulation](https://doi.org/10.1038/s44182-026-00079-y) · [Demo](https://www.youtube.com/watch?v=C6EQ-J-9wrs)

<a id="privacy-security-and-safety"></a>

### 9.7 Privacy, Security, and Safety

- **[arXiv 2018]** [Robot hazards: from safety to security](https://arxiv.org/abs/1806.06681v4)
- **[AI Plus 2026]** [From bits to atoms: A survey of cross-layer safety in Embodied AI](https://doi.org/10.59717/ipj.aiplus.2026.100013)
- **[ACM Computing Surveys 2026]** [Towards Robust and Secure Embodied AI: A Survey on Vulnerabilities and Attacks](https://doi.org/10.1145/3806048)
- **[ICCV 2025]** [Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics](https://arxiv.org/abs/2411.13587)
- **[arXiv 2025]** [Privacy Risks of Robot Vision: A User Study on Image Modalities and Resolution](https://arxiv.org/abs/2505.07766v1)
- **[Computers & Security 2021]** [Privacy preservation in federated learning: An insightful survey from the GDPR perspective](https://doi.org/10.1016/j.cose.2021.102402)
- **[Foundations and Trends® in Robotics 2017]** [A Survey of Methods for Safe Human-Robot Interaction](https://doi.org/10.1561/2300000052)
- **[Results in Engineering 2026]** [Evolution of Safety Requirements in Industrial Robotics: Comparative Analysis of ISO 10218-1/2 (2011 vs. 2025) and Integration of ISO/TS 15066](https://doi.org/10.1016/j.rineng.2026.110486)
- **[Annu. Rev. Control Robot. Auton. Syst. 2022]** [Safe learning in robotics: From learning-based control to safe reinforcement learning](https://doi.org/10.1146/annurev-control-042920-020211)
- **[CoRL 2025]** [Uncertainty-Aware Latent Safety Filters for Avoiding Out-of-Distribution Failures](https://arxiv.org/abs/2505.00779)

[↑ Contents](#table-of-contents)

<a id="conclusion"></a>

## 10. Conclusion

A successful grasp depends on what the sensors can resolve, what the model predicts about contact, and how accurately the gripper can apply force. The survey connects these three questions through the feedback between physical experiments and digital models.

[↑ Contents](#table-of-contents)

---

## Citation

If you find this repository useful for your research, please consider citing our survey:

```bibtex
@article{liu2026physicalai,
  title   = {Physical AI: A Comprehensive Survey of Enabling Technologies From
A Systems Perspective},
  author  = {Liu, Shengding and Zhang, Zhanwei and Lin, Yudi and Li, Zhiying and Lin, Ruxin and Liu, Xiaoqun and Nguyen, Khang and Gao, Ziran and Liao, Guopeng and Mo, Jingxiang and Jiang, Linshan and Yang, Jianfei and Azulay, Osher and Yu, Stella X. and Yu, Philip S. and Yan, Qiben},
  year    = {2026},
}
```

## Contributing

[Open an issue](https://github.com/seitlab/awesome-pai/issues) to report a broken link or suggest a resource. For a pull request, add the title, venue, year, and a stable paper link under the relevant topic. Include code or a project page when available. For sections 4–7, update both the README and the corresponding chapter file.

## Acknowledgements

This list builds on community efforts in Embodied AI, Mobile and Wireless Sensing, AIoT, Cyber-Physical Systems, and Robot Learning. We thank all authors of the papers cited here for their contributions to the field.
