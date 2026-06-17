# T-RL Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `t-rl` |
| Common aliases | T-RL, TRL, IEEE Transactions on Robot Learning |
| Venue family | Robotics / Robot Learning |
| Target type | Journal target |
| Template path | `ccf-latex-templates/IEEE/IEEEtran.cls` |
| Official URL | https://www.ieee-ras.org/publications/t-rl/ |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; T-RL was identified as IEEE Transactions on Robot Learning. Reverify current author instructions before submission. |

## Usage Boundary

- Use this file for robot-learning manuscripts that need archival treatment beyond a conference paper.
- Use `ccf-paper-writer` for writing and `ccf-submission-checker` for current IEEE RAS submission, presentation-transfer, and package checks.

## Drafting Profile

T-RL targets AI and machine-learning advances that address challenges specific to robotic and automation systems. The paper should explain why the learning method is shaped by physical-system constraints such as limited data, embodiment, safety, control, latency, robustness, and deployment.

Load `../robotics-writing-patterns.md` before drafting or revising the manuscript body.

## Document Setup

```latex
\documentclass[journal]{IEEEtran}

\usepackage{cite}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{url}
```

## Writing Priorities

- Separate the learning contribution from the robotics contribution, then show how they reinforce each other.
- Report data collection, task distribution, simulator fidelity, policy/model architecture, training details, deployment constraints, and compute.
- Evaluate sample efficiency, transfer, robustness, safety, adaptation, generalization, and real-world performance when claimed.
- Include ablations that isolate representation, policy, reward/objective, data, controller, or embodiment choices.
- If eligible for conference presentation, verify the current T-RL presentation-transfer rules before promising ICRA/IROS/CASE/CoRL exposure.

## Section Organization

1. Introduction with robot-learning barrier and contribution.
2. Related work in robot learning and robotics.
3. Problem setup, assumptions, and task distribution.
4. Method.
5. Training and deployment protocol.
6. Experiments: simulation, real robot, transfer, ablations, failures.
7. Discussion, limitations, and conclusion.

## Submission Checklist

- [ ] Current T-RL author instructions and presentation-transfer rules verified.
- [ ] Physical-system constraints are central to the claims.
- [ ] Real-robot or credible transfer evidence supports deployment claims.
- [ ] Baselines include strong robot-learning and robotics methods.
- [ ] Failure analysis and safety/deployment limits are included.
