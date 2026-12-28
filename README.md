# Awesome Robot Sim-to-Real Transfer

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robosim2real/).

A curated guide to robot simulation-to-reality transfer, system identification, domain randomization, adaptation and transfer evaluation.

**24 curated projects and resources.** [OpenR2S review, December 28, 2026](reviews/2026-12-28.md). AXIS study checked **2026-12-24**. Original source review **2026-12-17**. Read the [project reviews and findings](reviews/2026-12-17.md), with [exact source revisions](reviews/sources.json). See the [research expansion](reviews/2026-12-17-round-2.md) for additional project reviews.

Entries identify the actual bridge between simulation and a physical robot. Training in a simulator, agreement between two simulators, and success on hardware are different evidence. Real-to-sim fitting and real-robot adaptation are included as supporting routes; generic simulators are indexed in RoboSim.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [System identification and paired workflows](#system-identification-and-paired-workflows)
- [Locomotion and whole-body transfer](#locomotion-and-whole-body-transfer)
- [Manipulation variation and transfer](#manipulation-variation-and-transfer)
- [Real-robot adaptation](#real-robot-adaptation)
- [Evaluation and supporting learning tools](#evaluation-and-supporting-learning-tools)
- [Policy export and hardware handoff](#policy-export-and-hardware-handoff)
- [Resources with noncommercial terms](#resources-with-noncommercial-terms)
- [Training components and incomplete transfer routes](#training-components-and-incomplete-transfer-routes)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## System identification and paired workflows

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [IDTD](https://github.com/jsw7460/IDTD) | Active command-trajectory design using conditional information to improve system-identification observability. | Identification/exploration scripts, robot-specific examples and a separate SimForge/JaxRLWorld dependency. [MIT source](https://github.com/jsw7460/IDTD/blob/b47eed10adb4ea3d1987fc4211a9251f5de18ea6/LICENSE). |
| [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) | Robot environments and hardware workflows including system identification and sim-to-real deployment. | Current default branch uses reaf-sim/MuJoCo workflows; distinguish it from the original RSS 2025 JAX/MJX release and pin a compatible revision. [Apache-2.0 code](https://github.com/google-deepmind/mujoco_playground/blob/ed49b250021e827ef1bb296e66df6b1e80b2794f/LICENSE). |
| [MuJoCo system identification](https://github.com/google-deepmind/mujoco) | Fits simulation parameters to recorded control and sensor trajectories using the Python sysid toolbox. | See the [toolbox guide](https://github.com/google-deepmind/mujoco/blob/main/python/mujoco/sysid/README.md); requires informative recordings, model parameter bounds and held-out validation. [Apache-2.0 code](https://github.com/google-deepmind/mujoco/blob/a70895902daf237c6bb97192674d4b447a0beb3d/LICENSE). |
| [OpenR2S](https://github.com/Logos-Robotics/OpenR2S) | Fits object motion or deformation from recorded interactions and checks predictions on a separate recording. | [CPU example](https://github.com/Logos-Robotics/OpenR2S/blob/main/README_EN.md) with trajectory and error exports. [Apache-2.0 code](https://github.com/Logos-Robotics/OpenR2S/blob/5318e20e2e81e40d23703f4fc85fcc6a6a2c987a/LICENSE). |
| [PACE](https://github.com/leggedrobotics/pace-sim2real) | Data-driven actuator/joint identification with evolutionary parameter optimization for legged-robot transfer. | Isaac Lab-oriented fitting and integration tools; README declares Apache-2.0 while a root license file was not confirmed. [Source terms; root file unconfirmed](https://github.com/leggedrobotics/pace-sim2real/blob/7ad0f45db5ed01103543ddc25a812fef61a998ab/LICENSE). |
| [Residual physics for soft robots](https://github.com/srl-ethz/residual_physics_sim2real) | Learned residual dynamics added to a physical soft-body model for sim-to-real prediction. | Beam and soft-arm experiment implementations, data/plot paths and a modified DiffPD codebase; legacy build requirements apply. [MIT source notice](https://github.com/srl-ethz/residual_physics_sim2real/blob/21b28c5a87f82a61aa297725b98cfe547907e7cf/LICENSE). |
| [SPI-Active](https://github.com/LeCAR-Lab/SPI-Active) | Sampling-based system identification using active exploration for legged-robot physical parameters. | Go2-focused identification/exploration code and downstream-task instructions; dataset replay and sim-to-real release items remain roadmap entries. [Source terms](https://github.com/LeCAR-Lab/SPI-Active); a root license file was not confirmed. |

## Locomotion and whole-body transfer

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [ASAP](https://github.com/LeCAR-Lab/ASAP) | Humanoid motion learning with real-world residual alignment to reduce the dynamics gap. | Training and deployment instructions; motion sources, selected simulator, robot hardware and SDKs have separate dependencies. [MIT code](https://github.com/LeCAR-Lab/ASAP/blob/df5320cc47dd8cad97961bdfabfe402dd62ad999/LICENSE). |
| [BeyondMimic training](https://github.com/HybridRobotics/whole_body_tracking) | Motion-tracking training framework for humanoid whole-body control with a separate deployment controller. | Isaac Lab-based training and motion-data preparation; physical execution is delegated to motion_tracking_controller. [MIT source](https://github.com/HybridRobotics/whole_body_tracking/blob/9db915838b17785c6fec90c91fe80b95b147e1bd/LICENCE). |
| [DLS basic locomotion Isaac Lab](https://github.com/iit-DLSLab/basic-locomotion-isaaclab) | Quadruped locomotion stack with MuJoCo playback, parameter identification and ROS 2 hardware deployment routes. | Separate training/deployment guides and estimator/robot-communication dependencies; some listed features are explicitly untested. [BSD-3-Clause source](https://github.com/iit-DLSLab/basic-locomotion-isaaclab/blob/1f0e2245f33d0247494fb8b7e7c017bc4db9d7df/LICENSE). |
| [legged_gym](https://github.com/leggedrobotics/legged_gym) | Legged-robot environments with actuator modeling, physical randomization and observation noise for transfer. | Historical Isaac Gym-based workflow; the README points to Isaac Lab for newer work. Match the documented legacy dependencies. [BSD-3-Clause code](https://github.com/leggedrobotics/legged_gym/blob/8fa29acc6fd1910c3d9659eef6310bdd301cde0a/LICENSE). |
| [Rapid locomotion RL](https://github.com/Improbable-AI/rapid-locomotion-rl) | Legged locomotion training implementation for rapid policy learning with randomized physical conditions. | Training/configuration code and pretrained run paths built on legacy Isaac Gym, legged_gym and RSL-RL. [MIT source; inherited notices apply](https://github.com/Improbable-AI/rapid-locomotion-rl/blob/f5143ef940e934849c00284e34caf164d6ce7b6e/LICENSE). |
| [Unitree RL Gym](https://github.com/unitreerobotics/unitree_rl_gym) | Unitree policy training with MuJoCo playback and physical deployment examples. | Robot-specific configurations and SDK deployment; sim-to-sim playback is a separate check from physical performance. [BSD-3-Clause code](https://github.com/unitreerobotics/unitree_rl_gym/blob/276801e46c5d433564f24658bac64f254b7d2d4b/LICENSE). |
| [Walk These Ways](https://github.com/Improbable-AI/walk-these-ways) | Go1 locomotion training and deployment with behavior-conditioned policies and domain randomization. | Training code, pretrained checkpoint paths and Go1 Edu deployment utilities using a specific Unitree SDK. [MIT source; inherited components apply](https://github.com/Improbable-AI/walk-these-ways/blob/0e7236bdc81ce855cbe3d70345a7899452bdeb1c/LICENSE). |

## Manipulation variation and transfer

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [AXIS Robotics · demonstration selection](https://axisrobotics.ai/) | A physical Franka Research 3 study compares training on ten real demonstrations per task with adding selected, random or all simulated demonstrations. | [Company study](https://axisrobotics.ai/blogs/blog/the-value-of-simulation-data-for-real-world-robot-learning-an-empirical-study), three tasks and 40 trials per standard condition per task. The Peg advantage under changed lighting was inconclusive. No reuse terms for the experimental runs were identified. |
| [LEAP Hand Isaac Lab](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab) | In-hand reorientation training paired with LEAP Hand deployment scripts. | A particular hand revision, cube and one-axis task are documented; README declares MIT but no root license was confirmed. [Upstream terms](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab); root license not confirmed. |
| [robosuite](https://github.com/ARISE-Initiative/robosuite) | Manipulation environments with controller configurations and domain-randomization wrappers. | Simulation tooling; changing visuals or dynamics does not itself establish real-robot transfer. Assets retain their own terms. [MIT code](https://github.com/ARISE-Initiative/robosuite/blob/5ce6643f3092639d08f7b0f90ed1c6a84f50552c/LICENSE). |

The [Datum-4B transfer study](https://github.com/RoboGoGoGo/RoboVLA/blob/fbbf06c8399010d8e7a7b2bde5a1f1545e1b2211/reviews/2026-12-22.md) illustrates what zero-shot transfer can involve. The team calibrated the wrist camera and translated commands from a simulated Franka to a different physical arm. Without further training, each checkpoint placed the requested object in a basket in [15 of 20 trials](https://arxiv.org/abs/2612.35146v1).

## Real-robot adaptation

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [HIL-SERL](https://github.com/rail-berkeley/hil-serl) | Physical robot reinforcement learning using demonstrations and human corrections. | Real-robot adaptation support rather than a simulation-only transfer claim; controller infrastructure, intervention devices and task reward definitions require setup. [Apache-2.0 code](https://github.com/rail-berkeley/hil-serl/blob/c32939bccb65f3b8c43a9f9add3d322d4ab0264a/LICENSE). |

## Evaluation and supporting learning tools

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [RSL-RL](https://github.com/leggedrobotics/rsl_rl) | GPU-oriented robot reinforcement-learning implementation used in simulation training stacks. | Learner code; environment randomization, robot dynamics and physical deployment belong to the surrounding integration. [BSD-3-Clause code](https://github.com/leggedrobotics/rsl_rl/blob/026172b0812488f79a937e567e883195624e36ff/LICENSE). |
| [SimplerEnv](https://github.com/simpler-env/SimplerEnv) | Simulation-based manipulation-policy evaluation matched to selected real-robot setups. | Evaluation environments and checkpoint guidance; simulation-to-real agreement is setup-specific and does not prove transfer for another robot. [MIT code](https://github.com/simpler-env/SimplerEnv/blob/eddb5690749a1e34267807c0f7b5eede323918d7/LICENSE). |

## Policy export and hardware handoff

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [BeyondMimic motion tracking controller](https://github.com/HybridRobotics/motion_tracking_controller) | Controller and runtime integration for executing compatible whole-body motion-tracking policies. | Separate deployment repository and robot/policy configuration; matching export and controller interfaces is required. [MIT source](https://github.com/HybridRobotics/motion_tracking_controller/blob/742924f1e119dc98995dfe2daf99ae84d020f512/LICENCE). |

## Resources with noncommercial terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Extreme Parkour](https://github.com/chengxuxin/extreme-parkour) | Legged parkour training, policy distillation and deployment-export workflow. | Legacy Isaac Gym-based teacher/student training and export scripts; source uses noncommercial terms. [CC BY-NC 4.0](https://github.com/chengxuxin/extreme-parkour/blob/d2ffe27ba59a3229fad22a9fc94c38010bb1f519/LICENSE). |
| [OmniH2O / human2humanoid](https://github.com/LeCAR-Lab/human2humanoid) | Humanoid motion imitation and teleoperation training with separate privileged and deployable observation variants. | Legacy training/configuration and deployment-related instructions; README states CC BY-NC 4.0 with inherited environment/learner terms. [Source terms](https://github.com/LeCAR-Lab/human2humanoid); a root license file was not confirmed. |

## Training components and incomplete transfer routes

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [HumanoidVerse](https://github.com/LeCAR-Lab/humanoidverse) | Modular humanoid learning stack separating simulators, tasks and algorithms. | Multi-simulator training/evaluation code; the inspected roadmap still lists sim-to-sim/sim-to-real pipelines as pending. [MIT source](https://github.com/LeCAR-Lab/humanoidverse/blob/101492b3cdd85afdf2b996acc4fe76327aa272b5/LICENSE). |

## Choosing a resource

1. Specify the transferred artifact, source simulator, physical robot and task. Record observations, controller gains, action units, latency and state-estimation assumptions.
2. Fit dynamics on one set of trajectories and validate on held-out excitation. Declare randomization ranges, real adaptation data and all hardware interventions.
3. Separate sim-to-sim checks, simulation outcomes and hardware results. Report trial counts, failures, adaptation budgets and retained performance on earlier conditions.

## Related directories

[RoboModels](https://github.com/RoboGoGoGo/RoboModels) is the broad model index.
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA), [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA), [RoboHands](https://github.com/RoboGoGoGo/RoboHands), [RoboSim2Real](https://github.com/RoboGoGoGo/RoboSim2Real), [RoboSensors](https://github.com/RoboGoGoGo/RoboSensors) and [RoboDeploy](https://github.com/RoboGoGoGo/RoboDeploy) provide focused catalogs.
See [RoboData](https://github.com/RoboGoGoGo/RoboData) for datasets, [RoboBench](https://github.com/RoboGoGoGo/RoboBench) for evaluation suites, [RoboSim](https://github.com/RoboGoGoGo/RoboSim) for simulators, [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) for complete robot platforms, [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) for collection systems and [RoboTools](https://github.com/RoboGoGoGo/RoboTools) for general software.

## Review and licensing

Review dates record inspection of official project documentation and available license notices. Inclusion does not establish that we have installed, reproduced, benchmarked or integrated a project. Publisher-reported results retain their original evaluation conditions. No ranking or universal robot compatibility is implied.

Code, pretrained weights, datasets, hardware designs and dependencies may have different terms. A linked code license does not license every artifact. Publicly readable files with no stated license are not treated as permission to reuse them; contributions should label unresolved terms explicitly.

Original directory text is licensed under [CC BY 4.0](LICENSE). Original validation code is licensed under [Apache 2.0](LICENSE-APACHE). Listed resources retain their own licenses. See [LICENSING.md](LICENSING.md). Attribute RoboGoGoGo and contributors, link the source and license, and identify modifications when reusing directory text.

To contribute, follow [CONTRIBUTING.md](CONTRIBUTING.md). Validate locally with `python3 scripts/check.py` and `git diff --check`.
