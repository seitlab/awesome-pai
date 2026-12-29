<a id="2-physical-cognition"></a>
<a id="4-physical-cognition-in-pai"></a>
<a id="physical-cognition"></a>

# 5. Physical Cognition

[← Awesome-PAI](README.md#table-of-contents) · 226 survey references

A robot deciding where to place an object needs to represent the scene, predict how it will change, and recall what happened on earlier attempts. This section connects those decisions to planning and action generation.

<p align="center">
  <a href="figures/cognition.png"><img src="figures/cognition.png" width="830" alt="State representations feed world models, memory, reasoning, and planning, with physical and human alignment."></a>
</p>

## Table of Contents

- [5.1 State Representation and Abstraction](#state-representation-and-abstraction)
  - [5.1.1 State Abstraction](#state-abstraction)
  - [5.1.2 Structured World Representations](#structured-world-representations)
- [5.2 World Models](#world-models)
  - [5.2.1 Latent Predictive World Models](#latent-predictive-world-models)
  - [5.2.2 Generative and Interactive World Models](#generative-and-interactive-world-models)
  - [5.2.3 Geometric and Structured World Models](#geometric-and-structured-world-models)
- [5.3 Reasoning and Planning](#reasoning-and-planning)
  - [5.3.1 Task Specification and Problem Formulation](#task-specification-and-problem-formulation)
  - [5.3.2 Motion Planning](#motion-planning)
  - [5.3.3 Foundation Model–Based Reasoning and Planning](#foundation-model-based-reasoning-and-planning)
  - [5.3.4 Vision-Language-Action and Action Representations](#vision-language-action-and-action-representations)
  - [5.3.5 Computational Brain Models](#computational-brain-models)
- [5.4 Memory](#memory)
  - [5.4.1 Short-Term Memory](#short-term-memory)
  - [5.4.2 Long-Term Memory](#long-term-memory)
- [5.5 Alignment](#alignment)
  - [5.5.1 Alignment with Physical World](#alignment-with-physical-world)
  - [5.5.2 Alignment with Human Value](#alignment-with-human-value)
- [5.6 Future Directions](#future-directions-cognition)
- [Further reading](#further-reading-5)

## Surveys and position papers

- **[arXiv 2025]** [Physical AI Agents: Integrating Cognitive Intelligence with Real-World Action](https://arxiv.org/abs/2501.08944v1)
- **[IEEE TPAMI 2026]** [Aligning Perception, Reasoning, Modeling and Interaction: A Survey on Physical AI](https://doi.org/10.1109/TPAMI.2026.3703038) · [arXiv](https://arxiv.org/abs/2510.04978) · [Code](https://github.com/AI4Phys/Awesome-AI-for-Physics)
- **[arXiv 2025]** [A Survey: Learning Embodied Intelligence from Physical Simulators and World Models](https://arxiv.org/abs/2507.00917v3) · [Code](https://github.com/NJU3DV-LoongGroup/Embodied-World-Models-Survey)

<a id="state-representation-and-abstraction"></a>

## 5.1 State Representation and Abstraction

- **[CVPR 2021]** [MP3: A Unified Model to Map, Perceive, Predict and Plan](https://doi.org/10.1109/cvpr46437.2021.01417) · [Project](https://sergiocasas.github.io/publication/mp3/)

<a id="state-abstraction"></a>

### 5.1.1 State Abstraction

- **[ICLR 2026]** [Capturing Visual Environment Structure Correlates with Control Performance](https://arxiv.org/abs/2602.04880)
- **[ICML 2025]** [DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983)
- **[ICML 2020]** [CURL: Contrastive Unsupervised Representations for Reinforcement Learning](https://proceedings.mlr.press/v119/laskin20a.html) · [Code](https://github.com/MishaLaskin/curl) · [Project](https://mishalaskin.github.io/curl/)
- **[arXiv 2026]** [V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning](https://arxiv.org/abs/2603.14482)
- **[CVPR 2020]** [VectorNet: Encoding HD Maps and Agent Dynamics From Vectorized Representation](https://doi.org/10.1109/cvpr42600.2020.01154)
- **[IROS 2026]** [Spotlighting Task-Relevant Features: Object-Centric Representations for Better Generalization in Robotic Manipulation](https://doi.org/10.1109/IROS61738.2026.11776062) · [arXiv](https://arxiv.org/abs/2601.21416)
- **[arXiv 2026]** [GAVEL: Graph World Models for Verified and Efficient Long-Horizon LLM Task Planning](https://arxiv.org/abs/2609.19315)

<a id="structured-world-representations"></a>

### 5.1.2 Structured World Representations

- **[IEEE TPAMI 2025]** [BEVFormer: Learning Bird’s-Eye-View Representation From LiDAR-Camera via Spatiotemporal Transformers](https://doi.org/10.1109/TPAMI.2024.3515454)
- **[ICLR 2026]** [GaussianFusion: Unified 3D Gaussian Representation for Multi-Modal Fusion Perception](https://arxiv.org/abs/2607.00746)
- **[ECCV 2026]** [BEVLM: Distilling Semantic Knowledge from LLMs into Bird's-Eye View Representations](https://arxiv.org/abs/2603.06576)
- **[CVPR 2023]** [Implicit Occupancy Flow Fields for Perception and Prediction in Self-Driving](https://doi.org/10.1109/CVPR52729.2023.00139) · [Project](https://waabi.ai/research/implicito)
- **[ECCV 2024]** [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://doi.org/10.1007/978-3-031-72624-8_4) · [arXiv](https://arxiv.org/abs/2311.16038) · [Code](https://github.com/wzzheng/OccWorld) · [Project](https://wzzheng.net/OccWorld/)
- **[arXiv 2026]** [SparseWorld: Enhancing End-to-End Autonomous Driving via World Models with Sparse Scene Representation](https://arxiv.org/abs/2605.24354)
- **[arXiv 2026]** [ChronoGraph: Functional 4D Scene Graphs with Vision-Language Models for Interaction Understanding and Grounded Planning](https://arxiv.org/abs/2609.39665)

<a id="world-models"></a>

## 5.2 World Models

- **[ACM Computing Surveys 2026]** [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://doi.org/10.1145/3746449) · [Code](https://github.com/tsinghua-fib-lab/World-Model)
- **[NeurIPS 2018]** [Recurrent World Models Facilitate Policy Evolution](https://proceedings.neurips.cc/paper/2018/hash/2de5d16682c3c35007e4e92982f1a2ba-Abstract.html) · [Code](https://github.com/hardmaru/WorldModelsExperiments) · [Project](https://worldmodels.github.io/)
- **[OpenReview 2022]** [A Path Towards Autonomous Machine Intelligence](https://openreview.net/forum?id=BZ5a1r-kVsf)
- **[arXiv 2026]** [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080)
- **[arXiv 2026]** [World Action Models: A Survey](https://arxiv.org/abs/2606.20781)

<a id="latent-predictive-world-models"></a>

### 5.2.1 Latent Predictive World Models

- **[arXiv 2025]** [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527)
- **[arXiv 2026]** [H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning](https://arxiv.org/abs/2610.06805)
- **[ICML 2019]** [Learning Latent Dynamics for Planning from Pixels](https://proceedings.mlr.press/v97/hafner19a.html) · [Code](https://github.com/google-research/planet) · [Project](https://planetrl.github.io/)
- **[ICLR 2020]** [Dream to Control: Learning Behaviors by Latent Imagination](https://openreview.net/forum?id=S1lOTC4tDS) · [Code](https://github.com/google-research/dreamer) · [Project](https://dreamrl.github.io/)
- **[CoRL 2022]** [DayDreamer: World Models for Physical Robot Learning](https://proceedings.mlr.press/v205/wu23c.html) · [Code](https://github.com/danijar/daydreamer) · [Project](https://www.escontrela.me/daydreamer/)
- **[CVPR 2023]** [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://doi.org/10.1109/cvpr52729.2023.01499) · [Code](https://github.com/facebookresearch/ijepa)
- **[Transactions on Machine Learning Research 2024]** [Revisiting Feature Prediction for Learning Visual Representations from Video](https://openreview.net/forum?id=QaCCuDfBk2) · [arXiv](https://arxiv.org/abs/2404.08471) · [Code](https://github.com/facebookresearch/jepa)
- **[arXiv 2025]** [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985v1) · [Code](https://github.com/facebookresearch/vjepa2) · [Project](https://ai.meta.com/research/vjepa/)

<a id="generative-and-interactive-world-models"></a>

### 5.2.2 Generative and Interactive World Models

- **[ICLR 2026]** [Ctrl-World: A Controllable Generative World Model for Robot Manipulation](https://arxiv.org/abs/2510.10125)
- **[Web 2025]** [Genie 3: A new frontier for world models](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)
- **[Report 2024]** [Video Generation Models as World Simulators](https://openai.com/index/video-generation-models-as-world-simulators/)
- **[ICML 2024]** [Genie: Generative Interactive Environments](https://proceedings.mlr.press/v235/bruce24a.html) · [Project](https://sites.google.com/view/genie-2024/home)
- **[ICLR 2025]** [Diffusion Models Are Real-Time Game Engines](https://proceedings.iclr.cc/paper_files/paper/2025/file/b71ecea210f7159f31e46631fe5c838f-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2408.14837) · [Project](https://gamengen.github.io/)
- **[arXiv 2023]** [GAIA-1: A Generative World Model for Autonomous Driving](https://arxiv.org/abs/2309.17080v1) · [Project](https://anthonyhu.github.io/gaia1)
- **[ECCV 2024]** [DriveDreamer: Towards Real-World-Driven World Models for Autonomous Driving](https://doi.org/10.1007/978-3-031-73195-2_4) · [arXiv](https://arxiv.org/abs/2309.09777) · [Code](https://github.com/JeffWang987/DriveDreamer) · [Project](https://drivedreamer.github.io/)
- **[arXiv 2025]** [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575v3) · [Code](https://github.com/nvidia-cosmos) · [Project](https://www.nvidia.com/en-us/ai/cosmos/)

<a id="geometric-and-structured-world-models"></a>

### 5.2.3 Geometric and Structured World Models

- **[arXiv 2026]** [OccWAM: Occupancy World-Action Models with Joint Scene-to-Ego Flow Matching](https://arxiv.org/abs/2610.17688)
- **[arXiv 2026]** [VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB](https://arxiv.org/abs/2612.40194)
- **[AAAI 2025]** [Driving in the Occupancy World: Vision-Centric 4D Occupancy Forecasting and Planning via World Models for Autonomous Driving](https://doi.org/10.1609/aaai.v39i9.33010) · [Code](https://github.com/yuyang-cloud/Drive-OccWorld) · [Project](https://drive-occworld.github.io/)
- **[arXiv 2025]** [Occupancy World Model for Robots](https://arxiv.org/abs/2505.05512v1)
- **[ICML 2024]** [3D-VLA: A 3D Vision-Language-Action Generative World Model](https://proceedings.mlr.press/v235/zhen24a.html) · [Paper](https://peihaochen.github.io/files/publications/3DVLA.pdf) · [arXiv](https://arxiv.org/abs/2403.09631) · [Code](https://github.com/UMass-Embodied-AGI/3D-VLA)
- **[arXiv 2026]** [WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation](https://arxiv.org/abs/2611.25251)
- **[arXiv 2026]** [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592)

<a id="reasoning-and-planning"></a>

## 5.3 Reasoning and Planning

<a id="task-specification-and-problem-formulation"></a>

### 5.3.1 Task Specification and Problem Formulation

- **[Artificial Intelligence 1971]** [Strips: A new approach to the application of theorem proving to problem solving](https://doi.org/10.1016/0004-3702(71)90010-5)
- **[Book 2006]** [Planning Algorithms](https://lavalle.pl/planning/)
- **[ISRR 2026]** [Actively Resolving Contextual Uncertainty for Underspecified Tasks in Natural Language](https://arxiv.org/abs/2609.30428)

<a id="motion-planning"></a>

### 5.3.2 Motion Planning

#### Sampling-based planning

- **[Technical report 1998]** [Rapidly-Exploring Random Trees: A New Tool for Path Planning](https://msl.cs.uiuc.edu/~lavalle/papers/Lav98c.pdf)
- **[IJRR 2011]** [Sampling-based algorithms for optimal motion planning](https://doi.org/10.1177/0278364911406761)
- **[ICRA 2024]** [Motions in Microseconds via Vectorized Sampling-Based Planning](https://doi.org/10.1109/ICRA57147.2024.10611190)
- **[IROS 2026]** [Fast Asymptotically Optimal Kinodynamic Planning via Vectorization](https://arxiv.org/abs/2607.03987)
- **[IEEE T-RO 1996]** [Probabilistic roadmaps for path planning in high-dimensional configuration spaces](https://doi.org/10.1109/70.508439)
- **[Journal of Software Engineering for Robotics 2014]** [Reducing the Barrier to Entry of Complex Robotic Software: A MoveIt! Case Study](https://doi.org/10.6092/JOSER_2014_05_01_p3) · [arXiv](https://arxiv.org/abs/1404.3785) · [Code](https://github.com/moveit/moveit1)

#### Optimization-based planning

- **[arXiv 2023]** [cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation](https://arxiv.org/abs/2310.17274)
- **[arXiv 2026]** [cuRoboV2-Fast: Fast Torque-Limited Collision-Free Motion Planning](https://arxiv.org/abs/2611.06913)
- **[ICRA 2009]** [CHOMP: Gradient optimization techniques for efficient motion planning](https://doi.org/10.1109/robot.2009.5152817)
- **[IJRR 2014]** [Motion planning with sequential convex optimization and convex collision checking](https://doi.org/10.1177/0278364914528132) · [Code](https://github.com/joschu/trajopt) · [Project](https://rll.berkeley.edu/trajopt/ijrr/)
- **[RSS 2018]** [Differentiable Physics and Stable Modes for Tool-Use and Manipulation Planning](https://doi.org/10.15607/rss.2018.xiv.044) · [Code](https://github.com/MarcToussaint/18-RSS-PhysicalManipulation)

#### Task and motion planning

- **[Annu. Rev. Control Robot. Auton. Syst. 2021]** [Integrated Task and Motion Planning](https://doi.org/10.1146/annurev-control-091420-084139)
- **[ICAPS 2020]** [PDDLStream: Integrating Symbolic Planners and Blackbox Samplers via Optimistic Adaptive Planning](https://doi.org/10.1609/ICAPS.V30I1.6739) · [Code](https://github.com/caelan/pddlstream)
- **[RSS 2020]** [Deep Visual Reasoning: Learning to Predict Action Sequences for Task and Motion Planning from an Initial Scene Image](https://doi.org/10.15607/rss.2020.xvi.003)
- **[arXiv 2026]** [Imagine-TAMP: Imagination-Guided Task and Motion Planning in Partial Observability](https://arxiv.org/abs/2609.20396)
- **[CoRL 2023]** [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://proceedings.mlr.press/v205/huang23c.html) · [Project](https://innermonologue.github.io/)
- **[CoRL 2023]** [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) · [Code](https://github.com/google-research/google-research/tree/master/saycan) · [Project](https://say-can.github.io/)
- **[arXiv 2026]** [Evidence-Gated Task and Motion Planning with Vision-Language Models](https://arxiv.org/abs/2608.20084)
- **[IJRR 2025]** [LLM-GROP: Visually grounded robot task and motion planning with large language models](https://doi.org/10.1177/02783649251378196) · [Code](https://github.com/bu-air-lab/llm-grop)
- **[ICRA 2026]** [Manual2Skill++: Connector-Aware General Robotic Assembly from Instruction Manuals via Vision-Language Models](https://doi.org/10.1109/ICRA57385.2026.11696095) · [arXiv](https://arxiv.org/abs/2510.16344) · [Project](https://nus-lins-lab.github.io/Manual2SkillPP/)

#### Learning-based planning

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

### 5.3.3 Foundation Model–Based Reasoning and Planning

- **[arXiv 2026]** [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)

#### Vision-language models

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

#### Audio foundation models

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

#### Foundation models for sensor data

- **[arXiv 2026]** [IMUDINO: Self-distilled Foundation Model for Inertial Sensing](https://arxiv.org/abs/2611.07437)
- **[arXiv 2026]** [Evaluating Tactile Foundation Models for End-to-End Imitation Learning in Contact-Rich Manipulation](https://arxiv.org/abs/2611.00957)
- **[arXiv 2026]** [Inertia-1: An Open Exploration of Wearable Motion Foundation Models](https://arxiv.org/abs/2607.06617)
- **[arXiv 2026]** [SOTER: A Generative Time-Series Foundation Model for Wearable Human Physiological Signals](https://arxiv.org/abs/2609.16804)
- **[UbiComp/ISWC Adjunct 2023]** [Towards LLMs for Sensor Data: Multi-Task Self-Supervised Learning](https://doi.org/10.1145/3594739.3610745)
- **[SenSys-ML 2024]** [LLMSense: Harnessing LLMs for High-level Reasoning Over Spatiotemporal Sensor Traces](https://doi.org/10.1109/SenSys-ML62579.2024.00007) · [arXiv](https://arxiv.org/abs/2403.19857)

<a id="vision-language-action-and-action-representations"></a>

### 5.3.4 Vision-Language-Action and Action Representations

- **[arXiv 2026]** [LAP: Language-Action Pre-Training Enables Zero-shot Cross-Embodiment Transfer](https://arxiv.org/abs/2602.10556)

#### Representative systems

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

#### Action representation and decoding

- **[arXiv 2026]** [Kinematic MeanFlow: One-Step Action Generation Policy for Robotic Foundation Models](https://arxiv.org/abs/2610.00864)
- **[RSS 2023]** [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://doi.org/10.15607/rss.2023.xix.026) · [Code](https://github.com/real-stanford/diffusion_policy) · [Project](https://diffusion-policy.cs.columbia.edu/)
- **[RSS 2026]** [Action-to-Action Flow Matching](https://doi.org/10.15607/RSS.2026.XXII.209) · [arXiv](https://arxiv.org/abs/2602.07322) · [Project](https://lorenzo-0-0.github.io/A2A_Flow_Matching)
- **[RSS 2023]** [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://doi.org/10.15607/RSS.2023.XIX.016) · [Code](https://github.com/tonyzhaozh/act) · [Project](https://tonyzhaozh.github.io/aloha/)
- **[RSS 2025]** [FAST: Efficient Action Tokenization for Vision-Language-Action Models](https://doi.org/10.15607/RSS.2025.XXI.012) · [arXiv](https://arxiv.org/abs/2501.09747)
- **[IEEE TNNLS 2026]** [A Survey on Vision-Language-Action Models for Embodied AI](https://doi.org/10.1109/TNNLS.2025.3650584) · [arXiv](https://arxiv.org/abs/2405.14093)
- **[RSS 2025]** [Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://doi.org/10.15607/RSS.2025.XXI.017) · [Paper](https://roboticsproceedings.org/rss21/p017.html)

<a id="computational-brain-models"></a>

### 5.3.5 Computational Brain Models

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

## 5.4 Memory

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

### 5.4.1 Short-Term Memory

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

### 5.4.2 Long-Term Memory

- **[Proceedings of the IEEE 2026]** [Human-Inspired Perspectives: A Survey on AI Long-Term Memory](https://doi.org/10.1109/JPROC.2026.3713201) · [arXiv](https://arxiv.org/abs/2411.00489)
- **[Neural Networks 2019]** [Continual lifelong learning with neural networks: A review](https://doi.org/10.1016/j.neunet.2019.01.012)
- **[arXiv 2025]** [Personalized Artificial General Intelligence (AGI) via Neuroscience-Inspired Continuous Learning Systems](https://arxiv.org/abs/2504.20109v1)
- **[Nature Communications 2025]** [Hybrid neural networks for continual learning inspired by corticohippocampal circuits](https://doi.org/10.1038/s41467-025-56405-9) · [Code](https://github.com/qqish/CH-HNN)
- **[ICRA 2025]** [KARMA: Augmenting Embodied AI Agents with Long-and-short Term Memory Systems](https://doi.org/10.1109/icra55743.2025.11128047) · [arXiv](https://arxiv.org/abs/2409.14908)

#### Episodic memory

- **[arXiv 2020]** [A Proposal for Intelligent Agents with Episodic Memory](https://arxiv.org/abs/2005.03182v1)
- **[ICLR 2026]** [Scaling up Memory for Robotic Control via Experience Retrieval](https://openreview.net/forum?id=1dH4ARGdwD)
- **[ICRA 2025]** [ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation](https://doi.org/10.1109/icra55743.2025.11127706) · [arXiv](https://arxiv.org/abs/2409.13682)
- **[IEEE RA-L 2018]** [Deep Episodic Memory: Encoding, Recalling, and Predicting Episodic Experiences for Robot Action Execution](https://doi.org/10.1109/lra.2018.2860057) · [Code](https://github.com/jonasrothfuss/DeepEpisodicMemory)
- **[Nature Communications 2021]** [Robust high-dimensional memory-augmented neural networks](https://doi.org/10.1038/s41467-021-22364-0)
- **[eLife 2022]** [A neural network model of when to retrieve and encode episodic memories](https://doi.org/10.7554/eLife.74445) · [Code](https://github.com/qihongl/learn-hippo)
- **[Scientific Reports 2025]** [A scalable reinforcement learning framework inspired by hippocampal memory mechanisms for efficient contextual and sequential decision making](https://doi.org/10.1038/s41598-025-10586-x)
- **[CoRL 2026]** [Chameleon: Control-Indexed Prospective Memory for Visuomotor Manipulation](https://openreview.net/forum?id=TTJ3uxLcxL) · [arXiv](https://arxiv.org/abs/2603.24576) · [Code](https://github.com/gxyes/MARS_Chameleon)
- **[SaTML 2025]** [Episodic Memory in AI Agents Poses Risks that Should be Studied and Mitigated](https://doi.org/10.1109/satml64287.2025.00024) · [arXiv](https://arxiv.org/abs/2501.11739)

#### Semantic memory

- **[arXiv 2026]** [GAM: Hierarchical Graph-based Agentic Memory for LLM Agents](https://arxiv.org/abs/2604.12285)
- **[ACL 2026]** [StructMem: Structured Memory for Long-Horizon Behavior in LLMs](https://arxiv.org/abs/2604.21748)
- **[arXiv 2025]** [Decentralizing AI Memory: SHIMI, a Semantic Hierarchical Memory Index for Scalable Agent Reasoning](https://arxiv.org/abs/2504.06135v1)
- **[EACL 2026]** [H-MEM: Hierarchical Memory for High-Efficiency Long-Term Reasoning in LLM Agents](https://doi.org/10.18653/v1/2026.eacl-long.15) · [Paper](https://aclanthology.org/2026.eacl-long.15/) · [arXiv](https://arxiv.org/abs/2507.22925)
- **[IJCAI 2025]** [AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents](https://doi.org/10.24963/ijcai.2025/2) · [Code](https://github.com/AIRI-Institute/AriGraph)
- **[arXiv 2025]** [MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957v1) · [Code](https://github.com/Mirix-AI/MIRIX) · [Docs](https://docs.mirix.io/)
- **[ECAI 2025]** [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://doi.org/10.3233/FAIA251160) · [arXiv](https://arxiv.org/abs/2504.19413) · [Code](https://github.com/mem0ai/mem0) · [Project](https://mem0.ai/)
- **[IEEE Access 2026]** [PersonalAI: A Systematic Comparison of Knowledge Graph Storage and Retrieval Approaches for Personalized LLM agents](https://doi.org/10.1109/ACCESS.2026.3682941) · [arXiv](https://arxiv.org/abs/2506.17001)

<a id="memory-access-and-retrieval-rag"></a>

#### Memory retrieval and RAG

- **[arXiv 2024]** [Embodied-RAG: General Non-parametric Embodied Memory for Retrieval and Generation](https://arxiv.org/abs/2409.18313)
- **[CISCE 2025]** [Context-Guided Dynamic Retrieval for Improving Generation Quality in RAG Models](https://doi.org/10.1109/CISCE65916.2025.11065272) · [arXiv](https://arxiv.org/abs/2504.19436)
- **[Findings of ACL 2025]** [Towards Adaptive Memory-Based Optimization for Enhanced Retrieval-Augmented Generation](https://doi.org/10.18653/v1/2025.findings-acl.418)
- **[NeurIPS 2020]** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)
- **[EMNLP 2025]** [Retrieval-Augmented Generation with Hierarchical Knowledge](https://doi.org/10.18653/v1/2025.findings-emnlp.321) · [Paper](https://aclanthology.org/2025.findings-emnlp.321/) · [arXiv](https://arxiv.org/abs/2503.10150) · [Code](https://github.com/hhy-huang/HiRAG)
- **[Information and Communication Technology 2025]** [Enhancing Retrieval Augmented Generation with Hierarchical Text Segmentation Chunking](https://doi.org/10.1007/978-981-96-4288-5_17)
- **[ICML 2026]** [Memory is Reconstructed, Not Retrieved: Graph Memory for LLM Agents](https://arxiv.org/abs/2606.06036)

#### Procedural memory

- **[Journal of Intelligent & Robotic Systems 2024]** [A Procedural Constructive Learning Mechanism with Deep Reinforcement Learning for Cognitive Agents](https://doi.org/10.1007/s10846-024-02064-9)
- **[Topics in Cognitive Science 2021]** [Reinforcement Learning for Production‐Based Cognitive Models](https://doi.org/10.1111/tops.12546)
- **[ICRA 2024]** [LOTUS: Continual Imitation Learning for Robot Manipulation Through Unsupervised Skill Discovery](https://arxiv.org/abs/2311.02058)
- **[CoRL 2026]** [MobiAgent: Dual-Loop Recursive Policy Self-Improvement for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2610.03476)

<a id="alignment"></a>

## 5.5 Alignment

- **[ICRA 2025]** [Jailbreaking LLM-Controlled Robots](https://doi.org/10.1109/icra55743.2025.11128119) · [arXiv](https://arxiv.org/abs/2410.13691)
- **[International Journal of Social Robotics 2025]** [LLM-Driven Robots Risk Enacting Discrimination, Violence, and Unlawful Actions](https://doi.org/10.1007/s12369-025-01301-x) · [arXiv](https://arxiv.org/abs/2406.08824)

<a id="alignment-with-physical-world"></a>

### 5.5.1 Alignment with Physical World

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

### 5.5.2 Alignment with Human Value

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

<a id="future-directions"></a>

<a id="future-directions-cognition"></a>

## 5.6 Future Directions

How can an agent compare possible actions before execution, retain useful experience across tasks, and adapt its plans to physical constraints and human feedback?

- **[ICML 2026]** [RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies](https://arxiv.org/abs/2603.04639)
- **[arXiv 2026]** [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272)

<a id="further-reading-5"></a>

## Further reading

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

---

[↑ Contents](#table-of-contents) · [All sections](README.md#table-of-contents) · [Next → §6 Physical Actuation and Execution](README.md#physical-actuation-and-execution)
