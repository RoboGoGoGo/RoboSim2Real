# Awesome Robot Sim-to-Real Transfer

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robosim2real/).

A curated guide to robot simulation-to-reality transfer, system identification, domain randomization, adaptation and transfer evaluation.

**10 curated projects and resources.** Source review: **2026-12-17**. Read the [project reviews and findings](reviews/2026-12-17.md), with [exact source revisions](reviews/sources.json).

Entries identify the actual bridge between simulation and a physical robot. Training in a simulator, agreement between two simulators, and success on hardware are different evidence. Real-to-sim fitting and real-robot adaptation are included as supporting routes; generic simulators are indexed in RoboSim.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [System identification and paired workflows](#system-identification-and-paired-workflows)
- [Locomotion and whole-body transfer](#locomotion-and-whole-body-transfer)
- [Manipulation variation and transfer](#manipulation-variation-and-transfer)
- [Real-robot adaptation](#real-robot-adaptation)
- [Evaluation and supporting learning tools](#evaluation-and-supporting-learning-tools)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## System identification and paired workflows

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) | Robot environments and hardware workflows including system identification and sim-to-real deployment. | Current default branch uses reaf-sim/MuJoCo workflows; distinguish it from the original RSS 2025 JAX/MJX release and pin a compatible revision. [Apache-2.0 code](https://github.com/google-deepmind/mujoco_playground/blob/ed49b250021e827ef1bb296e66df6b1e80b2794f/LICENSE). |
| [MuJoCo system identification](https://github.com/google-deepmind/mujoco) | Fits simulation parameters to recorded control and sensor trajectories using the Python sysid toolbox. | See the [toolbox guide](https://github.com/google-deepmind/mujoco/blob/main/python/mujoco/sysid/README.md); requires informative recordings, model parameter bounds and held-out validation. [Apache-2.0 code](https://github.com/google-deepmind/mujoco/blob/a70895902daf237c6bb97192674d4b447a0beb3d/LICENSE). |

## Locomotion and whole-body transfer

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [ASAP](https://github.com/LeCAR-Lab/ASAP) | Humanoid motion learning with real-world residual alignment to reduce the dynamics gap. | Training and deployment instructions; motion sources, selected simulator, robot hardware and SDKs have separate dependencies. [MIT code](https://github.com/LeCAR-Lab/ASAP/blob/df5320cc47dd8cad97961bdfabfe402dd62ad999/LICENSE). |
| [legged_gym](https://github.com/leggedrobotics/legged_gym) | Legged-robot environments with actuator modeling, physical randomization and observation noise for transfer. | Historical Isaac Gym-based workflow; the README points to Isaac Lab for newer work. Match the documented legacy dependencies. [BSD-3-Clause code](https://github.com/leggedrobotics/legged_gym/blob/8fa29acc6fd1910c3d9659eef6310bdd301cde0a/LICENSE). |
| [Unitree RL Gym](https://github.com/unitreerobotics/unitree_rl_gym) | Unitree policy training with MuJoCo playback and physical deployment examples. | Robot-specific configurations and SDK deployment; sim-to-sim playback is a separate check from physical performance. [BSD-3-Clause code](https://github.com/unitreerobotics/unitree_rl_gym/blob/276801e46c5d433564f24658bac64f254b7d2d4b/LICENSE). |

## Manipulation variation and transfer

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [LEAP Hand Isaac Lab](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab) | In-hand reorientation training paired with LEAP Hand deployment scripts. | A particular hand revision, cube and one-axis task are documented; README declares MIT but no root license was confirmed. [Upstream terms](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab); root license not confirmed. |
| [robosuite](https://github.com/ARISE-Initiative/robosuite) | Manipulation environments with controller configurations and domain-randomization wrappers. | Simulation tooling; changing visuals or dynamics does not itself establish real-robot transfer. Assets retain their own terms. [MIT code](https://github.com/ARISE-Initiative/robosuite/blob/5ce6643f3092639d08f7b0f90ed1c6a84f50552c/LICENSE). |

## Real-robot adaptation

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [HIL-SERL](https://github.com/rail-berkeley/hil-serl) | Physical robot reinforcement learning using demonstrations and human corrections. | Real-robot adaptation support rather than a simulation-only transfer claim; controller infrastructure, intervention devices and task reward definitions require setup. [Apache-2.0 code](https://github.com/rail-berkeley/hil-serl/blob/c32939bccb65f3b8c43a9f9add3d322d4ab0264a/LICENSE). |

## Evaluation and supporting learning tools

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [RSL-RL](https://github.com/leggedrobotics/rsl_rl) | GPU-oriented robot reinforcement-learning implementation used in simulation training stacks. | Learner code; environment randomization, robot dynamics and physical deployment belong to the surrounding integration. [BSD-3-Clause code](https://github.com/leggedrobotics/rsl_rl/blob/026172b0812488f79a937e567e883195624e36ff/LICENSE). |
| [SimplerEnv](https://github.com/simpler-env/SimplerEnv) | Simulation-based manipulation-policy evaluation matched to selected real-robot setups. | Evaluation environments and checkpoint guidance; simulation-to-real agreement is setup-specific and does not prove transfer for another robot. [MIT code](https://github.com/simpler-env/SimplerEnv/blob/eddb5690749a1e34267807c0f7b5eede323918d7/LICENSE). |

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
