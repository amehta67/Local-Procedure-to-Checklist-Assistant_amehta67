# validation.md

Status: Signed off by Aanchal Mehta, 12/29/2026 11:34 AM, and re-confirmed after the first independent rerun. Sections 1-6 were rebuilt afterwards, on 12/29/2026, from genuine prompt runs (see section 1). Please re-read sections 2 and 5 before final submission.

## 1. Method
| Output | How it was produced | Location |
|---|---|---|
| First output | Prompt v1 run literally by a fresh AI agent that could see only the prompt and the three sources | [output/v1/](output/v1) |
| Final output, raw | Prompt v2 run literally by a separate fresh agent, same sources | [output/final/prompt-v2-raw/](output/final/prompt-v2-raw) |
| Final output, reviewed | The raw v2 output plus human review edits, listed in section F of each checklist | [output/final/](output/final) |
| Robustness reruns | Both prompts on four sources, two more times: default model and Claude Opus 5.5 | [output/rerun/](output/rerun), [output/rerun-opus/](output/rerun-opus) |

Checking: each output was compared with its source line by line using the checks in the [compare prompt](prompts/prompt-compare-validate.md). A script also checked that every number, deadline and threshold in each source appears unchanged in the checklist. The assistant did this comparison, so a person should spot-check it.
Data: synthetic only. All runs used AI agents launched from the same assistant tool. An assistant from another vendor was not tried.

## 2. First output vs final output (measured, samples 01-03)

| Check | First output (prompt v1) | Final output (prompt v2) |
|---|---|---|
| Source steps, decision branches, prerequisites present | All except 2 items (see 4.1, 4.2) | All |
| Incorrect ordering | 0 | 0 |
| Precise values kept exactly (17 deadlines, thresholds, percentages) | 10 of 17 (7 altered) | 17 of 17 |
| Source WARNING lines as their own checklist row (9) | 0 of 9 (merged into step text) | 9 of 9, plus 4 more rows for "must" / "do not" sentences |
| Evidence the AI suggested, labelled as not from the source | 0 of 13 labelled | 38 of 38 labelled "(proposed)" |
| Invented steps, owners, numbers | 0 | 0 |
| Source ref on each row | No | Yes, 58 of 58 |
| Traceability table | No | Yes, 72 source items mapped, 0 untraced rows |
| Flags and self-check | No | Yes |
| Duplicate rows | 0 | 1 (C3-14 repeats the urgent rule in C3-13) |
| Warning rows with no owner | n/a | 6 raw, 0 after review |

## 3. What changed between first and final output, and why
| Defect in first output | Why it matters | Prompt v2 rule that fixed it |
|---|---|---|
| 7 values shortened, e.g. "10 calendar days" became "10 days", "up to and including 25,000" became "up to 25,000" | Business vs calendar days and boundary amounts change who acts and when | Rule 5: copy numbers, days and amounts exactly |
| Urgent definition dropped (S3 4.6) | Data Owner cannot tell when the 3-day rule applies | Rules 3, 5: one row per step and branch, every branch with its exact condition |
| "Do not process it" dropped (S2 4.2) | A control is lost, only the return action stays | Rule 4: every "do not" / "must" becomes its own WARNING row |
| All 9 warnings merged into step text | A warning cannot be ticked off or audited separately | Rule 4 |
| 13 evidence items suggested by the AI, shown as if required | Reviewer cannot tell source requirements from AI suggestions | Rule 7: mark non-source evidence "(proposed)" |
| No source refs or traceability | Missing items cannot be detected | Rule 9 and outputs C, E |
| Prompt said "make it short" | Encourages merging and shortening | Rule 3: "Shortness must never remove a control" |

## 4. First output defect log (genuine prompt v1 run)
| # | Source | Category | Finding | Source ref | Severity |
|---|---|---|---|---|---|
| 4.1 | S2 | Missing | "Do not process it" for a missing invoice field | 4.2 | High |
| 4.2 | S3 | Missing | Urgent definition: the Requester states a legal or time-critical need | 4.6 | Medium |
| 4.3 | S2 | Ambiguity introduced | "up to and including 25,000" shortened to "up to 25,000" | 4.6 | Medium |
| 4.4 | S3 | Ambiguity introduced | "30 calendar day" clock shown as "30-day" | 4.1 | Medium |
| 4.5 | S3 | Ambiguity introduced | "14 calendar days" shown as "14 days" | 4.3 | Medium |
| 4.6 | S3 | Ambiguity introduced | "10 calendar days" shown as "10 days" | 4.5 | Medium |
| 4.7 | S3 | Ambiguity introduced | "3 calendar days" (urgent) shown as "3 days" | 4.6 | Medium |
| 4.8 | S3 | Ambiguity introduced | "30 further calendar days" shown as "30 days"; "30 calendar days" condition shortened | 4.9 | Medium |
| 4.9 | S1-S3 | Control merged | All 9 warnings embedded in step rows | all -W | Medium |
| 4.10 | S1-S3 | Unsupported (unlabelled) | 13 evidence items not named in the source, e.g. "Serial match", "Wipe run", "Scope decision" | various | Low |

Ordering errors: none. Invented steps or owners: none.

## 5. Final output review (prompt v2)
| Finding in raw v2 output | Category | Action |
|---|---|---|
| 6 warning rows with owner "Not specified" (C1-05, C2-13, C3-07, C3-15, C3-17, C3-20) | Missing owner (correct per rule 6) | Owner confirmed the rule "warning owned by its step's role"; applied in section F of each checklist. 6 rows changed |
| C3-01 owner "Not specified" | Missing owner (source names none) | Left as is; no owner decision given |
| C3-14 repeats the urgent rule already in C3-13 | Duplicate | Left as produced; harmless. Fix proposed for prompt v3 |
| 21 AMBIGUOUS flags, mostly gaps rather than vague words (e.g. tool not named, retention start point) | Flag noise | Left as produced. Useful questions for the procedure owner; proposed v3 split into AMBIGUOUS and GAPS |
| 38 "(proposed)" evidence entries | AI suggestion, labelled | Covered by the owner's acceptance of "(proposed)" evidence on 12/29/2026. The entries differ from the earlier draft's 22; the owner may reject any |
| Missing, ordering, altered values, invented content | - | None found |

Final counts: 58 checklist rows (16 + 17 + 25), 13 WARNING rows, 10 DECISION rows, 72 source items traced, 0 rows without a source ref.

## 6. Unsupported AI assumptions (hallucinations)
| Run | Assumption | Handling |
|---|---|---|
| First output | 13 evidence items presented as requirements | Fixed by rule 7 in prompt v2 |
| First output | Shortened values (section 4) | Fixed by rule 5 |
| Final output | None invented. 38 suggestions are labelled "(proposed)" | Accepted by owner |
| Robustness reruns (section 7) | Default model v1: 3 owners with no source support. Opus v1: test step 4.8 given to "Technician" | Shows why v2 rule 6 is needed; v2 had none in both reruns |
| Earlier hand-written draft (replaced) | The first draft of this project used a hand-written "first output" with invented defects. It was replaced by the genuine run in section 2 and is not used as evidence | Removed |

## 7. Robustness reruns (two more independent runs of both prompts)
Run on samples 01-03 plus test copy [04](sample-input/04-laptop-return-ambiguity-test.md), before the final C3-02/C3-03 owner choice (only those two prerequisite owners differ).

| Check (4 sources) | Default v1 | Default v2 | Opus v1 | Opus v2 |
|---|---|---|---|---|
| Missing steps or controls, wrong order | 0 | 0 | 0 | 0 |
| Warnings as their own rows | merged | yes | merged | yes |
| Vague phrases flagged (test copy, 3) | 0 | 3 | 0 | 3 |
| Owner with no source support | 3 | 0 | 1 | 0 |
| Evidence attached to the wrong step | 0 | 5 | 0 | 0 |
| Duplicate rows | 0 | 3 | 0 | 4 pairs |
| Invented steps or numbers | 0 | 0 | 0 | 0 |

Across all three v2 runs: no missing controls, no altered values, vague words flagged every time. Varies by run: evidence placement and duplicates.

## 8. Ambiguity retest
The final samples have no undefined vague words, because the owner defined them. Test copy 04 adds "promptly", "significant" and "soon after", and leaves one step with no owner. Prompt v2 flagged 3 of 3 in both reruns and invented no values. Prompt v1 flagged 0 of 3 in both.

## 9. Owner decisions applied (12/29/2026)
- S2 4.5: approval within 3 calendar days (replaced "promptly").
- S3 4.6: urgent = Requester states a legal or time-critical need; respond within 3 calendar days.
- S3 4.7: redact names, IDs and contact details of other individuals.
- Owners: S2 3.1 Procurement Officer; S3 3.2 Privacy Case Registrar; S3 3.3 Data Owner; S3 4.12 Privacy Officer. Warnings with no named role are owned by their step's role.
- "(proposed)" evidence accepted.

## 10. Open items
None blocking. Optional:
1. Prompt v3: do not repeat a "must" sentence already covered by a decision row; attach evidence only to the step that names it; flag only vague qualifiers as AMBIGUOUS and list other gaps under GAPS.
2. Try the prompts in an assistant from another vendor.
