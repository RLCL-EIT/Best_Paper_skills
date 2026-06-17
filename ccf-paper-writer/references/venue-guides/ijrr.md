# IJRR Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `ijrr` |
| Common aliases | IJRR, The International Journal of Robotics Research |
| Venue family | Robotics |
| Target type | Journal target |
| Template path | Official Sage/IJRR article template; not bundled |
| Official URL | https://journals.sagepub.com/home/ijr |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current author instructions. |

## Usage Boundary

- Use this file for long-form robotics journal manuscripts where broad evidence, mechanism clarity, and archival positioning matter.
- Use `ccf-paper-writer` for manuscript drafting and `ccf-submission-checker` for Sage/IJRR template and package compliance.

## Drafting Profile

IJRR is an archival robotics journal. A strong manuscript should explain the robotics problem deeply, connect method to physical-system behavior, and provide a broader evidence package than a typical conference paper.

Load `../robotics-writing-patterns.md` before drafting or revising the manuscript body.

## Document Setup

Use the current Sage/IJRR template from the official author instructions. Do not assume IEEEtran for final IJRR submission unless the official site explicitly permits it.

## Writing Priorities

- Make the robotics question and scientific contribution explicit, not just the implemented system.
- Provide enough method, modeling, implementation, and experimental detail for expert replication or audit.
- Expand evidence across environments, robot platforms, datasets, tasks, ablations, and failure modes when the contribution claims generality.
- Explain limitations, operating envelope, safety constraints, and negative results with journal-level candor.
- If extending conference work, clearly distinguish new analysis, experiments, theory, or system capabilities.

## Section Organization

1. Introduction and contributions.
2. Background and related work.
3. Problem formulation and assumptions.
4. Method, system, or theory.
5. Implementation and experimental protocol.
6. Results, ablations, robustness, and failure analysis.
7. Discussion and limitations.
8. Conclusion.

## Submission Checklist

- [ ] Current IJRR/Sage author instructions and template verified.
- [ ] Manuscript explains relation to prior conference versions when applicable.
- [ ] Evidence breadth matches archival claims.
- [ ] Figures, videos, datasets, and appendices are prepared according to current policy.
- [ ] Ethical, safety, and deployment constraints are explicit when relevant.
