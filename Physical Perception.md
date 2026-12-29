<a id="1-physical-perception"></a>
<a id="4-physical-perception-in-pai"></a>
<a id="physical-perception"></a>

# 4. Physical Perception

[← Awesome-PAI](README.md#table-of-contents) · 185 survey references

The choice of sensor determines what a system can observe. This section follows signals from their physical origin through estimation and fusion to the perception of objects, scenes, and people.

<p align="center">
  <a href="figures/perception.png"><img src="figures/perception.png" width="850" alt="Wireless, acoustic, visual, tactile, and other signals support object, scene, and human perception."></a>
</p>

## Table of Contents

- [4.1 Perception Modalities](#perception-modalities)
- [4.2 Physics-Informed Perception](#physics-informed-perception)
  - [4.2.1 Signal Propagation Modeling](#signal-propagation-modeling)
  - [4.2.2 Phase and Frequency Dynamics Modeling](#phase-and-frequency-dynamics-modeling)
  - [4.2.3 Physical Interaction and Transduction Modeling](#physical-interaction-and-transduction-modeling)
- [4.3 Data-Driven Perception](#data-driven-perception)
  - [4.3.1 Task-Specific Discriminative Perception](#task-specific-discriminative-perception)
  - [4.3.2 Data-Efficient Perception](#data-efficient-perception)
- [4.4 Generative Perception](#generative-perception)
  - [4.4.1 Semantic World Understanding](#semantic-world-understanding)
  - [4.4.2 Sensor-grounded Reasoning](#sensor-grounded-reasoning)
  - [4.4.3 Sensor Data Synthesis](#sensor-data-synthesis)
- [4.5 Sensor Fusion and Multimodal Perception](#sensor-fusion-and-multimodal-perception)
  - [4.5.1 Architectural Fusion Strategies](#architectural-fusion-strategies)
  - [4.5.2 Cross-Modal Association and Robustness](#cross-modal-association-and-robustness)
  - [4.5.3 Spatiotemporal, Collaborative, and Foundation-Model Fusion](#spatiotemporal-collaborative-and-foundation-model-fusion)
- [4.6 Perception Tasks](#perception-tasks)
  - [4.6.1 Object Perception](#object-perception)
  - [4.6.2 Scene Perception](#scene-perception)
  - [4.6.3 Human Perception](#human-perception)
- [4.7 Future Directions](#future-directions-perception)
- [Further reading](#further-reading-4)

<a id="perception-modalities"></a>

## 4.1 Perception Modalities

### Optical

- **[MobiCom 2022]** [MobiDepth: Real-Time Depth Estimation Using On-Device Dual Cameras](https://doi.org/10.1145/3495243.3560517)
- **[MobiCom 2023]** [MobiSpectral: Hyperspectral Imaging on Mobile Devices](https://doi.org/10.1145/3570361.3613296)
- **[MobiSys 2025]** [MobiChem: A Ubiquitous Smartphone-Based Toolkit for Practical Fruit Monitoring and Analysis](https://doi.org/10.1145/3711875.3729135)
- **[MobiCom 2026]** [Detecting Liquid Food Adulteration with Mobile Hyperspectral Analysis based on RGB Camera](https://doi.org/10.1145/3795866.3796676)
- **[MobiCom 2026]** [When Mobile ToF Meets Micro-Vibration: Multi-Point kHz-Frequency Sensing using Laser Speckle](https://doi.org/10.1145/3795866.3796680)

### Acoustic

- **[IMWUT 2022]** [Enabling Contact-free Acoustic Sensing under Device Motion](https://doi.org/10.1145/3550329)
- **[SenSys 2025]** [RAM-Hand: Robust Acoustic Multi-Hand Pose Reconstruction Using a Microphone Array](https://doi.org/10.1145/3715014.3722055)
- **[MobiSys 2026]** [Phonotonos: Through-Skin Ultrasonic Blood Flow Sensing Using Smartphones](https://doi.org/10.1145/3745756.3809246)
- **[MobiSys 2026]** [ZA-SLAM: Leveraging Vision-Language Model for Zero-Shot Acoustic SLAM](https://doi.org/10.1145/3745756.3809218)

### Tactile

- **[Frontiers in Robotics and AI 2022]** [Tactile Sensing for Minimally Invasive Surgery: Conventional Methods and Potential Emerging Tactile Technologies](https://doi.org/10.3389/frobt.2021.705662)
- **[UIST 2024]** [HandPad: Make Your Hand an On-the-go Writing Pad via Human Capacitance](https://doi.org/10.1145/3654777.3676328)
- **[MobiCom 2026]** [MoiréSkin: Ultra-Sensitive Sensor-Actuator Visuo-Tactile Skin using Moiré Patterns](https://doi.org/10.1145/3795866.3844463)
- **[arXiv 2026]** [N₀-Foundation: Towards the Age of Tactile Intelligence](https://arxiv.org/abs/2608.29601)

### RF

- **[MobiCom 2021]** [Millimetro: mmWave retro-reflective tags for accurate, long range localization](https://doi.org/10.1145/3447993.3448627)
- **[MobiCom 2024]** [Around the Corner mmWave Imaging in Practical Environments](https://doi.org/10.1145/3636534.3690671)
- **[SenSys 2025]** [Proteus: Enhanced mmWave Leaf Wetness Detection with Cross-Modality Knowledge Transfer](https://doi.org/10.1145/3715014.3722052)
- **[MobiSys 2026]** [MuPose: Breaking the Scalability Barrier of mmWave Multi-User Pose Estimation in the Wild](https://doi.org/10.1145/3745756.3809227)

### Thermal

- **[IMWUT 2023]** [FeverPhone: Accessible Core-Body Temperature Sensing for Fever Monitoring Using Commodity Smartphones](https://doi.org/10.1145/3580850)
- **[IPSN 2020]** [LOCI: Privacy-aware, Device-free, Low-power Localization of Multiple Persons using IR Sensors](https://doi.org/10.1109/ipsn48710.2020.00018)
- **[CHI 2023]** [HotFoot: Foot-Based User Identification Using Thermal Imaging](https://doi.org/10.1145/3544548.3580924)
- **[MobiSys 2026]** [TIPS: Thermal Image based Plastics Sorting](https://doi.org/10.1145/3745756.3809202)
- **[MobiCom 2026]** [TAP3D: Thermal-Assisted 3D Human Point Clouds](https://doi.org/10.1145/3795866.3844491)

### Magnetic

- **[IMWUT 2024]** [MagDesk: Interactive Tabletop Workspace Based on Passive Magnetic Tracking](https://doi.org/10.1145/3699756)
- **[MobiCom 2023]** [Magnetic Backscatter for In-body Communication and Localization](https://doi.org/10.1145/3570361.3613301)
- **[MobiCom 2022]** [Automatic calibration of magnetic tracking](https://doi.org/10.1145/3495243.3567653)
- **[MobiCom 2024]** [Polaris: Accurate, Vision-free Fiducials for Mobile Robots with Magnetic Constellation](https://doi.org/10.1145/3636534.3690711)
- **[IMWUT 2023]** [MagDot: Drift-free, wearable joint angle tracking at low cost](https://doi.org/10.1145/3631423)
- **[SenSys 2026]** [MagTach: Non-Intrusive Long-Range Magnetic Tachometry via Harmonic-Aware Inductive Sensing](https://doi.org/10.1145/3774906.3802772)
- **[arXiv 2026]** [A Tightly Coupled Magnetic-Inertial SLAM System for Field Robots](https://arxiv.org/abs/2611.03106)

### Inertial

- **[ACM TOCHI 2023]** [SparseIMU: Computational Design of Sparse IMU Layouts for Sensing Fine-grained Finger Microgestures](https://doi.org/10.1145/3569894)
- **[UIST 2023]** [SmartPoser: Arm Pose Estimation with a Smartphone and Smartwatch Using UWB and IMU Data](https://doi.org/10.1145/3586183.3606821)
- **[IMWUT 2023]** [Optimization-Free Test-Time Adaptation for Cross-Person Activity Recognition](https://doi.org/10.1145/3631450)
- **[IMWUT 2023]** [SF-Adapter: Computational-Efficient Source-Free Domain Adaptation for Human Activity Recognition](https://doi.org/10.1145/3631428)
- **[MobiCom 2026]** [ViPoser: Sparse-IMU Based Human Pose Estimation with Distilled Vision Foundation Priors](https://doi.org/10.1145/3795866.3844462)
- **[MobiSys 2026]** [Physical Self-Supervised Learning: IMU Sensing without Manual Labels](https://doi.org/10.1145/3745756.3809252)

### Sensing across modalities

- **[ICRA 2026]** [OmniVLA: Physically-Grounded Multimodal VLA with Unified Multi-Sensor Perception for Robotic Manipulation](https://arxiv.org/abs/2511.01210)
- **[arXiv 2025]** [Wave-Former: Through-Occlusion 3D Reconstruction via Wireless Shape Completion](https://arxiv.org/abs/2511.14152)
- **[arXiv 2026]** [Learning Physical Interaction: A Survey of Tactile- and Force-aware Robot Learning](https://arxiv.org/abs/2608.07558)
- **[NeurIPS 2026]** [MITO: A Millimeter-Wave Dataset and Simulator for Non-Line-of-Sight Perception](https://openreview.net/forum?id=hJlnaYhXuZ)

[↑ Contents](#table-of-contents)

<a id="physics-informed-perception"></a>

## 4.2 Physics-Informed Perception

<a id="signal-propagation-modeling"></a>

### 4.2.1 Signal Propagation Modeling

- **[MobiCom 2026]** [XRLoc3D: Single UWB Receiver Array for Real-Time 3D Localization](https://doi.org/10.1145/3795866.3844454)
- **[SenSys 2026]** [Millimeter-Scale Absolute Carrier Phase-Based Localization in Multi-Band Systems](https://doi.org/10.1145/3774906.3800494)
- **[MobiCom 2020]** [Voice localization using nearby wall reflections](https://doi.org/10.1145/3372224.3380884)
- **[SenSys 2024]** [Locating Your Smart Devices with a Single Speaker](https://doi.org/10.1145/3666025.3699320)
- **[MobiSys 2024]** [Enabling 6D Pose Tracking on Your Acoustic Devices](https://doi.org/10.1145/3643832.3661875)
- **[MobiSys 2023]** [Hawkeye: Hectometer-range Subcentimeter Localization for Large-scale mmWave Backscatter](https://doi.org/10.1145/3581791.3596869)
- **[MobiCom 2025]** [Scalable and Low Power Localization for Underwater Robots](https://doi.org/10.1145/3680207.3765265)

<a id="phase-and-frequency-dynamics-modeling"></a>

### 4.2.2 Phase and Frequency Dynamics Modeling

- **[SenSys 2026]** [GigaFlex: Contactless Monitoring of Muscle Vibrations During Exercise with a Chaos-Inspired Radar](https://doi.org/10.1145/3774906.3802776)
- **[MobiCom 2020]** [mmVib: micrometer-level vibration measurement with mmwave radar](https://doi.org/10.1145/3372224.3419202)
- **[MobiSys 2023]** [DF-Sense: Multi-user Acoustic Sensing for Heartbeat Monitoring with Dualforming](https://doi.org/10.1145/3581791.3596867)
- **[arXiv 2026]** [RT-VSS: In-House Ray Tracing for Vital Signs Sensing in FR3 Band](https://arxiv.org/abs/2609.15310)
- **[IPSN 2023]** [Platypus: Sub-mm Micro-Displacement Sensing with Passive Millimeter-wave Tags As “Phase Carriers”](https://doi.org/10.1145/3583120.3586965)
- **[IPSN 2023]** [Addressing Practical Challenges in Acoustic Sensing To Enable Fast Motion Tracking](https://doi.org/10.1145/3583120.3586954)

<a id="physical-interaction-and-transduction-modeling"></a>

### 4.2.3 Physical Interaction and Transduction Modeling

- **[MobiSys 2026]** [Surface Characterization with mmWave Signals](https://doi.org/10.1145/3745756.3809230)
- **[SenSys 2026]** [Towards Practical Bi-Static Polarimetric Imaging Using Commodity mmWave Radars for Material Sensing](https://doi.org/10.1145/3774906.3800470)
- **[MobiCom 2023]** [AgriTera: Accurate Non-Invasive Fruit Ripeness Sensing via Sub-Terahertz Wireless Signals](https://doi.org/10.1145/3570361.3613275)
- **[MobiCom 2024]** [Fine-grained Textile Moisture Sensing with Commodity UWB](https://doi.org/10.1145/3636534.3690679)
- **[MobiSys 2025]** [Non-Line-of-Sight 3D Object Reconstruction via mmWave Surface Normal Estimation](https://doi.org/10.1145/3711875.3729138)
- **[NSDI 2021]** [WiForce: Wireless Sensing and Localization of Contact Forces on a Space Continuum](https://www.usenix.org/conference/nsdi21/presentation/gupta)
- **[MobiCom 2026]** [RF-LEGO: Modularized Signal Processing-Deep Learning Co-Design for RF Sensing via Deep Unrolling](https://doi.org/10.1145/3795866.3796683)

<a id="data-driven-perception"></a>

## 4.3 Data-Driven Perception

<a id="task-specific-discriminative-perception"></a>

### 4.3.1 Task-Specific Discriminative Perception

- **[IMWUT 2020]** [DeepRange: Acoustic ranging via deep learning](https://doi.org/10.1145/3432195)
- **[SenSys 2022]** [SiFall: Practical online fall detection with RF sensing](https://doi.org/10.1145/3560905.3568517)
- **[MobiSys 2023]** [mm3DFace: Nonintrusive 3D Facial Reconstruction Leveraging mmWave Signals](https://doi.org/10.1145/3581791.3596839)
- **[arXiv 2026]** [RaSTAR: Joint Multi-Person Tracking and Interaction-Aware Activity Recognition in Motion with mmWave Radar](https://arxiv.org/abs/2612.11655)
- **[MobiCom 2020]** [Towards 3D human pose construction using wifi](https://doi.org/10.1145/3372224.3380900)
- **[SenSys 2023]** [Egocentric Human Pose Estimation using Head-mounted mmWave Radar](https://doi.org/10.1145/3625687.3625799)
- **[SenSys 2025]** [Improving mmWave based Hand Hygiene Monitoring through Beam Steering and Combining Techniques](https://doi.org/10.1145/3715014.3722085)
- **[SenSys 2026]** [Towards Generalizable Wireless Sensing Models via Pre-training on Multi-Source Datasets](https://doi.org/10.1145/3774906.3802759)

<a id="data-efficient-perception"></a>

### 4.3.2 Data-Efficient Perception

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

## 4.4 Generative Perception

- **[arXiv 2026]** [Foundation Models Defining A New Era In Sensor-based Human Activity Recognition: A Survey And Outlook](https://arxiv.org/abs/2604.02711)

<a id="semantic-world-understanding"></a>

### 4.4.1 Semantic World Understanding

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

### 4.4.2 Sensor-grounded Reasoning

- **[arXiv 2026]** [TRACE-TS: Attribution-Grounded and Traceable Sensor-Language Reasoning for Human Activity Understanding](https://arxiv.org/abs/2608.00200)
- **[FMSys 2024]** [HARGPT: Are LLMs Zero-Shot Human Activity Recognizers?](https://doi.org/10.1109/fmsys62467.2024.00011) · [Code](https://github.com/aiot-lab/HARGPT)
- **[SenSys-ML 2024]** [LLMSense: Harnessing LLMs for High-level Reasoning Over Spatiotemporal Sensor Traces](https://doi.org/10.1109/SenSys-ML62579.2024.00007) · [arXiv](https://arxiv.org/abs/2403.19857)
- **[EMNLP 2025]** [RAVEN: Query-Guided Representation Alignment for Question Answering over Audio, Video, Embedded Sensors, and Natural Language](https://doi.org/10.18653/v1/2025.emnlp-main.96)
- **[IMWUT 2025]** [SensorChat: Answering Qualitative and Quantitative Questions during Long-term Multimodal Sensor Interactions](https://doi.org/10.1145/3749496)
- **[Patterns 2026]** [IoT-LLM: A framework for enhancing large language model reasoning from real-world sensor data](https://doi.org/10.1016/j.patter.2025.101429)
- **[HumanSys 2026]** [RadarAgent: Agentic Tool Utilization for Radar-to-Language Understanding](https://arxiv.org/abs/2612.32980)

<a id="sensor-data-synthesis"></a>

### 4.4.3 Sensor Data Synthesis

- **[arXiv 2026]** [VSMP-IMU: Video-Grounded Semantic Motion Programs for Sensor-Aware Synthetic IMU Generation](https://arxiv.org/abs/2608.05782)
- **[IMWUT 2024]** [IMUGPT 2.0: Language-Based Cross Modality Transfer for Sensor-Based Human Activity Recognition](https://doi.org/10.1145/3678545)
- **[CVPR 2022]** [High-Resolution Image Synthesis with Latent Diffusion Models](https://doi.org/10.1109/cvpr52688.2022.01042)
- **[MobiCom 2024]** [RF-Diffusion: Radio Signal Generation via Time-Frequency Diffusion](https://doi.org/10.1145/3636534.3649348)
- **[SenSys 2023]** [RF Genesis: Zero-Shot Generalization of mmWave Sensing through Simulation-Based Data Synthesis and Generative Diffusion Models](https://doi.org/10.1145/3625687.3625798)
- **[IEEE Access 2023]** [Synthetic ECG Signal Generation Using Probabilistic Diffusion Models](https://doi.org/10.1109/access.2023.3296542)
- **[ICASSP 2025]** [RF Distillation Diffusion Model: An Efficient RFF Data Augmentation Method](https://doi.org/10.1109/icassp49660.2025.10889299)
- **[Computer Vision – ECCV 2026 2026]** [HybridSim: A Physics-Learning Hybrid Digital Twin for mmWave Human Sensing](https://arxiv.org/abs/2607.15806)

<a id="sensor-fusion-and-multimodal-perception"></a>

## 4.5 Sensor Fusion and Multimodal Perception

- **[arXiv 2025]** [A survey of multi-sensor fusion perception for embodied AI: Background, methods, challenges and prospects](https://arxiv.org/abs/2506.19769)
- **[arXiv 2022]** [Multi-modal sensor fusion for auto driving perception: A survey](https://arxiv.org/abs/2202.02703)
- **[arXiv 2025]** [Forging Spatial Intelligence: A Roadmap of Multi-Modal Data Pre-Training for Autonomous Systems](https://arxiv.org/abs/2512.24385)

<a id="architectural-fusion-strategies"></a>

### 4.5.1 Architectural Fusion Strategies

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

### 4.5.2 Cross-Modal Association and Robustness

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

### 4.5.3 Spatiotemporal, Collaborative, and Foundation-Model Fusion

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

## 4.6 Perception Tasks

<a id="object-perception"></a>

### 4.6.1 Object Perception

- **[NeurIPS 2025]** [Towards 3D Objectness Learning in an Open World](https://arxiv.org/abs/2510.17686)
- **[CVPR 2022]** [Multimodal Material Segmentation](https://doi.org/10.1109/cvpr52688.2022.01918)
- **[arXiv 2026]** [Efficient mmWave Perception for Through-Occlusion Robotic Retrieval](https://arxiv.org/abs/2612.16163)
- **[MobiSys 2023]** [Contactless Material Identification with Millimeter Wave Vibrometry](https://doi.org/10.1145/3581791.3596850)
- **[ICLR 2026]** [RF-MatID: Dataset and Benchmark for Radio Frequency Material Identification](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d2eb69b5b07dd88e8dd86f1cb4e059db-Abstract-Conference.html)
- **[IoTDI 2021]** [milliEye: A Lightweight mmWave Radar and Camera Fusion System for Robust Object Detection](https://doi.org/10.1145/3450268.3453532)
- **[SenSys 2021]** [RFusion: Robotic Grasping via RF-Visual Sensing and Learning](https://doi.org/10.1145/3485730.3485944)
- **[arXiv 2026]** [GaMi: Geometry-Agnostic Material Identification via Cross-Modal Subtractive Disentanglement](https://arxiv.org/abs/2605.30818)

<a id="scene-perception"></a>

### 4.6.2 Scene Perception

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

### 4.6.3 Human Perception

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

## 4.7 Future Directions

How can a system choose which sensors to trust when visibility, contact, or signal quality changes? Progress depends on datasets that capture these changes across modalities and tasks.

- **[Computer Vision – ECCV 2026 2026]** [UniTac: A Unified Multimodal Model for Cross-Sensor Tactile Understanding and Generation](https://arxiv.org/abs/2606.31451)
- **[MobiSys 2026]** [ADL-CLIP: Text-Aligned RF Representation for Continuous ADL Detection in Home Environments](https://doi.org/10.1145/3745756.3809194)
- **[arXiv 2026]** [Tartan\*: Scaling Multimodal Perception with 100h of Radar, Thermal, and Event Data](https://arxiv.org/abs/2612.14077)
- **[arXiv 2026]** [Can Multimodal Fusion MakeSense for Embodied Vision in Degraded Sensing?](https://arxiv.org/abs/2611.30836)
- **[arXiv 2026]** [Doppler-aided Position-Velocity Tracking of Hidden Objects using mmWave Radar](https://arxiv.org/abs/2610.34085)

<a id="further-reading-4"></a>

## Further reading

- **[MobiCom 2021]** [Shrimp: a robust underwater visible light communication system](https://doi.org/10.1145/3447993.3448616)
- **[MobiSys 2024]** [Practical Optical Camera Communication Behind Unseen and Complex Backgrounds](https://doi.org/10.1145/3643832.3661866)
- **[Frontiers in Robotics and AI 2024]** [Soft touchless sensors and touchless sensing for soft robots](https://doi.org/10.3389/frobt.2024.1224216)
- **[Sensors 2020]** [PeriSense: Ring-Based Multi-Finger Gesture Interaction Utilizing Capacitive Proximity Sensing](https://doi.org/10.3390/s20143990)
- **[IMWUT 2023]** [MoCaPose: Motion Capturing with Textile-Integrated Capacitive Sensors in Loose-Fitting Smart Garments](https://doi.org/10.1145/3580883)
- **[IMWUT 2023]** [Feeling the temperature of the room: Unobtrusive thermal display of engagement during group communication](https://doi.org/10.1145/3580820)
- **[ECCV 2022]** [BEVFormer: Learning Bird's-Eye-View Representation from Multi-Camera Images via Spatiotemporal Transformers](https://doi.org/10.1007/978-3-031-20077-9_1) · [arXiv](https://arxiv.org/abs/2203.17270) · [Code](https://github.com/fundamentalvision/BEVFormer)

---

[↑ Contents](#table-of-contents) · [All sections](README.md#table-of-contents) · [Next → §5 Physical Cognition](README.md#physical-cognition)
