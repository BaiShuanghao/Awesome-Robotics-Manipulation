<h2 id="table-of-contents">🏠 Table of Contents</h2>

- Low-level Learning-based Action Modeling
  - [Learning Strategy](#learning-strategy)
    - [Imitation Learning (IL)](#imitation-learning-il)
      - [Imitation Learning from Action](#imitation-learning-from-action)
      - [Imitation Learning from Observation](#imitation-learning-from-observation)
    - [Reinforcement Learning (RL)](#reinforcement-learning-rl)
      - [Model-free Reinforcement Learning](#model-free-reinforcement-learning)
      - [Model-based Reinforcement Learning](#model-based-reinforcement-learning)
    - [RL and IL](#rl-and-il)
    - [Learning with Auxiliary Tasks](#learning-with-auxiliary-tasks)
      - [World Model](#world-model)
      - [Visual Prediction](#visual-prediction)
      - [Contrastive Learning](#contrastive-learning)
      - [Reconstruction](#reconstruction)
      - [Text-Grounded Goal Extraction](#text-grounded-goal-extraction)
      - [Vision-Grounded Goal Extraction](#vision-grounded-goal-extraction)
  - [Input Modeling](#input-modeling)
      - [Vision Action Models](#vision-action-models)
      - [Vision Language Action Models](#vision-language-action-models)
          - 2D Vision Language Action Models
            - [2D Non-LLM-based Vision Language Action Models](#2d-non-llm-based-vision-language-action-models)
            - [2D LLM-based Vision Language Action Models](#2d-llm-based-vision-language-action-models)
            - [2D Vision Language Action Models with Model-agnostic Strategies](#2d-vision-language-action-models-with-model-agnostic-strategies)
            - [2D Vision Language Action Models with RL](#2d-vision-language-action-models-with-rl)
            - [2D Vision Language Action Models with Latent Learning](#2d-vision-language-action-models-with-latent-learning)
            - [2D Vision Language Action Models with Auxiliary Tasks](#2d-vision-language-action-models-with-auxiliary-tasks)
            - [2D Structured Vision Language Action Models](#2d-structured-vision-language-action-models)
            - [2D Vision Language Action Models with Efficiency](#2d-vision-language-action-models-with-efficiency)
            - [2D Vision Language Action Models with Robustness](#2d-vision-language-action-models-with-robustness)
            - [2D Vision Language Action Models for Generalization](#2d-vision-language-action-models-for-generalization)
          - [3D Vision Language Action Models](#3d-vision-language-action-models)
          - [Empirical Study of Vision Language Action Models](#empirical-study-of-vision-language-action-models)
      - [Tactile-based Action Models](#tactile-based-action-models)
      - [Audio-based Action Models](#audio-based-action-models)
      - [Force-based Action Models](#force-based-action-models)
      - [Other Modalities](#other-modalities)
  - [Latent Learning](#latent-learning)
      - [Pretrained Latent Learning](#pretrained-latent-learning)
      - [Latent Action Learning](#latent-action-learning)
  - [Policy Learning](#policy-learning)
      - [Transformer-based Policy](#transformer-based-policy)
      - Diffusion Policy
        - [2D DP](#diffusion-policy---2d)
        - [3D DP](#diffusion-policy---3d)
      - [Flow Matching Policy](#flow-matching-policy)
      - [Mamba-based Policy](#mamba-based-policy)
      - [SNN-based Policy](#snn-based-policy)
      - [Frequency-based Policy](#frequency-based-policy)
      - [Other Policies](#other-policies)



## Learning Strategy

<div align="center">

### <i>Imitation Learning (IL)</i>

</div>

### Imitation Learning from Action
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Sampling / Search-based IL_ |
| [**Just in time Informed Trees: Manipulability-Aware Asymptotically Optimized Motion Planning**](https://arxiv.org/abs/2601.19972) | TMECH 2025 | 2026-01-27 | - |  |
| [**A Smooth Sea Never Made a Skilled SAILOR: Robust Imitation via Learning to Search**](https://arxiv.org/abs/2506.05294) | NeurIPS 2025 | 2025-06-05 | ![Star](https://img.shields.io/github/stars/arnavkj1995/SAILOR?style=social&label=Star) [GitHub](https://github.com/arnavkj1995/SAILOR) |  |
| [**A Structured Prediction Approach for Robot Imitation Learning**](https://arxiv.org/abs/2309.14829) | IJRR 2024 | 2023-09-26 | - | Search-based IL |
| [**Guided Imitation of Task and Motion Planning**](https://arxiv.org/abs/2112.03386) | CoRL 2021 | 2021-12-06 | - |  |
| [**Learning to Search: Functional Gradient Techniques for Imitation Learning**](https://link.springer.com/article/10.1007/s10514-009-9121-3) | AR 2009 | 2009-06-17 | - | Search-based IL |
| [**Discovering Optimal Imitation Strategies**](https://www.sciencedirect.com/science/article/abs/pii/S0921889004000387) | RAS 2004 | 2004-05-18 | - | Search-based IL |
| _Optimization-based IL_ |
| [**Contractive Dynamical Imitation Policies for Efficient Out-of-Sample Recovery**](https://arxiv.org/abs/2412.07544) | ICLR 2025 | 2024-12-10 | ![Star](https://img.shields.io/github/stars/aminabyaneh/scds-contractive-imitation?style=social&label=Star) [GitHub](https://github.com/aminabyaneh/scds-contractive-imitation) |  |
| [**Neural ODE-based Imitation Learning (NODE-IL): Data-Efficient Imitation Learning for Long-Horizon Multi-Skill Robot Manipulation**](https://ieeexplore.ieee.org/document/10802736/) | IROS 2024 | 2024-12-25 | - | MPC + IL |
| [**A Comparison of Imitation Learning Algorithms for Bimanual Manipulation**](https://arxiv.org/abs/2408.06536) | RA-L 2024 | 2024-08-13 | ![Star](https://img.shields.io/github/stars/ir-lab/bimanual-imitation?style=social&label=Star) [GitHub](https://github.com/ir-lab/bimanual-imitation) |  |
| [**LeTO: Learning Constrained Visuomotor Policy with Differentiable Trajectory Optimization**](https://arxiv.org/abs/2401.17500) | TASE 2024 | 2024-01-30 | ![Star](https://img.shields.io/github/stars/ZhengtongXu/LeTO?style=social&label=Star) [GitHub](https://github.com/ZhengtongXu/LeTO) |  |
| [**Optimizing Demonstrated Robot Manipulation Skills for Temporal Logic Constraints**](https://arxiv.org/abs/2209.03001) | IROS 2022 | 2022-09-07 | - |  |
| [**Learning Context-Adaptive Task Constraints for Robotic Manipulation**](https://arxiv.org/abs/2008.02610) | RAS 2021 | 2020-08-06 | - |  |
| _Movement Primitives-based IL_ |
| [**HJ-SafeDMP: Hamilton-Jacobi Reachability-Guided Dynamic Movement Primitives for Provably Safe Robot Motion**](https://arxiv.org/abs/2606.28995) | IROS 2026 | 2026-06-27 | - |  |
| [**FODMP: Fast One-Step Diffusion of Movement Primitives Generation for Time-Dependent Robot Actions**](https://arxiv.org/abs/2603.24806) | RISEx 2025 | 2026-02-25 | - |  |
| [**Language Movement Primitives: Grounding Language Models in Robot Motion**](https://arxiv.org/abs/2602.02839) | arXiv | 2026-02-02 | [Project](https://collab.me.vt.edu/lmp/) |  |
| [**Geometry-aware Policy Imitation**](https://arxiv.org/abs/2510.08787) | arXiv | 2025-10-09 | ![Star](https://img.shields.io/github/stars/yimingli1998/GPI?style=social&label=Star) [GitHub](https://github.com/yimingli1998/GPI) |  |
| [**Dynamical System-based Imitation Learning for Visual Servoing using the Large Projection Formulation**](https://ieeexplore.ieee.org/document/10160935) | ICRA 2023 | 2023-07-04 | - |  |
| [**A Framework of Hybrid Force/Motion Skills Learning for Robots**](https://ieeexplore.ieee.org/document/8964480) | TCDS 2020 | 2020-01-22 | - |  |
| [**Combining Imitation Learning With Constraint-Based Task Specification and Control**](https://ieeexplore.ieee.org/document/8637010) | RA-L 2019 | 2019-02-07 | - |  |
| [**Generalizing Robot Imitation Learning with Invariant Hidden Semi-Markov Models**](https://arxiv.org/abs/1811.07489) | WAFR 2018 | 2018-11-19 | - |  |
| [**Towards Learning of Generic Skills for Robotic Manipulation**](https://www.dfki.de/fileadmin/user_upload/import/7056_131009_Towards_Learning_of_Generic_Skills_for_Robotic_Manipulation_KI_Metzen.pdf) | KI 2014 | 2013-12-03 | - |  |
| _Behavior Cloning (BC) from Action_|
| [**Supply Geometry, Learn Execution: Screw Attention for Zero-Shot Policy Transfer in Robot Manipulation**](https://arxiv.org/abs/2611.32797) | arXiv | 2026-11-24 | - | |
| [**Progress Predicts Policy**](https://arxiv.org/abs/2611.22491) | arXiv | 2026-11-17 | ![Star](https://img.shields.io/github/stars/Colmar-zlicheng/PPP?style=social&label=Star) [GitHub](https://github.com/Colmar-zlicheng/PPP) | |
| [**Conditional Optimal Transport and Triangular Maps for Imitation Learning**](https://arxiv.org/abs/2611.19815) | arXiv | 2026-11-15 | - | |
| [**Tri-Manual Visuomotor Imitation Learning of Robot Policies**](https://arxiv.org/abs/2607.25731) | arXiv | 2026-07-28 | [Project](https://aus.bot/research/trimanpolicy/) | |
| [**Behavior Uncloning: Distilling Mode Redirection into Policy Weights without Inference-Time Steering**](https://arxiv.org/abs/2606.29201) | arXiv | 2026-06-28 | ![Star](https://img.shields.io/github/stars/phai-lab/behavior-uncloning?style=social&label=Star) [GitHub](https://github.com/phai-lab/behavior-uncloning) | |
| [**SkiP: When to Skip and When to Refine for Efficient Robot Manipulation**](https://arxiv.org/abs/2605.15536) | arXiv | 2026-05-15 | ![Star](https://img.shields.io/github/stars/CCCalcifer/Skip-Policy?style=social&label=Star) [GitHub](https://github.com/CCCalcifer/Skip-Policy) | |
| [**Learning Human-Intention Priors from Large-Scale Human Demonstrations for Robotic Manipulation**](http://arxiv.org/pdf/2604.24681) | arXiv | 2026-04-27 | - | |
| [**Demystifying Action Space Design for Robotic Manipulation Policies**](https://arxiv.org/abs/2602.23408) | ICML 2026 | 2026-02-26 | - | |
| [**BPP: Long-Context Robot Imitation Learning by Focusing on Key History Frames**](https://arxiv.org/abs/2602.15010) | arXiv | 2026-02-16 | [Project](https://bigpicturepolicies.github.io/) | |
| [**An Alignment-Based Approach to Learning Motions from Demonstrations**](https://arxiv.org/abs/2511.14988) | RA-L 2025 | 2025-11-19 | - | |
| [**DiffuDepGrasp: Diffusion-based Depth Noise Modeling Empowers Sim2Real Robotic Grasping**](https://arxiv.org/abs/2511.12912) | ICRA 2026 | 2025-11-17 | [Project](https://diffudepgrasp.github.io/) | |
| [**Deep Reactive Policy: Learning Reactive Manipulator Motion Planning for Dynamic Environments**](https://arxiv.org/abs/2509.06953) | CoRL 2025 | 2025-09-08 | [Project](https://deep-reactive-policy.com/) | |
| [**CIVIL: Causal and Intuitive Visual Imitation Learning**](https://arxiv.org/abs/2504.17959) | arXiv | 2025-04-22 | ![Star](https://img.shields.io/github/stars/CIVIL2025/Implementation?style=social&label=Star) [GitHub](https://github.com/CIVIL2025/Implementation) |  |
| [**SPECI: Skill Prompts based Hierarchical Continual Imitation Learning for Robot Manipulation**](https://arxiv.org/abs/2504.15561) | TCDS 2025 | 2025-04-22 | - |  |
| [**GenOSIL: Generalized Optimal and Safe Robot Control using Parameter-Conditioned Imitation Learning**](https://arxiv.org/abs/2503.12243) | arXiv | 2025-03-15 | [Project](https://mumukshtayal.github.io/GenOSIL/) |  |
| [**Action-Constrained Imitation Learning**](https://arxiv.org/pdf/2508.14379) | ICML 2025 | 2025-08-20 | ![Star](https://img.shields.io/github/stars/NYCU-RL-Bandits-Lab/ACRL-Baselines?style=social&label=Star) [GitHub](https://github.com/NYCU-RL-Bandits-Lab/ACRL-Baselines) |  |
| [**Behavioral Exploration: Learning to Explore via In-Context Adaptation**](https://arxiv.org/abs/2507.09041) | ICML 2025 | 2025-07-11 | - |  |
| [**Learning to Transfer Human Hand Skills for Robot Manipulations**](https://arxiv.org/abs/2501.04169) | arXiv | 2025-01-07 | [Project](https://rureadyo.github.io/MocapRobot/) |  |
| [**Effective Tuning Strategies for Generalist Robot Manipulation Policies**](https://arxiv.org/abs/2410.01220) | ICRA 2025 | 2024-10-02 | - | |
| [**Data Scaling Laws in Imitation Learning for Robotic Manipulation**](https://arxiv.org/abs/2410.18647) | ICLR 2025 | 2024-10-24 | ![Star](https://img.shields.io/github/stars/Fanqi-Lin/Data-Scaling-Laws?style=social&label=Star) [GitHub](https://github.com/Fanqi-Lin/Data-Scaling-Laws) | |
| [**Imitating Task and Motion Planning with Visuomotor Transformers**](https://arxiv.org/abs/2305.16309) | CoRL 2023 | 2023-05-25 | ![Star](https://img.shields.io/github/stars/NVlabs/Optimus?style=social&label=Star) [GitHub](https://github.com/NVlabs/Optimus) |  |
| [**CACTI: A Framework for Scalable Multi-Task Multi-Scene Visual Imitation Learning**](https://arxiv.org/abs/2212.05711) | CoRLW 2022 | 2022-12-12 | [Project](https://cacti-framework.github.io/) |  |
| [**End-to-End Stable Imitation Learning via Autonomous Neural Dynamic Policies**](https://arxiv.org/abs/2305.12886) | ICRAW 2023 | 2023-05-22 | - |  |
| [**Masked Imitation Learning: Discovering Environment-Invariant Modalities in Multimodal Demonstrations**](https://arxiv.org/abs/2209.07682) | IROS 2023 | 2022-09-16 | [Project](https://sites.google.com/view/mask-imitation-learning) |  |
| [**Imitation Learning with Additional Constraints on Motion Style using Parametric Bias**](https://arxiv.org/abs/2407.08057) | RA-L 2021 | 2021-07-10 | - |  |
| [**Transformer-based Deep Imitation Learning for Dual-arm Robot Manipulation**](https://arxiv.org/abs/2108.00385) | IROS 2021 | 2021-08-01 | [Project](https://sites.google.com/view/multi-task-fine) |  |
| [HDR‑IL: **Deep Imitation Learning for Bimanual Robotic Manipulation**](https://arxiv.org/abs/2010.05134) | NeurIPS 2020 | 2020-10-11 | ![Star](https://img.shields.io/github/stars/Rose-STL-Lab/HDR-IL?style=social&label=Star) [GitHub](https://github.com/Rose-STL-Lab/HDR-IL) |  |
| [**Imitation Learning Based on Bilateral Control for Human–Robot Cooperation**](https://arxiv.org/abs/1909.13018) | RA-L 2020 | 2019-09-28 | - | |
| [**Non-parametric Imitation Learning of Robot Motor Skills**](https://ieeexplore.ieee.org/document/8794267) | ICRA 2019 | 2019-08-12 | - | Non‑parametric BC |
| [**Imitation Learning as Cause-Effect Reasoning**](https://www.academia.edu/100336403/Imitation_Learning_as_Cause_Effect_Reasoning) | ICAGI 2016 | 2016-06-25 | - |  |
| and Most of VLAs, policies ... |
| _Behavior Cloning (BC) from Pose_|
| [**Exploring Pose-Guided Imitation Learning for Robotic Precise Insertion**](https://arxiv.org/abs/2505.09424) | arXiv | 2025-05-14 | ![Star](https://img.shields.io/github/stars/sunhan1997/PoseInsert?style=social&label=Star) [GitHub](https://github.com/sunhan1997/PoseInsert) |  |
| [**ZeroMimic: Distilling Robotic Manipulation Skills from Web Videos**](https://arxiv.org/abs/2503.23877) | ICRA 2025 | 2025-03-31 | ![Star](https://img.shields.io/github/stars/junyaoshi/ZeroMimic?style=social&label=Star) [GitHub](https://github.com/junyaoshi/ZeroMimic) |  |
| [**RiEMann: Near Real-Time SE(3)-Equivariant Robot Manipulation without Point Cloud Segmentation**](https://arxiv.org/abs/2403.19460) | CoRL 2024 | 2024-03-28 | ![Star](https://img.shields.io/github/stars/HeegerGao/RiEMann?style=social&label=Star) [GitHub](https://github.com/HeegerGao/RiEMann) |  |
| [**CLIPort: What and Where Pathways for Robotic Manipulation**](https://arxiv.org/abs/2109.12098) | CoRL 2021 | 2021-09-24 | ![Star](https://img.shields.io/github/stars/cliport/cliport?style=social&label=Star) [GitHub](https://github.com/cliport/cliport) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Imitation Learning from Action with Rewards
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Inverse Reinforcement Learning (IRL)_ |
| [**Masked IRL: LLM-Guided Reward Disambiguation from Demonstrations and Language**](https://arxiv.org/abs/2511.14565) | ICRA 2026 | 2025-11-18 | ![Star](https://img.shields.io/github/stars/MIT-CLEAR-Lab/Masked-IRL?style=social&label=Star) [GitHub](https://github.com/MIT-CLEAR-Lab/Masked-IRL) |  |
| [**When a Robot is More Capable than a Human: Learning from Constrained Demonstrators**](https://arxiv.org/abs/2510.09096) | ICLR 2026 | 2025-10-10 | [Project](https://sites.google.com/view/constrainedexpert) |  |
| [**SPRINQL: Sub-optimal Demonstrations driven Offline Imitation Learning**](https://arxiv.org/abs/2402.13147) | NeurIPS 2024 | 2024-02-20 | ![Star](https://img.shields.io/github/stars/hmhuy0/SPRINQL?style=social&label=Star) [GitHub](https://github.com/hmhuy0/SPRINQL) |  |
| [**GenH2R: Learning Generalizable Human-to-Robot Handover via Scalable Simulation, Demonstration, and Imitation**](https://arxiv.org/abs/2401.00929) | CVPR 2024 | 2024-01-01  | ![Star](https://img.shields.io/github/stars/chenjy2003/genh2r?style=social&label=Star) [GitHub](https://github.com/chenjy2003/genh2r)  |
| [**A Divergence Minimization Perspective on Imitation Learning Methods**](https://arxiv.org/abs/1911.02256) | CoRL 2019 | 2021-11-06 | ![Star](https://img.shields.io/github/stars/KamyarGh/rl_swiss?style=social&label=Star) [GitHub](https://github.com/KamyarGh/rl_swiss/blob/master/reproducing/fmax_paper.md) | |
| [**Inverse KKT: Learning cost functions of manipulation tasks from demonstrations**](https://journals.sagepub.com/doi/abs/10.1177/0278364917745980) | IJRR 2017 | 2017-12-05 | - |  |
| _Adversarial IL_ |
| [**Planning from Observation and Interaction**](https://arxiv.org/abs/2602.24121) | CoRL 2026 | 2026-02-27 | ![Star](https://img.shields.io/github/stars/UWRobotLearning/mpail2?style=social&label=Star) [GitHub](https://github.com/UWRobotLearning/mpail2) |  |
| [**Visually Robust Adversarial Imitation Learning from Videos with Contrastive Learning**](https://arxiv.org/abs/2407.12792) | ICRA 2025 | 2024-07-18 | - |  |
| [**OLLIE: Imitation Learning from Offline Pretraining to Online Finetuning**](https://arxiv.org/abs/2405.17477) | ICML 2024 | 2024-05-24 | - | IL + GAIL |
| [**Diffusion-Reward Adversarial Imitation Learning**](https://arxiv.org/abs/2405.16194) | NeurIPS 2024 | 2024-05-25 | ![Star](https://img.shields.io/github/stars/NVlabs/DRAIL?style=social&label=Star) [GitHub](https://github.com/NVlabs/DRAIL) |  |
| [**Learning from Guided Play: Improving Exploration for Adversarial Imitation Learning with Simple Auxiliary Tasks**](https://arxiv.org/abs/2301.00051) | RA-L 2023 | 2022-12-30 | ![Star](https://img.shields.io/github/stars/utiasSTARS/lfgp?style=social&label=Star) [GitHub](https://github.com/utiasSTARS/lfgp) |  |
| [**Adversarial Imitation Learning with Preferences**](https://openreview.net/forum?id=bhfp5GlDtGe) | ICLR 2023 | 2023-02-02 | - | |
| [LAPAL: **Latent Policies for Adversarial Imitation Learning**](https://arxiv.org/abs/2206.11299) | arXiv | 2022-06-22 | ![Star](https://img.shields.io/github/stars/tianyudwang/LAPAL?style=social&label=Star) [GitHub](https://github.com/tianyudwang/LAPAL) |  |
| [DMIL: **Discriminator-Guided Model-Based Offline Imitation Learning**](https://arxiv.org/abs/2207.00244) | CoRL 2022 | 2022-07-01 | - |  |
| [**ARC - Actor Residual Critic for Adversarial Imitation Learning**](https://arxiv.org/abs/2206.02095) | CoRL 2022 | 2022-06-05 | ![Star](https://img.shields.io/github/stars/Ankur-Deka/Actor-Residual-Critic?style=social&label=Star) [GitHub](https://github.com/Ankur-Deka/Actor-Residual-Critic) |  |
| [LfGP: **Learning from Guided Play: A Scheduled Hierarchical Approach for Improving Exploration in Adversarial Imitation Learning**](https://arxiv.org/abs/2112.08932) | NeurIPSW 2021 | 2021-12-16 | ![Star](https://img.shields.io/github/stars/utiasSTARS/lfgp?style=social&label=Star) [GitHub](https://github.com/utiasSTARS/lfgp) |  |
| [V-MAIL: **Visual Adversarial Imitation Learning using Variational Models**](https://arxiv.org/abs/2107.08829) | NeurIPS 2021 | 2021-06-10 | ![Star](https://img.shields.io/github/stars/rmrafailov/VMAIL?style=social&label=Star) [GitHub](https://github.com/rmrafailov/VMAIL) |  |
| [**What Matters for Adversarial Imitation Learning?**](https://arxiv.org/abs/2106.00672) | NeurIPS 2021 | 2021-06-10 | - |  |
| [Option-GAIL: **Adversarial Option-Aware Hierarchical Imitation Learning**](https://arxiv.org/abs/2106.05530) | ICML 2021 | 2021-06-10 | - |  |
| [**Adversarial Imitation Learning with Trajectorial Augmentation and Correction**](https://arxiv.org/abs/2103.13887) | ICRA 2021 | 2021-03-25 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Imitation Learning from Action - Representation Learning
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Latent Learning IL_ |
| [**BiRoAD: Learning Shared and Role-Adaptive Representations for Bimanual Manipulation**](https://arxiv.org/abs/2609.23445) | CoRL 2026 | 2026-09-20 | [Project](https://sxy7147.github.io/biroad-website/) |  |
| [**SOE: Sample-Efficient Robot Policy Self-Improvement via On-Manifold Exploration**](https://arxiv.org/abs/2509.19292) | ICRA 2026 | 2025-09-23 | [Project](https://ericjin2002.github.io/SOE/) |  |
| [**Latent Policy Barrier: Learning Robust Visuomotor Policies by Staying In-Distribution**](https://arxiv.org/abs/2508.05941) | NeurIPS 2025 | 2025-08-08 | [Project](https://project-latentpolicybarrier.github.io/) |  |
| [**Rethinking Latent Redundancy in Behavior Cloning: An Information Bottleneck Approach for Robot Manipulation**](https://arxiv.org/abs/2502.02853) | ICML 2025 | 2025-02-05 | ![Star](https://img.shields.io/github/stars/BaiShuanghao/BC-IB?style=social&label=Star) [GitHub](https://github.com/BaiShuanghao/BC-IB) |  |
| [**Memory-Consistent Neural Networks for Imitation Learning**](https://arxiv.org/abs/2310.06171) | ICLR 2024 | 2023-10-09 | ![Star](https://img.shields.io/github/stars/kaustubhsridhar/MCNN?style=social&label=Star) [GitHub](https://github.com/kaustubhsridhar/MCNN) |  |
| [**A System for Imitation Learning of Contact-Rich Bimanual Manipulation Policies**](https://arxiv.org/abs/2208.00596) | IROS 2022 | 2022-08-01 | ![Star](https://img.shields.io/github/stars/ir-lab/irl_control?style=social&label=Star) [GitHub](https://github.com/ir-lab/irl_control/tree/iros2022-dev/irl_control/learning) |  |
| [**Robotic Manipulation Skill Acquisition Via Demonstration Policy Learning**](https://ieeexplore.ieee.org/document/9471764) | TCDS 2021 | 2021-07-02 | - | Temporal |
| [**Vision-based Robot Manipulation Learning via Human Demonstrations**](https://arxiv.org/abs/2003.00385) | arXiv | 2020-03-01 | - | Temporal |
| [**Generalization Guarantees for Imitation Learning**](https://arxiv.org/abs/2008.01913) | CoRL 2020 | 2020-08-05 | ![Star](https://img.shields.io/github/stars/irom-princeton/PAC-Imitation?style=social&label=Star) [GitHub](https://github.com/irom-princeton/PAC-Imitation) |  |
| [**Task-Relevant Adversarial Imitation Learning**](https://arxiv.org/abs/1910.01077) | CoRL 2020 | 2019-10-02 | - |  |
| [**Imitation Learning from Visual Data with Multiple Intentions**](https://openreview.net/forum?id=Hk3ddfWRW) | ICLR 2018 | 2018-02-16 | - |  |
| [**An Approach for Imitation Learning on Riemannian Manifolds**](https://ieeexplore.ieee.org/document/7829369) | RA-L 2017 | 2017-01-23 | - |  |
| _In-Context IL_ |
| [**Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models**](https://arxiv.org/abs/2612.11911) | arXiv | 2026-12-07 | ![Star](https://img.shields.io/github/stars/gulucaptain/RoboKata?style=social&label=Star) [GitHub](https://github.com/gulucaptain/RoboKata) |  |
| [**JEPA-ICL: Progress-Aligned Latent Plans for In-Context Robotic Manipulation**](https://arxiv.org/abs/2611.30516) | arXiv | 2026-11-23 | - |  |
| [**VICTR: Value-Informed In-Context Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2611.08698) | arXiv | 2026-11-05 | ![Star](https://img.shields.io/github/stars/ai4ce/VICTR?style=social&label=Star) [GitHub](https://github.com/ai4ce/VICTR) |  |
| [**JEDI: Joint-Embedding Demonstration Compression for In-Context Imitation Learning**](https://arxiv.org/abs/2610.40356) | arXiv | 2026-10-29 | - |  |
| [**ICI-VLA: In-Context Imitation with Spatiotemporally Aligned Demonstrations for Vision-Language-Action Models**](https://arxiv.org/abs/2609.07581) | arXiv | 2026-09-07 | - |  |
| [**MatchingPolicy: Correspondence-Aware Policy Enables Cross-Object In-Context Learning**](https://arxiv.org/abs/2608.16715) | arXiv | 2026-08-17 | [Project](https://matchingpolicy.github.io/) |  |
| [**SynthICL: Scalable In-context Imitation Learning with Synthetic Data**](https://arxiv.org/abs/2606.08154) | arXiv | 2026-06-06 | [Project](https://synth-icl.github.io/) |  |
| [**Instant-Fold: In-Context Imitation Learning for Deformable Object Manipulation**](https://arxiv.org/abs/2606.04269) | CoRL 2026 | 2026-06-02 | [Project](https://instant-fold.github.io/) |  |
| [**A Hierarchical Spatiotemporal Action Tokenizer for In-Context Imitation Learning in Robotics**](https://arxiv.org/abs/2604.15215) | arXiv | 2026-04-16 | - |  |
| [**SAIL: Test-Time Scaling for In-Context Imitation Learning with VLM**](https://arxiv.org/abs/2603.08269) | IROS 2026 | 2026-03-09 | - |  |
| [**ICLR: In-Context Imitation Learning with Visual Reasoning**](https://arxiv.org/abs/2603.07530) | IROS 2026 | 2026-03-08 | [Project](https://toannguyen1904.github.io/ICLR/) |  |
| [**ContextFlow: In-Context Flow Matching for Robot Manipulation**](https://arxiv.org/abs/2609.06852) | ECCV 2026 | 2026-09-06 | ![Star](https://img.shields.io/github/stars/dingjiansw101/ContextFlow?style=social&label=Star) [GitHub](https://github.com/dingjiansw101/ContextFlow) |  |
| [**RA-VLA: Retrieval-Augmented VLA for Test-Time Adaptation**](https://arxiv.org/abs/2608.25585) | ICML 2026 | 2026-08-26 | - |  |
| [**Learning Generalizable Robot Policy with Human Demonstration Video as a Prompt**](https://arxiv.org/abs/2505.20795) | ICRA 2026 | 2025-05-27 | - |  |
| [RIP: **Robust Instant Policy: Leveraging Student's t-Regression Model for Robust In-context Imitation Learning of Robot Manipulation**](https://arxiv.org/abs/2506.15157) | IROS 2025 | 2025-06-18 | [Project](https://sites.google.com/view/robustinstantpolicy) | ICIL |
| [**Instant Policy: In-Context Imitation Learning via Graph Diffusion**](https://arxiv.org/abs/2411.12633) | ICLR 2025 | 2024-11-19 | ![Star](https://img.shields.io/github/stars/vv19/instant_policy?style=social&label=Star) [GitHub](https://github.com/vv19/instant_policy) | |
| [ICRT: **In-Context Imitation Learning via Next-Token Prediction**](https://arxiv.org/abs/2408.15980) | ICRA 2025 | 2024-08-28 | ![Star](https://img.shields.io/github/stars/Max-Fu/icrt?style=social&label=Star) [GitHub](https://github.com/Max-Fu/icrt) |  |
| [**Human-in-the-Loop Task and Motion Planning for Imitation Learning**](https://arxiv.org/abs/2310.16014) | CoRL 2023 | 2023-10-24 | [Project](https://hitltamp.github.io/) |  |
| [IGA: **Few-Shot In-Context Imitation Learning via Implicit Graph Alignment**](https://arxiv.org/abs/2310.12238) | CoRL 2023 | 2023-10-18 | ![Star](https://img.shields.io/github/stars/vv19/iga?style=social&label=Star) [GitHub](https://github.com/vv19/iga) |  |
| [**Transformers for One-Shot Visual Imitation**](https://arxiv.org/abs/2011.05970) | CoRL 2020 | 2020-11-11 | ![Star](https://img.shields.io/github/stars/SudeepDasari/one_shot_transformers?style=social&label=Star) [GitHub](https://github.com/SudeepDasari/one_shot_transformers) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Imitation Learning from Action - Interactive IL
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**TILDE: Teacher-in-the-Loop Distillation from Embodied Foundation Models**](https://arxiv.org/abs/2610.25376) | arXiv | 2026-10-18 | [Project]![Star](https://img.shields.io/github/stars/hku-sail/TILDE?style=social&label=Star) [GitHub](https://github.com/hku-sail/TILDE) |  |
| [**Reward-DAgger: Robot-Gated Interactive Imitation Learning with General-Purpose Progress-Based Reward Models**](https://arxiv.org/abs/2610.04054) | arXiv | 2026-10-02 | [Project](https://liralab.usc.edu/reward-dagger/) |  |
| [**BlenDAgger: Blended Shared Control for Interactive Imitation Learning**](https://arxiv.org/abs/2609.37599) | arXiv | 2026-09-29 | - |  |
| [**FlowDAgger: Human-in-the-Loop Adaptation of Generative Robot Policies in Latent Space**](https://arxiv.org/abs/2607.08877) | arXiv | 2026-07-09 | ![Star](https://img.shields.io/github/stars/microsoft/FlowDAgger?style=social&label=Star) [GitHub](https://github.com/microsoft/FlowDAgger) |  |
| [**Hand-in-the-Loop: Improving VLA Policies for Dexterous Manipulation via Seamless Hand-Arm Intervention**](https://arxiv.org/abs/2605.15157) | arXiv | 2026-05-14 | [Project](https://simpson-li.github.io/Hand-in-the-Loop/) |  |
| [**Adapt as You Say: Online Interactive Bimanual Skill Adaptation via Human Language Feedback**](https://arxiv.org/abs/2603.26466) | arXiv | 2026-03-27 | [Project](https://rip4kobe.github.io/BiSAIL/) |  |
| [**Set-Supervised Diffusion Policy: Learning Action-Chunking Diffusion through Corrections**](https://arxiv.org/abs/2606.01865) | RSS 2026 | 2026-06-01 | ![Star](https://img.shields.io/github/stars/ZhaotingLi/Set_Supervised_DP?style=social&label=Star) [GitHub](https://github.com/ZhaotingLi/Set_Supervised_DP) |  |
| [**ARMADA: Autonomous Online Failure Detection and Human Shared Control Empower Scalable Real-world Deployment and Adaptation**](https://arxiv.org/abs/2510.02298) | RA-L 2026 | 2025-10-02 | ![Star](https://img.shields.io/github/stars/Virlus/armada?style=social&label=Star) [GitHub](https://github.com/Virlus/armada) |  |
| [LLM-iTeach: **LLM-based Interactive Imitation Learning for Robotic Manipulation**](https://arxiv.org/abs/2504.21769) | IJCNN 2025 | 2025-04-30 | ![Star](https://img.shields.io/github/stars/Tubicor/LLM-iTeach?style=social&label=Star) [GitHub](https://github.com/Tubicor/LLM-iTeach) |  |
| [**RoboCopilot: Human-in-the-loop Interactive Imitation Learning for Robot Manipulation**](https://arxiv.org/abs/2503.07771) | arXiv | 2025-03-10 | - |  |
| [**Model-Based Runtime Monitoring with Interactive Imitation Learning**](https://arxiv.org/abs/2310.17552) | ICRA 2024 | 2023-10-26 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/sirius-fleet?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/sirius-fleet) |  |
| [**VITAL: Interactive Few-Shot Imitation Learning via Visual Human-in-the-Loop Corrections**](https://arxiv.org/abs/2407.21244) | arXiv | 2024-07-30 | - |  |
| [**CHG-DAgger: Interactive Imitation Learning with Human-Policy Cooperative Control**](https://openreview.net/forum?id=nWiHRy3ZXy) | CoRLW 2024 | 2024-10-26 | - |  |
| [YAY Robot: **Yell At Your Robot: Improving On-the-Fly from Language Corrections**](https://arxiv.org/abs/2403.12910) | RSS 2024 | 2024-03-19 | ![Star](https://img.shields.io/github/stars/yay-robot/yay_robot?style=social&label=Star) [GitHub](https://github.com/yay-robot/yay_robot) | |
| [Sirius: **Robot Learning on the Job: Human-in-the-Loop Autonomy and Learning During Deployment**](https://arxiv.org/abs/2211.08416) | RSS 2023 | 2022-11-15 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/sirius?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/sirius) |  |
| [LILAC: **"No, to the Right" -- Online Language Corrections for Robotic Manipulation via Shared Autonomy**](https://arxiv.org/abs/2301.02555) | HRI 2023 | 2023-01-06 | ![Star](https://img.shields.io/github/stars/Stanford-ILIAD/lilac?style=social&label=Star) [GitHub](https://github.com/Stanford-ILIAD/lilac) | |
| [**Correct Me if I am Wrong: Interactive Learning for Robotic Manipulation**](https://arxiv.org/abs/2110.03316) | RA-L 2022 | 2021-10-07 | ![Star](https://img.shields.io/github/stars/robot-learning-freiburg/CEILing?style=social&label=Star) [GitHub](https://github.com/robot-learning-freiburg/CEILing) |  |
| [**ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning**](https://arxiv.org/abs/2109.08273) | CoRL 2021 | 2021-09-17 | ![Star](https://img.shields.io/github/stars/ryanhoque/thriftydagger?style=social&label=Star) [GitHub](https://github.com/ryanhoque/thriftydagger) |  |
| [**LazyDAgger: Reducing Context Switching in Interactive Imitation Learning**](https://arxiv.org/abs/2104.00053) | CASE 2021 | 2021-03-31 | - |  |
| [**Human-in-the-Loop Imitation Learning using Remote Teleoperation**](https://arxiv.org/abs/2012.06733) | arXiv | 2020-12-12 | [Project](https://sites.google.com/stanford.edu/iwr) |  |
| [TIPS: **Interactive Imitation Learning in State-Space**](https://arxiv.org/abs/2008.00524) | CoRL 2020 | 2020-08-02 | ![Star](https://img.shields.io/github/stars/sjauhri/Interactive-Learning-in-State-space?style=social&label=Star) [GitHub](https://github.com/sjauhri/Interactive-Learning-in-State-space) |  |
| [**Interactive Imitation Learning of Object Movement Skills**](https://link.springer.com/article/10.1007/s10514-011-9261-0) | Auton. Robots 2012 | 2011-12-02 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Imitation Learning from Action - Efficiency and Robustness
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Efficiency_ |
| [**FreeSpeed: Training-Free Speed Control for Generative Robot Policies**](https://arxiv.org/abs/2610.05734) | arXiv | 2026-10-05 | [Project](https://yuxuanhu9.github.io/FreeSpeed/) |  |
| [**Expert-Play Contouring Control: Faster-than-Demonstration Planning from Slow Expert and Fast Play**](https://arxiv.org/abs/2609.22798) | arXiv | 2026-09-19 | [Project](https://expert-play-contouring.netlify.app/) |  |
| [**SAIL: Faster-than-Demonstration Execution of Imitation Learning Policies**](https://arxiv.org/abs/2506.11948) | CoRL 2025 | 2025-06-13 | [Project](https://demospeedup.github.io/) | Efficient Inference |
| [**DemoSpeedup: Accelerating Visuomotor Policies via Entropy-Guided Demonstration Acceleration**](https://arxiv.org/abs/2506.05064) | CoRL 2025 | 2025-06-05 | [Project](https://demospeedup.github.io/) |  |
| [**SpeedTuning: Speeding Up Policy Execution with Lightweight Reinforcement Learning**](https://arxiv.org/abs/2608.09138) | ICRA 2025 | 2026-08-10 | ![Star](https://img.shields.io/github/stars/DaivdYuan/SpeedTuning?style=social&label=Star) [GitHub](https://github.com/DaivdYuan/SpeedTuning) |  |
| [**Bridging the Resource Gap: Deploying Advanced Imitation Learning Models onto Affordable Embedded Platforms**](https://arxiv.org/abs/2411.11406) | ROBIO 2024 | 2024-11-18 | - |  |
| [**Efficient and Interpretable Robot Manipulation with Graph Neural Networks**](https://arxiv.org/abs/2102.13177) | RA-L 2022 | 2021-02-25 | - |  |
| _Robustness_ |
| [**ObstaDiff: Generalizable Diffusion Policy Learning via Obstacle-aware Representations**](https://arxiv.org/abs/2609.10918) | CoRL 2026 | 2026-09-10 | - |  |
| [**DAISS: Phase-Aware Imitation Learning for Dual-Arm Robotic Ultrasound-Guided Interventions**](https://arxiv.org/abs/2603.07663) | arXiv | 2026-03-08 | - |  |
| [**Failure Prediction at Runtime for Generative Robot Policies**](https://arxiv.org/abs/2510.09459) | NeurIPS 2025 | 2025-10-10 | ![Star](https://img.shields.io/github/stars/utiasDSL/fiper?style=social&label=Star) [GitHub](https://github.com/utiasDSL/fiper) |  |
| [**Towards Safe Imitation Learning via Potential Field-Guided Flow Matching**](https://arxiv.org/abs/2508.08707) | IROS 2025 | 2025-08-12 | - |  |
| [**SafeMIL: Learning Offline Safe Imitation Policy from Non-Preferred Trajectories**](https://arxiv.org/abs/2511.08136) | AAAI 2026 | 2025-11-11 | - |  |
| [**Counterfactual Behavior Cloning: Offline Imitation Learning from Imperfect Human Demonstrations**](https://www.arxiv.org/abs/2505.10760) | arXiv | 2025-05-16 | ![Star](https://img.shields.io/github/stars/VT-Collab/Counter-BC?style=social&label=Star) [GitHub](https://github.com/VT-Collab/Counter-BC) |  |
| [**Out-of-Distribution Recovery with Object-Centric Keypoint Inverse Policy for Visuomotor Imitation Learning**](https://arxiv.org/abs/2411.03294) | IROS 2025 | 2024-11-05 | [Project](https://sites.google.com/view/ocr-penn) | Failure |
| [**Can We Detect Failures Without Failure Data? Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies**](https://arxiv.org/abs/2503.08558) | RSS 2025 | 2025-03-11 | ![Star](https://img.shields.io/github/stars/CXU-TRI/FAIL-Detect?style=social&label=Star) [GitHub](https://github.com/CXU-TRI/FAIL-Detect) | Failure |
| [**RAIL: Reachability-Aided Imitation Learning for Safe Policy Execution**](https://arxiv.org/abs/2409.19190) | ICRA 2025 | 2024-09-28 | ![Star](https://img.shields.io/github/stars/goldenhazard/RAIL_release?style=social&label=Star) [GitHub](https://github.com/goldenhazard/RAIL_release) | Safe |
| [**CCIL: Continuity-based Data Augmentation for Corrective Imitation Learning**](https://arxiv.org/abs/2310.12972) | ICLR 2024 | 2023-10-19 | ![Star](https://img.shields.io/github/stars/personalrobotics/CCIL?style=social&label=Star) [GitHub](https://github.com/personalrobotics/CCIL) |  |
| [**Bayesian Disturbance Injection: Robust Imitation Learning of Flexible Policies for Robot Manipulation**](https://arxiv.org/abs/2211.03393) | NN 2023 | 2022-11-07 | - |  |
| [**Imitation Learning with Inconsistent Demonstrations through Uncertainty-based Data Manipulation**](https://ieeexplore.ieee.org/document/9561686/) | ICRA 2021 | 2021-10-18 | - |  |
| [**Causal Reasoning in Simulation for Structure and Transfer Learning of Robot Manipulation Policies**](https://arxiv.org/abs/2103.16772) | ICRA 2021 | 2021-03-31 | [Project](https://sites.google.com/view/crest-causal-struct-xfer-manip) |  |
| [**DART: Noise Injection for Robust Imitation Learning**](https://arxiv.org/abs/1703.09327) | CoRL 2017 | 2017-03-27 | ![Star](https://img.shields.io/github/stars/BerkeleyAutomation/DART?style=social&label=Star) [GitHub](https://github.com/BerkeleyAutomation/DART) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

<!-- ******* 1.3.2 - Imitation Learning from Observation ******* -->
### Imitation Learning from Observation
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| _Reward/Occupancy Recovery_ |
| [**Diffusion Imitation from Observation**](https://arxiv.org/abs/2410.05429) | NeurIPS 2024 | 2024-10-07 | ![Star](https://img.shields.io/github/stars/NTURobotLearningLab/DIFO?style=social&label=Star) [GitHub](https://github.com/NTURobotLearningLab/DIFO) | AIL |
| [DILO: **A Dual Approach to Imitation Learning from Observations with Offline Datasets**](https://arxiv.org/abs/2406.08805) | CoRL 2024 | 2024-06-13 | ![Star](https://img.shields.io/github/stars/hari-sikchi/DILO?style=social&label=Star) [GitHub](https://github.com/hari-sikchi/DILO) |  |
| [**Imitation Learning from Observation with Automatic Discount Scheduling**](https://arxiv.org/abs/2310.07433) | ICLR 2024 | 2023-10-11 | ![Star](https://img.shields.io/github/stars/dwjshift/IL_ADS?style=social&label=Star) [GitHub](https://github.com/dwjshift/IL_ADS) | IRL |
| [**Learning Reward Functions for Robotic Manipulation by Observing Humans**](https://arxiv.org/abs/2211.09019) | ICRA 2023 | 2022-11-16 | - | IRL |
| _State / Representation Alignment and Matching_ |
| [**EgoInfinity: A Web-Scale 4D Hand-Object Interaction Data Engine for Any-View Robot Retargeting and Video-to-Action Robot Learning**](https://arxiv.org/abs/2606.17385) | arXiv | 2026-06-16 | ![Star](https://img.shields.io/github/stars/Rice-RobotPI-Lab/EgoInfinity?style=social&label=Star) [GitHub](https://github.com/Rice-RobotPI-Lab/EgoInfinity) |  |
| [**LIV: Language-Image Representations and Rewards for Robotic Control**](https://arxiv.org/abs/2306.00958) | ICML 2023 | 2023-06-01 | ![Star](https://img.shields.io/github/stars/penn-pal-lab/LIV?style=social&label=Star) [GitHub](https://github.com/penn-pal-lab/LIV) | RepL, LfD, Both Goals, Alignment |
| [**VIP: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training**](https://arxiv.org/abs/2210.00030) | ICLR 2023 | 2022-08-30 | ![Star](https://img.shields.io/github/stars/facebookresearch/vip?style=social&label=Star) [GitHub](https://github.com/facebookresearch/vip) | RepL, LfD, Image Goal |
| [**NIFT: Neural Interaction Field and Template for Object Manipulation**](https://arxiv.org/abs/2210.10992) | ICRA 2023 | 2022-10-20 | ![Star](https://img.shields.io/github/stars/zzilch/NIFT?style=social&label=Star) [GitHub](https://github.com/zzilch/NIFT) |  |
| [ZeST: **Can Foundation Models Perform Zero-Shot Task Specification For Robot Manipulation?**](https://arxiv.org/abs/2204.11134) | L4DC 2022 | 2022-04-23 | [Project](https://sites.google.com/view/zestproject) | Both Goals |
| [**Human-to-Robot Imitation in the Wild**](https://arxiv.org/abs/2207.09450) | RSS 2022 | 2022-07-19 | [Project](https://human2robot.github.io/#) |  |
| [**Ergodic Imitation: Learning from What to Do and What Not to Do**](https://arxiv.org/abs/2103.17098) | ICRA 2021 | 2021-03-31 | - |  |
| [**A Geometric Perspective on Visual Imitation Learning**](https://arxiv.org/abs/2003.02768) | IROS 2020 | 2020-03-05 | - |  |
| [**To Follow or not to Follow: Selective Imitation Learning from Observations**](https://arxiv.org/abs/1912.07670) | CoRL 2019 | 2019-12-16 | [Project](https://youngwoon.github.io/silo/) |  |
| [**Graph-Structured Visual Imitation**](https://arxiv.org/abs/1907.05518) | CoRL 2019 | 2019-07-11 | - |  |
| [**Hindsight Generative Adversarial Imitation Learning**](https://arxiv.org/abs/1903.07854) | arXiv | 2019-03-19 | - |  |
| [**A Cognitive Framework for Imitation Learning**](https://www.sciencedirect.com/science/article/abs/pii/S0921889006000200) | RAS 2006 | 2006-03-13 | - | Conceptual |
| _Model-based / Physics-grounded_ |
| [**Do as I Do: Dexterous Manipulation Data from Everyday Human Videos**](https://arxiv.org/abs/2606.19333) | arXiv | 2026-06-17 | ![Star](https://img.shields.io/github/stars/malik-group/do-as-i-do?style=social&label=Star) [GitHub](https://github.com/malik-group/do-as-i-do) |  |
| [**MimicFunc: Imitating Tool Manipulation from a Single Human Video via Functional Correspondence**](https://arxiv.org/abs/2508.13534) | CoRL 2025 | 2025-08-19 | ![Star](https://img.shields.io/github/stars/mkt1412/FUNCTO_public?style=social&label=Star) [GitHub](https://github.com/mkt1412/FUNCTO_public) |  |
| [**Diff-LfD: Contact-aware Model-based Learning from Visual Demonstration for Robotic Manipulation via Differentiable Physics-based Simulation and Rendering**](https://openreview.net/forum?id=DYPOvNot5F) | CoRL 2023 | 2023-08-31 | - |  |
| [**Imitation Learning as State Matching via Differentiable Physics**](https://arxiv.org/abs/2206.04873) | CVPR 2023 | 2022-06-10 | ![Star](https://img.shields.io/github/stars/sail-sg/ILD?style=social&label=Star) [GitHub](https://github.com/sail-sg/ILD) |  |
| _BC from Observation_ |
| [**Point Policy: Unifying Observations and Actions with Key Points for Robot Manipulation**](https://arxiv.org/abs/2502.20391) | CoRL 2025 | 2025-02-27 | ![Star](https://img.shields.io/github/stars/siddhanthaldar/Point-Policy?style=social&label=Star) [GitHub](https://github.com/siddhanthaldar/Point-Policy) |  |
| [**Giving Robots a Hand: Learning Generalizable Manipulation with Eye-in-Hand Human Video Demonstrations**](https://arxiv.org/abs/2307.05959) | arXiv | 2023-07-12 | [Project](https://giving-robots-a-hand.github.io/) |  |
| [**Zero-Shot Robot Manipulation from Passive Human Videos**](https://arxiv.org/abs/2302.02011) | ICRAW 2023 | 2023-02-03 | [Project](https://sites.google.com/view/human-0shot-robot) |  |
| [**Learning Sensorimotor Primitives of Sequential Manipulation Tasks from Visual Demonstrations**](https://arxiv.org/abs/2203.03797) | ICRA 2022 | 2022-03-08 | - |  |
| [**Motion Reasoning for Goal-Based Imitation Learning**](https://arxiv.org/abs/1911.05864) | ICRA 2020 | 2019-11-13 | - |  |
| [**Learning Actions from Human Demonstration Video for Robotic Manipulation**](https://arxiv.org/abs/1909.04312) | IROS 2019 | 2019-09-10 | - |  |
| _Goal-Conditioned IL_ |
| [**Learning from Demonstrations via Capability-Aware Goal Sampling**](https://arxiv.org/abs/2601.08731) | NeurIPS 2025 | 2026-01-13 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<div align="center">

### <i>Reinforcement Learning (RL)</i>

</div>

<!-- ******* 1.3.10 - Model-free Reinforcement Learning ******* -->
### Model-free Reinforcement Learning
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _RL in Pre-Training_ |
| [**Learning Object Manipulation from Scratch via Contrastive Interaction**](https://arxiv.org/abs/2606.11525) | arXiv | 2026-06-10 | [Project](https://iwr-arxiv.github.io/) |  |
| [**Posterior Behavioral Cloning: Pretraining BC Policies for Efficient RL Finetuning**](https://arxiv.org/abs/2512.16911) | ICML 2026 | 2025-12-18 | - |  |
| [**SegDAC: Visual Generalization in Reinforcement Learning via Dynamic Object Tokens**](https://arxiv.org/abs/2508.09325) | arXiv | 2025-08-12 | [Project](https://segdac.github.io/) |  |
| [**DEAS: DEtached value learning with Action Sequence for Scalable Offline RL**](https://arxiv.org/abs/2510.07730) | ICLR 2026 | 2025-10-09 | ![Star](https://img.shields.io/github/stars/csmile-1006/DEAS-Isaac-GR00T?style=social&label=Star) [GitHub](https://github.com/csmile-1006/DEAS-Isaac-GR00T) |  |
| [**Eye, Robot: Learning to Look to Act with a BC-RL Perception-Action Loop**](https://arxiv.org/abs/2506.10968) | CoRL 2025 | 2025-06-12 | [Project](https://www.eyerobot.net/) |  |
| [**Real-World Reinforcement Learning of Active Perception Behaviors**](https://arxiv.org/abs/2512.01188) | NeurIPS 2025 | 2025-12-01 | ![Star](https://img.shields.io/github/stars/penn-pal-lab/aawr?style=social&label=Star) [GitHub](https://github.com/penn-pal-lab/aawr) |  |
| [**Enhancing Tactile-based Reinforcement Learning for Robotic Control**](https://arxiv.org/abs/2510.21609) | NeurIPS 2025 | 2025-10-24 | ![Star](https://img.shields.io/github/stars/elle-miller/roto?style=social&label=Star) [GitHub](https://github.com/elle-miller/roto) |  |
| [**Emergent Dexterity via Diverse Resets and Large-Scale Reinforcement Learning**](https://arxiv.org/abs/2603.15789) | ICLR 2026 | 2026-03-16 | [Project](https://weirdlabuw.github.io/omnireset/) |  |
| [**ReWiND: Language-Guided Rewards Teach Robot Policies without New Demonstrations**](https://arxiv.org/abs/2505.10911) | CoRL 2025 | 2025-05-16 | [Project](https://rewind-reward.github.io/) |  |
| [**Merging and Disentangling Views in Visual Reinforcement Learning for Robotic Manipulation**](https://arxiv.org/abs/2505.04619) | CoRL 2025 | 2025-05-07 | ![Star](https://img.shields.io/github/stars/aalmuzairee/mad?style=social&label=Star) [GitHub](https://github.com/aalmuzairee/mad) |  |
| [**Ag2x2: Robust Agent-Agnostic Visual Representations for Zero-Shot Bimanual Manipulation**](https://arxiv.org/abs/2507.19817) | IROS 2025 | 2025-07-26 | ![Star](https://img.shields.io/github/stars/ziyin-xiong/Ag2x2?style=social&label=Star) [GitHub](https://github.com/ziyin-xiong/Ag2x2) |
| [**Goal-Oriented Skill Abstraction for Offline Multi-Task Reinforcement Learning**](https://arxiv.org/abs/2507.06628) | ICML 2025 | 2025-07-09 | - |  |
| [**Towards Autonomous Reinforcement Learning for Real-World Robotic Manipulation with Large Language Models**](https://arxiv.org/abs/2503.04280) | RA-L 2025 | 2025-03-06 | ![Star](https://img.shields.io/github/stars/turcato-niccolo/towardsARL?style=social&label=Star) [GitHub](https://github.com/turcato-niccolo/towardsARL) |  |
| [**Impedance Primitive-augmented Hierarchical Reinforcement Learning for Sequential Tasks**](https://arxiv.org/abs/2508.19607) | ICRA 2025 | 2025-08-27 | - |
| [**PEAC: Unsupervised Pre-training for Cross-Embodiment Reinforcement Learning**](https://arxiv.org/abs/2405.14073) | NeurIPS 2024 | 2024-05-23 | ![Star](https://img.shields.io/github/stars/thu-ml/CEURL?style=social&label=Star) [GitHub](https://github.com/thu-ml/CEURL) |  |
| [**Ag2Manip:Learning Novel Manipulation Skills with Agent-Agnostic Visual and Action Representations**](https://arxiv.org/abs/2404.17521) | IROS 2024 | 2024-04-26 |[Project](https://xiaoyao-li.github.io/research/ag2manip/) | |
| [Maniwhere: **Learning to Manipulate Anywhere: A Visual Generalizable Framework For Reinforcement Learning**](https://arxiv.org/abs/2407.15815) | CoRL 2024 | 2024-07-22 | [Project](https://gemcollector.github.io/maniwhere/) |  |
| [**Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning**](https://arxiv.org/abs/2310.15145) | ICRA 2024 | 2023-10-23 | [Project](https://robofume.github.io/) |  |
| [**Robotic Offline RL from Internet Videos via Value-Function Pre-Training**](https://arxiv.org/abs/2309.13041) | NeurIPSW 2023 | 2023-09-22 | - |  |
| [**Q-Transformer: Scalable Offline Reinforcement Learning via Autoregressive Q-Functions**](https://arxiv.org/abs/2309.10150) | CoRL 2023 | 2023-09-22 | [Project](https://qtransformer.github.io/) |  |
| [VELAP: **Expansive Latent Planning for Sparse Reward Offline Reinforcement Learning**](https://openreview.net/pdf?id=xQx1O7WXSA) | CoRL 2023 | 2023-08-30 | - | |
| [**Pre-Training for Robots: Offline RL Enables Learning New Tasks from a Handful of Trials**](https://arxiv.org/abs/2210.05178) | RSS 2023 | 2022-10-11 | [Project](https://sites.google.com/view/ptr-final/) |  |
| [**Decoupling Skill Learning from Robotic Control for Generalizable Object Manipulation**](https://arxiv.org/abs/2303.04016) | ICRA 2023 | 2023-03-07 | [Project](https://kl-research.github.io/decoupskill) |  |
| [**Contextual Latent-Movements Off-Policy Optimization for Robotic Manipulation Skills**](https://arxiv.org/abs/2010.13766) | ICRA 2021 | 2021-10-23 | ![Star](https://img.shields.io/github/stars/SamuelePolimi/lampo?style=social&label=Star) [GitHub](https://github.com/SamuelePolimi/lampo) |  |
| [**QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation**](https://arxiv.org/abs/1806.10293) | CoRL 2018 | 2018-06-21 | ![Star](https://img.shields.io/github/stars/google-research/tensor2robot?style=social&label=Star) [GitHub](https://github.com/google-research/tensor2robot/tree/master/research/qtopt) |  |
| _RL in Fine-Tuning_ |
| [**ReFocus: Progress-Guided Adaptive Practice for Long-Horizon Robotic Manipulation Reinforcement LearningL**](https://arxiv.org/abs/2611.32639) | arXiv | 2026-11-24 | ![Star](https://img.shields.io/github/stars/ReFocus-Robotics/ReFocus?style=social&label=Star) [GitHub](https://github.com/ReFocus-Robotics/ReFocus) |  |
| [**GSBR: Geometric Support Behavior Regularization for Online RL**](https://arxiv.org/abs/2611.05295) | arXiv | 2026-11-03 | ![Star](https://img.shields.io/github/stars/charlesxu0124/gsbr?style=social&label=Star) [GitHub](https://github.com/charlesxu0124/gsbr) |  |
| [**CIDER: Continual Interactive Distillation for Embodied Reinforcement Learning**](https://arxiv.org/abs/2608.21899) | arXiv | 2026-08-22 | - |  |
| [**GAINS: Leveraging Inconsistent Human Intervention Signals in Reinforcement Learning**](https://arxiv.org/abs/2608.15707) | arXiv | 2026-08-16 | ![Star](https://img.shields.io/github/stars/nuomizai/HIL-RL?style=social&label=Star) [GitHub](https://github.com/nuomizai/HIL-RL) |  |
| [**Efficient Real-World Online Reinforcement Learning for Robot Manipulation via Centralized Training and Critic Decomposition**](https://arxiv.org/abs/2608.09762) | arXiv | 2026-08-10 | [Project](https://hil-harc.github.io/) |  |
| [**Preference-Calibrated Human-in-the-Loop Reinforcement Learning for Robotic Manipulation**](https://arxiv.org/abs/2606.03949) | arXiv | 2026-06-02 | - |  |
| [**Progress-Guided Preference Generation for Aligning Generative Control Policies**](https://arxiv.org/abs/2610.25692) | CoRL 2026 | 2026-10-19 | ![Star](https://img.shields.io/github/stars/tunglm2203/pgpg?style=social&label=Star) [GitHub](https://github.com/tunglm2203/pgpg) |  |
| [**RoboFFT: Finetuning generative robot policy via online reinforcement learning with forward process**](https://arxiv.org/abs/2609.32236) | CoRL 2026 | 2026-09-26 | ![Star](https://img.shields.io/github/stars/shshsunny/RoboFFT?style=social&label=Star) [GitHub](https://github.com/shshsunny/RoboFFT) |  |
| [**RankQ: Offline-to-Online Reinforcement Learning via Self-Supervised Action Ranking**](https://arxiv.org/abs/2605.11151) | arXiv | 2026-05-11 | - |  |
| [**Adaptive Q-Chunking for Offline-to-Online Reinforcement Learning**](https://arxiv.org/abs/2605.05544) | arXiv | 2026-05-07 | - |  |
| [**Non-Prehensile Throwing: A Reinforcement Learning Perspective**](https://arxiv.org/abs/2609.00771) | IROS 2026 | 2026-09-01 | - |  |
| [**SPAR: Support-Preserving Action Rectification**](https://arxiv.org/abs/2605.27877) | ICML 2026 | 2026-05-27 | - |  |
| [**OGPO: Sample Efficient Full-Finetuning of Generative Control Policies**](https://arxiv.org/abs/2605.03065) | ICML 2026 | 2026-05-04 | - |  |
| [**FASTER: Value-Guided Sampling for Fast RL**](https://arxiv.org/abs/2604.19730) | arXiv | 2026-04-21 | ![Star](https://img.shields.io/github/stars/alexanderswerdlow/faster?style=social&label=Star) [GitHub](https://github.com/alexanderswerdlow/faster) |  |
| [**From Prior to Pro: Efficient Skill Mastery via Distribution Contractive RL Finetuning**](https://arxiv.org/abs/2603.10263) | ICML 2026 | 2026-03-10 | ![Star](https://img.shields.io/github/stars/real-stanford/dice-rl?style=social&label=Star) [GitHub](https://github.com/real-stanford/dice-rl) |  |
| [**Proximal Action Replacement for Behavior Cloning Actor-Critic in Offline Reinforcement Learning**](https://arxiv.org/abs/2602.07441) | arXiv | 2026-02-07 | ![Star](https://img.shields.io/github/stars/NeuroDong/OfflineRL-PAR?style=social&label=Star) [GitHub](https://github.com/NeuroDong/OfflineRL-PAR) |  |
| [**Behavioral Mode Discovery for Fine-tuning Multimodal Generative Policies**](https://arxiv.org/abs/2605.11387) | ICML 2026 | 2026-05-12 | [Project](https://behav-mod-dis.github.io/) |  |
| [**Learning-based Cooperative Robotic Paper Wrapping: A Unified Control Policy with Residual Force Control**](https://arxiv.org/abs/2511.03181) | arXiv | 2025-11-05 | - |  |
| [**Residual Off-Policy RL for Finetuning Behavior Cloning Policies**](https://arxiv.org/abs/2509.19301) | ICLRW 2026 | 2025-09-23 | [Project](https://residual-offpolicy-rl.github.io/) |  |
| [**Fast Trajectory Planner with a Reinforcement Learning-based Controller for Robotic Manipulators**](https://arxiv.org/abs/2509.17381) | arXiv | 2025-09-22 | ![Star](https://img.shields.io/github/stars/wyl1253/FTP4RM?style=social&label=Star) [GitHub](https://github.com/wyl1253/FTP4RM) |  |
| [**EXPO: Stable Reinforcement Learning with Expressive Policies**](https://arxiv.org/abs/2507.07986) | ICLR 2026 | 2025-07-10 | - |  |
| [**Reinforcement Learning via Implicit Imitation Guidance**](https://arxiv.org/abs/2506.07505) | arXiv | 2025-06-09 | - |  |
| [**What Matters for Batch Online Reinforcement Learning in Robotics?**](https://arxiv.org/abs/2505.08078) | ICLR 2026 | 2025-05-12 | [Project](https://pd-perry.github.io/batch-online-rl/) |  |
| [**Reducing Oracle Feedback with Vision-Language Embeddings for Preference-Based RL**](https://arxiv.org/abs/2603.28053) | ICRA 2026 | 2026-03-30 | [Project](https://roved-icra-2026.github.io/) |  |
| [**Learning from Suboptimal Data in Continuous Control via Auto-Regressive Soft Q-Network**](https://arxiv.org/abs/2502.00288) | ICML 2025 | 2025-02-01 | - |  |
| [**Policy Decorator: Model-Agnostic Online Refinement for Large Policy Model**](https://arxiv.org/abs/2412.13630) | ICLR 2025 | 2024-12-18 | ![Star](https://img.shields.io/github/stars/tongzhoumu/policy_decorator?style=social&label=Star) [GitHub](https://github.com/tongzhoumu/policy_decorator) |  |
| [**TREND: Tri-teaching for Robust Preference-based Reinforcement Learning with Demonstrations**](https://arxiv.org/abs/2505.06079) | ICRA 2025 | 2025-05-09 | [Project](https://shuaiyihuang.github.io/publications/TREND/) |  |
| [**RLDG: Robotic Generalist Policy Distillation via Reinforcement Learning**](https://arxiv.org/abs/2412.09858) | RSS 2025 | 2024-12-13 | [Project](https://generalist-distillation.github.io/) |  |
| [HIL-SERL: **Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning**](https://arxiv.org/abs/2410.21845) | SR 2025 | 2024-10-29 | [Project](https://hil-serl.github.io/) |  |
| [**Policy-Agnostic RL: Offline RL and Online RL Fine-Tuning of Any Class and Backbone**](https://arxiv.org/abs/2412.06685) | ICLRW 2025 | 2024-12-09 | ![Star](https://img.shields.io/github/stars/MaxSobolMark/PolicyAgnosticRL?style=social&label=Star) [GitHub](https://github.com/MaxSobolMark/PolicyAgnosticRL) |  |
| [**From Imitation to Refinement -- Residual RL for Precise Assembly**](https://arxiv.org/abs/2407.16677) | ICRA 2025 | 2024-07-23 | ![Star](https://img.shields.io/github/stars/ankile/robust-rearrangement?style=social&label=Star) [GitHub](https://github.com/ankile/robust-rearrangement) |  |
| [**PointPatchRL - Masked Reconstruction Improves Reinforcement Learning on Point Clouds**](https://arxiv.org/abs/2410.18800) | CoRL 2024 | 2024-10-24 | [Project](https://alrhub.github.io/pprl-website) |  |
| [**SPIRE: Synergistic Planning, Imitation, and Reinforcement for Long-Horizon Manipulation**](https://arxiv.org/abs/2410.18065) | CoRL 2024 | 2024-10-23 | [Project](https://sites.google.com/view/spire-corl-2024) |  |
| [V-GPS: **Steering Your Generalists: Improving Robotic Foundation Models via Value Guidance**](https://arxiv.org/abs/2410.13816) | CoRL 2024 | 2024-10-17 | ![Star](https://img.shields.io/github/stars/nakamotoo/V-GPS?style=social&label=Star) [GitHub](https://github.com/nakamotoo/V-GPS) |  |
| [**A Task-Adaptive Deep Reinforcement Learning Framework for Dual-Arm Robot Manipulation**](https://ieeexplore.ieee.org/document/10409120) | TASE 2024 | 2024-01-18 | - |  |
| [**Accelerating Reinforcement Learning of Robotic Manipulations via Feedback from Large Language Models**](https://arxiv.org/abs/2311.02379) | CoRLW 2023 | 2023-11-04 | - |  |
| [**Coarse-to-Fine Q-attention: Efficient Learning for Visual Robotic Manipulation via Discretisation**](https://arxiv.org/abs/2106.12534) | CVPR 2022 | 2021-06-26 | ![Star](https://img.shields.io/github/stars/stepjam/ARM?style=social&label=Star) [GitHub](https://github.com/stepjam/ARM) |  |
| [**Efficient Robotic Manipulation Through Offline-to-Online Reinforcement Learning and Goal-Aware State Information**](https://arxiv.org/abs/2110.10905) | ICRA 2021 | 2021-10-21 | - |  |
| [**Residual Reinforcement Learning for Robot Control**](https://arxiv.org/abs/1812.03201) | ICRA 2019 | 2018-12-07 | - |  |
| _Model-agnostic Strategies_ |
| [**One Demonstration Is Enough for Real-World Robotic Reinforcement Learning**](https://arxiv.org/abs/2607.01651) | arXiv | 2026-07-02 | ![Star](https://img.shields.io/github/stars/autoserl/AutoSERL?style=social&label=Star) [GitHub](https://github.com/autoserl/AutoSERL) |  |
| [**UniIntervene: Agentic Intervention for Efficient Real-World Reinforcement Learning**](https://arxiv.org/abs/2606.12372) | arXiv | 2026-06-10 | [Project](https://denghaoyuan123.github.io/UniIntervene-project/) |  |
| [**Parallel Heuristic Search as Inference for Actor-Critic Reinforcement Learning Models**](https://arxiv.org/abs/2509.25402) | arXiv | 2025-09-29 | [Project](https://p-achs.github.io/) |  |
| _RL for VLA Models_ |
| See [Vision Language Action Models with RL](#2d-vision-language-action-models-with-rl) |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

<!-- ******* 1.3.10 - Model-free Reinforcement Learning ******* -->
### Model-based Reinforcement Learning
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Imagination Trajectory Generation_ |
| [**Learning Task-Sufficient World Models by Synergizing Agentic Exploration and Structured Modeling**](https://arxiv.org/abs/2607.04409) | ICML 2026 | 2026-07-05 | [Project](https://sites.google.com/view/mist-wm/home) |  |
| [**Mash, Spread, Slice! Learning to Manipulate Object States via Visual Spatial Progress**](https://arxiv.org/abs/2509.24129) | ICRA 2026 | 2025-09-28 | [Project](https://vision.cs.utexas.edu/projects/sparta-robot/) |  |
| [**Offline vs. Online Learning in Model-based RL: Lessons for Data Collection Strategies**](https://arxiv.org/abs/2509.05735) | RLC 2025 | 2025-09-06 | ![Star](https://img.shields.io/github/stars/swsychen/Offline_vs_Online_in_MBRL?style=social&label=Star) [GitHub](https://github.com/swsychen/Offline_vs_Online_in_MBRL) |  |
| [**GWM: Towards Scalable Gaussian World Models for Robotic Manipulation**](https://arxiv.org/abs/2508.17600) | ICCV 2025 | 2025-08-25 | [Project](https://gaussian-world-model.github.io/) | |
| [**Video-Enhanced Offline Reinforcement Learning: A Model-Based Approach**](https://arxiv.org/abs/2505.06482) | ICML 2025 | 2025-05-10 | ![Star](https://img.shields.io/github/stars/panmt/VeoRL?style=social&label=Star) [GitHub](https://github.com/panmt/VeoRL) |  |
| [**DayDreamer: World Models for Physical Robot Learning**](https://arxiv.org/abs/2206.14176) | CoRL 2022 | 2022-06-28 | [Project](https://danijar.com/project/daydreamer/) |  |
| [**Mastering Diverse Domains through World Models**](https://arxiv.org/abs/2301.04104) | Nature 2025 | 2023-01-10 | ![Star](https://img.shields.io/github/stars/danijar/dreamerv3?style=social&label=Star) [GitHub](https://github.com/danijar/dreamerv3) |  |
| [**Masked World Models for Visual Control**](https://arxiv.org/abs/2206.14244) | CoRL 2022 | 2022-06-28 | ![Star](https://img.shields.io/github/stars/younggyoseo/MWM?style=social&label=Star) [GitHub](https://github.com/younggyoseo/MWM) |  |
| [**Reinforcement Learning with Action-Free Pre-Training from Videos**](https://arxiv.org/abs/2203.13880) | ICML 2022 | 2022-03-25 | ![Star](https://img.shields.io/github/stars/younggyoseo/apv?style=social&label=Star) [GitHub](https://github.com/younggyoseo/apv) |  |
| [**Offline Reinforcement Learning from Images with Latent Space Models**](https://arxiv.org/abs/2012.11547) | L4DC 2021 | 2020-12-21 | ![Star](https://img.shields.io/github/stars/rmrafailov/LOMPO?style=social&label=Star) [GitHub](https://github.com/rmrafailov/LOMPO) |  |
| [**Mastering Atari with Discrete World Models**](https://arxiv.org/abs/2010.02193) | ICLR 2021 | 2020-10-05 | ![Star](https://img.shields.io/github/stars/danijar/dreamerv2?style=social&label=Star) [GitHub](https://github.com/danijar/dreamerv2) |  |
| [**Dream to Control: Learning Behaviors by Latent Imagination**](https://arxiv.org/abs/1912.01603) | ICLR 2020 | 2019-12-03| ![Star](https://img.shields.io/github/stars/google-research/dreamer?style=social&label=Star) [GitHub](https://github.com/google-research/dreamer) |  |
| [**Dyna, An Integrated Architecture for Learning, Planning, and Reacting**](https://dl.acm.org/doi/10.1145/122344.122377) | ACM Sigart Bulletin 1991 | 1991-07-01 | - |  |
| _Planning_ |
| [**Scaling World-Model Reinforcement Learning Through Diffusion Policy Optimization**](https://arxiv.org/abs/2605.26282) | arXiv | 2026-05-25 | ![Star](https://img.shields.io/github/stars/Edmond1Cheng/MBDPO?style=social&label=Star) [GitHub](https://github.com/Edmond1Cheng/MBDPO) |  |
| [**Robust Online Residual Refinement via Koopman-Guided Dynamics Modeling**](https://arxiv.org/abs/2509.12562) | arXiv | 2025-09-16 | [Project](https://zhefeigong.github.io/korr-robot/) |  |
| [**Improving Pre-Trained Vision-Language-Action Policies with Model-Based Search**](https://arxiv.org/abs/2508.12211) | arXiv | 2025-08-17 | - | |
| [**Q-STAC: Q-Guided Stein Variational Model Predictive Actor-Critic**](https://arxiv.org/abs/2507.06625) | IROS 2026 | 2025-07-09 | [Project](https://sites.google.com/view/q-stac#h.mprn6mj2v3sr) |  |
| [**TD-MPC2: Scalable, Robust World Models for Continuous Control**](https://arxiv.org/abs/2310.16828) | ICLR 2024 | 2023-10-25 | ![Star](https://img.shields.io/github/stars/nicklashansen/tdmpc2?style=social&label=Star) [GitHub](https://github.com/nicklashansen/tdmpc2) | |
| [TD-MPC: **Temporal Difference Learning for Model Predictive Control**](https://arxiv.org/abs/2203.04955) | ICML 2022 | 2022-03-09 | ![Star](https://img.shields.io/github/stars/nicklashansen/tdmpc?style=social&label=Star) [GitHub](https://github.com/nicklashansen/tdmpc) |  |
| [**Learning Neural Network Policies with Guided Policy Search under Unknown Dynamics**](https://papers.nips.cc/paper_files/paper/2014/hash/c7c9344b5a3c0533e29fa69ce807cf08-Abstract.html) | NeurIPS 2014 | 2014 | - |  |
| [**Learning Complex Neural Network Policies with Trajectory Optimization**](https://proceedings.mlr.press/v32/levine14.html) | ICML 2014 | 2014 | - |  |
| [**Variational Policy Search via Trajectory Optimization**](https://proceedings.neurips.cc/paper_files/paper/2013/hash/38af86134b65d0f10fe33d30dd76442e-Abstract.html) | NeurIPS 2013 | 2013 | - |  |
| [**Guided Policy Search**](https://proceedings.mlr.press/v28/levine13.html) | ICML 2013 | 2013 | ![Star](https://img.shields.io/github/stars/cbfinn/gps?style=social&label=Star) [GitHub](https://github.com/cbfinn/gps) |  |
| _Differentiable RL_ |
| [**Stabilizing Reinforcement Learning in Differentiable Multiphysics Simulation**](https://arxiv.org/abs/2412.12089) | ICLR 2025 | 2024-12-16 | ![Star](https://img.shields.io/github/stars/rewarped/rewarped?style=social&label=Star) [GitHub](https://github.com/rewarped/rewarped) |  |
| [**DiffTORI: Differentiable Trajectory Optimization for Deep Reinforcement and Imitation Learning**](https://arxiv.org/abs/2402.05421) | NeurIPS 2024 | 2024-02-08 | ![Star](https://img.shields.io/github/stars/wkwan7/DiffTORI?style=social&label=Star) [GitHub](https://github.com/wkwan7/DiffTORI) |  |
| [**SAM-RL: Sensing-Aware Model-Based Reinforcement Learning via Differentiable Physics-Based Simulation and Rendering**](https://arxiv.org/abs/2210.15185) | RSS 2023 | 2022-10-27 | [Project](https://sites.google.com/view/rss-sam-rl) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


---


<!-- ******* 1.3.3 - RL and IL ******* -->
### RL and IL
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Methods support for RL and IL_ |
| [**Dual RL: Unification and New Methods for Reinforcement and Imitation Learning**](https://arxiv.org/abs/2302.08560) | ICLR 2024 | 2023-02-16 | ![Star](https://img.shields.io/github/stars/hari-sikchi/DVL?style=social&label=Star) [GitHub](https://github.com/hari-sikchi/DVL) | |
| [**Frame Mining: a Free Lunch for Learning Robotic Manipulation from 3D Point Clouds**](https://arxiv.org/abs/2210.07442) | CoRL 2022 | 2022-10-14 | ![Star](https://img.shields.io/github/stars/xuanlinli17/corl_22_frame_mining?style=social&label=Star) [GitHub](https://github.com/xuanlinli17/corl_22_frame_mining) |  |
| _IL Pre-training + RL Fine-tuning_ |
| [**VaDar: Implicit Goal Conditioning via Value Disaggregation**](https://arxiv.org/abs/2610.26629) | arXiv | 2026-10-19 | ![Star](https://img.shields.io/github/stars/simchowitzlabpublic/vadar-public?style=social&label=Star) [GitHub](https://github.com/simchowitzlabpublic/vadar-public) | |
| [**ReF-HIL: Shaping the Critic around Human Action Neighborhoods for Efficient Human-in-the-Loop Reinforcement Learning**](https://arxiv.org/abs/2609.37131) | arXiv | 2026-09-29 | [Project](https://anonymous.4open.science/w/ReF-HIL-7762/) | |
| [**BEE: Intervention-Adaptive Real-World Reinforcement Learning with Vision-Language-Action Models**](https://arxiv.org/abs/2609.27450) | arXiv | 2026-09-23 | - | |
| [**Beyond Imitation: Self-Improving Robot Policies via Off-Policy Q-Planning**](https://arxiv.org/abs/2608.21204) | arXiv | 2026-08-21 | ![Star](https://img.shields.io/github/stars/varungiridhar/qplanning-code?style=social&label=Star) [GitHub](https://github.com/varungiridhar/qplanning-code) | |
| [**AWLS: Advantage-Weighted Latent Steering for One-Step Generative Robotic Manipulation Policies**](https://arxiv.org/abs/2610.27736) | CoRL 2026 | 2026-10-20 | [Project](https://awls-corl2026.github.io/) | |
| [**Beyond Action Residuals: Real-World Robot Policy Steering via Bottleneck Latent Reinforcement Learning**](https://arxiv.org/abs/2605.19919) | arXiv | 2026-05-19 | ![Star](https://img.shields.io/github/stars/manutdmoon/ZPRL?style=social&label=Star) [GitHub](https://github.com/manutdmoon/ZPRL) | |
| [**Scaling by Diversified Experience for Vision-Language-Action Models**](https://arxiv.org/abs/2606.09009) | ICML 2026 | 2026-06-08 | [Project](https://sy-vla.github.io/) | |
| [**TMRL: Diffusion Timestep-Modulated Pretraining Enables Exploration for Efficient Policy Finetuning**](https://arxiv.org/abs/2605.12236) | RSS 2026 | 2026-05-12 | [Project](https://weirdlabuw.github.io/tmrl/) | |
| [**ReinforceGen: Hybrid Skill Policies with Automated Data Generation and Reinforcement Learning**](https://arxiv.org/abs/2512.16861) | arXiv | 2025-12-18 | [Project](https://reinforcegen.github.io/) | |
| [**When Life Gives You BC, Make Q-functions: Extracting Q-values from Behavior Cloning for On-Robot Reinforcement Learning**](https://arxiv.org/abs/2605.05172) | RSS 2026 | 2026-05-06 | ![Star](https://img.shields.io/github/stars/rai-opensource/q2rl?style=social&label=Star) [GitHub](https://github.com/rai-opensource/q2rl) | |
| [**Human-in-the-loop Online Rejection Sampling for Robotic Manipulation**](https://arxiv.org/abs/2510.26406) | arXiv | 2025-10-30 | ![Star](https://img.shields.io/github/stars/hiors-project/hiors?style=social&label=Star) [GitHub](https://github.com/hiors-project/hiors) | |
| [**RL-100: Performant Robotic Manipulation with Real-World Reinforcement Learning**](https://arxiv.org/abs/2510.14830) | SR 2026 | 2025-10-16 | [Project](https://lei-kun.github.io/RL-100/) | |
| [**Sketch-to-Skill: Bootstrapping Robot Learning with Human Drawn Trajectory Sketches**](https://arxiv.org/abs/2503.11918) | RSS 2025 | 2025-03-14 | - | |
| [**Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning**](https://arxiv.org/abs/2410.21845) | SR 2025 | 2024-10-29 | ![Star](https://img.shields.io/github/stars/rail-berkeley/hil-serl?style=social&label=Star) [GitHub](https://github.com/rail-berkeley/hil-serl) | |
| [**PLANRL: A Motion Planning and Imitation Learning Framework to Bootstrap Reinforcement Learning**](https://arxiv.org/abs/2408.04054) | arXiv | 2024-08-07 | ![Star](https://img.shields.io/github/stars/raaslab/HYBRID-RL?style=social&label=Star) [GitHub](https://github.com/raaslab/HYBRID-RL) | |
| [**Coherent Soft Imitation Learning**](https://arxiv.org/abs/2305.16498) | NeurIPS 2023 | 2023-05-25 | ![Star](https://img.shields.io/github/stars/google-deepmind/csil?style=social&label=Star) [GitHub](https://github.com/google-deepmind/csil) | |
| [**Q-attention: Enabling Efficient Learning for Vision-based Robotic Manipulation**](https://arxiv.org/abs/2105.14829) | RA-L 2022 | 2021-05-31 | ![Star](https://img.shields.io/github/stars/stepjam/ARM?style=social&label=Star) [GitHub](https://github.com/stepjam/ARM) | |
| [FERM: **A Framework for Efficient Robotic Manipulation**](https://openreview.net/pdf?id=RBfB8MOxjE-) | NeurIPSW 2021 | 2021-10-13 | ![Star](https://img.shields.io/github/stars/PhilipZRH/ferm?style=social&label=Star) [GitHub](https://github.com/PhilipZRH/ferm) | |
| [**Demonstration-Guided Reinforcement Learning with Learned Skills**](https://arxiv.org/abs/2107.10253) | CoRL 2021 | 2021-07-21 | ![Star](https://img.shields.io/github/stars/clvrai/skild?style=social&label=Star) [GitHub](https://github.com/clvrai/skild) | |
| [SkiLD: **Skill Learning and Task Outcome Prediction for Manipulation**](https://ieeexplore.ieee.org/document/5980200) | ICRA 2011 | 2011-08-18 | - | |
| _RL Pre-training + IL Fine-tuning_ |
| [**How to Spend Your Robot Time: Bridging Kickstarting and Offline Reinforcement Learning for Vision-based Robotic Manipulation**](https://arxiv.org/abs/2205.03353) | IROS 2022 | 2022-05-06 | - | |
| [**Distilling Motion Planner Augmented Policies into Visual Control Policies for Robot Manipulation**](https://arxiv.org/abs/2111.06383) | CoRL 2021 | 2021-11-11 | ![Star](https://img.shields.io/github/stars/clvrai/mopa-pd?style=social&label=Star) [GitHub](https://github.com/clvrai/mopa-pd) | |
| _Reward Shaping from IL_ |
| [**Task-Space Imitation Guidance for Efficient Reinforcement Learning**](https://arxiv.org/abs/2610.07527) | CoRL 2026 | 2026-10-05 | [Project](https://sanctuary.ai/news/tiger/) | |
| [**Imitation Learning from a Single Temporally Misaligned Video**](https://arxiv.org/abs/2502.05397) | ICML 2025 | 2025-02-08 | ![Star](https://img.shields.io/github/stars/portal-cornell/orca?style=social&label=Star) [GitHub](https://github.com/portal-cornell/orca) | |
| [**From Imitation to Refinement -- Residual RL for Precise Assembly**](https://arxiv.org/abs/2407.16677) | CoRLW 2024 | 2024-07-23 | ![Star](https://img.shields.io/github/stars/ankile/robust-rearrangement?style=social&label=Star) [GitHub](https://github.com/ankile/robust-rearrangement) | |
| [**RoboCLIP: One Demonstration is Enough to Learn Robot Policies**](https://arxiv.org/abs/2310.07899) | NeurIPS 2023 | 2023-10-11 | ![Star](https://img.shields.io/github/stars/sumedh7/RoboCLIP?style=social&label=Star) [GitHub](https://github.com/sumedh7/RoboCLIP) | |
| [**Watch and Match: Supercharging Imitation with Regularized Optimal Transport**](https://arxiv.org/abs/2206.15469) | CoRL 2022 | 2022-06-30 | ![Star](https://img.shields.io/github/stars/siddhanthaldar/ROT?style=social&label=Star) [GitHub](https://github.com/siddhanthaldar/ROT) |  |
| [**Generalizable Imitation Learning from Observation via Inferring Goal Proximity**](https://openreview.net/forum?id=lp9foO8AFoD) | NeurIPS 2021 | 2021-11-10 | ![Star](https://img.shields.io/github/stars/clvrai/goal_prox_il?style=social&label=Star) [GitHub](https://github.com/clvrai/goal_prox_il) | |
| [**Learning by Watching: Physical Imitation of Manipulation Skills from Human Videos**](https://arxiv.org/abs/2101.07241) | IROS 2021 | 2021-01-18 | [Project](https://www.pair.toronto.edu/lbw-kp/) | |
| [**Offline Learning from Demonstrations and Unlabeled Experience**](https://arxiv.org/abs/2011.13885) | NeurIPSW 2020 | 2020-11-27 | ![Star](https://img.shields.io/github/stars/stanford-iprl-lab/Concept2Robot?style=social&label=Star) [GitHub](https://github.com/stanford-iprl-lab/Concept2Robot) | |
| [**Concept2Robot: Learning Manipulation Concepts from Instructions and Human Demonstrations**](https://www.roboticsproceedings.org/rss16/p082.pdf) | RSS 2020 | 2020-01-30 | ![Star](https://img.shields.io/github/stars/stanford-iprl-lab/Concept2Robot?style=social&label=Star) [GitHub](https://github.com/stanford-iprl-lab/Concept2Robot) | |
| [**IRIS: Implicit Reinforcement without Interaction at Scale for Learning Control from Offline Robot Manipulation Data**](https://arxiv.org/abs/1911.05321) | ICRA 2020 | 2019-11-13 | [Project](https://sites.google.com/stanford.edu/iris/) | |
| [**Better-than-Demonstrator Imitation Learning via Automatically-Ranked Demonstrations**](https://arxiv.org/abs/1907.03976) | CoRL 2019 | 2019-07-09 | ![Star](https://img.shields.io/github/stars/dsbrown1331/CoRL2019-DREX?style=social&label=Star) [GitHub](https://github.com/dsbrown1331/CoRL2019-DREX) | IRL |
| [**Reinforcement and Imitation Learning for Diverse Visuomotor Skills**](https://arxiv.org/abs/1802.09564) | RSS 2018 | 2018-02-26 | - | |
| [**Imitation from Observation: Learning to Imitate Behaviors from Raw Video via Context Translation**](https://arxiv.org/abs/1707.03374) | ICRA 2018 | 2017-07-11 | ![Star](https://img.shields.io/github/stars/wyndwarrior/imitation_from_observation?style=social&label=Star) [GitHub](https://github.com/wyndwarrior/imitation_from_observation) | |
| [**Unsupervised Perceptual Rewards for Imitation Learning**](https://arxiv.org/abs/1612.06699) | RSS 2017 | 2016-12-20 | [Project](https://sermanet.github.io/rewards/) | |
| [**Guided Cost Learning: Deep Inverse Optimal Control via Policy Optimization**](https://arxiv.org/abs/1603.00448) | ICML 2016 | 2016-03-01 | - | IRL |
| _Joint Optimization_ |
| [**DONIC: Generalist Dexterous Bimanual Tracking Control from Human Demonstrations**](https://arxiv.org/abs/2610.29997) | arXiv | 2026-10-21 | ![Star](https://img.shields.io/github/stars/Ropedia/DONIC?style=social&label=Star) [GitHub](https://github.com/Ropedia/DONIC) | |
| [**Temporal Self-Imitation Learning**](https://arxiv.org/abs/2606.19752) | arXiv | 2025-06-18 | ![Star](https://img.shields.io/github/stars/generalroboticslab/TSIL?style=social&label=Star) [GitHub](https://github.com/generalroboticslab/TSIL) | |
| [**IN-RIL: Interleaved Reinforcement and Imitation Learning for Policy Fine-Tuning**](https://arxiv.org/abs/2505.10442) | arXiv | 2025-05-15 | ![Star](https://img.shields.io/github/stars/ucd-dare/IN-RIL?style=social&label=Star) [GitHub](https://github.com/ucd-dare/IN-RIL) | |
| [**RLingua: Improving Reinforcement Learning Sample Efficiency in Robotic Manipulations With Large Language Models**](https://arxiv.org/abs/2403.06420) | RA-L 2024 | 2024-03-11 | [Gitlab](https://rlingua.github.io/) | |
| [**Accelerating Interactive Human-like Manipulation Learning with GPU-based Simulation and High-quality Demonstrations**](https://arxiv.org/abs/2212.02126) | Humanoids 2022 | 2022-12-05 | [Project](https://git.ais.uni-bonn.de/mosbach/gym-grasp) | |
| [**AW-Opt: Learning Robotic Skills with Imitation and Reinforcement at Scale**](https://arxiv.org/abs/2111.05424) | CoRL 2021 | 2021-11-09 | [Project](https://awopt.github.io/) | |
| [**Augmenting GAIL with BC for Sample Efficient Imitation Learning**](https://arxiv.org/abs/2001.07798) | CoRL 2020 | 2020-01-21 | ![Star](https://img.shields.io/github/stars/rohitrango/BC-regularized-GAIL?style=social&label=Star) [GitHub](https://github.com/rohitrango/BC-regularized-GAIL) | |
| _Human-in-loop RL_ |
| [**Real-world Reinforcement Learning from Suboptimal Interventions**](https://arxiv.org/abs/2512.24288) | arXiv | 2025-12-30 | [Project](https://silri-rl.github.io/) | |
| _In-Context RL_ |
| [**VLRLA: Deployment-Time Adaptation of Vision-Language-Action Models through In-Context Reinforcement Learning**](https://arxiv.org/abs/2610.19517) | arXiv | 2021-10-14 | - | |
| [**Demonstration-Conditioned Reinforcement Learning for Few-Shot Imitation**](https://proceedings.mlr.press/v139/dance21a.html) | ICML 2021 | 2021-06-11 | - | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<div align="center">

### <i>Learning with Auxiliary Tasks</i>

</div>

### World Model
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |  
|:--------|:--------:|:--------:|:--------:|
| _Generative Visual WMs_ |
| [**RISE: Self-Improving Robot Policy with Compositional World Model**](https://arxiv.org/abs/2602.11075) | RSS 2026 | 2026-03-11 | [Project](https://opendrivelab.com/kai0-rl/) | |
| [**iMoWM: Taming Interactive Multi-Modal World Model for Robotic Manipulation**](https://arxiv.org/abs/2510.09036) | arXiv | 2025-10-10 | [Project](https://xingyoujun.github.io/imowm/) | |
| [**Vid2World: Crafting Video Diffusion Models to Interactive World Models**](https://arxiv.org/abs/2505.14357) | ICLR 2026 | 2025-05-20 | [Project](https://knightnemo.github.io/vid2world/) | |
| [**OSVI-WM: One-Shot Visual Imitation for Unseen Tasks using World-Model-Guided Trajectory Generation**](https://arxiv.org/abs/2505.20425) | NeurIPS 2025 | 2025-05-26 | ![Star](https://img.shields.io/github/stars/raktimgg/osvi-wm?style=social&label=Star) [GitHub](https://github.com/raktimgg/osvi-wm) | |
| [**Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets**](https://arxiv.org/abs/2504.02792) | RSS 2025 | 2025-04-03 | ![Star](https://img.shields.io/github/stars/WEIRDLabUW/unified-world-model?style=social&label=Star) [GitHub](https://github.com/WEIRDLabUW/unified-world-model) | |
| [**Dream to Manipulate: Compositional World Models Empowering Robot Imitation Learning with Imagination**](https://arxiv.org/abs/2412.14957) | ICLR 2025 | 2024-12-19 | ![Star](https://img.shields.io/github/stars/leobarcellona/drema_code?style=social&label=Star) [GitHub](https://github.com/leobarcellona/drema_code) | |
| [SWIM: **Structured World Models from Human Videos**](https://arxiv.org/abs/2308.10901) | RSS 2023 | 2023-08-23 | [Project](https://human-world-model.github.io/) | |
| _3D/Physics-consistent WMs_ |
| [**MVISTA-4D: View-Consistent 4D World Model with Test-Time Action Inference for Robotic Manipulation**](https://arxiv.org/abs/2602.09878) | ICML 2026 | 2026-02-10 | - |  |
| [**Mirage2Matter: A Physically Grounded Gaussian World Model from Video**](https://arxiv.org/abs/2602.00096) | arXiv | 2026-01-24 | - |  |
| [**ORV: 4D Occupancy-centric Robot Video Generation**](https://arxiv.org/abs/2506.03079) | CVPR 2026 | 2025-06-03 | ![Star](https://img.shields.io/github/stars/OrangeSodahub/ORV?style=social&label=Star) [GitHub](https://github.com/OrangeSodahub/ORV) |  |
| [**GAF: Gaussian Action Field as a Dynamic World Model for Robotic Manipulation**](https://arxiv.org/abs/2506.14135) | ICRA 2026 | 2025-06-17 | - | |
| [**3DFlowAction: Learning Cross-Embodiment Manipulation from 3D Flow World Model**](https://arxiv.org/abs/2506.06199) | arXiv | 2025-06-06 | ![Star](https://img.shields.io/github/stars/Hoyyyaard/3DFlowAction?style=social&label=Star) [GitHub](https://github.com/Hoyyyaard/3DFlowAction/) |  |
| [**ParticleFormer: A 3D Point Cloud World Model for Multi-Object, Multi-Material Robotic Manipulation**](https://arxiv.org/abs/2506.23126) | CoRL 2025 | 2025-06-29 | [Project](https://particleformer.github.io/) | |
| [**ManiGaussian++: General Robotic Bimanual Manipulation with Hierarchical Gaussian World Model**](https://arxiv.org/abs/2506.19842) | IROS 2025 | 2025-06-24 | ![Star](https://img.shields.io/github/stars/April-Yz/ManiGaussian_Bimanual?style=social&label=Star) [GitHub](https://github.com/April-Yz/ManiGaussian_Bimanual) | |
| [**GWM: Towards Scalable Gaussian World Models for Robotic Manipulation**](https://arxiv.org/abs/2508.17600) | ICCV 2025 | 2025-08-25 | [Project](https://gaussian-world-model.github.io/) | |
| [**Physically Embodied Gaussian Splatting: A Realtime Correctable World Model for Robotics**](https://arxiv.org/abs/2406.10788) | CoRL 2024 | 2024-06-16 | [Project](https://embodied-gaussians.github.io/) | 3DGS |
| [**ManiGaussian: Dynamic Gaussian Splatting for Multi-task Robotic Manipulation**](https://arxiv.org/abs/2403.08321) | ECCV 2024 | 2024-03-13 | ![Star](https://img.shields.io/github/stars/GuanxingLu/ManiGaussian?style=social&label=Star) [GitHub](https://github.com/GuanxingLu/ManiGaussian) |  |
| _Policy Learning with WMs_ |
| [**Σ-LeWM: Learning World Models via S-Information for Robot Control**](https://arxiv.org/abs/2611.12732) | arXiv | 2026-11-09 | ![Star](https://img.shields.io/github/stars/zuxinrui/sigma-lewm?style=social&label=Star) [GitHub](https://github.com/zuxinrui/sigma-lewm) |  |
| [**LeWAM: End-to-End World and Action Modeling with JEPAs**](https://arxiv.org/abs/2610.12818) | arXiv | 2026-10-08 | ![Star](https://img.shields.io/github/stars/MinghaoFu/lewam?style=social&label=Star) [GitHub](https://github.com/MinghaoFu/lewam) |  |
| [**Learning Massively Multitask World Models for Continuous Control**](https://arxiv.org/abs/2511.19584) | arXiv | 2025-11-24 | ![Star](https://img.shields.io/github/stars/nicklashansen/newt?style=social&label=Star) [GitHub](https://github.com/nicklashansen/newt) |  |
| [**Ctrl-World: A Controllable Generative World Model for Robot Manipulation**](https://arxiv.org/abs/2510.10125) | ICLR 2026 | 2025-10-11 | ![Star](https://img.shields.io/github/stars/Robert-gyj/Ctrl-World?style=social&label=Star) [GitHub](https://github.com/Robert-gyj/Ctrl-World) |  |
| [**World4RL: Diffusion World Models for Policy Refinement with Reinforcement Learning for Robotic Manipulation**](https://arxiv.org/abs/2509.19080) | arXiv | 2025-09-23 | [Project](https://world4rl.github.io/) |  |
| [**Physical Autoregressive Model for Robotic Manipulation without Action Pretraining**](https://arxiv.org/abs/2508.09822) | arXiv | 2025-08-13 | [Project](https://songzijian1999.github.io/PAR_ProjectPage/) |  |
| [**A Smooth Sea Never Made a Skilled SAILOR: Robust Imitation via Learning to Search**](https://arxiv.org/abs/2506.05294) | NeurIPS 2025 | 2025-06-05 | ![Star](https://img.shields.io/github/stars/arnavkj1995/SAILOR?style=social&label=Star) [GitHub](https://github.com/arnavkj1995/SAILOR) |  |
| [**Coupled Distributional Random Expert Distillation for World Model Online Imitation Learning**](https://arxiv.org/abs/2505.02228) | NeurIPSW 2025 | 2025-05-04 | - | |
| [**DiWA: Diffusion Policy Adaptation with World Models**](https://www.arxiv.org/abs/2508.03645) | CoRL 2025 | 2025-08-05 | ![Star](https://img.shields.io/github/stars/acl21/diwa?style=social&label=Star) [GitHub](https://github.com/acl21/diwa) | |
| [DEMO3: **Multi-Stage Manipulation with Demonstration-Augmented Reward, Policy, and World Model Learning**](https://arxiv.org/abs/2503.01837) | ICML 2025 | 2025-03-03 | ![Star](https://img.shields.io/github/stars/adrialopezescoriza/demo3?style=social&label=Star) [GitHub](https://github.com/adrialopezescoriza/demo3) | |
| [**WoMAP: World Models For Embodied Open-Vocabulary Object Localization**](https://arxiv.org/abs/2506.01600) | CoRL 2025 | 2025-06-02 | [Project](https://robot-womap.github.io/) | |
| [**Generalist World Model Pre-Training for Efficient Reinforcement Learning**](https://arxiv.org/abs/2502.19544) | ICLRW 2025 | 2025-02-26 | - | |
| [WM3C: **Modeling Unseen Environments with Language-guided Composable Causal Components in Reinforcement Learning**](https://arxiv.org/abs/2505.08361) | ICLR 2025 | 2025-05-13 | [Project](https://www.charonwangg.com/project/wm3c/) | |
| [ReViWo: **Learning View-invariant World Models for Visual Robotic Manipulation**](https://openreview.net/forum?id=vJwjWyt4Ed) | ICLR 2025 | 2025-01-23 | ![Star](https://img.shields.io/github/stars/lafmdp/ReViWo?style=social&label=Star) [GitHub](https://github.com/lafmdp/ReViWo) | |
| [**LUMOS: Language-Conditioned Imitation Learning with World Models**](https://arxiv.org/abs/2503.10370) | ICRA 2025 | 2025-03-13 | [Project](http://lumos.cs.uni-freiburg.de/) | |
| [**VLMPC: Vision-Language Model Predictive Control for Robotic Manipulation**](https://arxiv.org/abs/2407.09829) | RSS 2024 | 2024-07-13 | ![Star](https://img.shields.io/github/stars/PPjmchen/VLMPC?style=social&label=Star) [GitHub](https://github.com/PPjmchen/VLMPC) | |
| [**MOTO: Offline Pre-training to Online Fine-tuning for Model-based Robot Learning**](https://arxiv.org/abs/2401.03306) | CoRL 2023 | 2024-01-06 | [Project](https://sites.google.com/view/mo2o) | |
| [FOWM: **Finetuning Offline World Models in the Real World**](https://arxiv.org/abs/2310.16029) | CoRL 2023 | 2023-10-24 | ![Star](https://img.shields.io/github/stars/fyhMer/fowm?style=social&label=Star) [GitHub](https://github.com/fyhMer/fowm) | |
| [MV-MWM: **Multi-View Masked World Models for Visual Robotic Manipulation**](https://arxiv.org/abs/2302.02408) | ICML 2023 | 2023-02-05 | ![Star](https://img.shields.io/github/stars/younggyoseo/MV-MWM?style=social&label=Star) [GitHub](https://github.com/younggyoseo/MV-MWM) | |
| [**Surfer: Progressive Reasoning with World Models for Robotic Manipulation**](https://arxiv.org/abs/2306.11335) | TNNLS 2025 | 2023-06-20 | ![Star](https://img.shields.io/github/stars/Necolizer/RM-PRT?style=social&label=Star) [GitHub](https://github.com/Necolizer/RM-PRT) | |
| _Systemization and Deployment_ |
| [**Genie Envisioner: A Unified World Foundation Platform for Robotic Manipulation**](https://arxiv.org/abs/2508.05635) | ICLR 2026 | 2025-08-07 | ![Star](https://img.shields.io/github/stars/AgibotTech/Genie-Envisioner?style=social&label=Star) [GitHub](https://github.com/AgibotTech/Genie-Envisioner) | |
| [**Cosmos World Foundation Model Platform for Physical AI**](https://arxiv.org/abs/2501.03575) | arXiv | 2025-01-07 | ![Star](https://img.shields.io/github/stars/NVIDIA/Cosmos?style=social&label=Star) [GitHub](https://github.com/NVIDIA/Cosmos) | |
| [Sirius-Fleet: **Multi-Task Interactive Robot Fleet Learning with Visual World Models**](https://arxiv.org/abs/2410.22689) | CoRL 2024 | 2024-10-30 | [Project](https://ut-austin-rpl.github.io/sirius-fleet/) | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Visual Prediction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Image/Video Prediction_ |
| [**GHOST: Hierarchical Sub-Goal Policies for Generalizing Robot Manipulation**](https://arxiv.org/abs/2606.10025) | RSS 2026 | 2026-06-08 | ![Star](https://img.shields.io/github/stars/r-pad/ghost?style=social&label=Star) [GitHub](https://github.com/r-pad/ghost) |  |
| [**WristWorld: Generating Wrist-Views via 4D World Models for Robotic Manipulation**](https://arxiv.org/abs/2510.07313) | arXiv | 2025-10-08 | ![Star](https://img.shields.io/github/stars/XuWuLingYu/WristWorld?style=social&label=Star) [GitHub](https://github.com/XuWuLingYu/WristWorld) |  |
| [**WoW: Towards a World omniscient World model Through Embodied Interaction**](https://arxiv.org/abs/2509.22642) | arXiv | 2025-09-26 | ![Star](https://img.shields.io/github/stars/wow-world-model/wow-world-model?style=social&label=Star) [GitHub](https://github.com/wow-world-model/wow-world-model) |  |
| [**MoWM: Mixture-of-World-Models for Embodied Planning via Latent-to-Pixel Feature Modulation**](https://arxiv.org/abs/2509.21797) | arXiv | 2025-09-26 | ![Star](https://img.shields.io/github/stars/tsinghua-fib-lab/MoWM?style=social&label=Star) [GitHub](https://github.com/tsinghua-fib-lab/MoWM) |  |
| [**LongScape: Advancing Long-Horizon Embodied World Models with Context-Aware MoE**](https://arxiv.org/abs/2509.21790) | arXiv | 2025-09-26 | ![Star](https://img.shields.io/github/stars/tsinghua-fib-lab/Longscape?style=social&label=Star) [GitHub](https://github.com/tsinghua-fib-lab/Longscape) |  |
| [**KeyWorld: Key Frame Reasoning Enables Effective and Efficient World Models**](https://arxiv.org/abs/2509.21027) | arXiv | 2025-09-25 | - |  |
| [**Imagination at Inference: Synthesizing In-Hand Views for Robust Visuomotor Policy Inference**](https://arxiv.org/abs/2509.15717) | arXiv | 2025-09-19 | - |  |
| [**Generative Visual Foresight Meets Task-Agnostic Pose Estimation in Robotic Table-Top Manipulation**](https://arxiv.org/abs/2509.00361) | CoRL 2025 | 2025-08-30 | [Project](https://clearlab-sustech.github.io/gvf-tape/) |  |
| [**Learning Primitive Embodied World Models: Towards Scalable Robotic Learning**](https://arxiv.org/abs/2508.20840) | arXiv | 2025-08-28 | ![Star](https://img.shields.io/github/stars/qiaosun22/PrimitiveWorld?style=social&label=Star) [GitHub](https://github.com/qiaosun22/PrimitiveWorld) |  |
| [**Video Generators are Robot Policies**](https://arxiv.org/abs/2508.00795) | arXiv | 2025-08-01 | ![Star](https://img.shields.io/github/stars/cvlab-columbia/videopolicy?style=social&label=Star) [GitHub](https://github.com/cvlab-columbia/videopolicy) |  |
| [**ERMV: Editing 4D Robotic Multi-view images to enhance embodied agents**](https://arxiv.org/abs/2507.17462) | arXiv | 2025-07-23 | ![Star](https://img.shields.io/github/stars/IRMVLab/ERMV?style=social&label=Star) [GitHub](https://github.com/IRMVLab/ERMV) |  |
| [**Vidar: Generalist Bimanual Manipulation via Foundation Video Diffusion Models**](https://arxiv.org/abs/2507.12898) | arXiv | 2025-07-17 | - |  |
| [**Goal-VLA: Image-Generative VLMs as Object-Centric World Models Empowering Zero-shot Robot Manipulation**](https://arxiv.org/abs/2506.23919) | ICRA 2026 | 2025-06-30 | [Project](https://nus-lins-lab.github.io/goalvlaweb/) | |
| [**RoboEnvision: A Long-Horizon Video Generation Model for Multi-Task Robot Manipulation**](https://arxiv.org/abs/2506.22007) | arXiv | 2025-06-27 | [Project](https://rwor.github.io/) |  |
| [SAIL: **Self-Adapting Improvement Loops for Robotic Learning**](https://arxiv.org/abs/2506.06658) | ICLR 2026 | 2025-06-07 | [Project](https://diffusion-supervision.github.io/sail/) |  |
| [**ManipDreamer: Boosting Robotic Manipulation World Model with Action Tree and Visual Guidance**](https://arxiv.org/abs/2504.16464) | ICASSP 2026 | 2025-04-23 | - | |
| [**RwoR: Generating Robot Demonstrations from Human Hand Collection for Policy Learning without Robot**](https://arxiv.org/abs/2507.03930) | IROS 2025 | 2025-07-05 | - |  |
| [**EnerVerse: Envisioning Embodied Future Space for Robotics Manipulation**](https://arxiv.org/abs/2501.01895) | NeurIPS 2025 | 2025-01-03 | [Project](https://sites.google.com/view/enerverse) | |
| [**Gen2Act: Human Video Generation in Novel Scenarios enables Generalizable Robot Manipulation**](https://arxiv.org/abs/2409.16283) | CoRL 2025 | 2024-09-24 | [Project](https://homangab.github.io/gen2act/) |  |
| [**GEVRM: Goal-Expressive Video Generation Model For Robust Visual Manipulation**](https://arxiv.org/abs/2502.09268) | ICLR 2025 | 2025-02-13 | - |  |
| [Seer: **Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation**](https://arxiv.org/abs/2412.15109) | ICLR 2025 | 2024-12-19 | ![Star](https://img.shields.io/github/stars/OpenRobotLab/Seer?style=social&label=Star) [GitHub](https://github.com/OpenRobotLab/Seer/) |  |
| [VPP: **Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations**](https://arxiv.org/abs/2412.14803) | ICML 2025 | 2024-12-19 | [Project](https://video-prediction-policy.github.io/) |  |
| [**GHIL-Glue: Hierarchical Control with Filtered Subgoal Images**](https://arxiv.org/abs/2410.20018) | CoRLW 2024 | 2024-10-26 | [Project](https://ghil-glue.github.io/) |  |
| [**VideoAgent: Self-Improving Video Generation**](https://arxiv.org/abs/2410.10076) | NeurIPSW 2025 | 2024-10-14 | ![Star](https://img.shields.io/github/stars/video-as-agent/videoagent?style=social&label=Star) [GitHub](https://github.com/video-as-agent/videoagent) |  |
| [**GR-2: A Generative Video-Language-Action Model with Web-Scale Knowledge for Robot Manipulation**](https://arxiv.org/abs/2410.06158) | arXiv | 2024-10-08 | [Project](https://gr2-manipulation.github.io/) |  |
| [**GR-MG: Leveraging Partially Annotated Data via Multi-Modal Goal Conditioned Policy**](https://arxiv.org/abs/2408.14368) | RA-L 2025 | 2024-08-26 | ![Star](https://img.shields.io/github/stars/bytedance/GR-MG?style=social&label=Star) [GitHub](https://github.com/bytedance/GR-MG) | |
| [**VILP: Imitation Learning with Latent Video Planning**](https://arxiv.org/abs/2502.01784) | RA-L 2025 | 2025-02-03 | ![Star](https://img.shields.io/github/stars/ZhengtongXu/VILP?style=social&label=Star) [GitHub](https://github.com/ZhengtongXu/VILP) |  |
| [**FoAM: Foresight-Augmented Multi-Task Imitation Policy for Robotic Manipulation**](https://arxiv.org/abs/2409.19528) | AAAI 2026 | 2024-09-29 | ![Star](https://img.shields.io/github/stars/LitaoLiu01/FoAM-main?style=social&label=Star) [GitHub](https://github.com/LitaoLiu01/FoAM-main) |  |
 | [**VidMan: Exploiting Implicit Dynamics from Video Diffusion Model for Effective Robot Manipulation**](https://arxiv.org/abs/2411.09153) | NeurIPS 2024 | 2024-11-14 | - |  |
| [CLOVER: **Closed-Loop Visuomotor Control with Generative Expectation for Robotic Manipulation**](https://arxiv.org/abs/2409.09016) | NeurIPS 2024 | 2024-09-13 | ![Star](https://img.shields.io/github/stars/OpenDriveLab/CLOVER?style=social&label=Star) [GitHub](https://github.com/OpenDriveLab/CLOVER) | |
| [R&D: **Render and Diffuse: Aligning Image and Action Spaces for Diffusion-based Behaviour Cloning**](https://arxiv.org/abs/2405.18196) | RSS 2024 | 2024-05-28 | ![Star](https://img.shields.io/github/stars/vv19/rendiff?style=social&label=Star) [GitHub](https://github.com/vv19/rendiff) | |
| [GR-1: **Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation**](https://arxiv.org/abs/2312.13139) | ICLR 2024 | 2023-12-20 | ![Star](https://img.shields.io/github/stars/bytedance/GR-1?style=social&label=Star) [GitHub](https://github.com/bytedance/GR-1) |  |
| [SuSIE: **Zero-Shot Robotic Manipulation with Pretrained Image-Editing Diffusion Models**](https://arxiv.org/abs/2310.10639) | ICLR 2024 | 2023-10-16 | ![Star](https://img.shields.io/github/stars/kvablack/susie?style=social&label=Star) [GitHub](https://github.com/kvablack/susie) |  |
| [VLP: **Video Language Planning**](https://arxiv.org/abs/2310.10625) | ICLR 2024 | 2023-10-16 | ![Star](https://img.shields.io/github/stars/video-language-planning/vlp_code?style=social&label=Star) [GitHub](https://github.com/video-language-planning/vlp_code) | |
| [HOPMan: **Towards Generalizable Zero-Shot Manipulation via Translating Human Interaction Plans**](https://arxiv.org/abs/2312.00775) | ICRA 2024 | 2023-12-01 | [Project](https://homangab.github.io/hopman/) |  |
| [**Future-guided Offline Imitation Learning for Long Action Sequences via Video Interpolation and Future-trajectory Prediction**](https://www.sciencedirect.com/science/article/abs/pii/S0925231223004484) | Neucom 2023 | 2023-08-28 | - |  |
| [**Plan Diffuser: Grounding LLM Planners with Diffusion Models for Robotic Manipulation**](https://openreview.net/forum?id=2a3sgm5YeX) | CoRLW 2023 | 2023-11-03 | - |  |
| [**Third-Person Visual Imitation Learning via Decoupled Hierarchical Controller**](https://arxiv.org/abs/1911.09676) | NeurIPS 2019 | 2019-11-21 | ![Star](https://img.shields.io/github/stars/pathak22/hierarchical-imitation?style=social&label=Star) [GitHub](https://github.com/pathak22/hierarchical-imitation) |  |
| _Point Cloud Prediction_ |
| [**Generalist Robot Manipulation beyond Action Labeled Data**](https://arxiv.org/abs/2509.19958) | CoRL 2025 | 2025-09-24 | ![Star](https://img.shields.io/github/stars/insait-institute/motovla?style=social&label=Star) [GitHub](https://github.com/insait-institute/motovla) |  |
| [**4D Visual Pre-training for Robot Learning**](https://arxiv.org/abs/2508.17230) | ICCV 2025 | 2025-08-24 | [Project](https://4d-visual-pretraining.github.io/) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Contrastive Learning
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**CLASS: Contrastive Learning via Action Sequence Supervision for Robot Manipulation**](https://www.arxiv.org/abs/2508.01600) | CoRL 2025 | 2025-08-03 | ![Star](https://img.shields.io/github/stars/sean1295/CLASS?style=social&label=Star) [GitHub](https://github.com/sean1295/CLASS) |  |
| [Σ-agent: **Contrastive Imitation Learning for Language-guided Multi-Task Robotic Manipulation**](https://arxiv.org/abs/2406.09738) | CoRL 2024 | 2024-06-14 | [Project](https://teleema.github.io/projects/Sigma_Agent/) | IL, RepL, Policy Head, Alignment |
| [**Vid2Robot: End-to-end Video-conditioned Policy Learning with Cross-Attention Transformers**](https://arxiv.org/abs/2403.12943) | RSS 2024 | 2024-03-19 | [Project](https://vid2robot.github.io/) | IL, RepL, LfD, E-D, Poliy Head, Language Goal, Alignment |
| [**R3M: A Universal Visual Representation for Robot Manipulation**](https://arxiv.org/abs/2203.12601) | CoRL 2022 | 2022-03-23 | ![Star](https://img.shields.io/github/stars/facebookresearch/r3m?style=social&label=Star) [GitHub](https://github.com/facebookresearch/r3m) | IL, RepL, LfD, Alignment, Language Goal, Poliy Head |
| [HULC: **What Matters in Language Conditioned Robotic Imitation Learning over Unstructured Data**](https://arxiv.org/abs/2204.06252) | RA-L 2022 | 2022-04-13 | ![Star](https://img.shields.io/github/stars/lukashermann/hulc?style=social&label=Star) [GitHub](https://github.com/lukashermann/hulc) | IL, RepL, Alignment, Language Goal, Poliy Head |
| [**BC-Z: Zero-Shot Task Generalization with Robotic Imitation Learning**](https://arxiv.org/abs/2202.02005) | CoRL 2021 | 2022-02-04 | ![Star](https://img.shields.io/github/stars/google-research/tensor2robot?style=social&label=Star) [GitHub](https://github.com/google-research/tensor2robot/tree/master/research/bcz) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Reconstruction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _2D_ |
| [**TransMASK: Masked State Representation through Learned Transformation**](https://arxiv.org/abs/2603.05670) | arXiv | 2026-03-05 | ![Star](https://img.shields.io/github/stars/VT-Collab/TransMASK?style=social&label=Star) [GitHub](https://github.com/VT-Collab/TransMASK) |  |
| [**Hyperbolic Multiview Pretraining for Robotic Manipulation**](https://arxiv.org/abs/2603.04848) | arXiv | 2026-03-05 | - |  |
| [STP: **Spatiotemporal Predictive Pre-training for Robotic Motor Control**](https://arxiv.org/abs/2403.05304) | arXiv | 2024-03-08 | - |  |
| [**MUTEX: Learning Unified Policies from Multimodal Task Specifications**](https://arxiv.org/abs/2309.14320) | CoRL 2023 | 2023-09-25 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/mutex?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/mutex) |  |
| [**Robot Learning with Sensorimotor Pre-training**](https://arxiv.org/abs/2306.10007) | CoRL 2023 | 2023-06-16 | [Project](https://robotic-pretrained-transformer.github.io/) | |
| [Voltron: **Language-Driven Representation Learning for Robotics**](https://arxiv.org/abs/2302.12766) | RSS 2023 | 2023-02-24 | ![Star](https://img.shields.io/github/stars/siddk/voltron-robotics?style=social&label=Star) [GitHub](https://github.com/siddk/voltron-robotics) |  |
| [MVP: **Real-World Robot Learning with Masked Visual Pre-training**](https://arxiv.org/abs/2210.03109) | CoRL 2022 | 2022-10-06 | ![Star](https://img.shields.io/github/stars/ir413/mvp?style=social&label=Star) [GitHub](https://github.com/ir413/mvp) |  |
| _3D_ |
| [**Learning Structural Latent Points for Efficient Visual Representations in Robotic Manipulation**](https://arxiv.org/abs/2605.21258) | ICRA 2026 | 2026-05-20 | - |  |
| [**3D-DLP: Self-Supervised 3D Object-Centric Scene Representation Learning**](https://arxiv.org/abs/2606.19451) | ICML 2026 | 2026-06-17 | ![Star](https://img.shields.io/github/stars/Eubooks3003/3d-dlp?style=social&label=Star) [GitHub](https://github.com/Eubooks3003/3d-dlp) |  |
| [**mindmap: Spatial Memory in Deep Feature Maps for 3D Action Policies**](https://arxiv.org/abs/2509.20297) | CoRLW 2025 | 2025-09-24 | ![Star](https://img.shields.io/github/stars/nvidia-isaac/nvblox?style=social&label=Star) [GitHub](https://github.com/nvidia-isaac/nvblox) |  |
| [**Sim-to-Real Dynamic Object Manipulation on Conveyor Systems via Optimization Path Shaping**](https://arxiv.org/abs/2508.14042) | arXiv | 2025-08-19 | - |  |
| [**CL3R: 3D Reconstruction and Contrastive Learning for Enhanced Robotic Manipulation Representations**](https://arxiv.org/abs/2507.08262) | arXiv | 2025-07-11 | - |  |
| [**EquAct: An SE(3)-Equivariant Multi-Task Transformer for Open-Loop Robotic Manipulation**](https://arxiv.org/abs/2505.21351) | ICLR 2026 | 2025-05-27 | - |  |
| [**Lift3D Foundation Policy: Lifting 2D Large-Scale Pretrained Models for Robust 3D Robotic Manipulation**](https://arxiv.org/abs/2411.18623) | CVPR 2025 | 2024-11-27 | ![Star](https://img.shields.io/github/stars/PKU-HMI-Lab/LIFT3D?style=social&label=Star) [GitHub](https://github.com/PKU-HMI-Lab/LIFT3D) |  |
| [**3D-MVP: 3D Multiview Pretraining for Robotic Manipulation**](https://arxiv.org/abs/2406.18158) | CVPR 2025 | 2024-06-26 | [Project](https://jasonqsy.github.io/3DMVP/) |  |
| [**SPA: 3D Spatial-Awareness Enables Effective Embodied Representation**](https://arxiv.org/abs/2410.08208) | ICLR 2025 | 2024-10-10 | ![Star](https://img.shields.io/github/stars/HaoyiZhu/SPA?style=social&label=Star) [GitHub](https://github.com/HaoyiZhu/SPA) | |
| [**ManiGaussian: Dynamic Gaussian Splatting for Multi-task Robotic Manipulation**](https://arxiv.org/abs/2403.08321) | ECCV 2024 | 2024-03-13 | ![Star](https://img.shields.io/github/stars/GuanxingLu/ManiGaussian?style=social&label=Star) [GitHub](https://github.com/GuanxingLu/ManiGaussian) |  |
| [SGRv2: **Leveraging Locality to Boost Sample Efficiency in Robotic Manipulation**](https://arxiv.org/abs/2406.10615) | CoRL 2024 | 2024-06-15 | ![Star](https://img.shields.io/github/stars/TongZhangTHU/sgr?style=social&label=Star) [GitHub](https://github.com/TongZhangTHU/sgr) |  |
| [**RVT-2: Learning Precise Manipulation from Few Demonstrations**](https://arxiv.org/abs/2406.08545) | RSS 2024 | 2024-01-12 | ![Star](https://img.shields.io/github/stars/nvlabs/rvt?style=social&label=Star) [GitHub](https://github.com/nvlabs/rvt) |  |
| [**GNFactor: Multi-Task Real Robot Learning with Generalizable Neural Feature Fields**](https://arxiv.org/abs/2308.16891) | CoRL 2023 | 2023-08-31 | ![Star](https://img.shields.io/github/stars/YanjieZe/GNFactor?style=social&label=Star) [GitHub](https://github.com/YanjieZe/GNFactor) | NeRF, IL, Language Goal, Reconstruction |
| [3D4RL: **Visual Reinforcement Learning with Self-Supervised 3D Representations**](https://arxiv.org/abs/2210.07241) | RA-L 2023 | 2022-10-13 | ![Star](https://img.shields.io/github/stars/YanjieZe/rl3d?style=social&label=Star) [GitHub](https://github.com/YanjieZe/rl3d) | RL, RepL, Reconstruction, Image Goal |
| [**PolarNet: 3D Point Clouds for Language-Guided Robotic Manipulation**](https://arxiv.org/abs/2309.15596) | CoRL 2023 | 2023-09-27 | ![Star](https://img.shields.io/github/stars/vlc-robot/polarnet?style=social&label=Star) [GitHub](https://github.com/vlc-robot/polarnet) |  |
| [**M2T2: Multi-Task Masked Transformer for Object-centric Pick and Place**](https://arxiv.org/abs/2311.00926) | CoRL 2023 | 2023-11-02 | ![Star](https://img.shields.io/github/stars/NVlabs/M2T2?style=social&label=Star) [GitHub](https://github.com/NVlabs/M2T2) |  |
| [SPARTN: **NeRF in the Palm of Your Hand: Corrective Augmentation for Robotics via Novel-View Synthesis**](https://arxiv.org/abs/2301.08556) | CVPR 2023 | 2023-01-18 | [Project](https://bland.website/spartn/) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Text-Grounded Goal Extraction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning**](https://arxiv.org/abs/2409.14674) | ICRA 2025 | 2024-09-23 | ![Star](https://img.shields.io/github/stars/sled-group/RACER?style=social&label=Star) [GitHub](https://github.com/sled-group/RACER) |  |
| [COTPC: **Chain-of-Thought Predictive Control**](https://arxiv.org/abs/2304.00776) | ICML 2024 | 2023-04-03 | ![Star](https://img.shields.io/github/stars/SeanJia/CoTPC?style=social&label=Star) [GitHub](https://github.com/SeanJia/CoTPC) |  |
| [OCI: **Object-Centric Instruction Augmentation for Robotic Manipulation**](https://arxiv.org/abs/2401.02814) | ICRA 2024 | 2024-01-05 | [Project](https://oci-robotics.github.io/) |  |
| [**EmbodiedGPT: Vision-Language Pre-Training via Embodied Chain of Thought**](https://arxiv.org/abs/2305.15021) | NeurIPS 2023 | 2023-05-24 | ![Star](https://img.shields.io/github/stars/EmbodiedGPT/EmbodiedGPT_Pytorch?style=social&label=Star) [GitHub](https://github.com/EmbodiedGPT/EmbodiedGPT_Pytorch) |  |
| [**Affordance-based Imitation Learning in Robots**](https://ieeexplore.ieee.org/document/4399517) | IROS 2007 | 2007-12-10 | - | Object-level |

### Vision-Grounded Goal Extraction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Detection_ |
| [**VIOLA: Imitation Learning for Vision-Based Manipulation with Object Proposal Priors**](https://arxiv.org/abs/2210.11339) | CoRL 2022 | 2020-10-22 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/VIOLA?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/VIOLA) | Detection |
| _Segmentation_ |
| [**VCA: Vision-Click-Action Framework for Precise Manipulation of Segmented Objects in Target Ambiguous Environments**](https://arxiv.org/abs/2602.23583) | arXiv | 2026-02-27 | ![Star](https://img.shields.io/github/stars/robrosinc/VCA?style=social&label=Star) [GitHub](https://github.com/robrosinc/VCA/tree/blocksort) |  |
| [**Gondola: Grounded Vision Language Planning for Generalizable Robotic Manipulation**](https://arxiv.org/abs/2506.11261) | IROS 2026 | 2025-06-12 | [Project](https://cshizhe.github.io/projects/robot_gondola.html) | Segmentation |
| [**Disentangled Object-Centric Image Representation for Robotic Manipulation**](https://arxiv.org/abs/2503.11565) | IROS 2025 | 2025-03-14 | - |  |
| [**Imit Diff: Semantics Guided Diffusion Transformer with Dual Resolution Fusion for Imitation Learning**](https://arxiv.org/abs/2502.09649) | RA-L 2025 | 2025-02-11 | - | Segmentation |
| [**SAM-E: Leveraging Visual Foundation Model with Sequence Imitation for Embodied Manipulation**](https://arxiv.org/abs/2405.19586) | ICML 2024 | 2024-05-30 | ![Star](https://img.shields.io/github/stars/pipixiaqishi1/SAM-E?style=social&label=Star) [GitHub](https://github.com/pipixiaqishi1/SAM-E) |  |
| [GROOT: **Learning Generalizable Manipulation Policies with Object-Centric 3D Representations**](https://arxiv.org/abs/2310.14386) | CoRL 2023 | 2023-10-22 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/GROOT?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/GROOT) |  |
| _Gaze_ |
| [**EyeRobot 2.0: Active Gaze for Precise Manipulation without Wrist Cameras**](https://arxiv.org/abs/2610.03710) | arXiv | 2026-10-02 | ![Star](https://img.shields.io/github/stars/kerrj/eyerobot2?style=social&label=Star) [GitHub](https://github.com/kerrj/eyerobot2) |  |
| [**Gaze2Act: Gaze-Conditioned Vision-Language-Action Policies for Interactive Robot Manipulation**](https://arxiv.org/abs/2605.30282) | arXiv | 2026-05-28 | ![Star](https://img.shields.io/github/stars/zuo-kuangji/Gaze2Act?style=social&label=Star) [GitHub](https://github.com/zuo-kuangji/Gaze2Act) |  |
| [**Look, Focus, Act: Efficient and Robust Robot Learning via Human Gaze and Foveated Vision Transformers**](https://arxiv.org/abs/2507.15833) | arXiv | 2025-07-21 | ![Star](https://img.shields.io/github/stars/ian-chuang/gaze-av-aloha?style=social&label=Star) [GitHub](https://github.com/ian-chuang/gaze-av-aloha) |  |
| [**Where Do We Look When We Teach? Analyzing Human Gaze Behavior Across Demonstration Devices in Robot Imitation Learning**](https://arxiv.org/abs/2506.05808) | CoRLW 2025 | 2025-06-06 | - | Gaze |
| [**Enhancing Reusability of Learned Skills for Robot Manipulation via Gaze and Bottleneck**](https://arxiv.org/abs/2502.18121) | RA-L 2025 | 2025-02-25 | ![Star](https://img.shields.io/github/stars/crumbyRobotics/gazebot?style=social&label=Star) [GitHub](https://github.com/crumbyRobotics/gazebot) | Gaze |
| [**Gaze-Guided Task Decomposition for Imitation Learning in Robotic Manipulation**](https://arxiv.org/abs/2501.15071) | IROS 2025 | 2025-01-25 | ![Star](https://img.shields.io/github/stars/crumbyRobotics/GazeTaskDecomp?style=social&label=Star) [GitHub](https://github.com/crumbyRobotics/GazeTaskDecomp) | Gaze |
| [**Intent at a Glance: Gaze-Guided Robotic Manipulation via Foundation Models**](https://arxiv.org/abs/2601.05336) | RSSW 2025 | 2026-01-08 | [Project](https://gamma0.vercel.app/) |  |
| [**VIP: Vision Instructed Transformer for Robotic Manipulation**](https://arxiv.org/abs/2410.07169) | ICML 2025 | 2024-10-09 | ![Star](https://img.shields.io/github/stars/Lizhuoling/VIRT?style=social&label=Star) [GitHub](https://github.com/Lizhuoling/VIRT) |  |
| [**Using Human Gaze in Few-shot Imitation Learning for Robot Manipulation**](https://ieeexplore.ieee.org/document/9981706) | IROS 2022 | 2022-12-26 | - | Gaze |
| [**Memory-based Gaze Prediction in Deep Imitation Learning for Robot Manipulation**](https://arxiv.org/abs/2202.04877) | ICRA 2022 | 2022-02-10 | - | Gaze |
| [**Generalization Through Hand-Eye Coordination: An Action Space for Learning Spatially-Invariant Visuomotor Control**](https://arxiv.org/abs/2103.00375) | IROS 2021 | 2021-02-28 | [Project](https://sites.google.com/stanford.edu/han) | Gaze |
| [**Gaze-Based Dual Resolution Deep Imitation Learning for High-Precision Dexterous Robot Manipulation**](https://arxiv.org/abs/2102.01295) | RA-L 2021 | 2021-02-02 | - | Gaze |
| [**Using Human Gaze to Improve Robustness Against Irrelevant Objects in Robot Manipulation Tasks**](https://ieeexplore.ieee.org/document/9103290) | RA-L 2020 | 2020-05-28| - | Gaze |
| _Heatmap/Keypoint_|
| [**Action Map Policy: Learning 3D Closed-loop Manipulation via Pixel Classification**](https://arxiv.org/abs/2607.10706) | arXiv | 2026-07-12 | [Project](https://haojhuang.github.io/amp_page/) |  |
| [**On the Generalization Capabilities, Design Choices and Limitations of Keypoint Imitation Learning**](https://arxiv.org/abs/2605.26649) | arXiv | 2026-05-26 | [Project](https://kil-manipulation.github.io/) |  |
| [**Utilizing Inpainting for Keypoint Detection for Vision-Based Control of Robotic Manipulators**](https://arxiv.org/abs/2604.13309) | arXiv | 2026-04-14 | - |  |
| [**Referring-Aware Visuomotor Policy Learning for Closed-Loop Manipulation**](https://arxiv.org/abs/2604.05544) | arXiv | 2026-04-07 | [Project](https://gaavama.github.io/ReV/) |  |
| [**Contact-Anchored Policies: Contact Conditioning Creates Strong Robot Utility Models**](https://arxiv.org/abs/2602.09017) | arXiv | 2026-02-09 | ![Star](https://img.shields.io/github/stars/jeffacce/cap-policy?style=social&label=Star) [GitHub](https://github.com/jeffacce/cap-policy) |  |
| [**Generalizable Coarse-to-Fine Robot Manipulation via Language-Aligned 3D Keypoints**](https://arxiv.org/abs/2509.23575) | ICLR 2026 | 2025-09-28 | - |  |
| [**AFFORD2ACT: Affordance-Guided Automatic Keypoint Selection for Generalizable and Lightweight Robotic Manipulation**](https://arxiv.org/abs/2510.01433) | arXiv | 2025-10-01 | [Project](https://afford2act.github.io/) |  |
| [**Robotic Manipulation Framework Based on Semantic Keypoints for Packing Shoes of Different Sizes, Shapes, and Softness**](https://arxiv.org/abs/2509.06048) | RAS 2025 | 2025-06-26 | - |  |
| [**Knowledge-Driven Imitation Learning: Enabling Generalization Across Diverse Conditions**](https://arxiv.org/abs/2506.21057) | IROS 2025 | 2025-06-26 | ![Star](https://img.shields.io/github/stars/mioam/KnowledgeIL?style=social&label=Star) [GitHub](https://github.com/mioam/KnowledgeIL) |  |
| [**ATK: Automatic Task-driven Keypoint Selection for Robust Policy Learning**](https://arxiv.org/abs/2506.13867) | CoRL 2025 | 2025-06-16 | [Project](https://yunchuzhang.github.io/ATK/) |  |
| [**SKIL: Semantic Keypoint Imitation Learning for Generalizable Data-efficient Manipulation**](https://arxiv.org/abs/2501.14400) | RSS 2025 | 2025-01-24 | ![Star](https://img.shields.io/github/stars/SKIL-robotics/SKIL?style=social&label=Star) [GitHub](https://github.com/SKIL-robotics/SKIL) |  |
| [**HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation**](https://arxiv.org/abs/2502.05485) | ICLR 2025 | 2025-02-08 | [Project](https://hamster-robot.github.io/) |  |
| [KAT: **Keypoint Abstraction using Large Models for Object-Relative Imitation Learning**](https://arxiv.org/abs/2410.23254) | ICRA 2025 | 2024-10-30 | ![Star](https://img.shields.io/github/stars/FANG-Xiaolin/KALM?style=social&label=Star) [GitHub](https://github.com/FANG-Xiaolin/KALM) |  |
| [**UAD: Unsupervised Affordance Distillation for Generalization in Robotic Manipulation**](https://arxiv.org/abs/2506.09284) | ICRA 2025 | 2025-06-10 | ![Star](https://img.shields.io/github/stars/TangYihe/unsup-affordance?style=social&label=Star) [GitHub](https://github.com/TangYihe/unsup-affordance) | |
| [ActAIM2: **Discovering Robotic Interaction Modes with Discrete Representation Learning**](https://arxiv.org/abs/2410.20258) | CoRL 2024 | 2024-10-26 | [Project](https://actaim2.github.io/) |  |
| [**Keypoint Action Tokens Enable In-Context Imitation Learning in Robotics**](https://arxiv.org/abs/2403.19578) | RSS 2024 | 2024-03-28 | [Colab](https://colab.research.google.com/drive/1ZxZDahvLBE2EGo8_98Lk0Zr8IvUIDjMc?usp=sharing) |  |
| [**Bi-KVIL: Keypoints-based Visual Imitation Learning of Bimanual Manipulation Tasks**](https://arxiv.org/abs/2403.03270) | ICRA 2024 | 2024-03-05 | ![Star](https://img.shields.io/github/stars/wyngjf/bi-kvil-pub?style=social&label=Star) [GitHub](https://github.com/wyngjf/bi-kvil-pub) |  |
| [**KITE: Keypoint-Conditioned Policies for Semantic Manipulation**](https://arxiv.org/abs/2306.16605) | CoRL 2023 | 2023-06-29 | ![Star](https://img.shields.io/github/stars/priyasundaresan/kite_semantic_grasping?style=social&label=Star) [GitHub](https://github.com/priyasundaresan/kite_semantic_grasping) |  |
| [**RVT: Robotic View Transformer for 3D Object Manipulation**](https://arxiv.org/abs/2306.14896) | CoRL 2023 | 2023-06-26 | ![Star](https://img.shields.io/github/stars/nvlabs/rvt?style=social&label=Star) [GitHub](https://github.com/nvlabs/rvt) |  |
| [**SLAP: Spatial-Language Attention Policies**](https://arxiv.org/abs/2304.11235) | CoRL 2023 | 2023-04-21 | ![Star](https://img.shields.io/github/stars/facebookresearch/home-robot?style=social&label=Star)  [GitHub](https://github.com/facebookresearch/home-robot/tree/main/projects/slap_manipulation) |  |
| [HULC++: **Grounding Language with Visual Affordances over Unstructured Data**](https://arxiv.org/abs/2210.01911) | ICRA 2023 | 2022-10-04 | ![Star](https://img.shields.io/github/stars/mees/hulc2?style=social&label=Star) [GitHub](https://github.com/mees/hulc2) |  |
| [**End-to-End Affordance Learning for Robotic Manipulation**](https://arxiv.org/abs/2209.12941) | ICRA 2023 | 2022-09-26 | ![Star](https://img.shields.io/github/stars/hyperplane-lab/RLAfford?style=social&label=Star) [GitHub](https://github.com/hyperplane-lab/RLAfford) |  |
| [**K-VIL: Keypoints-based Visual Imitation Learning**](https://arxiv.org/abs/2209.03277) | T-RO 2023 | 2022-09-07 | ![Star](https://img.shields.io/gitlab/stars/paper-code/kvil_public?style=social&label=Star) [Gitlab](https://gitlab.com/paper-code/kvil_public) |  |
| [VAPO: **Affordance Learning from Play for Sample-Efficient Policy Learning**](https://arxiv.org/abs/2203.00352) | ICRA 2022 | 2022-03-01 | [Project](http://vapo.cs.uni-freiburg.de/) |  |
| [**Transporter Networks: Rearranging the Visual World for Robotic Manipulation**](https://arxiv.org/abs/2010.14406) | CoRL 2020 | 2020-10-27 | ![Star](https://img.shields.io/github/stars/google-research/ravens?style=social&label=Star) [GitHub](https://github.com/google-research/ravens) | |
| _Key-patch_ |
| [**GLUE: Global-Local Unified Encoding for Imitation Learning via Key-Patch Tracking**](https://arxiv.org/abs/2509.23220) | arXiv | 2025-09-27 | [Project](https://glue666.github.io/) | key-patch |
| [**CALAMARI: Contact-Aware and Language conditioned spatial Action MApping for contact-RIch Manipulation**](https://openreview.net/pdf?id=Nii0_rRJwN) | CoRL 2023 | 2023-08-30 | [Project](https://www.mmintlab.com/research/calamari/) | key-patch |
| _Keypose_|
| [**KOI: Accelerating Online Imitation Learning via Hybrid Key-state Guidance**](https://www.arxiv.org/abs/2408.02912) | CoRL 2024 | 2024-08-06 | ![Star](https://img.shields.io/github/stars/GeWu-Lab/Keystate_Online_Imitation?style=social&label=Star) [GitHub](https://github.com/GeWu-Lab/Keystate_Online_Imitation) | Key-state |
| [**BiKC: Keypose-Conditioned Consistency Policy for Bimanual Robotic Manipulation**](https://arxiv.org/abs/2406.10093) | WAFRW 2024 | 2024-06-14 | ![Star](https://img.shields.io/github/stars/ManUtdMoon/BiKC?style=social&label=Star) [GitHub](https://github.com/ManUtdMoon/BiKC) |  |
| _Waypoint_ |
| [**3DWay: Generalizing Robot Manipulation via 3D Consistent Waypoints**](https://arxiv.org/abs/2609.08224) | ECCV 2026 | 2026-09-08 | ![Star](https://img.shields.io/github/stars/ziqin-h/3DWay?style=social&label=Star) [GitHub](https://github.com/ziqin-h/3DWay) |  |
| [**PEEK: Guiding and Minimal Image Representations for Zero-Shot Generalization of Robot Manipulation Policies**](https://arxiv.org/abs/2509.18282) | arXiv | 2025-09-22 | ![Star](https://img.shields.io/github/stars/peek-robot/peek?style=social&label=Star) [GitHub](https://github.com/peek-robot/peek) |  |
| [**VIEW: Visual Imitation Learning with Waypoints**](https://arxiv.org/abs/2404.17906) | Auton. Robots 2025 | 2024-04-27 | ![Star](https://img.shields.io/github/stars/VT-Collab/view?style=social&label=Star) [GitHub](https://github.com/VT-Collab/view) |  |
| [SPHINX: **What's the Move? Hybrid Imitation Learning via Salient Points**](https://arxiv.org/abs/2412.05426) | ICLR 2025 | 2024-12-06 | ![Star](https://img.shields.io/github/stars/priyasundaresan/sphinx?style=social&label=Star) [GitHub](https://github.com/priyasundaresan/sphinx) |  |
| [AWE: **Waypoint-Based Imitation Learning for Robotic Manipulation**](https://arxiv.org/abs/2307.14326) | CoRL 2023 | 2023-07-26 | ![Star](https://img.shields.io/github/stars/lucys0/awe?style=social&label=Star) [GitHub](https://github.com/lucys0/awe) |  |
| _Visual Trace_ |
| [**SeeTraceAct: Visibility-Aware Latent Planning from Cross-Embodiment Demonstration Videos**](https://arxiv.org/abs/2606.02745) | CoRL 2026 | 2026-06-01 | ![Star](https://img.shields.io/github/stars/jaehyeon-son/SeeTraceAct?style=social&label=Star)  [GitHub](https://github.com/jaehyeon-son/SeeTraceAct) | Visual Trace |
| [**TraceGen: World Modeling in 3D Trace Space Enables Learning from Cross-Embodiment Videos**](https://arxiv.org/abs/2511.21690) | CVPR 2026 | 2025-11-26 | ![Star](https://img.shields.io/github/stars/jayLEE0301/TraceGen?style=social&label=Star)  [GitHub](https://github.com/jayLEE0301/TraceGen) | Visual Trace |
| [**L2D2: Robot Learning from 2D Drawings**](https://arxiv.org/abs/2505.12072) | Auton. Robots 2025 | 2025-05-17 | [Project](https://collab.me.vt.edu/L2D2/) | Visual Trace |
| [**AimBot: A Simple Auxiliary Visual Cue to Enhance Spatial Awareness of Visuomotor Policies**](https://arxiv.org/abs/2508.08113) | CoRL 2025 | 2025-08-11 | ![Star](https://img.shields.io/github/stars/aimbot-reticle/openpi0-aimbot?style=social&label=Star)  [GitHub](https://github.com/aimbot-reticle/openpi0-aimbot) | Visual Trace |
| [**Robotic Visual Instruction**](https://arxiv.org/abs/2505.00693) | CVPR 2025 | 2025-05-01 | ![Star](https://img.shields.io/github/stars/robotic-visual-instruction/RoVI-Book?style=social&label=Star) [GitHub](https://github.com/robotic-visual-instruction/RoVI-Book) | |
| _Visual Track_|
| [**TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks**](https://arxiv.org/abs/2608.24101) | arXiv | 2026-08-25 | - |  |
| [**3PoinTr: 3D Point Tracks for Robot Manipulation Pretraining from Casual Videos**](https://arxiv.org/abs/2603.08485) | arXiv | 2026-03-09 | ![Star](https://img.shields.io/github/stars/adamhung60/3-PoinTr?style=social&label=Star) [GitHub](https://github.com/adamhung60/3-PoinTr) |  |
| [**What Happens Next? Anticipating Future Motion by Generating Point Trajectories**](https://arxiv.org/abs/2509.21592) | ICLR 2026 | 2025-09-25 | - |  |
| [**Diffusion Trajectory-guided Policy for Long-horizon Robot Manipulation**](https://arxiv.org/abs/2502.10040) | RA-L 2025 | 2025-02-14 | - |  |
| [**Motion Tracks: A Unified Representation for Human-Robot Transfer in Few-Shot Imitation Learning**](https://arxiv.org/abs/2501.06994) | ICRA 2025 | 2025-01-13 | [Project](https://portal-cornell.github.io/motion_track_policy/) |  |
| [**P3-PO: Prescriptive Point Priors for Visuo-Spatial Generalization of Robot Policies**](https://arxiv.org/abs/2412.06784) | ICRA 2025 | 2024-12-09 | ![Star](https://img.shields.io/github/stars/mlevy2525/P3PO?style=social&label=Star) [GitHub](https://github.com/mlevy2525/P3PO) |  |
| [**Track2Act: Predicting Point Tracks from Internet Videos enables Generalizable Robot Manipulation**](https://arxiv.org/abs/2405.01527) | ECCV 2024 | 2024-05-02 | ![Star](https://img.shields.io/github/stars/homangab/Track-2-Act?style=social&label=Star) [GitHub](https://github.com/homangab/Track-2-Act) |  |
| [ATM: **Any-point Trajectory Modeling for Policy Learning**](https://arxiv.org/abs/2401.00025) | RSS 2024 | 2023-12-28 | ![Star](https://img.shields.io/github/stars/Large-Trajectory-Model/any-point-trajectory-modeling?style=social&label=Star) [GitHub](https://github.com/Large-Trajectory-Model/any-point-trajectory-modeling) |  |
| _Flow_|
| [**Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs**](https://arxiv.org/abs/2611.34914) | arXiv | 2026-11-25 | - |  |
| [**UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry**](https://arxiv.org/abs/2610.30991) | arXiv | 2026-10-22 | [Project](https://kksham111.github.io/UniFlowWAM_ProjectPage/) |  |
| [**Hydra-0: Action Flow for Generalist World Modeling and Control**](https://arxiv.org/abs/2608.18077) | arXiv | 2026-08-18 | [Project](https://nvidia-isaac.github.io/video_to_data/hydra-0/) |  |
| [**Flow as Flow: Modeling Robot Velocity Fields as Probability Velocity Fields for Flow-Based Object Manipulation**](https://arxiv.org/abs/2606.23090) | arXiv | 2026-06-22 | [Project](https://flow-as-flow-u0n5y.kinsta.page/) |  |
| [**Unified Motion-Action Modeling for Heterogeneous Robot Learning**](https://arxiv.org/abs/2606.16917) | arXiv | 2026-06-15 | [Project](https://uma-manipulation.github.io/) |  |
| [**LILAC: Language-Conditioned Object-Centric Optical Flow for Open-Loop Trajectory Generation**](https://arxiv.org/abs/2603.25481) | RA-L 2026 | 2026-03-26 | [Project](https://lilac-75srg.kinsta.page/) |  |
| [**EgoAVFlow: Robot Policy Learning with Active Vision from Human Egocentric Videos via 3D Flow**](https://arxiv.org/abs/2602.22461) | arXiv | 2026-02-25 | [Project](https://dscho1234.github.io/egoavflow/) |  |
| [**RoboFlow4D: A Lightweight Flow World Model Toward Real-Time Flow-Guided Robotic Manipulation**](https://arxiv.org/abs/2605.17522) | ICML 2026 | 2026-05-17 | ![Star](https://img.shields.io/github/stars/EDEM-AI/RoboFlow4D?style=social&label=Star) [GitHub](https://github.com/EDEM-AI/RoboFlow4D) |  |
| [**Future Optical Flow Prediction Improves Robot Control & Video Generation**](https://arxiv.org/abs/2601.10781) | arXiv | 2026-01-15 | ![Star](https://img.shields.io/github/stars/SalesforceAIResearch/FOFPred?style=social&label=Star) [GitHub](https://github.com/SalesforceAIResearch/FOFPred) |  |
| [**PointWorld: Scaling 3D World Models for In-The-Wild Robotic Manipulation**](https://arxiv.org/abs/2601.03782) | arXiv | 2026-01-07 | ![Star](https://img.shields.io/github/stars/huangwl18/PointWorld?style=social&label=Star) [GitHub](https://github.com/huangwl18/PointWorld) |  |
| [**Dream2Flow: Bridging Video Generation and Open-World Manipulation with 3D Object Flow**](https://arxiv.org/abs/2512.24766) | ICRA 2026 | 2025-12-31 | [Project](https://dream2flow.github.io/) |  |
| [**Translating Flow to Policy via Hindsight Online Imitation**](https://arxiv.org/abs/2512.19269) | ICLR 2026 | 2025-12-22 | [Project](https://dwjshift.github.io/HinFlow) |  |
| [**LAOF: Robust Latent Action Learning with Optical Flow Constraints**](https://arxiv.org/abs/2511.16407) | CVPR 2026 | 2025-11-20 | ![Star](https://img.shields.io/github/stars/XizoB/LAOF?style=social&label=Star) [GitHub](https://github.com/XizoB/LAOF) |  |
| [**Actron3D: Learning Actionable Neural Functions from Videos for Transferable Robotic Manipulation**](https://arxiv.org/abs/2510.12971) | ICRA 2026 | 2025-10-14 | [Project](https://dipan-zhang.github.io/Actron3D-project/) |  |
| [**NovaFlow: Zero-Shot Manipulation via Actionable Flow from Generated Videos**](https://arxiv.org/abs/2510.08568) | ICRA 2026 | 2025-10-09 | ![Star](https://img.shields.io/github/stars/Hoyyyaard/3DFlowAction?style=social&label=Star) [GitHub](https://github.com/bdaiinstitute/NovaFlow) |  |
| [**ActionSink: Toward Precise Robot Manipulation with Dynamic Integration of Action Flow**](https://www.arxiv.org/abs/2508.03218) | arXiv | 2025-08-05 | - |  |
| [**VLM-SFD: VLM-Assisted Siamese Flow Diffusion Framework for Dual-Arm Cooperative Manipulation**](https://arxiv.org/abs/2506.13428) | RA-L 2026 | 2025-06-16 | [Project](https://sites.google.com/view/vlm-sfd/) |  |
| [**3DFlowAction: Learning Cross-Embodiment Manipulation from 3D Flow World Model**](https://arxiv.org/abs/2506.06199) | CVPR-F 2026 | 2025-06-06 | ![Star](https://img.shields.io/github/stars/Hoyyyaard/3DFlowAction?style=social&label=Star) [GitHub](https://github.com/Hoyyyaard/3DFlowAction/) |  |
| [**3D Dynamics-Aware Manipulation: Endowing Manipulation Policies with 3D Foresight**](https://arxiv.org/abs/2502.10028) | ICRA 2026 | 2025-02-14 | - |  |
| [**GenFlowRL: Shaping Rewards with Generative Object-Centric Flow in Visual Reinforcement Learning**](https://arxiv.org/abs/2508.11049) | ICCV 2025 | 2025-08-14 | [Project](https://colinyu1.github.io/genflowrl/) |  |
| [**EC-Flow: Enabling Versatile Robotic Manipulation from Action-Unlabeled Videos via Embodiment-Centric Flow**](https://arxiv.org/abs/2507.06224) | ICCV 2025 | 2025-07-08 | ![Star](https://img.shields.io/github/stars/YixiangChen515/EC-Flow?style=social&label=Star) [GitHub](https://github.com/YixiangChen515/EC-Flow) |  |
| [**VIP: Vision Instructed Pre-training for Robotic Manipulation**](https://arxiv.org/abs/2410.07169) | ICML 2025 | 2024-10-09 | ![Star](https://img.shields.io/github/stars/Lizhuoling/VIRT?style=social&label=Star) [GitHub](https://github.com/Lizhuoling/VIRT) |  |
| [**G3Flow: Generative 3D Semantic Flow for Pose-aware and Generalizable Object Manipulation**](https://arxiv.org/abs/2411.18369) | CVPR 2025 | 2024-11-27 | ![Star](https://img.shields.io/github/stars/TianxingChen/G3Flow?style=social&label=Star) [GitHub](https://github.com/TianxingChen/G3Flow) | Semantic Flow |
| [Im2Flow2Act: **Flow as the Cross-Domain Manipulation Interface**](https://www.arxiv.org/abs/2407.15208) | CoRL 2024 | 2024-07-21 | ![Star](https://img.shields.io/github/stars/real-stanford/im2Flow2Act?style=social&label=Star) [GitHub](https://github.com/real-stanford/im2Flow2Act) |  |
| [AVDC: **Learning to Act from Actionless Videos through Dense Correspondences**](https://arxiv.org/abs/2310.08576) | ICLR 2024 | 2023-10-12 | ![Star](https://img.shields.io/github/stars/flow-diffusion/AVDC?style=social&label=Star) [GitHub](https://github.com/flow-diffusion/AVDC) | Optical Flow |
| [**ToolFlowNet: Robotic Manipulation with Tools via Predicting Tool Flow from Point Clouds**](https://arxiv.org/abs/2211.09006) | CoRL 2022 | 2022-11-16 | ![Star](https://img.shields.io/github/stars/DanielTakeshi/softgym_tfn?style=social&label=Star) [GitHub](https://github.com/DanielTakeshi/softgym_tfn) |  |
| _HOG_ |
| [**HOG-WAM: Improving Visual Robustness through Future Gradient Prediction**](https://arxiv.org/abs/2611.34811) | arXiv | 2026-11-25 | ![Star](https://img.shields.io/github/stars/iPPLab/HOG-WAM?style=social&label=Star) [GitHub](https://github.com/iPPLab/HOG-WAM) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>



## Input Modeling

### Vision Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Video-Action Models_ |
| [**StableIDM: Stabilizing Inverse Dynamics Model against Manipulator Truncation via Spatio-Temporal Refinement**](https://arxiv.org/abs/2604.17887) | arXiv | 2026-04-20 | - |  |
| [**Act2Goal: From World Model To General Goal-conditioned Policy**](https://arxiv.org/abs/2512.23541) | arXiv | 2025-12-29 | [Project](https://act2goal.github.io/) |  |
| [**TC-IDM: Grounding Video Generation for Executable Zero-shot Robot Motion**](https://arxiv.org/abs/2601.18323) | arXiv | 2026-01-26 | ![Star](https://img.shields.io/github/stars/wsbaiyi/TC-IDM?style=social&label=Star) [GitHub](https://github.com/wsbaiyi/TC-IDM) |  |
| _Image-Action Models_ |
| [**A Simple World Action Model**](https://arxiv.org/abs/2612.07966) | arXiv | 2026-12-04 | ![Star](https://img.shields.io/github/stars/adobe-research/ASimpleWAM?style=social&label=Star) [GitHub](https://github.com/adobe-research/ASimpleWAM) |  |
| [**StereoPatch: Patch-Aligned RGB-Depth Fusion for Spatial Perception in Robot Manipulation**](https://arxiv.org/abs/2609.15509) | arXiv | 2026-09-14 | [Project](https://aus.bot/research/stereopatch/) |  |
| [**GeoProp: Grounding Robot State in Vision for Generalist Manipulation**](https://arxiv.org/abs/2607.07101) | arXiv | 2026-07-08 | [Project](https://alibaba-damo-academy.github.io/GeoProp/) |  |
| [**Action-Effect Memory Pretraining for Robot Manipulation**](https://arxiv.org/abs/2606.12499) | arXiv | 2026-06-10 | [Project](https://dongqiuyijing.github.io/AEM-Research-Homepage-latest/) |  |
| [**X-Imitator: Spatial-Aware Imitation Learning via Bidirectional Action-Pose Interaction**](https://arxiv.org/abs/2605.12162) | arXiv | 2026-05-12 | - |  |
| [**Gated Memory Policy**](https://arxiv.org/abs/2604.18933) | arXiv | 2026-04-21 | ![Star](https://img.shields.io/github/stars/real-stanford/gated-memory-policy?style=social&label=Star) [GitHub](https://github.com/real-stanford/gated-memory-policy) |  |
| [**Emergent Neural Automaton Policies: Learning Symbolic Structure from Visuomotor Trajectories**](https://arxiv.org/abs/2603.25903) | RSS 2026 | 2026-03-26 | ![Star](https://img.shields.io/github/stars/intelligent-control-lab/ENAP_controller?style=social&label=Star) [GitHub](https://github.com/intelligent-control-lab/ENAP_controller) |  |
| [**VPWEM: Non-Markovian Visuomotor Policy with Working and Episodic Memory**](https://arxiv.org/abs/2603.04910) | RA-L 2026 | 2026-03-05 | ![Star](https://img.shields.io/github/stars/HarryLui98/code_vpwem?style=social&label=Star) [GitHub](https://github.com/HarryLui98/code_vpwem) |  |
| [**When would Vision-Proprioception Policies Fail in Robotic Manipulation?**](https://arxiv.org/abs/2602.12032) | ICLR 2026 | 2026-02-12 | ![Star](https://img.shields.io/github/stars/GeWu-Lab/GAP?style=social&label=Star) [GitHub](https://github.com/GeWu-Lab/GAP) |  |
| [**Viewpoint Matters: Dynamically Optimizing Viewpoints with Masked Autoencoder for Visual Manipulation**](https://arxiv.org/abs/2602.04243) | arXiv | 2026-02-04 | [Project](https://mae-select.github.io/) |  |
| [**X-Distill: Cross-Architecture Vision Distillation for Visuomotor Learning**](https://arxiv.org/abs/2601.11269) | arXiv | 2026-01-16 | - |  |
| [**Correspondence-Oriented Imitation Learning: Flexible Visuomotor Control with 3D Conditioning**](https://arxiv.org/abs/2512.05953) | arXiv | 2025-12-05 | [Project](https://coil-manip.github.io/) |  |
| [**Rethinking Camera Choice: An Empirical Study on Fisheye Camera Properties in Robotic Manipulation**](https://arxiv.org/abs/2603.02139) | CVPR 2026 | 2026-03-02 | [Project](https://robo-fisheye.github.io/) |  |
| [**Consistency Policy: Accelerated Visuomotor Policies via Consistency Distillation**](https://arxiv.org/abs/2405.07503) | RSS 2024 | 2024-05-13 | ![Star](https://img.shields.io/github/stars/Aaditya-Prasad/Consistency-Policy?style=social&label=Star) [GitHub](https://github.com/Aaditya-Prasad/Consistency-Policy) |  |
| [**Exploring Visual Pre-training for Robot Manipulation: Datasets, Models and Methods**](https://arxiv.org/abs/2308.03620) | IROS 2023 | 2023-08-07 | [Project](https://explore-pretrain-robot.github.io/) |  |
| Refer to [Policy Learning](#policy-learning) to find more, such as DP. |
| _Point Cloud-Action Models_ |
| [**Sparse2Act: Learning Action-Aligned Sparse 3D Representations for Cross-Domain Robot Manipulation**](https://arxiv.org/abs/2606.12759) | arXiv | 2026-06-10 | [Project](https://sparse2act.github.io/Sparse2Act/) |  |

<div align="center">

### <i>Vision Language Action Models</i>

</div>

### 2D Non-LLM-based Vision Language Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**TurboVLA: Real-Time Vision-Language-Action Model at 32 Hz on an RTX 4090 with <1 GB VRAM**](https://arxiv.org/abs/2607.27205) | arXiv | 2026-07-29 | ![Star](https://img.shields.io/github/stars/H-EmbodVis/TurboVLA?style=social&label=Star) [GitHub](https://github.com/H-EmbodVis/TurboVLA) |  |
| [**Dual-Process Atomic Skill Learning: Decoupling Semantic Reasoning and Real-Time Control**](https://arxiv.org/abs/2607.10625) | arXiv | 2026-07-12 | ![Star](https://img.shields.io/github/stars/Hatakekaka/DASL?style=social&label=Star) [GitHub](https://github.com/Hatakekaka/DASL) |  |
| [**Decoupling the Declarative from the Procedural in Vision-Language-Action Models**](https://arxiv.org/abs/2606.21496) | arXiv | 2026-06-19 | [Project](https://tsagkas.github.io/w2vla/) |  |
| [**ProgVLA: Progress-Aware Robot Manipulation Skill Learning**](https://arxiv.org/abs/2605.28231) | arXiv | 2026-05-27 | - |  |
| [**StereoPolicy: Improving Robotic Manipulation Policies via Stereo Perception**](https://arxiv.org/abs/2605.09989) | arXiv | 2026-05-11 | [Project](https://stereopolicy.github.io/) |  |
| [**CLaD: Planning with Grounded Foresight via Cross-Modal Latent Dynamics**](https://arxiv.org/abs/2603.29409) | arXiv | 2026-03-31 | [Project](https://andrewwwj.github.io/clad/) |  |
| [**MemoAct: Atkinson-Shiffrin-Inspired Memory-Augmented Visuomotor Policy for Robotic Manipulation**](https://arxiv.org/abs/2603.18494) | RA-L 2026 | 2026-03-19 | [Project](https://tlf-tlf.github.io/MemoActPage/) |  |
| [**Learning Diverse Skills for Behavior Models with Mixture of Experts**](https://arxiv.org/abs/2601.12397) | arXiv | 2026-01-18 | ![Star](https://img.shields.io/github/stars/robotnav-bot/Di-BM?style=social&label=Star) [GitHub](https://github.com/robotnav-bot/Di-BM) |  |
| [**Resolving State Ambiguity in Robot Manipulation via Adaptive Working Memory Recoding**](https://arxiv.org/abs/2512.24638) | arXiv | 2025-12-31 | [Project](https://tinda24.github.io/pam/) |  |
| [**Learning Semantic Atomic Skills for Multi-Task Robotic Manipulation**](https://arxiv.org/abs/2512.18368) | arXiv | 2025-12-20 | - |  |
| [**PosA-VLA: Enhancing Action Generation via Pose-Conditioned Anchor Attention**](https://arxiv.org/abs/2512.03724) | arXiv | 2025-12-03 | - |  |
| [**TwinVLA: Data-Efficient Bimanual Manipulation with Twin Single-Arm Vision-Language-Action Models**](https://arxiv.org/abs/2511.05275) | ICLR 2026 | 2025-11-07 | [Project](https://jellyho.github.io/TwinVLA/) |  |
| [**Language-Conditioned Representations and Mixture-of-Experts Policy for Robust Multi-Task Robotic Manipulation**](https://arxiv.org/abs/2510.24055) | arXiv | 2025-10-28 | - |  |
| [**MoTVLA: A Vision-Language-Action Model with Unified Fast-Slow Reasoning**](https://arxiv.org/abs/2510.18337) | arXiv | 2025-10-21 | [Project](https://motvla.github.io/MoTVLA-website/) |  |
| [**Bi-VLA: Bilateral Control-Based Imitation Learning via Vision-Language Fusion for Action Generation**](https://arxiv.org/abs/2509.18865) | arXiv | 2025-09-23 | [Project](https://mertcookimg.github.io/bi-vla/) |  |
| [**HMVLA: Hyperbolic Multimodal Fusion for Vision-Language-Action Models**](https://arxiv.org/abs/2602.02533) | ICASSP 2026 | 2026-01-28 | - |  |
| [**H-GAR: A Hierarchical Interaction Framework via Goal-Driven Observation-Action Refinement for Robotic Manipulation**](https://arxiv.org/abs/2511.17079) | AAAI 2026 | 2025-11-21 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/H-GAR?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/H-GAR) |  |
| [**Continuous Vision-Language-Action Co-Learning with Semantic-Physical Alignment for Behavioral Cloning**](https://arxiv.org/abs/2511.14396) | AAAI 2026 | 2025-11-18 | [Project](https://qhemu.github.io/CCoL/) |  |
| [**SEM: Enhancing Spatial Understanding for Robust Robot Manipulation**](https://arxiv.org/abs/2505.16196) | arXiv | 2025-05-22 | ![Star](https://img.shields.io/github/stars/HorizonRobotics/robo_orchard_lab?style=social&label=Star) [GitHub](https://github.com/HorizonRobotics/robo_orchard_lab/tree/master/projects/sem/robotwin) |  |
| [**PointMapPolicy: Structured Point Cloud Processing for Multi-Modal Imitation Learning**](https://arxiv.org/abs/2510.20406) | NeurIPS 2025 | 2025-10-23 | [Project](https://point-map.github.io/Point-Map/) |  |
| [**Bi-LAT: Bilateral Control-Based Imitation Learning via Natural Language and Action Chunking with Transformers**](https://arxiv.org/abs/2504.01301) | RO-MAN 2025 | 2025-04-02 | [Project](https://mertcookimg.github.io/bi-lat/) |  |
| [**Dita: Scaling Diffusion Transformer for Generalist Vision-Language-Action Policy**](https://arxiv.org/abs/2503.19757) | ICCV 2025 | 2025-03-25 | ![Star](https://img.shields.io/github/stars/RoboDita/Dita?style=social&label=Star) [GitHub](https://github.com/RoboDita/Dita) |  |
| [**RoboBERT: An End-to-end Multimodal Robotic Manipulation Model**](https://arxiv.org/abs/2502.07837) | arXiv | 2025-02-11 | ![Star](https://img.shields.io/github/stars/PeterWangsicheng/RoboBERT?style=social&label=Star) [GitHub](https://github.com/PeterWangsicheng/RoboBERT) | |
| [**OTTER: A Vision-Language-Action Model with Text-Aware Visual Feature Extraction**](https://arxiv.org/abs/2503.03734) | ICML 2025 | 2025-03-05 | ![Star](https://img.shields.io/github/stars/Max-Fu/otter?style=social&label=Star) [GitHub](https://github.com/Max-Fu/otter) |  |
| [**RoboGround: Robotic Manipulation with Grounded Vision-Language Priors**](https://arxiv.org/abs/2504.21530) | CVPR 2025 | 2025-04-30 | ![Star](https://img.shields.io/github/stars/ZzZZCHS/RoboGround?style=social&label=Star) [GitHub](https://github.com/ZzZZCHS/RoboGround) |  |
| [**BAKU: An Efficient Transformer for Multi-Task Policy Learning**](https://arxiv.org/abs/2406.07539) | NeurIPS 2024 | 2024-06-11 | ![Star](https://img.shields.io/github/stars/siddhanthaldar/BAKU?style=social&label=Star) [GitHub](https://github.com/siddhanthaldar/BAKU) |  |
| [**Uncertainty-Aware Deployment of Pre-trained Language-Conditioned Imitation Learning Policies**](https://arxiv.org/abs/2403.18222) | IROS 2024 | 2024-03-27 | ![Star](https://img.shields.io/github/stars/BobWu1998/uncertainty_quant_all?style=social&label=Star) [GitHub](https://github.com/BobWu1998/uncertainty_quant_all) |  |
| [**STEER: Flexible Robotic Manipulation via Dense Language Grounding**](https://arxiv.org/abs/2411.03409) | ICRA 2025 | 2023-11-05 | [Project](https://lauramsmith.github.io/steer/) |  |
| [**Mastering Robot Manipulation with Multimodal Prompts through Pretraining and Multi-task Fine-tuning**](https://arxiv.org/abs/2310.09676) | ICML 2024 | 2023-10-14 | [Project](https://midas-icml.github.io/) | Autoregressive |
| [**Octo: An Open-Source Generalist Robot Policy**](https://arxiv.org/abs/2405.12213) | RSS 2024 | 2024-05-20 | ![Star](https://img.shields.io/github/stars/octo-models/octo?style=social&label=Star)  [GitHub](https://github.com/octo-models/octo) | |
| [MDT: **Multimodal Diffusion Transformer: Learning Versatile Behavior from Multimodal Goals**](https://arxiv.org/abs/2407.05996) | RSS 2024 | 2024-07-08 | ![Star](https://img.shields.io/github/stars/intuitive-robots/mdt_policy?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/mdt_policy) | Masked Construction, Partially labeled data |
| [**Language-Conditioned Imitation Learning with Base Skill Priors under Unstructured Data**](https://arxiv.org/abs/2305.19075) | RA-L 2024 | 2023-05-30 | [Project](https://language-play.github.io/) | Partially labeled data |
| [**Transferring Foundation Models for Generalizable Robotic Manipulation**](https://arxiv.org/abs/2306.05716) | WACV 2023 | 2023-06-09 | - |  |
| [**CALAMARI: Contact-Aware and Language conditioned spatial Action MApping for contact-RIch manipulation**](https://openreview.net/pdf?id=Nii0_rRJwN) | CoRL 2023 | 2023-08-30 | [Project](https://www.mmintlab.com/research/calamari/) | key |
| [**MResT: Multi-Resolution Sensing for Real-Time Control with Vision-Language Models**](https://arxiv.org/abs/2401.14502) | CoRL 2023 | 2024-01-25 | ![Star](https://img.shields.io/github/stars/iamlab-cmu/mrest-multi-resolution-transformer?style=social&label=Star) [GitHub](https://github.com/iamlab-cmu/mrest-multi-resolution-transformer) | IL, RepL, Multi-Resolution, Poliy Head |
| [**VIMA: General Robot Manipulation with Multimodal Prompts**](https://arxiv.org/abs/2210.03094) | ICML 2023 | 2022-10-06 | ![Star](https://img.shields.io/github/stars/vimalabs/VIMA?style=social&label=Star) [GitHub](https://github.com/vimalabs/VIMA) | MLP |
| [**RT-1: Robotics Transformer for Real-World Control at Scale**](https://arxiv.org/abs/2212.06817) | RSS 2023 | 2022-12-13 | ![Star](https://img.shields.io/github/stars/google-research/robotics_transformer?style=social&label=Star) [GitHub](https://github.com/google-research/robotics_transformer) |  |
| [HULC++: **Grounding Language with Visual Affordances over Unstructured Data**](https://arxiv.org/abs/2210.01911) | ICRA 2023 | 2022-10-04 | ![Star](https://img.shields.io/github/stars/mees/hulc2?style=social&label=Star) [GitHub](https://github.com/mees/hulc2) |  |
| [**Grounding Object Relations in Language-Conditioned Robotic Manipulation with Semantic-Spatial Reasoning**](https://arxiv.org/abs/2303.17919) | AAAIW 2023 | 2023-03-31 | ![Star](https://img.shields.io/github/stars/vimalabs/VIMA?style=social&label=Star) [GitHub](https://github.com/vimalabs/VIMA) |  |
| [HULC: **What Matters in Language Conditioned Robotic Imitation Learning over Unstructured Data**](https://arxiv.org/abs/2204.06252) | RA-L 2022 | 2022-04-13 | ![Star](https://img.shields.io/github/stars/lukashermann/hulc?style=social&label=Star) [GitHub](https://github.com/lukashermann/hulc) |  |
| [**LISA: Learning Interpretable Skill Abstractions from Language**](https://arxiv.org/abs/2203.00054) | NeurIPS 2022 | 2022-03-28 | ![Star](https://img.shields.io/github/stars/Div99/LISA?style=social&label=Star) [GitHub](https://github.com/Div99/LISA) |  |
| [**Language Conditioned Imitation Learning over Unstructured Data**](https://arxiv.org/abs/2005.07648) | RSS 2021 | 2020-05-15 | [Project](https://language-play.github.io/) | Partially labeled data |
| [**Language-Conditioned Imitation Learning for Robot Manipulation Tasks**](https://arxiv.org/abs/2010.12083) | NeurIPS 2020 | 2020-10-22 | ![Star](https://img.shields.io/github/stars/ir-lab/LanguagePolicies?style=social&label=Star) [GitHub](https://github.com/ir-lab/LanguagePolicies) |  |


### 2D LLM-based Vision Language Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**FAR-1: a robotics-native omni-model**](https://arxiv.org/abs/2612.06623) | arXiv | 2026-12-03 | - | |
| [**DFM-WAM: Discrete Flow Matching World-Action Models from Pretraining to Post-Training**](https://arxiv.org/abs/2611.39651) | arXiv | 2026-11-29 | - | |
| [**Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling**](https://arxiv.org/abs/2611.36219) | arXiv | 2026-11-26 | ![Star](https://img.shields.io/github/stars/Looped-WAM/Looped-WAM?style=social&label=Star) [GitHub](https://github.com/Looped-WAM/Looped-WAM) | |
| [**LoopedWAM: Looped World Action Models for Elastic Inference**](https://arxiv.org/abs/2611.25595) | arXiv | 2026-11-19 | ![Star](https://img.shields.io/github/stars/anhdao69/LoopedWAM?style=social&label=Star) [GitHub](https://github.com/anhdao69/LoopedWAM) | |
| [**ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters**](https://arxiv.org/abs/2611.21607) | arXiv | 2026-11-16 | ![Star](https://img.shields.io/github/stars/GalaxyGeneralRobotics/ScaleVLA?style=social&label=Star) [GitHub](https://github.com/GalaxyGeneralRobotics/ScaleVLA) | |
| [**From Pixels to Actions--Towards Native Vision-Language-Action Policies**](https://arxiv.org/abs/2611.06918) | arXiv | 2026-11-04 | ![Star](https://img.shields.io/github/stars/EvolvingLMMs-Lab/NEO?style=social&label=Star) [GitHub](https://github.com/EvolvingLMMs-Lab/NEO) | |
| [**VLMs are Native Action Models: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding**](https://arxiv.org/abs/2610.12832) | arXiv | 2026-10-09 | ![Star](https://img.shields.io/github/stars/General-Robo/EASG?style=social&label=Star) [GitHub](https://github.com/General-Robo/EASG) | |
| [**Rho: A Foundation for Efficiently Adaptable VLA Models**](https://arxiv.org/abs/2609.38164) | arXiv | 2026-09-29 | ![Star](https://img.shields.io/github/stars/microsoft/rhobotics?style=social&label=Star) [GitHub](https://github.com/microsoft/rhobotics) | |
| [**G0.5: One Autoregressive Stream for Robot Reasoning and Action**](https://arxiv.org/abs/2608.11739) | arXiv | 2026-08-12 | [Project](https://opengalaxea.github.io/G05/) | |
| [**Xiaomi-Robotics-1: Scaling Vision-Language-Action Models with over 100K Hours of Real-World Trajectories**](https://arxiv.org/abs/2607.15330) | arXiv | 2026-07-16 | ![Star](https://img.shields.io/github/stars/XiaomiRobotics/Xiaomi-Robotics-1?style=social&label=Star) [GitHub](https://github.com/XiaomiRobotics/Xiaomi-Robotics-1) | |
| [**CLAP: Direct VLM-to-VLA Adaptation via Language-Action Grounding**](https://arxiv.org/abs/2607.08974) | arXiv | 2026-07-09 | ![Star](https://img.shields.io/github/stars/omron-sinicx/clap?style=social&label=Star) [GitHub](https://github.com/omron-sinicx/clap) | |
| [**Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models**](https://arxiv.org/abs/2606.17846) | arXiv | 2026-06-16 | [Project](https://qwen.ai/blog?id=qwen-robotmanip) | |
| [**Hy-Embodied-0.5-VLA: From Vision-Language-Action Models to a Real-World Robot Learning Stack**](https://arxiv.org/abs/2606.14409) | arXiv | 2026-06-12 | ![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/Hy-Embodied-0.5-VLA?style=social&label=Star) [GitHub](https://github.com/Tencent-Hunyuan/Hy-Embodied-0.5-VLA) | |
| [**Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments**](https://arxiv.org/abs/2605.30280) | arXiv | 2026-05-28 | ![Star](https://img.shields.io/github/stars/QwenLM/Qwen-VLA?style=social&label=Star) [GitHub](https://github.com/QwenLM/Qwen-VLA) | |
| [**Beyond World-Frame Action Heads: Motion-Centric Action Frames for Vision-Language-Action Models**](https://arxiv.org/abs/2605.11809) | arXiv | 2026-05-12 | - | |
| [**Dynin-Robotics: Omnimodal Unified Diffusion Vision-Language-Action Model**](https://arxiv.org/abs/2609.13053) | NeurIPS 2026 | 2026-09-11 | ![Star](https://img.shields.io/github/stars/AIDASLab/Dynin-Robotics?style=social&label=Star) [GitHub](https://github.com/AIDASLab/Dynin-Robotics) | |
| [**VLA Foundry: A Unified Framework for Training Vision-Language-Action Models**](https://arxiv.org/abs/2604.19728) | arXiv | 2026-04-21 | ![Star](https://img.shields.io/github/stars/TRI-ML/vla_foundry?style=social&label=Star) [GitHub](https://github.com/TRI-ML/vla_foundry) | |
| [**Move-Then-Operate: Behavioral Phasing for Human-Like Robotic Manipulation**](https://arxiv.org/abs/2604.23620) | ICML 2026 | 2026-04-26 | - | |
| [**StarVLA-α: Reducing Complexity in Vision-Language-Action Systems**](https://arxiv.org/abs/2604.11757) | ECCV 2026 | 2026-04-13 | ![Star](https://img.shields.io/github/stars/starVLA/starVLA?style=social&label=Star) [GitHub](https://github.com/starVLA/starVLA) | |
| [**StarVLA: A Lego-like Codebase for Vision-Language-Action Model Developing**](https://arxiv.org/abs/2604.05014) | arXiv | 2026-04-06 | ![Star](https://img.shields.io/github/stars/starVLA/starVLA?style=social&label=Star) [GitHub](https://github.com/starVLA/starVLA) | |
| [**MMaDA-VLA: Large Diffusion Vision-Language-Action Model with Unified Multi-Modal Instruction and Generation**](https://arxiv.org/abs/2603.25406) | MM 2026 | 2026-03-26 | ![Star](https://img.shields.io/github/stars/yliu-cs/MMaDA-VLA?style=social&label=Star) [GitHub](https://github.com/yliu-cs/MMaDA-VLA) | |
| [**DFM-VLA: Iterative Action Refinement for Robot Manipulation via Discrete Flow Matching**](https://arxiv.org/abs/2603.26320) | arXiv | 2026-03-27 | [Project](https://chris1220313648.github.io/DFM-VLA/) | |
| [**MolmoB0T: Large-Scale Simulation Enables Zero-Shot Manipulation**](https://arxiv.org/abs/2603.16861) | arXiv | 2026-03-17 | ![Star](https://img.shields.io/github/stars/allenai/MolmoBot?style=social&label=Star) [GitHub](https://github.com/allenai/MolmoBot) | |
| [**AR-VLA: True Autoregressive Action Expert for Vision-Language-Action Models**](https://arxiv.org/abs/2603.10126) | RSS 2026 | 2026-03-10 | - | |
| [**Habilis-β: A Fast-Motion and Long-Lasting On-Device Vision-Language-Action Model**](https://arxiv.org/abs/2602.18813) | arXiv | 2026-02-21 | [Project](https://tommoro.ai/) | |
| [**ABot-M0: VLA Foundation Model for Robotic Manipulation with Action Manifold Learning**](https://arxiv.org/abs/2602.11236) | arXiv | 2026-02-11 | ![Star](https://img.shields.io/github/stars/amap-cvlab/ABot-Manipulation?style=social&label=Star) [GitHub](https://github.com/amap-cvlab/ABot-Manipulation) | |
| [**Think Proprioceptively: Embodied Visual Reasoning for VLA Manipulation**](https://arxiv.org/abs/2602.06575) | arXiv | 2026-02-06 | [Project](https://nicehiro.github.io/ThinkProprio/) | |
| [**RDT2: Exploring the Scaling Limit of UMI Data Towards Zero-Shot Cross-Embodiment Generalization**](https://arxiv.org/abs/2602.03310) | ICML 2026 | 2026-02-03 | ![Star](https://img.shields.io/github/stars/thu-ml/RDT2?style=social&label=Star) [GitHub](https://github.com/thu-ml/RDT2) | |
| [**Green-VLA: Staged Vision-Language-Action Model for Generalist Robots**](https://arxiv.org/abs/2602.00919) | arXiv | 2026-01-31 | ![Star](https://img.shields.io/github/stars/greenvla/GreenVLA?style=social&label=Star) [GitHub](https://github.com/greenvla/GreenVLA) | |
| [**TwinBrainVLA: Unleashing the Potential of Generalist VLMs for Embodied Tasks via Asymmetric Mixture-of-Transformers**](https://arxiv.org/abs/2601.14133) | arXiv | 2026-01-20 | ![Star](https://img.shields.io/github/stars/ZGC-EmbodyAI/TwinBrainVLA?style=social&label=Star) [GitHub](https://github.com/ZGC-EmbodyAI/TwinBrainVLA) | |
| [**Unified Embodied VLM Reasoning with Robotic Action via Autoregressive Discretized Pre-training**](https://arxiv.org/abs/2512.24125) | arXiv | 2025-12-30 | [Project](https://geniereasoner.github.io/GenieReasoner/) | |
| [**Dream-VL & Dream-VLA: Open Vision-Language and Vision-Language-Action Models with Diffusion Language Model Backbone**](https://arxiv.org/abs/2512.22615) | arXiv | 2025-12-27 | ![Star](https://img.shields.io/github/stars/DreamLM/Dream-VLX?style=social&label=Star) [GitHub](https://github.com/DreamLM/Dream-VLX) | |
| [**MiVLA: Towards Generalizable Vision-Language-Action Model with Human-Robot Mutual Imitation Pre-training**](https://arxiv.org/abs/2512.15411) | arXiv | 2025-12-17 | - | |
| [**HiMoE-VLA: Hierarchical Mixture-of-Experts for Generalist Vision-Language-Action Policies**](https://arxiv.org/abs/2512.05693) | arXiv | 2025-12-05 | ![Star](https://img.shields.io/github/stars/ZhiyingDu/HiMoE-VLA?style=social&label=Star) [GitHub](https://github.com/ZhiyingDu/HiMoE-VLA) | |
| [**ℰ_0: Enhancing Generalization and Fine-Grained Control in VLA Models via Continuized Discrete Diffusion**](https://arxiv.org/abs/2511.21542) | arXiv | 2025-11-26 | [Project](https://doo-mon.github.io/e0web/) | |
| [**Expertise need not monopolize: Action-Specialized Mixture of Experts for Vision-Language-Action Learning**](https://arxiv.org/abs/2510.14300) | arXiv | 2025-10-16 | - | |
| [**InternVLA-M1/ST4VLA: A Spatially Guided Vision-Language-Action Framework for Generalist Robot Policy**](https://arxiv.org/abs/2510.13778) | ICLR 2026 | 2025-10-15 | ![Star](https://img.shields.io/github/stars/InternRobotics/InternVLA-M1?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InternVLA-M1) | |
| [**VLA-0: Building State-of-the-Art VLAs with Zero Modification**](https://arxiv.org/abs/2510.13054) | arXiv | 2025-10-15 | ![Star](https://img.shields.io/github/stars/NVlabs/vla0?style=social&label=Star) [GitHub](https://github.com/NVlabs/vla0) | |
| [**FASTer: Toward Efficient Autoregressive Vision Language Action Modeling via Neural Action Tokenization**](https://arxiv.org/abs/2512.04952) | ICLR 2026 | 2025-12-04 | - | |
| [**Unified Diffusion VLA: Vision-Language-Action Model via Joint Discrete Denoising Diffusion Process**](https://arxiv.org/abs/2511.01718) | ICLR 2026 | 2025-11-03 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/Unified-Diffusion-VLA?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/Unified-Diffusion-VLA) | |
| [**X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model**](https://arxiv.org/abs/2510.10274) | ICLR 2026 | 2025-10-11 | ![Star](https://img.shields.io/github/stars/2toinf/X-VLA?style=social&label=Star) [GitHub](https://github.com/2toinf/X-VLA) | |
| [**RynnVLA-001: Using Human Demonstrations to Improve Robot Manipulation**](https://arxiv.org/abs/2509.15212) | arXiv | 2025-09-18 | ![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnVLA-001?style=social&label=Star) [GitHub](https://github.com/alibaba-damo-academy/RynnVLA-001) | |
| [**Ask-to-Clarify: Resolving Instruction Ambiguity through Multi-turn Dialogue**](https://arxiv.org/abs/2509.15061) | IROS 2026 | 2025-09-18 | - | |
| [**LLaDA-VLA: Vision Language Diffusion Action Models**](https://arxiv.org/abs/2509.06932) | arXiv | 2025-09-16 | [Project](https://wenyuqing.github.io/llada-vla/) | |
| [**Enhancing Generalization in Vision-Language-Action Models by Preserving Pretrained Representations**](https://arxiv.org/abs/2509.11417) | arXiv | 2025-09-14  | [Project](https://gen-vla.github.io/) | |
| [**DAM-VLA: A Dynamic Action Model-Based Vision-Language-Action Framework for Robot Manipulation**](https://arxiv.org/abs/2603.00926) | ICRA 2026 | 2026-03-01 | - | |
| [**EO-1: Interleaved Vision-Text-Action Pretraining for General Robot Control**](https://arxiv.org/abs/2508.21112) | arXiv | 2025-08-28 | [Project](https://eo-robotics.ai/eo-1) | visual trace + text reasoning |
| [**Discrete Diffusion VLA: Bringing Discrete Diffusion to Action Decoding in Vision-Language-Action Policies**](https://arxiv.org/abs/2508.20072) | ICML 2026 | 2025-08-27 | - | |
| [**Rethinking Progression of Memory State in Robotic Manipulation: An Object-Centric Perspective**](https://arxiv.org/abs/2511.11478) | AAAI 2026 | 2025-11-14 | [Project](https://libero-mem.github.io/) | |
| [**InstructVLA: Vision-Language-Action Instruction Tuning from Understanding to Manipulation**](https://arxiv.org/abs/2507.17520) | ICLR 2026 | 2025-07-23 | ![Star](https://img.shields.io/github/stars/InternRobotics/InstructVLA?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InstructVLA) | |
| [**GR-3 Technical Report**](https://arxiv.org/abs/2507.15493) | arXiv | 2025-07-18 | [Project](https://seed.bytedance.com/zh/GR3) | |
| [**cVLA: Towards Efficient Camera-Space VLAs**](https://arxiv.org/abs/2507.02190) | CoRLW 2025  | 2025-07-02 | - | Keypose |
| [UniVLA: **Unified Vision-Language-Action Model**](https://arxiv.org/abs/2506.19850) | ICLR 2026 | 2025-06-24 | ![Star](https://img.shields.io/github/stars/baaivision/UniVLA?style=social&label=Star) [GitHub](https://github.com/baaivision/UniVLA) | |
| [ChatVLA-2: **Vision-Language-Action Model with Open-World Embodied Reasoning from Pretrained Knowledge**](https://arxiv.org/abs/2505.21906) | NeurIPS 2025 | 2025-05-28 | [Project](https://chatvla-2.github.io/) | |
| [**Interleave-VLA: Enhancing Robot Manipulation with Interleaved Image-Text Instructions**](https://arxiv.org/abs/2505.02152) | ICLR 2026 | 2025-05-04 | [Project](https://interleave-vla-anonymous.github.io/Interleave-VLA-Anonymous/) |  |
| [**Gemini Robotics: Bringing AI into the Physical World**](https://arxiv.org/abs/2503.20020) | arXiv | 2025-03-25 | - |  |
| [**HybridVLA: Collaborative Diffusion and Autoregression in a Unified Vision-Language-Action Model**](https://arxiv.org/abs/2503.10631) | ICLR 2026 | 2025-03-13 | ![Star](https://img.shields.io/github/stars/PKU-HMI-Lab/Hybrid-VLA?style=social&label=Star) [GitHub](https://github.com/PKU-HMI-Lab/Hybrid-VLA) |  |
| [OpenVLA-Oft: **Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success**](https://arxiv.org/abs/2502.19645) | RSS 2025 | 2025-02-27 | ![Star](https://img.shields.io/github/stars/moojink/openvla-oft?style=social&label=Star) [GitHub](https://github.com/moojink/openvla-oft) |  |
| [**ObjectVLA: End-to-End Open-World Object Manipulation Without Demonstration**](https://arxiv.org/abs/2502.19250) | arXiv | 2025-02-26 | [Project](https://objectvla.github.io/) |  |
| [**ChatVLA: Unified Multimodal Understanding and Robot Control with Vision-Language-Action Model**](https://arxiv.org/abs/2502.14420) | EMNLP 2025 | 2025-02-20 | ![Star](https://img.shields.io/github/stars/tutujingyugang1/ChatVLA_public?style=social&label=Star) [GitHub](https://github.com/tutujingyugang1/ChatVLA_public) |  |
| [**DexVLA: Vision-Language Model with Plug-In Diffusion Expert for General Robot Control**](https://arxiv.org/abs/2502.05855) | CoRL 2025 | 2025-02-09 | ![Star](https://img.shields.io/github/stars/juruobenruo/DexVLA?style=social&label=Star) [GitHub](https://github.com/juruobenruo/DexVLA) |  |
| [**CogACT: A Foundational Vision-Language-Action Model for Synergizing Cognition and Action in Robotic Manipulation**](https://arxiv.org/abs/2411.19650) | arXiv | 2024-12-29 | ![Star](https://img.shields.io/github/stars/microsoft/CogACT?style=social&label=Star) [GitHub](https://github.com/microsoft/CogACT) |  |
| [RoboVLMs: **Towards Generalist Robot Policies: What Matters in Building Vision-Language-Action Models**](https://arxiv.org/abs/2412.14058) | NMI 2026 | 2024-12-18 | ![Star](https://img.shields.io/github/stars/Robot-VLAs/RoboVLMs?style=social&label=Star) [GitHub](https://github.com/Robot-VLAs/RoboVLMs) |  |
| [**Diffusion-VLA: Scaling Robot Foundation Models via Unified Diffusion and Autoregression**](https://arxiv.org/abs/2412.03293) | ICML 2025 | 2024-12-14 | [Project](https://diffusion-vla.github.io/) |  |
| [**π<sub>0</sub>: A Vision-Language-Action Flow Model for General Robot Control**](https://arxiv.org/abs/2410.24164) | RSS 2025 | 2024-10-31 | ![Star](https://img.shields.io/github/stars/Physical-Intelligence/openpi?style=social&label=Star) [GitHub](https://github.com/Physical-Intelligence/openpi) |  |
| [**Magma: A Foundation Model for Multimodal AI Agents**](https://arxiv.org/abs/2502.13130) | CVPR 2025 | 2025-02-18 | ![Star](https://img.shields.io/github/stars/microsoft/Magma?style=social&label=Star) [GitHub](https://github.com/microsoft/Magma) |  |
| [**RoboMamba: Multimodal State Space Model for Efficient Robot Reasoning and Manipulation**](https://arxiv.org/abs/2406.04339) | NeurIPS 2024 | 2024-06-06 | ![Star](https://img.shields.io/github/stars/lmzpai/roboMamba?style=social&label=Star) [GitHub](https://github.com/lmzpai/roboMamba) |  |
| [**OpenVLA: An Open-Source Vision-Language-Action Model**](https://arxiv.org/abs/2406.09246) | CoRL 2024 | 2024-06-13 | ![Star](https://img.shields.io/github/stars/openvla/openvla?style=social&label=Star) [GitHub](https://github.com/openvla/openvla) |  |
| [RoboFlamingo: **Vision-Language Foundation Models as Effective Robot Imitators**](https://arxiv.org/abs/2311.01378) | ICLR 2024 | 2023-11-02 | ![Star](https://img.shields.io/github/stars/RoboFlamingo/RoboFlamingo?style=social&label=Star) [GitHub](https://github.com/RoboFlamingo/RoboFlamingo) |  |
| [**RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control**](https://arxiv.org/abs/2307.15818) | CoRL 2023 | 2023-07-28 | [Project](https://robotics-transformer2.github.io/) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Model-agnostic Strategies
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| _Training_|
| [**DAGR-WAM: Delayed Action-Gradient Release for World Action Models**](https://arxiv.org/abs/2612.14879) | arXiv | 2026-12-09 | - |  |
| [**RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models**](https://arxiv.org/abs/2612.14342) | arXiv | 2026-12-09 | ![Star](https://img.shields.io/github/stars/seunghub/RayWrist?style=social&label=Star) [GitHub](https://github.com/seunghub/RayWrist) |  |
| [**ε: Does Initial Noise Induce Directional Bias in Vision-Language-Action Models?**](https://arxiv.org/abs/2611.33816) | arXiv | 2026-11-25 | ![Star](https://img.shields.io/github/stars/june65/Epsilon-Tilde?style=social&label=Star) [GitHub](https://github.com/june65/Epsilon-Tilde) |  |
| [**StairVLA: Stage-Aware Hierarchical Action Generation for Vision-Language-Action Models**](https://arxiv.org/abs/2610.07756) | arXiv | 2026-10-06 | ![Star](https://img.shields.io/github/stars/Dicomsky/StairVLA?style=social&label=Star) [GitHub](https://github.com/Dicomsky/StairVLA) |  |
| [**Looking Back to Move Forward: Temporal Verification for Generative Robot Policies**](https://arxiv.org/abs/2609.39038) | arXiv | 2026-09-30 | [Project](https://hatchetproject.github.io/tev/) |  |
| [**CommitFlow: Semantic Commitment Verification and Local Correction for Long-Horizon Robot Manipulation VLA Execution**](https://arxiv.org/abs/2609.21908) | arXiv | 2026-09-18 | [Project](https://haochenz11.github.io/papers/flatness-vla/) |  |
| [**Flatness Preserves Instruction Following in Vision-Language-Action Models**](https://arxiv.org/abs/2606.23641) | arXiv | 2026-06-22 | [Project](https://haochenz11.github.io/papers/flatness-vla/) |  |
| [**Uncertainty Quantification for Flow-Based Vision-Language-Action Models**](https://arxiv.org/abs/2606.18043) | arXiv | 2026-06-16 | ![Star](https://img.shields.io/github/stars/learnsyslab/uq_vla?style=social&label=Star) [GitHub](https://github.com/learnsyslab/uq_vla) |  |
| [**Potential-Guided Flow Matching for Vision-Language-Action Policy Improvement**](https://arxiv.org/abs/2606.04968) | arXiv | 2026-06-03 | - |  |
| [**FocusVLA: Future-Intent Guided Dynamic View Routing for Vision-Language-Action Models**](https://arxiv.org/abs/2610.31423) | CoRL 2026 | 2026-10-22 | - |  |
| [**Rethinking Muon Beyond Pretraining: Spectral Failures and High-Pass Remedies for VLA and RLVR**](https://arxiv.org/abs/2605.19282) | arXiv | 2026-05-19 | ![Star](https://img.shields.io/github/stars/OPTML-Group/Pion?style=social&label=Star) [GitHub](https://github.com/OPTML-Group/Pion) | Training |
| [**FrameSkip: Learning from Fewer but More Informative Frames in VLA Training**](https://arxiv.org/abs/2605.13757) | arXiv | 2026-05-13 | ![Star](https://img.shields.io/github/stars/ZGC-EmbodyAI/FrameSkip?style=social&label=Star) [GitHub](https://github.com/ZGC-EmbodyAI/FrameSkip) | |
| [**AttenA+: Rectifying Action Inequality in Robotic Foundation Models**](https://arxiv.org/abs/2605.13548) | arXiv | 2026-05-13 | - | Training |
| [**VEGA: Visual Encoder Grounding Alignment for Spatially-Aware Vision-Language-Action Models**](https://arxiv.org/abs/2605.10485) | arXiv | 2026-05-11 | - | |
| [**LoopVLA: Learning Sufficiency in Recurrent Refinement for Vision-Language-Action Models**](https://arxiv.org/abs/2605.09948) | arXiv | 2026-05-11 | - | |
| [**Preserving Foundational Capabilities in Flow-Matching VLAs through Conservative SFT**](https://arxiv.org/abs/2605.08879) | arXiv | 2026-05-09 | ![Star](https://img.shields.io/github/stars/tyzhang2907/ConservativeSFT?style=social&label=Star) [GitHub](https://github.com/tyzhang2907/ConservativeSFT) | |
| [**ForgeVLA: Federated Vision-Language-Action Learning without Language Annotations**](https://arxiv.org/abs/2605.07474) | arXiv | 2026-05-08 | - | |
| [**Escaping the Diversity Trap in Robotic Manipulation via Anchor-Centric Adaptation**](https://arxiv.org/abs/2605.07381) | ICML 2026 | 2026-05-08 | - | |
| [**CF-VLA: Efficient Coarse-to-Fine Action Generation for Vision-Language-Action Policies**](https://arxiv.org/abs/2604.24622) | MM 2026 | 2026-04-27 | ![Star](https://img.shields.io/github/stars/EmbodiedAI-RoboTron/CF-VLA?style=social&label=Star) [GitHub](https://github.com/EmbodiedAI-RoboTron/CF-VLA) | |
| [**From Noise to Intent: Anchoring Generative VLA Policies with Residual Bridges**](https://arxiv.org/abs/2604.21391) | ICML 2026 | 2026-04-23 | - | |
| [**CorridorVLA: Explicit Spatial Constraints for Generative Action Heads via Sparse Anchors**](https://arxiv.org/abs/2604.21241) | IROS 2026 | 2026-04-23 | - | |
| [**Temporal Difference Calibration in Sequential Tasks: Application to Vision-Language-Action Models**](https://arxiv.org/abs/2604.20472) | ICML 2026 | 2026-04-22 | ![Star](https://img.shields.io/github/stars/shellytechnion/TDQC?style=social&label=Star) [GitHub](https://github.com/shellytechnion/TDQC) | |
| [**HiPolicy: Hierarchical Multi-Frequency Action Chunking for Policy Learning**](https://arxiv.org/abs/2604.06067) | arXiv | 2026-04-07 | ![Star](https://img.shields.io/github/stars/HiPolicy/HiPolicy?style=social&label=Star) [GitHub](https://github.com/HiPolicy/HiPolicy) | |
| [**Reshaping Action Error Distributions for Reliable Vision-Language-Action Models**](https://arxiv.org/abs/2602.04228) | arXiv | 2026-02-04 | ![Star](https://img.shields.io/github/stars/Cognition2ActionLab/VLA-TMEE?style=social&label=Star) [GitHub](https://github.com/Cognition2ActionLab/VLA-TMEE) | |
| [**Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement**](https://arxiv.org/abs/2606.18247) | RSS 2026 | 2026-06-16 | ![Star](https://img.shields.io/github/stars/princeton-prism/veritas?style=social&label=Star) [GitHub](https://github.com/princeton-prism/veritas) |  |
| [**AxisGuide: Grounding Robot Action Coordinate System in RGB Observations for Robust Visuomotor Manipulation**](https://arxiv.org/abs/2606.06761) | RSS 2026 | 2026-06-04 | [Project](https://jiyunjang-24.github.io/AxisGuide-project/) |  |
| [**LangForce: Bayesian Decomposition of Vision Language Action Models via Latent Action Queries**](https://arxiv.org/abs/2601.15197) | ICML 2026 | 2026-01-21 | ![Star](https://img.shields.io/github/stars/ZGC-EmbodyAI/LangForce?style=social&label=Star) [GitHub](https://github.com/ZGC-EmbodyAI/LangForce) | |
| [**SOP: A Scalable Online Post-Training System for Vision-Language-Action Models**](https://arxiv.org/abs/2601.03044) | arXiv | 2026-01-06 | [Project](https://www.agibot.com/research/sop) | |
| [**MAPS: Preserving Vision-Language Representations via Module-Wise Proximity Scheduling for Better Vision-Language-Action Generalization**](https://arxiv.org/abs/2511.19878) | CVPR 2026 | 2025-11-25 | [Project](https://mapsvla.github.io/) | |
| [**Robust Finetuning of Vision-Language-Action Robot Policies via Parameter Merging**](https://arxiv.org/abs/2512.08333) | ICLR 2026 | 2025-12-09 | - | |
| [**Beyond Success: Refining Elegant Robot Manipulation from Mixed-Quality Data via Just-in-Time Intervention**](https://arxiv.org/abs/2511.22555) | arXiv | 2025-11-27 | - | |
| [**Boosting Vision-Language-Action Finetuning with Feasible Action Neighborhood Prior**](https://arxiv.org/abs/2604.01570) | CVPR 2026 | 2026-04-02 | - | |
| [**AVA-VLA: Improving Vision-Language-Action models with Active Visual Attention**](https://arxiv.org/abs/2511.18960) | CVPR 2026 | 2025-11-24 | [Project](https://liauto-dsr.github.io/AVA-VLA-Page/) | |
| [**AsyncVLA: Asynchronous Flow Matching for Vision-Language-Action Models**](https://arxiv.org/abs/2511.14148) | arXiv | 2025-11-18 | ![Star](https://img.shields.io/github/stars/YuhuaJiang2002/AsyncVLA?style=social&label=Star) [GitHub](https://github.com/YuhuaJiang2002/AsyncVLA) | |
| [**MAP-VLA: Memory-Augmented Prompting for Vision-Language-Action Model in Robotic Manipulation**](https://arxiv.org/abs/2511.09516) | arXiv | 2025-11-12 | - | |
| [**SlotVLA: Towards Modeling of Object-Relation Representations in Robotic Manipulation**](https://arxiv.org/abs/2511.06754) | ICRA 2026 | 2025-11-10 | - | |
| [**Do What You Say: Steering Vision-Language-Action Models via Runtime Reasoning-Action Alignment Verification**](https://arxiv.org/abs/2510.16281) | ICRA 2026 | 2025-10-18 | [Project](https://yilin-wu98.github.io/steering-reasoning-vla/) | |
| [**Global Prior Meets Local Consistency: Dual-Memory Augmented Vision-Language-Action Model for Efficient Robotic Manipulation**](https://arxiv.org/abs/2602.20200) | CVPR 2026 | 2026-02-22 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/OptimusVLA?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/OptimusVLA) | |
| [**Dejavu: Post-Deployment Learning for Embodied Agents via Experience Feedback**](https://arxiv.org/abs/2510.10181) | arXiv | 2025-10-11 | - | |
| [**ContextVLA: Vision-Language-Action Model with Amortized Multi-Frame Context**](https://arxiv.org/abs/2510.04246) | arXiv | 2025-10-05 | - | |
| [**Contrastive Representation Regularization for Vision-Language-Action Models**](https://arxiv.org/abs/2510.01711) | ICML 2026 | 2025-10-02 | - | |
| [**HAMLET: Switch your Vision-Language-Action Model into a History-Aware Policy**](https://arxiv.org/abs/2510.00695) | ICLR 2026 | 2025-10-01 | [Project](https://myungkyukoo.github.io/hamlet/) | |
| [**ATA: Bridging Implicit Reasoning with Attention-Guided and Action-Guided Inference for Vision-Language Action Models**](https://arxiv.org/abs/2603.01490) | ICRA 2026 | 2026-03-02 | - | |
| [**Grounding Actions in Camera Space: Observation-Centric Vision-Language-Action Policy**](https://arxiv.org/abs/2508.13103) | AAAI 2026 | 2025-08-18 | - | |
| [**SemanticVLA: Semantic-Aligned Sparsification and Enhancement for Efficient Robotic Manipulation**](https://arxiv.org/abs/2511.10518) | AAAI 2026 | 2025-11-13 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/SemanticVLA?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/SemanticVLA) | |
| [**AR-VRM: Imitating Human Motions for Visual Robot Manipulation with Analogical Reasoning**](https://arxiv.org/abs/2508.07626) | ICCV 2025 | 2025-08-11 | ![Star](https://img.shields.io/github/stars/idejie/ar?style=social&label=Star) [GitHub](https://github.com/idejie/ar) | In-Context VLA |
| [**MoIRA: Modular Instruction Routing Architecture for Multi-Task Robotics**](https://arxiv.org/abs/2507.01843) | Neucom 2026 | 2025-07-02 | - | |
| [**CronusVLA: Transferring Latent Motion Across Time for Multi-Frame Prediction in Manipulation**](https://arxiv.org/abs/2506.19816) | AAAI 2026 | 2025-06-24 | ![Star](https://img.shields.io/github/stars/OpenRobotLab/CronusVLA?style=social&label=Star) [GitHub](https://github.com/OpenRobotLab/CronusVLA) | |
| [**Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better**](https://arxiv.org/abs/2505.23705) | NeurIPS 2025 | 2025-05-29 | [Project](https://www.pi.website/research/knowledge_insulation) | |
| [**RICL: Adding In-Context Adaptability to Pre-Trained Vision-Language-Action Models**](https://www.arxiv.org/abs/2508.02062) | CoRL 2025 | 2025-08-04 | ![Star](https://img.shields.io/github/stars/ricl-vla/ricl_openpi?style=social&label=Star) [GitHub](https://github.com/ricl-vla/ricl_openpi) | In-Context VLA |
| [**VLA Model-Expert Collaboration for Bi-directional Manipulation Learning**](https://arxiv.org/abs/2503.04163) | arXiv | 2025-03-06 | [Project](https://aoqunjin.github.io/Expert-VLA/) |  |
| _Inference_ |
| [**RoboPace: Contact-Aware Time-Optimal Retiming for Action-Chunk Policies**](https://arxiv.org/abs/2610.09696) | arXiv | 2026-10-07 | [Project](https://robopace.airoa.io/) |  |
| [**FabriMAE I Trust Myself? Self-Evaluating VLA Action Generation with Markov Attention Entropy**](https://arxiv.org/abs/2608.16697) | arXiv | 2026-08-17 | ![Star](https://img.shields.io/github/stars/aniri15/FabriMAE-Self-Evaluating-VLA?style=social&label=Star) [GitHub](https://github.com/aniri15/FabriMAE-Self-Evaluating-VLA) |  |
| [**Training-Free Acceleration for Vision-Language-Action Models with Action Caching and Refinement**](https://arxiv.org/abs/2607.06370) | arXiv | 2026-07-07 | - |  |
| [**E-TTS: A New Embodied Test-Time Scaling Framework for Robotic Manipulation**](https://arxiv.org/abs/2606.27268) | ECCV 2026 | 2026-06-25 | [Project](https://27yw.github.io/E-TTS-Web/) |  |
| [**Assistron: Bayesian Shared Autonomy with Off-the-shelf Vision-Language-Action Models**](https://arxiv.org/abs/2606.23147) | arXiv | 2026-06-22 | ![Star](https://img.shields.io/github/stars/mousecpn/Assistron?style=social&label=Star) [GitHub](https://github.com/mousecpn/Assistron) |  |
| [**APEX: Adaptive Policy Execution for Precise Manipulation**](https://arxiv.org/abs/2606.16504) | arXiv | 2026-06-15 | [Project](https://murphyzhao04.github.io/apex-project-page/) |  |
| [**VeriSpace: Spatially Grounded Action Verification for Vision-Language-Action Models**](https://arxiv.org/abs/2606.10568) | arXiv | 2026-06-09 | - |  |
| [**Inference-Time Robot Behavior Steering through Physically-Aware Reconfiguration of Task-Structure**](https://arxiv.org/abs/2606.26588) | CoRL 2026 | 2026-06-25 | [Project](https://pyywill.github.io/restruct-corl2026/) |  |
| [**Dynamic Execution Horizon Prediction for Chunk-based Robot Policies**](https://arxiv.org/abs/2606.11408) | arXiv | 2026-06-09 | [Project](https://dehp-chunking.github.io/) |  |
| [**Denoising Tells When to Replan: Denoising-Variance Adaptive Chunking for Flow-Based Robot Policies**](https://arxiv.org/abs/2606.03847) | arXiv | 2026-06-02 | - |  |
| [**VLAConf: Calibrated Task-Success Confidence for Vision-Language-Action Models**](https://arxiv.org/abs/2605.29605) | arXiv | 2026-05-28 | [Project](https://sites.google.com/view/vlaconf) |  |
| [**Pre-VLA: Preemptive Runtime Verification for Reliable Vision-Language-Action and World-Model Rollouts**](https://arxiv.org/abs/2605.22446) | arXiv | 2026-05-21 | - | Inference |
| [**Contrastive Conceptor Activation Steering (COAST): Unlocking Vision-Language-Action Models through Hidden States**](https://arxiv.org/abs/2605.17144) | arXiv | 2026-05-16 | - |  |
| [**DreamAvoid: Critical-Phase Test-Time Dreaming to Avoid Failures in VLA Policies**](https://arxiv.org/abs/2605.11750) | arXiv | 2026-05-12 | ![Star](https://img.shields.io/github/stars/XianzheFan/DreamAvoid?style=social&label=Star) [GitHub](https://github.com/XianzheFan/DreamAvoid) | |
| [**Dynamic Execution Commitment of Vision-Language-Action Models**](https://arxiv.org/abs/2605.11567) | arXiv | 2026-05-12 | ![Star](https://img.shields.io/github/stars/INCEPTIONwang/A3?style=social&label=Star) [GitHub](https://github.com/INCEPTIONwang/A3) | |
| [**Overcoming Dynamics-Blindness: Training-Free Pace-and-Path Correction for VLA Models**](https://arxiv.org/abs/2605.11459) | arXiv | 2026-05-12 | - | |
| [**CapVector: Learning Transferable Capability Vectors in Parametric Space for Vision-Language-Action Models**](https://arxiv.org/abs/2605.10903) | arXiv | 2026-05-11 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/CapVector?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/CapVector) | |
| [**VLA-ATTC: Adaptive Test-Time Compute for VLA Models with Relative Action Critic Model**](https://arxiv.org/abs/2605.01194) | ICML 2026 | 2026-05-02 | - | Inference |
| [**Geometry Guided Self-Consistency for Physical AI**](https://arxiv.org/abs/2605.08638) | arXiv | 2026-05-09 | ![Star](https://img.shields.io/github/stars/dywsjtu/keystone?style=social&label=Star) [GitHub](https://github.com/dywsjtu/keystone) | |
| [**TAG: Target-Agnostic Guidance for Stable Object-Centric Inference in Vision-Language-Action Models**](https://arxiv.org/abs/2603.24584) | arXiv | 2026-03-25 | - | |
| [**Action Draft and Verify: A Self-Verifying Framework for Vision-Language-Action Model**](https://arxiv.org/abs/2603.18091) | arXiv | 2026-03-18 | - | |
| [**TempoFit: Plug-and-Play Layer-Wise Temporal KV Memory for Long-Horizon Vision-Language-Action Manipulation**](https://arxiv.org/abs/2603.07647) | arXiv | 2026-03-08 | ![Star](https://img.shields.io/github/stars/LucioSunj/TempoFit?style=social&label=Star) [GitHub](https://github.com/LucioSunj/TempoFit) | |
| [**OmniGuide: Universal Guidance Fields for Enhancing Generalist Robot Policies**](https://arxiv.org/abs/2603.10052) | arXiv | 2026-03-09 | [Project](https://omniguide.github.io/) | |
| [**Restoring Linguistic Grounding in VLA Models via Train-Free Attention Recalibration**](https://arxiv.org/abs/2603.06001) | arXiv | 2026-03-06 | - | |
| [**Act, Think or Abstain: Complexity-Aware Adaptive Inference for Vision-Language-Action Models**](https://arxiv.org/abs/2603.05147) | arXiv | 2026-03-05 | - | |
| [**VLA Knows Its Limits**](https://arxiv.org/abs/2602.21445) | ECCV 2026 | 2026-02-24 | [Project](https://hatchetproject.github.io/autohorizon/) |  |
| [**UAOR: Uncertainty-aware Observation Reinjection for Vision-Language-Action Models**](https://arxiv.org/abs/2602.18020) | arXiv | 2026-02-20 | [Project](https://uaor.jiabingyang.cn/home_page.html) | |
| [**Scaling Verification Can Be More Effective than Scaling Policy Learning for Vision-Language-Action Alignment**](https://arxiv.org/abs/2602.12281) | arXiv | 2026-02-12 | ![Star](https://img.shields.io/github/stars/cover-vla/cover-vla?style=social&label=Star) [GitHub](https://github.com/cover-vla/cover-vla) | |
| [**SCALE: Self-uncertainty Conditioned Adaptive Looking and Execution for Vision-Language-Action Models**](https://arxiv.org/abs/2602.04208) | ICML 2026 | 2026-02-04 | - | |
| [**TapSampling: Inference-Time Sampling with a Task-Progress-Understanding Verifier for Robotic Manipulation**](https://arxiv.org/abs/2605.25547) | ICML 2026 | 2026-05-25 | ![Star](https://img.shields.io/github/stars/aipixel/TapSampling?style=social&label=Star) [GitHub](https://github.com/aipixel/TapSampling) | Inference |
| [**Drift is a Sampling Error: SNR-Aware Power Distributions for Long-Horizon Robotic Planning**](https://arxiv.org/abs/2605.09537) | ICML 2026 | 2026-05-10 | - | |
| [**Value Vision-Language-Action Planning & Search**](https://arxiv.org/abs/2601.00969) | arXiv | 2026-01-02 | - | |
| [**Steering Vision--Language-Action Models as Anti-Exploration: A Test-Time Scaling Approach**](https://arxiv.org/abs/2512.02834) | arXiv | 2025-12-02 | ![Star](https://img.shields.io/github/stars/breez3young/TACO?style=social&label=Star) [GitHub](https://github.com/breez3young/TACO) | |
| [**Adaptive Action Chunking at Inference-time for Vision-Language-Action Models**](https://arxiv.org/abs/2604.04161) | CVPR 2026 | 2026-04-05 | [Project](https://lance-lot.github.io/adaptive-chunking.github.io/) | |
| [**Towards Deploying VLA without Fine-Tuning: Plug-and-Play Inference-Time VLA Policy Steering via Embodied Evolutionary Diffusion**](https://arxiv.org/abs/2511.14178) | arXiv | 2025-11-18 | [Project](https://rip4kobe.github.io/vla-pilot/) | |
| [**Learning Affordances at Inference-Time for Vision-Language-Action Models**](https://arxiv.org/abs/2510.19752) | arXiv | 2025-10-22 | ![Star](https://img.shields.io/github/stars/ameesh-shah/liten-vla?style=social&label=Star) [GitHub](https://github.com/ameesh-shah/liten-vla) | |
| [**RoVer: Robot Reward Model as Test-Time Verifier for Vision-Language-Action Model**](https://arxiv.org/abs/2510.10975) | arXiv | 2025-10-13 | - | |
| [**Verifier-free Test-Time Sampling for Vision Language Action Models**](https://arxiv.org/abs/2510.05681) | ICLR 2026 | 2025-10-07 | - | |
| [**VLA-Reasoner: Empowering Vision-Language-Action Models with Reasoning via Online Monte Carlo Tree Search**](https://arxiv.org/abs/2509.22643) | ICRA 2026 | 2025-09-26 | - | |
| [**Mechanistic Interpretability for Steering Vision-Language-Action Models**](https://arxiv.org/abs/2509.00328) | CoRL 2025 | 2025-08-30 | - | |
| [**Improving Pre-Trained Vision-Language-Action Policies with Model-Based Search**](https://arxiv.org/abs/2508.12211) | arXiv | 2025-08-17 | - | |
| [**Confidence Calibration in Vision-Language-Action Models**](https://arxiv.org/abs/2507.17383) | arXiv | 2025-07-23 | - | |
| [**VOTE: Vision-Language-Action Optimization with Trajectory Ensemble Voting**](https://arxiv.org/abs/2507.05116) | arXiv | 2025-07-07 | ![Star](https://img.shields.io/github/stars/LukeLIN-web/VOTE?style=social&label=Star) [GitHub](https://github.com/LukeLIN-web/VOTE) | |
| [**RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models**](https://arxiv.org/abs/2506.17811) | CoRL 2025 | 2025-06-21 | [Project](https://robomonkey-vla.github.io/) | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with RL
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**LoRN: Low-Rank Noise Steering for Generative Robot Policies**](https://arxiv.org/abs/2611.23628) | arXiv | 2026-11-17 | [Project](https://nvidia-isaac.github.io/isaac-rlpt/lorn/) |  |
| [**Cooperative Multi-Agent Vision-Language-Action Models via Reinforced Fine Tuning**](https://arxiv.org/abs/2609.36588) | arXiv | 2026-09-29 | - |  |
| [**SeeQ: Training Generalist Value Functions for Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2609.22085) | arXiv | 2026-09-18 | ![Star](https://img.shields.io/github/stars/saksham002/generalist-value-functions?style=social&label=Star) [GitHub](https://github.com/saksham002/generalist-value-functions) |  |
| [**VLA-Precision: Asymmetric Co-Bootstrapping for Efficient Real-World Online RL of Vision-Language-Action Models**](https://arxiv.org/abs/2609.04355) | arXiv | 2026-09-03 | ![Star](https://img.shields.io/github/stars/scy-v/VLA-Precision?style=social&label=Star) [GitHub](https://github.com/scy-v/VLA-Precision) |  |
| [**CounterAlign: Counterfactual Supervision for Vision-Language-Action Models**](https://arxiv.org/abs/2608.21740) | arXiv | 2026-08-22 | [Project](https://counteralign.airoa.io/) |  |
| [**RL<sup>2</sup>-VLA: Adaptive RL Latent Compositional Steering with Test-Time Scaling for Vision-Language-Action Models**](https://arxiv.org/abs/2607.26991) | arXiv | 2026-07-29 | ![Star](https://img.shields.io/github/stars/marmotlab/RL2-VLA?style=social&label=Star) [GitHub](https://github.com/marmotlab/RL2-VLA) |  |
| [**ExToken: Structured Exploration for Efficient Vision-Language-Action Reinforcement Fine-tuning**](https://arxiv.org/abs/2607.12931) | arXiv | 2026-07-14 | - |  |
| [**Robo-ValueRL: Reliable Value Estimation for Offline-to-Online Reinforcement Learning**](https://arxiv.org/abs/2607.09866) | arXiv | 2026-07-10 | ![Star](https://img.shields.io/github/stars/Open-X-Humanoid/Robo-ValueRL?style=social&label=Star) [GitHub](https://github.com/Open-X-Humanoid/Robo-ValueRL) |  |
| [**WorldSample: Closed-loop Real-robot RL with World Modelling**](https://arxiv.org/abs/2607.02431) | arXiv | 2026-07-02 | [Project](https://xxreinsno.github.io/worldsample/) |  |
| [**Freeform Preference Learning for Robotic Manipulation**](https://arxiv.org/abs/2606.32027) | arXiv | 2026-06-30 | ![Star](https://img.shields.io/github/stars/freeform-pl/fpl?style=social&label=Star) [GitHub](https://github.com/freeform-pl/fpl) |  |
| [**Adapting Generalist Robot Policies with Semantic Reinforcement Learning**](https://arxiv.org/abs/2606.31958) | arXiv | 2026-06-30 | [Project](https://semantic-action-rl.github.io/) |  |
| [**dVLA-RL: Reinforcement Learning over Denoising Trajectories for Discrete Diffusion Vision-Language-Action Models**](https://arxiv.org/abs/2606.23623) | arXiv | 2026-06-22 | - |  |
| [**Object-Centric Residual RL for Zero-Shot Sim-to-Real VLA Enhancement**](https://arxiv.org/abs/2606.18953) | arXiv | 2026-06-17 | [Project](https://www.microsoft.com/en-us/research/articles/object-centric-residual-rl/) |  |
| [**Hierarchical Advantage Weighting for Online RL Fine-Tuning of VLAs from Sparse Episode Outcomes**](https://arxiv.org/abs/2606.17043) | arXiv | 2026-06-15 | ![Star](https://img.shields.io/github/stars/ACERobotics-VLA/HABC?style=social&label=Star) [GitHub](https://github.com/ACERobotics-VLA/HABC) |  |
| [**Elastic Queries Reinforcement Learning: Self-Aware Policy Execution for VLA Models**](https://arxiv.org/abs/2606.14375) | arXiv | 2026-06-12 | - |  |
| [**Feat2Go: Visual Feature-Grounded Value Estimation for Embodied Reinforcement Learning**](https://arxiv.org/abs/2605.30795) | arXiv | 2026-05-29 | - |  |
| [**EXPO-FT: Sample-Efficient Reinforcement Learning Finetuning for Vision-Language-Action Models**](https://arxiv.org/abs/2605.25477) | arXiv | 2026-05-25| ![Star](https://img.shields.io/github/stars/pd-perry/expo-ft?style=social&label=Star) [GitHub](https://github.com/pd-perry/expo-ft) |  |
| [**PAPO-VLA: Planning-Aware Policy Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2605.19580) | arXiv | 2026-05-19 | - |  |
| [**What to Ignore, What to React: Visually Robust RL Fine-Tuning of VLA Models**](https://arxiv.org/abs/2605.13105) | arXiv | 2026-05-13 | - |  |
| [**Unified Noise Steering for Efficient Human-Guided VLA Adaptation**](https://arxiv.org/abs/2605.10821) | arXiv | 2026-05-11 | - |  |
| [**Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2612.12304) | NeurIPS 2026 | 2026-12-08 | ![Star](https://img.shields.io/github/stars/VISION-SJTU/EXPLORE?style=social&label=Star) [GitHub](https://github.com/VISION-SJTU/EXPLORE) |  |
| [**OGPO: Offline Goal-conditioned Policy Optimization for Recoverable Vision-Language-Action Models**](https://arxiv.org/abs/2610.12914) | NeurIPS 2026 | 2026-10-09 | - |  |
| [**Learning while Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies**](https://arxiv.org/abs/2605.00416) | arXiv | 2026-05-01 | [Project](https://finch.agibot.com/research/lwd) |  |
| [**LaST-R1: Reinforcing Action via Adaptive Physical Latent Reasoning for VLA Models**](https://arxiv.org/abs/2604.28192) | arXiv | 2026-04-30 | [Project](https://siriyep.github.io/last-r1/) |  |
| [**PRTS: A Primitive Reasoning and Tasking System via Contrastive Representations**](https://arxiv.org/abs/2604.27472) | arXiv | 2026-04-30 | ![Star](https://img.shields.io/github/stars/TeleHuman/PRTS?style=social&label=Star) [GitHub](https://github.com/TeleHuman/PRTS) |  |
| [**RL Token: Bootstrapping Online RL with Vision-Language-Action Models**](https://arxiv.org/abs/2604.23073) | arXiv | 2026-04-24 | [Project](https://www.pi.website/research/rlt) |  |
| [**OmniVLA-RL: A Vision-Language-Action Model with Spatial Understanding and Online RL**](https://arxiv.org/abs/2604.17706) | arXiv | 2026-04-20 | - |  |
| [**Jump-Start Reinforcement Learning with Vision-Language-Action Regularization**](https://arxiv.org/abs/2604.13733) | ICRAW 2026 | 2026-04-15 | - |  |
| [**VLA-OPD: Bridging Offline SFT and Online RL for Vision-Language-Action Models via On-Policy Distillation**](https://arxiv.org/abs/2603.26666) | arXiv | 2026-03-27 | [Project](https://irpn-lab.github.io/VLA-OPD/) |  |
| [**AcceRL: A Distributed Asynchronous Reinforcement Learning and World Model Framework for Vision-Language-Action Models**](https://arxiv.org/abs/2603.18464) | arXiv | 2026-03-19 | ![Star](https://img.shields.io/github/stars/distanceLu/AcceRL?style=social&label=Star) [GitHub](https://github.com/distanceLu/AcceRL) |  |
| [**SmoothVLA: Aligning Vision-Language-Action Models with Physical Constraints via Intrinsic Smoothness Optimization**](https://arxiv.org/abs/2603.13925) | arXiv | 2026-03-14 | - |  |
| [**NS-VLA: Towards Neuro-Symbolic Vision-Language-Action Models**](https://arxiv.org/abs/2603.09542) | arXiv | 2026-03-10 | ![Star](https://img.shields.io/github/stars/Zuzuzzy/NS-VLA?style=social&label=Star) [GitHub](https://github.com/Zuzuzzy/NS-VLA) |  |
| [**π-StepNFT: Wider Space Needs Finer Steps in Online RL for Flow-based VLAs**](https://arxiv.org/abs/2603.02083) | arXiv | 2026-03-02 | ![Star](https://img.shields.io/github/stars/wangst0181/pi-StepNFT?style=social&label=Star) [GitHub](https://github.com/wangst0181/pi-StepNFT) |  |
| [**PolicyTrim: Boosting Intrinsic Policy Efficiency of Vision-Language-Action Models**](https://arxiv.org/abs/2606.22540) | ECCV 2026 | 2026-06-21 | ![Star](https://img.shields.io/github/stars/INCEPTIONwang/PolicyTrim?style=social&label=Star) [GitHub](https://github.com/INCEPTIONwang/PolicyTrim) |  |
| [**IG-RFT: An Interaction-Guided RL Framework for VLA Models in Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2602.20715) | arXiv | 2026-02-24 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) |  |
| [**Beyond Imitation: Reinforcement Learning-Based Sim-Real Co-Training for VLA Models**](https://arxiv.org/abs/2602.12628) | arXiv | 2026-02-13 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) |  |
| [**IG-RFT: An Interaction-Guided RL Framework for VLA Models in Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2602.20715) | arXiv | 2026-02-24 | - |  |
| [**TwinRL-VLA: Digital Twin-Driven Reinforcement Learning for Real-World Robotic Manipulation**](https://arxiv.org/abs/2602.09023) | arXiv | 2026-02-09 | [Project](https://sites.google.com/view/twinrl/twinrl) |  |
| [**RL-VLA<sup>3</sup>: Reinforcement Learning VLA Accelerating via Full Asynchronism**](https://arxiv.org/abs/2602.05765) | arXiv | 2026-02-05 | - |  |
| [**World-Gymnast: Training Robots with Reinforcement Learning in a World Model**](https://arxiv.org/abs/2602.02454) | ICLRW 2026 | 2026-02-02 | ![Star](https://img.shields.io/github/stars/world-gymnast/world-gymnast?style=social&label=Star) [GitHub](https://github.com/world-gymnast/world-gymnast) |  |
| [**DyGRO-VLA: Cross-Task Scaling of Vision-Language-Action Models via Dynamic Grouped Residual Optimization**](https://arxiv.org/abs/2605.17486) | ICML 2026 | 2026-05-17 | - |  |
| [**SA-VLA: Spatially-Aware Flow-Matching for Vision-Language-Action Reinforcement Learning**](https://arxiv.org/abs/2602.00743) | arXiv | 2026-01-31 | ![Star](https://img.shields.io/github/stars/TwSphinx54/SA-VLA?style=social&label=Star) [GitHub](https://github.com/TwSphinx54/SA-VLA) |  |
| [**On-the-Fly VLA Adaptation via Test-Time Reinforcement Learning**](https://arxiv.org/abs/2601.06748) | arXiv | 2026-01-13 | - |  |
| [**STARE-VLA: Progressive Stage-Aware Reinforcement for Fine-Tuning Vision-Language-Action Models**](https://arxiv.org/abs/2512.05107) | arXiv | 2025-12-04 | [Project](https://sites.google.com/view/starevla) |  |
| [**SOP: A Scalable Online Post-Training System for Vision-Language-Action Models**](https://arxiv.org/abs/2601.03044) | arXiv | 2026-01-06 | [Project](https://www.agibot.com/research/sop) |  |
| [**GR-RL: Going Dexterous and Precise for Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2512.01801) | arXiv | 2025-12-01 | [Project](https://seed.bytedance.com/zh/gr_rl) |  |
| [**Reinforcing Action Policies by Prophesying**](https://arxiv.org/abs/2511.20633) | arXiv | 2025-11-25 | [Project](https://logosroboticsgroup.github.io/ProphRL/) |  |
| [**Discover, Learn, and Reinforce: Scaling Vision-Language-Action Pretraining with Diverse RL-Generated Trajectories**](https://arxiv.org/abs/2511.19528) | arXiv | 2025-11-24 | - |  |
| [**SRPO: Self-Referential Policy Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2511.15605) | arXiv | 2025-11-19 | ![Star](https://img.shields.io/github/stars/sii-research/siiRL?style=social&label=Star) [GitHub](https://github.com/sii-research/siiRL) |  |
| [**π<sup>*</sup><sub>0.6</sub>: a VLA That Learns From Experience**](https://arxiv.org/abs/2511.14759) | arXiv | 2025-11-18 | [Project](https://www.pi.website/blog/pistar06) |  |
| [**NORA-1.5: A Vision-Language-Action Model Trained using World Model- and Action-based Preference Rewards**](https://arxiv.org/abs/2511.14659) | arXiv | 2025-11-18 | ![Star](https://img.shields.io/github/stars/declare-lab/nora-1.5?style=social&label=Star) [GitHub](https://github.com/declare-lab/nora-1.5) |  |
| [**Self-Improving Vision-Language-Action Models with Data Generation via Residual RL**](https://arxiv.org/abs/2511.00091) | ICLR 2026 | 2025-10-30 | [Project](https://www.wenlixiao.com/self-improve-VLA-PLD) |  |
| [**π<sub>RL</sub>: Online RL Fine-tuning for Flow-based Vision-Language-Action Models**](https://arxiv.org/abs/2510.25889) | arXiv | 2025-10-29 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) |  |
| [**Reinforcement Fine-Tuning of Flow-Matching Policies for Vision-Language-Action Models**](https://arxiv.org/abs/2510.09976) | ICRA 2026 | 2025-10-11 | - |  |
| [**RLinf-VLA: A Unified and Efficient Framework for VLA+RL Training**](https://arxiv.org/abs/2510.06710) | RSS 2026 | 2025-10-08 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) |  |
| [**VLA-R1: Enhancing Reasoning in Vision-Language-Action Models**](https://arxiv.org/abs/2510.01623) | arXiv | 2025-10-02 | ![Star](https://img.shields.io/github/stars/GigaAI-research/VLA-R1?style=social&label=Star) [GitHub](https://github.com/GigaAI-research/VLA-R1) |  |
| [**VLA-RFT: Vision-Language-Action Reinforcement Fine-tuning with Verified Rewards in World Simulators**](https://arxiv.org/abs/2510.00406) | arXiv | 2025-10-01 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/VLA-RFT?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/VLA-RFT) |  |
| [**VLA Model Post-Training via Action-Chunked PPO and Self Behavior Cloning**](https://arxiv.org/abs/2509.25718) | arXiv | 2025-09-30 | - |  |
| [**World-Env: Leveraging World Model as a Virtual Environment for VLA Post-Training**](https://arxiv.org/abs/2509.24948) | arXiv | 2025-09-29 | - |  |
| [**Emergent World Representations in OpenVLA**](https://arxiv.org/abs/2509.24559) | arXiv | 2025-09-29 | ![Star](https://img.shields.io/github/stars/FlexCode29/reproducibility-emergent-world-model-openvla?style=social&label=Star) [GitHub](https://github.com/FlexCode29/reproducibility-emergent-world-model-openvla) |  |
| [**Beyond Human Demonstrations: Diffusion-Based Reinforcement Learning to Generate Data for VLA Training**](https://arxiv.org/abs/2509.19752) | arXiv | 2025-09-24 | - |  |
| [**Dual-Actor Fine-Tuning of VLA Models: A Talk-and-Tweak Human-in-the-Loop Approach**](https://arxiv.org/abs/2509.13774) | arXiv | 2025-09-17 | [Project](https://sites.google.com/view/hil-daft/) |  |
| [**SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning**](https://arxiv.org/abs/2509.09674) | ICLR 2026 | 2025-09-16 | ![Star](https://img.shields.io/github/stars/PRIME-RL/SimpleVLA-RL?style=social&label=Star) [GitHub](https://github.com/PRIME-RL/SimpleVLA-RL) |  |
| [**Balancing Signal and Variance: Adaptive Offline RL Post-Training for VLA Flow Models**](https://arxiv.org/abs/2509.04063) | AAAI 2026 | 2025-09-04 | - |  |
| [**CO-RFT: Efficient Fine-Tuning of Vision-Language-Action Models through Chunked Offline Reinforcement Learning**](https://arxiv.org/abs/2508.02219) | arXiv | 2025-08-04 | - |  |
| [**ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning**](https://arxiv.org/abs/2507.16815) | NeurIPS 2025 | 2025-07-22 | [Project](https://jasper0314-huang.github.io/thinkact-vla/) | |
| [**RLRC: Reinforcement Learning-based Recovery for Compressed Vision-Language-Action Models**](https://arxiv.org/abs/2506.17639) | RA-L 2026 | 2025-06-21 | [Project](https://rlrc-vla.github.io/) | |
| [**TGRPO: Fine-tuning Vision-Language-Action Model via Trajectory-wise Group Relative Policy Optimization**](https://arxiv.org/abs/2506.08440) | arXiv | 2025-06-10 | ![Star](https://img.shields.io/github/stars/hahans/TGRPO?style=social&label=Star) [GitHub](https://github.com/hahans/TGRPO) | |
| [**VLA-RL: Towards Masterful and General Robotic Manipulation with Scalable Reinforcement Learning**](https://arxiv.org/abs/2505.18719) | arXiv | 2025-05-24 | ![Star](https://img.shields.io/github/stars/GuanxingLu/vlarl?style=social&label=Star) [GitHub](https://github.com/GuanxingLu/vlarl) | |
| [RIPT-VLA: **Interactive Post-Training for Vision-Language-Action Models**](https://arxiv.org/abs/2505.17016) | arXiv | 2025-05-22 | ![Star](https://img.shields.io/github/stars/Ariostgx/ript-vla?style=social&label=Star) [GitHub](https://github.com/Ariostgx/ript-vla) |  |
| [**ManipLVM-R1: Reinforcement Learning for Reasoning in Embodied Manipulation with Large Vision-Language Models**](https://arxiv.org/abs/2505.16517) | AAAI 2026 | 2025-05-22 | - | |
| [**Incentivizing Multimodal Reasoning in Large Models for Direct Robot Manipulation**](https://arxiv.org/abs/2505.12744) | arXiv | 2025-05-19 | - | |
| [**What Can RL Bring to VLA Generalization? An Empirical Study**](https://arxiv.org/abs/2505.19789) | NeurIPS 2025 | 2025-05-26 | ![Star](https://img.shields.io/github/stars/gen-robot/RL4VLA?style=social&label=Star) [GitHub](https://github.com/gen-robot/RL4VLA) |  |
| [**ConRFT: A Reinforced Fine-tuning Method for VLA Models via Consistency Policy**](https://arxiv.org/abs/2502.05450) | RSS 2025 | 2025-02-08 | ![Star](https://img.shields.io/github/stars/cccedric/conrft?style=social&label=Star) [GitHub](https://github.com/cccedric/conrft) |  |
| [**RLDG: Robotic Generalist Policy Distillation via Reinforcement Learning**](https://arxiv.org/abs/2412.09858) | RSS 2025 | 2024-12-13 | [Project](https://generalist-distillation.github.io/) |  |
| [**Improving Vision-Language-Action Model with Online Reinforcement Learning**](https://arxiv.org/abs/2501.16664) | ICRA 2025 | 2025-01-28 | - |  |
| [V-GPS: **Steering Your Generalists: Improving Robotic Foundation Models via Value Guidance**](https://arxiv.org/abs/2410.13816) | CoRL 2024 | 2024-10-17 | [Project](https://nakamotoo.github.io/V-GPS/index.html) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Latent Learning
| Title | Venue | Date | Code |
|:--------|:--------:|:--------:|:--------:|
| _Latent Action_ |
| [**A Generalist via Latent Act  ions for Real-World Robot Manipulation**](https://arxiv.org/abs/2612.18079) | arXiv | 2026-12-11 | - |
| [**LAXE: Learning a Unified Latent Action Space across Embodiments**](https://arxiv.org/abs/2612.17745) | arXiv | 2026-12-10 | ![Star](https://img.shields.io/github/stars/facebookresearch/laxe?style=social&label=Star) [GitHub](https://github.com/facebookresearch/laxe) |
| [**Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models**](https://arxiv.org/abs/2612.16972) | arXiv | 2026-12-10 | - |
| [**Learning Latent Skills for Hierarchical World Models**](https://arxiv.org/abs/2612.16244) | arXiv | 2026-12-10 | [Project](https://latent-skills-hwm.github.io/) |
| [**FreshVLA: Frequency-Regularized Time Scale Hierarchical Latent Actions for Vision-Language-Action Models**](https://arxiv.org/abs/2611.33635) | arXiv | 2026-11-25 | ![Star](https://img.shields.io/github/stars/FreshVLA/FreshVLA?style=social&label=Star) [GitHub](https://github.com/FreshVLA/FreshVLA) |
| [**ThinkWorld: World Imagination Reinforces Chain-of-Dynamics Reasoning**](https://arxiv.org/abs/2610.37666) | arXiv | 2026-10-27 | [Project](https://thinkworld-project.github.io/) |
| [**World Action Learning via Interaction-Centric Spectral Latent Guidance**](https://arxiv.org/abs/2610.03607) | arXiv | 2026-10-02 | [Project](https://mikuz12.github.io/wing/) |
| [**WLA<sup>3</sup>: World Latent Action Modeling for Semantics, Dynamics, and Kinematics**](https://arxiv.org/abs/2609.15870) | arXiv | 2026-09-14 | [Project](https://wla-3.github.io/) |
| [**Reconstructing Is Not Acting: Action-Centric Latent Dynamics Modeling**](https://arxiv.org/abs/2609.15189) | arXiv | 2026-09-14 | ![Star](https://img.shields.io/github/stars/DingjieFu/ACT-LAM?style=social&label=Star) [GitHub](https://github.com/DingjieFu/ACT-LAM) |
| [**What Matters for Latent Actions in Robot Learning**](https://arxiv.org/abs/2608.19613) | arXiv | 2026-08-20 | ![Star](https://img.shields.io/github/stars/XizoB/What-Matters-for-Latent-Actions-in-Robot-Learning?style=social&label=Star) [GitHub](https://github.com/XizoB/What-Matters-for-Latent-Actions-in-Robot-Learning) |
| [**JoyAI-RA 0.5: Scaling Robot Manipulation Learning via Dual Action Alignment**](https://arxiv.org/abs/2608.05674) | arXiv | 2026-08-06 | [Project](https://joyai-ra-05.github.io/) |
| [**Causally Debiased Latent Action Model for Embodied Action Conditioned World Models**](https://arxiv.org/abs/2607.09185) | arXiv | 2026-07-10 | ![Star](https://img.shields.io/github/stars/yufanwei/CD-LAM?style=social&label=Star) [GitHub](https://github.com/yufanwei/CD-LAM) |
| [**Co-VLA: Coordination-Aware Structured Action Modeling for Dual-Arm Vision-Language-Action Systems**](https://arxiv.org/abs/2606.20285) | arXiv | 2026-06-18 | - |
| [**Motion-Focused Latent Action Enables Cross-Embodiment VLA Training from Human EgoVideos**](https://arxiv.org/abs/2606.18955) | IROS 2026 | 2026-06-17 | - |
| [**LARA: Latent Action Representation Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2606.07100) | ICML 2026 | 2026-06-05 | ![Star](https://img.shields.io/github/stars/lmy1001/LARA?style=social&label=Star) [GitHub](https://github.com/lmy1001/LARA) |
| [**RotVLA: Rotational Latent Action for Vision-Language-Action Model**](https://arxiv.org/abs/2605.13403) | arXiv | 2026-05-13 | ![Star](https://img.shields.io/github/stars/qiweili00/RotVLA?style=social&label=Star) [GitHub](https://github.com/qiweili00/RotVLA) |
| [**From Imagined Futures to Executable Actions: Mixture of Latent Actions for Robot Manipulation**](https://arxiv.org/abs/2605.12167) | ICML 2026 | 2026-05-12 | ![Star](https://img.shields.io/github/stars/LogosRoboticsGroup/MoLA?style=social&label=Star) [GitHub](https://github.com/LogosRoboticsGroup/MoLA) |
| [**ALAM: Algebraically Consistent Latent Action Model for Vision-Language-Action Models**](https://arxiv.org/abs/2605.10819) | arXiv | 2026-05-11 | - |
| [**From Pixels to Tokens: A Systematic Study of Latent Action Supervision for Vision-Language-Action Models**](https://arxiv.org/abs/2605.04678) | ICML 2026 | 2026-05-06 | ![Star](https://img.shields.io/github/stars/RUCKBReasoning/From_Pixels_to_Tokens?style=social&label=Star) [GitHub](https://github.com/RUCKBReasoning/From_Pixels_to_Tokens) |
| [**LaDA: Language-Grounded Decoupled Action Representation for Robotic Manipulation**](https://arxiv.org/abs/2603.12967) | CVPR 2026 | 2026-03-13 | - |
| [**Joint-Aligned Latent Action: Towards Scalable VLA Pretraining in the Wild**](https://arxiv.org/abs/2602.21736) | CVPR 2026 | 2026-02-25 | [Project](https://research.beingbeyond.com/jala) |
| [**MVP-LAM: Learning Action-Centric Latent Action via Cross-Viewpoint Reconstruction**](https://arxiv.org/abs/2602.03668) | ICML 2026 | 2026-02-03 | - |
| [**ConLA: Contrastive Latent Action Learning from Human Videos for Robotic Manipulation**](https://arxiv.org/abs/2602.00557) | arXiv | 2026-01-31 | ![Star](https://img.shields.io/github/stars/WeishengDAI/ConLA?style=social&label=Star) [GitHub](https://github.com/WeishengDAI/ConLA) |
| [**Vision-Language Models Unlock Task-Centric Latent Actions**](https://arxiv.org/abs/2601.22714) | arXiv | 2026-01-30 | - |
| [**CARE: Multi-Task Pretraining for Latent Continuous Action Representation in Robot Control**](https://arxiv.org/abs/2601.22467) | ICASSP 2026 | 2026-01-30 | - |
| [**CLAP: Contrastive Latent Action Pretraining for Learning Vision-Language-Action Models from Human Videos**](https://arxiv.org/abs/2601.04061) | arXiv | 2026-01-07 | [Project](https://lin-shan.com/CLAP/) |
| [**LoLA: Long Horizon Latent Action Learning for General Robot Manipulation**](https://arxiv.org/abs/2512.20166) | arXiv | 2025-12-23 | - |
| [**LatBot: Distilling Universal Latent Actions for Vision-Language-Action Models**](https://arxiv.org/abs/2511.23034) | arXiv | 2025-11-28 | [Project](https://mm-robot.github.io/distill_latent_action/) |
| [**ViPRA: Video Prediction for Robot Actions**](https://arxiv.org/abs/2511.07732) | NeurIPS 2025 | 2025-11-11 | ![Star](https://img.shields.io/github/stars/sroutray/vipra?style=social&label=Star) [GitHub](https://github.com/sroutray/vipra) |
| [**iFlyBot-VLA Technical Report**](https://arxiv.org/abs/2511.01914) | arXiv | 2025-11-01 | [Project](https://xuwenjie401.github.io/iFlyBot-VLA.github.io/) |
| [**villa-X: Enhancing Latent Action Modeling in Vision-Language-Action Models**](https://arxiv.org/abs/2507.23682) | ICLR 2026 | 2025-07-31 | ![Star](https://img.shields.io/github/stars/microsoft/villa-x?style=social&label=Star) [GitHub](https://github.com/microsoft/villa-x) |
| [**VQ-VLA: Improving Vision-Language-Action Models via Scaling Vector-Quantized Action Tokenizers**](https://arxiv.org/abs/2507.01016) | ICCV 2025 | 2025-07-01 | ![Star](https://img.shields.io/github/stars/xiaoxiao0406/VQ-VLA?style=social&label=Star) [GitHub](https://github.com/xiaoxiao0406/VQ-VLA) |
| [**UniVLA: Learning to Act Anywhere with Task-centric Latent Actions**](https://www.arxiv.org/abs/2505.06111) | RSS 2025 | 2025-05-09 | ![Star](https://img.shields.io/github/stars/OpenDriveLab/UniVLA?style=social&label=Star) [GitHub](https://github.com/OpenDriveLab/UniVLA) |
| [**QueST: Self-Supervised Skill Abstractions for Learning Continuous Control**](https://arxiv.org/abs/2407.15840) | NeurIPS 2024 | 2024-07-22 | ![Star](https://img.shields.io/github/stars/pairlab/QueST?style=social&label=Star) [GitHub](https://github.com/pairlab/QueST) |
| _Latent Reasoning_ |
| [**LaST1.0: A Unified Latent World-Action Model with Control-Centric SpatioTemporal Reasoning**](https://arxiv.org/abs/2611.23974) | arXiv | 2026-11-18 | - |
| [**LaST0.5: A Generalist World Action Model with Interaction-Centric Latent Reasoning**](https://arxiv.org/abs/2611.14048) | arXiv | 2026-11-10 | - |
| [**Physical Words: A Vocabulary for Structuring Latent Reasoning in Robot Manipulation**](https://arxiv.org/abs/2610.26854) | arXiv | 2026-10-19 | [Project](https://nvidia-isaac.github.io/video_to_data/physicalword/) |
| [**TacitVLA: Reasoning Vision-Language-Action Models Without Reasoning Latency**](https://arxiv.org/abs/2610.17540) | arXiv | 2026-10-13 | [Project](https://tacitvla.github.io/) |
| [**AR-WAM: A Visual-Conditioned Agent-Ready World Action Model for Robotic Manipulation**](https://arxiv.org/abs/2609.23578) | arXiv | 2026-09-20 | ![Star](https://img.shields.io/github/stars/AR-WAM/AR-WAM?style=social&label=Star) [GitHub](https://github.com/AR-WAM/AR-WAM) |
| [**Recompose and Refine Latent Reasoning Flows for Vision-Language-Action Models**](https://arxiv.org/abs/2610.12090) | arXiv | 2026-10-08 | - |
| [**Uni-LaDiR: Latent Diffusion Unifies Multimodal Reasoning**](https://arxiv.org/abs/2609.19878) | arXiv | 2026-09-17 | - |
| [**Decoupling Intention from Trajectory: A Representational Deduction Framework for World Action Models**](https://arxiv.org/abs/2608.06994) | arXiv | 2026-08-07 | [Project](https://pilot-wam-2026.github.io/) |
| [**LiLa-WAM: Lightweight Latent Reasoning World-Action Model for Robotic Manipulation**](https://arxiv.org/abs/2608.03701) | arXiv | 2026-08-04 | ![Star](https://img.shields.io/github/stars/teee000/LiLa-WAM?style=social&label=Star) [GitHub](https://github.com/teee000/LiLa-WAM) |
| [**LaST-HD: Learning Latent Physical Reasoning from Scalable Human Data for Robot Manipulation**](https://arxiv.org/abs/2606.23685) | arXiv | 2026-06-22 | [Project](https://siriyep.github.io/last-hd-project-page/) |
| [**PearlVLA: Progressive Embodied Action-Plan Refinement in Latent Space**](https://arxiv.org/abs/2606.17924) | arXiv | 2026-06-16 | - |
| [**Think Less, Act Early: Reinforced Latent Reasoning with Early Exit in Vision-Language-Action Models**](https://arxiv.org/abs/2606.15099) | ICML 2026 | 2026-06-13 | - |
| [**MPCoT: Reward-Guided Multi-Path Latent Reasoning for Test-Time Scalable Vision-Language-Action**](https://arxiv.org/abs/2606.06245) | arXiv | 2026-06-04 | ![Star](https://img.shields.io/github/stars/EDGSCOUT/MPCoT?style=social&label=Star) [GitHub](https://github.com/EDGSCOUT/MPCoT) |
| [**Latent Reasoning VLA: Latent Thinking and Prediction for Vision-Language-Action Models**](https://arxiv.org/abs/2602.01166) | ICML 2026 | 2026-02-01 | ![Star](https://img.shields.io/github/stars/LoveJu1y/LaRA-VLA?style=social&label=Star) [GitHub](https://github.com/LoveJu1y/LaRA-VLA) |
| [**Fast-ThinkAct: Efficient Vision-Language-Action Reasoning via Verbalizable Latent Planning**](https://arxiv.org/abs/2601.09708) | CVPR 2026 | 2026-01-14 | [Project](https://jasper0314-huang.github.io/fast-thinkact/) |
| _Latent Steering_ |
| [**Multi-Dimensional Featurizers Yield Fine-Grained Steering and Data Shaping in Robot Foundation Models**](https://arxiv.org/abs/2610.20767) | arXiv | 2026-10-14 | ![Star](https://img.shields.io/github/stars/goodfire-ai/robotics_multi_dimensional?style=social&label=Star) [GitHub](https://github.com/goodfire-ai/robotics_multi_dimensional) |
| [**RoboIRS: Inference-Time Internal Representation Steering for Generalist Robot Policies**](https://arxiv.org/abs/2610.04681) | arXiv | 2026-10-03 | [Project](https://rollingoat.github.io/roboirs/) |
| [**DiMaS: Distribution Matching for Steering Vision-Language-Action Models**](https://arxiv.org/abs/2607.14280) | arXiv | 2026-07-15 | ![Star](https://img.shields.io/github/stars/pegah-kh/dimas?style=social&label=Star) [GitHub](https://github.com/pegah-kh/dimas) |
| [**Align-Then-stEer: Adapting the Vision-Language Action Models through Unified Latent Guidance**](https://arxiv.org/abs/2509.02055) | ICLR 2026 | 2025-09-02 | ![Star](https://img.shields.io/github/stars/TeleHuman/Align-Then-Steer?style=social&label=Star) [GitHub](https://github.com/TeleHuman/Align-Then-Steer) |
| _Latent World Modeling_ |
| [**Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation**](https://arxiv.org/abs/2612.06836) | arXiv | 2026-12-04 | - |
| [**Elucidating the Design Space of End-to-end Latent Representation Learning in World Action Models**](https://arxiv.org/abs/2611.41351) | arXiv | 2026-11-30 | [Project](https://e2ewam.github.io/) |
| [**WAVE-0: Bridging VLA Policies and WAMs with Lightweight Latent Future Prediction**](https://arxiv.org/abs/2610.18568) | arXiv | 2026-10-13 | ![Star](https://img.shields.io/github/stars/AutoLab-SAI-SJTU/WAVE-0?style=social&label=Star) [GitHub](https://github.com/AutoLab-SAI-SJTU/WAVE-0) |
| [**WAVE-0: Bridging VLA Policies and WAMs with Lightweight Latent Future Prediction**](https://arxiv.org/abs/2610.18568) | arXiv | 2026-10-13 | ![Star](https://img.shields.io/github/stars/AutoLab-SAI-SJTU/WAVE-0?style=social&label=Star) [GitHub](https://github.com/AutoLab-SAI-SJTU/WAVE-0) |
| [**Commit While Futures Agree: Consequence-Aware Adaptive Action Chunking for Robot Manipulation**](https://arxiv.org/abs/2610.07949) | arXiv | 2026-10-06 | - |
| [**LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies**](https://arxiv.org/abs/2606.15768) | arXiv | 2026-06-14 | - |
| [**RepWAM: World Action Modeling with Representation Visual-Action Tokenizers**](https://arxiv.org/abs/2606.13674) | arXiv | 2026-06-11 | ![Star](https://img.shields.io/github/stars/wdrink/RepWAM?style=social&label=Star) [GitHub](https://github.com/wdrink/RepWAM) |
| [**FutureVLA: Joint Visuomotor Prediction for Vision-Language-Action Model**](https://arxiv.org/abs/2603.10712) | arXiv | 2026-03-11 | - |
| [**LDA-1B: Scaling Latent Dynamics Action Model via Universal Embodied Data Ingestion**](https://arxiv.org/abs/2602.12215) | RSS 2026 | 2026-02-12 | ![Star](https://img.shields.io/github/stars/jiangranlv/LDA-1B?style=social&label=Star) [GitHub](https://github.com/jiangranlv/LDA-1B) |
| [**JEPA-VLA: Video Predictive Embedding is Needed for VLA Models**](https://arxiv.org/abs/2602.11832) | arXiv | 2026-02-12 | - |
| [**VLA-JEPA: Enhancing Vision-Language-Action Model with Latent World Model**](https://arxiv.org/abs/2602.10098) | ECCV 2026 | 2026-02-10 | ![Star](https://img.shields.io/github/stars/ginwind/VLA-JEPA?style=social&label=Star) [GitHub](https://github.com/ginwind/VLA-JEPA) |
| [**Chain of World: World Model Thinking in Latent Motion**](https://arxiv.org/abs/2603.03195) | CVPR 2026 | 2026-03-03 | ![Star](https://img.shields.io/github/stars/fx-hit/CoWVLA?style=social&label=Star) [GitHub](https://github.com/fx-hit/CoWVLA) |
| _Latent Memory_ |
| [**S<sup>2</sup>Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models**](https://arxiv.org/abs/2612.06133) | arXiv | 2026-12-03 | [Project](https://jiahangbai.github.io/S2Mem/) |
| [**RMR-VLA: Recurrent Memory Reasoning for Vision-Language-Action Models**](https://arxiv.org/abs/2611.30145) | arXiv | 2026-11-23 | - |
| [**Vision-Language-Delta-Action: Learning Compact Deltas as Actionable Transition Interfaces for Robotic Manipulation**](https://arxiv.org/abs/2610.25874) | arXiv | 2026-10-19 | ![Star](https://img.shields.io/github/stars/baidu-baige/LoongForge?style=social&label=Star) [GitHub](https://github.com/baidu-baige/LoongForge/tree/master/cookbook/loongforge-vlda) |
| [**EvoMem-VLA: State-Evolution Memory for Long-Horizon Robot Manipulation**](https://arxiv.org/abs/2610.05418) | arXiv | 2026-10-04 | ![Star](https://img.shields.io/github/stars/YuhengNa/EvoMem-VLA-Code?style=social&label=Star) [GitHub](https://github.com/YuhengNa/EvoMem-VLA-Code) |
| [**ActMem-VLA: Action-History Memory with Dual-Expert Denoising for Long-Horizon Vision-Language-Action Policies**](https://arxiv.org/abs/2609.37307) | arXiv | 2026-09-29 | - |
| [**Dual Latent Memory in Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2607.07608) | arXiv | 2026-07-08 | ![Star](https://img.shields.io/github/stars/quhongyu/LaMem-VLA?style=social&label=Star) [GitHub](https://github.com/quhongyu/LaMem-VLA) |
| [**ReMem-VLA: Empowering Vision-Language-Action Model with Memory via Dual-Level Recurrent Queries**](https://arxiv.org/abs/2603.12942) | arXiv | 2026-03-13 | - |
| [**Recursive Belief Vision Language Action Models**](https://arxiv.org/abs/2602.20659) | arXiv | 2026-02-24 | - |
| [**MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2508.19236) | ICLR 2026 | 2025-08-26 | [Project](https://shihao1895.github.io/MemoryVLA/) |
| _Latent Representation_ |
| [**Reasoning as a Distribution: Generative Plan Latents for Vision-Language-Action Models**](https://arxiv.org/abs/2610.28166) | arXiv | 2026-10-20 | [Project](https://matcercola18.github.io/reasoning-as-a-distribution/) |
| [**IronMan: Information-Constrained Video-Action Learning for Robot Manipulation**](https://arxiv.org/abs/2610.07961) | arXiv | 2026-10-06 | [Project](https://youngsoul0731.github.io/ironman-project-page/) |
| [**Learning to Move Before Learning to Do: Task-Agnostic pretraining for VLAs**](https://arxiv.org/abs/2607.02466) | ICML 2026 | 2026-07-02 | ![Star](https://img.shields.io/github/stars/sjh0354/Task-Agnostic-Pretrain?style=social&label=Star) [GitHub](https://github.com/sjh0354/Task-Agnostic-Pretrain) |
| [**Mitigating State Aliasing in Vision-Language-Action Models via Inverse Dynamics Learning**](https://arxiv.org/abs/2605.29577) | arXiv | 2026-05-28 | - |
| [**QuoVLA: Quotient Space for Vision-Language-Action Models**](https://arxiv.org/abs/2605.24890) | arXiv | 2026-05-24 | - |
| [**Latent Bridge: Feature Delta Prediction for Efficient Dual-System Vision-Language-Action Model Inference**](https://arxiv.org/abs/2605.02739) | arXiv | 2026-05-04 | ![Star](https://img.shields.io/github/stars/1999Lyd/Latent-Bridge?style=social&label=Star) [GitHub](https://github.com/1999Lyd/Latent-Bridge) |
| [**Look Before Acting: Enhancing Vision Foundation Representations for Vision-Language-Action Models**](https://arxiv.org/abs/2603.15618) | arXiv | 2026-03-16 | [Project](https://deepvision-vla.github.io/) |
| [**GLaD: Geometric Latent Distillation for Vision-Language-Action Models**](https://arxiv.org/abs/2512.09619) | arXiv | 2025-12-10 | - |
| [**XR-1: Towards Versatile Vision-Language-Action Models via Learning Unified Vision-Motion Representations**](https://arxiv.org/abs/2511.02776) | ICML 2026 | 2025-11-04 | [Project](https://xr-1-vla.github.io/) |
| [**Developing Vision-Language-Action Model from Egocentric Videos**](https://arxiv.org/abs/2509.21986) | arXiv | 2025-09-26 | - |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


<div align="center">

### <i>2D Vision Language Action Models with Auxiliary Tasks</i>

</div>

### 2D Vision Language Action Models with Auxiliary Tasks - World Model
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [**WM4VLA: Real-Time VLAs with World Model Foresight**](https://arxiv.org/abs/2612.17132) | AAAI 2027 | 2026-12-10 | [Project](https://wm4vla.github.io/) ![Star](https://img.shields.io/github/stars/ky-ji/WM4VLA?style=social&label=Star) [GitHub](https://github.com/ky-ji/WM4VLA) | |
| [**UniWAVE: Unifying World as Video for Embodied Intelligence**](https://arxiv.org/abs/2612.11656) | arXiv | 2026-12-07 | ![Star](https://img.shields.io/github/stars/joshmiao/UniWAVE?style=social&label=Star) [GitHub](https://github.com/joshmiao/UniWAVE) | |
| [**LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator**](https://arxiv.org/abs/2612.10559) | arXiv | 2026-12-07 | - | |
| [**ThinkWAM: Rethinking Latent Futures for Action Refinement**](https://arxiv.org/abs/2611.21258) | arXiv | 2026-11-16 | ![Star](https://img.shields.io/github/stars/HaoyunT/Thinkwam?style=social&label=Star) [GitHub](https://github.com/HaoyunT/Thinkwam) | |
| [**MiniWAM: Learning Compact Future Targets for Efficient World-Action Modeling**](https://arxiv.org/abs/2610.12194) | arXiv | 2026-10-08 | [Project](https://j1dan.github.io/MiniWAM/) | |
| [**UniWAM: Unified World-Action Model**](https://arxiv.org/abs/2610.02054) | arXiv | 2026-10-01 | ![Star](https://img.shields.io/github/stars/UniWAM/UniWAM?style=social&label=Star) [GitHub](https://github.com/UniWAM/UniWAM) | |
| [**Token-World: World Modeling in Vision-Language Model Token Space for Robot Manipulation**](https://arxiv.org/abs/2610.00575) | arXiv | 2026-09-30 | ![Star](https://img.shields.io/github/stars/ChuyaoFu/Token-World?style=social&label=Star) [GitHub](https://github.com/ChuyaoFu/Token-World) | |
| [**MVG-WAM: Multiple View Geometry-Aware World-Action Modeling for Robotic Manipulation**](https://arxiv.org/abs/2609.37793) | arXiv | 2026-09-29 | ![Star](https://img.shields.io/github/stars/BobC-123/MVG-WAM?style=social&label=Star) [GitHub](https://github.com/BobC-123/MVG-WAM) | |
| [**LeWAM: Latent Evolving World Action Model**](https://arxiv.org/abs/2609.27455) | arXiv | 2026-09-23 | ![Star](https://img.shields.io/github/stars/XuejiFang/LeWAM?style=social&label=Star) [GitHub](https://github.com/XuejiFang/LeWAM) | |
| [**MaskHarness-WAM: Instance-Grounded Harnessing for Long-Horizon Robot Manipulation**](https://arxiv.org/abs/2609.19974) | arXiv | 2026-09-17 | - | |
| [**Dynin-Robotics: Omnimodal Unified Diffusion Vision-Language-Action Model**](https://arxiv.org/abs/2609.13053) | arXiv | 2026-09-11 | ![Star](https://img.shields.io/github/stars/AIDASLab/Dynin-Robotics?style=social&label=Star) [GitHub](https://github.com/AIDASLab/Dynin-Robotics) | |
| [**OpenWAM: An Open, Modular Exploration Towards Systematic World-Action Model Pretraining**](https://arxiv.org/abs/2609.07398) | arXiv | 2026-09-07 | ![Star](https://img.shields.io/github/stars/OpenWAM-Official/OpenWAM?style=social&label=Star) [GitHub](https://github.com/OpenWAM-Official/OpenWAM) | |
| [**WISE: World-model-guided Imagination Scheduling for Efficient Post-training of Vision-Language-Action Models**](https://arxiv.org/abs/2609.03681) | arXiv | 2026-09-03 | - | |
| [**ZimaBlue: Evolving Generalizable World Action Models through Scalable Video Pre-training**](https://arxiv.org/abs/2609.00188) | arXiv | 2026-08-31 | ![Star](https://img.shields.io/github/stars/ZimaBlue-WAM/ZimaBlue?style=social&label=Star) [GitHub](https://github.com/ZimaBlue-WAM/ZimaBlue) | |
| [**Riemann-1.0: An Embodied World Action Model for Physical AI**](https://arxiv.org/abs/2608.27033) | arXiv | 2026-08-27 | [Project](https://riemann-dynamics.github.io/Riemann-1.0-Website/) | |
| [**Zero-WAM: In-Context World-Action Modeling from Human Videos for Open-Ended Task Generalization**](https://arxiv.org/abs/2608.26103) | arXiv | 2026-08-26 | ![Star](https://img.shields.io/github/stars/robbyant-research/Zero-WAM?style=social&label=Star) [GitHub](https://github.com/robbyant-research/Zero-WAM) | |
| [**Do Robotic World Models Really Follow Actions? Diagnosing and Aligning Action-Conditioned Generation for Policy Learning**](https://arxiv.org/abs/2608.24885) | arXiv | 2026-08-25 | - | |
| [**WAM-OPD: Joint Video-Action Supervision for World Action Model Post-Training with On-Policy Distillation**](https://arxiv.org/abs/2608.22364) | arXiv | 2026-08-23 | - | |
| [**DELE-w0.5: Inferring Action from Future Latent State for Robotic Manipulation**](https://arxiv.org/abs/2608.22067) | arXiv | 2026-08-22 | [Project](https://deepleap-x.com/research/dele-w0.5) | |
| [**SG-WAM: Text-Grounded and Spatial-aware Semantic Guidance for World-Action Models**](https://arxiv.org/abs/2608.08839) | arXiv | 2026-08-09 | [Project](https://livfour.github.io/SG-WAM/) | |
| [**SLIM-0.5B: Learning Action-Grounded Predictive Latents for Robot Manipulation**](https://arxiv.org/abs/2608.09771) | arXiv | 2026-08-10 | ![Star](https://img.shields.io/github/stars/kzz1031/SLIM?style=social&label=Star) [GitHub](https://github.com/kzz1031/SLIM) | |
| [**Is Forward Prediction Enough? Physical State Grounding for JEPA World Models**](https://arxiv.org/abs/2608.06799) | arXiv | 2026-08-07 | ![Star](https://img.shields.io/github/stars/Haodong-Yan/PSG-JEPA?style=social&label=Star) [GitHub](https://github.com/Haodong-Yan/PSG-JEPA) | |
| [**XEWorld: Can Action-Conditioned World Models Generalize to Unseen Robot Embodiments?**](https://arxiv.org/abs/2608.05799) | arXiv | 2026-08-06 | - | |
| [**Faster-WAM: Efficient Inference-Time Future Conditioning for Robust World Action Models**](https://arxiv.org/abs/2608.04404) | AAAI 2027 | 2026-08-05 | ![Star](https://img.shields.io/github/stars/hustvl/FasterWAM?style=social&label=Star) [GitHub](https://github.com/hustvl/FasterWAM) |  |
| [**CoWAM: Coordination Contracts for Selective Policy Intervention with WAMs**](https://arxiv.org/abs/2608.02578) | arXiv | 2026-08-03 | - |  |
| [**Faster-WAM: Do World Action Models Need Deep Action Modules?**](https://arxiv.org/abs/2608.02365) | arXiv | 2026-08-03 | - |  |
| [**ProWorld: Progress-Aware Hyperbolic World Models for Long-Horizon Visual Goal Reaching**](https://arxiv.org/abs/2608.01926) | arXiv | 2026-08-03 | - |  |
| [**SG-WAM: Self-Guided World Modeling in Geometry-Aware Policy Space**](https://arxiv.org/abs/2608.01397) | arXiv | 2026-08-02 | ![Star](https://img.shields.io/github/stars/ReturnZhao/SG-WAM?style=social&label=Star) [GitHub](https://github.com/ReturnZhao/SG-WAM) |  |
| [**WCM: A World Critic Model for Vision-Language-Action Reinforcement Learning**](https://arxiv.org/abs/2607.29613) | arXiv | 2026-07-31 | ![Star](https://img.shields.io/github/stars/sylvestf/WCM?style=social&label=Star) [GitHub](https://github.com/sylvestf/WCM) |  |
| [**ST-WAM: Semantic-Temporal World Action Model for Robust Manipulation under Visual Distribution Shifts**](https://arxiv.org/abs/2607.28993) | arXiv | 2026-07-30 | ![Star](https://img.shields.io/github/stars/Thu-WangMX/ST-WAM-Semantic-Temporal-World-Action-Model?style=social&label=Star) [GitHub](https://github.com/Thu-WangMX/ST-WAM-Semantic-Temporal-World-Action-Model) | |
| [**QuantWAMs: Calibrating at the Right Granularity for World Action Models**](https://arxiv.org/abs/2607.28405) | arXiv | 2026-07-30 | - | |
| [**ContactFlow: A Video Action Conditioning that Transfers across Embodiments**](https://arxiv.org/abs/2607.26579) | arXiv | 2026-07-29 | ![Star](https://img.shields.io/github/stars/rpl-bonn/contactflow?style=social&label=Star) [GitHub](https://github.com/rpl-bonn/contactflow) |  |
| [**LeapBot-WA: World-Anchor Action Models via Predictive Latent Alignments**](https://arxiv.org/abs/2607.23969) | arXiv | 2026-07-27 | ![Star](https://img.shields.io/github/stars/LeapWM/leapbot-wa?style=social&label=Star) [GitHub](https://github.com/LeapWM/leapbot-wa) |  |
| [**GigaWorld-Policy-0.5: A Faster and Stronger WAM Empowered by AutoResearch**](https://arxiv.org/abs/2607.13960) | arXiv | 2026-07-15 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-world-policy?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-world-policy) |  |
| [**WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time**](https://arxiv.org/abs/2607.06988) | CoRL 2026 | 2026-07-08 | - |  |
| [**HALO-WA: Hybrid-Attention Latent-Guided Online Reinforcement Learning for World-Action Models**](https://arxiv.org/abs/2607.04265) | arXiv | 2026-07-05 | ![Star](https://img.shields.io/github/stars/YeanRoot/HALO-WA?style=social&label=Star) [GitHub](https://github.com/YeanRoot/HALO-WA) |  |
| [**MemoryWAM: Efficient World Action Modeling with Persistent Memory**](https://arxiv.org/abs/2606.20562) | arXiv | 2026-06-18 | ![Star](https://img.shields.io/github/stars/yangsizhe/MemoryWAM?style=social&label=Star) [GitHub](https://github.com/yangsizhe/MemoryWAM) |  |
| [**Sensorimotor World Models: Perception for Action via Inverse Dynamics**](https://arxiv.org/abs/2606.20104) | arXiv | 2026-06-18 | ![Star](https://img.shields.io/github/stars/petr-ivashkov/sensorimotor-world-model?style=social&label=Star) [GitHub](https://github.com/petr-ivashkov/sensorimotor-world-model) |  |
| [**DREAM-Chunk: Reactive Action Chunking with Latent World Model**](https://arxiv.org/abs/2606.18589) | arXiv | 2026-06-17 | ![Star](https://img.shields.io/github/stars/wenxichen2746/DREAM-Chunk-Kinetix?style=social&label=Star) [GitHub](https://github.com/wenxichen2746/DREAM-Chunk-Kinetix) |  |
| [**Kairos: A Native World Model Stack for Physical AI**](https://arxiv.org/abs/2606.16533) | arXiv | 2026-06-15 | ![Star](https://img.shields.io/github/stars/kairos-agi/kairos-sensenova?style=social&label=Star) [GitHub](https://github.com/kairos-agi/kairos-sensenova) |  |
| [**WEAVER, Better, Faster, Longer: An Effective World Model for Robotic Manipulation**](https://arxiv.org/abs/2606.13672) | arXiv | 2026-06-11 | ![Star](https://img.shields.io/github/stars/arnavkj1995/WEAVER?style=social&label=Star) [GitHub](https://github.com/arnavkj1995/WEAVER) |  |
| [**World Pilot: Steering Vision-Language-Action Models with World-Action Priors**](https://arxiv.org/abs/2606.12403) | arXiv | 2026-06-10 | ![Star](https://img.shields.io/github/stars/ZefuLin/WorldPilot?style=social&label=Star) [GitHub](https://github.com/ZefuLin/WorldPilot) |  |
| [**Next Forcing: Causal World Modeling with Multi-Chunk Prediction**](https://arxiv.org/abs/2606.11187) | arXiv | 2026-06-09 | ![Star](https://img.shields.io/github/stars/gangweix/next-forcing?style=social&label=Star) [GitHub](https://github.com/gangweix/next-forcing) |  |
| [**ω-EVA: Envision, Verify, and Act with Latent Interactive World Models**](https://arxiv.org/abs/2606.09457) | arXiv | 2026-06-08 | - |  |
| [**PiL-World: A Chunk-Wise World Model for VLA Policy-in-the-Loop Evaluation**](https://arxiv.org/abs/2606.05773) | arXiv | 2026-06-04 | [Project](https://pil-world.github.io/) |  |
| [**Cosmos 3: Omnimodal World Models for Physical AIs**](https://arxiv.org/abs/2606.02800) | arXiv | 2026-06-01 | ![Star](https://img.shields.io/github/stars/nvidia/cosmos?style=social&label=Star) [GitHub](https://github.com/nvidia/cosmos) |  |
| [**Beyond Task Success: Behavioral and Representational Diagnostics for WAM and VLA**](https://arxiv.org/abs/2606.01095) | arXiv | 2026-05-31 | - |  |
| [**τ<sub>0</sub>-WM: A Unified Video-Action World Model for Robotic Manipulation**](https://arxiv.org/abs/2606.01027) | arXiv | 2026-05-31 | ![Star](https://img.shields.io/github/stars/sii-research/tau-0-wm?style=social&label=Star) [GitHub](https://github.com/sii-research/tau-0-wm) |  |
| [**SANTS: A State-Adaptive Scheduler for World Action Models**](https://arxiv.org/abs/2605.27947) | arXiv | 2026-05-27 | [Project](https://advanced-robotics-lab.github.io/SANTS/) |  |
| [**Point Tracking Improves World Action Models**](https://arxiv.org/abs/2605.23856) | arXiv | 2026-05-22 | - |  |
| [**Reinforcing VLAs in Task-Agnostic World Models**](https://arxiv.org/abs/2605.12334) | arXiv | 2026-05-12 | - |  |
| [**OA-WAM: Object-Addressable World Action Model for Robust Robot Manipulation**](https://arxiv.org/abs/2605.06481) | arXiv | 2026-05-07 | - |  |
| [**When to Trust Imagination: Adaptive Action Execution for World Action Models**](https://arxiv.org/abs/2605.06222) | arXiv | 2026-05-07 | - |  |
| [**ATI-VLA: Action-Centric Predictive Vision-Language-Action Models via Actionable Alignment Then Adaptive Injection**](https://arxiv.org/abs/2610.01741) | NeurIPS 2026 | 2026-10-01 | [Project](https://jiutian-vl.github.io/ATI-VLA-page/) | |
| [**Learning Visual Feature-Based World Models via Residual Latent Action**](https://arxiv.org/abs/2605.07079) | NeurIPS 2026 | 2026-05-08 | ![Star](https://img.shields.io/github/stars/mlzxy/rla-wm?style=social&label=Star) [GitHub](https://github.com/mlzxy/rla-wm) |  |
| [**Being-H0.7: A Latent World-Action Model from Egocentric Videos**](https://arxiv.org/abs/2605.00078) | arXiv | 2026-04-30 | ![Star](https://img.shields.io/github/stars/BeingBeyond/Being-H?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/Being-H) |  |
| [**MotuBrain: An Advanced World Action Model for Robot Control**](https://arxiv.org/abs/2604.27792) | arXiv | 2026-04-30 | [Project](https://www.shengshu.com/en/motubrain) |  |
| [**Hi-WM: Human-in-the-World-Model for Scalable Robot Post-Training**](https://arxiv.org/abs/2604.21741) | arXiv | 2026-04-23 | [Project](https://hi-wm.github.io/) |  |
| [**Cortex 2.0: Grounding World Models in Real-World Industrial Deployment**](https://arxiv.org/abs/2604.20246) | arXiv | 2026-04-22 | - |  |
| [**Do World Action Models Generalize Better than VLAs? A Robustness Study**](https://arxiv.org/abs/2603.22078) | arXiv | 2026-03-23 | - |  |
| [**Towards Practical World Model-based Reinforcement Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2603.20607) | ICML 2026 | 2026-03-21 | - |  |
| [**GigaWorld-Policy: An Efficient Action-Centered World--Action Model**](https://arxiv.org/abs/2603.17240) | arXiv | 2026-03-18 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-world-policy?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-world-policy) |  |
| [**Fast-WAM: Do World Action Models Need Test-time Future Imagination?**](https://arxiv.org/abs/2603.16666) | arXiv | 2026-03-17 | ![Star](https://img.shields.io/github/stars/yuantianyuan01/FastWAM?style=social&label=Star) [GitHub](https://github.com/yuantianyuan01/FastWAM) |  |
| [**LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels**](https://arxiv.org/abs/2603.19312) | arXiv | 2026-03-13 | ![Star](https://img.shields.io/github/stars/lucas-maes/le-wm?style=social&label=Star) [GitHub](https://github.com/lucas-maes/le-wm) |  |
| [**Beyond Dense Futures: World Models as Structured Planners for Robotic Manipulation**](https://arxiv.org/abs/2603.12553) | arXiv | 2026-03-13 | ![Star](https://img.shields.io/github/stars/wm-planner/structvla?style=social&label=Star) [GitHub](https://github.com/wm-planner/structvla) |  |
| [**PlayWorld: Learning Robot World Models from Autonomous Play**](https://arxiv.org/abs/2603.09030) | arXiv | 2026-03-09 | ![Star](https://img.shields.io/github/stars/irom-princeton/open-world?style=social&label=Star) [GitHub](https://github.com/irom-princeton/open-world) |  |
| [**Interactive World Simulator for Robot Policy Training and Evaluation**](https://arxiv.org/abs/2603.08546) | arXiv | 2026-03-09 | ![Star](https://img.shields.io/github/stars/WangYixuan12/interactive_world_sim?style=social&label=Star) [GitHub](https://github.com/WangYixuan12/interactive_world_sim) |  |
| [**AtomVLA: Scalable Post-Training for Robotic Manipulation via Predictive Latent World Models**](https://arxiv.org/abs/2603.08519) | arXiv | 2026-03-09 | - |  |
| [**Learning Transferable Dynamics Priors from Action to World Modeling**](https://arxiv.org/abs/2606.29501) | ECCV 2026 | 2026-06-28 | ![Star](https://img.shields.io/github/stars/LogosRoboticsGroup/A2World?style=social&label=Star) [GitHub](https://github.com/LogosRoboticsGroup/A2World) |  |
| [**Self-Correcting VLA: Online Action Refinement via Sparse World Imagination**](https://arxiv.org/abs/2602.21633) | arXiv | 2026-02-25 | ![Star](https://img.shields.io/github/stars/Kisaragi0/SC-VLA?style=social&label=Star) [GitHub](https://github.com/Kisaragi0/SC-VLA) |  |
| [**VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model**](https://arxiv.org/abs/2602.12063) | ICML 2026 | 2026-02-12 | ![Star](https://img.shields.io/github/stars/Robert-gyj/Ctrl-World?style=social&label=Star) [GitHub](https://github.com/Robert-gyj/Ctrl-World) |  |
| [**World Action Models are Zero-shot Policies**](https://arxiv.org/abs/2602.15922) | arXiv | 2026-02-17 | ![Star](https://img.shields.io/github/stars/dreamzero0/dreamzero?style=social&label=Star) [GitHub](https://github.com/dreamzero0/dreamzero) |  |
| [**WoVR: World Models as Reliable Simulators for Post-Training VLA Policies with RL**](https://arxiv.org/abs/2602.13977) | arXiv | 2026-02-15 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) |  |
| [**World-VLA-Loop: Closed-Loop Learning of Video World Model and VLA Policy**](https://arxiv.org/abs/2602.06508) | arXiv | 2026-02-06 | ![Star](https://img.shields.io/github/stars/hiskiv/World-VLA-Loop-Code?style=social&label=Star) [GitHub](https://github.com/hiskiv/World-VLA-Loop-Code) |  |
| [**dWorldEval: Scalable Robotic Policy Evaluation via Discrete Diffusion World Model**](https://arxiv.org/abs/2604.22152) | ICML 2026 | 2026-04-24 | [Project](https://dworldeval.github.io/) |  |
| [LingBot-VA: **Causal World Modeling for Robot Control**](https://arxiv.org/abs/2601.21998) | arXiv | 2026-01-29 | ![Star](https://img.shields.io/github/stars/robbyant/lingbot-va?style=social&label=Star) [GitHub](https://github.com/robbyant/lingbot-va) |  |
| [**InternVLA-A1: Unifying Understanding, Generation and Action for Robotic Manipulation**](https://arxiv.org/abs/2601.02456) | arXiv | 2026-01-05 | ![Star](https://img.shields.io/github/stars/InternRobotics/InternVLA-A1?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InternVLA-A1) |  |
| [**STORM: Search-Guided Generative World Models for Robotic Manipulation**](https://arxiv.org/abs/2512.18477) | arXiv | 2025-12-20 | - |  |
| [**CoVAR: Co-generation of Video and Action for Robotic Manipulation via Multi-Modal Diffusion**](https://arxiv.org/abs/2512.16023) | arXiv | 2025-12-17 | - |  |
| [**Motus: A Unified Latent Action World Model**](https://arxiv.org/abs/2512.13030) | CVPR 2026 | 2025-12-15 | ![Star](https://img.shields.io/github/stars/thu-ml/Motus?style=social&label=Star) [GitHub](https://github.com/thu-ml/Motus) |  |
| [**AdaPower: Specializing World Foundation Models for Predictive Manipulation**](https://arxiv.org/abs/2512.03538) | arXiv | 2025-12-03 | - |  |
| [**RynnVLA-002: A Unified Vision-Language-Action and World Model**](https://arxiv.org/abs/2511.17502) | arXiv | 2025-11-21 | ![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnVLA-002?style=social&label=Star) [GitHub](https://github.com/alibaba-damo-academy/RynnVLA-002) |  |
| [**WMPO: World Model-based Policy Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2511.09515) | ICLR 2026 | 2025-11-12 | ![Star](https://img.shields.io/github/stars/WM-PO/WMPO?style=social&label=Star) [GitHub](https://github.com/WM-PO/WMPO) |  |
| [**Dual-Stream Diffusion for World-Model Augmented Vision-Language-Action Model**](https://arxiv.org/abs/2510.27607) | ICML 2026 | 2025-10-31 | - |  |
| [**WorldVLA: Towards Autoregressive Action World Model**](https://arxiv.org/abs/2506.21539) | arXiv | 2025-06-26 | ![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnVLA-002?style=social&label=Star) [GitHub](https://github.com/alibaba-damo-academy/RynnVLA-002) |  |
| [**Unified Video Action Model**](https://arxiv.org/abs/2503.00200) | RSS 2025 | 2025-02-28 | ![Star](https://img.shields.io/github/stars/ShuangLI59/unified_video_action?style=social&label=Star) [GitHub](https://github.com/ShuangLI59/unified_video_action) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Auxiliary Tasks - Visual Prediction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [**SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning**](https://arxiv.org/abs/2612.06090) | arXiv | 2026-12-03 | ![Star](https://img.shields.io/github/stars/Sage-PhysicalAI/SageVLA-A-series?style=social&label=Star) [GitHub](https://github.com/Sage-PhysicalAI/SageVLA-A-series) | |
| [**DINO-WAM: What Matters for Compact World-Action Learning in Visual Feature Space**](https://arxiv.org/abs/2611.41489) | arXiv | 2026-11-30 | [Project](https://davoodsz.github.io/DINO-WAM.github.io/) | |
| [**iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction**](https://arxiv.org/abs/2611.33141) | arXiv | 2026-11-24 | [Project](https://vansh28kapoor.github.io/iwam.github.io/) | |
| [**Z-sight: Unifying Vision-Language-Action and Latent World Modeling**](https://arxiv.org/abs/2611.24940) | arXiv | 2026-11-18 | [Project](https://junjieye.com/Z-sight/) | |
| [**Phoenix: Learning Scene Structure Representations for Generalizable World-Action Models**](https://arxiv.org/abs/2611.24938) | arXiv | 2026-11-18 | ![Star](https://img.shields.io/github/stars/Anyverse-Dynamics/Phoenix-MWA?style=social&label=Star) [GitHub](https://github.com/Anyverse-Dynamics/Phoenix-MWA) | |
| [**DiffWAM: Learning World Action Model from Consecutive Visual Difference**](https://arxiv.org/abs/2611.19904) | arXiv | 2026-11-15 | ![Star](https://img.shields.io/github/stars/ZGCA-HMI-Lab/DiffWAM?style=social&label=Star) [GitHub](https://github.com/ZGCA-HMI-Lab/DiffWAM) | |
| [**ResWAM: Learning What Changes, Not What Stays, for World-Action Models**](https://arxiv.org/abs/2611.19559) | arXiv | 2026-11-14 | ![Star](https://img.shields.io/github/stars/OPTML-Group/ResWAM?style=social&label=Star) [GitHub](https://github.com/OPTML-Group/ResWAM) | |
| [**Joint World Action Models through Differentiable Trajectory Optimization**](https://arxiv.org/abs/2611.17626) | arXiv | 2026-11-13 | - | |
| [**Open-HumanWAM: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models**](https://arxiv.org/abs/2611.06817) | arXiv | 2026-11-04 | ![Star](https://img.shields.io/github/stars/DAGroup-PKU/HumanNet?style=social&label=Star) [GitHub](https://github.com/DAGroup-PKU/HumanNet/tree/Open-HumanWAM) | |
| [**GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos**](https://arxiv.org/abs/2611.40739) | arXiv | 2026-11-30 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-world-policy?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-world-policy) | |
| [**HiLo-WAM: Decoupling Long-Horizon Task Evolution and Local Dynamics in World Action Models**](https://arxiv.org/abs/2611.05023) | arXiv | 2026-11-03 | ![Star](https://img.shields.io/github/stars/xywang227/HiLo-WAM?style=social&label=Star) [GitHub](https://github.com/xywang227/HiLo-WAM) | |
| [**Future Representation Distillation for Imagination-free World Action Models**](https://arxiv.org/abs/2611.04527) | arXiv | 2026-11-03 | ![Star](https://img.shields.io/github/stars/harryjo97/dreamfree?style=social&label=Star) [GitHub](https://github.com/harryjo97/dreamfree) | |
| [**HiFOR: Hierarchical Foresight with Action-Guided World Grounding for Vision-Language-Action Model**](https://arxiv.org/abs/2610.40373) | arXiv | 2026-10-29 | - | |
| [**WorldBridge: Bridging Video and Action for Task Generalization in World Action Models**](https://arxiv.org/abs/2610.40748) | arXiv | 2026-10-29 | [Project](https://worldbridge-jd.github.io/) | |
| [**TrajWAM: An Efficient Trajectory-Guided World Action Model for Dynamic Robotic Manipulation**](https://arxiv.org/abs/2610.25763) | arXiv | 2026-10-19 | ![Star](https://img.shields.io/github/stars/KevinGeng3/TrajWAM?style=social&label=Star) [GitHub](https://github.com/KevinGeng3/TrajWAM) | |
| [**What Matters for World Modeling in Vision-Language-Action Models?**](https://arxiv.org/abs/2610.19825) | arXiv | 2026-10-14 | [Project](https://dylanmqs.github.io/WM-in-VLAs/)  | |
| [**Long-WAM: Scaling the Context of World-Action Models**](https://arxiv.org/abs/2610.10528) | arXiv | 2026-10-07 | ![Star](https://img.shields.io/github/stars/NVlabs/LongLive?style=social&label=Star) [GitHub](https://github.com/NVlabs/LongLive/tree/main/Long-WAM)  | |
| [**Video Prediction Policy 2: Predict Better, Act Better**](https://arxiv.org/abs/2610.10270) | arXiv | 2026-10-07 | ![Star](https://img.shields.io/github/stars/roboterax/video-prediction-policy-2?style=social&label=Star) [GitHub](https://github.com/roboterax/video-prediction-policy-2)  | |
| [**Juno: Taming Predictive Latents for Vision-Language-Action Models**](https://arxiv.org/abs/2610.09940) | arXiv | 2026-10-07 | ![Star](https://img.shields.io/github/stars/ZhuYuChenNO1/Juno?style=social&label=Star) [GitHub](https://github.com/ZhuYuChenNO1/Juno)  | |
| [**ΔWAM: Distilling Action Tangent Fields into World Action Models**](https://arxiv.org/abs/2610.09734) | arXiv | 2026-10-07 | - | |
| [**SUAVE: Unified Video-Action Models via Masked Diffusion**](https://arxiv.org/abs/2610.04009) | arXiv | 2026-10-02 | - |  |
| [**Rethinking World-Action Model for Compositional and In-Context Robotic Manipulation**](https://arxiv.org/abs/2610.02368) | arXiv | 2026-10-01 | ![Star](https://img.shields.io/github/stars/DAGroup-PKU/ViGAR?style=social&label=Star) [GitHub](https://github.com/DAGroup-PKU/ViGAR)  | |
| [**SLIP-VLA: Single-Step Latent Imagination for Policy Learning in Vision-Language-Action Models**](https://arxiv.org/abs/2609.33575) | arXiv | 2026-09-27 | ![Star](https://img.shields.io/github/stars/HaoxuanXU1024/SLIP_VLA?style=social&label=Star) [GitHub](https://github.com/HaoxuanXU1024/SLIP_VLA) |  |
| [**Skel-WAM: A Hand-Skeleton-Conditioned World Action Model for Human-to-Robot Manipulation Transfer**](https://arxiv.org/abs/2609.21514) | arXiv | 2026-09-18 | ![Star](https://img.shields.io/github/stars/HealorCai/Skel-WAM?style=social&label=Star) [GitHub](https://github.com/HealorCai/Skel-WAM) |  |
| [**Rolling-WAM: World Action Models with Rolling Imagination**](https://arxiv.org/abs/2609.30247) | arXiv | 2026-09-24 | ![Star](https://img.shields.io/github/stars/zyinghua/Rolling-WAM?style=social&label=Star) [GitHub](https://github.com/zyinghua/Rolling-WAM) |  |
| [**InternW0: A Foundational Physical World Model for Efficient Real-World Interactions**](https://arxiv.org/abs/2609.27656) | arXiv | 2026-09-23 | ![Star](https://img.shields.io/github/stars/InternRobotics/InternW0?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InternW0)  | |
| [**XPACE: Joint World and Action Modeling from Heterogeneous Experience**](https://arxiv.org/abs/2609.17372) | arXiv | 2026-09-15 | [Project](https://xpeng-robotics.github.io/xpace/) |  |
| [**GE-Act 2.0: Pretraining and Scaling a World-Action Model for Robotic Manipulation**](https://arxiv.org/abs/2609.05588) | arXiv | 2026-09-04 | [Project](https://ge-act-v2.github.io/) |  |
| [**World-to-Wrist: Task-Conditioned Future Wrist Modeling for Fine-Grained Robot Manipulation**](https://arxiv.org/abs/2608.05369) | arXiv | 2026-08-05 | ![Star](https://img.shields.io/github/stars/yyyyu120/W2-VLA?style=social&label=Star) [GitHub](https://github.com/yyyyu120/W2-VLA) |  |
| [**ForeTime-VLA: Causal Future-Token Distillation from a World Action Model for Conveyor-Belt Manipulation**](https://arxiv.org/abs/2608.20735) | arXiv | 2026-08-21 | - |  |
| [**JEPA-WAM: Learning Vision-Language-Action Policies with Joint-Embedding World Modeling**](https://arxiv.org/abs/2608.09381) | arXiv | 2026-08-10 | ![Star](https://img.shields.io/github/stars/SpriteWithoutIce/JEPA_WAM?style=social&label=Star) [GitHub](https://github.com/SpriteWithoutIce/JEPA_WAM) |  |
| [**DeVA: Decoupled Video-Action Model with physical guidance for robot policy learning**](https://arxiv.org/abs/2607.24159) | arXiv | 2026-07-27 | ![Star](https://img.shields.io/github/stars/Mq-Zhang1/deva?style=social&label=Star) [GitHub](https://github.com/Mq-Zhang1/deva) |  |
| [**WorldScape Policy 2.0: Empowering Steerable World Action Modeling with Reasoning-Augmented Memory**](https://arxiv.org/abs/2607.18840) | arXiv | 2026-07-21 | ![Star](https://img.shields.io/github/stars/manifoldai-research/WorldScape-Policy?style=social&label=Star) [GitHub](https://github.com/manifoldai-research/WorldScape-Policy) |  |
| [**AHA-WAM:Asynchronous Horizon-Adaptive World-Action Modeling with Observation-Guided Context Routing**](https://arxiv.org/abs/2606.09811) | arXiv | 2026-06-08 | ![Star](https://img.shields.io/github/stars/serene-sivy/AHA-WAM2?style=social&label=Star) [GitHub](https://github.com/serene-sivy/AHA-WAM) |  |
| [Lumo-2: **Towards Predictive, Aligned, and Scalable Robot Learning**](https://arxiv.org/abs/2607.11270) | arXiv | 2026-07-13 | [Project](https://www.astribot.com/en/research/Lumo2) |  |
| [LingBot-VLA-2.0: **From Foundation to Application: Improving VLA Models in Practice**](https://arxiv.org/abs/2607.06403) | arXiv | 2026-07-07 | ![Star](https://img.shields.io/github/stars/robbyant/lingbot-vla-v2?style=social&label=Star) [GitHub](https://github.com/robbyant/lingbot-vla-v2) |  |
| [**InternVLA-A1.5: Unifying Understanding, Latent Foresight, and Action for Compositional Generalization**](https://arxiv.org/abs/2607.04988) | arXiv | 2026-07-06 | ![Star](https://img.shields.io/github/stars/InternRobotics/InternVLA-A-series?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InternVLA-A-series) |  |
| [**Bridge-WA: Predicting Where and How the World Changes for Robotic Action**](https://arxiv.org/abs/2607.02195) | arXiv | 2026-07-02 | ![Star](https://img.shields.io/github/stars/HCPLab-SYSU/BRIDGE-WA?style=social&label=Star) [GitHub](https://github.com/HCPLab-SYSU/BRIDGE-WA) |  |
| [**ABot-M0.5: Unified Mobility-and-Manipulation World Action Model**](https://arxiv.org/abs/2607.00678) | arXiv | 2026-07-01 | ![Star](https://img.shields.io/github/stars/amap-cvlab/ABot-Manipulation?style=social&label=Star) [GitHub](https://github.com/amap-cvlab/ABot-Manipulation) |  |
| [**ImageWAM: Do World Action Models Really Need Video Generation, or Just Image Editing?**](https://arxiv.org/abs/2606.19531) | arXiv | 2026-06-17 | ![Star](https://img.shields.io/github/stars/yuyangalin/ImageWAM?style=social&label=Star) [GitHub](https://github.com/yuyangalin/ImageWAM) |  |
| [**Geometric Action Model for Robot Policy Learning**](https://arxiv.org/abs/2606.17046) | arXiv | 2026-06-15 | [Project](https://cvlab-kaist.github.io/Geometric-Action-Model/) |  |
| [**Making Foresight Actionable: Repurposing Representation Alignment in World Action Models**](https://arxiv.org/abs/2606.12217) | arXiv | 2026-06-10 | [Project](https://xpeng-robotics.github.io/agra/) |  |
| [**World-Language-Action Model for Unified World Modeling, Language Reasoning, and Action Synthesis**](https://arxiv.org/abs/2606.05979) | arXiv | 2026-06-04 | ![Star](https://img.shields.io/github/stars/SJTU-DENG-Lab/WLA?style=social&label=Star) [GitHub](https://github.com/SJTU-DENG-Lab/WLA) |  |
| [**GeoSem-WAM: Geometry- and Semantic-Aware World Action Models**](https://arxiv.org/abs/2606.03188) | arXiv | 2026-06-02 | - |  |
| [**Intercepting the Future: Latent-Space Predictive World Model for Dynamic VLA Manipulation**](https://arxiv.org/abs/2606.02486) | CoRL 2026 | 2026-06-01 | - |  |
| [**Turning Video Models into Generalist Robot Policies**](https://arxiv.org/abs/2605.27817) | arXiv | 2026-05-27 | [Project](https://vera.csail.mit.edu/) |  |
| [**HarmoWAM: Harmonizing Generalizable and Precise Manipulation via Adaptive World Action Models**](https://arxiv.org/abs/2605.10942) | arXiv | 2026-05-11 | [Project](https://elbb-yu.github.io/HarmoWAM/) |  |
| [**One Token Per Frame: Reconsidering Visual Bandwidth in World Models for VLA Policy**](https://arxiv.org/abs/2605.07931) | arXiv | 2026-05-08 | - |  |
| [**Anticipation-VLA: Solving Long-Horizon Embodied Tasks via Anticipation-based Subgoal Generation**](https://arxiv.org/abs/2605.01772) | arXiv | 2026-05-03 | - |  |
| [**Thinking in Text and Images: Interleaved Vision--Language Reasoning Traces for Long-Horizon Robot Manipulation**](https://arxiv.org/abs/2605.00438) | arXiv | 2026-05-01 | - |  |
| [**Mask World Model: Predicting What Matters for Robust Robot Policy Learning**](https://arxiv.org/abs/2604.19683) | arXiv | 2026-04-21 | ![Star](https://img.shields.io/github/stars/LYFCLOUDFAN/mask-world-model?style=social&label=Star) [GitHub](https://github.com/LYFCLOUDFAN/mask-world-model) |  |
| [**π<sub>0.7</sub>: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities**](https://arxiv.org/abs/2604.15483) | arXiv | 2026-04-16 | [Project](https://www.pi.website/blog/pi07) |  |
| [**World-Value-Action Model: Implicit Planning for Vision-Language-Action Systems**](https://arxiv.org/abs/2604.14732) | NeurIPS 2026 | 2026-04-16 | ![Star](https://img.shields.io/github/stars/Win-commit/WAV?style=social&label=Star) [GitHub](https://github.com/Win-commit/WAV) |  |
| [**AnySlot: Goal-Conditioned Vision-Language-Action Policies for Zero-Shot Slot-Level Placement**](https://arxiv.org/abs/2604.10432) | arXiv | 2026-04-12 | - |  |
| [**ViVa: A Video-Generative Value Model for Robot Reinforcement Learning**](https://arxiv.org/abs/2604.08168) | arXiv | 2026-04-09 | ![Star](https://img.shields.io/github/stars/GigaAI-research/ViVa?style=social&label=Star) [GitHub](https://github.com/GigaAI-research/ViVa) |  |
| [**Action Images: End-to-End Policy Learning via Multiview Video Generation**](https://arxiv.org/abs/2604.06168) | arXiv | 2026-04-07 | ![Star](https://img.shields.io/github/stars/UMass-Embodied-AGI/ActionImages?style=social&label=Star) [GitHub](https://github.com/UMass-Embodied-AGI/ActionImages) |  |
| [**Veo-Act: How Far Can Frontier Video Models Advance Generalizable Robot Manipulation?**](https://arxiv.org/abs/2604.04502) | arXiv | 2026-04-06 | - |  |
| [**Multi-View Video Diffusion Policy: A 3D Spatio-Temporal-Aware Video Action Model**](https://arxiv.org/abs/2604.03181) | arXiv | 2026-04-03 | [Project](https://lpy1219.github.io/MV-VDP-Web/home_page.html) |  |
| [**S-VAM: Shortcut Video-Action Model by Self-Distilling Geometric and Semantic Foresight**](https://arxiv.org/abs/2603.16195) | arXiv | 2026-03-17 | ![Star](https://img.shields.io/github/stars/Haodong-Yan/S-VAM-Code?style=social&label=Star) [GitHub](https://github.com/Haodong-Yan/S-VAM-Code) |  |
| [**DiT4DiT: Jointly Modeling Video Dynamics and Actions for Generalizable Robot Control**](https://arxiv.org/abs/2603.10448) | arXiv | 2026-03-11 | [Project](https://dit4dit.github.io/) |  |
| [**World2Act: Latent Action Post-Training via Skill-Compositional World Models**](https://arxiv.org/abs/2603.10422) | arXiv | 2026-03-11 | [Project](https://wm2act.github.io/) |  |
| [**Improving Vision-Language-Action Model Fine-Tuning with Structured Stage and Keyframe Supervision**](https://arxiv.org/abs/2606.26801) | IROS 2026 | 2026-06-25 | [Project](https://hi-yuanxu.github.io/StaKe-Web/) | |
| [**DVG-WM: Disentangled Video Generation Enables Efficient Embodied World Model for Robotic Manipulation**](https://arxiv.org/abs/2606.32028) | ECCV 2026 | 2026-06-30 | [Project](https://zyshan0929.github.io/DVGWM/) |  |
| [**World Guidance: World Modeling in Condition Space for Action Generation**](https://arxiv.org/abs/2602.22010) | ICML 2026 | 2026-02-25 | ![Star](https://img.shields.io/github/stars/Selen-Suyue/WoG?style=social&label=Star) [GitHub](https://github.com/Selen-Suyue/WoG) |  |
| [**FRAPPE: Infusing World Modeling into Generalist Policies via Multiple Future Representation Alignment**](https://arxiv.org/abs/2602.17259) | arXiv | 2026-02-19 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/frappe?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/frappe) |  |
| [**GigaBrain-0.5M: a VLA That Learns From World Model-Based Reinforcement Learning**](https://arxiv.org/abs/2602.12099) | arXiv | 2026-02-12 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-brain-0?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-brain-0) |  |
| [**H-WM: Robotic Task and Motion Planning Guided by Hierarchical World Model**](https://arxiv.org/abs/2602.11291) | arXiv | 2026-02-11 | - |  |
| [**Scaling World Model for Hierarchical Manipulation Policies**](https://arxiv.org/abs/2602.10983) | CoRL 2026 | 2026-02-11 | ![Star](https://img.shields.io/github/stars/vista-wm/Vista-WM?style=social&label=Star) [GitHub](https://github.com/vista-wm/Vista-WM) |  |
| [**Say, Dream, and Act: Learning Video World Models for Instruction-Driven Robot Manipulation**](https://arxiv.org/abs/2602.10717) | arXiv | 2026-02-11 | - |  |
| [**Self-Supervised Bootstrapping of Action-Predictive Embodied Reasoning**](https://arxiv.org/abs/2602.08167) | arXiv | 2026-02-09 | - |  |
| [**Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning**](https://arxiv.org/abs/2601.16163) | arXiv | 2026-01-22 | ![Star](https://img.shields.io/github/stars/nvlabs/cosmos-policy?style=social&label=Star) [GitHub](https://github.com/nvlabs/cosmos-policy) |  |
| [**mimic-video: Video-Action Models for Generalizable Robot Control Beyond VLAs**](https://arxiv.org/abs/2512.15692) | arXiv | 2025-12-17 | [Project](https://mimic-video.github.io/) |  |
| [**Vidarc: Embodied Video Diffusion Model for Closed-loop Control**](https://arxiv.org/abs/2512.17661) | arXiv | 2025-12-19 | - |  |
| [**VideoVLA: Video Generators Can Be Generalizable Robot Manipulators**](https://arxiv.org/abs/2512.06963) | NeurIPS 2025 | 2025-12-07 | [Project](https://videovla-nips2025.github.io/) |  |
| [**ManualVLA: A Unified VLA Model for Chain-of-Thought Manual Generation and Robotic Manipulation**](https://arxiv.org/abs/2512.02013) | arXiv | 2025-12-01 | [Project](https://sites.google.com/view/maunalvla/) |  |
| [**GigaWorld-0: World Models as Data Engine to Empower Embodied AI**](https://arxiv.org/abs/2511.19861) | arXiv | 2025-11-25 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-world-0?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-world-0) |  |
| [**Mantis: A Versatile Vision-Language-Action Model with Disentangled Visual Foresight**](https://arxiv.org/abs/2511.16175) | arXiv | 2025-11-20 | ![Star](https://img.shields.io/github/stars/zhijie-group/Mantis?style=social&label=Star) [GitHub](https://github.com/zhijie-group/Mantis) |  |
| [**UniCoD: Enhancing Robot Policy via Unified Continuous and Discrete Representation Learning**](https://arxiv.org/abs/2510.10642) | ICML 2026 | 2025-10-12 | - |  |
| [**ForeAct: Steering Your VLA with Efficient Visual Foresight Planning**](https://arxiv.org/abs/2602.12322) | CVPR 2026 | 2026-02-12 | ![Star](https://img.shields.io/github/stars/mit-han-lab/foreact?style=social&label=Star) [GitHub](https://github.com/mit-han-lab/foreact) |  |
| [**dVLA: Diffusion Vision-Language-Action Model with Multimodal Chain-of-Thought**](https://arxiv.org/abs/2509.25681) | arXiv | 2025-09-30 | - |  |
| [**F1: A Vision-Language-Action Model Bridging Understanding and Generation to Actions**](https://arxiv.org/abs/2509.06951) | arXiv | 2025-09-08 | ![Star](https://img.shields.io/github/stars/InternRobotics/F1-VLA?style=social&label=Star) [GitHub](https://github.com/InternRobotics/F1-VLA) |  |
| [**UP-VLA: A Unified Understanding and Prediction Model for Embodied Agent**](https://arxiv.org/abs/2501.18867) | ICML 2025 | 2025-01-31 | ![Star](https://img.shields.io/github/stars/CladernyJorn/UP-VLA?style=social&label=Star) [GitHub](https://github.com/CladernyJorn/UP-VLA) |  |
| [**CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models**](https://arxiv.org/abs/2503.22020) | CVPR 2025 | 2025-03-27 | [Project](https://cot-vla.github.io/) |  |
| [Seer: **Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation**](https://arxiv.org/abs/2412.15109) | ICLR 2025 | 2024-12-19 | ![Star](https://img.shields.io/github/stars/OpenRobotLab/Seer?style=social&label=Star) [GitHub](https://github.com/OpenRobotLab/Seer/) | Image Prediction |
| [DIARC‑OpenVLA: **Probing a Vision-Language-Action Model for Symbolic States and Integration into a Cognitive Architecture**](https://arxiv.org/abs/2502.04558) | ICAD 2025 | 2025-02-06 | - | State Prediction |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Auxiliary Tasks - Text Goal Extraction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics**](https://arxiv.org/abs/2612.09072) | arXiv | 2026-12-05 | [Project](https://huzican.github.io/GRIP-Project-Page/) |  |
| [**PhysVAM: Physics-oriented Future Value Action Model for Dynamic Object Manipulation**](https://arxiv.org/abs/2611.26105) | arXiv | 2026-11-19 | [Project](https://metarobo.github.io/physvam.github.io/) |  |
| [**LM-X: Explainable Vision--Language--Action Modeling via Progress, Event, and Uncertainty Prediction**](https://arxiv.org/abs/2608.25757) | arXiv | 2026-08-26 | - |  |
| [**Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment**](https://arxiv.org/abs/2607.13429) | arXiv | 2026-07-15 | [Project](https://anchoralignvla.github.io/) |  |
| [**Training Vision-Language-Action Models with Dense Embodied Chain-of-Thought Supervision**](https://arxiv.org/abs/2606.30552) | arXiv | 2026-06-29 | ![Star](https://img.shields.io/github/stars/RUCKBReasoning/ZR-0?style=social&label=Star) [GitHub](https://github.com/RUCKBReasoning/ZR-0) |  |
| [**ThinkingVLA: Interleaved Vision and Language Reasoning for Robotic Manipulation**](https://arxiv.org/abs/2606.17937) | arXiv | 2026-06-16 | [Project](https://fitz135.github.io/thinkingvla.github.io/) |  |
| [**Revisiting Embodied Chain-of-Thought for Generalizable Robot Manipulation**](https://arxiv.org/abs/2606.03784) | arXiv | 2026-06-02 | [Project](https://taoshuaiz.github.io/ERVLA/) |  |
| [**How to Instruct Your Robot: Dense Language Annotations Power Robot Policy Learning**](https://arxiv.org/abs/2605.17077) | arXiv | 2026-05-16 | - |  |
| [**Guide, Think, Act: Interactive Embodied Reasoning in Vision-Language-Action Models**](https://arxiv.org/abs/2605.13632) | ECCV 2026 | 2026-05-13 | ![Star](https://img.shields.io/github/stars/FutianLabs/GTA-VLA?style=social&label=Star) [GitHub](https://github.com/FutianLabs/GTA-VLA) |  |
| [**TriRelVLA: Triadic Relational Structure for Generalizable Embodied Manipulation**](https://arxiv.org/abs/2605.05714) | arXiv | 2026-05-07 | - |  |
| [**MolmoAct2: Action Reasoning Models for Real-world Deployment**](https://arxiv.org/abs/2605.02881) | arXiv | 2026-05-04 | ![Star](https://img.shields.io/github/stars/allenai/molmoact2?style=social&label=Star) [GitHub](https://github.com/allenai/molmoact2) |  |
| [**CodeGraphVLP: Code-as-Planner Meets Semantic-Graph State for Non-Markovian Vision-Language-Action Models**](https://arxiv.org/abs/2604.22238) | arXiv | 2026-04-24 | - |  |
| [**JoyAI-RA 0.1: A Foundation Model for Robotic Autonomy**](https://arxiv.org/abs/2604.20100) | arXiv | 2026-04-22 | [Project](https://joyai-ra.github.io/) |  |
| [**HiVLA: A Visual-Grounded-Centric Hierarchical Embodied Manipulation System**](https://arxiv.org/abs/2604.14125) | arXiv | 2026-04-15 | [Project](https://tianshuoy.github.io/HiVLA-page/) |  |
| [**ReFineVLA: Multimodal Reasoning-Aware Generalist Robotic Policies via Teacher-Guided Fine-Tuning**](https://arxiv.org/abs/2604.17800) | arXiv | 2026-04-20 | - |  |
| [**DualCoT-VLA: Visual-Linguistic Chain of Thought via Parallel Reasoning for Vision-Language-Action Models**](https://arxiv.org/abs/2603.22280) | IROS 2026 | 2026-03-23 | ![Star](https://img.shields.io/github/stars/Livfour/DualCoT-VLA?style=social&label=Star) [GitHub](https://github.com/Livfour/DualCoT-VLA) |  |
| [**VP-VLA: Visual Prompting as an Interface for Vision-Language-Action Models**](https://arxiv.org/abs/2603.22003) | arXiv | 2026-03-23 | ![Star](https://img.shields.io/github/stars/JIA-Lab-research/VP-VLA?style=social&label=Star) [GitHub](https://github.com/JIA-Lab-research/VP-VLA) |  |
| [**RoboAlign: Learning Test-Time Reasoning for Language-Action Alignment in Vision-Language-Action Models**](https://arxiv.org/abs/2603.21341) | arXiv | 2026-03-22 | - |  |
| [**KineVLA: Towards Kinematics-Aware Vision-Language-Action Models with Bi-Level Action Decomposition**](https://arxiv.org/abs/2603.17524) | arXiv | 2026-03-18 | - |  |
| [**VLA-Thinker: Boosting Vision-Language-Action Models through Thinking-with-Image Reasoning**](https://arxiv.org/abs/2603.14523) | arXiv | 2026-03-15 | ![Star](https://img.shields.io/github/stars/steerable-policies/steerable-policies-bridge?style=social&label=Star) [GitHub](https://github.com/steerable-policies/steerable-policies-bridge) |  |
| [**SkillVLA: Tackling Combinatorial Diversity in Dual-Arm Manipulation via Skill Reuse**](https://arxiv.org/abs/2603.03836) | arXiv | 2026-03-04 | - |  |
| [**MEM: Multi-Scale Embodied Memory for Vision Language Action Models**](https://arxiv.org/abs/2603.03596) | arXiv | 2026-03-04 | [Project](https://www.pi.website/research/memory) |  |
| [**HALO: A Unified Vision-Language-Action Model for Embodied Multimodal Chain-of-Thought Reasoning**](https://arxiv.org/abs/2602.21157) | ICML 2026 | 2026-02-24 | - |  |
| [**Steerable Vision-Language-Action Policies for Embodied Reasoning and Hierarchical Control**](https://arxiv.org/abs/2602.13193) | arXiv | 2026-02-13 | ![Star](https://img.shields.io/github/stars/steerable-policies/steerable-policies-bridge?style=social&label=Star) [GitHub](https://github.com/steerable-policies/steerable-policies-bridge) |  |
| [**Recurrent-Depth VLA: Implicit Test-Time Compute Scaling of Vision-Language-Action Models via Latent Iterative Reasoning**](https://arxiv.org/abs/2602.07845) | arXiv | 2026-02-08 | ![Star](https://img.shields.io/github/stars/rd-vla/rd-vla?style=social&label=Star) [GitHub](https://github.com/rd-vla/rd-vla) |  |
| [**StreamVLA: Breaking the Reason-Act Cycle via Completion-State Gating**](https://arxiv.org/abs/2602.01100) | arXiv | 2026-02-01 | - |  |
| [**ReViP: Reducing False Completion in Vision-Language-Action Models with Vision-Proprioception Rebalance**](https://arxiv.org/abs/2601.16667) | arXiv | 2026-01-23 | - |  |
| [**Stable Language Guidance for Vision-Language-Action Models**](https://arxiv.org/abs/2601.04052) | ACL 2026 | 2026-01-07 | - |  |
| [**DualVLA: Building a Generalizable Embodied Agent via Partial Decoupling of Reasoning and Action**](https://arxiv.org/abs/2511.22134) | arXiv | 2025-11-27 | [Project](https://costaliya.github.io/DualVLA/) | |
| [**Embodiment Transfer Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2511.01224) | arXiv | 2025-11-03 | [Project](https://et-vla.github.io/) | |
| [**CycleManip: Enabling Cyclic Task Manipulation via Effective Historical Perception and Understanding**](https://arxiv.org/abs/2512.01022) | CVPR 2026 | 2025-11-30 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/HiF-VLA?style=social&label=Star) [GitHub](https://isee-laboratory.github.io/CycleManip/) |  |
| [**MM-ACT: Learn from Multimodal Parallel Generation to Act**](https://arxiv.org/abs/2512.00975) | CVPR 2026 | 2025-11-30 | ![Star](https://img.shields.io/github/stars/HHYHRHY/MM-ACT?style=social&label=Star) [GitHub](https://github.com/HHYHRHY/MM-ACT) | |
| [**DeepThinkVLA: Enhancing Reasoning Capability of Vision-Language-Action Models**](https://arxiv.org/abs/2511.15669) | arXiv | 2025-10-31 | ![Star](https://img.shields.io/github/stars/wadeKeith/DeepThinkVLA?style=social&label=Star) [GitHub](https://github.com/wadeKeith/DeepThinkVLA) |  |
| [**Vlaser: Vision-Language-Action Model with Synergistic Embodied Reasoning**](https://arxiv.org/abs/2510.11027) | ICLR 2026 | 2025-10-13 | ![Star](https://img.shields.io/github/stars/OpenGVLab/Vlaser?style=social&label=Star) [GitHub](https://github.com/OpenGVLab/Vlaser) | |
| [**CollabVLA: Self-Reflective Vision-Language-Action Model Dreaming Together with Human**](https://arxiv.org/abs/2509.14889) | ICRA 2026 | 2025-09-18 | - | |
| [**VLA-OS: Structuring and Dissecting Planning Representations and Paradigms in Vision-Language-Action Models**](https://arxiv.org/abs/2506.17561) | NeurIPS 2025 | 2025-06-21 | ![Star](https://img.shields.io/github/stars/HeegerGao/VLA-OS?style=social&label=Star) [GitHub](https://github.com/HeegerGao/VLA-OS) | |
| [**OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning**](https://arxiv.org/abs/2505.11917) | ICLR 2026 | 2025-05-17 | ![Star](https://img.shields.io/github/stars/Fanqi-Lin/OneTwoVLA?style=social&label=Star) [GitHub](https://github.com/Fanqi-Lin/OneTwoVLA) | |
| [**Hybrid Training for Vision-Language-Action Models**](https://arxiv.org/abs/2510.00600) | ICLR 2026 | 2025-10-01 | - | |
| [**π<sub>0.5</sub>: a Vision-Language-Action Model with Open-World Generalization**](https://arxiv.org/abs/2504.16054) | CoRL 2025 | 2025-04-22 | [Project](https://www.pi.website/blog/pi05) |  |
| [RAD: **Action-Free Reasoning for Policy Generalization**](https://arxiv.org/abs/2502.03729) | CoRL 2025 | 2025-02-06 | [Project](https://rad-generalization.github.io/) |  |
| [**Emma-X: An Embodied Multimodal Action Model with Grounded Chain of Thought and Look-ahead Spatial Reasoning**](https://arxiv.org/abs/2412.11974) | ACL 2025 | 2024-12-16 | ![Star](https://img.shields.io/github/stars/declare-lab/Emma-X?style=social&label=Star) [GitHub](https://github.com/declare-lab/Emma-X) |  |
| [**RT-H: Action Hierarchies Using Language**](https://arxiv.org/abs/2403.01823) | RSS 2024 | 2024-03-04 | [Project](https://rt-hierarchy.github.io/) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Auxiliary Tasks - Visual Goal Extraction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [**Evo-World: A Lightweight Vision-Language-Action Model with Future Motion Prediction via Optical-Flow Supervision**](https://arxiv.org/abs/2610.12936) | arXiv | 2026-10-09 | ![Star](https://img.shields.io/github/stars/MINT-SJTU/Evo-World?style=social&label=Star) [GitHub](https://github.com/MINT-SJTU/Evo-World) |  |
| [**GroundingPI: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives**](https://arxiv.org/abs/2609.39601) | arXiv | 2026-09-30 | ![Star](https://img.shields.io/github/stars/groundingpi/GroundingPI?style=social&label=Star) [GitHub](https://github.com/groundingpi/GroundingPI) |  |
| [**GIFT: Guided Intermediate Feature Training via Action-Oriented Structural Supervision for Robotic Manipulation**](https://arxiv.org/abs/2609.04193) | arXiv | 2026-09-03 | [Project](https://openphoenix-team.github.io/GIFT-pages/) |  |
| [**Act with Intent: Distilling Behavior Intent for Vision-Language-Action Models**](https://arxiv.org/abs/2608.23478) | arXiv | 2026-08-24 | ![Star](https://img.shields.io/github/stars/Leesangoh/INDI?style=social&label=Star) [GitHub](https://github.com/Leesangoh/INDI) |  |
| [**In-Context VLA: Endowing Vision-Language-Action Models with Language via In-Context Post-Training and Agentic Tool Use**](https://arxiv.org/abs/2608.05738) | arXiv | 2026-08-06 | - |  |
| [**SAM3D-Guided Object-Centric Representation Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2607.25912) | arXiv | 2026-07-28 | - |  |
| [**FlowWAM: Optical Flow as a Unified Action Representation for World Action Models**](https://arxiv.org/abs/2607.13017) | arXiv | 2026-07-14 | ![Star](https://img.shields.io/github/stars/YixiangChen515/FlowWAM?style=social&label=Star) [GitHub](https://github.com/YixiangChen515/FlowWAM) |  |
| [**EgoWAM: World Action Models Beyond Pixels with In-the-Wild Egocentric Human Data**](https://arxiv.org/abs/2607.08436) | arXiv | 2026-07-08 | [Project](https://gatech-rl2.github.io/egowam.github.io/) |  |
| [**RynnWorld-4D: 4D Embodied World Models for Robotic Manipulation**](https://arxiv.org/abs/2607.06559) | arXiv | 2026-07-07 | ![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-4D?style=social&label=Star) [GitHub](https://github.com/alibaba-damo-academy/RynnWorld-4D) |  |
| [**KAM-WM: Kinematic Affordance Maps from Latent World Models for Robot Manipulation**](https://arxiv.org/abs/2607.04652) | arXiv | 2026-07-06 | - |  |
| [**HiMem-WAM: Hierarchical Memory-Gated World Action Models for Robotic Manipulation**](https://arxiv.org/abs/2606.10363) | arXiv | 2026-06-09 | - |  |
| [**AffordanceVLA: A Vision-Language-Action Model Empowering Action Generation through Affordance-Aware Understanding**](https://arxiv.org/abs/2606.06155) | arXiv | 2026-06-04 | ![Star](https://img.shields.io/github/stars/Skywalker-yqz/AffordanceVLA?style=social&label=Star) [GitHub](https://github.com/Skywalker-yqz/AffordanceVLA) |  |
| [**Cloak: Zero-Shot Cross-Embodiment Manipulation by Masking the End-Effector from the VLA**](https://arxiv.org/abs/2606.22836) | arXiv | 2026-06-22 | [Project](https://tml.stanford.edu/cloak/) |  |
| [**μ<sub>0</sub>: A Scalable 3D Interaction-Trace World Model**](https://arxiv.org/abs/2606.13769) | CoRL 2026 | 2026-06-11 | [Project](https://mu0-wm.github.io/) |  |
| [**GIVE: Grounding Human Gestures in Vision-Language-Action Models**](https://arxiv.org/abs/2606.13435) | arXiv | 2026-06-11 | [Project](https://luis-cloud-sg.github.io/GIVE-project/) |  |
| [**Afford-VLA: Action-Aligned Visual Planning via Internalized Affordance**](https://arxiv.org/abs/2605.24203) | arXiv | 2026-05-22 | ![Star](https://img.shields.io/github/stars/RZkiller/AffordVLA?style=social&label=Star) [GitHub](https://github.com/RZkiller/AffordVLA) |  |
| [**GesVLA: Gesture-Aware Vision-Language-Action Model Embedded Representations**](https://arxiv.org/abs/2605.22812) | arXiv | 2026-05-21 | ![Star](https://img.shields.io/github/stars/GWxuan/GesVLA?style=social&label=Star) [GitHub](https://github.com/GWxuan/GesVLA) |  |
| [**Action with Visual Primitives**](https://arxiv.org/abs/2605.22183) | arXiv | 2026-05-21 | [Project](https://kingdroper.github.io/AVP/) |  |
| [**AffordVLA: Injecting Affordance Representations into Vision-Language-Action Models via Implicit Feature Alignment**](https://arxiv.org/abs/2605.17517) | arXiv | 2026-05-17 | - |  |
| [**GazeVLA: Learning Human Intention for Robotic Manipulation**](https://arxiv.org/abs/2604.22615) | arXiv | 2026-04-24 | ![Star](https://img.shields.io/github/stars/lichy2004/GazeVLA?style=social&label=Star) [GitHub](https://github.com/lichy2004/GazeVLA) |  |
| [**OFlow: Injecting Object-Aware Temporal Flow Matching for Robust Robotic Manipulation**](https://arxiv.org/abs/2604.17876) | arXiv | 2026-04-20 | - |  |
| [**Triplet2Track: A Hierarchical System with Object-Centric Representations for Reliable Long-Horizon Manipulation**](https://arxiv.org/abs/2608.22800) | SMC 2026 | 2026-08-24 | - |  |
| [**LaMP: Learning Vision-Language-Action Policies with 3D Scene Flow as Latent Motion Prior**](https://arxiv.org/abs/2603.25399) | ECCV 2026 | 2026-03-26 | [Project](https://summerwxk.github.io/lamp-project-page/) |  |
| [**Gaze-Regularized Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2603.23202) | arXiv | 2026-03-24 | - |  |
| [**See, Plan, Rewind: Progress-Aware Vision-Language-Action Models for Robust Robotic Manipulation**](https://arxiv.org/abs/2603.09292) | arXiv | 2026-03-10 | ![Star](https://img.shields.io/github/stars/TingjunDai/SPRVLA?style=social&label=Star) [GitHub](https://github.com/TingjunDai/SPRVLA) |  |
| [**Xiaomi-Robotics-0: An Open-Sourced Vision-Language-Action Model with Real-Time Execution**](https://arxiv.org/abs/2602.12684) | arXiv | 2026-02-13 | ![Star](https://img.shields.io/github/stars/XiaomiRobotics/Xiaomi-Robotics-0?style=social&label=Star) [GitHub](https://github.com/XiaomiRobotics/Xiaomi-Robotics-0) |  |
| [**Differentiate-and-Inject: Enhancing VLAs via Functional Differentiation Induced by In-Parameter Structural Reasoning**](https://arxiv.org/abs/2602.07541) | arXiv | 2026-02-07 | - |  |
| [**VISTA: Enhancing Visual Conditioning via Track-Following Preference Optimization in Vision-Language-Action Models**](https://arxiv.org/abs/2602.05049) | arXiv | 2026-02-04 | [Project](https://vista-vla.github.io/) |  |
| [**GuidedVLA: Specifying Task-Relevant Factors via Plug-and-Play Action Attention Specialization**](https://arxiv.org/abs/2605.12369) | RSS 2026 | 2026-05-12 | ![Star](https://img.shields.io/github/stars/GuidedVLA/GuidedVLA?style=social&label=Star) [GitHub](https://github.com/GuidedVLA/GuidedVLA) |  |
| [**Clutter-Resistant Vision-Language-Action Models through Object-Centric and Geometry Grounding**](https://arxiv.org/abs/2512.22519) | arXiv | 2025-12-27 | ![Star](https://img.shields.io/github/stars/UARK-AICV/OBEYED_VLA?style=social&label=Star) [GitHub](https://github.com/UARK-AICV/OBEYED_VLA) |  |
| [**Robotic VLA Benefits from Joint Learning with Motion Image Diffusion**](https://arxiv.org/abs/2512.18007) | arXiv | 2025-12-19 | [Project](https://vla-motion.github.io/) |  |
| [**Mind to Hand: Purposeful Robotic Control via Embodied Reasoning**](https://arxiv.org/abs/2512.08580) | arXiv | 2025-12-09 | [Project](https://www.astribot.com/en/research/Lumo1) |  |
| [**Unifying Perception and Action: A Hybrid-Modality Pipeline with Implicit Visual Chain-of-Thought for Robotic Action Generation**](https://arxiv.org/abs/2511.19859) | arXiv | 2025-11-25 | - |  |
| [**GigaBrain-0: A World Model-Powered Vision-Language-Action Model**](https://arxiv.org/abs/2510.19430) | arXiv | 2025-10-22 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-brain-0?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-brain-0) |  |
| [**Action-Sketcher: From Reasoning to Action via Visual Sketches for Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2601.01618) | CVPR 2026 | 2026-01-04 | ![Star](https://img.shields.io/github/stars/FlagOpen/Action-Sketcher?style=social&label=Star) [GitHub](https://github.com/FlagOpen/Action-Sketcher) |  |
| [**HiF-VLA: Hindsight, Insight and Foresight through Motion Representation for Vision-Language-Action Models**](https://arxiv.org/abs/2512.09928) | CVPR 2026 | 2025-12-10 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/HiF-VLA?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/HiF-VLA) |  |
| [**NoTVLA: Narrowing of Dense Action Trajectories for Generalizable Robot Manipulation**](https://arxiv.org/abs/2510.03895) | arXiv | 2025-10-04 | - | |
| [**IA-VLA: Input Augmentation for Vision-Language-Action models in Settings with Semantically Complex Tasks**](https://arxiv.org/abs/2509.24768) | arXiv | 2025-09-29 | [Project](https://sites.google.com/view/ia-vla) | |
| [**Pixel Motion Diffusion is What We Need for Robot Control**](https://arxiv.org/abs/2509.22652) | CVPR 2026 | 2025-09-26 | [Project](https://nero1342.github.io/DAWN/) | |
| [**RoboInter: A Holistic Intermediate Representation Suite Towards Robotic Manipulation**](https://arxiv.org/abs/2602.09973) | ICLR 2026 | 2026-02-10 | ![Star](https://img.shields.io/github/stars/InternRobotics/RoboInter?style=social&label=Star) [GitHub](https://github.com/InternRobotics/RoboInter) |  |
| [**PixelVLA: Advancing Pixel-level Understanding in Vision-Language-Action Model**](https://arxiv.org/abs/2511.01571) | ICLR 2026 | 2025-11-03 | [Project](https://wenqiliang.github.io/PixelVLA/) |  |
| [**EO-1: Interleaved Vision-Text-Action Pretraining for General Robot Control**](https://arxiv.org/abs/2508.21112) | arXiv | 2025-08-28 | [Project](https://eo-robotics.ai/eo-1) | visual trace + text reasoning |
| [**FlowVLA: Thinking in Motion with a Visual Chain of Thought**](https://arxiv.org/abs/2508.18269) | arXiv | 2025-08-25 | [Project](https://irpn-lab.github.io/FlowVLA/) | Flow |
| [**Information-Theoretic Graph Fusion with Vision-Language-Action Model for Policy Reasoning and Dual Robotic Control**](https://www.arxiv.org/abs/2508.05342) | IF 2026 | 2025-08-07 | - | Segmentation |
| [**Focusing on What Matters: Object-Agent-centric Tokenization for Vision Language Action Models**](https://arxiv.org/abs/2509.23655) | CoRL 2025 | 2025-09-28 | - | Detection |
| [**ControlVLA: Few-shot Object-centric Adaptation for Pre-trained Vision-Language-Action Models**](https://arxiv.org/abs/2506.16211) | CoRL 2025 | 2025-06-19 | ![Star](https://img.shields.io/github/stars/ControlVLA/ControlVLA?style=social&label=Star) [GitHub](https://github.com/ControlVLA/ControlVLA) | Segmentation |
| [**GraspVLA: a Grasping Foundation Model Pre-trained on Billion-scale Synthetic Action Data**](https://arxiv.org/abs/2505.03233) | CoRL 2025 | 2025-05-06 | ![Star](https://img.shields.io/github/stars/PKU-EPIC/GraspVLA?style=social&label=Star) [GitHub](https://github.com/PKU-EPIC/GraspVLA) |  |
| [ECoT-Lite: **Training Strategies for Efficient Embodied Reasoning**](https://arxiv.org/abs/2505.08243) | CoRL 2025 | 2025-05-13 | - | |
| [**CrayonRobo: Object-Centric Prompt-Driven Vision-Language-Action Model for Robotic Manipulation**](https://arxiv.org/abs/2505.02166) | CVPR 2025 | 2025-05-04 | - | Contact Point, Visual Trace |
| [**A0: An Affordance-Aware Hierarchical Model for General Robotic Manipulation**](https://arxiv.org/abs/2504.12636) | ICCV 2025 | 2025-04-17 | ![Star](https://img.shields.io/github/stars/A-embodied/A0?style=social&label=Star) [GitHub](https://github.com/A-embodied/A0) | Keypoints |
| [**TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness for Generalist Robotic Policies**](https://arxiv.org/abs/2412.10345) | ICLR 2025 | 2024-12-13 | ![Star](https://img.shields.io/github/stars/umd-huang-lab/tracevla?style=social&label=Star) [GitHub](https://github.com/umd-huang-lab/tracevla) | Visual Trace |
| [ECoT: **Robotic Control via Embodied Chain-of-Thought Reasoning**](https://arxiv.org/abs/2407.08693) | CoRL 2024 | 2024-07-11 | ![Star](https://img.shields.io/github/stars/MichalZawalski/embodied-CoT?style=social&label=Star) [GitHub](https://github.com/MichalZawalski/embodied-CoT/) |  |
| [**LLARVA: Vision-Action Instruction Tuning Enhances Robot Learning**](https://arxiv.org/abs/2406.11815) | CoRL 2024 | 2024-06-17 | ![Star](https://img.shields.io/github/stars/Dantong88/LLARVA?style=social&label=Star) [GitHub](https://github.com/Dantong88/LLARVA) | Visual Trace |
| [MOO: **Open-World Object Manipulation using Pre-trained Vision-Language Models**](https://arxiv.org/abs/2303.00905) | CoRL 2023 | 2023-03-02 | [Project](https://robot-moo.github.io/) | BBox |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Auxiliary Tasks - Action/Other Goals
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**CAC-VLA: Context-Gated Action Conditioning for Vision-Language-Action Models**](https://arxiv.org/abs/2607.04816) | arXiv | 2026-07-06 | - |  |
| [**Coarse-to-Control: Action-Token Planning for Vision-Language-Action Models**](https://arxiv.org/abs/2606.07107) | arXiv | 2026-06-05 | - |  |
| [**Can Explicit Physical Feasibility Benefit VLA Learning? An Empirical Study**](https://arxiv.org/abs/2604.17896) | arXiv | 2026-04-20 | - |  |
| [**ProgressVLA: Progress-Guided Diffusion Policy for Vision-Language Robotic Manipulation**](https://arxiv.org/abs/2603.27670) | arXiv | 2026-03-29 | - |  |
| [**ACoT-VLA: Action Chain-of-Thought for Vision-Language-Action Models**](https://arxiv.org/abs/2601.11404) | CVPR 2026 | 2026-01-16 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Auxiliary Tasks - Reconstruction
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**MLA: A Multisensory Language-Action Model for Multimodal Understanding and Forecasting in Robotic Manipulation**](https://arxiv.org/abs/2509.26642) | ICRA 2026 | 2025-09-30 | [Project](https://sites.google.com/view/open-mla) | |
| [**ReconVLA: Reconstructive Vision-Language-Action Model as Effective Robot Perceiver**](https://arxiv.org/abs/2508.10333) | AAAI 2026 | 2025-08-23 | ![Star](https://img.shields.io/github/stars/Chowzy069/Reconvla?style=social&label=Star) [GitHub](https://github.com/Chowzy069/Reconvla) | |
| [**DreamVLA: A Vision-Language-Action Model Dreamed with Comprehensive World Knowledge**](https://arxiv.org/abs/2507.04447) | NeurIPS 2025 | 2025-07-13 | ![Star](https://img.shields.io/github/stars/Zhangwenyao1/DreamVLA?style=social&label=Star) [GitHub](https://github.com/Zhangwenyao1/DreamVLA) | |
| [GO-1: **AgiBot World Colosseo: A Large-scale Manipulation Platform for Scalable and Intelligent Embodied Systems**](https://arxiv.org/abs/2503.06669) | IROS 2025 | 2025-03-09 | ![Star](https://img.shields.io/github/stars/OpenDriveLab/AgiBot-World?style=social&label=Star) [GitHub](https://github.com/OpenDriveLab/AgiBot-World) |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Structured Vision Language Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Hierarchical VLA_|
| [**Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation**](https://arxiv.org/abs/2612.19032) | arXiv | 2026-12-11 | [Project](https://visual-thought-action-model.github.io/) |  |
| [**Steer-S1: Scaling World-Action Models via Steerability Pretraining**](https://arxiv.org/abs/2612.15277) | arXiv | 2026-12-09 | ![Star](https://img.shields.io/github/stars/hanyangyu1021/Steer-S1?style=social&label=Star) [GitHub](https://github.com/hanyangyu1021/Steer-S1) |  |
| [**τ<sub>0</sub>-VLA: a Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation**](https://arxiv.org/abs/2608.16885) | arXiv | 2026-08-17 | ![Star](https://img.shields.io/github/stars/sii-research/tau-0-vla?style=social&label=Star) [GitHub](https://github.com/sii-research/tau-0-vla) |  |
| [**GigaBrain-0.7: Scaling Embodied Foundation Models to Emergent Capabilities with a Three-System Architecture**](https://arxiv.org/abs/2608.15875) | arXiv | 2026-08-16 | ![Star](https://img.shields.io/github/stars/open-gigaai/giga-brain-0?style=social&label=Star) [GitHub](https://github.com/open-gigaai/giga-brain-0) |  |
| [**What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents**](https://arxiv.org/abs/2606.10267) | arXiv | 2026-06-09 | [Project](https://jiahenghu.github.io/hi-vla/) |  |
| [**CT-VAM: A Cerebello-Thalamic-Inspired Vision-Action Model for Efficient Visuomotor Control**](https://arxiv.org/abs/2606.09572) | arXiv | 2026-06-08 | [Project](https://embodied-ai-research.github.io/ct-vam/) |  |
| [**HSC-VLA: Hierarchical Scene-Clearing for Robust Bimanual Manipulation in Dense Clutter**](https://arxiv.org/abs/2603.07484) | arXiv | 2026-03-08 | - |  |
| [**Bring My Cup! Personalizing Vision-Language-Action Models with Visual Attentive Prompting**](https://arxiv.org/abs/2512.20014) | ICML 2026 | 2025-12-23 | - |  |
| [**GraSP-VLA: Graph-based Symbolic Action Representation for Long-Horizon Planning with VLA Policies**](https://arxiv.org/abs/2511.04357) | arXiv | 2025-11-06 | - |  |
| [**MemER: Scaling Up Memory for Robot Control via Experience Retrieval**](https://arxiv.org/abs/2510.20328) | ICLR 2026 | 2025-10-23 | [Project](https://jen-pan.github.io/memer/) |  |
| [**HyperVLA: Efficient Inference in Vision-Language-Action Models via Hypernetworks**](https://arxiv.org/abs/2510.04898) | arXiv | 2025-10-06 | ![Star](https://img.shields.io/github/stars/MasterXiong/Hyper-VLA?style=social&label=Star) [GitHub](https://github.com/MasterXiong/Hyper-VLA) |  |
| [**Boosting Embodied AI Agents through Perception-Generation Disaggregation and Asynchronous Pipeline Execution**](https://arxiv.org/abs/2509.09560) | arXiv | 2025-09-11 | - |  |
| [**Robix: A Unified Model for Robot Interaction, Reasoning and Planning**](https://arxiv.org/abs/2509.01106) | arXiv | 2025-09-01 | [Project](https://robix-seed.github.io/robix/) |  |
| [**HiBerNAC: Hierarchical Brain-emulated Robotic Neural Agent Collective for Disentangling Complex Manipulation**](https://arxiv.org/abs/2506.08296) | arXiv | 2025-06-09 | - |  |
| [**Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models**](https://arxiv.org/abs/2502.19417) | ICML 2025 | 2025-02-26 | [Project](https://www.pi.website/research/hirobot) |  |
| [**PIVOT-R: Primitive-Driven Waypoint-Aware World Model for Robotic Manipulation**](https://arxiv.org/abs/2410.10394) | NeurIPS 2024 | 2024-10-14 | ![Star](https://img.shields.io/github/stars/abliao/PIVOT-R?style=social&label=Star) [GitHub](http://github.com/abliao/PIVOT-R) |  |
| _Dual-System VLA_|
| [**NebulaVLA: A Dual-Frequency Vision-Language-Action Model With Guide Action for Robotic Manipulation**](https://arxiv.org/abs/2608.16503) | arXiv | 2026-08-17 | - | |
| [**Latency-Tolerant Cloud-Edge Collaborative Vision-Language-Action Models via Emergent Representational Specialization**](https://arxiv.org/abs/2608.00569) | arXiv | 2026-08-01 | - | |
| [**Cortex: A Bidirectionally Aligned Embodied Agent Framework for Long-horizon Manipulation**](https://arxiv.org/abs/2607.05377) | arXiv | 2026-07-06 | ![Star](https://img.shields.io/github/stars/steinate/Cortex?style=social&label=Star) [GitHub](https://github.com/steinate/Cortex) | |
| [**DSWAM: A Dual-System World Action Foundation Model for Fine-Grained Robot Manipulation**](https://arxiv.org/abs/2607.04927) | arXiv | 2026-07-06 | [Project](https://ds-wam.github.io/) | |
| [**UniFS: Unified Fast-to-Slow Hierarchical Architecture for Vision-Language-Action Models**](https://arxiv.org/abs/2606.22794) | arXiv | 2026-06-22 | ![Star](https://img.shields.io/github/stars/linsun449/UniFS?style=social&label=Star) [GitHub](https://github.com/linsun449/UniFS) | |
| [**DIAL: Decoupling Intent and Action via Latent World Modeling for End-to-End VLA**](https://arxiv.org/abs/2603.29844) | arXiv | 2026-03-31 | ![Star](https://img.shields.io/github/stars/xpeng-robotics/DIAL?style=social&label=Star) [GitHub](https://github.com/xpeng-robotics/DIAL) | |
| [**Libra-VLA: Achieving Learning Equilibrium via Asynchronous Coarse-to-Fine Dual-System**](https://arxiv.org/abs/2604.24921) | ACL 2026 | 2026-04-27 | [Project](https://libra-vla.github.io/) | |
| [**Asynchronous Fast-Slow Vision-Language-Action Policies for Whole-Body Robotic Manipulation**](https://arxiv.org/abs/2512.20188) | arXiv | 2025-12-23 | - | |
| [**Galaxy Open-World Dataset and G0 Dual-System VLA Model**](https://arxiv.org/abs/2509.00576) | ICRA 2026 | 2025-08-30 | ![Star](https://img.shields.io/github/stars/OpenGalaxea/G0?style=social&label=Star) [GitHub](https://github.com/OpenGalaxea/G0) | |
| [**TriVLA: A Unified Triple-System-Based Unified Vision-Language-Action Model for General Robot Control**](https://arxiv.org/abs/2507.01424) | arXiv | 2025-07-01 | [Project](https://zhenyangliu.github.io/TriVLA/) | |
| [**RationalVLA: A Rational Vision-Language-Action Model with Dual System**](https://arxiv.org/abs/2506.10826) | arXiv | 2025-06-12 | [Project](https://irpn-eai.github.io/rational_vla) | |
| [**Fast-in-Slow: A Dual-System Foundation Model Unifying Fast Manipulation within Slow Reasoning**](https://arxiv.org/abs/2506.01953) | NeurIPS 2025 | 2025-06-02 | ![Star](https://img.shields.io/github/stars/CHEN-H01/Fast-in-Slow?style=social&label=Star) [GitHub](https://github.com/CHEN-H01/Fast-in-Slow) |  |
| [**Hume: Introducing System-2 Thinking in Visual-Language-Action Model**](https://arxiv.org/abs/2505.21432) | arXiv | 2025-05-27 | ![Star](https://img.shields.io/github/stars/hume-vla/hume?style=social&label=Star) [GitHub](https://github.com/hume-vla/hume) | |
| [**OpenHelix: A Short Survey, Empirical Analysis, and Open-Source Dual-System VLA Model for Robotic Manipulation**](https://arxiv.org/abs/2505.03912) | arXiv | 2025-05-06 | ![Star](https://img.shields.io/github/stars/OpenHelix-robot/OpenHelix?style=social&label=Star) [GitHub](https://github.com/OpenHelix-robot/OpenHelix) |  |
| [RoboDual: **Towards Synergistic, Generalized, and Efficient Dual-System for Robotic Manipulation**](https://arxiv.org/abs/2410.08001) | arXiv | 2024-10-10 | ![Star](https://img.shields.io/github/stars/OpenDriveLab/RoboDual?style=social&label=Star) [GitHub](https://github.com/OpenDriveLab/RoboDual) |  |
| [**HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers**](https://arxiv.org/abs/2410.05273) | CoRL 2024 | 2024-09-12 | - | IL, RepL, Hierarchical, Poliy Head |
| [DP-VLA: **A Dual Process VLA: Efficient Robotic Manipulation Leveraging VLM**](https://arxiv.org/abs/2410.15549) | CoRL 2024 | 2024-10-21 | - |  |
| [LCB: **From LLMs to Actions: Latent Codes as Bridges in Hierarchical Robot Control**](https://arxiv.org/abs/2405.04798) | IROS 2024 | 2024-05-08 | [Project](https://fredshentu.github.io/LCB_site/) | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Efficiency
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Small Model_ |
| [**What Makes an Efficient VLA? Navigating Action-Head Design, Scaling, and Latency**](https://arxiv.org/abs/2609.13984) | arXiv | 2026-09-12 | ![Star](https://img.shields.io/github/stars/MindVLA-Team/EFFVLA?style=social&label=Star) [GitHub](https://github.com/MindVLA-Team/EFFVLA) | |
| [**CoTinyVLA: Chain-of-Thought Distillation for a Sub-Billion-Parameter Vision-Language-Action Model**](https://arxiv.org/abs/2607.25487) | arXiv | 2026-07-28 | ![Star](https://img.shields.io/github/stars/BrainJellyPie/CoTinyVLA?style=social&label=Star) [GitHub](https://github.com/BrainJellyPie/CoTinyVLA) | |
| [**Realtime-VLA FLASH: Speculative Inference Framework for Diffusion-based VLAs**](https://arxiv.org/abs/2605.13778) | arXiv | 2026-05-13 | ![Star](https://img.shields.io/github/stars/dexmal/realtime-vla-flash?style=social&label=Star) [GitHub](https://github.com/dexmal/realtime-vla-flash) | |
| [**PokeVLA: Empowering Pocket-Sized Vision-Language-Action Model with Comprehensive World Knowledge Guidance**](https://arxiv.org/abs/2604.20834) | arXiv | 2026-04-22 | [Project](https://getterupper.github.io/PokeVLA/) | |
| [**SimVLA: A Simple VLA Baseline for Robotic Manipulation**](https://arxiv.org/abs/2602.18224) | arXiv | 2026-02-20 | ![Star](https://img.shields.io/github/stars/LUOyk1999/SimVLA?style=social&label=Star) [GitHub](https://github.com/LUOyk1999/SimVLA) | |
| [**SwiftVLA: Unlocking Spatiotemporal Dynamics for Lightweight VLA Models at Minimal Overhead**](https://arxiv.org/abs/2512.00903) | arXiv | 2025-11-30 | ![Star](https://img.shields.io/github/stars/GigaAI-research/SwiftVLA?style=social&label=Star) [GitHub](https://github.com/GigaAI-research/SwiftVLA) |  |
| [**ActDistill: General Action-Guided Self-Derived Distillation for Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2511.18082) | arXiv | 2025-11-22 | ![Star](https://img.shields.io/github/stars/gooogleshanghai/ActDistill?style=social&label=Star) [GitHub](https://github.com/gooogleshanghai/ActDistill) |  |
| [**MergeVLA: Cross-Skill Model Merging Toward a Generalist Vision-Language-Action Agent**](https://arxiv.org/abs/2511.18810) | CVPR 2026 | 2025-11-24 | ![Star](https://img.shields.io/github/stars/MergeVLA/MergeVLA?style=social&label=Star) [GitHub](https://github.com/MergeVLA/MergeVLA) |  |
| [**Evo-1: Lightweight Vision-Language-Action Model with Preserved Semantic Alignment**](https://arxiv.org/abs/2511.04555) | CVPR 2026 | 2025-11-06 | ![Star](https://img.shields.io/github/stars/MINT-SJTU/Evo-1?style=social&label=Star) [GitHub](https://github.com/MINT-SJTU/Evo-1) |  |
| [**NanoVLA: Routing Decoupled Vision-Language Understanding for Nano-sized Generalist Robotic Policies**](https://arxiv.org/abs/2510.25122) | arXiv | 2025-10-29 | - |  |
| [**Rethinking the Practicality of Vision-language-action Model: A Comprehensive Benchmark and An Improved Baseline**](https://arxiv.org/abs/2602.22663) | ICRA 2026 | 2026-02-26 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/LLaVA-VLA?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/LLaVA-VLA) | |
| [**EdgeVLA: Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2507.14049) | IROSW 2024 | 2025-07-18 | - | |
| [**SmolVLA: A Vision-Language-Action Model  for Affordable and Efficient Robotics**](https://arxiv.org/abs/2506.01844) | arXiv | 2025-06-02 | ![Star](https://img.shields.io/github/stars/huggingface/lerobot?style=social&label=Star) [GitHub](https://github.com/huggingface/lerobot) | |
| [**NORA: A Small Open-Sourced Generalist Vision Language Action Model for Embodied Tasks**](https://arxiv.org/abs/2504.19854) | arXiv | 2025-04-28 | ![Star](https://img.shields.io/github/stars/declare-lab/nora?style=social&label=Star) [GitHub](https://github.com/declare-lab/nora) |  |
| [**FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Action Flow Policies**](https://arxiv.org/abs/2509.04996) | CoRL 2025 | 2025-09-05 | ![Star](https://img.shields.io/github/stars/intuitive-robots/flower_vla_calvin?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/flower_vla_calvin) |  |
| [**TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2409.12514) | RA-L 2025 | 2024-09-19 | ![Star](https://img.shields.io/github/stars/liyaxuanliyaxuan/TinyVLA?style=social&label=Star) [GitHub](https://github.com/liyaxuanliyaxuan/TinyVLA) |  |
| _Part of Model_ |
| [**Drop-Then-Recovery: How Redundant Are Vision-Language-Action Models?**](https://arxiv.org/abs/2606.27755) | arXiv | 2026-06-26 | ![Star](https://img.shields.io/github/stars/s1ghhh/VLADrop?style=social&label=Star) [GitHub](https://github.com/s1ghhh/VLADrop) | |
| [**Finetuning Vision-Language-Action Models Requires Fewer Layers Than You Think**](https://arxiv.org/abs/2606.20246) | arXiv | 2026-06-18 | ![Star](https://img.shields.io/github/stars/jibby2803/CLP_VLA?style=social&label=Star) [GitHub](https://github.com/jibby2803/CLP_VLA) | |
| [**Revisiting Parameter Redundancy in Vision-Language-Action Models: Insights from VLM-to-VLA Adaptation**](https://arxiv.org/abs/2606.31382) | ECCV 2026 | 2026-06-30 | ![Star](https://img.shields.io/github/stars/Niannnnnn/VLA_Parameter_Redundancy_VLM2VLA?style=social&label=Star) [GitHub](https://github.com/Niannnnnn/VLA_Parameter_Redundancy_VLM2VLA) | |
| [**DySL-VLA: Efficient Vision-Language-Action Model Inference via Dynamic-Static Layer-Skipping for Robot Manipulation**](https://arxiv.org/abs/2602.22896) | arXiv | 2026-02-26 | ![Star](https://img.shields.io/github/stars/PKU-SEC-Lab/DYSL_VLA?style=social&label=Star) [GitHub](https://github.com/PKU-SEC-Lab/DYSL_VLA) | |
| [**Shallow-π: Knowledge Distillation for Flow-based VLAs**](https://arxiv.org/abs/2601.20262) | arXiv | 2026-01-28 | ![Star](https://img.shields.io/github/stars/icsl-Jeon/openpi?style=social&label=Star) [GitHub](https://github.com/icsl-Jeon/openpi) | |
| [**A1: A Fully Transparent Open-Source, Adaptive and Efficient Truncated Vision-Language-Action Model**](https://arxiv.org/abs/2604.05672) | CVPR 2026 | 2026-04-07 | ![Star](https://img.shields.io/github/stars/ATeam-Research/A1?style=social&label=Star) [GitHub](https://github.com/ATeam-Research/A1) | |
| [**MoLe-VLA: Dynamic Layer-skipping Vision Language Action Model via Mixture-of-Layers for Efficient Robot Manipulation**](https://arxiv.org/abs/2503.20384) | AAAI 2026 | 2025-03-26 | ![Star](https://img.shields.io/github/stars/RoyZry98/MoLe-VLA-Pytorch?style=social&label=Star) [GitHub](https://github.com/RoyZry98/MoLe-VLA-Pytorch/) |  |
| [**EfficientVLA: Training-Free Acceleration and Compression for Vision-Language-Action Models**](https://arxiv.org/abs/2506.10100) | NeurIPS 2025 | 2025-06-11 | ![Star](https://img.shields.io/github/stars/YantaiYang-05/EfficientVLA?style=social&label=Star) [GitHub](https://github.com/YantaiYang-05/EfficientVLA) | |
| [**DeeR-VLA: Dynamic Inference of Multimodal Large Language Models for Efficient Robot Execution**](https://arxiv.org/abs/2411.02359) | NeurIPS 2024 | 2024-11-04 | ![Star](https://img.shields.io/github/stars/yueyang130/DeeR-VLA?style=social&label=Star) [GitHub](https://github.com/yueyang130/DeeR-VLA) |  |
| _Draft Model_ |
| [**SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding**](https://arxiv.org/abs/2612.05210) | arXiv | 2026-12-03 | - | |
| [**TwoPass: Draft-Guided Few-Step Video Prediction for Robotic Manipulation**](https://arxiv.org/abs/2611.25553) | arXiv | 2026-11-19 | ![Star](https://img.shields.io/github/stars/PlantPotatoOnMoon/TwoPass?style=social&label=Star) [GitHub](https://github.com/PlantPotatoOnMoon/TwoPass) | |
| _Model Quantization_ |
| [**VLAQuantBench: Closed-Loop Evaluation of Post-Training Quantization for Vision-Language-Action Models**](https://arxiv.org/abs/2609.25376) | arXiv | 2026-09-21 | ![Star](https://img.shields.io/github/stars/jiuyixu25/VLAQuantBench?style=social&label=Star) [GitHub](https://github.com/jiuyixu25/VLAQuantBench) | |
| [**Mix-QVLA: Task-Evidence-Aware Mixed-Precision Quantization of Vision-Language-Action Models**](https://arxiv.org/abs/2606.19565) | arXiv | 2026-06-17 | - | |
| [**ActQuant: Sub-4-bit Action-Guided Quantization for Vision-Language-Action Models**](https://arxiv.org/abs/2605.24011) | arXiv | 2026-05-19 | ![Star](https://img.shields.io/github/stars/arashakb/ActQuant?style=social&label=Star) [GitHub](https://github.com/arashakb/ActQuant) | |
| [**DA-PTQ: Drift-Aware Post-Training Quantization for Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2604.11572) | arXiv | 2026-04-13 | - | |
| [**Device-Conditioned Neural Architecture Search for Efficient Robotic Manipulation**](https://arxiv.org/abs/2604.10170) | arXiv | 2026-04-11 | - | |
| [**DyQ-VLA: Temporal-Dynamic-Aware Quantization for Embodied Vision-Language-Action Models**](https://arxiv.org/abs/2603.07904) | arXiv | 2026-03-09 | - | |
| [**HBVLA: Pushing 1-Bit Post-Training Quantization for Vision-Language-Action Models**](https://arxiv.org/abs/2602.13710) | arXiv | 2026-02-14 | - | |
| [**Quantization-Aware Imitation-Learning for Resource-Efficient Robotic Control**](https://arxiv.org/abs/2412.01034) | arXiv | 2024-12-02 | - | |
| [**QuantVLA: Scale-Calibrated Post-Training Quantization for Vision-Language-Action Models**](https://arxiv.org/abs/2602.20309) | CVPR 2026 | 2026-02-23 | [Project](https://quantvla.github.io/) | |
| [**QVLA: Not All Channels Are Equal in Vision-Language-Action Model's Quantization**](https://arxiv.org/abs/2602.03782) | ICLR 2026 | 2026-02-03 | ![Star](https://img.shields.io/github/stars/AutoLab-SAI-SJTU/QVLA?style=social&label=Star) [GitHub](https://github.com/AutoLab-SAI-SJTU/QVLA) | |
| [**BitVLA: 1-bit Vision-Language-Action Models for Robotics Manipulation**](https://arxiv.org/abs/2506.07530) | arXiv | 2025-06-09 | ![Star](https://img.shields.io/github/stars/ustcwhy/BitVLA?style=social&label=Star) [GitHub](https://github.com/ustcwhy/BitVLA) | |
| [**Saliency-Aware Quantized Imitation Learning for Efficient Robotic Control**](https://arxiv.org/abs/2505.15304) | ICCV 2025 | 2025-05-21 | - | |
| _PEFT_ |
| [**ProLA: Proprioception-Aware Low-Rank Adaptation for Vision-Language-Action Models**](https://arxiv.org/abs/2612.01526) | arXiv | 2026-12-01 | [Project](https://aim-skku.github.io/ProLA/) | |
| [**PhaseLoRA: Control-Regime-Conditioned Low-Rank Adaptation for Continuous-Action Vision-Language-Action Policies**](https://arxiv.org/abs/2608.15285) | arXiv | 2026-08-15 | ![Star](https://img.shields.io/github/stars/Grinffin/PhaseLoRA?style=social&label=Star) [GitHub](https://github.com/Grinffin/PhaseLoRA) | |
| [**VLA-Pro: Cross-Task Procedural Memory Transfer for Vision-Language-Action Models**](https://arxiv.org/abs/2605.29562) | NeurIPS 2026 | 2026-05-28 | ![Star](https://img.shields.io/github/stars/ketchup45/VLA-Pro?style=social&label=Star) [GitHub](https://github.com/ketchup45/VLA-Pro) | |
| [**CrossVLA: Cross-Paradigm Post-Training and Inference Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2605.21854) | arXiv | 2026-05-21 | ![Star](https://img.shields.io/github/stars/lz-googlefycy/vla-lab?style=social&label=Star) [GitHub](https://github.com/lz-googlefycy/vla-lab) | |
| [**VLA-GSE: Boosting Parameter-Efficient Fine-Tuning in VLA with Generalized and Specialized Experts**](https://arxiv.org/abs/2605.06175) | arXiv | 2026-05-07 | ![Star](https://img.shields.io/github/stars/YuhuaJiang2002/VLA-GSE?style=social&label=Star) [GitHub](https://github.com/YuhuaJiang2002/VLA-GSE) | |
| [**M<sup>2</sup>-VLA: Boosting Vision-Language Models for Generalizable Manipulation via Layer Mixture and Meta-Skills**](https://arxiv.org/abs/2604.24182) | arXiv | 2026-04-27 | - | |
| [**FocusVLA: Focused Visual Utilization for Vision-Language-Action Models**](https://arxiv.org/abs/2603.28740) | CoRL 2026 | 2026-03-30 | - | |
| [**CORAL: Scalable Multi-Task Robot Learning via LoRA Experts**](https://arxiv.org/abs/2603.09298) | arXiv | 2026-03-10 | ![Star](https://img.shields.io/github/stars/LUOyk1999/CORAL?style=social&label=Star) [GitHub](https://github.com/LUOyk1999/CORAL) | |
| [**Adaptive Capacity Allocation for Vision Language Action Fine-tuning**](https://arxiv.org/abs/2603.07404) | ICRA 2026 | 2026-03-08 | ![Star](https://img.shields.io/github/stars/dhkim-furiosa/LoRA-SP?style=social&label=Star) [GitHub](https://github.com/dhkim-furiosa/LoRA-SP) | |
| [**VLA-Adapter: An Effective Paradigm for Tiny-Scale Vision-Language-Action Model**](https://arxiv.org/abs/2509.09372) | AAAI 2026 | 2025-09-11 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/VLA-Adapter?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/VLA-Adapter) |  |
| [**TAIL: Task-specific Adapters for Imitation Learning with Large Pretrained Models**](https://arxiv.org/abs/2310.05905) | ICLR 2024 | 2023-10-09 | - | |
| _Distillation_ |
| [**Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models**](https://arxiv.org/abs/2612.05733) | arXiv | 2026-12-03 | ![Star](https://img.shields.io/github/stars/adaptive-vla-reasoning/adaptive-vla-reasoning?style=social&label=Star) [GitHub](https://github.com/adaptive-vla-reasoning/adaptive-vla-reasoning) |  |
| [**DriftWAM: Faster World-Action Models via Action-Aware Video Drifting**](https://arxiv.org/abs/2611.33797) | arXiv | 2026-11-25 | [Project](https://minyangli.github.io/driftwam-project-page/) |  |
| [**LeanWAM: Learning Latent World Action Models from Frozen Video Models**](https://arxiv.org/abs/2611.31740) | arXiv | 2026-11-24 | ![Star](https://img.shields.io/github/stars/shaolonl-16/LeanWAM-code?style=social&label=Star) [GitHub](https://github.com/shaolonl-16/LeanWAM-code) |  |
| [**HINT-WAM: Hindsight-Informed Training for World Action Models**](https://arxiv.org/abs/2611.24789) | arXiv | 2026-11-18 | ![Star](https://img.shields.io/github/stars/tuandattt/hintwam_code?style=social&label=Star) [GitHub](https://github.com/tuandattt/hintwam_code) |  |
| [**Distilling World Action Models for Efficient Bimanual Manipulation via Anchored Path Matching**](https://arxiv.org/abs/2611.22592) | arXiv | 2026-11-17 | ![Star](https://img.shields.io/github/stars/JIAlonglong/Anchored-Path-Matching?style=social&label=Star) [GitHub](https://github.com/JIAlonglong/Anchored-Path-Matching) |  |
| [**1Step-WAM: Your World Action Model but Faster using 1-Step Action Generation**](https://arxiv.org/abs/2610.15625) | arXiv | 2026-10-11 | ![Star](https://img.shields.io/github/stars/changdong1687/1Step-WAM?style=social&label=Star) [GitHub](https://github.com/changdong1687/1Step-WAM) |  |
| [**DIDO: Distilling Interaction-Centric Dynamics into One-Step Denoising for World Action Models**](https://arxiv.org/abs/2609.15570) | arXiv | 2026-09-14 | ![Star](https://img.shields.io/github/stars/LoveJu1y/DIDO-WAM?style=social&label=Star) [GitHub](https://github.com/LoveJu1y/DIDO-WAM) |  |
| _Action Decoding_ |
| [**Speculative Action Generation for World Action Models**](https://arxiv.org/abs/2611.36009) | arXiv | 2026-11-26 | ![Star](https://img.shields.io/github/stars/Griseo-Kaslana/SAG?style=social&label=Star) [GitHub](https://github.com/Griseo-Kaslana/SAG) |  |
| [**Vela: Scaling Vision-Language-Action Models with Adaptive Action Curve Parametrization**](https://arxiv.org/abs/2610.05230) | arXiv | 2026-10-04 | [Project](https://clementine24.github.io/Vela/) |  |
| [**Don't Throw Away the Tail: Action Upcycling for Policy Acceleration**](https://arxiv.org/abs/2609.34911) | arXiv | 2026-09-28 | ![Star](https://img.shields.io/github/stars/star-kwon/action-upcycling?style=social&label=Star) [GitHub](https://github.com/star-kwon/action-upcycling) |  |
| [**FlashVLA: Streaming Action Decoding for Fast and Asynchronous VLA Inference**](https://arxiv.org/abs/2608.27384) | arXiv | 2026-08-27 | ![Star](https://img.shields.io/github/stars/z-lab/flashvla?style=social&label=Star) [GitHub](https://github.com/z-lab/flashvla) |  |
| [**ProbeFlow: Training-Free Adaptive Flow Matching for Vision-Language-Action Models**](https://arxiv.org/abs/2603.17850) | arXiv | 2026-03-18 | - |  |
| [**HeiSD: Hybrid Speculative Decoding for Embodied Vision-Language-Action Models with Kinematic Awareness**](https://arxiv.org/abs/2603.17573) | arXiv | 2026-03-18 | - |  |
| [**Spec-VLA: Speculative Decoding for Vision-Language-Action Models with Relaxed Acceptance**](https://arxiv.org/abs/2507.22424) | EMNLP 2025 | 2025-07-30 | - |  |
| [**CEED-VLA: Consistency Vision-Language-Action Model with Early-Exit Decoding**](https://arxiv.org/abs/2506.13725) | ECCV 2026 | 2025-06-16 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/CEED-VLA?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/CEED-VLA) | |
| [**BEAST: Efficient Tokenization of B-Splines Encoded Action Sequences for Imitation Learning**](https://arxiv.org/abs/2506.06072) | NeurIPS 2025 | 2025-06-06 | ![Star](https://img.shields.io/github/stars/intuitive-robots/beast_calvin?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/beast_calvin) | |
| [**PD-VLA: Accelerating Vision-Language-Action Model Integrated with Action Chunking via Parallel Decoding**](https://arxiv.org/abs/2503.02310) | IROS 2025 | 2025-02-28 | - |  |
| _Token Pruning_ |
| [**DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation**](https://arxiv.org/abs/2612.01719) | arXiv | 2026-12-01 | - | |
| [**Dynamic Forcing: Learning Action-Grounded Sparse Dynamic Representations with Dense Future Guidance for World Action Models**](https://arxiv.org/abs/2611.33799) | arXiv | 2026-11-25 | - | |
| [**VLA-ACL: Action-Consistent Visual Token Pruning for Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2610.08133) | arXiv | 2026-10-06 | ![Star](https://img.shields.io/github/stars/du-owen/VLA-ACL?style=social&label=Star) [GitHub](https://github.com/du-owen/VLA-ACL) | |
| [**Just Noticeable Difference Modeling for Token Compression in Vision-Language-Action Models**](https://arxiv.org/abs/2608.21247) | arXiv | 2026-08-21 | - | |
| [**2D or 3D: Who Governs Salience in VLA Models? -- Tri-Stage Token Pruning Framework with Modality Salience Awareness**](https://arxiv.org/abs/2604.09244) | arXiv | 2026-04-10 | - | |
| [**Beyond Attention Magnitude: Leveraging Inter-layer Rank Consistency for Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2603.24941) | arXiv | 2026-03-26 | - | |
| [**VLA-IAP: Training-Free Visual Token Pruning via Interaction Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2603.22991) | arXiv | 2026-03-24 | ![Star](https://img.shields.io/github/stars/Chengjt1999/VLA-IAP?style=social&label=Star) [GitHub](https://github.com/Chengjt1999/VLA-IAP) | |
| [**BFA++: Hierarchical Best-Feature-Aware Token Prune for Multi-View Vision Language Action Model**](https://arxiv.org/abs/2602.20566) | RA-L 2026 | 2026-02-24 | - | |
| [**See What Matters: Differentiable Grid Sample Pruning for Generalizable Vision-Language-Action Model**](https://arxiv.org/abs/2605.11817) | ICML 2026 | 2026-05-12 | ![Star](https://img.shields.io/github/stars/Fediory/Grid-Sampler?style=social&label=Star) [GitHub](https://github.com/Fediory/Grid-Sampler) | |
| [**Environment-Aware Adaptive Pruning with Interleaved Inference Orchestration for Vision-Language-Action Models**](https://arxiv.org/abs/2602.00780) | arXiv | 2026-01-31 | - | |
| [**Learning to Accelerate Vision-Language-Action Models through Adaptive Visual Token Caching**](https://arxiv.org/abs/2602.00686) | arXiv | 2026-01-31 | ![Star](https://img.shields.io/github/stars/JiahanFan/LAC?style=social&label=Star) [GitHub](https://github.com/JiahanFan/LAC) | |
| [**AC<sup>2</sup>-VLA: Action-Context-Aware Adaptive Computation in Vision-Language-Action Models for Efficient Robotic Manipulation**](https://arxiv.org/abs/2601.19634) | arXiv | 2026-01-27 | ![Star](https://img.shields.io/github/stars/SunnyYWD/AC-2-VLA?style=social&label=Star) [GitHub](https://github.com/SunnyYWD/AC-2-VLA) | |
| [**DTP: A Simple yet Effective Distracting Token Pruning Framework for Vision-Language Action Models**](https://arxiv.org/abs/2601.16065) | arXiv | 2026-01-22 | - | |
| [**Token Expand-Merge: Training-Free Token Compression for Vision-Language-Action Models**](https://arxiv.org/abs/2512.09927) | arXiv | 2025-12-10 | ![Star](https://img.shields.io/github/stars/Jasper-aaa/TEAM-VLA?style=social&label=Star) [GitHub](https://github.com/Jasper-aaa/TEAM-VLA) |  |
| [**Compressor-VLA: Instruction-Guided Visual Token Compression for Efficient Robotic Manipulation**](https://arxiv.org/abs/2511.18950) | arXiv | 2025-11-24 | - |  |
| [**VLA-Pruner: Temporal-Aware Dual-Level Visual Token Pruning for Efficient Vision-Language-Action Inference**](https://arxiv.org/abs/2511.16449) | arXiv | 2025-11-20 | ![Star](https://img.shields.io/github/stars/MINT-SJTU/VLA-Pruner?style=social&label=Star) [GitHub](https://github.com/MINT-SJTU/VLA-Pruner) |  |
| [**Action-aware Dynamic Pruning for Efficient Vision-Language-Action Manipulation**](https://arxiv.org/abs/2509.22093) | arXiv | 2025-09-26 | ![Star](https://img.shields.io/github/stars/chen7086/VLA-ADP?style=social&label=Star) [GitHub](https://github.com/chen7086/VLA-ADP) |  |
| [LightVLA: **The Better You Learn, The Smarter You Prune: Towards Efficient Vision-language-action Models via Differentiable Token Pruning**](https://arxiv.org/abs/2509.12594) | arXiv | 2025-09-16 | ![Star](https://img.shields.io/github/stars/LiAutoAD/LightVLA?style=social&label=Star) [GitHub](https://github.com/LiAutoAD/LightVLA) |  |
| [**SQAP-VLA: A Synergistic Quantization-Aware Pruning Framework for High-Performance Vision-Language-Action Models**](https://arxiv.org/abs/2509.09090) | arXiv | 2025-09-11 | ![Star](https://img.shields.io/github/stars/ecdine/SQAP-VLA?style=social&label=Star) [GitHub](https://github.com/ecdine/SQAP-VLA) |  |
| [**SpecPrune-VLA: Accelerating Vision-Language-Action Models via Action-Aware Self-Speculative Pruning**](https://arxiv.org/abs/2509.05614) | ICML 2026 | 2025-09-06 | - |  |
| [**CogVLA: Cognition-Aligned Vision-Language-Action Model via Instruction-Driven Routing & Sparsification**](https://arxiv.org/abs/2508.21046) | NeurIPS 2025 | 2025-08-28 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/CogVLA?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/CogVLA) |  |
| [**SP-VLA: A Joint Model Scheduling and Token Pruning Approach for VLA Model Acceleration**](https://arxiv.org/abs/2506.12723) | ICLR 2026 | 2025-06-15 | - | |
| [**Think Twice, Act Once: Token-Aware Compression and Action Reuse for Efficient Inference in Vision-Language-Action Models**](https://arxiv.org/abs/2505.21200) | arXiv | 2025-05-27 | - | |
| [**VLA-Cache: Towards Efficient Vision-Language-Action Model via Adaptive Token Caching in Robotic Manipulation**](https://arxiv.org/abs/2502.02175) | NeurIPS 2025 | 2025-02-04 | ![Star](https://img.shields.io/github/stars/siyuhsu/vla-cache?style=social&label=Star) [GitHub](https://github.com/siyuhsu/vla-cache) |  |
| _KV/Token Cache_ |
| [**D<sup>2</sup>-VLA: Dual-Memory Dual-Frequency Vision-Language-Action Model For Long Dynamic Manipulation**](https://arxiv.org/abs/2609.34792) | arXiv | 2026-09-28 | ![Star](https://img.shields.io/github/stars/CVMI-Lab/DMDF-VLA?style=social&label=Star) [GitHub](https://github.com/CVMI-Lab/DMDF-VLA) | |
| [**Fast Plans, Faithful Actions: Closing the Planning-Execution Gap in Hierarchical Vision-Language-Action Models**](https://arxiv.org/abs/2609.30833) | arXiv | 2026-09-25 | - | |
| [**TBD-VLA: Temporal Block Diffusion Vision Language Action Model**](https://arxiv.org/abs/2606.07895) | arXiv | 2026-06-05 | ![Star](https://img.shields.io/github/stars/TBD-VLA/lerobot?style=social&label=Star) [GitHub](https://github.com/TBD-VLA/lerobot) | |
| [**BlockVLA: Accelerating Autoregressive VLA via Block Diffusion Finetuning**](https://arxiv.org/abs/2605.13382) | arXiv | 2026-05-13 | - | |
| [**Fast-dVLA: Accelerating Discrete Diffusion VLA to Real-Time Performance**](https://arxiv.org/abs/2603.25661) | ECCV 2026 | 2026-03-26 | [Project](https://chris1220313648.github.io/Fast-dVLA/) | |
| [**OxyGen: Unified KV Cache Management for Vision-Language-Action Models under Multi-Task Parallelism**](https://arxiv.org/abs/2603.14371) | NeurIPS 2026 | 2026-03-15 | ![Star](https://img.shields.io/github/stars/air-embodied-brain/OxyGen?style=social&label=Star) [GitHub](https://github.com/air-embodied-brain/OxyGen) |  |
| [**RetoVLA: Reusing Register Tokens for Spatial Reasoning in Vision-Language-Action Models**](https://arxiv.org/abs/2509.21243) | ICRA 2026 | 2025-09-25 | - |  |
| [**TTF-VLA: Temporal Token Fusion via Pixel-Attention Integration for Vision-Language-Action Models**](https://arxiv.org/abs/2508.19257) | AAAI 2026 | 2025-08-15 | - |  |
| _Training-efficient Adaptation_ |
| [**VSpark: Speculative Decoding for Autoregressive Vision-Language-Action Models**](https://arxiv.org/abs/2611.22666) | arXiv | 2026-11-17 | ![Star](https://img.shields.io/github/stars/suho-yoo/VSpark?style=social&label=Star) [GitHub](https://github.com/suho-yoo/VSpark) |  |
| [**AdaVLA: Adaptive Step Flow Matching for Training-free Acceleration of Vision-Language-Action Models**](https://arxiv.org/abs/2608.29208) | IROS 2026 | 2026-08-29 | - |  |
| [**D-VLA: A High-Concurrency Distributed Asynchronous Reinforcement Learning Framework for Vision-Language-Action Models**](https://arxiv.org/abs/2605.13276) | arXiv | 2026-05-13 | - |  |
| [**VITA-VLA: Efficiently Teaching Vision-Language Models to Act via Action Expert Distillation**](https://arxiv.org/abs/2510.09607) | arXiv | 2025-10-10 | ![Star](https://img.shields.io/github/stars/Tencent/VITA?style=social&label=Star) [GitHub](https://github.com/Tencent/VITA/tree/VITA-VLA) |  |
| _Inference Acceleration_ |
| [**σ-Shift: Rethinking Flow Initialization for One-Step Action Generation in World-Action Models**](https://arxiv.org/abs/2612.18007) | arXiv | 2026-12-11 | - | |
| [**CliffStop: How many steps do WAMs need?**](https://arxiv.org/abs/2612.02072) | arXiv | 2026-12-01 | [Project](https://happen-fan.github.io/cliffstop/) | |
| [**SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models**](https://arxiv.org/abs/2611.36361) | arXiv | 2026-11-26 | - | |
| [**WAMotor: Accelerating World Action Models via Speculative Inference under Dual Nonuniform Denoising Dynamics**](https://arxiv.org/abs/2611.25413) | arXiv | 2026-11-19 | ![Star](https://img.shields.io/github/stars/Overdue-Lin/WAMotor?style=social&label=Star) [GitHub](https://github.com/Overdue-Lin/WAMotor) | |
| [**Same Path, Less Time: Training-Free Fast Execution of Vision-Language-Action Models under Inference Latency**](https://arxiv.org/abs/2611.01390) | arXiv | 2026-11-01 | - | |
| [**StreamingWAM: Streaming World Action Modeling via Chunk-Wise Staircase Flow Matching**](https://arxiv.org/abs/2610.15585) | arXiv | 2026-10-11 | [Project](https://renshaojie233.github.io/StreamingWAM/) | |
| [**Streaming-WAM: Action-Conditioned World-Action Model for Asynchronous Robot Manipulation**](https://arxiv.org/abs/2609.28927) | arXiv | 2026-09-24 | ![Star](https://img.shields.io/github/stars/SJTU-DENG-Lab/Streaming-WAM?style=social&label=Star) [GitHub](https://github.com/SJTU-DENG-Lab/Streaming-WAM) | |
| [**Reflex: Enabling Fast and Predictive Vision-Language-Action Models for Reaction-Critical Manipulation**](https://arxiv.org/abs/2608.14379) | arXiv | 2026-08-14 | [Project](https://reflexvla.github.io/) | |
| [**Reducing Temporal Redundancy for Efficient Vision-Language-Action Inference**](https://arxiv.org/abs/2607.12287) | arXiv | 2026-07-14 | - | |
| [**Start Right, Arrive Right: Asynchronous Execution via Initial Noise Selection**](https://arxiv.org/abs/2606.19774) | arXiv | 2026-06-18 | [Project](https://paint-action-chunking.github.io/) | |
| [**Real-Time Execution with Autoregressive Policies**](https://arxiv.org/abs/2606.13355) | arXiv | 2026-06-11 | [Project](https://oddqueue.github.io/realfast/) | |
| [**DAM-VLA: Decoupled Asynchronous Multimodal Vision Language Action model**](https://arxiv.org/abs/2606.12105) | arXiv | 2026-06-10 | [Project](https://intuitive-robots.github.io/DAM-VLA/) | |
| [**RhinoVLA Technical Report**](https://arxiv.org/abs/2606.07383) | arXiv | 2026-06-05 | ![Star](https://img.shields.io/github/stars/HuixiAI/RhinoVLA?style=social&label=Star) [GitHub](https://github.com/HuixiAI/RhinoVLA) | |
| [**ElegantVLA: Learning When to Think for Efficient Vision-Language-Action Models**](https://arxiv.org/abs/2605.29438) | arXiv | 2026-05-28 | [Project](https://anonymous.4open.science/w/elegantvla/) | |
| [**Premover: Fast Vision-Language-Action Control by Acting Before Instructions Are Complete**](https://arxiv.org/abs/2605.12160) | arXiv | 2026-05-12 | - | |
| [**Understanding Asynchronous Inference Methods for Vision-Language-Action Models**](https://arxiv.org/abs/2605.08168) | arXiv | 2026-05-04 | ![Star](https://img.shields.io/github/stars/TheAyos/async-vla-inference?style=social&label=Star) [GitHub](https://github.com/TheAyos/async-vla-inference) | |
| [**Characterizing Vision-Language-Action Models across XPUs: Constraints and Acceleration for On-Robot Deployment**](https://arxiv.org/abs/2604.24447) | ICML 2026 | 2026-04-27 | [Project](https://vla-leaderboard-01.vercel.app/) | |
| [**F2F-AP: Flow-to-Future Asynchronous Policy for Real-time Dynamic Manipulation**](https://arxiv.org/abs/2604.02408) | arXiv | 2026-04-02 | ![Star](https://img.shields.io/github/stars/Why-peace/F2F-AP?style=social&label=Star) [GitHub](https://github.com/Why-peace/F2F-AP) | |
| [**StreamingVLA: Streaming Vision-Language-Action Model with Action Flow Matching and Adaptive Early Observation**](https://arxiv.org/abs/2603.28565) | arXiv | 2026-03-30 | - | |
| [**FASTER: Rethinking Real-Time Flow VLAs**](https://arxiv.org/abs/2603.19199) | arXiv | 2026-03-19 | ![Star](https://img.shields.io/github/stars/innovator-zero/FASTER?style=social&label=Star) [GitHub](https://github.com/innovator-zero/FASTER) | |
| [**DynamicVLA: A Vision-Language-Action Model for Dynamic Object Manipulation**](https://arxiv.org/abs/2601.22153) | NeurIPS 2026 | 2026-01-29 | ![Star](https://img.shields.io/github/stars/hzxie/DynamicVLA?style=social&label=Star) [GitHub](https://github.com/hzxie/DynamicVLA) | |
| [**VLA-RAIL: A Real-Time Asynchronous Inference Linker for VLA Models and Robots**](https://arxiv.org/abs/2512.24673) | arXiv | 2025-12-31 | - |  |
| [**VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference**](https://arxiv.org/abs/2512.01031) | arXiv | 2025-11-30 | ![Star](https://img.shields.io/github/stars/mit-han-lab/vlash?style=social&label=Star) [GitHub](https://github.com/mit-han-lab/vlash) |  |
| [**Real-Time Robot Execution with Masked Action Chunking**](https://arxiv.org/abs/2601.20130) | ICLR 2026 | 2026-01-27 | ![Star](https://img.shields.io/github/stars/hatchetProject/REMAC?style=social&label=Star) [GitHub](https://github.com/hatchetProject/REMAC) | |
| [RTC: **Real-Time Execution of Action Chunking Flow Policies**](https://arxiv.org/abs/2506.07339) | NeurIPS 2025 | 2025-06-09 | [Project](https://www.pi.website/research/real_time_chunking) | |
| _Efficiency Analysis_ |
| [**From Inference Efficiency to Embodied Efficiency: Revisiting Efficiency Metrics for Vision-Language-Action Models**](https://arxiv.org/abs/2603.19131) | arXiv | 2026-03-19 | - | |
| [**How Fast Can I Run My VLA? Demystifying VLA Inference Performance with VLA-Perf**](https://arxiv.org/abs/2602.18397) | arXiv | 2026-02-20 | ![Star](https://img.shields.io/github/stars/NVlabs/vla-perf?style=social&label=Star) [GitHub](https://github.com/NVlabs/vla-perf) | |
| _Deployment_ |
| [**LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models**](https://arxiv.org/abs/2612.13438) | arXiv | 2026-12-08 | ![Star](https://img.shields.io/github/stars/LeapWM/leapbot-ce?style=social&label=Star) [GitHub](https://github.com/LeapWM/leapbot-ce) |  |
| [**Realtime-VLA V2: Learning to Run VLAs Fast, Smooth, and Accurate**](https://arxiv.org/abs/2603.26360) | arXiv | 2026-03-27 | ![Star](https://img.shields.io/github/stars/dexmal/realtime-vla-v2?style=social&label=Star) [GitHub](https://github.com/dexmal/realtime-vla-v2) |  |
| [**RAPID: Redundancy-Aware and Compatibility-Optimal Edge-Cloud Partitioned Inference for Diverse VLA Models**](https://arxiv.org/abs/2603.07949) | arXiv | 2026-03-09 | - |  |
| [**Running VLAs at Real-time Speed**](https://arxiv.org/abs/2510.26742) | arXiv | 2025-10-30 | ![Star](https://img.shields.io/github/stars/dexmal/realtime-vla?style=social&label=Star) [GitHub](https://github.com/dexmal/realtime-vla) |  |
| [**RoboECC: Multi-Factor-Aware Edge-Cloud Collaborative Deployment for VLA Models**](https://arxiv.org/abs/2603.20711) | IJCNN 2026 | 2026-03-21 | - | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models with Robustness
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Switch or Dynamic Task_ |
| [**Learning What to Say to Your VLA: Mostly Harmless Vision Language Action Model Steering**](https://arxiv.org/abs/2606.12299) | CoRL 2026 | 2025-06-10 | [Project](https://hyunjoe.xyz/LanguagePolicy/) | |
| [**ReSteer: Quantifying and Refining the Steerability of Multitask Robot Policies**](https://arxiv.org/abs/2603.17300) | arXiv | 2025-03-18 | [Project](https://resteer-vla.github.io/) | |
| [**Towards Generalizable Robotic Manipulation in Dynamic Environments**](https://arxiv.org/abs/2603.15620) | ECCV 2026 | 2025-03-16 | ![Star](https://img.shields.io/github/stars/THU-RCSCT/vlsa-aegis?style=social&label=Star) [GitHub](https://github.com/H-EmbodVis/DOMINO) | |
| [**SwitchVLA: Execution-Aware Task Switching for Vision-Language-Action Models**](https://arxiv.org/abs/2506.03574) | IROSW 2025 | 2025-06-04 | [Project](https://switchvla.github.io/) | |
| _Safety Constraint_ |
| [**WAtcher: Watching Ahead for Safe Robotic Manipulation with Efficient World-Action Models**](https://arxiv.org/abs/2611.34124) | arXiv | 2026-11-25 | ![Star](https://img.shields.io/github/stars/zyshan0929/WAtcher?style=social&label=Star) [GitHub](https://github.com/zyshan0929/WAtcher) |  |
| [**WBAG: A Whole-Body and Attached-Geometry Safety Framework for Vision-Language-Action Manipulation**](https://arxiv.org/abs/2610.01083) | arXiv | 2026-10-01 | [Project](https://www.samuelzhen.com/projects/wbag) |  |
| [**ShieldVLA: Feasibility-Aware Safety Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2609.13231) | arXiv | 2026-09-02 | - |  |
| [**Meta-Ctrl: Guaranteed Plan Generation by Decoupling Syntactic and Semantic Constraints**](https://arxiv.org/abs/2608.22149) | arXiv | 2026-08-23 | [Project](https://metactrlg.github.io/) |  |
| [**ActFovea: Runtime Safeguarding for VLA Policies via Spatiotemporal Visual-Action Consistency**](https://arxiv.org/abs/2607.29169) | arXiv | 2026-07-31 | ![Star](https://img.shields.io/github/stars/SunnyYWD/ActFovea?style=social&label=Star) [GitHub](https://github.com/SunnyYWD/ActFovea) |  |
| [**Safe Vision Language Action Models via Barrier Enhanced Flow Matching**](https://arxiv.org/abs/2607.29569) | arXiv | 2026-07-31 | - |  |
| [**Neuro-Symbolic Safety Guidance for Vision-Language-Action Models via Constrained Flow Matching**](https://arxiv.org/abs/2607.01378) | arXiv | 2026-07-01 | [Project](https://willenglish.tech/SafetyGuidedFlowMatching/) |  |
| [**VLSA: Vision-Language-Action Models with Plug-and-Play Safety Constraint Layer**](https://arxiv.org/abs/2512.11891) | IROS 2026 | 2025-12-09 | ![Star](https://img.shields.io/github/stars/THU-RCSCT/vlsa-aegis?style=social&label=Star) [GitHub](https://github.com/THU-RCSCT/vlsa-aegis) |  |
| _Failure Analysis & Recovery_ |
| [**Visual State-Attention Stagnation for Detecting and Escaping VLA Failures**](https://arxiv.org/abs/2612.16143 | arXiv | 2026-12-10 | [Project](https://hyeonbeomchoi.github.io/projects/vsas/) |  |
| [**Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training**](https://arxiv.org/abs/2612.13296) | arXiv | 2026-12-08 | [Project](https://adapreferencetree.github.io/) |  |
| [**OopsieRecover: Learning Transferable VLA Corrections from Semantic Interventions**](https://arxiv.org/abs/2611.08462) | arXiv | 2026-11-05 | [Project](https://robin-lab.cs.utexas.edu/oopsierecover/) |  |
| [**Failure Prediction and Classification in Vision-Language-Action Models Via Calibrated Latent Probing**](https://arxiv.org/abs/2611.08425) | arXiv | 2026-11-05 | [Project](https://vla-tug.github.io/) |  |
| [**Echo: Coupled Action and Task Status Signal Denoising for Vision Language Action Models**](https://arxiv.org/abs/2610.31569) | arXiv | 2026-10-22 | ![Star](https://img.shields.io/github/stars/lyfeng001/Echo-Sim?style=social&label=Star) [GitHub](https://github.com/lyfeng001/Echo-Sim) |  |
| [**MAIA: Anticipating Interaction Anomalies in Contact-Rich Manipulation via Multimodal World Models**](https://arxiv.org/abs/2610.21686) | arXiv | 2026-10-15 | [Project](https://joringell.github.io/project/MAIA/) |  |
| [**Sparse Feature Policy Unlearning Mitigates State Hallucination in Vision-Language-Action Models**](https://arxiv.org/abs/2610.09496) | arXiv | 2026-10-07 | - |  |
| [**F4R: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement**](https://arxiv.org/abs/2609.35575) | arXiv | 2026-09-28 | [Project](https://yuj0e.github.io/F4R_Website/) |  |
| [**CARE: Experience-Guided Atomic Corrective Execution for Vision-Language-Action Policies**](https://arxiv.org/abs/2609.24118) | arXiv | 2026-09-21 | ![Star](https://img.shields.io/github/stars/xiaojunlan/care?style=social&label=Star) [GitHub](https://github.com/xiaojunlan/care) |  |
| [**FARM: Reading Failure Signals from the Internal Predictive States of a Frozen Robotic World Model**](https://arxiv.org/abs/2609.11445) | arXiv | 2026-09-10 | ![Star](https://img.shields.io/github/stars/HaoranPei-casia/FARM?style=social&label=Star) [GitHub](https://github.com/HaoranPei-casia/FARM) |  |
| [**Where Success Breaks: Failure-Boundary Learning for Robust Vision-Language-Action Models**](https://arxiv.org/abs/2609.06114) | arXiv | 2026-09-05 | - |  |
| [**FACT: Failure-Aware Causal Training for World-Action Models**](https://arxiv.org/abs/2608.10232) | arXiv | 2026-08-10 | ![Star](https://img.shields.io/github/stars/Bariona/FACT?style=social&label=Star) [GitHub](https://github.com/Bariona/FACT) |  |
| [**CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation**](https://arxiv.org/abs/2607.26789) | arXiv | 2026-07-29 | - |  |
| [**VLA-Corrector: Lightweight Detect-and-Correct Inference for Adaptive Action Horizon**](https://arxiv.org/abs/2607.01804) | arXiv | 2026-07-02 | ![Star](https://img.shields.io/github/stars/ZJU-OmniAI/vla-corrector?style=social&label=Star) [GitHub](https://github.com/ZJU-OmniAI/vla-corrector) |  |
| [**PATCH: Action-Chunk-Conditioned Latent Patch Innovation Monitoring for Robot Manipulation**](https://arxiv.org/abs/2606.16690) | arXiv | 2026-06-15 | ![Star](https://img.shields.io/github/stars/YananZHOU5555/PATCH?style=social&label=Star) [GitHub](https://github.com/YananZHOU5555/PATCH) |  |
| [**MANGO: Automated Multi-Agent Test Oracle Generation for Vision-Language-Action Models**](https://arxiv.org/abs/2606.24815) | arXiv | 2026-06-23 | - |  |
| [**VLA-FAIL: Efficient Task Failure Detection for Finetuned Vision-Language-Action Models**](https://arxiv.org/abs/2606.21386) | CoRL 2026 | 2026-06-19 | [Project](https://anonymous-vla-fail.github.io/vla-fail-2026/) |  |
| [**FAR: Failure-Aware Retry for Test-Time Recovery and Continual Policy Improvement**](https://arxiv.org/abs/2607.01111) | CoRL 2026 | 2026-07-01 | - |  |
| [**RePO-VLA: Recovery-Driven Policy Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2605.09410) | arXiv | 2026-05-10 | - |  |
| [**Failing Forward: Adaptive Failure-Informed Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2605.08434) | NeurIPS 2026 | 2026-05-08 | - |  |
| [**Sentinel-VLA: A Metacognitive VLA Model with Active Status Monitoring for Dynamic Reasoning and Error Recovery**](https://arxiv.org/abs/2605.01191) | ICML 2026 | 2026-05-02 | - | |
| [**ReconVLA: An Uncertainty-Guided and Failure-Aware Vision-Language-Action Framework for Robotic Control**](https://arxiv.org/abs/2604.16677) | arXiv | 2026-04-17 | - |  |
| [**StageCraft: Execution Aware Mitigation of Distractor and Obstruction Failures in VLA Models**](https://arxiv.org/abs/2603.20659) | IROS 2026 | 2026-03-21 | [Project](https://stagecraft-decorator.github.io/stagecraft/) |  |
| [**Shifting Uncertainty to Critical Moments: Towards Reliable Uncertainty Quantification for VLA Model**](https://arxiv.org/abs/2603.18342) | arXiv | 2026-03-18 | - |  |
| [**When Vision Overrides Language: Evaluating and Mitigating Counterfactual Failures in VLAs**](https://arxiv.org/abs/2602.17659) | arXiv | 2026-02-19 | [Project](https://vla-va.github.io/) |  |
| [**Action Hallucination in Generative Visual-Language-Action Models**](https://arxiv.org/abs/2602.06339) | arXiv | 2026-02-06 | - |  |
| [**FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation**](https://arxiv.org/abs/2608.26645) | CVPR 2026 | 2026-08-27 | - |  |
| [**FailSafe: Reasoning and Recovery from Failures in Vision-Language-Action Models**](https://arxiv.org/abs/2510.01642) | IROS 2026 | 2025-10-02 | [Project](https://jimntu.github.io/FailSafe/) |  |
| [**FPC-VLA: A Vision-Language-Action Framework with a Supervisor for Failure Prediction and Correction**](https://arxiv.org/abs/2509.04018) | ESWA 2026 | 2025-09-04 | [Project](https://fpcvla.github.io/) |  |
| [**From Knowing to Doing Precisely: A General Self-Correction and Termination Framework for VLA models**](https://arxiv.org/abs/2602.01811) | ICASSP 2026 | 2026-02-02 | - |  |
| [**CycleVLA: Proactive Self-Correcting Vision-Language-Action Models via Subtask Backtracking and Minimum Bayes Risk Decoding**](https://arxiv.org/abs/2601.02295) | arXiv | 2026-01-05 | ![Star](https://img.shields.io/github/stars/dannymcy/cyclevla_code?style=social&label=Star) [GitHub](https://github.com/dannymcy/cyclevla_code) |  |
| [**SAFE: Multitask Failure Detection for Vision-Language-Action Models**](https://arxiv.org/abs/2506.09937) | NeurIPS 2025 | 2025-06-11 | [Project](https://vla-safe.github.io/) | Failure Recovery |
| [**Can We Detect Failures Without Failure Data? Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies**](https://arxiv.org/abs/2503.08558) | RSS 2025 | 2025-03-11 | ![Star](https://img.shields.io/github/stars/CXU-TRI/FAIL-Detect?style=social&label=Star) [GitHub](https://github.com/CXU-TRI/FAIL-Detect) | Failure Recovery |
| [**RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning**](https://arxiv.org/abs/2409.14674) | ICRA 2025 | 2024-09-23 | ![Star](https://img.shields.io/github/stars/sled-group/RACER?style=social&label=Star) [GitHub](https://github.com/sled-group/RACER) | Failure Recovery |
| _Attack or Disturbance_ |
| [**PASA-KV: Attacking Action-Facing Visual Routes in World Action Models**](https://arxiv.org/abs/2610.39816) | arXiv | 2026-10-29 | ![Star](https://img.shields.io/github/stars/awesome-airsome/PASA-KV?style=social&label=Star) [GitHub](https://github.com/awesome-airsome/PASA-KV) |  |
| [**PICA-WAM: Visual Perturbation Invariance via Cross-Appearance Self-Alignment in World Action Models**](https://arxiv.org/abs/2610.26813) | arXiv | 2026-10-19 | ![Star](https://img.shields.io/github/stars/YudeZou/PICA-WAM-release?style=social&label=Star) [GitHub](https://github.com/YudeZou/PICA-WAM-release) |  |
| [**TAPDreamer: Transferable Adversarial Patches for World Action Models**](https://arxiv.org/abs/2610.06814) | arXiv | 2026-10-05 | [Project](https://tapdreamer.github.io/) |  |
| [**TrapVLA: Trapping Vision-Language-Action Models in Configured Failure Modes**](https://arxiv.org/abs/2608.26578) | arXiv | 2026-08-27 | [Project](https://john-liua.github.io/TrapVLA/) |  |
| [**CertVLA: Certified Defense against Physical Visual Attacks for Vision-Language-Action Models**](https://arxiv.org/abs/2608.20791) | arXiv | 2026-08-21 | - |  |
| [**Robust-WAM: Bridging Generative Pretraining and Semantic Foresight in World-Action Models**](https://arxiv.org/abs/2608.05903) | arXiv | 2026-08-06 | ![Star](https://img.shields.io/github/stars/Haodong-Yan/Robust-WAM-release?style=social&label=Star) [GitHub](https://github.com/Haodong-Yan/Robust-WAM-release) |  |
| [**VLALeaks: Membership Inference Attacks against Vision-Language-Action Models**](https://arxiv.org/abs/2606.15165) | arXiv | 2026-06-13 | ![Star](https://img.shields.io/github/stars/Zili1000/VLALeaks?style=social&label=Star) [GitHub](https://github.com/Zili1000/VLALeaks) |  |
| [**Partially Observable Adversarial Patch Attacks on Vision-Language-Action Models in Robotics**](https://arxiv.org/abs/2606.03556) | RA-L 2026 | 2026-06-02 | - |  |
| [**VLA-Hijack: A Transferable Patch Attack against Vision-Language-Action Models via Visual Proprioception Hijacking**](https://arxiv.org/abs/2605.28083) | arXiv | 2026-05-27 | - |  |
| [**Capability and Robustness Cannot Both Be Free: An Information-Theoretic Bound for Vision-Language-Action Models**](https://arxiv.org/abs/2605.25889) | arXiv | 2026-05-25 | - |  |
| [**RoVLA: Multi-Consistency Constraints for Robust Vision-Language-Action Models**](https://arxiv.org/abs/2605.19678) | arXiv | 2026-05-19 | ![Star](https://img.shields.io/github/stars/HCPLab-SYSU/RoVLA?style=social&label=Star) [GitHub](https://github.com/HCPLab-SYSU/RoVLA) |  |
| [**Towards Backdoor-Based Ownership Verification for Vision-Language-Action Models**](https://arxiv.org/abs/2605.09005) | arXiv | 2026-05-09 | - |  |
| [**Membership Inference Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2605.07088) | arXiv | 2026-05-08 | - |  |
| [**RedVLA: Physical Red Teaming for Vision-Language-Action Models**](https://arxiv.org/abs/2604.22591) | arXiv | 2026-04-24 | [Project](https://redvla.github.io/RedVLA_%20Physical%20Red%20Teaming%20for%20Vision-Language-Action%20Models.html) |  |
| [**HazardArena: Evaluating Semantic Safety in Vision-Language-Action Models**](https://arxiv.org/abs/2604.12447) | arXiv | 2026-04-14 | - |  |
| [**STRONG-VLA: Decoupled Robustness Learning for Vision-Language-Action Models under Multimodal Perturbations**](https://arxiv.org/abs/2604.10055) | arXiv | 2026-04-11 | - |  |
| [**Uncovering Linguistic Fragility in Vision-Language-Action Models via Diversity-Aware Red Teaming**](https://arxiv.org/abs/2604.05595) | arXiv | 2026-04-07 | - |  |
| [**Tex3D: Objects as Attack Surfaces via Adversarial 3D Textures for Vision-Language-Action Models**](https://arxiv.org/abs/2604.01618) | arXiv | 2026-04-02 | ![Star](https://img.shields.io/github/stars/vla-attack/tex3d?style=social&label=Star) [GitHub](https://github.com/vla-attack/tex3d) |  |
| [**SABER: A Stealthy Agentic Black-Box Attack Framework for Vision-Language-Action Models**](https://arxiv.org/abs/2603.24935) | arXiv | 2026-03-26 | - | CoT |
| [**TRAP: Hijacking VLA CoT-Reasoning via Adversarial Patches**](https://arxiv.org/abs/2603.23117) | ICML 2026 | 2026-03-24 | - | CoT |
| [**Altered Thoughts, Altered Actions: Probing Chain-of-Thought Vulnerabilities in VLA Robotic Manipulation**](https://arxiv.org/abs/2603.12717) | NeurIPSW 2026 | 2026-03-13 | - | CoT |
| [**Red-Teaming Vision-Language-Action Models via Quality Diversity Prompt Generation for Robust Robot Policies**](https://arxiv.org/abs/2603.12510) | arXiv | 2026-03-12 | [Project](https://qdigvla.github.io/) | Language Attack  |
| [**Improving Robustness of Vision-Language-Action Models by Restoring Corrupted Visual Inputs**](https://arxiv.org/abs/2602.01158) | arXiv | 2026-02-01 | - |  |
| [**StableVLA: Towards Robust Vision-Language-Action Models without Extra Data**](https://arxiv.org/abs/2605.18287) | ICML 2026 | 2026-05-18 | ![Star](https://img.shields.io/github/stars/DAGroup-PKU/HumanNet?style=social&label=Star) [GitHub](https://github.com/DAGroup-PKU/HumanNet/tree/main/src/model/StableVLA) |  |
| [**SilentDrift: Exploiting Action Chunking for Stealthy Backdoor Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2601.14323) | ACL-F 2026 | 2026-01-20 | - |  |
| [**Inject Once Survive Later: Backdooring Vision-Language-Action Models to Persist Through Downstream Fine-tuning**](https://arxiv.org/abs/2602.00500) | arXiv | 2026-01-31 | [Project](https://jianyi2004.github.io/infuse-vla-backdoor/) |  |
| [**State Backdoor: Towards Stealthy Real-world Poisoning Attack on Vision-Language-Action Model in State Space**](https://arxiv.org/abs/2601.04266) | arXiv | 2026-01-07 | - |  |
| [**Attention-Guided Patch-Wise Sparse Adversarial Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2511.21663) | arXiv | 2025-11-26 | - |  |
| [**When Robots Obey the Patch: Universal Transferable Patch Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2511.21192) | CVPR 2026 | 2025-11-26 | - |  |
| [**When Alignment Fails: Multimodal Adversarial Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2511.16203) | arXiv | 2025-11-20 | - |  |
| [**AttackVLA: Benchmarking Adversarial and Backdoor Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2511.12149) | arXiv | 2025-11-15 | - |  |
| [**RobustVLA: Robustness-Aware Reinforcement Post-Training for Vision-Language-Action Models**](https://arxiv.org/abs/2511.01331) | arXiv | 2025-11-03 | - |  |
| [**Model-agnostic Adversarial Attack and Defense for Vision-Language-Action Models**](https://arxiv.org/abs/2510.13237) | arXiv | 2025-10-15 | ![Star](https://img.shields.io/github/stars/trustmlyoungscientist/EDPA_attack_defense?style=social&label=Star) [GitHub](https://github.com/trustmlyoungscientist/EDPA_attack_defense) |  |
| [**TabVLA: Targeted Backdoor Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2510.10932) | IROS 2026 | 2025-10-13 | - |  |
| [**Goal-oriented Backdoor Attack against Vision-Language-Action Models via Physical Objects**](https://arxiv.org/abs/2510.09269) | arXiv | 2025-10-10 | ![Star](https://img.shields.io/github/stars/trustmlyoungscientist/GoBA_attack?style=social&label=Star) [GitHub](https://github.com/trustmlyoungscientist/GoBA_attack) |  |
| [**FreezeVLA: Action-Freezing Attacks against Vision-Language-Action Models**](https://arxiv.org/abs/2509.19870) | arXiv | 2025-09-24 | ![Star](https://img.shields.io/github/stars/xinwong/FreezeVLA?style=social&label=Star) [GitHub](https://github.com/xinwong/FreezeVLA) |  |
| [**On Robustness of Vision-Language-Action Model against Multi-Modal Perturbations**](https://arxiv.org/abs/2510.00037) | ICLR 2026 | 2025-09-26 | - |  |
| [**When Attention Betrays: Erasing Backdoor Attacks in Robotic Policies by Reconstructing Visual Tokens**](https://arxiv.org/abs/2602.03153) | ICRA 2026 | 2026-02-03 | - |  |
| [**Phantom Menace: Exploring and Enhancing the Robustness of VLA Models against Physical Sensor Attacks**](https://arxiv.org/abs/2511.10008) | AAAI 2026 | 2025-11-13 | ![Star](https://img.shields.io/github/stars/ZJUshine/Phantom-Menace?style=social&label=Star) [GitHub](https://github.com/ZJUshine/Phantom-Menace) |  |
| [**BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization**](https://arxiv.org/abs/2505.16640) | NeurIPS 2025 | 2025-05-22 | ![Star](https://img.shields.io/github/stars/Zxy-MLlab/BadVLA?style=social&label=Star) [GitHub](https://github.com/Zxy-MLlab/BadVLA) | Attack |
| [**Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics**](https://arxiv.org/abs/2411.13587) | ICCV 2025 | 2024-11-18 | ![Star](https://img.shields.io/github/stars/William-wAng618/roboticAttack?style=social&label=Star) [GitHub](https://github.com/William-wAng618/roboticAttack) | Attack |
| [**Adversarial Attacks on Robotic Vision Language Action Models**](https://arxiv.org/abs/2506.03350) | RSSW 2025 | 2025-06-03 | ![Star](https://img.shields.io/github/stars/eliotjones1/robogcg?style=social&label=Star) [GitHub](https://github.com/eliotjones1/robogcg) | Attack |
| [BYOVLA: **Run-time Observation Interventions Make Vision-Language-Action Models More Visually Robust**](https://arxiv.org/abs/2410.01971) | ICRA 2025 | 2024-10-02 | ![Star](https://img.shields.io/github/stars/irom-lab/byovla?style=social&label=Star) [GitHub](https://github.com/irom-lab/byovla) |  |
| _Federated Learning_ |
| [**An Empirical Study and Open Testbed for Federated Fine-Tuning of Vision-Language-Action Models**](https://arxiv.org/abs/2609.22973) | arXiv | 2026-09-19| - |  |
| [**Co-VLA: Consensus-based Federated Training for Vision-Language-Action Models**](https://arxiv.org/abs/2609.19923) | arXiv | 2026-09-17 | - |  |
| [**FedVLA: Federated Vision-Language-Action Learning with Dual Gating Mixture-of-Experts for Robotic Manipulation**](https://arxiv.org/abs/2508.02190) | ICCV 2025 | 2025-08-04 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### 2D Vision Language Action Models for Generalization
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| _Cross-Embodiment_ |
| [**DyPES-VLA: Learning Shared Dynamics Priors and Embodiment-Specific Control for Cross-Embodiment Manipulation**](https://arxiv.org/abs/2608.06374) | arXiv | 2026-08-06 | [Project](https://livfour.github.io/DyPES-VLA_RELEASE/) | |
| [**HARP-VLA: Human-Robot Aligned Representation Learning for Vision-Language-Action Model**](https://arxiv.org/abs/2605.31234) | arXiv | 2026-05-29 | ![Star](https://img.shields.io/github/stars/anonymity35/HARP-VLA?style=social&label=Star) [GitHub](https://github.com/anonymity35/HARP-VLA) | |
| [**Being-H0.5: Scaling Human-Centric Robot Learning for Cross-Embodiment Generalization**](https://arxiv.org/abs/2601.12993) | arXiv | 2026-01-19 | ![Star](https://img.shields.io/github/stars/BeingBeyond/Being-H?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/Being-H) | |
| [**Emergence of Human to Robot Transfer in Vision-Language-Action Models**](https://arxiv.org/abs/2512.22414) | RSS 2026 | 2025-12-27 | - |  |
| [**HiMoE-VLA: Hierarchical Mixture-of-Experts for Generalist Vision-Language-Action Policies**](https://arxiv.org/abs/2512.05693) | arXiv | 2025-12-05 | ![Star](https://img.shields.io/github/stars/ZhiyingDu/HiMoE-VLA?style=social&label=Star) [GitHub](https://github.com/ZhiyingDu/HiMoE-VLA) |  |
| [**Cross-Hand Latent Representation for Vision-Language-Action Models**](https://arxiv.org/abs/2603.10158) | CVPR 2026 | 2026-03-10 | ![Star](https://img.shields.io/github/stars/EmptyBlueBox/DexLatent?style=social&label=Star) [GitHub](https://github.com/EmptyBlueBox/DexLatent) | |
| _Long-horizon/Memory_ |
| [**WorldMemory: Unifying Recall and Prediction in World Action Models**](https://arxiv.org/abs/2612.18403) | arXiv | 2026-12-11 | ![Star](https://img.shields.io/github/stars/liujiahao2077/WorldMemory?style=social&label=Star) [GitHub](https://github.com/liujiahao2077/WorldMemory) | |
| [**GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models**](https://arxiv.org/abs/2612.14078) | arXiv | 2026-12-08 | [Project](https://kumarmanas.github.io/GPS-VLA/) | |
| [**Learning Task Completion: Unified Training for VLA and Egocentric Video**](https://arxiv.org/abs/2612.05789) | arXiv | 2026-12-03 | [Project](https://showlab.github.io/CREST/) | |
| [**MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies**](https://arxiv.org/abs/2611.36715) | arXiv | 2026-11-26 | [Project](https://hongzefu.github.io/motionmem/) | |
| [**Endogenous and Exogenous Memory for World Action Models**](https://arxiv.org/abs/2611.35690) | arXiv | 2026-11-26 | ![Star](https://img.shields.io/github/stars/PAWTeam-EAI/em-wam?style=social&label=Star) [GitHub](https://github.com/PAWTeam-EAI/em-wam) | |
| [**M<sup>2</sup>-WAM: Efficient Hierarchical Memory Across Modalities and Timescales for World-Action Models**](https://arxiv.org/abs/2611.33710) | arXiv | 2026-11-25 | - | |
| [**Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future**](https://arxiv.org/abs/2610.28431) | arXiv | 2026-10-20 | [Project](https://isee-laboratory.github.io/TaskWAM/) | |
| [**EventSync: Event-Driven Memory Updates for History-Dependent Manipulation**](https://arxiv.org/abs/2610.27917) | arXiv | 2026-10-20 | [Project](https://zjjjacinthe.github.io/eventsync-project/) | |
| [**Memory as Weights: Internalizing Long-Term History for Streaming Videos**](https://arxiv.org/abs/2610.22070) | arXiv | 2026-10-15 | ![Star](https://img.shields.io/github/stars/dragonlzm/MaLoW?style=social&label=Star) [GitHub](https://github.com/dragonlzm/MaLoW) | |
| [**LTM: Latent Transition Based In-Context Memory for Vision-Language-Action Models**](https://arxiv.org/abs/2610.21362) | arXiv | 2026-10-15 | ![Star](https://img.shields.io/github/stars/buaa-colalab/LTM-pi?style=social&label=Star) [GitHub](https://github.com/buaa-colalab/LTM-pi) | |
| [**Divide-and-Remember: Recursive Action-Relevant Memory for Long-Horizon VLA Policies**](https://arxiv.org/abs/2610.00982) | arXiv | 2026-10-01 | [Project](https://dnr-memory.github.io/) | |
| [**MemBodied: Recurrent Associative Memory for Vision-Language-Action Models**](https://arxiv.org/abs/2609.28256) | arXiv | 2026-09-23 | ![Star](https://img.shields.io/github/stars/declare-lab/MemBodied?style=social&label=Star) [GitHub](https://github.com/declare-lab/MemBodied) | |
| [**SimpleMemVLA: A Simple but Effective Native-Video Memory for Vision-Language-Action Models**](https://arxiv.org/abs/2609.05533) | arXiv | 2026-09-02 | ![Star](https://img.shields.io/github/stars/OpenBMB/SimpleMemVLA?style=social&label=Star) [GitHub](https://github.com/OpenBMB/SimpleMemVLA) | |
| [**TemporalFlow-VLA: Learning Physically Grounded Execution History for Long-Horizon Robot Manipulation**](https://arxiv.org/abs/2608.26821) | arXiv | 2026-08-27 | - | |
| [**StreamPI: Streaming Multimodal Temporal Modeling for Vision-Language-Action Models**](https://arxiv.org/abs/2608.26067) | arXiv | 2026-08-26 | ![Star](https://img.shields.io/github/stars/hku-sail/StreamPI?style=social&label=Star) [GitHub](https://github.com/hku-sail/StreamPI) | |
| [**UniMem: Unifying Multimodal Memory and Control for Vision-Language-Action Models**](https://arxiv.org/abs/2608.22869) | arXiv | 2026-08-24 | ![Star](https://img.shields.io/github/stars/losterberg3/unimem-vla-openpi?style=social&label=Star) [GitHub](https://github.com/losterberg3/unimem-vla-openpi) | |
| [**RoboTTT: Context Scaling for Robot Policies**](https://arxiv.org/abs/2607.15275) | arXiv | 2026-07-16 | [Project](https://research.nvidia.com/labs/gear/robottt/) | |
| [**FibVLA: An Efficient Temporal Vision-Language-Action Model with Fibonacci Sampling**](https://arxiv.org/abs/2607.29596) | arXiv | 2026-07-31 | - | |
| [**Dual Latent Memory in Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2607.07608) | arXiv | 2026-07-08 | ![Star](https://img.shields.io/github/stars/quhongyu/LaMem-VLA?style=social&label=Star) [GitHub](https://github.com/quhongyu/LaMem-VLA) | |
| [**NativeMEM: Native Memory Compression for Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2607.06678) | CoRL 2026 | 2026-07-07 | [Project](https://opendrivelab.com/NativeMEM/) | |
| [**FurnitureVLA: Learning Long-Horizon Bimanual Furniture Assembly with Vision-Language-Action Model**](https://arxiv.org/abs/2607.01212) | arXiv | 2026-07-01 | [Project](https://dannymcy.github.io/furniturevla/) | |
| [**KEMO: Event-Driven Keyframe Memory for Long-Horizon Robot Manipulation with VLA Policies**](https://arxiv.org/abs/2606.23589) | arXiv | 2026-06-22 | - | |
| [**Remember what you did?: Learning Behavioral Memories for Partially Observable Object Manipulation**](https://arxiv.org/abs/2606.21188) | arXiv | 2026-06-19 | [Project](https://robo-camp.github.io/) | |
| [**EventVLA: Event-Driven Visual Evidence Memory for Long-Horizon Vision-Language-Action Policies**](https://arxiv.org/abs/2606.20092) | arXiv | 2026-06-18 | ![Star](https://img.shields.io/github/stars/InternRobotics/EventVLA?style=social&label=Star) [GitHub](https://github.com/InternRobotics/EventVLA) | |
| [**TEMPO: Learning Temporal Context for Dynamic Robot Manipulation**](https://arxiv.org/abs/2609.16864) | CoRL 2026 | 2026-09-15 | ![Star](https://img.shields.io/github/stars/tempo-robot/TEMPO?style=social&label=Star) [GitHub](https://github.com/tempo-robot/TEMPO) | |
| [**PrimitiveVLA: Learning Reusable Motion Primitives for Efficient and Generalizable Robotic Manipulation**](https://arxiv.org/abs/2605.28634) | arXiv | 2026-05-27 | - | |
| [**Spatial Memory for Out-of-Vision Manipulation in Vision-Language-Action**](https://arxiv.org/abs/2605.22283) | ICML 2026 | 2026-05-21 | - | |
| [**Long-Horizon Manipulation via Trace-Conditioned VLA Planning**](https://arxiv.org/abs/2604.21924) | arXiv | 2026-04-23 | [Project](https://www.liuisabella.com/LoHoManip/) | |
| [**HELM: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation**](https://arxiv.org/abs/2604.18791) | arXiv | 2026-04-20 | - | |
| [**Beyond Short-Horizon: VQ-Memory for Robust Long-Horizon Manipulation in Non-Markovian Simulation Benchmarks**](https://arxiv.org/abs/2603.09513) | arXiv | 2026-03-10 | [Project](https://vqmemory.github.io/) | |
| [**Non-Markovian Long-Horizon Robot Manipulation via Keyframe Chaining**](https://arxiv.org/abs/2603.01465) | arXiv | 2026-03-02 | ![Star](https://img.shields.io/github/stars/cytoplastm/KC-VLA?style=social&label=Star) [GitHub](https://github.com/cytoplastm/KC-VLA) | |
| [**LiLo-VLA: Compositional Long-Horizon Manipulation via Linked Object-Centric Policies**](https://arxiv.org/abs/2602.21531) | arXiv | 2026-02-25 | [Project](https://yy-gx.github.io/LiLo-VLA/) | |
| [**BagelVLA: Enhancing Long-Horizon Manipulation via Interleaved Vision-Language-Action Generation**](https://arxiv.org/abs/2602.09849) | RSS 2026 | 2026-02-10 | [Project](https://cladernyjorn.github.io/BagelVLA.github.io/) | |
| [**Efficient Long-Horizon Vision-Language-Action Models via Static-Dynamic Disentanglement**](https://arxiv.org/abs/2602.03983) | arXiv | 2026-02-03 | - | |
| [BehaviorVLA: **From Abstraction to Instantiation: Learning Behavioral Representation for Vision-Language-Action Model**](https://arxiv.org/abs/2605.22671) | ICML 2026 | 2026-05-21 | [Project](https://mrok24.github.io/BehaviorVLA/) | |
| [**PALM: Progress-Aware Policy Learning via Affordance Reasoning for Long-Horizon Robotic Manipulation**](https://arxiv.org/abs/2601.07060) | CVPR 2026 | 2026-01-11 | - | |
| [**ManualVLA: A Unified VLA Model for Chain-of-Thought Manual Generation and Robotic Manipulation**](https://arxiv.org/abs/2512.02013) | arXiv | 2025-12-01 | [Project](https://sites.google.com/view/maunalvla/) | |
| [**EvoVLA: Self-Evolving Vision-Language-Action Model**](https://arxiv.org/abs/2511.16166) | arXiv | 2025-11-20 | ![Star](https://img.shields.io/github/stars/AIGeeksGroup/EvoVLA?style=social&label=Star) [GitHub](https://github.com/AIGeeksGroup/EvoVLA) | |
| [**SeqVLA: Sequential Task Execution for Long-Horizon Manipulation with Completion-Aware Vision-Language-Action Model**](https://arxiv.org/abs/2509.14138) | arXiv | 2025-09-17 | - | |
| [**LoHoVLA: A Unified Vision-Language-Action Model for Long-Horizon Embodied Tasks**](https://arxiv.org/abs/2506.00411) | arXiv | 2025-05-31 | [Project](https://www.pi.website/research/knowledge_insulation) | |
| [**Long-VLA: Unleashing Long-Horizon Capability of Vision Language Action Model for Robot Manipulation**](https://arxiv.org/abs/2508.19958) | CoRL 2025 | 2025-08-27 | [Project](https://long-vla.github.io/) | |
| [**Long‑Horizon Language‑Conditioned Imitation Learning for Robotic Manipulation**](https://ieeexplore.ieee.org/abstract/document/10934975/) | TMECH 2025 | 2025-03-20 | - | Partially labeled data |
| _Continue Learning_ |
| [**Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules**](https://arxiv.org/abs/2612.04886) | arXiv | 2026-12-03 | - |  |
| [**SAMBAR: Selective Anchoring via Method of Multipliers for Balanced Knowledge Acquisition and Retention in Vision-Language-Action Models**](https://arxiv.org/abs/2609.32108) | arXiv | 2026-09-26 | [Project](https://iconlab.negarmehr.com/SAMBAR/) |  |
| [**FAN: Foresight Action Normalization for Continual Adaptation of Vision-Language-Action Models**](https://arxiv.org/abs/2609.21358) | arXiv | 2026-09-18 | - |  |
| [**Towards Human-like Physical Intelligence: Lifelong Vision-Language-Action Learning for Robotic Manipulation**](https://arxiv.org/abs/2607.14852) | arXiv | 2026-07-16 | - |  |
| [**World Action Models Enable Continual Imitation Learning with Recurrent Generative Replays**](https://arxiv.org/abs/2606.27374) | arXiv | 2026-06-25 | ![Star](https://img.shields.io/github/stars/ManishGovind/REGEN?style=social&label=Star) [GitHub](https://github.com/ManishGovind/REGEN) |  |
| [**PHASER: Phase-Aware and Semantic Experience Replay for Vision-Language-Action Models**](https://arxiv.org/abs/2606.03598) | arXiv | 2026-06-02 | - |  |
| [**Can VLA Models Learn from Real-World Data Continually without Forgetting?**](https://arxiv.org/abs/2605.26820) | arXiv | 2026-05-26 | ![Star](https://img.shields.io/github/stars/Agentic-Intelligence-Lab/ContinualVLA?style=social&label=Star) [GitHub](https://github.com/Agentic-Intelligence-Lab/ContinualVLA) |  |
| [**PriorVLA: Prior-Preserving Adaptation for Vision-Language-Action Models**](https://arxiv.org/abs/2605.10925) | arXiv | 2026-05-11 | [Project](https://priorvla.github.io/) |  |
| [**NestedVLA: Learning to Consolidate and Generate Skills for Vision-Language-Action Models**](https://arxiv.org/abs/2610.23271) | NeurIPS 2026 | 2026-10-16 | ![Star](https://img.shields.io/github/stars/WanyuGroup/NeurIPS2026-NestedVLA?style=social&label=Star) [GitHub](https://github.com/WanyuGroup/NeurIPS2026-NestedVLA) |  |
| [**OrthoSkillVLA: Continual Skill Learning via Gradient-Informed Skill Subspace Adaptation**](https://arxiv.org/abs/2608.19589) | PRCV 2026 | 2026-08-20 | ![Star](https://img.shields.io/github/stars/Jiaqi-Wangx/OrthoSkillVLA?style=social&label=Star) [GitHub](https://github.com/Jiaqi-Wangx/OrthoSkillVLA) |  |
| [**Simple Recipe Works: Vision-Language-Action Models are Natural Continual Learners with Reinforcement Learning**](https://arxiv.org/abs/2603.11653) | RLC 2026 | 2026-03-12 | ![Star](https://img.shields.io/github/stars/UT-Austin-RobIn/continual-vla-rl?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RobIn/continual-vla-rl) |  |
| [**Pretrained Vision-Language-Action Models are Surprisingly Resistant to Forgetting in Continual Learning**](https://arxiv.org/abs/2603.03818) | ICML 2026 | 2026-03-04 | ![Star](https://img.shields.io/github/stars/Continual-VLAs/continual-openpi?style=social&label=Star) [GitHub](https://github.com/Continual-VLAs/continual-openpi) |  |
| [**Towards Long-Lived Robots: Continual Learning VLA Models via Reinforcement Fine-Tuning**](https://arxiv.org/abs/2602.10503) | arXiv | 2026-02-11 | - |  |
| [**CLARE: Continual Learning for Vision-Language-Action Models via Autonomous Adapter Routing and Expansion**](https://arxiv.org/abs/2601.09512) | RA-L 2026 | 2026-01-14 | ![Star](https://img.shields.io/github/stars/utiasDSL/clare?style=social&label=Star) [GitHub](https://github.com/utiasDSL/clare) |  |
| [**Continually Evolving Skill Knowledge in Vision Language Action Model**](https://arxiv.org/abs/2511.18085) | arXiv | 2025-11-22 | - |  |
| [**Lifelong Imitation Learning with Multimodal Latent Replay and Incremental Adjustment**](https://arxiv.org/abs/2603.10929) | CVPR 2026 | 2026-03-11 | ![Star](https://img.shields.io/github/stars/yfqi/lifelong_mlr_ifa?style=social&label=Star) [GitHub](https://github.com/yfqi/lifelong_mlr_ifa) |  |
| [**AtomicVLA: Unlocking the Potential of Atomic Skill Learning in Robots**](https://arxiv.org/abs/2603.07648) | CVPR 2026 | 2026-03-08 | ![Star](https://img.shields.io/github/stars/zhanglk9/AtomicVLA?style=social&label=Star) [GitHub](https://github.com/zhanglk9/AtomicVLA) |  |
| _Few-shot Learning_ |
| [**SkillPlug: Unsupervised Skill Mining for Few-Shot Adaptation in Robotic Manipulation**](https://arxiv.org/abs/2607.08354) | RA-L 2026 | 2026-07-09 | - |  |
| [**VGAS: Value-Guided Action-Chunk Selection for Few-Shot Vision-Language-Action Adaptation**](https://arxiv.org/abs/2602.07399) | arXiv | 2026-02-07 | ![Star](https://img.shields.io/github/stars/Jyugo-15/VGAS?style=social&label=Star) [GitHub](https://github.com/Jyugo-15/VGAS) |  |
| [**FOCA: Future-Oriented Conditioning for Data-Efficient Vision-Language-Action Adaptation**](https://arxiv.org/abs/2606.20867) | ICML 2026 | 2026-06-18 | ![Star](https://img.shields.io/github/stars/cair-vinuni/FOCA?style=social&label=Star) [GitHub](https://github.com/cair-vinuni/FOCA) |  |
| [**Mechanistic Finetuning of Vision-Language-Action Models via Few-Shot Demonstrations**](https://arxiv.org/abs/2511.22697) | arXiv | 2025-11-27 | [Project](https://chancharikmitra.github.io/robosteering/) |  |
| _Meta Learning_ |
| [**Robotic Policy Adaptation via Weight-Space Meta-Learning**](https://arxiv.org/abs/2606.07217) | arXiv | 2026-06-05 | - |  |
| [**MoS-VLA: A Vision-Language-Action Model with One-Shot Skill Adaptation**](https://arxiv.org/abs/2510.16617) | arXiv | 2025-10-18 | ![Star](https://img.shields.io/github/stars/PhilipZRH/mos-vla?style=social&label=Star) [GitHub](https://github.com/PhilipZRH/mos-vla) |  |
| [**MetaVLA: Unified Meta Co-training For Efficient Embodied Adaptation**](https://arxiv.org/abs/2510.05580) | arXiv | 2025-10-07 | - |  |
| _Test-time Adaptation_ |
| [**M<sup>2</sup>AdaptVLA: Multimodal Memory-Augmented Vision-Language-Action Model with Predictive Test-Time Adaptation**](https://arxiv.org/abs/2611.34560) | arXiv | 2026-11-25 | [Project](https://tlf-tlf.github.io/M2AdaptVLAPage/) |  |
| [**Test-Time Training as Residual Memory for Robot Policies**](https://arxiv.org/abs/2610.04701) | arXiv | 2026-10-03 | [Project](https://hatchetproject.github.io/tttrm/) |  |
| [**StellaVLA: In-Context Structured Demonstration for Generalizable Vision-Language-Action Models**](https://arxiv.org/abs/2608.11671) | arXiv | 2026-08-12 | ![Star](https://img.shields.io/github/stars/StellEdge-AI/StellaVLA?style=social&label=Star) [GitHub](https://github.com/StellEdge-AI/StellaVLA) |  |
| [**A Causality-aware Infer-diagnose-refine Framework for Test-time Modality Adaptation in VLA Models**](https://arxiv.org/abs/2607.25516) | arXiv | 2026-07-28 | ![Star](https://img.shields.io/github/stars/floy4/IDR-Framework?style=social&label=Star) [GitHub](https://github.com/floy4/IDR-Framework) |  |
| [**Retrieve, Don't Retrain: Extending Vision Language Action Models to New Tasks at Test Time**](https://arxiv.org/abs/2606.15631) | arXiv | 2026-06-14 | ![Star](https://img.shields.io/github/stars/jeongeun980906/ReCAP-Cosmos-Policy?style=social&label=Star) [GitHub](https://github.com/jeongeun980906/ReCAP-Cosmos-Policy) |  |
| [**TTT-VLA: Test-Time Latent Prompt Optimization for Vision-Language-Action Models**](https://arxiv.org/abs/2606.03127) | arXiv | 2026-06-02 | - |  |
| [**Retrieve-then-Steer: Online Success Memory for Test-Time Adaptation of Generative VLAs**](https://arxiv.org/abs/2605.10094) | arXiv | 2026-05-11 | - |  |
| [**Test-Time Perturbation Learning with Delayed Feedback for Vision-Language-Action Models**](https://arxiv.org/abs/2604.18107) | CVPR 2026 | 2026-04-20 | ![Star](https://img.shields.io/github/stars/zhoujiahuan1991/CVPR2026-PDF?style=social&label=Star) [GitHub](https://github.com/zhoujiahuan1991/CVPR2026-PDF) |  |
| [**On-the-Fly VLA Adaptation via Test-Time Reinforcement Learning**](https://arxiv.org/abs/2601.06748) | arXiv | 2026-01-11 | - |  |
| [**EVOLVE-VLA: Test-Time Training from Environment Feedback for Vision-Language-Action Models**](https://arxiv.org/abs/2512.14666) | arXiv | 2025-12-16 | ![Star](https://img.shields.io/github/stars/showlab/EVOLVE-VLA?style=social&label=Star) [GitHub](https://github.com/showlab/EVOLVE-VLA) |  |
| [**See Once, Then Act: Vision-Language-Action Model with Task Learning from One-Shot Video Demonstrations**](https://arxiv.org/abs/2512.07582) | arXiv | 2025-12-08 | - |  |
| [**WorldAgen: Unified State-Action Prediction with Test-Time World Model Training**](https://arxiv.org/abs/2609.08162) | AAAI 2026 | 2026-09-08 | ![Star](https://img.shields.io/github/stars/mll-lab-nu/WorldAgen?style=social&label=Star) [GitHub](https://github.com/mll-lab-nu/WorldAgen) |  |
| _Long-tail_ |
| [**Beyond the Majority: Long-tail Imitation Learning for Robotic Manipulation**](https://arxiv.org/abs/2602.06512) | ICRA 2026 | 2026-02-06 | ![Star](https://img.shields.io/github/stars/MLDXY/VLA-long-tail?style=social&label=Star) [GitHub](https://github.com/MLDXY/VLA-long-tail) |  |
| _Overfit_ |
| [**Breaking the Vision-Action Shortcut: Latent Interface Training for Generalizable Robotics Foundation Models**](https://arxiv.org/abs/2609.12641) | arXiv | 2026-09-11 | ![Star](https://img.shields.io/github/stars/MAGICLAB-NUS/LIT?style=social&label=Star) [GitHub](https://github.com/MAGICLAB-NUS/LIT) |  |
| _Environment/Language Changes_ |
| [**Seeing Is Not Reaching: Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models**](https://arxiv.org/abs/2611.32206) | arXiv | 2026-11-24 | ![Star](https://img.shields.io/github/stars/QZhang2111/psg?style=social&label=Star) [GitHub](http://github.com/QZhang2111/psg) |  |
| [**Beyond Linear Decodability: Understanding and Improving Instruction Following in World Action Models**](https://arxiv.org/abs/2611.27401) | arXiv | 2026-11-20 | ![Star](https://img.shields.io/github/stars/RuFlect-Intelligence/Linear-Decodability-Supervision?style=social&label=Star) [GitHub](https://github.com/RuFlect-Intelligence/Linear-Decodability-Supervision) |  |
| [**Tell Robot What Not to Do: A Negation Understanding Perspective**](https://arxiv.org/abs/2610.11952) | arXiv | 2026-10-08 | - |  |
| [**PerturBot: Breaking Shortcut Priors in Vision-Language-Action Models with Perturbative Training**](https://arxiv.org/abs/2610.04616) | arXiv | 2026-10-03 | ![Star](https://img.shields.io/github/stars/aim-uofa/PerturBot?style=social&label=Star) [GitHub](https://github.com/aim-uofa/PerturBot) |  |
| [**RawVLA: Embodied Neural Image Signal Processor For Robotic Manipulation**](https://arxiv.org/abs/2609.37530) | arXiv | 2026-09-29 | ![Star](https://img.shields.io/github/stars/ShuhongLL/RawVLA?style=social&label=Star) [GitHub](https://github.com/ShuhongLL/RawVLA) |  |
| [**Robust Bimanual Vision-Language-Action Models via Embarrassingly Simple Modality Masking**](https://arxiv.org/abs/2608.22419) | arXiv | 2026-08-23 | ![Star](https://img.shields.io/github/stars/m3vla/m3?style=social&label=Star) [GitHub](https://github.com/m3vla/m3) | Distractors |
| [**CompCPZ: Preserving Multi-Modal Intent in Language-Guided Robot Manipulation**](https://arxiv.org/abs/2608.17717) | arXiv | 2026-08-18 | - | Lan |
| [**EquiVLA: A General Framework for Rotationally Equivariant Vision-Language-Action Models**](https://arxiv.org/abs/2606.19784) | arXiv | 2026-06-18 | [Project](https://equivla.github.io/) | View |
| [**Beyond English: Uncovering the Multilingual Gap in Vision-Language-Action Models**](https://arxiv.org/abs/2606.15714) | arXiv | 2026-06-14 | - | Language |
| [**Disentangling Spurious Correlations in Vision-Language-Action Models via Predicting Domain-Invariant Latent Lookahead**](https://arxiv.org/abs/2608.22419) | CoRL 2026 | 2026-09-29 | ![Star](https://img.shields.io/github/stars/DILL-VLA/DILL?style=social&label=Star) [GitHub](https://github.com/DILL-VLA/DILL) |  |
| [**Breaking Lock-In: Preserving Steerability under Low-Data VLA Post-Training**](https://arxiv.org/abs/2604.23121) | arXiv | 2026-04-25 | [Project](https://suninghuang19.github.io/delock_page/) |  |
| [**Unmasking the Illusion of Embodied Reasoning in Vision-Language-Action Models**](https://arxiv.org/abs/2604.18000) | arXiv | 2026-04-20 | ![Star](https://img.shields.io/github/stars/BeingBeyond/BeTTER?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/BeTTER) |  |
| [**Embodied Interpretability: Linking Causal Understanding to Generalization in Vision-Language-Action Models**](https://arxiv.org/abs/2605.00321) | ICML 2026 | 2026-05-01 | - |  |
| [**VLA Models Are More Generalizable Than You Think: Revisiting Physical and Spatial Modeling**](https://arxiv.org/abs/2512.02902) | arXiv | 2025-12-02 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


### 3D Vision Language Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior**](https://arxiv.org/abs/2612.16256) | arXiv | 2026-12-10 | [Project](https://lzrbit.github.io/GeoAlign-WAM/) | |
| [**SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation**](https://arxiv.org/abs/2612.11628) | arXiv | 2026-12-07 | ![Star](https://img.shields.io/github/stars/blinleaf/SpaVLA?style=social&label=Star) [GitHub](https://github.com/blinleaf/SpaVLA) |  |
| [**GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation**](https://arxiv.org/abs/2612.01342) | CoRL 2026 | 2026-12-01 | [Project](https://xyz1206.github.io/GSWAM/) | |
| [**VLA<sup>3</sup>: Towards Native Spatial Super-Sensing in Vision Language Action Model**](https://arxiv.org/abs/2611.40705) | arXiv | 2026-11-30 | - | |
| [**SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice**](https://arxiv.org/abs/2611.35609) | arXiv | 2026-11-26 | ![Star](https://img.shields.io/github/stars/RainyRobo/SeGo-WAM?style=social&label=Star) [GitHub](https://github.com/RainyRobo/SeGo-WAM) | |
| [**Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers**](https://arxiv.org/abs/2611.34199) | arXiv | 2026-11-25 | - | |
| [**Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation**](https://arxiv.org/abs/2611.30963) | arXiv | 2026-11-23 | ![Star](https://img.shields.io/github/stars/anson2333/ForesightForcing?style=social&label=Star) [GitHub](https://github.com/anson2333/ForesightForcing) | |
| [**GenPA: Image Generators as Efficient Robot Policies**](https://arxiv.org/abs/2611.27446) | arXiv | 2026-11-20 | ![Star](https://img.shields.io/github/stars/deng-zian/GenPA?style=social&label=Star) [GitHub](https://github.com/deng-zian/GenPA) | |
| [**TCP4D: A Unified Tool-Center-Point Tracking and Generation Model for Robot Manipulation**](https://arxiv.org/abs/2611.23143) | arXiv | 2026-11-17 | ![Star](https://img.shields.io/github/stars/Livioni/TCP4D?style=social&label=Star) [GitHub](https://github.com/Livioni/TCP4D) | |
| [**STVLA: Spatial-aware and Temporal-memory forVision-Language-Action Models**](https://arxiv.org/abs/2611.16589) | arXiv | 2026-11-12 | [Project](https://stvla.github.io/) | |
| [**GraSLA: A Lightweight Spatial-Language-Action Model with Grasp Hypotheses as Geometric Priors**](https://arxiv.org/abs/2611.15659) | arXiv | 2026-11-11 | ![Star](https://img.shields.io/github/stars/Minakanmi-Yuki/GraSLA?style=social&label=Star) [GitHub](https://github.com/Minakanmi-Yuki/GraSLA) | |
| [**DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight**](https://arxiv.org/abs/2611.11166) | arXiv | 2026-11-08 | [Project](https://dexforesight.github.io/) | |
| [**SLA: Scaling Spatial-Language-Action Model via Continual Pre-training**](https://arxiv.org/abs/2611.08373) | arXiv | 2026-11-05 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/Spatial-Forcing?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/Spatial-Forcing/tree/master/SLA) | |
| [**Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling**](https://arxiv.org/abs/2611.02474) | arXiv | 2026-11-02 | ![Star](https://img.shields.io/github/stars/Droliven/Gnomon4D?style=social&label=Star) [GitHub](https://github.com/Droliven/Gnomon4D/tree/main) | |
| [**E0.5: From Reconstructive to Future-Predictive 3D Foundations for Robotic World-Action Modeling**](https://arxiv.org/abs/2610.36011) | arXiv | 2026-10-26 | - | |
| [**Relational Spatial Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2610.24705) | arXiv | 2026-10-17 | ![Star](https://img.shields.io/github/stars/QM-IPAlab/RIGID?style=social&label=Star) [GitHub](https://github.com/QM-IPAlab/RIGID) | |
| [**ExStereo: Lifting 2D Vision-Language-Action Models to 3D with Explicit Stereo Representations**](https://arxiv.org/abs/2610.04805) | arXiv | 2026-10-03 | [Project](https://exstereo-vla.github.io/ExStereo/) | |
| [**XGenAct: Geometry-Enhanced World Action Models through Cross-Task Generation**](https://arxiv.org/abs/2610.03516) | arXiv | 2026-10-02 | - | |
| [**PointWAM: 3D World Action Modeling for Dexterous Robotic Manipulation**](https://arxiv.org/abs/2610.02840) | arXiv | 2026-10-02 | [Project](https://chrockey.github.io/PointWAM/) | |
| [**SkeleWAM: Skeleton World-Action Modeling for Efficient Robotic Manipulation**](https://arxiv.org/abs/2610.02120) | arXiv | 2026-10-01 | [Project](https://skelewam-project.github.io/) | |
| [**Spatial Grafting: Grounding 3D Features for Flow-Matching Robot Policies**](https://arxiv.org/abs/2609.35249) | arXiv | 2026-09-28 | - | |
| [**From World Models to World Action Models: Rethinking Next-State Prediction**](https://arxiv.org/abs/2609.34414) | arXiv | 2026-09-28 | - | |
| [**InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data**](https://arxiv.org/abs/2609.31394) | arXiv | 2026-09-25 | ![Star](https://img.shields.io/github/stars/InternRobotics/InternW0-Delta?style=social&label=Star) [GitHub](https://github.com/InternRobotics/InternW0-Delta) | |
| [**MachEmbodied-U0: Unified Understanding and Generation Model for Embodied Intelligence**](https://arxiv.org/abs/2609.25627) | arXiv | 2026-09-22 | ![Star](https://img.shields.io/github/stars/MachEmbodied/ME-U0?style=social&label=Star) [GitHub](https://github.com/MachEmbodied/ME-U0) | |
| [**Grounded Action Model: 3D Grounding as a Foundation for Robotics**](https://arxiv.org/abs/2609.23863) | arXiv | 2026-09-20 | ![Star](https://img.shields.io/github/stars/GehaoZhang6/Grounded-Action-Model?style=social&label=Star) [GitHub](https://github.com/GehaoZhang6/Grounded-Action-Model) | |
| [**Acting in Meters: Learning Metric Interactions for Precise Robotic Manipulation**](https://arxiv.org/abs/2609.18243) | arXiv | 2026-09-16 | - | |
| [**Modality-Autoregressive World-Action Models**](https://arxiv.org/abs/2609.17524) | arXiv | 2026-09-15 | [Project](https://adamhung60.github.io/ModAR/) | |
| [**A4A: Cross-Embodiment Transfer of Action-Oriented 4D Affordances from Human Demonstrations**](https://arxiv.org/abs/2609.05892) | arXiv | 2026-09-05 | ![Star](https://img.shields.io/github/stars/ru-arcl/a4a?style=social&label=Star) [GitHub](https://github.com/ru-arcl/a4a) | |
| [**Spatially Aware World Action Model via Geometric Latent Diffusion**](https://arxiv.org/abs/2609.02531) | arXiv | 2026-09-02 | ![Star](https://img.shields.io/github/stars/jlopetegui98/sa-wam?style=social&label=Star) [GitHub](https://github.com/jlopetegui98/sa-wam) | |
| [**Temporal Forcing: 4D Representation Alignment for Vision-Language-Action Models**](https://arxiv.org/abs/2608.30643) | arXiv | 2026-08-31 | - | |
| [**GaussianWAM: Distilling Geometry and Semantics from 3D Gaussian Fields into World-Action Models**](https://arxiv.org/abs/2608.24714) | arXiv | 2026-08-25 | ![Star](https://img.shields.io/github/stars/TuojingAI/GaussianWAM?style=social&label=Star) [GitHub](https://github.com/TuojingAI/GaussianWAM) | |
| [**AtlasVLA: Persistent World-Ego State Modeling for Vision-Language-Action Models**](https://arxiv.org/abs/2608.06729) | arXiv | 2026-08-07 | - | |
| [**LAWM-3D: Learning 3D-Aware Latent Actions from Human Videos for Generalizable Robot World Models**](https://arxiv.org/abs/2608.05706) | arXiv | 2026-08-06 | - | |
| [**Multi-View Unified Camera Fields: Geometry-Shaped Action-Facing Representations for RGB-Only Multi-Camera VLA Policies**](https://arxiv.org/abs/2608.01826) | arXiv | 2026-08-03 | - | |
| [**Explicit Kinematic Guidance from Analytic Concepts for Vision-Language-Action Models**](https://arxiv.org/abs/2607.26513) | arXiv | 2026-07-29 | [Project](https://sunmmyy.github.io/sage/) | |
| [**VistaVLA: Geometry- and Semantic-Aware 3D Gaussian-Grounded VLA for Robotic Manipulation**](https://arxiv.org/abs/2607.12356) | arXiv | 2026-07-14 | - | |
| [**See like a Robot: Robot-Centric Pointmaps for Vision-Language-Action Models**](https://arxiv.org/abs/2607.11498) | arXiv | 2026-07-13 | [Project](https://davian-robotics.github.io/pointmap/) | |
| [**Lift3D-VLA: Lifting VLA Models to 3D Geometry and Dynamics-Aware Manipulation**](https://arxiv.org/abs/2607.06564) | arXiv | 2026-07-07 | [Project](https://lift3dvla.github.io/) | |
| [**Learning 4D Geometric Priors for Inference-Efficient World Action Models**](https://arxiv.org/abs/2607.05468) | arXiv | 2026-07-06 | - | |
| [**Geometry-Aware Motion Latents for Learning Robust Manipulation Policies**](https://arxiv.org/abs/2607.04714) | arXiv | 2026-07-06 | - | |
| [**G<sup>3</sup>VLA: Geometric inductive bias for Vision-Language-Action Models**](https://arxiv.org/abs/2606.24472) | arXiv | 2026-06-23 | [Project](https://sites.google.com/view/g3vla) | |
| [**WALA Learning Executable Latent Actions from Action-Labeled Demonstrations and Action-Free Videos**](https://arxiv.org/abs/2607.11397) | arXiv | 2026-07-13 | ![Star](https://img.shields.io/github/stars/liujiahao2077/WALA?style=social&label=Star) [GitHub](https://github.com/liujiahao2077/WALA) | |
| [**WSA<sub>1</sub>: a 3D-Centric World-Spatial-Action Model for Generalizable Robot Control**](https://arxiv.org/abs/2607.03941) | arXiv | 2026-07-04 | ![Star](https://img.shields.io/github/stars/zaleni/WSA?style=social&label=Star) [GitHub](https://github.com/zaleni/WSA) | |
| [**MV-Actor: Aligning Multi-View Semantics and Spatial Awareness for Bimanual Manipulation**](https://arxiv.org/abs/2606.10899) | arXiv | 2026-06-09 | ![Star](https://img.shields.io/github/stars/TianYinchen56/MV-Actor?style=social&label=Star) [GitHub](https://github.com/TianYinchen56/MV-Actor) | |
| [**ActionMap: Robot Policy Learning via Voxel Action Heatmap**](https://arxiv.org/abs/2606.06904) | arXiv | 2026-06-05 | ![Star](https://img.shields.io/github/stars/showlab/ActionMap?style=social&label=Star) [GitHub](https://github.com/showlab/ActionMap) | |
| [**3DThinkVLA: Endowing Vision-Language-Action Models with Latent 3D Priors via 3D-Thinking-Guided Co-training**](https://arxiv.org/abs/2606.04436) | arXiv | 2026-06-03 | - | |
| [**Dexterity-BEV: Aligning 3D World and Actions for Generalizable Robot Policies Learning**](https://arxiv.org/abs/2606.02274) | arXiv | 2026-06-01 | [Project](https://hnuzhy.github.io/projects/Dex-BEV/) | |
| [**ELAN4D: Embodiment-Centric 4D Supervision for Vision-Language-Action Models via Plug-and-Play Adaptation**](https://arxiv.org/abs/2605.30484) | arXiv | 2026-05-28 | - | |
| [**3DVLA: Enhancing Vision-Language-Action Models via 3D Spatial and Instance Understanding**](https://arxiv.org/abs/2605.29416) | arXiv | 2026-05-28 | - | |
| [**GeomVLA: Unifying Scene, Motion, and Action in 3D**](https://arxiv.org/abs/2609.13812) | CoRL 2026 | 2026-09-12 | [Project](https://ziyin-xiong.github.io/geomvla.io/) | |
| [**Understanding the Impact of Geometric Foundation Models on Vision-Language-Action Models**](https://arxiv.org/abs/2605.24642) | arXiv | 2026-05-23 | - | |
| [**GaussianDream: A Feed-Forward 3D Gaussian World Model for Robotic Manipulation**](https://arxiv.org/abs/2605.20752) | arXiv | 2026-05-20 | ![Star](https://img.shields.io/github/stars/TuojingAI/GaussianDream?style=social&label=Star) [GitHub](https://github.com/TuojingAI/GaussianDream) | |
| [**Evo-Depth: A Lightweight Depth-Enhanced Vision-Language-Action Model**](https://arxiv.org/abs/2605.14950) | arXiv | 2026-05-14 | ![Star](https://img.shields.io/github/stars/MINT-SJTU/Evo-Depth?style=social&label=Star) [GitHub](https://github.com/MINT-SJTU/Evo-Depth) | |
| [**IntentVLA: Short-Horizon Intent Modeling for Aliased Robot Manipulation**](https://arxiv.org/abs/2605.14712) | arXiv | 2026-05-14 | ![Star](https://img.shields.io/github/stars/ZGC-EmbodyAI/IntentVLA?style=social&label=Star) [GitHub](https://github.com/ZGC-EmbodyAI/IntentVLA) | 
| [**Learning Action Manifold with Multi-view Latent Priors for Robotic Manipulation**](https://arxiv.org/abs/2605.11832) | arXiv | 2026-05-12 | ![Star](https://img.shields.io/github/stars/junjxiao/Multi-view-VLA?style=social&label=Star) [GitHub](https://github.com/junjxiao/Multi-view-VLA) | |
| [**Spatial Representation Distillation and Knowledge Routing for Vision-Language-Action Models**](https://arxiv.org/abs/2611.10443) | NeurIPS 2026 | 2026-11-07 | ![Star](https://img.shields.io/github/stars/park-jungin/spark-vla?style=social&label=Star) [GitHub](https://github.com/park-jungin/spark-vla) | |
| [**STARRY: Spatial-Temporal Action-Centric World Modeling for Robotic Manipulation**](https://arxiv.org/abs/2604.26848) | arXiv | 2026-04-29 | - | |
| [**BridgeACT: Bridging Human Demonstrations to Robot Actions via Unified Tool-Target Affordances**](https://arxiv.org/abs/2604.23249) | arXiv | 2026-04-25 | - | |
| [**ST-π: Structured SpatioTemporal VLA for Robotic Manipulation**](https://arxiv.org/abs/2604.17880) | arXiv | 2026-04-20 | ![Star](https://img.shields.io/github/stars/chuanhaoma/ST-pi?style=social&label=Star) [GitHub](https://github.com/chuanhaoma/ST-pi) | |
| [**Robotic Manipulation is Vision-to-Geometry Mapping (f(v) \rightarrow G): Vision-Geometry Backbones over Language and Video Models**](https://arxiv.org/abs/2604.12908) | MM 2026 | 2026-04-14 | - | |
| [**3D-Mix for VLA: A Plug-and-Play Module for Integrating VGGT-based 3D Information into Vision-Language-Action Models**](https://arxiv.org/abs/2603.24393) | arXiv | 2026-03-25 | ![Star](https://img.shields.io/github/stars/ZGC-EmbodyAI/3DMix-for-VLA?style=social&label=Star) [GitHub](https://github.com/ZGC-EmbodyAI/3DMix-for-VLA) | |
| [**Scaling Sim-to-Real Reinforcement Learning for Robot VLAs with Generative 3D Worlds**](https://arxiv.org/abs/2603.18532) | CoRL 2026 | 2026-03-19 | - | |
| [**ST-VLA: Enabling 4D-Aware Spatiotemporal Understanding for General Robot Manipulation**](https://arxiv.org/abs/2603.13788) | arXiv | 2026-03-14 | [Project](https://oucx117.github.io/ST-VLA/) | |
| [**OmniStream: Mastering Perception, Reconstruction and Action in Continuous Streams**](https://arxiv.org/abs/2603.12265) | arXiv | 2026-03-12 | ![Star](https://img.shields.io/github/stars/Go2Heart/OmniStream?style=social&label=Star) [GitHub](https://github.com/Go2Heart/OmniStream) | |
| [**DepthCache: Depth-Guided Training-Free Visual Token Merging for Vision-Language-Action Model Inference**](https://arxiv.org/abs/2603.10469) | arXiv | 2026-03-11 | - | |
| [**GST-VLA: Structured Gaussian Spatial Tokens for 3D Depth-Aware Vision-Language-Action Models**](https://arxiv.org/abs/2603.09079) | arXiv | 2026-03-10 | - | |
| [**ΔVLA: Prior-Guided Vision-Language-Action Models via World Knowledge Variation**](https://arxiv.org/abs/2603.08361) | arXiv | 2026-03-09 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/DeltaVLA?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/DeltaVLA) | |
| [**3D HAMSTER: Bridging Planning and Control in Hierarchical Vision Language Action Models through 3D Trajectory Guidance**](https://arxiv.org/abs/2606.31329) | IROS 2026 | 2026-06-30 | ![Star](https://img.shields.io/github/stars/DAVIAN-Robotics/3D_HAMSTER?style=social&label=Star) [GitHub](https://github.com/DAVIAN-Robotics/3D_HAMSTER) | |
| [**PhysMani: Physics-principled 3D World Model for Dynamic Object Manipulation**](https://arxiv.org/abs/2607.01938) | ECCV 2026 | 2026-07-02 | ![Star](https://img.shields.io/github/stars/vLAR-group/PhysMani?style=social&label=Star) [GitHub](https://github.com/vLAR-group/PhysMani) | |
| [**Pri4R: Learning World Dynamics for Vision-Language-Action Models with Privileged 4D Representation**](https://arxiv.org/abs/2603.01549) | arXiv | 2026-03-02 | [Project](https://jiiiisoo.github.io/Pri4R/) | |
| [**TGM-VLA: Task-Guided Mixup for Sampling-Efficient and Robust Robotic Manipulation**](https://arxiv.org/abs/2603.00615) | arXiv | 2026-02-28 | ![Star](https://img.shields.io/github/stars/PuFanqi23/TGM-VLA?style=social&label=Star) [GitHub](https://github.com/PuFanqi23/TGM-VLA) | |
| [**UniLACT: Depth-Aware RGB Latent Action Learning for Vision-Language-Action Models**](https://arxiv.org/abs/2602.20231) | arXiv | 2026-02-23 | ![Star](https://img.shields.io/github/stars/ManishGovind/UniLACT?style=social&label=Star) [GitHub](https://github.com/ManishGovind/UniLACT) | |
| [**Universal Pose Pretraining for Generalizable Vision-Language-Action Policies**](https://arxiv.org/abs/2602.19710) | RSS 2026 | 2026-02-23 | [Project](https://hetolin.github.io/PoseVLA/) | |
| [**ROCKET: Residual-Oriented Multi-Layer Alignment for Spatially-Aware Vision-Language-Action Models**](https://arxiv.org/abs/2602.17951) | arXiv | 2026-02-20 | - | |
| [**HoloBrain-0 Technical Report**](https://arxiv.org/abs/2602.12062) | arXiv | 2026-02-12 | ![Star](https://img.shields.io/github/stars/HorizonRobotics/RoboOrchardLab?style=social&label=Star) [GitHub](https://github.com/HorizonRobotics/RoboOrchardLab/tree/master/projects/holobrain) | |
| [**AugVLA-3D: Depth-Driven Feature Augmentation for Vision-Language-Action Models**](https://arxiv.org/abs/2602.10698) | ICRA 2026 | 2026-02-11 | - | |
| [**GeneralVLA: Generalizable Vision-Language-Action Models with Knowledge-Guided Trajectory Planning**](https://arxiv.org/abs/2602.04315) | arXiv | 2026-02-04 | ![Star](https://img.shields.io/github/stars/AIGeeksGroup/GeneralVLA?style=social&label=Star) [GitHub](https://github.com/AIGeeksGroup/GeneralVLA) | |
| [**PointACT: Vision-Language-Action Models with Multi-Scale Point-Action Interaction**](https://arxiv.org/abs/2605.21414) | RSS 2026 | 2026-05-20 | [Project](https://cshizhe.github.io/projects/pointact.html) | |
| [**Any3D-VLA: Enhancing VLA Robustness via Diverse Point Clouds**](https://arxiv.org/abs/2602.00807) | ICML 2026 | 2026-01-31 | ![Star](https://img.shields.io/github/stars/XianzheFan/Any3D-VLA?style=social&label=Star) [GitHub](https://github.com/XianzheFan/Any3D-VLA) | |
| [LingBot-VLA: **A Pragmatic VLA Foundation Model**](https://arxiv.org/abs/2601.18692) | arXiv | 2026-01-26 | ![Star](https://img.shields.io/github/stars/robbyant/lingbot-vla?style=social&label=Star) [GitHub](https://github.com/robbyant/lingbot-vla) | |
| [**PEAfowl: Perception-Enhanced Multi-View Vision-Language-Action for Bimanual Manipulation**](https://arxiv.org/abs/2601.17885) | RA-L 2026 | 2026-01-25 | ![Star](https://img.shields.io/github/stars/kianyale/PEAfowl?style=social&label=Star) [GitHub](https://github.com/kianyale/PEAfowl) |  |
| [**ActiveVLA: Injecting Active Perception into Vision-Language-Action Models for Precise 3D Robotic Manipulation**](https://arxiv.org/abs/2601.08325) | arXiv | 2026-01-13 | ![Star](https://img.shields.io/github/stars/ZhenyangLiu/ActiveVLA-Injecting-Active-Perception-into-VLA?style=social&label=Star) [GitHub](https://github.com/ZhenyangLiu/ActiveVLA-Injecting-Active-Perception-into-VLA) |  |
| [**LaST<sub>0</sub>: Latent Spatio-Temporal Chain-of-Thought for Robotic Vision-Language-Action Model**](https://arxiv.org/abs/2601.05248) | ICML 2026 | 2026-01-08 | [Project](https://vla-last0.github.io/) |  |
| [**StereoVLA: Enhancing Vision-Language-Action Models with Stereo Vision**](https://arxiv.org/abs/2512.21970) | arXiv | 2025-12-26 | ![Star](https://img.shields.io/github/stars/shengliangd/StereoVLA?style=social&label=Star) [GitHub](https://github.com/shengliangd/StereoVLA) |  |
| [**GeoPredict: Leveraging Predictive Kinematics and 3D Gaussian Geometry for Precise VLA Manipulation**](https://arxiv.org/abs/2512.16811) | CVPR 2026 | 2025-12-18 | ![Star](https://img.shields.io/github/stars/jingjingqian75/GeoPredict?style=social&label=Star) [GitHub](https://github.com/jingjingqian75/GeoPredict) |  |
| [**VERM: Leveraging Foundation Models to Create a Virtual Eye for Efficient 3D Robotic Manipulation**](https://arxiv.org/abs/2512.16724) | RA-L 2025 | 2025-12-18 | [Project](https://verm-ral.github.io/) |  |
| [VIPA-VLA: **Spatial-Aware VLA Pretraining through Visual-Physical Alignment from Human Videos**](https://arxiv.org/abs/2512.13080) | CVPR 2026 | 2025-12-15 | ![Star](https://img.shields.io/github/stars/BeingBeyond/VIPA-VLA?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/VIPA-VLA) |  |
| [**Affordance Field Intervention: Enabling VLAs to Escape Memory Traps in Robotic Manipulation**](https://arxiv.org/abs/2512.07472) | CVPR 2026 | 2025-12-08 | - |  |
| [**SPEAR-1: Scaling Beyond Robot Demonstrations via 3D Understanding**](https://arxiv.org/abs/2511.17411) | arXiv | 2025-11-21 | - |  |
| [**VLA-4D: Embedding 4D Awareness into Vision-Language-Action Models for SpatioTemporally Coherent Robotic Manipulation**](https://arxiv.org/abs/2511.17199) | arXiv | 2025-11-21 | - |  |
| [**ConsisVLA-4D: Advancing Spatiotemporal Consistency in Efficient 3D-Perception and 4D-Reasoning for Robotic Manipulation**](https://arxiv.org/abs/2605.05126) | CVPR 2026 | 2026-05-06 | ![Star](https://img.shields.io/github/stars/iLearn-Lab/CVPR26-ConsisVLA-4D?style=social&label=Star) [GitHub](https://github.com/iLearn-Lab/CVPR26-ConsisVLA-4D) | |
| [**OmniVGGT: Omni-Modality Driven Visual Geometry Grounded Transformer**](https://arxiv.org/abs/2511.10560) | CVPR 2026 | 2025-11-13 | ![Star](https://img.shields.io/github/stars/Livioni/OmniVGGT-official?style=social&label=Star) [GitHub](https://github.com/Livioni/OmniVGGT-official) |  |
| [**Generalizable Hierarchical Skill Learning via Object-Centric Representation**](https://arxiv.org/abs/2510.21121) | RA-L 2026 | 2025-10-24 | [Project](https://codemasterzhao.github.io/GSL/) |  |
| [**From Spatial to Actions: Grounding Vision-Language-Action Model in Spatial Foundation Priors**](https://arxiv.org/abs/2510.17439) | ICLR 2026 | 2025-10-20 | [Project](https://falcon-vla.github.io/) |  |
| [**QDepth-VLA: Quantized Depth Prediction as Auxiliary Supervision for Vision-Language-Action Models**](https://arxiv.org/abs/2510.14836) | arXiv | 2025-10-16 | - |  |
| [**DepthVLA: Enhancing Vision-Language-Action Models with Depth-Aware Spatial Reasoning**](https://arxiv.org/abs/2510.13375) | arXiv | 2025-10-15 | - |  |
| [**Spatial Forcing: Implicit Spatial Representation Alignment for Vision-language-action Model**](https://arxiv.org/abs/2510.12276) | ICLR 2026 | 2025-10-14 | ![Star](https://img.shields.io/github/stars/OpenHelix-Team/Spatial-Forcing?style=social&label=Star) [GitHub](https://github.com/OpenHelix-Team/Spatial-Forcing) |  |
| [**Cortical Policy: A Dual-Stream View Transformer for Robotic Manipulation**](https://arxiv.org/abs/2603.21051) | ICLR 2026 | 2026-03-22 | - | |
| [**Large Pre-Trained Models for Bimanual Manipulation in 3D**](https://arxiv.org/abs/2509.20579) | Humanoids 2025 | 2025-09-24 | - |  |
| [**Eva-VLA: Evaluating Vision-Language-Action Models's Robustness Under Real-World Physical Variations**](https://arxiv.org/abs/2509.18953) | arXiv | 2025-09-23 | [Project](https://fpcvla.github.io/) |  |
| [**GP3: A 3D Geometry-Aware Policy with Multi-View Images for Robotic Manipulation**](https://arxiv.org/abs/2509.15733) | arXiv | 2025-09-19 | - |  |
| [**Imagine2Act: Leveraging Object-Action Motion Consistency from Imagined Goals for Robotic Manipulation**](https://arxiv.org/abs/2509.17125) | arXiv | 2025-09-21 | [Project](https://sites.google.com/view/imagine2act) |  |
| [**GeoAware-VLA: Implicit Geometry Aware Vision-Language-Action Model**](https://arxiv.org/abs/2509.14117) | arXiv | 2025-09-17 | - |  |
| [**GeoVLA: Empowering 3D Representations in Vision-Language-Action Models**](https://arxiv.org/abs/2508.09071) | arXiv | 2025-08-12 | [Project](https://linsun449.github.io/GeoVLA/) |  |
| [**GraphCoT-VLA: A 3D Spatial-Aware Reasoning Vision-Language-Action Model for Robotic Manipulation with Ambiguous Instructions**](https://arxiv.org/abs/2508.07650) | AAAI 2026 | 2025-08-11 | - |  |
| [**Learning to See and Act: Task-Aware View Planning for Robotic Manipulation**](https://arxiv.org/abs/2508.05186) | CVPR 2026 | 2025-08-07 | ![Star](https://img.shields.io/github/stars/HCPLab-SYSU/TAVP?style=social&label=Star) [GitHub](https://github.com/HCPLab-SYSU/TAVP) |  |
| [**Evo-0: Vision-Language-Action Model with Implicit Spatial Understanding**](https://arxiv.org/abs/2507.00416) | arXiv | 2025-07-01 | - | |
| [**BridgeVLA: Input-Output Alignment for Efficient 3D Manipulation Learning with Vision-Language Models**](https://arxiv.org/abs/2506.07961) | NeurIPS 2025 | 2025-06-09 | ![Star](https://img.shields.io/github/stars/BridgeVLA/BridgeVLA?style=social&label=Star) [GitHub](https://github.com/BridgeVLA/BridgeVLA) | |
| [**OG-VLA: 3D-Aware Vision Language Action Model via Orthographic Image Generation**](https://arxiv.org/abs/2506.01196) | arXiv | 2025-06-01 | [Project](https://og-vla.github.io/) | |
| [**FP3: A 3D Foundation Policy for Robotic Manipulation**](https://arxiv.org/abs/2503.08950) | arXiv | 2025-03-11 | ![Star](https://img.shields.io/github/stars/horipse01/3d-foundation-policy?style=social&label=Star) [GitHub](https://github.com/horipse01/3d-foundation-policy) |  |
| [**SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model**](https://arxiv.org/abs/2501.15830) | RSS 2025 | 2025-01-27 | ![Star](https://img.shields.io/github/stars/SpatialVLA/SpatialVLA?style=social&label=Star) [GitHub](https://github.com/SpatialVLA/SpatialVLA) |  |
| [**RoboTron-Mani: All-in-One Multimodal Large Model for Robotic Manipulation**](https://arxiv.org/abs/2412.07215) | ICCV 2025 | 2024-12-10 | ![Star](https://img.shields.io/github/stars/EmbodiedAI-RoboTron/RoboTron-Mani?style=social&label=Star) [GitHub](https://github.com/EmbodiedAI-RoboTron/RoboTron-Mani) |  |
| [**3D CAVLA: Leveraging Depth and 3D Context to Generalize Vision Language Action Models for Unseen Tasks**](https://arxiv.org/abs/2505.05800) | CVPRW 2025 | 2025-05-09 | ![Star](https://img.shields.io/github/stars/vineet2104/3dcavla?style=social&label=Star) [GitHub](https://github.com/vineet2104/3dcavla) |  |
| [**VoxAct-B: Voxel-Based Acting and Stabilizing Policy for Bimanual Manipulation**](https://arxiv.org/abs/2407.04152) | CoRL 2024 | 2024-07-04 | ![Star](https://img.shields.io/github/stars/VoxAct-B/voxactb?style=social&label=Star) [GitHub](https://github.com/VoxAct-B/voxactb) |  |
| [**VIHE: Virtual In-Hand Eye Transformer for 3D Robotic Manipulation**](https://arxiv.org/abs/2403.11461) | IROS 2024 | 2024-03-13 | ![Star](https://img.shields.io/github/stars/doublelei/VIHE?style=social&label=Star) [GitHub](https://github.com/doublelei/VIHE) |  |
| [**3D-VLA: A 3D Vision-Language-Action Generative World Model**](https://arxiv.org/abs/2403.09631) | ICML 2024 | 2024-03-14 | ![Star](https://img.shields.io/github/stars/UMass-Foundation-Model/3D-VLA?style=social&label=Star) [GitHub](https://github.com/UMass-Foundation-Model/3D-VLA) |  |
| [**ChainedDiffuser: Unifying Trajectory Diffusion and Keypose Prediction for Robotic Manipulation**](https://openreview.net/forum?id=W0zgY2mBTA8) | CoRL 2023 | 2023-08-31 | ![Star](https://img.shields.io/github/stars/zhouxian/act3d-chained-diffuser?style=social&label=Star) [GitHub](https://github.com/zhouxian/act3d-chained-diffuser) |  |
| [SGR: **A Universal Semantic-Geometric Representation for Robotic Manipulation**](https://arxiv.org/abs/2306.10474) | CoRL 2023 | 2023-06-18 | ![Star](https://img.shields.io/github/stars/TongZhangTHU/sgr?style=social&label=Star) [GitHub](https://github.com/TongZhangTHU/sgr) |  |
| [PerAct: **Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation**](https://arxiv.org/abs/2209.05451) | CoRL 2022 | 2022-09-12 | ![Star](https://img.shields.io/github/stars/peract/peract?style=social&label=Star)  [GitHub](https://github.com/peract/peract) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Empirical Study of Vision Language Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis**](https://arxiv.org/abs/2612.13258) | arXiv | 2026-12-08 | ![Star](https://img.shields.io/github/stars/MassLab-SII/WorldAAKit?style=social&label=Star) [GitHub](https://github.com/MassLab-SII/WorldAAKit) | |
| [**RoboSeed: Multidimensional Evaluation of Vision-Language-Action and World-Action Models: Capability, Resource Affordability, and Research Evidence**](https://arxiv.org/abs/2610.40026) | arXiv | 2026-10-29 | ![Star](https://img.shields.io/github/stars/PrimitiveX/RoboSeed?style=social&label=Star) [GitHub](https://github.com/PrimitiveX/RoboSeed) | |
| [**Causal Analysis of Robot Foundation Models Enables Efficiency Gains**](https://arxiv.org/abs/2610.20750) | arXiv | 2026-10-14 | ![Star](https://img.shields.io/github/stars/goodfire-ai/robotics_causal_analysis?style=social&label=Star) [GitHub](https://github.com/goodfire-ai/robotics_causal_analysis) | |
| [**Sensorimotor Alignment: A Platonic Proxy for Embodied Policy Success**](https://arxiv.org/abs/2610.31670) | arXiv | 2026-10-23 | ![Star](https://img.shields.io/github/stars/yunfeixie233/sensorimotor-alignment?style=social&label=Star) [GitHub](https://github.com/yunfeixie233/sensorimotor-alignment) | |
| [**What Would Removing This Corruption Change? Failure Attribution for Vision-Language-Action Models**](https://arxiv.org/abs/2610.27277) | arXiv | 2026-10-19 | - | |
| [**A Phenomenology of Neural Geometry in Vision-Language-Action Models**](https://arxiv.org/abs/2610.20840) | arXiv | 2026-10-14 | ![Star](https://img.shields.io/github/stars/goodfire-ai/vla-geometry?style=social&label=Star) [GitHub](https://github.com/goodfire-ai/vla-geometry) | |
| [**What Matters in Designing World Action Models: An Empirical Study**](https://arxiv.org/abs/2609.24048) | arXiv | 2026-09-21 | - | |
| [**From Rollout to Reset: A Graph-Based Harness for Autonomous Long-Horizon Manipulation Evaluation**](https://arxiv.org/abs/2609.19413) | arXiv | 2026-09-16 | ![Star](https://img.shields.io/github/stars/YY-GX/HALTER?style=social&label=Star) [GitHub](https://github.com/YY-GX/HALTER) | |
| [**Beyond Data Scaling: Representation-Centric Continued Pre-training for Vision-Language-Action Models**](https://arxiv.org/abs/2608.27550) | arXiv | 2026-08-27 | ![Star](https://img.shields.io/github/stars/starVLA/VLAct?style=social&label=Star) [GitHub](https://github.com/starVLA/VLAct) | |
| [**How Should Vision-Language-Action Models Use Proprioceptive State?**](https://arxiv.org/abs/2608.03052) | arXiv | 2026-08-04 | ![Star](https://img.shields.io/github/stars/CognitiveAISystems/Act2Answer?style=social&label=Star) [GitHub](https://github.com/CognitiveAISystems/Act2Answer) | |
| [**Why Does Action Chunking Improve Behavioral Cloning Performance in Robotic Control?**](https://arxiv.org/abs/2608.02547) | arXiv | 2026-08-03 | [Project](https://action-chunking.github.io/) | |
| [**TRACT: Temporally Routed Action Chunks with Chronological Phase Authority for Contact-Rich Manipulation**](https://arxiv.org/abs/2607.29285) | ROBIO 2026 | 2026-07-31 | - | |
| [**VLAFlow: A Unified Training Framework for Vision-Language-Action Models via Co-training and Future Latent Alignment**](https://arxiv.org/abs/2607.01586) | arXiv | 2026-07-02 | ![Star](https://img.shields.io/github/stars/MindVLA-Team/VLAFlow?style=social&label=Star) [GitHub](https://github.com/MindVLA-Team/VLAFlow) | |
| [**Does VLA Even Know the Basics? Measuring Commonsense and World Knowledge Retention in Vision-Language-Action Models**](https://arxiv.org/abs/2606.19297) | arXiv | 2026-06-17 | ![Star](https://img.shields.io/github/stars/CognitiveAISystems/Act2Answer?style=social&label=Star) [GitHub](https://github.com/CognitiveAISystems/Act2Answer) | |
| [**What Are We Actually Benchmarking in Robot Manipulation?**](https://arxiv.org/abs/2606.04233) | arXiv | 2026-06-02 | [Project](https://ripl.github.io/manipulation_benchmark_audit/) | |
| [**VLA-Trace: Diagnosing Vision-Language-Action Models through Representation and Behavior Tracing**](https://arxiv.org/abs/2605.30117) | arXiv | 2026-05-28 | ![Star](https://img.shields.io/github/stars/VLA-Trace/VLA-Trace?style=social&label=Star) [GitHub](https://github.com/VLA-Trace/VLA-Trace) | |
| [**How VLAs (Really) Work In Open-World Environments**](https://arxiv.org/abs/2604.21192) | arXiv | 2026-04-23 | - | |
| [**RoboPlayground: Democratizing Robotic Evaluation through Structured Physical Domains**](https://arxiv.org/abs/2604.05226) | arXiv | 2026-04-06 | [Project](https://roboplayground.github.io/) | |
| [**Sparse Autoencoders Reveal Interpretable and Steerable Features in VLA Models**](https://arxiv.org/abs/2603.19183) | arXiv | 2026-03-19 | [Project](https://drvla.github.io/) | Steerable Features |
| [**Beyond Binary Success: Sample-Efficient and Statistically Rigorous Robot Policy Comparison**](https://arxiv.org/abs/2603.13616) | arXiv | 2026-03-13 | - | |
| [**Metamorphic Testing of Vision-Language Action-Enabled Robots**](https://arxiv.org/abs/2602.22579) | arXiv | 2026-02-26 | - | |
| [**VLANeXt: Recipes for Building Strong VLA Models**](https://arxiv.org/abs/2602.18532) | ICML 2026 | 2026-02-20 | ![Star](https://img.shields.io/github/stars/DravenALG/VLANeXt?style=social&label=Star) [GitHub](https://github.com/DravenALG/VLANeXt) | |
| [**Rethinking Visual-Language-Action Model Scaling: Alignment, Mixture, and Regularization**](https://arxiv.org/abs/2602.09722) | arXiv | 2026-02-10 | ![Star](https://img.shields.io/github/stars/BeingBeyond/Rethink_VLA?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/Rethink_VLA) | |
| [**RLinf-USER: A Unified and Extensible System for Real-World Online Policy Learning in Embodied AI**](https://arxiv.org/abs/2602.07837) | RSS 2026 | 2026-02-08 | ![Star](https://img.shields.io/github/stars/RLinf/RLinf?style=social&label=Star) [GitHub](https://github.com/RLinf/RLinf) | |
| [**A Systematic Study of Data Modalities and Strategies for Co-training Large Behavior Models for Robot Manipulation**](https://arxiv.org/abs/2602.01067) | RSS 2026 | 2026-02-01 | [Project](https://co-training-lbm.github.io/) | |
| [**RoboWorld: Fast and Reliable Neural Simulators for Generalist Robot Policy Evaluation**](https://arxiv.org/abs/2607.01060) | ICMLW 2026 | 2026-07-01 | - | |
| [**VLM4VLA: Revisiting Vision-Language-Models in Vision-Language-Action Models**](https://arxiv.org/abs/2601.03309) | arXiv | 2026-01-06 | ![Star](https://img.shields.io/github/stars/CladernyJorn/VLM4VLA?style=social&label=Star) [GitHub](https://github.com/CladernyJorn/VLM4VLA) | |
| [**How Do VLAs Effectively Inherit from VLMs?**](https://arxiv.org/abs/2511.06619) | arXiv | 2025-11-10 | - | |
| [**Real-to-Sim Robot Policy Evaluation with Gaussian Splatting Simulation of Soft-Body Interactions**](https://arxiv.org/abs/2511.04665) | ICRA 2026 | 2025-11-06 | ![Star](https://img.shields.io/github/stars/kywind/real2sim-eval?style=social&label=Star) [GitHub](https://github.com/kywind/real2sim-eval) | |
| [**Dexbotic: Open-Source Vision-Language-Action Toolbox**](https://arxiv.org/abs/2510.23511) | arXiv | 2025-10-27 | ![Star](https://img.shields.io/github/stars/Dexmal/dexbotic?style=social&label=Star) [GitHub](https://github.com/Dexmal/dexbotic) | |
| [**NEBULA: Do We Evaluate Vision-Language-Action Agents Correctly?**](https://arxiv.org/abs/2510.16263) | arXiv | 2025-10-17 | ![Star](https://img.shields.io/github/stars/JerryPeng0201/NEBULA?style=social&label=Star) [GitHub](https://github.com/JerryPeng0201/NEBULA) | |
| [**Not All Features Are Created Equal: A Mechanistic Study of Vision-Language-Action Models**](https://arxiv.org/abs/2603.19233) | NeurIPS 2026 | 2026-03-19 | ![Star](https://img.shields.io/github/stars/CWRU-AISM/action-atlas?style=social&label=Star) [GitHub](https://github.com/CWRU-AISM/action-atlas) | Steerable Features |
| [**Evaluating Uncertainty and Quality of Visual Language Action-enabled Robots**](https://arxiv.org/abs/2507.17049) | arXiv | 2025-07-22 | - | |
| [**Score the Steps, Not Just the Goal: VLM-Based Subgoal Evaluation for Robotic Manipulation**](https://arxiv.org/abs/2509.19524) | CoRLW 2025 | 2025-09-23 | - | |
| [**Is Your Imitation Learning Policy Better than Mine? Policy Comparison with Near-Optimal Stopping**](https://arxiv.org/abs/2503.10966) | RSS 2025 | 2025-03-14 | - |  |
| [**A Taxonomy for Evaluating Generalist Robot Policies**](https://arxiv.org/abs/2503.01238) | RA-L 2026 | 2024-03-03 | [Project](https://stargen-taxonomy.github.io/) |  |
| [**Efficient Evaluation of Multi-Task Robot Policies With Active Experiment Selection**](https://arxiv.org/abs/2502.09829) | CoRL 2025 | 2025-02-14 | - |  |
| [**VLATest: Testing and Evaluating Vision-Language-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2409.12894) | PACMSE 2025 | 2024-09-19 | ![Star](https://img.shields.io/github/stars/ma-labo/VLATest?style=social&label=Star) [GitHub](https://github.com/ma-labo/VLATest) |  |
| [**Contrast Sets for Evaluating Language-Guided Robot Policies**](https://arxiv.org/abs/2406.13636) | CoRL 2024 | 2024-06-19 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>



---


### Tactile-based Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Robot Design_ |
| [**SwapBot: Tool-Centric Robot Manipulation via Interchangeable End-Effectors and Tactile Sensing**](https://arxiv.org/abs/2610.40646) | arXiv | 2026-10-29 | [Project](https://personalrobotics.cs.washington.edu/SwapBot/) |  |
| [**TacGooseBumps (TacGB): Retrofitting Normal-Only Tactile Sensors with Shear Encoding for Learning Contact-Rich Manipulation**](https://arxiv.org/abs/2609.34006) | arXiv | 2026-09-27 | [Project](https://jeffwli.github.io/tacgb/) |  |
| [**VTAP Gripper: Synergizing Fingertip Sensing and a Visuo-Tactile Active Palm for Dexterous In-Hand Manipulation**](https://arxiv.org/abs/2607.15448) | IROS 2026 | 2026-07-16 | [Project](https://yuhao-zhou.com/vtap/) |  |
| [**OSMO: Open-Source Tactile Glove for Human-to-Robot Skill Transfer**](https://arxiv.org/abs/2512.08920) | arXiv | 2025-12-09 | ![Star](https://img.shields.io/github/stars/jessicayin/osmo_tactile_glove?style=social&label=Star) [GitHub](https://github.com/jessicayin/osmo_tactile_glove) |  |
| [**SpikeATac: A Multimodal Tactile Finger with Taxelized Dynamic Sensing for Dexterous Manipulation**](https://arxiv.org/abs/2510.27048) | ICRA 2026 | 2025-10-30 | [Project](https://roamlab.github.io/spikeatac/) |  |
| [**DexSkin: High-Coverage Conformable Robotic Skin for Learning Contact-Rich Manipulation**](https://arxiv.org/abs/2509.18830) | CoRL 2025 | 2025-09-23 | [Project](https://dex-skin.github.io/) |  |
| [**UltraTac: Integrated Ultrasound-Augmented Visuotactile Sensor for Enhanced Robotic Perception**](https://arxiv.org/abs/2508.20982) | IROS 2025 | 2025-08-28 | - |  |
| [**Look-to-Touch: A Vision-Enhanced Proximity and Tactile Sensor for Distance and Geometry Perception in Robotic Manipulation**](https://arxiv.org/abs/2504.10280) | TMECH 2025 | 2025-04-14 | - |  |
| [**Touch in the Wild: Learning Fine-Grained Manipulation with a Portable Visuo-Tactile Gripper**](https://arxiv.org/abs/2507.15062) | NeurIPS 2025 | 2025-07-20 | ![Star](https://img.shields.io/github/stars/YolandaXinyueZhu/touch_in_the_wild?style=social&label=Star) [GitHub](https://github.com/YolandaXinyueZhu/touch_in_the_wild) |  |
| [**Digitizing Touch with an Artificial Multimodal Fingertip**](https://arxiv.org/abs/2411.02479) | arXiv | 2024-11-04 | ![Star](https://img.shields.io/github/stars/facebookresearch/digit360?style=social&label=Star) [GitHub](https://github.com/facebookresearch/digit360) | Tactile 
| _Pretrained Latent Learning_ |
| [**TaF-Foundation: Wrench-Grounded Cross-Sensor Tactile Representations**](https://arxiv.org/abs/2611.20718) | arXiv | 2026-11-16 | [Project](https://mrjiangjm.github.io/TaF-Foundation/) |
| [**HT-Bench: Benchmarking and Learning Dexterous Full-Hand Tactile Representations with Egocentric Vision**](https://arxiv.org/abs/2606.19161) | arXiv | 2026-06-17 | - |
| [**ContactWorld: What Matters in Vision-Tactile World Models for Contact-Rich Manipulation**](https://arxiv.org/abs/2606.13877) | arXiv | 2026-06-11 | ![Star](https://img.shields.io/github/stars/PokuangZhou/ContactWorld?style=social&label=Star) [GitHub](https://github.com/PokuangZhou/ContactWorld) |
| [**PTLD: Sim-to-real Privileged Tactile Latent Distillation for Dexterous Manipulation**](https://arxiv.org/abs/2603.04531) | arXiv | 2026-03-04 | [Project](https://akashsharma02.github.io/ptld-website/) |
| [**TactAlign: Human-to-Robot Policy Transfer via Tactile Alignment**](https://arxiv.org/abs/2602.13579) | arXiv | 2026-02-14 | [Project](https://yswi.github.io/tactalign/) |
| [**UniForce: A Unified Latent Force Model for Robot Manipulation with Diverse Tactile Sensors**](https://arxiv.org/abs/2602.01153) | arXiv | 2026-02-01 | - |
| [**UniTacHand: Unified Spatio-Tactile Representation for Human to Robotic Hand Skill Transfer**](https://arxiv.org/abs/2512.21233) | arXiv | 2025-12-24 | [Project](https://beingbeyond.github.io/UniTacHand/) |
| [**Simultaneous Tactile-Visual Perception for Learning Multimodal Robot Manipulation**](https://arxiv.org/abs/2512.09851) | arXiv | 2025-12-10 | ![Star](https://img.shields.io/github/stars/YuyangLee/TacThru?style=social&label=Star) [GitHub](https://github.com/YuyangLee/TacThru) |
| [**CLTP: Contrastive Language-Tactile Pre-training for 3D Contact Geometry Understanding**](https://arxiv.org/abs/2505.08194) | BIRob 2026 | 2025-05-13 | [Project](https://sites.google.com/view/cltp/) |
| [**exUMI: Extensible Robot Teaching System with Action-aware Task-agnostic Tactile Representation**](https://arxiv.org/abs/2509.14688) | CoRL 2025 | 2025-09-18 | [Project](https://silicx.github.io/exUMI/) |
| [**SimShear: Sim-to-Real Shear-based Tactile Servoing**](https://arxiv.org/abs/2508.20561) | CoRL 2025 | 2025-08-28 | [Project](https://yijionglin.github.io/simshear/) |
| [**Sparsh: Self-supervised Touch Representations for Vision-based Tactile Sensing**](https://arxiv.org/abs/2410.24090) | CoRL 2024 | 2024-10-31 | ![Star](https://img.shields.io/github/stars/facebookresearch/sparsh?style=social&label=Star) [GitHub](https://github.com/facebookresearch/sparsh) |
| _TA_ |
| [**Feel the Force: Contact-Driven Learning from Humans**](https://arxiv.org/abs/2506.01944) | arXiv | 2025-06-02 | [Project](https://feel-the-force-ftf.github.io/) | TA + Force |
| [**Touch2Trace: Tactile-Driven Imitation Learning for Dexterous Cable Tracing**](https://arxiv.org/abs/2609.15921) | CoRL 2026 | 2026-09-14 | - |  |
| [**SlipSense: Multimodal Tactile Learning for Low-Latency and Generalized Slip Detection**](https://arxiv.org/abs/2609.15910) | CoRL 2026 | 2026-09-14 | - |  |
| [**Seq2Seq Imitation Learning for Tactile Feedback-based Manipulation**](https://arxiv.org/abs/2303.02646) | ICRA 2023 | 2023-03-05 | - | |
| _TVA_ |
| [**ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation**](https://arxiv.org/abs/2612.12760) | arXiv | 2026-12-08 | [Project](https://he-relier.github.io/ViTacDex/) |  |
| [**FeelWorld: Visuo-Tactile World Model for Hierarchical Contact Prediction and Planning**](https://arxiv.org/abs/2607.24267) | arXiv | 2026-07-27 | - |  |
| [**Representation-Aligned Tactile Grounding for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2607.14609) | arXiv | 2026-07-16 | - |  |
| [**Imagining the Sense of Touch: Touch-Informed Manipulation via Imagined Tactile Representations**](https://arxiv.org/abs/2607.01684) | arXiv | 2026-07-02 | ![Star](https://img.shields.io/github/stars/AdeeshDesai/TacImag?style=social&label=Star) [GitHub](https://github.com/AdeeshDesai/TacImag) |  |
| [**TacForeSight: Force-Guided Tactile World Model for Contact-Rich Manipulation**](https://arxiv.org/abs/2606.11184) | arXiv | 2026-06-09 | [Project](https://tacforesight.github.io/ProjectPage/) |  |
| [**Multi-Resolution Tactile Imitation Learning for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2606.06281) | arXiv | 2026-06-04 | [Project](https://mitas-touch.github.io/) |  |
| [**Tube Diffusion Policy: Reactive Visual-Tactile Policy Learning for Contact-rich Manipulation**](https://arxiv.org/abs/2604.23609) | arXiv | 2026-04-26 | - |  |
| [**FingerEye: Continuous and Unified Vision-Tactile Sensing for Dexterous Manipulation**](https://arxiv.org/abs/2604.20689) | CoRL 2026 | 2026-04-22 | ![Star](https://img.shields.io/github/stars/ariszxxu/FingerEye?style=social&label=Star) [GitHub](https://github.com/ariszxxu/FingerEye) |  |
| [**Master Micro Residual Correction with Adaptive Tactile Fusion and Force-Mixed Control for Contact-Rich Manipulation**](https://arxiv.org/abs/2603.15152) | arXiv | 2026-03-16 | - |  |
| [**ReTac-ACT: A State-Gated Vision-Tactile Fusion Transformer for Precision Assembly**](https://arxiv.org/abs/2603.09565) | arXiv | 2026-03-10 | - |  |
| [**Contact-Grounded Policy: Dexterous Visuotactile Policy with Generative Contact Grounding**](https://arxiv.org/abs/2603.05687) | arXiv | 2026-03-05 | [Project](https://contact-grounded-policy.github.io/) |  |
| [**NeuralTouch: Neural Descriptors for Precise Sim-to-Real Tactile Robot Control**](https://arxiv.org/abs/2510.20390) | TMECH 2026 | 2025-10-23 | - |  |
| [**ViTacGen: Robotic Pushing with Vision-to-Touch Generation**](https://arxiv.org/abs/2510.14117) | RA-L 2025 | 2025-10-15 | [Project](https://robot-perception-lab.github.io/vitacgen-website/) |  |
| [**Tactile-Conditioned Diffusion Policy for Force-Aware Robotic Manipulation**](https://arxiv.org/abs/2510.13324) | arXiv | 2025-10-15 | [Project](https://tactile-farm.github.io/) |  |
| [**TranTac: Leveraging Transient Tactile Signals for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2509.16550) | arXiv | 2025-09-20 | - |  |
| [**Symmetry-Aware Fusion of Vision and Tactile Sensing via Bilateral Force Priors for Robotic Manipulation**](https://arxiv.org/abs/2602.13689) | ICRA 2026 | 2025-02-14 | - |  |
| [**ViTaS: Visual Tactile Soft Fusion Contrastive Learning for Visuomotor Learning**](https://arxiv.org/abs/2602.11643) | ICRA 2026 | 2026-02-12 | ![Star](https://img.shields.io/github/stars/SkyRainWind/ViTaS?style=social&label=Star) [GitHub](https://github.com/SkyRainWind/ViTaS) |  |
| [**ViTacFormer: Learning Cross-Modal Representation for Visuo-Tactile Dexterous Manipulation**](https://arxiv.org/abs/2506.15953) | arXiv | 2025-06-19 | - | Touch Prediction |
| [**GelFusion: Enhancing Robotic Manipulation under Visual Constraints via Visuotactile Fusion**](https://arxiv.org/abs/2505.07455) | arXiv | 2025-05-12 | [Project](https://gelfusion.github.io/) |
| [**VT-Refine: Learning Bimanual Assembly with Visuo-Tactile Feedback via Simulation Fine-Tuning**](https://arxiv.org/abs/2510.14930) | CoRL 2025 | 2025-10-16 | ![Star](https://img.shields.io/github/stars/NVlabs/vt-refine?style=social&label=Star) [GitHub](https://github.com/NVlabs/vt-refine) |  |
| [**Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation**](https://arxiv.org/abs/2503.02881) | RSS 2025 | 2025-03-04 | ![Star](https://img.shields.io/github/stars/xiaoxiaoxh/reactive_diffusion_policy?style=social&label=Star) [GitHub](https://github.com/xiaoxiaoxh/reactive_diffusion_policy) | |
| [**On the Importance of Tactile Sensing for Imitation Learning: A Case Study on Robotic Match Lighting**](https://arxiv.org/abs/2504.13618) | ICRAW 2025 | 2025-04-18 | [Project](https://sites.google.com/view/tactile-il) |
| [**VITaL Pretraining: Visuo-Tactile Pretraining for Tactile and Non-Tactile Manipulation Policies**](https://arxiv.org/abs/2403.11898) | ICRA 2025 | 2024-03-18 | ![Star](https://img.shields.io/github/stars/Abraham190137/TactileACT?style=social&label=Star) [GitHub](https://github.com/Abraham190137/TactileACT) |  |
| [**VTTB: A Visuo-Tactile Learning Approach for Robot-Assisted Bed Bathing**](https://ieeexplore.ieee.org/document/10517379) | RL-A 2024 | 2024-05-01 | [Project](https://sites.google.com/view/vttbathing) |  |
| [**RoboPack: Learning Tactile-Informed Dynamics Models for Dense Packing**](https://arxiv.org/abs/2407.01418) | RSS 2024 | 2024-07-01 | [Project](https://robo-pack.github.io/) | MPC |
| [**Multimodal and Force-Matched Imitation Learning with a See-Through Visuotactile Sensor**](https://arxiv.org/abs/2311.01248) | T-RO 2025 | 2023-11-02 | ![Star](https://img.shields.io/github/stars/SAIC-MONTREAL/tactile-il?style=social&label=Star) [GitHub](https://github.com/SAIC-MONTREAL/tactile-il) |  |
| [RotateIt: **General In-Hand Object Rotation with Vision and Touch**](https://arxiv.org/abs/2309.09979) | CoRL 2023 | 2023-09-18 | [Project](https://haozhi.io/rotateit/) |
| [T-DEX: **Dexterity from Touch: Self-Supervised Pre-Training of Tactile Representations with Robotic Play**](https://arxiv.org/abs/2303.12076) | CoRL 2023 | 2023-03-21 | ![Star](https://img.shields.io/github/stars/irmakguzey/tactile-dexterity?style=social&label=Star) [GitHub](https://github.com/irmakguzey/tactile-dexterity) |
| _TLA_ |
| [**FG-CLTP: Fine-Grained Contrastive Language Tactile Pretraining for Robotic Manipulation**](https://arxiv.org/abs/2603.10871) | arXiv | 2026-03-11 | - |
| [**TLA: Tactile-Language-Action Model for Contact-Rich Manipulation**](https://arxiv.org/abs/2503.08548) | arXiv | 2025-03-11 | [Project](https://sites.google.com/view/tactile-language-action/) |
| [**Octopi: Object Property Reasoning with Large Tactile-Language Models**](https://arxiv.org/abs/2405.02794) | RSS 2024 | 2024-05-05 | ![Star](https://img.shields.io/github/stars/clear-nus/octopi?style=social&label=Star) [GitHub](https://github.com/clear-nus/octopi) |
| _TAA_ |
| [**MimicTouch: Leveraging Multi-modal Human Tactile Demonstrations for Contact-rich Manipulation**](https://arxiv.org/abs/2310.16917) | CoRL 2024 | 2023-10-25 | [Project](https://sites.google.com/view/MimicTouch) |
| _TLAA_ |
| [**Beyond Sight: Finetuning Generalist Robot Policies with Heterogeneous Sensors via Language Grounding**](https://arxiv.org/abs/2501.04693) | ICRA 2025 | 2025-01-08 | ![Star](https://img.shields.io/github/stars/fuse-model/FuSe?style=social&label=Star) [GitHub](https://github.com/fuse-model/FuSe) |
| _TVLA_ |
| [**TacInno: Teaching Vision-Language-Action Models the Contact Dynamics Beyond Vision and Action**](https://arxiv.org/abs/2611.26405) | arXiv | 2026-11-19 | ![Star](https://img.shields.io/github/stars/LisavilaLee/TacInno?style=social&label=Star) [GitHub](https://github.com/LisavilaLee/TacInno) | |
| [**Spark-0: Scaling Spatially Aligned Tactile Pretraining for Robot Dexterous Manipulation**](https://arxiv.org/abs/2610.22342) | arXiv | 2026-10-15 | ![Star](https://img.shields.io/github/stars/XsparkAI/Spark-0?style=social&label=Star) [GitHub](https://github.com/XsparkAI/Spark-0) | |
| [**SimpleTouch: Can Vision-Language-Action Models Master Contact-Rich Manipulation Without Tactile Policy Pretraining?**](https://arxiv.org/abs/2610.02784) | arXiv | 2026-10-02 | ![Star](https://img.shields.io/github/stars/ccyydd/SimpleTouch?style=social&label=Star) [GitHub](https://github.com/ccyydd/SimpleTouch) | |
| [**ForeTac-VLA: A Forecasting-Based Tactile-Vision-Language-Action Model for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2609.20980) | arXiv | 2026-09-17 | [Project](https://foretac-vla.github.io/) | |
| [**STAR: Sparse Tactile Representation Learning in Vision-Tactile-Language-Action Models for Dexterous Manipulation**](https://arxiv.org/abs/2609.12549) | arXiv | 2026-09-15 | [Project](https://stardex-web.github.io/Star/) | |
| [**TacForcing: Streaming Action Generation with Execution-Time Tactile Feedback**](https://arxiv.org/abs/2608.25798) | arXiv | 2026-08-26 | [Project](https://88runaway.github.io/tacforcing/) | |
| [**ReTouch: Empowering Contact-Rich Dexterous Manipulation with Online-Refined Tactile Prediction**](https://arxiv.org/abs/2608.01824) | arXiv | 2026-08-03 | - | |
| [**Human-Centric Transferable Tactile Pre-Training for Dexterous Robotic Manipulation**](https://arxiv.org/abs/2607.01067) | arXiv | 2026-07-01 | [Project](https://beingbeyond.github.io/TTP/) | |
| [**UniTacVLA: Unified Tactile Understanding and Prediction in Vision Language Action Models**](https://arxiv.org/abs/2606.31723) | arXiv | 2026-06-30 | [Project](https://zhangxd-666.github.io/UniTacVLA/) | |
| [**TAP-VLA: Tactile Annotation Prompting for Vision Language Action Models**](https://arxiv.org/abs/2606.29089) | arXiv | 2026-06-27 | [Project](https://tap-vla.github.io/) | |
| [**T-Rex: Tactile-Reactive Dexterous Manipulation**](https://arxiv.org/abs/2606.17055) | arXiv | 2026-06-15 | ![Star](https://img.shields.io/github/stars/ZhuoyangLiu2005/T-Rex?style=social&label=Star) [GitHub](https://github.com/ZhuoyangLiu2005/T-Rex) | |
| [**FTP-1: A Generalist Foundation Tactile Policy Across Tactile Sensors for Contact-Rich Manipulation**](https://arxiv.org/abs/2606.13102) | arXiv | 2026-06-11 | ![Star](https://img.shields.io/github/stars/michaelyuancb/ftp1-policy?style=social&label=Star) [GitHub](https://github.com/michaelyuancb/ftp1-policy) | |
| [**TacCoRL: Integrating Tactile Feedback into VLA via Simulation**](https://arxiv.org/abs/2606.11743) | arXiv | 2026-06-10 | [Project](https://tac-corl.github.io/) | |
| [**TORL-VLA: Tactile Guided Online Reinforcement Learning for Contact-Rich Manipulation**](https://arxiv.org/abs/2606.09337) | arXiv | 2026-06-08 | [Project](https://torl-vla.github.io/) | |
| [**DeCAL: Towards Physically-Grounded Dexterous Vision-Language-Action Models via Contact-Aware Latent Co-Imagination**](https://arxiv.org/abs/2609.09119) | CoRL 2026 | 2026-09-08 | ![Star](https://img.shields.io/github/stars/AureleoPKU/DeCAL?style=social&label=Star) [GitHub](https://github.com/AureleoPKU/DeCAL) | |
| [**Tabero: Learning Gentle Manipulation with Closed-Loop Force Feedback from Vision, Touch, and Language**](https://arxiv.org/abs/2605.27886) | ICML 2026 | 2026-05-27 | ![Star](https://img.shields.io/github/stars/NathanWu7/Tabero?style=social&label=Star) [GitHub](https://github.com/NathanWu7/Tabero) | |
| [**AT-VLA: Adaptive Tactile Injection for Enhanced Feedback Reaction in Vision-Language-Action Models**](https://arxiv.org/abs/2605.07308) | arXiv | 2026-05-08 | [Project](https://sites.google.com/view/at-vla) | |
| [**HapticVLA: Contact-Rich Manipulation via Vision-Language-Action Model without Inference-Time Tactile Sensing**](https://arxiv.org/abs/2603.15257) | arXiv | 2026-03-16 | [Project](https://advanced-robotic-manipulation.github.io/websites/websites/hapticvla/) | |
| [**Tactile Modality Fusion for Vision-Language-Action Models**](https://arxiv.org/abs/2603.14604) | ECCV 2026 | 2026-03-15 | - | |
| [**TacVLA: Contact-Aware Tactile Fusion for Robust Vision-Language-Action Manipulation**](https://arxiv.org/abs/2603.12665) | arXiv | 2026-03-13 | [Project](https://sites.google.com/view/tacvla) | |
| [**TacMamba: A Tactile History Compression Adapter Bridging Fast Reflexes and Slow VLA Reasoning**](https://arxiv.org/abs/2603.01700) | arXiv | 2026-03-02 | - | |
| [**TaF-VLA: Tactile-Force Alignment in Vision-Language-Action Models for Force-aware Manipulation**](https://arxiv.org/abs/2601.20321) | arXiv | 2026-01-28 | [Project](https://peilin-666.github.io/projects/TaF_VLA/) | |
| [**Learning to Feel the Future: DreamTacVLA for Contact-Rich Manipulation**](https://arxiv.org/abs/2512.23864) | arXiv | 2025-12-29 | - | |
| [**OmniVTLA: Vision-Tactile-Language-Action Model with Semantic-Aligned Tactile Sensing**](https://arxiv.org/abs/2508.08706) | RA-L 2026 | 2025-08-23 | - | |
| [**VLA-Touch: Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback**](https://arxiv.org/abs/2507.17294) | RA-L 2026 | 2025-07-23 | ![Star](https://img.shields.io/github/stars/jxbi1010/VLA-Touch?style=social&label=Star) [GitHub](https://github.com/jxbi1010/VLA-Touch) | |
| [**Tactile-VLA: Unlocking Vision-Language-Action Model's Physical Knowledge for Tactile Generalization**](https://arxiv.org/abs/2507.09160) | arXiv | 2025-07-12 | - | |
| [**Robotic Perception with a Large Tactile-Vision-Language Model for Physical Property Inference**](https://arxiv.org/abs/2506.19303) | CLAWAR 2025 | 2025-06-24 | - |
| [**VTLA: Vision-Tactile-Language-Action Model with Preference Learning for Insertion Manipulation**](https://arxiv.org/abs/2505.09577) | arXiv | 2025-05-14 | [Project](https://sites.google.com/view/vtla) | |
| _World Model_ |
| [**Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation**](https://arxiv.org/abs/2612.13532) | arXiv | 2026-12-08 | ![Star](https://img.shields.io/github/stars/bl9cksheep/touch-in-the-loop-code?style=social&label=Star) [GitHub](https://github.com/bl9cksheep/touch-in-the-loop-code) | |
| [**Contact-WAM: Unifying Geometry and Touch in World Action Models**](https://arxiv.org/abs/2612.01086) | arXiv | 2026-12-01 | [Project](https://roboforce-ai.github.io/contact-wam/) | |
| [**BAT-WAM: Bridging Action and Touch in World-Action Models for Dexterous Hands**](https://arxiv.org/abs/2611.10967) | arXiv | 2026-11-07 | - | |
| [**Physical Canvas: A Vision Tactile World Model For Robot Policy Evaluation And Learning**](https://arxiv.org/abs/2610.28613) | arXiv | 2026-10-20 | [Project](https://zebinx.github.io/PhysCanvas_HomePage/) | |
| [**Interaction Latents as Actions for Contact-Rich Manipulation**](https://arxiv.org/abs/2610.18855) | arXiv | 2026-10-13 | [Project](https://mrsecant.github.io/ILA/proj_page/) | |
| [**TacDyn-WAM: Learning Implicit Tactile Dynamics in a Heterogeneous Visuo-Tactile World Action Model**](https://arxiv.org/abs/2610.00638) | arXiv | 2026-09-30 | [Project](https://enyi-bean.github.io/TacDyn-WAM-Page/) | |
| [**DexTacWAM: A Visuo-Tactile World-Action Model for Dexterous Manipulation**](https://arxiv.org/abs/2609.24976) | arXiv | 2026-09-21 | ![Star](https://img.shields.io/github/stars/dextacwam/DexTacWAM?style=social&label=Star) [GitHub](https://github.com/dextacwam/DexTacWAM) | |
| [**HiTac-WAM: A Hierarchical Tactile World Action Model for Contact-Rich Robot Manipulation**](https://arxiv.org/abs/2608.19574) | arXiv | 2026-08-20 | - | |
| [**TacWAM: Anchor-Guided World Action Model with Mechanics-Aware Tactile Prediction**](https://arxiv.org/abs/2607.28391) | arXiv | 2026-07-30 | - | |
| [**N<sub>0</sub>-TWAM: Scaling Tactile-Native World-Action Model for Contact-Rich Manipulation**](https://arxiv.org/abs/2607.23783) | arXiv | 2026-07-26 | ![Star](https://img.shields.io/github/stars/neoteai/N0-TWAM?style=social&label=Star) [GitHub](https://github.com/neoteai/N0-TWAM) | |
| [**ViTacWorld: Scaling Visuo-Tactile World Models for Contact-Rich Robot Manipulation**](https://arxiv.org/abs/2607.22530) | arXiv | 2026-07-24 | [Project](https://vitacworld.github.io/) | |
| [**τ: Learning Touch-Augmented Vision-Language-Action Models from Future Visual Supervision**](https://arxiv.org/abs/2607.24485) | arXiv | 2026-07-27 | [Project](https://cocacola-lab.github.io/tau-Page/) | |
| [**TouchWorld: A Predictive and Reactive Tactile Foundation Model for Dexterous Manipulation**](https://arxiv.org/abs/2607.07287) | arXiv | 2026-07-08 | [Project](https://phanes-lab.github.io/TouchWorld-website/) | |
| [**Dream-Tac: A Unified Tactile World Action Model for Contact-Rich Robot Manipulation**](https://arxiv.org/abs/2606.08737) | arXiv | 2026-06-07 | ![Star](https://img.shields.io/github/stars/LYFCLOUDFAN/Dream-Tac?style=social&label=Star) [GitHub](https://github.com/LYFCLOUDFAN/Dream-Tac) | |
| [**MDF++: Visuo-Tactile World Action Model with End-to-end Representation Learning**](https://arxiv.org/abs/2611.09293) | CoRL 2026 | 2026-11-06 | [Project](https://jointmdf.github.io/) | |
| [**VTAM: Video-Tactile-Action Models for Complex Physical Interaction Beyond VLAs**](https://arxiv.org/abs/2603.23481) | arXiv | 2026-03-24 | [Project](https://plan-lab.github.io/projects/vtam/) | |
| [**OmniVTA: Visuo-Tactile World Modeling for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2603.19201) | arXiv | 2026-03-19 | ![Star](https://img.shields.io/github/stars/MrSecant/OmniVTA?style=social&label=Star) [GitHub](https://github.com/MrSecant/OmniVTA) | |
| _Multimodal_ |
| [**Tactile Beyond Pixels: Multisensory Touch Representations for Robot Manipulation**](https://arxiv.org/abs/2506.14754) | CoRL 2025 | 2025-06-17 | - |
| _Hierarchical Policy_ |
| [**Touch Begins Where Vision Ends: Generalizable Policies for Contact-rich Manipulation**](https://arxiv.org/abs/2506.13762) | RSSW 2026 | 2025-06-16 | ![Star](https://img.shields.io/github/stars/anonvital/anonvital?style=social&label=Star) [GitHub](https://github.com/anonvital/anonvital) |
| _Generalization_ |
| [**Cross-Sensor Touch Generation**](https://arxiv.org/abs/2510.09817) | CoRL 2025 | 2025-10-10 | [Project](https://samantabelen.github.io/cross_sensor_touch_generation/) |


<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


### Audio-based Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Audio_ |
| [**Dreaming the Sound of Contact: Leveraging Video and Audio Generation for Zero-Shot Force-Aware Manipulation and Data Generation**](https://arxiv.org/abs/2609.19137) | arXiv | 2026-09-16 | [Project](https://dreamingcontactsound.github.io/) |  |
| [**Towards the Vision-Sound-Language-Action Paradigm: The HEAR Framework for Sound-Centric Manipulation**](https://arxiv.org/abs/2603.16086) | IJRR 2026 | 2026-03-17 | ![Star](https://img.shields.io/github/stars/IRMVLab/HEAR?style=social&label=Star) [GitHub](https://github.com/IRMVLab/HEAR) |  |
| [**Hierarchical Audio-Visual-Proprioceptive Fusion for Precise Robotic Manipulation**](https://arxiv.org/abs/2602.13640) | arXiv | 2026-02-14 | - |  |
| [**Learning Robot Manipulation from Audio World Models**](https://arxiv.org/abs/2512.08405) | arXiv | 2025-12-09 | - |  |
| [**CAVER: Curious Audiovisual Exploring Robot**](https://arxiv.org/abs/2511.07619) | arXiv | 2025-11-10 | [Project](https://caver-bot.github.io/) |  |
| [**Audio-VLA: Adding Contact Audio Perception to Vision-Language-Action Model for Robotic Manipulation**](https://arxiv.org/abs/2511.09958) | arXiv | 2025-11-13 | - |  |
| [**VITA-E: Natural Embodied Interaction with Concurrent Seeing, Hearing, Speaking, and Acting**](https://arxiv.org/abs/2510.21817) | arXiv | 2025-10-21 | ![Star](https://img.shields.io/github/stars/Tencent/VITA?style=social&label=Star) [GitHub](https://github.com/Tencent/VITA/tree/VITA-E) |  |
| [**End-to-end Listen, Look, Speak and Act**](https://arxiv.org/abs/2510.16756) | ICLR 2026 | 2025-10-19 | ![Star](https://img.shields.io/github/stars/bytedance/SALMONN?style=social&label=Star) [GitHub](https://github.com/bytedance/SALMONN) |  |
| [**Graph-Fused Vision-Language-Action for Policy Reasoning in Multi-Arm Robotic Manipulation**](https://arxiv.org/abs/2509.07957) | IROSW 2025 | 2025-09-09 | - |  |
| [**VLAS: Vision-Language-Action Model with Speech Instructions for Customized Robot Manipulation**](https://arxiv.org/abs/2502.13508) | ICLR 2025 | 2025-01-25 | ![Star](https://img.shields.io/github/stars/whichwhichgone/VLAS?style=social&label=Star) [GitHub](https://github.com/whichwhichgone/VLAS) |  |
| [MS-Bot: **Play to the Score: Stage-Guided Dynamic Multi-Sensory Fusion for Robotic Manipulation**](https://arxiv.org/abs/2408.01366) | CoRL 2024 | 2024-08-02 | ![Star](https://img.shields.io/github/stars/GeWu-Lab/MS-Bot?style=social&label=Star) [GitHub](https://github.com/GeWu-Lab/MS-Bot) | IL, RepL, Multimodal, Poliy Head |
| [**ManiWAV: Learning Robot Manipulation from In-the-Wild Audio-Visual Data**](https://arxiv.org/abs/2406.19464) | CoRL 2024 | 2024-06-27 | ![Star](https://img.shields.io/github/stars/real-stanford/maniwav?style=social&label=Star) [GitHub](https://github.com/real-stanford/maniwav) |  |
| [**MUTEX: Learning Unified Policies from Multimodal Task Specifications**](https://arxiv.org/abs/2309.14320) | CoRL 2023 | 2023-09-25 | ![Star](https://img.shields.io/github/stars/UT-Austin-RPL/mutex?style=social&label=Star) [GitHub](https://github.com/UT-Austin-RPL/mutex) | IL, RepL, Multimodal, E-D, Masked Construction, TP |
| [**See, Hear, and Feel: Smart Sensory Fusion for Robotic Manipulation**](https://arxiv.org/abs/2212.03858) | CoRL 2022 | 2022-12-07 | ![Star](https://img.shields.io/github/stars/JunzheJosephZhu/see_hear_feel?style=social&label=Star) [GitHub](https://github.com/JunzheJosephZhu/see_hear_feel) | V+T+A |
| [**Play it by Ear: Learning Skills amidst Occlusion through Audio-Visual Imitation Learning**](https://arxiv.org/abs/2205.14850) | RSS 2022 | 2022-05-30 | ![Star](https://img.shields.io/github/stars/MaxDu17/PlayItByEar_Code?style=social&label=Star) [GitHub](https://github.com/MaxDu17/PlayItByEar_Code) |  |
| _Ultrasound_ |
| [**Action-Conditioned World Model for Goal Plane Probe Guidance in Robotic Ultrasound**](https://arxiv.org/abs/2607.21918) | arXiv | 2026-07-24 | - |  |
| [**US-VLA: An Ultrasound Vision-Language-Action Model for Embodied Abdominal**](https://arxiv.org/abs/2608.16074) | MM 2026 | 2026-08-17 | ![Star](https://img.shields.io/github/stars/VMVLab/US-VLA?style=social&label=Star) [GitHub](https://github.com/VMVLab/US-VLA) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

<!-- ******* 1.3.10 - Force ******* -->
### Force-based Action Models
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [**CW-WAM: A Structured Contact-Wrench World Action Model for Force-Sensitive Manipulation**](https://arxiv.org/abs/2610.30117) | arXiv | 2026-10-21 | [Project](https://cw-wam-project.github.io/) | |
| [**Robot Learning with Visual Predicted Force**](https://arxiv.org/abs/2610.04741) | arXiv | 2026-10-03 | ![Star](https://img.shields.io/github/stars/visual-force/visual-force?style=social&label=Star) [GitHub](https://github.com/visual-force/visual-force) | |
| [**Opt2VLA: Force-Aware Vision-Language-Action for Contact-Rich Humanoid Whole-Body Manipulation**](https://arxiv.org/abs/2609.23968) | arXiv | 2026-09-21 | [Project](https://opt2vla.github.io/) | |
| [**CR-VLA-Force: Learning Control-aware Compliance VLA Model for Robust Contact-rich Robotic Manipulation**](https://arxiv.org/abs/2609.05832) | RA-L 2026 | 2026-09-05 | - | |
| [**UniReflex: Plug-and-Play Force Control for Pretrained Generative Policies via Fast-Slow Reflex**](https://arxiv.org/abs/2608.17432) | arXiv | 2026-08-18 | [Project](https://unireflex.github.io/) | |
| [**ForceU-VLA: A Force-Aware Vision-Language-Action Model for Embodied Ultrasound Scanning**](https://arxiv.org/abs/2608.15009) | arXiv | 2026-08-15 | ![Star](https://img.shields.io/github/stars/VMVLab/ForceU-VLA?style=social&label=Star) [GitHub](https://github.com/VMVLab/ForceU-VLA) | |
| [**Asynchronous Multimodal Diffusion Policy Composition via Latency-Aware Guidance Fusion**](https://arxiv.org/abs/2607.17257) | arXiv | 2026-07-19 | [Project](https://lag-fusion.github.io/) | |
| [**Demystifying When and Why VLAs Fail in Contact-Rich Tasks and How to Fix Them**](https://arxiv.org/abs/2608.01402) | arXiv | 2026-08-02 | ![Star](https://img.shields.io/github/stars/stanford-iprl-lab/fact?style=social&label=Star) [GitHub](https://github.com/stanford-iprl-lab/fact) | |
| [**FM-VLA: Force-based Memory for Vision-Language-Action Models in Contact-Rich Manipulation**](https://arxiv.org/abs/2607.18231) | arXiv | 2026-07-20 | ![Star](https://img.shields.io/github/stars/qft-333/FM-VLA?style=social&label=Star) [GitHub](https://github.com/qft-333/FM-VLA) | |
| [**Multisensory Continual Learning: Adapting Pretrained Visuomotor Policies to Force**](https://arxiv.org/abs/2606.30988) | arXiv | 2026-06-29 | [Project](https://jadenvc.github.io/multisensory-continual-learning/) | |
| [**FACTR 2: Learning External Force Sensing for Commodity Robot Arms Improves Policy Learning**](https://arxiv.org/abs/2606.12406) | arXiv | 2026-06-10 | [Project](https://jasonjzliu.com/factr2/) | |
| [**IMPACT: Learning Internal-Model Predictive Control for Forceful Robotic Manipulation**](https://arxiv.org/abs/2606.10818) | arXiv | 2026-06-09 | [Project](https://gao-jiawei.com/IMPACT) | |
| [**ForceFlow: Learning to Feel and Act via Contact-Driven Flow Matching**](https://arxiv.org/abs/2605.11048) | arXiv | 2026-05-11 | ![Star](https://img.shields.io/github/stars/JokerESC/ForceFlow?style=social&label=Star) [GitHub](https://github.com/JokerESC/ForceFlow) | |
| [**RLDX-1 Technical Report**](https://arxiv.org/abs/2605.03269) | arXiv | 2026-05-05 | ![Star](https://img.shields.io/github/stars/RLWRLD/RLDX-1?style=social&label=Star) [GitHub](https://github.com/RLWRLD/RLDX-1) | |
| [**Modular Sensory Stream for Integrating Physical Feedback in Vision-Language-Action Models**](https://arxiv.org/abs/2604.23272) | CoRL 2026 | 2026-04-25 | [Project](https://jiminlx.github.io/MoSS/) | |
| [**ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation**](https://arxiv.org/abs/2603.15169) | CVPR 2026 | 2026-03-16 | [Project](https://sites.google.com/view/force-vla2/home) | |
| [**Force-Aware Residual DAgger via Trajectory Editing for Precision Insertion with Impedance Control**](https://arxiv.org/abs/2603.04038) | IROS 2026 | 2026-03-04 | - | |
| [**FAVLA: A Force-Adaptive Fast-Slow VLA model for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2602.23648) | arXiv | 2026-02-27 | - | |
| [**AdaWorldPolicy: World-Model-Driven Diffusion Policy with Online Adaptive Learning for Robotic Manipulation**](https://arxiv.org/abs/2602.20057) | arXiv | 2026-02-23 | [Project](https://adaworldpolicy.github.io/) | |
| [**CRAFT: Adapting VLA Models to Contact-rich Manipulation via Force-aware Curriculum Fine-tuning**](https://arxiv.org/abs/2602.12532) | arXiv | 2026-02-13 | - | |
| [**Learning Force-Regulated Manipulation with a Low-Cost Tactile-Force-Controlled Gripper**](https://arxiv.org/abs/2602.10013) | arXiv | 2026-02-10 | [Project](https://force-gripper.github.io/) | |
| [**NeuralActuator: Neural Actuation Modeling for Robot Dynamics and External Force Perception**](https://arxiv.org/abs/2607.11734) | RSS 2026 | 2026-07-13 | ![Star](https://img.shields.io/github/stars/Frank-ZY-Dou/Dynamics-Modeling?style=social&label=Star) [GitHub](https://github.com/Frank-ZY-Dou/Dynamics-Modeling/tree/main/NeuralActuator) | |
| [**FD-VLA: Force-Distilled Vision-Language-Action Model for Contact-Rich Manipulation**](https://arxiv.org/abs/2602.02142) | ICRA 2026 | 2026-02-02 | - | |
| [**CulinaryCut-VLAP: A Vision-Language-Action-Physics Framework for Food Cutting via a Force-Aware Material Point Method**](https://arxiv.org/abs/2601.06451) | arXiv | 2026-01-10 | - | |
| [**UNIC: Learning Unified Multimodal Extrinsic Contact Estimation**](https://arxiv.org/abs/2601.04356) | arXiv | 2026-01-07 | - | |
| [**FTACT: Force Torque aware Action Chunking Transformer for Pick-and-Reorient Bottle Task**](https://arxiv.org/abs/2509.23112) | arXiv | 2025-09-27 | - | |
| [**FILIC: Dual-Loop Force-Guided Imitation Learning with Impedance Torque Control for Contact-Rich Manipulation Tasks**](https://arxiv.org/abs/2509.17053) | arXiv | 2025-09-21 | ![Star](https://img.shields.io/github/stars/TATP-233/FILIC?style=social&label=Star) [GitHub](https://github.com/TATP-233/FILIC) | |
| [**TA-VLA: Elucidating the Design Space of Torque-aware Vision-Language-Action Models**](https://arxiv.org/abs/2509.07962) | CoRL 2025 | 2025-09-09 | [Project](https://zzongzheng0918.github.io/Torque-Aware-VLA.github.io/) | |
| [**ForceVLA: Enhancing VLA Models with a Force-aware MoE for Contact-rich Manipulation**](https://arxiv.org/abs/2505.22159) |	NeurIPS 2025 | 2025-05-28 | [Project](https://sites.google.com/view/forcevla2025) | |
| [**FoAR: Force-Aware Reactive Policy for Contact-Rich Robotic Manipulation**](https://arxiv.org/abs/2411.15753) | RA-L 2025 | 2024-11-24 | ![Star](https://img.shields.io/github/stars/Alan-Heoooh/FoAR?style=social&label=Star) [GitHub](https://github.com/Alan-Heoooh/FoAR) |
| [**Immersive Demonstrations are the Key to Imitation Learning**](https://arxiv.org/abs/2301.09157) | ICRA 2023 | 2023-01-22 | - |
| [**Robotic Imitation of Human Assembly Skills Using Hybrid Trajectory and Force Learning**](https://arxiv.org/abs/2103.05912) | ICRA 2021 | 2021-03-10 | - |
| [**Imitation Learning for Object Manipulation Based on Position/Force Information Using Bilateral Control**](https://arxiv.org/abs/1811.03759) | IROS 2018 | 2018-11-09 | - |
| [**Feeling the Force: Integrating Force and Pose for Fluent Discovery through Imitation Learning to Open Medicine Bottles**](https://ieeexplore.ieee.org/document/8206196) | IROS 2017 | 2017-12-14 | - |
| [**Imitation Learning of Positional and Force Skills Demonstrated via Kinesthetic Teaching and Haptic Input**](https://arxiv.org/abs/1811.03759) | IROS 2018 | 2012-04-02 | - |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

<!-- ******* 1.3.10 - Other Modalities ******* -->
### Other Modalities
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Proprioception_ |
| [**MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation**](https://arxiv.org/abs/2612.03290) | arXiv | 2026-12-02 | - |  |
| [**PRISM: Polynomial Representations for Interaction-Structured Motor Control**](https://arxiv.org/abs/2607.23473) | arXiv | 2026-07-26 | ![Star](https://img.shields.io/github/stars/lsh3163/prism?style=social&label=Star) [GitHub](https://github.com/lsh3163/prism) |  |
| _Infrared/Thermal_ |
| [**Thermo-VLA: A Thermal-Aware Vision-Language-Action Model with Gated Residual Modulation for Robotic Manipulation**](https://arxiv.org/abs/2611.11981) | arXiv | 2026-11-09 | [Project](https://j-x-chen.github.io/Thermo-VLA-web/) |  |
| [**MuseVLA: An Adaptive Multimodal Sensing Vision-Language-Action Model for Robotic Manipulation**](https://arxiv.org/abs/2606.17598) | arXiv | 2026-06-16 | - |  |
| [**ThermoAct:Thermal-Aware Vision-Language-Action Models for Robotic Perception and Decision-Making**](https://arxiv.org/abs/2603.25044) | RA-L 2026 | 2026-03-26 | - |  |
| [**Safe-Night VLA: Seeing the Unseen via Thermal-Perceptive Vision-Language-Action Models for Safety-Critical Manipulation**](https://arxiv.org/abs/2603.05754) | IROS 2026 | 2026-03-05 | - |  |
| [**Selective Perception for Robot: Task-Aware Attention in Multimodal VLA**](https://arxiv.org/abs/2602.15543) | arXiv | 2026-02-17 | - |  |
| [**OmniVLA: Physically-Grounded Multimodal VLA with Unified Multi-Sensor Perception for Robotic Manipulation**](https://arxiv.org/abs/2511.01210) | ICRA 2026 | 2025-11-03 | - |  |
| _Event_ |
| [**DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models**](https://arxiv.org/abs/2612.01440) | arXiv | 2026-12-01 | - | |
| [**Event-VLA: Action-Conditioned Event Fusion for Robust Vision-Language-Action Model**](https://arxiv.org/abs/2606.29384) | arXiv | 2026-06-28 | - | |
| [**E-VLA: Event-Augmented Vision-Language-Action Model for Dark and Blurred Scenes**](https://arxiv.org/abs/2604.04834) | ECCV 2026 | 2026-04-06 | ![Star](https://img.shields.io/github/stars/JJayzee/E-VLA?style=social&label=Star) [GitHub](https://github.com/JJayzee/E-VLA) | |
| _Joint_ |
| [**Redundancy-aware Action Spaces for Robot Learning**](https://arxiv.org/abs/2406.04144) | RA-L 2024 | 2024-06-06 | ![Star](https://img.shields.io/github/stars/mazpie/redundancy-action-spaces?style=social&label=Star) [GitHub](https://github.com/mazpie/redundancy-action-spaces) | |
| _EEG / sEMG_ |
| [**NI-ACT: A Neural Intent Interface for Brain-Embodied Manipulation**](https://arxiv.org/abs/2611.19332) | arXiv | 2026-11-14 | - |  |
| [**ForceBand: Learning Forceful Manipulation with sEMG**](https://arxiv.org/abs/2606.26093) | arXiv | 2026-06-24 | ![Star](https://img.shields.io/github/stars/Bottle101/ForceBand?style=social&label=Star) [GitHub](https://github.com/Bottle101/ForceBand) |  |
| [**Robotic Grasping and Placement Controlled by EEG-Based Hybrid Visual and Motor Imagery**](https://arxiv.org/abs/2603.03181) | ICRA 2026 | 2026-03-03 | - |  |
| [**Improving Continuous Grasp Force Decoding from EEG with Time-Frequency Regressors and Premotor-Parietal Network Integration**](https://arxiv.org/abs/2508.07677) | TSMC 2025 | 2025-08-11 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


## Latent Learning

### Pretrained Latent Learning
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**Exploring Visual Representations for World-Action Models**](https://arxiv.org/abs/2612.12528) | arXiv | 2026-12-08 | ![Star](https://img.shields.io/github/stars/robbyant-research/VR4WAM?style=social&label=Star) [GitHub](https://github.com/robbyant-research/VR4WAM) | |
| [**StereoViT: Stereo Vision Transformer for Robust Robot Manipulation**](https://arxiv.org/abs/2612.07985) | arXiv | 2026-12-04 | ![Star](https://img.shields.io/github/stars/cvg/stereovit?style=social&label=Star) [GitHub](https://github.com/cvg/stereovit) | |
| [**HIVE-Bench: Evaluating Patch-Level Visual Representations for Egocentric Robot Manipulation**](https://arxiv.org/abs/2611.30813) | arXiv | 2026-11-08 | ![Star](https://img.shields.io/github/stars/KolaKivy/HIVE-Bench?style=social&label=Star) [GitHub](https://github.com/KolaKivy/HIVE-Bench) | |
| [**DynaSlots: Slot-Centric 3D Dynamics Pretraining for Robot Manipulation**](https://arxiv.org/abs/2610.32330) | arXiv | 2026-10-23 | ![Star](https://img.shields.io/github/stars/zhucezhanghao12345-source/DynaSlots-Anonymous?style=social&label=Star) [GitHub](https://github.com/zhucezhanghao12345-source/DynaSlots-Anonymous) | |
| [**RoboJEPA: Scaling Robotic Latent World Models**](https://arxiv.org/abs/2610.10515) | arXiv | 2026-10-07 | ![Star](https://img.shields.io/github/stars/facebookresearch/robo_jepa?style=social&label=Star) [GitHub](https://github.com/facebookresearch/robo_jepa) | |
| [**DUET-DINO: Simultaneous Cross-View World Modeling for Latent Planning in Robot Manipulation**](https://arxiv.org/abs/2609.10506) | arXiv | 2026-09-09 | ![Star](https://img.shields.io/github/stars/nisarganc/DUET-DINO?style=social&label=Star) [GitHub](https://github.com/nisarganc/DUET-DINO) | |
| [**JEPA Policy: Diffusion-Free Imitation Learning via Paired Action and Future Representation Prediction**](https://arxiv.org/abs/2609.09630) | arXiv | 2026-09-09 | ![Star](https://img.shields.io/github/stars/jiejie567/JEPA-Policy?style=social&label=Star) [GitHub](https://github.com/jiejie567/JEPA-Policy) | |
| [**Does Latent Planning Survive Point Clouds? Action-Conditioned JEPA World Models for Geometric Observations**](https://arxiv.org/abs/2608.29434) | arXiv | 2026-08-29 | ![Star](https://img.shields.io/github/stars/fafraob/point-lewm?style=social&label=Star) [GitHub](https://github.com/fafraob/point-lewm) | |
| [**Patch Policy: Efficient Embodied Control via Dense Visual Representations**](https://arxiv.org/abs/2607.18236) | arXiv | 2026-07-20 | ![Star](https://img.shields.io/github/stars/gaoyuezhou/patch_policy?style=social&label=Star) [GitHub](https://github.com/gaoyuezhou/patch_policy) | |
| [**Contrastive Action-Image Pre-training for Visuomotor Control**](https://arxiv.org/abs/2606.17256) | arXiv | 2026-06-15 | - | |
| [**PointAction: 3D Points as Universal Action Representations for Robot Control**](https://arxiv.org/abs/2606.03943) | arXiv | 2026-06-02 | [Project](https://oriontmt.github.io/pointaction/) | |
| [**SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control**](https://arxiv.org/abs/2611.12102) | CoRL 2026 | 2026-11-09 | - | |
| [**DynaFLIP: Rethinking Robotics Perception via Tri-Modal-Dynamics Guided Representation**](https://arxiv.org/abs/2605.30350) | arXiv | 2026-05-28 | ![Star](https://img.shields.io/github/stars/JU-SUK/DynaFLIP?style=social&label=Star) [GitHub](https://github.com/JU-SUK/DynaFLIP) | |
| [**What Frozen VLAs Already Know About Success: A Probing Study of Value-Like Structure in Foundation Robot Policies**](https://arxiv.org/abs/2605.28527) | arXiv | 2026-05-27 | - | |
| [**LACE: Latent Visual Representation for Cross-Embodiment Learning**](https://arxiv.org/abs/2605.16743) | arXiv | 2026-05-16 | - | |
| [**LARY: A Latent Action Representation Yielding Benchmark for Generalizable Vision-to-Action Alignment**](https://arxiv.org/abs/2604.11689) | arXiv | 2026-04-13 | ![Star](https://img.shields.io/github/stars/meituan-longcat/LARYBench?style=social&label=Star) [GitHub](https://github.com/meituan-longcat/LARYBench) | |
| [**Robot-DIFT: Distilling Diffusion Features for Geometrically Consistent Visuomotor Control**](https://arxiv.org/abs/2602.11934) | arXiv | 2026-02-12 | - | |
| [**CLAMP: Contrastive Learning f  or 3D Multi-View Action-Conditioned Robotic Manipulation Pretraining**](https://arxiv.org/abs/2602.00937) | RSS 2026 | 2026-01-31 | - | |
| [**Spotlighting Task-Relevant Features: Object-Centric Representations for Better Generalization in Robotic Manipulation**](https://arxiv.org/abs/2601.21416) | arXiv | 2026-01-29 | - | |
| [**Attentive Feature Aggregation or: How Policies Learn to Stop Worrying about Robustness and Attend to Task-Relevant Visual Cues**](https://arxiv.org/abs/2511.10762) | arXiv | 2025-11-13 | ![Star](https://img.shields.io/github/stars/tsagkas/pvrobo?style=social&label=Star) [GitHub](https://github.com/tsagkas/pvrobo) | |
| [**VER: Vision Expert Transformer for Robot Learning via Foundation Distillation and Dynamic Routing**](https://arxiv.org/abs/2510.05213) | ICLR 2026 | 2025-10-06 | ![Star](https://img.shields.io/github/stars/YixiaoWang7/ver?style=social&label=Star) [GitHub](https://github.com/YixiaoWang7/ver) | |
| [**Capturing Visual Environment Structure Correlates with Control Performance**](https://arxiv.org/abs/2602.04880) | ICLR 2026 | 2026-02-04 | [Project](https://dongjiahua.github.io/CVESC/) | |
| [**Token Bottleneck: One Token to Remember Dynamics**](https://arxiv.org/abs/2507.06543) | NeurIPS 2025 | 2025-07-09 | ![Star](https://img.shields.io/github/stars/naver-ai/tobo?style=social&label=Star) [GitHub](https://github.com/naver-ai/tobo) | |
| [**PCHands: PCA-based Hand Pose Synergy Representation on Manipulators with N-DoF**](https://arxiv.org/abs/2508.07945) | Humanoids 2025 | 2025-08-11 | [Project](https://hsp-iit.github.io/PCHands/) |  |
| [**EmbodiedMAE: A Unified 3D Multi-Modal Representation for Robot Manipulation**](https://arxiv.org/abs/2505.10105) | arXiv | 2025-05-15 | - |  |
| [**DynaRend: Learning 3D Dynamics via Masked Future Rendering for Robotic Manipulation**](https://arxiv.org/abs/2510.24261) | NeurIPS 2025 | 2025-10-28 | - | |
| [**LaVA-Man: Learning Visual Action Representations for Robot Manipulation**](https://arxiv.org/abs/2508.19391) | CoRL 2025 | 2025-09-17 | [Project](https://qm-ipalab.github.io/LaVA-Man/) | |
| [**Geometric Red-Teaming for Robotic Manipulation**](https://arxiv.org/abs/2509.12379) | CoRL 2025 | 2025-09-15| - | |
| [**Maximizing Alignment with Minimal Feedback: Efficiently Learning Rewards for Visuomotor Robot Policy Alignment**](https://arxiv.org/abs/2412.04835) | arXiv | 2024-12-06 | [Project](https://sites.google.com/berkeley.edu/rapl) |  |
| [**Adaptive Wiping: Adaptive Contact-rich Manipulation through Few-shot Imitation Learning with Force-Torque Feedback and Pre-trained Object Representations**](https://arxiv.org/abs/2505.06451) | RA-L 2025 | 2024-11-13 | [Project](https://sites.google.com/view/adaptive-wiping) |  |
| [MCR: **Robots Pre-train Robots: Manipulation-Centric Robotic Representation from Large-Scale Robot Datasets**](https://arxiv.org/abs/2410.22325) | ICLR 2025 | 2024-10-29 | ![Star](https://img.shields.io/github/stars/luccachiang/robots-pretrain-robots?style=social&label=Star) [GitHub](https://github.com/luccachiang/robots-pretrain-robots) | IL, RepL, Alignment, Poliy Head |
| [**RoboUniView: Visual-Language Model with Unified View Representation for Robotic Manipulation**](https://arxiv.org/abs/2406.18977) | arXiv | 2024-06-27 | ![Star](https://img.shields.io/github/stars/liufanfanlff/RoboUniviewa?style=social&label=Star) [GitHub](https://github.com/liufanfanlff/RoboUniviewa) |  |
| [OBSBench: **Point Cloud Matters: Rethinking the Impact of Different Observation Spaces on Robot Learning**](https://arxiv.org/abs/2402.02500) | NeurIPS 2024 | 2024-02-04 | ![Star](https://img.shields.io/github/stars/HaoyiZhu/PointCloudMatters?style=social&label=Star) [GitHub](https://github.com/HaoyiZhu/PointCloudMatters) |
| [**Theia: Distilling Diverse Vision Foundation Models for Robot Learning**](https://arxiv.org/abs/2407.20179) | CoRL 2024 | 2024-07-29 | ![Star](https://img.shields.io/github/stars/bdaiinstitute/theia?style=social&label=Star) [GitHub](https://github.com/bdaiinstitute/theia) | IL, RepL, KD in VLMs, Poliy Head |
| [**Ag2Manip: Learning Novel Manipulation Skills with Agent-Agnostic Visual and Action Representations**](https://arxiv.org/abs/2404.17521) | IROS 2024 | 2024-04-26 | ![Star](https://img.shields.io/github/stars/Xiaoyao-Li/Ag2Manip?style=social&label=Star) [GitHub](https://github.com/Xiaoyao-Li/Ag2Manip) | IL, RepL, KD in VLMs, Poliy Head |
| [MPI: **Learning Manipulation by Predicting Interaction**](https://www.arxiv.org/abs/2406.00439) | RSS 2024 | 2024-06-01 | ![Star](https://img.shields.io/github/stars/OpenDriveLab/MPI?style=social&label=Star) [GitHub](https://github.com/OpenDriveLab/MPI) | IL, RepL, Interaction-oriented Prediction, Both Goals, Poliy Head |
| [**Human-oriented Representation Learning for Robotic Manipulation**](https://arxiv.org/abs/2310.03023) | RSS 2024 | 2023-10-04 | [Project](https://sites.google.com/view/human-oriented-robot-learning) |  |
| [**Generalizable Imitation Learning Through Pre-Trained Representations**](https://arxiv.org/abs/2311.09350) | ICRA 2025 | 2023-11-15 | - | |
| [VC-1: **Where are we in the search for an Artificial Visual Cortex for Embodied Intelligence?**](https://arxiv.org/abs/2303.18240) | NeurIPS 2023 | 2023-03-31 | ![Star](https://img.shields.io/github/stars/facebookresearch/eai-vc?style=social&label=Star)  [GitHub](https://github.com/facebookresearch/eai-vc) | |
| [**Exploring Visual Pre-training for Robot Manipulation: Datasets, Models and Methods**](https://arxiv.org/abs/2308.03620) | IROS 2023 | 2023-08-07 | [Project](https://explore-pretrain-robot.github.io/) |  |
| [Voltron: **Language-Driven Representation Learning for Robotics**](https://arxiv.org/abs/2302.12766) | RSS 2023 | 2023-02-24 | ![Star](https://img.shields.io/github/stars/siddk/voltron-robotics?style=social&label=Star) [GitHub](https://github.com/siddk/voltron-robotics) | IL, RepL, Masked Construction, Both Goals, Poliy Head |
| [MVP: **Real-World Robot Learning with Masked Visual Pre-training**](https://arxiv.org/abs/2210.03109) | CoRL 2022 | 2022-10-06 | ![Star](https://img.shields.io/github/stars/ir413/mvp?style=social&label=Star) [GitHub](https://github.com/ir413/mvp) | IL, RepL, Masked Construction, Image Goal, Poliy Head |
| [**R3M: A Universal Visual Representation for Robot Manipulation**](https://arxiv.org/abs/2203.12601) | CoRL 2022 | 2022-03-23 | ![Star](https://img.shields.io/github/stars/facebookresearch/r3m?style=social&label=Star) [GitHub](https://github.com/facebookresearch/r3m) | IL, RepL, LfD, Alignment, Language Goal, Poliy Head |
| [MIR: **Manipulator-Independent Representations for Visual Imitation**](https://arxiv.org/abs/2103.09016) | RSS 2021 | 2021-03-16 | [Project](https://sites.google.com/view/mir4vi/qualitative-videos) |  |
| [AT-Net: **Attentive Task-Net: Self Supervised Task-Attention Network for Imitation Learning using Video Demonstration**](https://ieeexplore.ieee.org/document/9197544) | ICRA 2020 | 2020-09-15 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

<!-- ******* 1.3.4 - Latent Action Learning ******* -->
### Latent Action Learning
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**DexLatentWorld: 3D Cross-Embodiment Latent Action World Models for Zero-Shot Robotic Manipulation**](https://arxiv.org/abs/2611.30907) | arXiv | 2026-11-23 | ![Star](https://img.shields.io/github/stars/VinayMohan0409/DexLatentWorld?style=social&label=Star) [GitHub](https://github.com/VinayMohan0409/DexLatentWorld) | |
| [**DiWALI: Diffusion Policy Learning in World Models via Latent Action Inference from Human and Robot Play**](https://arxiv.org/abs/2611.24836) | arXiv | 2026-11-18 | ![Star](https://img.shields.io/github/stars/robot-learning-freiburg/diwali?style=social&label=Star) [GitHub](https://github.com/robot-learning-freiburg/diwali) | |
| [**MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos**](https://arxiv.org/abs/2612.16918) | arXiv | 2026-12-10 | ![Star](https://img.shields.io/github/stars/Weiyu0726/MiDiVLA?style=social&label=Star) [GitHub](https://github.com/Weiyu0726/MiDiVLA) | |
| [**World Models as Native Latent Action Models**](https://arxiv.org/abs/2611.30898) | arXiv | 2026-11-23 | ![Star](https://img.shields.io/github/stars/PAWTeam-EAI/native-lam?style=social&label=Star) [GitHub](https://github.com/PAWTeam-EAI/native-lam) | |
| [**EgoLAM: Learning Latent Actions from Hand and Head Motion**](https://arxiv.org/abs/2611.27290) | arXiv | 2026-11-20 | ![Star](https://img.shields.io/github/stars/Dzyy123/EgoLAM?style=social&label=Star) [GitHub](https://github.com/Dzyy123/EgoLAM) | |
| [**SALA: Semantically Aligned Latent Actions Enable Dual-Axis Scaling of Embodied Foundation Models**](https://arxiv.org/abs/2611.17110) | arXiv | 2026-11-12 | [Project](https://sala-vla.github.io/) | |  
| [**Improving Cross-embodiment Transfer in Latent Action Models with Action-Similarity Supervision**](https://arxiv.org/abs/2609.19846) | arXiv | 2026-09-17 | - | |
| [**GeoLAM: Learning Geometry-Grounded Latent Actions from Unlabeled Human Videos**](https://arxiv.org/abs/2609.17099) | arXiv | 2026-09-15 | - | |
| [**MoMo: Dial Motion Mode in Robot Manipulation with Spatiotemporal Action Tokenization**](https://arxiv.org/abs/2607.26315) | arXiv | 2026-07-28 | - | |
| [**ELA: End-to-End Latent Action Policy Learning from Video Demonstrations**](https://arxiv.org/abs/2611.05571) | CoRL 2026 | 2026-11-03 | [Project](https://end2end-latent-action.github.io/) | |
| [**FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos**](https://arxiv.org/abs/2611.40406) | NeurIPS 2026 | 2026-11-30 | ![Star](https://img.shields.io/github/stars/Mo-ZheHan/FreeAct?style=social&label=Star) [GitHub](https://github.com/Mo-ZheHan/FreeAct) | |
| [**Self-Supervised Multisensory Pretraining for Contact-Rich Robot Reinforcement Learning**](https://arxiv.org/abs/2511.14427) | RA-L 2026 | 2025-10-18 | - | |
| [**StaMo: Unsupervised Learning of Generalizable Robot Motion from Compact State Representation**](https://arxiv.org/abs/2510.05057) | arXiv | 2025-10-06 | ![Star](https://img.shields.io/github/stars/aim-uofa/StaMo?style=social&label=Star) [GitHub](https://github.com/aim-uofa/StaMo) | |
| [**Latent Action Pretraining Through World Modeling**](https://arxiv.org/abs/2509.18428) | arXiv | 2025-09-22 | - | |
| [**Latent Action Diffusion for Cross-Embodiment Manipulation**](https://arxiv.org/abs/2506.14608) | ICRA 2026 | 2025-06-17 | [Project](https://mimicrobotics.github.io/lad/) | |
| [**CoMo: Learning Continuous Latent Motion from Internet Videos for Scalable Robot Learning**](https://arxiv.org/abs/2505.17006) | CVPR 2026 | 2025-05-22 | ![Star](https://img.shields.io/github/stars/clamrobot/clam?style=social&label=Star) [GitHub](https://github.com/clamrobot/clam) | |
| [**FLARE: Robot Learning with Implicit World Modeling**](https://arxiv.org/abs/2505.15659) | CoRL 2025 | 2025-05-21 | [Project](https://research.nvidia.com/labs/gear/flare) | |
| [**DreamGen: Unlocking Generalization in Robot Learning through Neural Trajectories**](https://arxiv.org/abs/2505.12705) | CoRL 2025 | 2025-05-19 | [Project](https://research.nvidia.com/labs/gear/dreamgen/) | |
| [**CLAM: Continuous Latent Action Models for Robot Learning from Unlabeled Demonstrations**](https://arxiv.org/abs/2505.04999) | IROS 2026 | 2025-05-08 | ![Star](https://img.shields.io/github/stars/clamrobot/clam?style=social&label=Star) [GitHub](https://github.com/clamrobot/clam) | |
| [**HiMaCon: Discovering Hierarchical Manipulation Concepts from Unlabeled Multi-Modal Data**](https://arxiv.org/abs/2510.11321) | NeurIPS 2025 | 2025-10-13 | ![Star](https://img.shields.io/github/stars/aim-uofa/StaMo?style=social&label=Star) [GitHub](https://github.com/aim-uofa/StaMo) | |
| [**Learning Parameterized Skills from Demonstrations**](https://arxiv.org/abs/2510.24095) | NeurIPS 2025 | 2025-10-28 | ![Star](https://img.shields.io/github/stars/guptbot/DEPS?style=social&label=Star) [GitHub](https://github.com/guptbot/DEPS) | |
| [**Imitation Learning Based on Disentangled Representation Learning of Behavioral Characteristics**](https://arxiv.org/abs/2509.04737) | CoRL 2025 | 2025-09-05 | - | |
| [**STAR: Learning Diverse Robot Skill Abstractions through Rotation-Augmented Vector Quantization**](https://arxiv.org/abs/2506.03863) | ICML 2025 | 2025-06-04 | ![Star](https://img.shields.io/github/stars/JiuTian-VL/STAR?style=social&label=Star) [GitHub](https://github.com/JiuTian-VL/STAR) | |
| [**Moto: Latent Motion Token as the Bridging Language for Robot Manipulation**](https://arxiv.org/abs/2412.04445) | ICCV 2025 | 2024-12-05 | ![Star](https://img.shields.io/github/stars/TencentARC/Moto?style=social&label=Star) [GitHub](https://github.com/TencentARC/Moto) | |
| [**IGOR: Image-GOal Representations Atomic Control Units for Foundation Models in Embodied AI**](https://arxiv.org/abs/2411.00785) | arXiv | 2024-11-17 | [Project](https://www.microsoft.com/en-us/research/project/igor-image-goal-representations/) |  |
| [KOAP: **Imitation Learning with Limited Actions via Diffusion Planners and Deep Koopman Controllers**](https://arxiv.org/abs/2410.07584) | ICRA 2025 | 2024-10-24 | - | IL, RepL, Image Prediction, Koopman Operator |
| [LAPA: **Latent Action Pretraining from Videos**](https://arxiv.org/abs/2410.11758) | ICLR 2025 | 2024-10-15 | ![Star](https://img.shields.io/github/stars/LatentActionPretraining/LAPA?style=social&label=Star) [GitHub](https://github.com/LatentActionPretraining/LAPA) |  |
| [**Discrete Policy: Learning Disentangled Action Space for Multi-Task Robotic Manipulation**](https://arxiv.org/abs/2409.18707) | ICRA 2025 | 2024-09-27 | [Project](https://discretepolicy.github.io/) | |
| [**KOROL: Learning Visualizable Object Feature with Koopman Operator Rollout for Manipulation**](https://arxiv.org/abs/2407.00548) | CoRL 2024 | 2024-07-10 | ![Star](https://img.shields.io/github/stars/hychen-naza/KOROL?style=social&label=Star) [GitHub](https://github.com/hychen-naza/KOROL) |  |
| [**Rethinking Mutual Information for Language Conditioned Skill Discovery on Imitation Learning**](https://arxiv.org/abs/2402.17511) | AAAI 2024 | 2024-02-27 | - | |
| [**Behavior Generation with Latent Actions**](https://arxiv.org/abs/2403.03181) | ICML 2024 | 2024-03-05 | ![Star](https://img.shields.io/github/stars/jayLEE0301/vq_bet_official?style=social&label=Star) [GitHub](https://github.com/jayLEE0301/vq_bet_official) |  |
| [LAPO: **Learning to Act without Actions**](https://arxiv.org/abs/2312.10812) | ICLR 2024 | 2023-12-17 | ![Star](https://img.shields.io/github/stars/schmidtdominik/LAPO?style=social&label=Star) [GitHub](https://github.com/schmidtdominik/LAPO) | IL, RepL, Image Prediction, Latent Inverse Dynamics Model |
| [GRIF: **Goal Representations for Instruction Following: A Semi-Supervised Language Interface to Control**](https://arxiv.org/abs/2307.00117) | CoRL 2023 | 2023-06-30 | ![Star](https://img.shields.io/github/stars/rail-berkeley/grif_release?style=social&label=Star)  [GitHub](https://github.com/rail-berkeley/grif_release) | Partially labeled data |
| [**On the Utility of Koopman Operator Theory in Learning Dexterous Manipulation Skills**](https://arxiv.org/abs/2303.13446) | CoRL 2023 | 2023-03-23 | ![Star](https://img.shields.io/github/stars/GT-STAR-Lab/KODex?style=social&label=Star) [GitHub](https://github.com/GT-STAR-Lab/KODex) | |
| [**MimicPlay: Long-Horizon Imitation Learning by Watching Human Play**](https://arxiv.org/abs/2302.12422) | CoRL 2023 | 2023-02-24 | ![Star](https://img.shields.io/github/stars/j96w/MimicPlay?style=social&label=Star) [GitHub](https://github.com/j96w/MimicPlay) | IL, RepL, LfD, Image Goal, Poliy Head |
| [**Chain of Thought Imitation with Procedure Cloning**](https://arxiv.org/abs/2205.10816) | NeurIPS 2022 | 2022-05-22 | ![Star](https://img.shields.io/github/stars/google-research/google-research?style=social&label=Star) [GitHub](https://github.com/google-research/google-research/tree/master/procedure_cloning) |  |
| [ILPO: **Imitating Latent Policies from Observation**](https://arxiv.org/abs/1805.07914) | ICML 2019 | 2018-05-21 | ![Star](https://img.shields.io/github/stars/ashedwards/ILPO?style=social&label=Star) [GitHub](https://github.com/ashedwards/ILPO) | IL, RepL, Latent Inverse Dynamics Model |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>



## Policy Learning

### MLP-based Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**Fast Visuomotor Policy for Robotic Manipulation**](https://arxiv.org/abs/2510.12483) | arXiv | 2025-10-14 | - | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Transformer-based Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Mapping_ |
| [**STEP: Warm-Started Visuomotor Policies with Spatiotemporal Consistency Prediction**](https://arxiv.org/abs/2602.08245) | ICML 2026 | 2026-02-09 | - | |
| _Autoregressive-based Policy_ |
| [**Dense Policy: Bidirectional Autoregressive Learning of Actions**](https://arxiv.org/abs/2503.13217) | ICCV 2025 | 2025-03-17 | ![Star](https://img.shields.io/github/stars/Selen-Suyue/DensePolicy?style=social&label=Star) [GitHub](https://github.com/Selen-Suyue/DensePolicy) | |
| [**CARP: Visuomotor Policy Learning via Coarse-to-Fine Autoregressive Prediction**](https://arxiv.org/abs/2412.06782) | ICCV 2025 | 2024-12-09 | ![Star](https://img.shields.io/github/stars/ZhefeiGong/carp?style=social&label=Star) [GitHub](https://github.com/ZhefeiGong/carp) | |
| [**Bridging Perception and Action: Spatially-Grounded Mid-Level Representations for Robot Generalization**](https://arxiv.org/abs/2506.06196) | RSS 2025 | 2025-06-06 | [Project](https://mid-level-moe.github.io/) | |
| [**Autoregressive Action Sequence Learning for Robotic Manipulation**](https://arxiv.org/abs/2410.03132) | RA-L 2025 | 2024-10-04 | ![Star](https://img.shields.io/github/stars/mlzxy/arp?style=social&label=Star) [GitHub](https://github.com/mlzxy/arp) | |
| [**Transformer Adapters for Robot Learning**](https://openreview.net/forum?id=H--wvRYBmF) | CoRLW 2022 | 2022-11-17 | - | |
| _ACT-based Policy_ | 
| [**MoE-ACT: Scaling Multi-Task Bimanual Manipulation with Sparse Language-Conditioned Mixture-of-Experts Transformers**](https://arxiv.org/abs/2603.15265) | arXiv | 2026-03-16 | [Project](https://j3k7.github.io/MoE-ACT/) | |
| [**ConceptACT: Episode-Level Concepts for Sample-Efficient Robotic Imitation Learning**](https://arxiv.org/abs/2601.17135) | arXiv | 2026-01-23 | - | |
| [**Training-Time Action Conditioning for Efficient Real-Time Chunking**](https://arxiv.org/abs/2512.05964) | arXiv | 2025-12-05 | - | |
| [**PerFACT: Motion Policy with LLM-Powered Dataset Synthesis and Fusion Action-Chunking Transformers**](https://arxiv.org/abs/2512.03444) | arXiv | 2025-12-02 | - | |
| [**Mixture of Horizons in Action Chunking**](https://arxiv.org/abs/2511.19433) | ICML 2026 | 2025-11-24 | ![Star](https://img.shields.io/github/stars/Timsty1/MixtureOfHorizons?style=social&label=Star) [GitHub](https://github.com/Timsty1/MixtureOfHorizons) | |
| [**Deep Reactive Policy: Learning Reactive Manipulator Motion Planning for Dynamic Environments**](https://arxiv.org/abs/2509.06953) | CoRL 2025 | 2025-09-08 | [Project](https://deep-reactive-policy.com/) | |
| [**Improving Generalization Ability of Robotic Imitation Learning by Resolving Causal Confusion in Observations**](https://arxiv.org/abs/2507.22380) | arXiv | 2025-07-30 | - | |
| [**Reinforcement Learning with Action Chunking**](https://arxiv.org/abs/2507.07969) | NeurIPS 2025 | 2025-07-10 | ![Star](https://img.shields.io/github/stars/ColinQiyangLi/qc?style=social&label=Star) [GitHub](https://github.com/ColinQiyangLi/qc) | |
| [**Chain-of-Action: Trajectory Autoregressive Modeling for Robotic Manipulation**](https://arxiv.org/abs/2506.09990) | NeurIPS 2025 | 2025-06-11 | ![Star](https://img.shields.io/github/stars/zwbx/Chain-of-Action?style=social&label=Star) [GitHub](https://github.com/zwbx/Chain-of-Action) | |
| [**Bi-LAT: Bilateral Control-Based Imitation Learning via Natural Language and Action Chunking with Transformers**](https://arxiv.org/abs/2504.01301) | RO-MAN 2025 | 2025-04-02 | [Project](https://mertcookimg.github.io/bi-lat/) |  |
| [**Haptic-ACT: Bridging Human Intuition with Compliant Robotic Manipulation via Immersive VR**](https://arxiv.org/abs/2409.11925) | IROS 2025 | 2024-09-18 | [Project](https://sites.google.com/view/hapticact) | |
| [**BAKU: An Efficient Transformer for Multi-Task Policy Learning**](https://arxiv.org/abs/2406.07539) | NeurIPS 2024 | 2024-06-11 | ![Star](https://img.shields.io/github/stars/siddhanthaldar/BAKU?style=social&label=Star) [GitHub](https://github.com/siddhanthaldar/BAKU) |  |
| [**ALOHA Unleashed: A Simple Recipe for Robot Dexterity**](https://arxiv.org/abs/2410.13126) | CoRL 2024 | 2024-10-17 | [Project](https://aloha-unleashed.github.io/) |
| [**InterACT: Inter-dependency Aware Action Chunking with Hierarchical Attention Transformers for Bimanual Manipulation**](https://arxiv.org/abs/2409.07914) | CoRL 2024 | 2024-09-12 | ![Star](https://img.shields.io/github/stars/soltanilara/InterACT-LeRobot?style=social&label=Star) [GitHub](https://github.com/soltanilara/InterACT-LeRobot) | |
| [**Bi-ACT: Bilateral Control-Based Imitation Learning via Action Chunking with Transformer**](https://arxiv.org/abs/2401.17698) | AIM 2024 | 2024-01-31 | [Project](https://mertcookimg.github.io/bi-act/) | |
| [**RoboAgent: Generalization and Efficiency in Robot Manipulation via Semantic Augmentations and Action Chunking**](https://arxiv.org/abs/2309.01918) | ICRA 2024 | 2023-09-05 | ![Star](https://img.shields.io/github/stars/robopen/roboagent?style=social&label=Star) [GitHub](https://github.com/robopen/roboagent) | |
| [ACT: **Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware**](https://arxiv.org/abs/2304.13705) | RSS 2023 | 2023-04-23 | ![Star](https://img.shields.io/github/stars/tonyzhaozh/aloha?style=social&label=Star) [GitHub](https://github.com/tonyzhaozh/aloha) |  |
| Show only a subset |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Diffusion Policy - 2D
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**Rethinking Exploration in Online RL with Diffusion-Based Robot Policies**](https://arxiv.org/abs/2612.17766) | arXiv | 2026-12-10 | ![Star](https://img.shields.io/github/stars/zeeshank95/PACE-GRPO?style=social&label=Star) [GitHub](https://github.com/zeeshank95/PACE-GRPO) | |
| [**hint<sup>2</sup>: Hierarchical World Models for Inference-Time Temporal Logic Guidance**](https://arxiv.org/abs/2608.13678) | arXiv | 2026-08-13 | [Project](https://anonymous-hint2.github.io/) | |
| [**Mixture of Frames Policy: Multi-Frame Action Denoising for Bimanual Mobile Manipulation**](https://arxiv.org/abs/2607.11884) | arXiv | 2026-07-13 | ![Star](https://img.shields.io/github/stars/pointW/mofpo?style=social&label=Star) [GitHub](https://github.com/pointW/mofpo) | |
| [**SegDiff: Segmented Trajectory Diffusion for Consistent and Adaptive Robot Manipulationn**](https://arxiv.org/abs/2607.11027) | arXiv | 2026-07-13 | - | |
| [**PriGo: Test-Time Primitive Guidance to Diffusion and Flow Policies for Adaptive Robotic Manipulation**](https://arxiv.org/abs/2607.07076) | arXiv | 2026-07-08 | ![Star](https://img.shields.io/github/stars/OTCVCG/PriGo?style=social&label=Star) [GitHub](https://github.com/OTCVCG/PriGo) | |
| [**Training and Evaluating Diffusion Policies with Long Context Lengths**](https://arxiv.org/abs/2606.16447) | arXiv | 2026-06-15 | [Project](https://dp-with-long-context.github.io/) | |
| [**Ambient Diffusion Policy: Imitation Learning from Suboptimal Data in Robotics**](https://arxiv.org/abs/2606.12365) | arXiv | 2026-06-10 | [Project](https://ambient-diffusion-policy.github.io/) | |
| [**DSSP: Diffusion State Space Policy with Full-History Encoding**](https://arxiv.org/abs/2605.14598) | arXiv | 2026-05-14 | - | |
| [**Test-time Sparsity for Extreme Fast Action Diffusion**](https://arxiv.org/abs/2605.13316) | CVPR 2026 | 2026-05-13 | ![Star](https://img.shields.io/github/stars/ky-ji/Test-time-Sparsity?style=social&label=Star) [GitHub](https://github.com/ky-ji/Test-time-Sparsity) | |
| [**Guided Streaming Stochastic Interpolant Policy**](https://arxiv.org/abs/2605.10051) | RSS 2026 | 2026-05-11 | - | |
| [**You've Got a Golden Ticket: Improving Generative Robot Policies With A Single Noise Vector**](https://arxiv.org/abs/2603.15757) | arXiv | 2026-03-16 | ![Star](https://img.shields.io/github/stars/bdaiinstitute/lottery_tickets?style=social&label=Star) [GitHub](https://github.com/bdaiinstitute/lottery_tickets) | |
| [**SeedPolicy: Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipulation**](https://arxiv.org/abs/2603.05117) | arXiv | 2026-03-05 | ![Star](https://img.shields.io/github/stars/Youqiang-Gui/SeedPolicy?style=social&label=Star) [GitHub](https://github.com/Youqiang-Gui/SeedPolicy) | |
| [**Closed-Loop Action Chunks with Dynamic Corrections for Training-Free Diffusion Policy**](https://arxiv.org/abs/2603.01953) | ICRA 2026 | 2026-03-02 | ![Star](https://img.shields.io/github/stars/wupengyuan/dcdp?style=social&label=Star) [GitHub](https://github.com/wupengyuan/dcdp) | |
| [**Semantically Structured Mixture-of-Experts for Compositional Robotic Manipulation**](https://arxiv.org/abs/2605.23477) | RSS 2026 | 2026-05-22 | [Project](https://deng-cy20.github.io/SMoDP/) | |
| [**Sample-Efficient Diffusion-based Reinforcement Learning with Critic Guidance**](https://arxiv.org/abs/2605.30056) | ICML 2026 | 2026-05-28 | ![Star](https://img.shields.io/github/stars/wadx2019/cgpo?style=social&label=Star) [GitHub](https://github.com/wadx2019/cgpo) | |
| [**Sparse ActionGen: Accelerating Diffusion Policy with Real-time Pruning**](https://arxiv.org/abs/2601.12894) | ICML 2026 | 2026-01-19 | [Project](https://sparse-actiongen.github.io/) ![Star](https://img.shields.io/github/stars/ky-ji/SAG?style=social&label=Star) [GitHub](https://github.com/ky-ji/SAG) | |
| [**Skill-Aware Diffusion for Generalizable Robotic Manipulation**](https://arxiv.org/abs/2601.11266) | TASE 2026 | 2026-01-16 | [Project](https://sites.google.com/view/sa-diff/) | |
| [**Delay-Aware Diffusion Policy: Bridging the Observation-Execution Gap in Dynamic Tasks**](https://arxiv.org/abs/2512.07697) | arXiv | 2025-12-08 | [Project](https://dadpicra2026.github.io/) | |
| [**Video2Act: A Dual-System Video Diffusion Policy with Robotic Spatio-Motional Modeling**](https://arxiv.org/abs/2512.03044) | arXiv | 2025-12-02 | ![Star](https://img.shields.io/github/stars/jiayueru/Video2Act?style=social&label=Star) [GitHub](https://github.com/jiayueru/Video2Act) | |
| [**Much Ado About Noising: Dispelling the Myths of Generative Robotic Control**](https://arxiv.org/abs/2512.01809) | ICLR 2026 | 2025-12-01 | ![Star](https://img.shields.io/github/stars/simchowitzlabpublic/much-ado-about-noising?style=social&label=Star) [GitHub](https://github.com/simchowitzlabpublic/much-ado-about-noising) | |
| [**MoE-DP: An MoE-Enhanced Diffusion Policy for Robust Long-Horizon Robotic Manipulation with Skill Decomposition and Failure Recovery**](https://arxiv.org/abs/2511.05007) | ICRA 2026 | 2025-11-07 | [Project](https://moe-dp-website.github.io/MoE-DP-Website/) | |
| [**Improving Robustness to Out-of-Distribution States in Imitation Learning via Deep Koopman-Boosted Diffusion Policy**](https://arxiv.org/abs/2511.00555) | T-RO 2025 | 2025-11-01 | ![Star](https://img.shields.io/github/stars/dianyeHuang/D3P?style=social&label=Star) [GitHub](https://github.com/dianyeHuang/D3P) | |
| [**Hybrid Consistency Policy: Decoupling Multi-Modal Diversity and Real-Time Efficiency in Robotic Manipulation**](https://arxiv.org/abs/2510.26670) | arXiv | 2025-10-30 | [Project](https://sites.google.com/view/hybrid-cp) | |
| [**Exploring Conditions for Diffusion models in Robotic Control**](https://arxiv.org/abs/2510.15510) | CVPR 2026 | 2025-10-17 | [Project](https://orca-rc.github.io/) | |
| [**How Well do Diffusion Policies Learn Kinematic Constraint Manifolds?**](https://arxiv.org/abs/2510.01404) | arXiv | 2025-10-01 | [Project](https://diffusion-learns-kinematic.github.io/) | |
| [**U-DiT Policy: U-shaped Diffusion Transformers for Robotic Manipulation**](https://arxiv.org/abs/2509.24579) | arXiv | 2025-09-29 | - | |
| [**Abstracting Robot Manipulation Skills via Mixture-of-Experts Diffusion Policies**](https://arxiv.org/abs/2601.21251) | ICLR 2026 | 2026-01-29 | - | |
| [**From Code to Action: Hierarchical Learning of Diffusion-VLM Policies**](https://arxiv.org/abs/2509.24917) | CoRL 2025 | 2025-09-29 | - | |
| [**MIMIC-D: Multi-modal Imitation for MultI-agent Coordination with Decentralized Diffusion Policies**](https://arxiv.org/abs/2509.14159) | ICRA 2026 | 2025-09-17 | - | |
| [**Inference-stage Adaptation-projection Strategy Adapts Diffusion Policy to Cross-manipulators Scenarios**](https://arxiv.org/abs/2509.11621) | arXiv | 2025-09-15 | - | |
| [**Learning Diffusion Policy from Primitive Skills for Robot Manipulation**](https://arxiv.org/abs/2601.01948) | AAAI 2026 | 2026-01-05 | - | |
| [**Self-Guided Action Diffusion**](https://arxiv.org/abs/2508.12189) | RSSW 2025 | 2025-08-17 | ![Star](https://img.shields.io/github/stars/rhea-mal/guided_bid?style=social&label=Star) [GitHub](https://github.com/rhea-mal/guided_bid) | |
| [**Hybrid Diffusion Policies with Projective Geometric Algebra for Efficient Robot Manipulation Learning**](https://arxiv.org/abs/2507.05695) | ICRA 2026 | 2025-06-24 | - | |
| [**Latent Theory of Mind: A Decentralized Diffusion Architecture for Cooperative Manipulation**](https://arxiv.org/abs/2505.09144) | CoRL 2025 | 2025-05-14 | [Project](https://stanfordmsl.github.io/LatentToM/) | |
| [**Demystifying Diffusion Policies: Action Memorization and Simple Lookup Table Alternatives**](https://arxiv.org/abs/2505.05787) | ICLR 2026 | 2025-05-09 |  [Project](https://stanfordmsl.github.io/alt/) | |
| [**Two-Steps Diffusion Policy for Robotic Manipulation via Genetic Denoising**](https://arxiv.org/abs/2510.21991) | NeurIPS 2025 | 2025-10-24 | - | |
| [**Latent Diffusion Planning for Imitation Learning**](https://arxiv.org/abs/2504.16925) | ICML 2025 | 2025-04-23 | ![Star](https://img.shields.io/github/stars/amberxie88/latent_diffusion_planning?style=social&label=Star) [GitHub](https://github.com/amberxie88/latent_diffusion_planning) | |
| [**FRMD: Fast Robot Motion Diffusion with Consistency-Distilled Movement Primitives for Smooth Action Generation**](https://arxiv.org/abs/2503.02048) | RISEx 2025 | 2025-03-03 | - | |
| [**Improving Generative Behavior Cloning via Self-Guidance and Adaptive Chunking**](https://arxiv.org/abs/2510.12392) | NeurIPS 2025 | 2025-10-14 | ![Star](https://img.shields.io/github/stars/junhyukso/SGAC?style=social&label=Star) [GitHub](https://github.com/junhyukso/SGAC) | |
| [**Act to See, See to Act: Diffusion-Driven Perception-Action Interplay for Adaptive Policies**](https://arxiv.org/abs/2509.25822) | NeurIPS 2025 | 2025-09-30 | - | |
| [**Dynamics-Compliant Trajectory Diffusion for Super-Nominal Payload Manipulation**](https://arxiv.org/abs/2508.21375) | CoRL 2025 | 2025-08-29 | - | |
| [**KDPE: A Kernel Density Estimation Strategy for Diffusion Policy Trajectory Selection**](https://arxiv.org/abs/2508.10511) | CoRL 2025 | 2025-08-14 | ![Star](https://img.shields.io/github/stars/kdpe-robotics/kdpe?style=social&label=Star) [GitHub](https://github.com/kdpe-robotics/kdpe) | |
| [**Steering Your Diffusion Policy with Latent Space Reinforcement Learning**](https://arxiv.org/abs/2506.15799) | CoRL 2025 | 2025-06-18 | ![Star](https://img.shields.io/github/stars/nakamotoo/dsrl_pi0?style=social&label=Star) [GitHub](https://github.com/nakamotoo/dsrl_pi0) | |
| [**ManiDP: Manipulability-Aware Diffusion Policy for Posture-Dependent Bimanual Manipulation**](https://arxiv.org/abs/2510.23016) | IROS 2025 | 2025-10-27 | - | |
| [**Real-time Iteration Scheme for Diffusion Policy**](https://www.arxiv.org/abs/2508.05396) | IROS 2025 | 2025-08-07 | ![Star](https://img.shields.io/github/stars/RTI-DP/rti-dp?style=social&label=Star) [GitHub](https://github.com/RTI-DP/rti-dp) | |
| [**On-Device Diffusion Transformer Policy for Efficient Robot Manipulation**](https://arxiv.org/abs/2508.00697) | ICCV 2025 | 2025-08-01 | - |  |
| [**Dita: Scaling Diffusion Transformer for Generalist Vision-Language-Action Policy**](https://arxiv.org/abs/2503.19757) | ICCV 2025 | 2025-03-25 | ![Star](https://img.shields.io/github/stars/RoboDita/Dita?style=social&label=Star) [GitHub](https://github.com/RoboDita/Dita) |  |
| [**S<sup>2</sup>-Diffusion: Generalizing from Instance-level to Category-level Skills in Robot Manipulation**](https://arxiv.org/abs/2502.09389) | RA-L 2025 | 2025-02-13 | - | |
| [**DisDP: Robust Imitation Learning via Disentangled Diffusion Policies**](https://openreview.net/forum?id=0GSL9VRBib) | RLC 2025 | 2025-05-10 | - |
| [**Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation**](https://arxiv.org/abs/2503.02881) | RSS 2025 | 2025-03-04 | ![Star](https://img.shields.io/github/stars/xiaoxiaoxh/reactive_diffusion_policy?style=social&label=Star) [GitHub](https://github.com/xiaoxiaoxh/reactive_diffusion_policy) | |
| [**Spatial-Temporal Graph Diffusion Policy with Kinematic Modeling for Bimanual Robotic Manipulation**](https://arxiv.org/abs/2503.10743) | CVPR 2025 | 2025-03-13 | - | |
| [MoDE: **Efficient Diffusion Transformer Policies with Mixture of Expert Denoisers for Multitask Learning**](https://arxiv.org/abs/2412.12953) | ICLR 2025 | 2024-12-17 | ![Star](https://img.shields.io/github/stars/intuitive-robots/MoDE_Diffusion_Policy?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/MoDE_Diffusion_Policy) | |
| [**AffordDP: Generalizable Diffusion Policy with Transferable Affordance**](https://arxiv.org/abs/2412.03142) | CVPR 2025 | 2024-12-04 | ![Star](https://img.shields.io/github/stars/SshiJwu/AffordDP?style=social&label=Star) [GitHub](https://github.com/SshiJwu/AffordDP) | |
| [**SPOT: SE(3) Pose Trajectory Diffusion for Object-Centric Manipulation**](https://arxiv.org/abs/2411.00965) | ICRA 2025 | 2024-11-01 | ![Star](https://img.shields.io/github/stars/NVlabs/object_centric_diffusion?style=social&label=Star) [GitHub](https://github.com/NVlabs/object_centric_diffusion) | |
| [**CAGE: Causal Attention Enables Data-Efficient Generalizable Robotic Manipulation**](https://arxiv.org/abs/2410.14974) | ICRA 2025 | 2024-10-19 | ![Star](https://img.shields.io/github/stars/cage-policy/CAGE?style=social&label=Star) [GitHub](https://github.com/cage-policy/CAGE) | |
| [**RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation**](https://arxiv.org/abs/2410.07864) | ICLR 2025 | 2024-10-10 | ![Star](https://img.shields.io/github/stars/thu-ml/RoboticsDiffusionTransformer?style=social&label=Star) [GitHub](https://github.com/thu-ml/RoboticsDiffusionTransformer) | |
| [ScaleDP: **Scaling Diffusion Policy in Transformer to 1 Billion Parameters for Robotic Manipulation**](https://arxiv.org/abs/2409.14411) | ICRA 2025 | 2024-09-22 | [Project](https://scaling-diffusion-policy.github.io/) | |
| [DiT-Block Policy: **The Ingredients for Robotic Diffusion Transformers**](https://arxiv.org/abs/2410.10088) | ICRA 2025 | 2024-10-14 | ![Star](https://img.shields.io/github/stars/sudeepdasari/dit-policy?style=social&label=Star) [GitHub](https://github.com/sudeepdasari/dit-policy) | |
| [EquiDiff: **Equivariant Diffusion Policy**](https://arxiv.org/abs/2407.01812) | CoRL 2024 | 2024-07-01 | ![Star](https://img.shields.io/github/stars/pointW/equidiff?style=social&label=Star) [GitHub](https://github.com/pointW/equidiff) | Equivariance |
| [SDP: **Sparse Diffusion Policy: A Sparse, Reusable, and Flexible Policy for Robot Learning**](https://arxiv.org/abs/2407.01531) | CoRL 2024 | 2024-07-01 | ![Star](https://img.shields.io/github/stars/AnthonyHuo/SDP?style=social&label=Star) [GitHub](https://github.com/AnthonyHuo/SDP) | MoE |
| [**APEX: Ambidextrous Dual-Arm Robotic Manipulation Using Collision-Free Generative Diffusion Models**](https://arxiv.org/abs/2404.02284) | IROS 2024 | 2024-04-02 | [Project](https://sites.google.com/view/apex-dual-arm/home) |
| [HDP: **Hierarchical Diffusion Policy for Kinematics-Aware Multi-Task Robotic Manipulation**](https://arxiv.org/abs/2403.03890) | CVPR 2024 | 2024-03-06 | ![Star](https://img.shields.io/github/stars/dyson-ai/hdp?style=social&label=Star) [GitHub](https://github.com/dyson-ai/hdp) | |
| [**Subgoal Diffuser: Coarse-to-fine Subgoal Generation to Guide Model Predictive Control for Robot Manipulation**](https://arxiv.org/abs/2403.13085) | ICRA 2024 | 2024-03-19 | [Project](https://sites.google.com/view/subgoal-diffuser-mpc) |  |
| [**C3DM: Constrained-Context Conditional Diffusion Models for Imitation Learning**](https://arxiv.org/abs/2311.01419) | TMLR 2024 | 2023-11-02 | [Project](https://sites.google.com/view/c3dm-imitation-learning) |  |
| [**PlayFusion: Skill Acquisition via Diffusion from Language-Annotated Play**](https://arxiv.org/abs/2312.04549) | CoRL 2023 | 2023-12-07 | [Project](https://play-fusion.github.io/) |  |
| [BESO: **Goal-Conditioned Imitation Learning using Score-based Diffusion Policies**](https://arxiv.org/abs/2304.02532) | RSS 2023 | 2023-04-05 | ![Star](https://img.shields.io/github/stars/intuitive-robots/beso?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/beso) |  |
| [**Diffusion Policy: Visuomotor Policy Learning via Action Diffusion**](https://arxiv.org/abs/2303.04137) | RSS 2023 | 2023-03-07 | ![Star](https://img.shields.io/github/stars/real-stanford/diffusion_policy?style=social&label=Star) [GitHub](https://github.com/real-stanford/diffusion_policy) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Diffusion Policy - 3D
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**Physical Diffusion Policy via MPM-Guided 3D Gaussian Simulation**](https://arxiv.org/abs/2611.04493) | arXiv | 2026-11-03 | - |  |
| [**Unified Condition-Action Modeling for Accurate One-Step Action Generation**](https://arxiv.org/abs/2608.16153) | CoRL 2026 | 2026-08-17 | ![Star](https://img.shields.io/github/stars/Juggler8338/UCA?style=social&label=Star) [GitHub](https://github.com/Juggler8338/UCA) |  |
| [**HeteroGenManip: Generalizable Manipulation For Heterogeneous Object Interactions**](https://arxiv.org/abs/2605.10201) | arXiv | 2026-05-11 | ![Star](https://img.shields.io/github/stars/YzmYalier/HeteroGenManip?style=social&label=Star) [GitHub](https://github.com/YzmYalier/HeteroGenManip) |  |
| [**Hydra-DP3: Frequency-Aware Right-Sizing of 3D Diffusion Policies for Visuomotor Control**](https://arxiv.org/abs/2605.01581) | arXiv | 2026-05-02 | - |  |
| [**ReMAP-DP: Reprojected Multi-view Aligned PointMaps for Diffusion Policy**](https://arxiv.org/abs/2603.14977) | arXiv | 2026-03-16 | ![Star](https://img.shields.io/github/stars/ICR-Lab/ReMAP-DP?style=social&label=Star) [GitHub](https://github.com/ICR-Lab/ReMAP-DP) |  |
| [**PocketDP3: Efficient Pocket-Scale 3D Visuomotor Policy**](https://arxiv.org/abs/2601.22018) | arXiv | 2026-01-29 | ![Star](https://img.shields.io/github/stars/jhz1192/PocketDP3?style=social&label=Star) [GitHub](https://github.com/jhz1192/PocketDP3) |  |
| [**ForeDiffusion: Foresight-Conditioned Diffusion Policy via Future View Construction for Robot Manipulation**](https://arxiv.org/abs/2601.12925) | AAAI 2026 | 2026-01-19 | ![Star](https://img.shields.io/github/stars/xwz-z/ForeDiffusion?style=social&label=Star) [GitHub](https://github.com/xwz-z/ForeDiffusion) |  |
| [**Sample from What You See: Visuomotor Policy Learning via Diffusion Bridge with Observation-Embedded Stochastic Differential Equation**](https://arxiv.org/abs/2512.07212) | ICML 2026 | 2025-12-08 | - |  |
| [**Visual-Geometry Diffusion Policy: Robust Generalization via Complementarity-Aware Multimodal Fusion**](https://arxiv.org/abs/2511.22445) | arXiv | 2025-11-27 | - |  |
| [**Kinematics-Aware Diffusion Policy with Consistent 3D Observation and Action Space for Whole-Arm Robotic Manipulation**](https://arxiv.org/abs/2512.17568) | arXiv | 2025-12-19 | [Project](https://kinematics-aware-diffusion-policy.github.io/) |  |
| [**ISS Policy: Scalable Diffusion Policy with Implicit Scene Supervision**](https://arxiv.org/abs/2512.15020) | arXiv | 2025-12-17 | - |  |
| [**CAPE: Context-Aware Diffusion Policy Via Proximal Mode Expansion for Collision Avoidance**](https://arxiv.org/abs/2511.22773) | arXiv | 2025-11-27 | - |  |
| [**Unified Multimodal Diffusion Forcing for Forceful Manipulation**](https://arxiv.org/abs/2511.04812) | arXiv | 2025-11-06 | [Project](https://unified-df.github.io/) |  |
| [**VO-DP: Semantic-Geometric Adaptive Diffusion Policy for Vision-Only Robotic Manipulation**](https://arxiv.org/abs/2510.15530) | arXiv | 2025-10-17 | ![Star](https://img.shields.io/github/stars/D-Robotics-AI-Lab/DRRM?style=social&label=Star) [GitHub](https://github.com/D-Robotics-AI-Lab/DRRM) |  |
| [**VGGT-DP: Generalizable Robot Control via Vision Foundation Models**](https://arxiv.org/abs/2509.18778) | arXiv | 2025-09-23 | - |  |
| [**R3D: Revisiting 3D Policy Learning**](https://arxiv.org/abs/2604.15281) | ICRA 2026 | 2026-04-16 | ![Star](https://img.shields.io/github/stars/Wushr-Lance/R3D-Policy?style=social&label=Star) [GitHub](https://github.com/Wushr-Lance/R3D-Policy) |  |
| [**VolumeDP: Modeling Volumetric Representation for Manipulation Policy Learning**](https://arxiv.org/abs/2603.17720) | IROS 2026 | 2026-03-18 | - |  |
| [**RoTri-Diff: A Spatial Robot-Object Triadic Interaction-Guided Diffusion Model for Bimanual Manipulation**](https://arxiv.org/abs/2603.07165) | ICRA 2026 | 2026-03-07 | [Project](https://rotri-diff.github.io/) |  |
| [**3D Flow Diffusion Policy: Visuomotor Policy Learning via Generating Flow in 3D Space**](https://arxiv.org/abs/2509.18676) | arXiv | 2025-09-23 | [Project](https://sites.google.com/view/3dfdp/home) | |
| [**ADM-DP: Adaptive Dynamic Modality Diffusion Policy through Vision-Tactile-Graph Fusion for Multi-Agent Manipulation**](https://arxiv.org/abs/2602.21622) | ICRA 2026 | 2026-02-25 | [Project](https://enyi-bean.github.io/ADM-DP/) |  |
| [**OmniD: Generalizable Robot Manipulation Policy via Image-Based BEV Representation**](https://arxiv.org/abs/2508.11898) | arXiv | 2025-08-16 | ![Star](https://img.shields.io/github/stars/1mather/omnid?style=social&label=Star) [GitHub](https://github.com/1mather/omnid) |  |
| [**Spatial-Temporal Aware Visuomotor Diffusion Policy Learning**](https://arxiv.org/abs/2507.06710) | ICCV 2025 | 2025-07-09 | [Project](https://zhenyangliu.github.io/DP4/) | |
| [**PRISM: Pointcloud Reintegrated Inference via Segmentation and Cross-attention for Manipulation**](https://arxiv.org/abs/2507.04633) | RA-L 2025 | 2025-07-07 | ![Star](https://img.shields.io/github/stars/czknuaa/PRISM?style=social&label=Star) [GitHub](https://github.com/czknuaa/PRISM) |  |
| [**Block-wise Adaptive Caching for Accelerating Diffusion Policy**](https://arxiv.org/abs/2506.13456) | ICLR 2026 | 2025-06-24 | ![Star](https://img.shields.io/github/stars/ky-ji/BAC?style=social&label=Star) [GitHub](https://github.com/ky-ji/BAC) | |
| [**Canonical Policy: Learning Canonical 3D Representation for Equivariant Policy**](https://arxiv.org/abs/2505.18474) | arXiv | 2025-05-24 | [Project](https://zhangzhiyuanzhang.github.io/cp-website/) | |
| [**GauDP: Reinventing Multi-Agent Collaboration through Gaussian-Image Synergy in Diffusion Policies**](https://arxiv.org/abs/2511.00998) | NeurIPS 2025 | 2025-11-02 | [Project](https://ziyeeee.github.io/gaudp.io/) |  |
| [**3D Equivariant Visuomotor Policy Learning via Spherical Projection**](https://arxiv.org/abs/2505.16969) | NeurIPS 2025 | 2025-05-22 | ![Star](https://img.shields.io/github/stars/BoceHu/ISP?style=social&label=Star) [GitHub](https://github.com/BoceHu/ISP) | |
| [**H<sup>3</sup>DP: Triply-Hierarchical Diffusion Policy for Visuomotor Learning**](https://arxiv.org/abs/2505.07819) | ICLR 2026 | 2025-05-12 | [Project](https://lyy-iiis.github.io/h3dp/) | |
| [**4D Visual Pre-training for Robot Learning**](https://arxiv.org/abs/2508.17230) | ICCV 2025 | 2025-08-24 | ![Star](https://img.shields.io/github/stars/JackHck/FVP?style=social&label=Star) [GitHub](https://github.com/JackHck/FVP) |  |
| [**CodeDiffuser: Attention-Enhanced Diffusion Policy via VLM-Generated Code for Instruction Ambiguity**](https://arxiv.org/abs/2506.16652) | RSS 2025 | 2025-06-19 | ![Star](https://img.shields.io/github/stars/lyttttt3333/CodeDiffuser?style=social&label=Star) [GitHub](https://github.com/lyttttt3333/CodeDiffuser) | |
| [PPI: **Gripper Keypose and Object Pointflow as Interfaces for Bimanual Robotic Manipulation**](https://arxiv.org/abs/2504.17784) | RSS 2025 | 2025-04-24 | ![Star](https://img.shields.io/github/stars/OpenRobotLab/PPI?style=social&label=Star) [GitHub](https://github.com/OpenRobotLab/PPI) |  |
| [**Score and Distribution Matching Policy: Advanced Accelerated Visuomotor Policies via Matched Distillation**](https://arxiv.org/abs/2412.09265) | arXiv | 2024-12-12 | ![Star](https://img.shields.io/github/stars/BofangJia/SDM-Policy?style=social&label=Star) [GitHub](https://github.com/BofangJia/SDM-Policy) | |
| [**AnchorDP3: 3D Affordance Guided Sparse Diffusion Policy for Robotic Manipulation**](https://arxiv.org/abs/2506.19269) | CVPRW 2025 | 2025-06-24 | - | |
| [MBA: **Motion Before Action: Diffusing Object Motion as Manipulation Condition**](https://arxiv.org/abs/2411.09658) | RA-L 2025 | 2024-11-14 | ![Star](https://img.shields.io/github/stars/Selen-Suyue/MBA?style=social&label=Star) [GitHub](https://github.com/Selen-Suyue/MBA) | |
| [**Towards Fusing Point Cloud and Visual Representations for Imitation Learning**](https://arxiv.org/abs/2502.12320) | ICLRW 2025 | 2025-02-17 | ![Star](https://img.shields.io/github/stars/ALRhub/FPVNet?style=social&label=Star) [GitHub](https://github.com/ALRhub/FPVNet) |  |
| [**GravMAD: Grounded Spatial Value Maps Guided Action Diffusion for Generalized 3D Manipulation**](https://arxiv.org/abs/2409.20154) | ICLR 2025 | 2024-09-30 | [Project](https://gravmad.github.io/) |  |
| [**ManiCM: Real-time 3D Diffusion Policy via Consistency Model for Robotic Manipulation**](https://arxiv.org/abs/2406.01586) | arXiv | 2024-06-03 | ![Star](https://img.shields.io/github/stars/ManiCM-fast/ManiCM?style=social&label=Star) [GitHub](https://github.com/ManiCM-fast/ManiCM) |  |
| [**GenDP: 3D Semantic Fields for Category-Level Generalizable Diffusion Policy**](https://arxiv.org/abs/2410.17488) | CoRL 2024 | 2024-10-23 | ![Star](https://img.shields.io/github/stars/WangYixuan12/gendp?style=social&label=Star) [GitHub](https://github.com/WangYixuan12/gendp) |  |
| [**EquiBot: SIM(3)-Equivariant Diffusion Policy for Generalizable and Data Efficient Learning**](https://arxiv.org/abs/2407.01479) | CoRL 2024 | 2024-07-01 | ![Star](https://img.shields.io/github/stars/yjy0625/equibot?style=social&label=Star) [GitHub](https://github.com/yjy0625/equibot) |  |
| [**RISE: 3D Perception Makes Real-World Robot Imitation Simple and Effective**](https://arxiv.org/abs/2404.12281) | IROS 2024 | 2024-04-18 | ![Star](https://img.shields.io/github/stars/rise-policy/rise?style=social&label=Star) [GitHub](https://github.com/rise-policy/rise) | |
| [**3D Diffuser Actor: Policy Diffusion with 3D Scene Representations**](https://arxiv.org/abs/2402.10885) | CoRL 2024 | 2024-02-16 | ![Star](https://img.shields.io/github/stars/nickgkan/3d_diffuser_actor?style=social&label=Star) [GitHub](https://github.com/nickgkan/3d_diffuser_actor) |  |
| [DP3: **3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations**](https://arxiv.org/abs/2403.03954) | RSS 2024 | 2024-03-06 | ![Star](https://img.shields.io/github/stars/YanjieZe/3D-Diffusion-Policy?style=social&label=Star) [GitHub](https://github.com/YanjieZe/3D-Diffusion-Policy) |  |
| [CPM: **Composable Part-Based Manipulation**](https://arxiv.org/abs/2405.05876) | CoRL 2023 | 2024-05-09 | [Project](https://cpmcorl2023.github.io/) | Part-based |
| [**StructDiffusion: Language-Guided Creation of Physically-Valid Structures using Unseen Objects**](https://arxiv.org/abs/2211.04604) | RSS 2023 | 2022-11-08 | ![Star](https://img.shields.io/github/stars/StructDiffusion/StructDiffusion?style=social&label=Star) [GitHub](https://github.com/StructDiffusion/StructDiffusion) |  

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Flow Matching Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [**TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands**](https://arxiv.org/abs/2612.14276) | arXiv | 2026-12-09 | [Project](https://jingliangli.com/TACT/) | |
| [**AngularFM: Flow Matching on Joint Circles for Robot Manipulation**](https://arxiv.org/abs/2611.35721) | arXiv | 2026-11-26 | [Project](https://ttuhamg.github.io/AngularFM/) | |
| [**UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation**](https://arxiv.org/abs/2611.26103) | arXiv | 2026-11-19 | [Project](https://tutuliang904.github.io/UniVEP/) | |
| [**TOPS: Reshaping Flow Source and Transport for Multi-Task Robot Manipulation**](https://arxiv.org/abs/2610.36694) | arXiv | 2026-10-27 | ![Star](https://img.shields.io/github/stars/NTUMARS/TOPS?style=social&label=Star) [GitHub](https://github.com/NTUMARS/TOPS) | |
| [**MOSS: Mode-Oriented Source Shaping for Robot Flow Matching Policies**](https://arxiv.org/abs/2610.22193) | arXiv | 2026-10-15 | [Project](https://mmmmazr.github.io/moss/) | |
| [**Δ Flow Matching for Robot Foundation Models**](https://arxiv.org/abs/2610.15794) | arXiv | 2026-10-11 | ![Star](https://img.shields.io/github/stars/NTUMARS/delta-flow-matching?style=social&label=Star) [GitHub](https://github.com/NTUMARS/delta-flow-matching) | |
| [**Bilinear Flow Policy: Distributional Extrapolation for Goal-Conditioned Visuomotor Imitation**](https://arxiv.org/abs/2610.05765) | arXiv | 2026-10-05 | [Project](https://bilinearflow.netlify.app/) | |
| [**The Gaussian Is Enough: Flow-Matching Priors Do Not Help When Fine-Tuning Large Behavior Models**](https://arxiv.org/abs/2609.27070) | arXiv | 2026-09-22 | ![Star](https://img.shields.io/github/stars/TRI-ML/openpi-priors?style=social&label=Star) [GitHub](https://github.com/TRI-ML/openpi-priors) | |
| [**StructRL: Structured Action-Space Exploration for Flow-Based VLAs**](https://arxiv.org/abs/2608.15139) | arXiv | 2026-08-15 | [Project](https://flyfaerss.github.io/structrl/) | |
| [**RedFlow: Redirect Failure into Action-Level Corrections for Flow-matching VLA Policy**](https://arxiv.org/abs/2607.27782) | arXiv | 2026-07-30 | - | |
| [**VINE: Taming Generative Control Policies for Reinforcement Learning**](https://arxiv.org/abs/2607.10369) | arXiv | 2026-07-11 | [Project](https://agibottech.github.io/vine/) | |
| [**FlowDPG: Deterministic Policy Gradient on Flow Matching Policies for Real-World Manipulation**](https://arxiv.org/abs/2606.22303) | CoRL 2026 | 2026-06-21 | [Project](https://flowdpg.github.io/) | |
| [**Frequency-Aware Flow Matching for Continuous and Consistent Robotic Action Generation**](https://arxiv.org/abs/2606.20135) | arXiv | 2026-06-18 | - | |
| [**Improving Robotic Generalist Policies via Flow Reversal Steering**](https://arxiv.org/abs/2606.13675) | arXiv | 2026-06-11 | [Project](https://flow-reversal-steering.github.io/) | |
| [**MARS Policy: Multimodality Only When It Matters**](https://arxiv.org/abs/2605.29766) | arXiv | 2026-05-28 | [Project](https://lorenzo-0-0.github.io/MARS_Policy/) | |
| [**WarmPrior: Straightening Flow-Matching Policies with Temporal Priors**](https://arxiv.org/abs/2605.13959) | arXiv | 2026-05-13 | [Project](https://sinnnj.github.io/WarmPrior/) | |
| [**Aligning Flow Map Policies with Optimal Q-Guidance**](https://arxiv.org/abs/2605.12416) | arXiv | 2026-05-12 | - | |
| [**Trajectory-Consistent Flow Matching for Robust Visuomotor Policy Learning**](https://arxiv.org/abs/2605.08511) | arXiv | 2026-05-08 | - | |
| [**Generative Control as Optimization: Time Unconditional Flow Matching for Adaptive and Robust Robotic Control**](https://arxiv.org/abs/2603.17834) | ICLRW 2026 | 2026-03-18 | [Project](https://hrh6666.github.io/GeCO/) | |
| [**KoopmanFlow: Spectrally Decoupled Generative Control Policy via Koopman Structural Bias**](https://arxiv.org/abs/2603.13781) | arXiv | 2026-03-14 | - | |
| [**Ada3Drift: Adaptive Training-Time Drifting for One-Step 3D Visuomotor Robotic Manipulation**](https://arxiv.org/abs/2603.11984) | arXiv | 2026-03-12 | - | |
| [**From Flow to One Step: Real-Time Multi-Modal Trajectory Policies via Implicit Maximum Likelihood Estimation-based Distribution Distillation**](https://arxiv.org/abs/2603.09415) | arXiv | 2026-03-10 | - | |
| [**One-Step Flow Policy: Self-Distillation for Fast Visuomotor Policies**](https://arxiv.org/abs/2603.12480) | arXiv | 2026-03-12 | - | |
| [**Latent Policy Steering through One-Step Flow Policies**](https://arxiv.org/abs/2603.05296) | RSS 2026 | 2026-03-05 | ![Star](https://img.shields.io/github/stars/jellyho/LPS?style=social&label=Star) [GitHub](https://github.com/jellyho/LPS) | |
| [**FlowCorrect: Efficient Interactive Correction of Generative Flow Policies for Robotic Manipulation**](https://arxiv.org/abs/2602.22056) | IROS 2026 | 2026-02-25 | - | |
| [**HybridFlow: A Two-Step Generative Policy for Robotic Manipulation**](https://arxiv.org/abs/2602.13718) | arXiv | 2026-02-14 | - | |
| [**Learning Native Continuation for Action Chunking Flow Policies**](https://arxiv.org/abs/2602.12978) | RSS 2026 | 2026-02-13 | [Project](https://lyfeng001.github.io/Legato/) | |
| [**KAN We Flow? Advancing Robotic Manipulation with 3D Flow Matching via KAN & RWKV**](https://arxiv.org/abs/2602.01115) | ICRA 2026 | 2026-02-01 | - | |
| [**Action-to-Action Flow Matching**](https://arxiv.org/abs/2602.07322) | RSS 2026 | 2026-02-07 | ![Star](https://img.shields.io/github/stars/JIAjindou/A2A_Flow_Matching?style=social&label=Star) [GitHub](https://github.com/JIAjindou/A2A_Flow_Matching) | |
| [**CoLA-Flow Policy: Temporally Coherent Imitation Learning via Continuous Latent Action Flow Matching for Robotic Manipulation**](https://arxiv.org/abs/2601.23087) | RA-L 2026 | 2026-01-30 | - | |
| [**OMP: One-step Meanflow Policy with Directional Alignment**](https://arxiv.org/abs/2512.19347) | ICML 2026 | 2025-12-22 | - | |
| [**DiG-Flow: Discrepancy-Guided Flow Matching for Robust VLA Models**](https://arxiv.org/abs/2512.01715) | arXiv | 2025-12-01 | ![Star](https://img.shields.io/github/stars/BeingBeyond/DiG-Flow?style=social&label=Star) [GitHub](https://github.com/BeingBeyond/DiG-Flow) | |
| [**L1 Sample Flow for Efficient Visuomotor Learning**](https://arxiv.org/abs/2511.17898) | arXiv | 2025-11-22 | ![Star](https://img.shields.io/github/stars/THyanNK/L1Flow?style=social&label=Star) [GitHub](https://github.com/THyanNK/L1Flow) | |
| [**SeFA-Policy: Fast and Accurate Visuomotor Policy Learning with Selective Flow Alignment**](https://arxiv.org/abs/2511.08583) | ICRA 2026 | 2025-11-11 | ![Star](https://img.shields.io/github/stars/RongXueZoe/SeFA?style=social&label=Star) [GitHub](https://github.com/RongXueZoe/SeFA) | |
| [**HardFlow: Hard-Constrained Sampling for Flow-Matching Models via Trajectory Optimization**](https://arxiv.org/abs/2511.08425) | ICLRW 2026 | 2025-11-11 | ![Star](https://img.shields.io/github/stars/RongXueZoe/SeFA?style=social&label=Star) [GitHub](https://github.com/RongXueZoe/SeFA) | |
| [**Learning Generalizable Visuomotor Policy through Dynamics-Alignment**](https://arxiv.org/abs/2510.27114) | CoRL 2026 | 2025-10-31 | - | |
| [**ACG: Action Coherence Guidance for Flow-based VLA models**](https://arxiv.org/abs/2510.22201) | ICRA 2026 | 2025-10-25 | ![Star](https://img.shields.io/github/stars/DAVIAN-Robotics/ACG?style=social&label=Star) [GitHub](https://github.com/DAVIAN-Robotics/ACG) | |
| [**COT-FM: Cluster-wise Optimal Transport Flow Matching**](https://arxiv.org/abs/2603.13395) | CVPR 2026 | 2026-03-11 | - | |
| [**DM1: MeanFlow with Dispersive Regularization for 1-Step Robotic Manipulation**](https://arxiv.org/abs/2510.07865) | arXiv | 2025-10-09 | ![Star](https://img.shields.io/github/stars/Guowei-Zou/dm1-release?style=social&label=Star) [GitHub](https://github.com/Guowei-Zou/dm1-release) | |
| [**Warm-Starting Optimization-Based Motion Planning for Robotic Manipulators via Point Cloud-Conditioned Flow Matching**](https://arxiv.org/abs/2510.03460) | arXiv | 2025-10-03 | - | |
| [**Flow with the Force Field: Learning 3D Compliant Flow Matching Policies from Force and Demonstration-Guided Simulation Data**](https://arxiv.org/abs/2510.02738) | ICRA 2026 | 2025-10-03 | [Project](https://flow-with-the-force-field.github.io/webpage/) | |
| [**Dense-Jump Flow Matching with Non-Uniform Time Scheduling for Robotic Policies: Mitigating Multi-Step Inference Degradation**](https://arxiv.org/abs/2509.13574) | ICRA 2026 | 2025-09-16 | ![Star](https://img.shields.io/github/stars/ZidongChen25/Dense-Jump-FlowMatchingPolicy?style=social&label=Star) [GitHub](https://github.com/ZidongChen25/Dense-Jump-FlowMatchingPolicy) | |
| [**Primary-Fine Decoupling for Action Generation in Robotic Imitation**](https://arxiv.org/abs/2602.21684) | ICLR 2026 | 2026-02-25 | ![Star](https://img.shields.io/github/stars/XiaohanLei/PF-DAG?style=social&label=Star) [GitHub](https://github.com/XiaohanLei/PF-DAG) | |
| [**Mean Flow Policy with Instantaneous Velocity Constraint for One-step Action Generation**](https://arxiv.org/abs/2602.13810) | ICLR 2026 | 2026-02-14 | - | |
| [**3D FlowMatch Actor: Unified 3D Policy for Single- and Dual-Arm Manipulation**](https://arxiv.org/abs/2508.11002) | arXiv | 2025-08-14 | ![Star](https://img.shields.io/github/stars/nickgkan/3d_flowmatch_actor?style=social&label=Star) [GitHub](https://github.com/nickgkan/3d_flowmatch_actor) | |
| [**VFP: Variational Flow-Matching Policy for Multi-Modal Robot Manipulation**](https://www.arxiv.org/abs/2508.01622) | ICRA 2026 | 2025-08-03 | [Project](https://sites.google.com/view/varfp/) | |
| [**EfficientFlow: Efficient Equivariant Flow Policy Learning for Embodied AI**](https://arxiv.org/abs/2512.02020) | AAAI 2026 | 2025-12-01 | ![Star](https://img.shields.io/github/stars/chang-jl/EfficientFlow?style=social&label=Star) [GitHub](https://github.com/chang-jl/EfficientFlow) | |
| [**H-RDT: Human Manipulation Enhanced Bimanual Robotic Manipulation**](https://www.arxiv.org/abs/2507.23523) | AAAI 2026 | 2025-07-31 | ![Star](https://img.shields.io/github/stars/HongzheBi/H_RDT?style=social&label=Star) [GitHub](https://github.com/HongzheBi/H_RDT) |  |
| [**MP1: Mean Flow Tames Policy Learning in 1-step for Robotic Manipulation**](https://arxiv.org/abs/2507.10543) | AAAI 2026 | 2025-07-14 | ![Star](https://img.shields.io/github/stars/LogSSim/MP1?style=social&label=Star) [GitHub](https://github.com/LogSSim/MP1) | |
| [**Streaming Flow Policy: Simplifying diffusion flow-matching policies by treating action trajectories as flow trajectories**](https://arxiv.org/abs/2505.21851) | CoRL 2025 | 2025-05-28 | [Project](https://siddancha.github.io/streaming-flow-policy/) | |
| [**ManiFlow: A General Robot Manipulation Policy via Consistency Flow Training**](https://arxiv.org/abs/2509.01819) | CoRL 2025 | 2025-09-16 | ![Star](https://img.shields.io/github/stars/geyan21/ManiFlow_Policy?style=social&label=Star) [GitHub](https://github.com/geyan21/ManiFlow_Policy) | |
| [**FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Action Flow Policies**](https://arxiv.org/abs/2509.04996) | CoRL 2025 | 2025-09-05 | ![Star](https://img.shields.io/github/stars/intuitive-robots/flower_vla_calvin?style=social&label=Star) [GitHub](https://github.com/intuitive-robots/flower_vla_calvin) |  |
| [**GenFlowRL: Shaping Rewards with Generative Object-Centric Flow in Visual Reinforcement Learning**](https://arxiv.org/abs/2508.11049) | ICCV 2025 | 2025-08-14 | [Project](https://colinyu1.github.io/genflowrl/) |  |
| [**FlowRAM: Grounding Flow Matching Policy with Region-Aware Mamba Framework for Robotic Manipulation**](https://arxiv.org/abs/2506.16201) | CVPR 2025 | 2025-06-19 | - |  |
| [**X-IL: Exploring the Design Space of Imitation Learning Policies**](https://arxiv.org/abs/2502.12330) | ICLRW 2025 | 2025-02-17 | ![Star](https://img.shields.io/github/stars/ALRhub/X_IL?style=social&label=Star) [GitHub](https://github.com/ALRhub/X_IL) |  |
| [**Affordance-based Robot Manipulation with Flow Matching**](https://arxiv.org/abs/2409.01083) | arXiv | 2024-09-02 | ![Star](https://img.shields.io/github/stars/HRI-EU/flow_matching?style=social&label=Star) [GitHub](https://github.com/HRI-EU/flow_matching) | |
| [**FlowPolicy: Enabling Fast and Robust 3D Flow-based Policy via Consistency Flow Matching for Robot Manipulation**](https://arxiv.org/abs/2412.04987) | AAAI 2025 | 2024-12-06 | ![Star](https://img.shields.io/github/stars/zql-kk/FlowPolicy?style=social&label=Star) [GitHub](https://github.com/zql-kk/FlowPolicy) | |
| [**Robot Manipulation with Flow Matching**](https://arxiv.org/abs/2507.10543) | AAAI 2026 | 2024-10-29 | ![Star](https://img.shields.io/github/stars/HRI-EU/flow_matching?style=social&label=Star) [GitHub](https://github.com/HRI-EU/flow_matching) | |
| [PointFlowMatch: **Learning Robotic Manipulation Policies from Point Clouds with Conditional Flow Matching**](https://arxiv.org/abs/2409.07343) | CoRL 2024 | 2024-09-11 | ![Star](https://img.shields.io/github/stars/robot-learning-freiburg/PointFlowMatch?style=social&label=Star) [GitHub](https://github.com/robot-learning-freiburg/PointFlowMatch) |  |
| [**AdaFlow: Imitation Learning with Variance-Adaptive Flow-Based Policies**](https://arxiv.org/abs/2402.04292) | NeurIPS 2024 | 2024-02-06 | - |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Normalizing Flow Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**RoMAN-Flow: Taming Autoregressive Normalizing Flows for Offline Reinforcement Learning in Robotic Manipulation**](https://arxiv.org/abs/2608.20208) | arXiv | 2026-08-20 | ![Star](https://img.shields.io/github/stars/konnyaku28/RoMAN-Flow?style=social&label=Star) [GitHub](https://github.com/konnyaku28/RoMAN-Flow) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Mamba-based Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**SUREFlow: State-space Uncertainty-aware REsidual Flow Matching for Robust Robot Manipulation**](https://arxiv.org/abs/2607.10504) | IROS 2026 | 2026-07-11 | ![Star](https://img.shields.io/github/stars/tanvirnwu/SUREFlow_IROS_2026?style=social&label=Star) [GitHub](https://github.com/tanvirnwu/SUREFlow_IROS_2026) | |
| [**RoboSSM: Scalable In-context Imitation Learning via State-Space Models**](https://arxiv.org/abs/2509.19658) | IROS 2026 | 2025-09-24 | ![Star](https://img.shields.io/github/stars/youngjuY/RoboSSM?style=social&label=Star) [GitHub](https://github.com/youngjuY/RoboSSM) | |
| [**MTIL: Encoding Full History with Mamba for Temporal Imitation Learning**](https://arxiv.org/abs/2505.12410) | RA-L 2025 | 2025-05-18 | ![Star](https://img.shields.io/github/stars/yulinzhouZYL/MTIL?style=social&label=Star) [GitHub](https://github.com/yulinzhouZYL/MTIL) | |
| [**FlowRAM: Grounding Flow Matching Policy with Region-Aware Mamba Framework for Robotic Manipulation**](https://arxiv.org/abs/2506.16201) | CVPR 2025 | 2025-06-19 | - |  |
| [**Mamba as a Motion Encoder for Robotic Imitation Learning**](https://arxiv.org/abs/2409.02636) | IEEE Access 2025 | 2024-09-04 | - | |
| [**RoboMamba: Multimodal State Space Model for Efficient Robot Reasoning and Manipulation**](https://arxiv.org/abs/2406.04339) | NeurIPS 2024 | 2024-06-06 | ![Star](https://img.shields.io/github/stars/lmzpai/roboMamba?style=social&label=Star) [GitHub](https://github.com/lmzpai/roboMamba) |  |
| [**MaIL: Improving Imitation Learning with Mamba**](https://arxiv.org/abs/2406.08234) | CoRL 2024 | 2024-06-12 | ![Star](https://img.shields.io/github/stars/ALRhub/MaIL?style=social&label=Star) [GitHub](https://github.com/ALRhub/MaIL) | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### SNN-based Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**SpikeWAM: Spike-Based World Action Model**](https://arxiv.org/abs/2612.09558) | arXiv | 2026-12-06 | - | |
| [**SpikeFlowVLA: Vision-Language-Action Modeling with Logic-Gated Spiking Flow Matching**](https://arxiv.org/pdf/2612.00997) | arXiv | 2026-12-01 | - | |
| [**Spiking World-Action Models for Robotic Manipulation**](https://arxiv.org/abs/2611.30041) | arXiv | 2026-11-23 | ![Star](https://img.shields.io/github/stars/wxqnl/SpikingWAM?style=social&label=Star) [GitHub](https://github.com/wxqnl/SpikingWAM) | |
| [**Spike-driven Vision-Language-Action Model**](https://arxiv.org/abs/2609.39514) | arXiv | 2026-09-30 | - | |
| [**DS-VLA: A Dendritic-inspired Vision-Language-Action Model for Robust Action Control**](https://arxiv.org/abs/2609.32253) | arXiv | 2026-09-26 | ![Star](https://img.shields.io/github/stars/ASTAR123/DS-VLA?style=social&label=Star) [GitHub](https://github.com/ASTAR123/DS-VLA) | |
| [**NeuroVLA: A Brain-inspired Embodied Intelligence for Fluid and Fast Reflexive Robotics Control**](https://arxiv.org/abs/2601.14628) | arXiv | 2026-01-21 | - | |
| [**SINRL: Socially Integrated Navigation with Reinforcement Learning using Spiking Neural Networks**](https://arxiv.org/abs/2512.07266) | RA-L 2025 | 2025-12-08 | ![Star](https://img.shields.io/github/stars/ZainZh/PRISM?style=social&label=Star) [GitHub](https://github.com/ZainZh/PRISM) | |
| [**Population-Coded Spiking Neural Networks for High-Dimensional Robotic Control**](https://arxiv.org/abs/2510.10516) | arXiv | 2025-10-12 | - | |
| [**Fully Spiking Actor-Critic Neural Network for Robotic Manipulation**](https://arxiv.org/abs/2508.12038) | arXiv | 2025-08-16 | - | |
| [**Multimodal Spiking Neural Network for Space Robotic Manipulation**](https://arxiv.org/abs/2508.07287) | arXiv | 2025-08-10 | ![Star](https://img.shields.io/github/stars/mazpie/redundancy-action-spaces?style=social&label=Star) [GitHub](https://github.com/mazpie/redundancy-action-spaces) | |
| [STMDP: **Brain-inspired Action Generation with Spiking Transformer Diffusion Policy Model**](https://arxiv.org/abs/2411.09953) | BICS 2024 | 2024-11-15 | - | |
| [**SDP: Spiking Diffusion Policy for Robotic Manipulation with Learnable Channel-Wise Membrane Thresholds**](https://arxiv.org/abs/2409.11195) | PRCV 2025 | 2024-09-17 | - | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Frequency-based Policy
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**SOAR: temporal Structure-guided One-step Action generation for Robotic manipulation**](https://arxiv.org/abs/2611.30363) | arXiv | 2026-11-23 | - |
| [**From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models**](https://arxiv.org/abs/2611.14365) | arXiv | 2026-11-10 | ![Star](https://img.shields.io/github/stars/showlab/MetaWAM?style=social&label=Star) [GitHub](https://github.com/showlab/MetaWAM) |
| [**Frequency-Guided Action Diffusion via Sub-Frequency Manifold Traversal**](https://arxiv.org/abs/2605.27919) | arXiv | 2026-05-27 | ![Star](https://img.shields.io/github/stars/HenryWJL/fgo?style=social&label=Star) [GitHub](https://github.com/HenryWJL/fgo) |
| [**ManipForce: Force-Guided Policy Learning with Frequency-Aware Representation for Contact-Rich Manipulation**](https://arxiv.org/abs/2509.19047) | ICRA 2026 | 2025-09-23 | [Project](https://sites.google.com/view/manipforce) |
| [**FEWT: Improving Humanoid Robot Perception with Frequency-Enhanced Wavelet-based Transformers**](https://arxiv.org/abs/2509.11109) | arXiv | 2025-09-14 | - |
| [**Wavelet Policy: Lifting Scheme for Policy Learning in Long-Horizon Tasks**](https://arxiv.org/abs/2507.04331) | ICCV 2025 | 2025-07-06 | - | |
| [**FreqPolicy: Efficient Flow-based Visuomotor Policy via Frequency Consistency**](https://arxiv.org/abs/2506.08822) | NeurIPS 2025 | 2025-06-10 | - | |
| [**FreqPolicy: Frequency Autoregressive Visuomotor Policy with Continuous Tokens**](https://arxiv.org/abs/2506.01583) | NeurIPS 2025 | 2025-06-02 | - | |
| [**Fourier Transporter: Bi-Equivariant Robotic Manipulation in 3D**](https://arxiv.org/abs/2401.12046) | ICLR 2024 | 2024-01-22 | - |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

### Other Policies
<!-- |  Title  |   Venue  |   Date   |   Code   |   Notes  |
|:--------|:--------:|:--------:|:--------:|:--------:| -->
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| _Action Tokenizer_ |
| [**Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment**](https://arxiv.org/abs/2612.01879) | arXiv | 2026-12-01 | - | |
| [**Value-Preserving Action Quantization**](https://arxiv.org/abs/2610.17252) | arXiv | 2026-10-12 | - | |
| [**Beyond Reconstruction: What Matters in Action Tokenization for Robot Policies?**](https://arxiv.org/abs/2610.09170) | arXiv | 2026-10-06 | - | |
| [**TOAST: Stochastic Robot Action Tokenization for Autoregressive Vision-Language-Action Models**](https://arxiv.org/abs/2610.00899) | arXiv | 2026-10-01 | ![Star](https://img.shields.io/github/stars/aistairc/toast?style=social&label=Star) [GitHub](https://github.com/aistairc/toast) | |
| [**ActionPiece: Rethinking Action Tokenization for Autoregressive Vision-Language-Action Models**](https://arxiv.org/abs/2609.18487) | arXiv | 2026-09-16 | ![Star](https://img.shields.io/github/stars/DeepCybo-PhysAI/ActionPiece?style=social&label=Star) [GitHub](https://github.com/DeepCybo-PhysAI/ActionPiece) | |
| [**Lost in Reconstruction: Aligning Action Representations with Language in Vision-Language-Action Models**](https://arxiv.org/abs/2608.10484) | arXiv | 2026-08-11 | - | |
| [**Hermite Curves as Trajectory Priors for Vision-Language-Action Models**](https://arxiv.org/abs/2608.01265) | arXiv | 2026-08-02 | ![Star](https://img.shields.io/github/stars/aopolin-lv/Hermite-VLA?style=social&label=Star) [GitHub](https://github.com/aopolin-lv/Hermite-VLA) | |
| [**B-spline Policy: Accelerating Manipulation Policies via B-spline Action Representations**](https://arxiv.org/abs/2607.09648) | arXiv | 2026-07-10 | ![Star](https://img.shields.io/github/stars/B-spline-policy/bspline-policy?style=social&label=Star) [GitHub](https://github.com/B-spline-policy/bspline-policy) | |
| [**Learning Action Priors for Cross-embodiment Robot Manipulation**](https://arxiv.org/abs/2606.26095) | arXiv | 2026-06-24 | - | |
| [**NAC: Neural Action Codec for Vision-Language-Action Models**](https://arxiv.org/abs/2606.21372) | arXiv | 2026-06-19 | - | |
| [**Spline Policy: A Structured Representation for Robot Policies**](https://arxiv.org/abs/2606.07386) | arXiv | 2026-06-05 | - | |
| [**Wall-OSS-0.5 Technical Report**](https://arxiv.org/abs/2605.30877) | arXiv | 2026-05-29 | ![Star](https://img.shields.io/github/stars/X-Square-Robot/wall-x?style=social&label=Star) [GitHub](https://github.com/X-Square-Robot/wall-x) | |
| [**ActionUNet: Improving Robustness of VLA Models with Efficient Multi-scale Fine-tuning**](https://arxiv.org/abs/2609.34982) | NeurIPS 2026 | 2026-09-28 | ![Star](https://img.shields.io/github/stars/Di-Zhu123/ActionUNet?style=social&label=Star) [GitHub](https://github.com/Di-Zhu123/ActionUNet) | |
| [**M2Tok: Multi-head Multi-codebook Discrete Action Tokenization for Vision-Language-Action Models**](https://arxiv.org/abs/2609.18259) | ECCV 2026 | 2026-09-16 | ![Star](https://img.shields.io/github/stars/cpaaax/M2Tok?style=social&label=Star) [GitHub](https://github.com/cpaaax/M2Tok) | |
| [**Neural Implicit Action Fields: From Discrete Waypoints to Continuous Functions for Vision-Language-Action Models**](https://arxiv.org/abs/2603.01766) | ICML 2026 | 2026-03-02 | - | |
| [**ActionCodec: What Makes for Good Action Tokenizers**](https://arxiv.org/abs/2602.15397) | arXiv | 2026-02-17 | - |  |
| [**Mimic Intent, Not Just Trajectories**](https://arxiv.org/abs/2602.08602) | arXiv | 2026-02-09 | - |  |
| [**The Lie We Tell: Correcting the Euclidean Fallacy in Vision Language Action Policies via Score Matching on Tangent Space**](https://arxiv.org/abs/2606.01847) | ICML 2026 | 2026-06-01 | - | |
| [**Learning High-Frequency Continuous Action Chunks in Latent Space**](https://arxiv.org/abs/2605.24931) | ICML 2026 | 2026-05-24 | ![Star](https://img.shields.io/github/stars/tars-robotics/RTR?style=social&label=Star) [GitHub](https://github.com/tars-robotics/RTR) | |
| [**OAT: Ordered Action Tokenization**](https://arxiv.org/abs/2602.04215) | arXiv | 2026-02-04 | ![Star](https://img.shields.io/github/stars/Chaoqi-LIU/oat?style=social&label=Star) [GitHub](https://github.com/Chaoqi-LIU/oat) |  |
| [**ABPolicy: Asynchronous B-Spline Flow Policy for Real-Time and Smooth Robotic Manipulation**](https://arxiv.org/abs/2602.23901) | ICRA 2026 | 2026-02-27 | ![Star](https://img.shields.io/github/stars/teee000/ABPolicy-code?style=social&label=Star) [GitHub](https://github.com/teee000/ABPolicy-code) |  |
| [**FAST: Efficient Action Tokenization for Vision-Language-Action Models**](https://arxiv.org/abs/2501.09747) | RSS 2025 | 2025-01-16 | [Project](https://www.pi.website/research/fast) |  |
| _Drift-based Policy_ |
| [**Implicit Drifting Policy: One-Step Action Generation via Conditional Expert Geometry**](https://arxiv.org/abs/2606.01098) | arXiv | 2026-05-31 | [Project](https://implicit-drifting-policy.github.io/) | |
| [**Drift-Based Policy Optimization: Native One-Step Policy Learning for Online Robot Control**](https://arxiv.org/abs/2604.03540) | MM 2026 | 2026-04-04 | ![Star](https://img.shields.io/github/stars/YuxuanGao0822/DBPO?style=social&label=Star) [GitHub](https://github.com/YuxuanGao0822/DBPO) | |
| _ODE Policy_ |
| [**Dynamics-Supervised Continuous Action Learning**](https://arxiv.org/abs/2612.14443) | arXiv | 2026-12-09 | ![Star](https://img.shields.io/github/stars/Wang-qishen/DSAL?style=social&label=Star) [GitHub](https://github.com/Wang-qishen/DSAL) | |
| [**ODEAction: From Predicting Chunks to Evolving Actions**](https://arxiv.org/abs/2611.09672) | arXiv | 2026-11-06 | - | |
| [**ODE Policy: Robot Learning via Action Dynamics, Not Actions**](https://arxiv.org/abs/2611.01729) | arXiv | 2026-11-01 | ![Star](https://img.shields.io/github/stars/NTUMARS/ODE-POLICY?style=social&label=Star) [GitHub](https://github.com/NTUMARS/ODE-POLICY) | |
| _LLM-based Policy_ |
| [**An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond**](https://arxiv.org/abs/2609.24170) | arXiv | 2026-09-21 | ![Star](https://img.shields.io/github/stars/RoboProbe/RoboProbe?style=social&label=Star) [GitHub](https://github.com/RoboProbe/RoboProbe) | |
| [**Navigating the Clutter: Waypoint-Based Bi-Level Planning for Multi-Robot Systems**](https://arxiv.org/abs/2604.21138) | arXiv | 2026-04-22 | ![Star](https://img.shields.io/github/stars/UCSB-NLP-Chang/navigate-cluster?style=social&label=Star) [GitHub](https://github.com/UCSB-NLP-Chang/navigate-cluster) | |
| [**Bimanual Robot Manipulation via Multi-Agent In-Context Learning**](https://arxiv.org/abs/2604.20348) | CoRL 2026 | 2026-04-22 | - | |
| [**Semantic World Models**](https://arxiv.org/abs/2510.19818) | arXiv | 2025-10-22 | [Project](https://weirdlabuw.github.io/swm/) | |
| _Energy-based Policy_ |
| [**EBT-Policy: Energy Unlocks Emergent Physical Reasoning Capabilities**](https://arxiv.org/abs/2510.27545) | arXiv | 2025-10-31 | - | |
| _Kinematics-based Policy_ |
| [**Rodrigues Network for Learning Robot Actions**](https://arxiv.org/abs/2506.02618) | ICLR 2026 | 2025-06-03 | - | |
| _Model-agnostic_ |
| [**Multi-Modal Manipulation via Multi-Modal Policy Consensus**](https://arxiv.org/abs/2509.23468) | arXiv | 2025-09-27 | - | |
| [**No Need for Real 3D: Fusing 2D Vision with Pseudo 3D Representations for Robotic Manipulation Learning**](https://arxiv.org/abs/2509.16532) | arXiv | 2025-09-20 | - | |
| [**Improving Robotic Manipulation with Efficient Geometry-Aware Vision Encoder**](https://arxiv.org/abs/2509.15880) | IROS 2026 | 2025-09-19 | ![Star](https://img.shields.io/github/stars/andvg3/eVGGT?style=social&label=Star) [GitHub](https://github.com/andvg3/eVGGT) | |
| [**Compose Your Policies! Improving Diffusion-based or Flow-based Robot Policies via Test-time Distribution-level Composition**](https://arxiv.org/abs/2510.01068) | ICLR 2026 | 2025-10-01 | ![Star](https://img.shields.io/github/stars/SageCao1125/GPC?style=social&label=Star) [GitHub](https://github.com/SageCao1125/GPC) | |
| [**MSG: Multi-Stream Generative Policies for Sample-Efficient Robotic Manipulation**](https://arxiv.org/abs/2509.24956) | arXiv | 2025-09-29 | [Project](https://msg.cs.uni-freiburg.de/) | |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>


### Trajectory Generation Policies
|  Title  |   Venue  |   Date   |   Code   | 
|:--------|:--------:|:--------:|:--------:|
| [**NeurRAFT: Robot Motion Planning via Anchor-Level Flow Matching with Clearance-Aware Preference Tuning**](https://arxiv.org/abs/2608.24026) | arXiv | 2026-08-25 | [Project](https://neurraft.github.io/) |  |
| [**Sparse Compositional Flow Matching by geometric assembly from motion primitives**](https://arxiv.org/abs/2605.23341) | arXiv | 2026-05-22 | - |  |
| [**Spatially Prompted Visual Trajectory Prediction for Egocentric Manipulation**](https://arxiv.org/abs/2605.20085) | arXiv | 2026-05-19 | - |  |
| [**Reactive Motion Generation via Phase-varying Neural Potential Functions**](https://arxiv.org/abs/2604.26450) | RA-L 2026 | 2026-04-29 | - |  |
| [**Flow Motion Policy: Manipulator Motion Planning with Flow Matching Models**](https://arxiv.org/abs/2604.07084) | arXiv | 2026-04-08 | - |  |
| [Elastic-DS: **Task Generalization with Stability Guarantees via Elastic Dynamical System Motion Policies**](https://arxiv.org/abs/2309.01884) | CoRL 2023 | 2023-09-05 | ![Star](https://img.shields.io/github/stars/tonylitianyu/Elastic-DS?style=social&label=Star) [GitHub](https://github.com/tonylitianyu/Elastic-DS) | IL, LfD, Motion |
| [**LATTE: LAnguage Trajectory TransformEr**](https://arxiv.org/abs/2208.02918) | ICRA 2023 | 2022-08-04 | ![Star](https://img.shields.io/github/stars/arthurfenderbucker/LaTTe-Language-Trajectory-TransformEr?style=social&label=Star) [GitHub](https://github.com/arthurfenderbucker/LaTTe-Language-Trajectory-TransformEr) |  |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>