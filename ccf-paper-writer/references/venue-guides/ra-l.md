# RA-L Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `ra-l` |
| Common aliases | RA-L, RAL, IEEE RA-L |
| Venue family | Robotics |
| Target type | Journal target |
| Template path | `ccf-latex-templates/IEEE/IEEEtran.cls` |
| Official URL | https://www.ieee-ras.org/publications/ra-l |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current author instructions. |

## Usage Boundary

- Use this file for robotics-journal writing priorities, expected evidence, IEEE-style drafting, and submission-readiness questions.
- Use `ccf-paper-writer` for actual paper writing and polishing.
- Use `ccf-submission-checker` for page, template, anonymity, metadata, copyright, and supplementary-file checks.
- Verify current IEEE RA-L author instructions, page limits, conference-presentation options, multimedia policy, and open-access rules before final submission.

## Drafting Profile

RA-L is a concise robotics journal venue. A strong RA-L paper should make one focused robotics contribution and support it with clear, auditable evidence. Treat the manuscript as a letter-style journal article, not as a broad survey or a lightly extended conference abstract.

Load `../robotics-writing-patterns.md` before drafting or revising the manuscript body.

## Document Setup

Use the IEEE journal template unless the current RA-L instructions provide a more specific package.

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

- State the robot capability, task setting, platform, and contribution in the first page.
- Keep the method compact but reproducible: control loop, perception stack, policy/model, hardware, sensors, and parameters should be inspectable.
- Use real-robot experiments when the claim concerns physical performance. If using simulation, explain fidelity, transfer, and residual gap.
- Include quantitative metrics such as success rate, tracking error, contact stability, energy, latency, cycle time, safety interventions, or task completion.
- Use video and supplementary material to demonstrate embodied behavior, but keep the paper self-contained.

## Section Organization

1. Introduction and contributions.
2. Related work focused on the narrow robotics gap.
3. Method or system design.
4. Experimental setup with platform details.
5. Results, ablations, and failure analysis.
6. Discussion, limitations, and conclusion.

## Submission Checklist

- [ ] Current RA-L page and multimedia rules verified.
- [ ] IEEE journal template selected from current instructions.
- [ ] Robot platform, sensing, actuation, compute, and control details included.
- [ ] Main claims each have a corresponding experiment, ablation, or analysis.
- [ ] Video/supplementary material is consistent with the paper and anonymized if required.
