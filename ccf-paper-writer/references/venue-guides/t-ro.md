# T-RO Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `t-ro` |
| Common aliases | T-RO, TRO, IEEE Transactions on Robotics |
| Venue family | Robotics |
| Target type | Journal target |
| Template path | `ccf-latex-templates/IEEE/IEEEtran.cls` |
| Official URL | https://www.ieee-ras.org/publications/t-ro/ |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current author instructions. |

## Usage Boundary

- Use this file for long-form robotics journal writing, expanded evidence planning, and IEEE journal formatting assumptions.
- Use `ccf-paper-writer` for manuscript drafting and polishing.
- Use `ccf-submission-checker` for final author-instruction, page, PDF, copyright, and supplementary-material checks.

## Drafting Profile

T-RO targets archival robotics contributions. It is appropriate when the work needs deeper mechanism explanation, broader experiments, stronger theory or system analysis, and a more complete treatment of limitations than a short conference paper can support.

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

- Make the robotics contribution explicit: theory, design, experiment, analysis, algorithms, integration, or application case study.
- Provide enough detail for an expert to reconstruct the robot system, controller, planner, learning setup, sensing stack, or mechanical design.
- Broaden evidence across tasks, environments, robot instances, disturbances, or user/application settings when the claims require generality.
- Include failure cases, operating envelope, safety constraints, statistical variability, and engineering tradeoffs.
- If extending a conference paper, state what is new: new theory, expanded experiments, deeper analysis, new hardware, new tasks, or revised claims.

## Section Organization

1. Introduction with archival contribution statement.
2. Related work and positioning against closest robotics literature.
3. Problem formulation and assumptions.
4. Method, system, theory, or design.
5. Implementation and experimental protocol.
6. Results, ablations, robustness, and failure analysis.
7. Discussion, limitations, and conclusion.

## Submission Checklist

- [ ] Current T-RO author instructions and manuscript categories verified.
- [ ] IEEE journal template and bibliography style follow current instructions.
- [ ] Prior conference overlap and new material are clearly identified when relevant.
- [ ] Experiments support all physical-world, generalization, and robustness claims.
- [ ] Supplementary video, code, data, or hardware documentation plan is ready when relevant.
