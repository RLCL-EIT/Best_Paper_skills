# Robotics Writing Patterns

Use this file when the target venue is RA-L/RAL, T-RO/TRO, TMech/T-Mech, T-RL/TRL, IJRR, ICRA, IROS, CoRL, RSS, or when the paper makes embodied robotics claims.

## Core Rule

Write robotics papers around embodied capability and evidence. The central question is not only whether an algorithm improves a metric, but whether the method changes what a robot can reliably sense, decide, move, manipulate, learn, or deploy under physical constraints.

## Contribution Types

Pick the dominant contribution type before drafting:

| Type | Must make clear | Evidence expected |
| --- | --- | --- |
| Robot system | Architecture, integration, design rationale, operating envelope | Real-robot trials, component ablations, latency/reliability, failure cases |
| Control/planning | Model, assumptions, stability/safety/optimality, constraints | Analysis plus simulation/robot trials under disturbances |
| Robot learning | Task distribution, data, policy/model, training/deployment gap | Real-robot or credible transfer, ablations, robustness, sample efficiency |
| Mechanism/mechatronics | Mechanical/electrical/control co-design and tradeoffs | Hardware metrics, repeatability, durability, component/system tests |
| Dataset/benchmark | Task coverage, annotation/protocol, evaluation validity | Baseline suite, dataset statistics, benchmark limits, reproducibility |
| Theory for robotics | Robot-relevant model and assumptions | Proof, examples, and connection to physical-system regimes |

Avoid mixing all contribution types equally. A paper with too many equal claims usually reads as under-evidenced.

## Introduction Pattern

1. Open with the embodied task and why current robots struggle in that setting.
2. Name the physical or operational bottleneck: contact, latency, partial observability, distribution shift, calibration, actuation limits, safety, data scarcity, or long-horizon compounding errors.
3. Explain why existing robotics methods or robot-learning methods fail structurally.
4. State the insight that links the method to the physical bottleneck.
5. Preview evidence by claim: platform, tasks, environments, baselines, ablations, and failure analysis.

Do not open as a generic AI paper and append a robot demo later. The robot setting should shape the problem statement, method design, and evaluation.

## Method Pattern

Before drafting Method, build this table internally:

| Component | Robot constraint addressed | Input/output | Timing/frequency | Assumptions | Validated by |
| --- | --- | --- | --- | --- | --- |

Robotics method sections should include:

- Platform, sensors, actuators, controller interfaces, compute, and control frequency when relevant.
- Coordinate frames, calibration, synchronization, dynamics/contact assumptions, and safety constraints.
- Data collection, simulation fidelity, domain randomization, teleoperation, resets, or human intervention policy for learning papers.
- Deployment pipeline from perception to decision to actuation; avoid describing only the offline model.
- Failure modes caused by physical interaction, not only benchmark errors.

## Experiment Pattern

Experiments should answer five reviewer questions:

1. Capability: what can the robot now do that it could not do reliably before?
2. Fairness: are baselines run under the same sensing, compute, data, and control assumptions?
3. Robustness: what happens under object, pose, lighting, terrain, contact, disturbance, or embodiment shifts?
4. Causality: which module or design choice creates the improvement?
5. Boundary: when does the method fail, become unsafe, too slow, too data-hungry, or too platform-specific?

Report concrete protocol details:

- number of trials, seeds, objects, environments, reset policy, and success criteria;
- robot hardware, sensors, compute, control rate, and software stack;
- metrics with units and direction;
- statistical variation or confidence intervals when feasible;
- video/supplementary material as support, not a replacement for paper evidence.

## Journal Expansion Pattern

For RA-L, T-RO, TMech, T-RL, and IJRR, expand beyond a conference version through substance rather than length:

- broader task/environment/platform coverage;
- deeper mechanism or theory;
- additional ablations and sensitivity studies;
- implementation and reproducibility detail;
- reliability, safety, and failure analysis;
- explicit relation to prior conference publications.

Do not submit a journal version that only adds background prose, extra figures without new evidence, or unverified claims of generality.

## Claim Wording

Use claim strength matched to evidence:

- Real-robot broad trials: "demonstrates robust performance across..."
- Real-robot narrow trials: "shows feasibility on..."
- Simulation only: "suggests" or "evaluates in simulation"; do not claim deployment.
- Qualitative video only: "illustrates behavior"; do not use it as the main quantitative proof.
- Single-platform evidence: avoid cross-robot generalization claims unless tested.

## Robotics Self-Review

Before calling a robotics draft ready, check:

| Dimension | Question | Status |
| --- | --- | --- |
| Embodiment | Does the robot setting shape the problem, method, and evidence? | pass / revise |
| Platform detail | Can a reviewer reconstruct the hardware/software setup? | pass / revise |
| Evidence fit | Do physical-world claims have real-robot or transfer evidence? | pass / revise |
| Baselines | Are baselines fair under sensing, compute, data, and control constraints? | pass / revise |
| Robustness | Are disturbances, shifts, failures, and boundaries tested or acknowledged? | pass / revise |
| Reproducibility | Are data, code, parameters, trials, seeds, and videos handled appropriately? | pass / revise |
