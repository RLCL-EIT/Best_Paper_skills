# CoRL Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `corl` |
| Common aliases | CoRL, Conference on Robot Learning |
| Venue family | Robotics / Robot Learning |
| Target type | Robotics conference target |
| Template path | Official CoRL/PMLR/OpenReview template; not bundled |
| Official URL | https://www.corl.org |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current CFP. |

## Usage Boundary

- Use this file for robot-learning conference drafting, evidence planning, and OpenReview-style assumptions.
- Use `ccf-submission-checker` for current page limit, style file, anonymization, OpenReview metadata, and supplementary policy.

## Drafting Profile

CoRL targets learning methods that solve robotics problems under embodiment and deployment constraints. A strong paper should not read like a generic ML paper with a robot demo; it should show how learning improves robotic capability under physical constraints.

Load `../robotics-writing-patterns.md` before drafting or revising the manuscript body.

## Writing Priorities

- Define the robot-learning problem, task distribution, embodiment, sensing, action space, and deployment constraints.
- Explain why the learning method addresses a robotics-specific barrier such as sample efficiency, sim-to-real transfer, robustness, safety, contact, partial observability, or long-horizon control.
- Report training data, simulator settings, robot platform, policy/model architecture, rewards/objectives, compute, and evaluation protocol.
- Use real-robot evaluation when claiming deployability; otherwise bound the claim to simulation and transfer evidence.
- Include ablations and failure analysis for data, policy, reward, representation, and control choices.

## Section Organization

1. Introduction and robot-learning contribution.
2. Related work.
3. Problem setup and assumptions.
4. Method.
5. Experiments and ablations.
6. Limitations and conclusion.

## Submission Checklist

- [ ] Current CoRL CFP, OpenReview settings, template, and page limit verified.
- [ ] Baselines are strong and recent for robot learning.
- [ ] Deployment claims are backed by real-robot or credible transfer evidence.
- [ ] Code/data/video release plan is compatible with anonymity rules.
- [ ] Safety and failure cases are discussed.
