# plan.md

Status: DRAFT for human approval. Implements [spec.md](spec.md).

## 1. Workflow
1. Place a procedure in `sample-input/`.
2. Run prompt v1 (first run) and save the result in `output/v1/`.
3. Paste the compare prompt with the source and checklist. Record findings.
4. Refine the prompt rules to fix each finding type. Save as prompt v2, then v3 after testing v2.
5. Rerun the same three sources with the refined prompt. Save the final run (v3) in `output/final/` as Markdown, plus `all-checklists.csv`; keep earlier iterations in `output/v2/` and `output/v3-draft/`.
6. Build `traceability.md` from the v2 source refs.
7. Rerun the compare prompt on v2, and read each source against its checklist by hand.
8. Record v1 vs v2 results, corrections and unsupported assumptions in `validation.md`.
9. Human reviews open items and signs off.

## 2. Sample design
| Source | Complexity | Features tested |
|---|---|---|
| 01 Laptop return | Simple: 9 steps, 4 roles | 3 warnings, 1 decision, a gate that must precede a step |
| 02 Vendor invoice | Medium: 8 steps, 6 roles | 3 decisions, thresholds, segregation of duties, deadlines |
| 03 Data access request | Complex: 12 steps, 5 roles | 4 decisions, 4 warnings, an any-time rule, deadlines |

## 3. Validation approach
Four categories per spec: missing, incorrect ordering, ambiguity, hallucination. Measured by an independent rerun of both prompts in separate agent contexts on all four sources, then compared line by line with the sources (see validation.md). Targets for the final output: 0 missing, 0 ordering errors, 0 unsupported items, 100% trace coverage, all vague phrases flagged. CSV row count must equal the Markdown row count (57). Each iteration is tested by a separate agent running the compare prompt; refine the prompt until no High findings and nothing missing or unsupported remains. Every number, deadline and threshold in a source must appear unchanged in its checklist.

## 4. Deliverables and files
README.md, spec.md, plan.md, tasks.md, validation.md, `sample-input/`, `prompts/`, `output/v1/`, `output/final/`.

## 5. Risks and rollback
- Documents only, no code. Rollback = delete or revert files.
- Different AI tools give different results. Mitigated by recording the prompt and requiring a rerun by the user.

## 6. Approval
Approver: ______________________  Date: ____________
