# IROS Venue Guide

| Field | Value |
| --- | --- |
| Venue slug | `iros` |
| Common aliases | IROS, IEEE/RSJ IROS |
| Venue family | Robotics |
| Target type | Robotics conference target |
| Template path | `ccf-latex-templates/IROS/IEEEtran.cls` |
| Official URL | https://www.ieee-iros.org |
| Last verified | Added on 2026-06-17; official policy must be rechecked before submission. |
| Source status | Locally authored guide; not independently reverified against the current CFP. |

## Usage Boundary

- Use this file for IROS-style robotics conference drafting and format assumptions.
- Use `ccf-paper-writer` for text generation and `ccf-submission-checker` for current page, anonymity, PDF, video, and supplementary checks.
- Load `../robotics-writing-patterns.md` before drafting or revising the manuscript body.

## Document Setup

```latex
% Verify the current CFP before using peerreviewca.
\documentclass[10pt,conference,peerreviewca]{IEEEtran}

\usepackage{cite}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{url}
```

## Writing Priorities

- Put the robot task, platform, and physical constraints in the introduction.
- Explain why the contribution matters to intelligent robots and systems, not only to an algorithmic benchmark.
- Use compact method exposition with enough details for a reviewer to assess feasibility.
- Prioritize real-robot results, strong simulation evidence with transfer discussion, and clear videos.
- Include failure cases, limitations, and safety/deployment boundaries.

## Section Organization

1. Introduction and contributions.
2. Related work.
3. Method or system.
4. Implementation and experimental setup.
5. Results, ablations, and failure analysis.
6. Conclusion.

## Submission Checklist

- [ ] Current IROS CFP, template, page limit, and anonymity policy verified.
- [ ] IEEEtran class and bibliography style match current instructions.
- [ ] Video and supplementary files are anonymized if required.
- [ ] Physical-system claims are supported by real-robot or transfer evidence.
- [ ] PDF metadata and acknowledgments comply with the review mode.
