# TMech Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `tmech` |
| Common aliases | TMech, T-Mech, IEEE/ASME Transactions on Mechatronics |
| Venue family | Robotics / Mechatronics |
| Target type | Journal target |
| Template path | `ccf-latex-templates/IEEE/IEEEtran.cls` |
| Official URL | https://www.ieee-asme-mechatronics.org |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current author instructions. |

## Usage Boundary

- Use this file for mechatronics-focused robotics papers involving mechanism, sensing, actuation, control, integration, and experimental validation.
- Use `ccf-paper-writer` for manuscript writing and `ccf-submission-checker` for final template and package compliance.

## Drafting Profile

TMech favors integrated mechanical, electrical, control, and computational contributions. A paper should make the engineered system or mechatronic mechanism central, not treat hardware as a passive demo platform for an algorithm.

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

- Define the mechatronic problem: actuation, sensing, mechanism design, control, calibration, integration, reliability, or manufacturability.
- Explain design requirements before presenting the system.
- Include hardware specifications, tolerances, sensors, actuators, control frequency, electronics, firmware/software architecture, and safety constraints.
- Evaluate both component-level and system-level performance.
- Report repeatability, durability, latency, bandwidth, force/torque, precision, energy, thermal behavior, or other physical metrics when relevant.

## Section Organization

1. Introduction and mechatronic contribution.
2. Related work across robotics, control, and mechanism design.
3. Requirements and design rationale.
4. System architecture and implementation.
5. Modeling, control, or analysis.
6. Experiments, ablations, reliability, and limitations.
7. Conclusion.

## Submission Checklist

- [ ] Current TMech author instructions verified.
- [ ] Hardware and control details are sufficient for engineering audit.
- [ ] Claims connect to physical metrics, not only task-level success.
- [ ] Integration tradeoffs and failure modes are explicit.
- [ ] Prior conference overlap is disclosed when applicable.
