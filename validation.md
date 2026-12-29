# validation.md

Status: Signed off by Aanchal Mehta, 12/29/2026 11:34 AM. The validation was then extended on 12/29/2026 with prompt v3 and independent compare tests (sections 2-5). Please re-read sections 2 and 6 before final submission.

## 1. Method
| Output | How it was produced | Location |
|---|---|---|
| First output | Prompt v1, run literally by a fresh AI agent that could see only the prompt and the sources | [output/v1/](output/v1) |
| Second iteration | Prompt v2, same method (run on the sources before the owner decisions in section 7) | [output/v2/](output/v2) |
| Third iteration (draft) | Prompt v3 draft, same method | [output/v3-draft/](output/v3-draft) |
| **Final output** | **Prompt v3 final, same method, on the final sources** | [output/final/](output/final) |
| Robustness reruns | v1 and v2 on four sources with the default model and Claude Opus 5.5; v3 on the ambiguity test copy | [output/rerun/](output/rerun), [output/rerun-opus/](output/rerun-opus) |

**Testing.** Each iteration was tested by a separate fresh AI agent running the [compare prompt](prompts/prompt-compare-validate.md) on each source and checklist pair. Reports: [v2](output/v2/compare-report-v2.md), [v3 draft](output/v3-draft/compare-report-v3-draft.md), [final](output/final/compare-report.md). A script also checked that every number, deadline and threshold in each source appears unchanged in the checklist.
Data: synthetic only. All agents were launched from the same assistant tool; an assistant from another vendor was not tried. A person should spot-check the AI comparison.

## 2. First output vs final output (same final sources, samples 01-03)
| Check | First output (prompt v1) | Final output (prompt v3) |
|---|---|---|
| Source steps, branches, prerequisites present | All except 3 items (section 4) | All |
| Branch logic kept | 1 changed (exemption made unconditional) | All kept |
| Precise values copied exactly (17 deadlines, thresholds, percentages) | 9 of 17 (8 altered) | 17 of 17 |
| Source WARNINGs as their own row (9) | 0 of 9 (merged into step text) | 9 of 9 |
| Warnings placed before the step they restrict | No (warnings sit inside or after steps) | Yes, 4 moved and marked "(moved before ...)" |
| Actions by other roles in decision branches with their own row | No | Yes (Procurement Officer review, Finance Manager, Finance Director, Legal Counsel decision) |
| AI-suggested evidence labelled as not from the source | 0 of 13 | 40 of 40 labelled "(proposed)" |
| Invented steps, numbers or owners | 0 | 0 |
| Rows with owner "Not specified" | n/a | 0 of 57 |
| Duplicate rows | 0 | 0 |
| Source ref on each row / traceability | No / No | 57 of 57 / 72 source items traced |
| Flags (AMBIGUOUS, GAPS) and self-check | No | Yes |
| Independent compare test | not run | 3 findings: 0 High, 1 Medium, 2 Low (section 5) |

## 3. Iteration history: what changed and why
| Iteration | Independent compare test | Main problems found | Fix in the next version |
|---|---|---|---|
| v1 | (measured in section 2) | Values shortened, rules dropped, warnings merged, AI evidence unlabelled, no traceability | v2 rules: copy values exactly; one row per step, branch and warning; label "(proposed)"; source refs, traceability, flags, self-check; "shortness must never remove a control" |
| v2 | 17 findings, **2 High**: wipe gate after the wipe step; segregation-of-duties check after approval. Also a duplicate row, step deadlines typed as warnings, 6 warnings with no owner, 21 mostly non-vague AMBIGUOUS flags | Gate order, duplicates, flag noise | v3 rules 3, 4, 8: gates before their step, no repeat rows, AMBIGUOUS vs GAPS. Owner decisions written into the sources |
| v3 draft | 11 findings, 0 High, 3 Medium: two gates moved later than the source; urgency decision given to the Data Owner without source support | Rule 4 too broad; decision owner unclear | Rule 4: never later than source position. Rule 5: no inferred outcomes. Rule 6: decision owner. Urgency decision owner written into the source |
| v3 revisions (2 runs) | 4 findings, 0 High, each run: "Each" dropped; prohibitions after the step they restrict; approvals by other roles hidden in decision rows; a stricter rule 6 wording left 6 decisions unowned | Wording gaps in rules 4, 5, 6 | Quantifiers copied exactly; warning goes before the first step it restricts; actions by other roles get a STEP row; decision owner = role performing the step |
| **v3 final** | **3 findings, 0 High, 1 Medium, 2 Low, 0 missing, 0 unsupported, 0 duplicates, 0 unowned** | Source ambiguities the generator did not flag | Added by the reviewer in section F of the checklists (section 5) |

The full rule-by-rule change list is in [prompt-v3-final.md](prompts/prompt-v3-final.md).

## 4. First output defect log (prompt v1 on final sources)
| # | Source | Category | Finding | Source ref | Severity |
|---|---|---|---|---|---|
| 4.1 | S2 | Missing | "Do not process it" for a missing invoice field | 4.2 | High |
| 4.2 | S2 | Missing | No-PO branch: "return it to the vendor" dropped (only "reject" kept) | 4.4 | Medium |
| 4.3 | S3 | Missing | Urgent definition: the Requester states a legal or time-critical need | 4.6 | Medium |
| 4.4 | S3 | Logic changed | "If an exemption applies" dropped: reads as always document and withhold | 4.8 | High |
| 4.5 | S2 | Value altered | "3 calendar days" shown as "3 days" | 4.5 | Medium |
| 4.6 | S2 | Value altered | "up to and including 25,000" shown as "5,000-25,000" | 4.6 | Medium |
| 4.7-4.12 | S3 | Value altered | "calendar" dropped from 30 (clock), 14, 10, 3 (urgent), 30 and 30 further days | 4.1, 4.3, 4.5, 4.6, 4.9 | Medium |
| 4.13 | S1-S3 | Control merged | All 9 warnings embedded in step text | all -W | Medium |
| 4.14 | S1-S3 | Unsupported (unlabelled) | 13 evidence items not named in the source, e.g. "Ticket number", "Wipe log", "Scope note", shown as if required | various | Low |

Ordering errors: none. Invented steps or owners: none.

## 5. Final output review
Independent compare test on the final output: [compare-report.md](output/final/compare-report.md).
| Finding | Severity | Action |
|---|---|---|
| A2-1: the invoice is logged before the duplicate check, so "already exist in the Invoice Register" is unclear | Medium | Added as an AMBIGUOUS note in section F of [02](output/final/02-vendor-invoice-checklist.md) for the procedure owner |
| A2-2: prerequisite 3.1 (PO confirmed) conflicts with the 4.4 "no PO" branch | Low | Added as an AMBIGUOUS note in section F of 02 |
| O3-1: urgency decision correctly placed before sending the search request, but not marked as moved | Low | Noted in section F of [03](output/final/03-data-access-request-checklist.md) as intended |

The checklist rows themselves were not edited. Final counts: 57 rows (16 + 17 + 24), 9 WARNING, 10 DECISION, 72 source items traced, 0 rows without a source ref, 0 rows without an owner.

## 6. Unsupported AI assumptions (hallucinations)
| Where | Assumption | Handling |
|---|---|---|
| First output | 13 evidence items presented as requirements | v2/v3 rule 7: label "(proposed)" |
| First output | Shortened values; exemption made unconditional | v2/v3 rule 5: copy conditions and values exactly |
| v2 | 6 warnings left without an owner (correct per rule, but unusable) | Owner decisions written into the sources |
| v3 draft | Urgency decision given to the Data Owner; non-urgent outcome inferred from 4.5 | v3 rules 5 and 6; owner decision in the source |
| Robustness reruns | Default v1: 3 owners with no source support. Opus v1: test step 4.8 given to "Technician" | v2/v3 rule 6 ("Not specified", never guess) |
| Final output | None invented. 40 suggestions labelled "(proposed)" | Accepted by owner (section 7) |
| Earlier hand-written draft | The first draft of this project used a hand-written "first output". It was replaced by genuine runs and is not used as evidence | Removed |

## 7. Owner decisions written into the sources (Aanchal Mehta, 12/29/2026)
- S2 4.5: approval within 3 calendar days (replaced "promptly").
- S2 4.6: the AP Clerk routes the invoice for additional approval by amount.
- S3 4.5: the Privacy Officer decides whether a request is urgent and states this in the search request.
- S3 4.6: urgent = the Requester states a legal or time-critical need; response within 3 calendar days.
- S3 4.7: redact names, IDs and contact details of other individuals.
- Prerequisite owners: S2 3.1 Procurement Officer; S3 3.1 Intake Analyst; S3 3.2 Privacy Case Registrar; S3 3.3 each Data Owner for their own entry. S3 4.12 Privacy Officer.
- Warning owners (shown as "owner: <role>" in the sources): S1 Employee, Employee, Technician; S2 AP Clerk, Budget Owner; S3 Privacy Officer, Data Owner, Privacy Officer, Legal Counsel.
- "(proposed)" evidence accepted; the owner may reject any entry.
Some decisions were delegated ("you suggest and implement"): S2 4.6 routing, S3 4.5 urgency owner, S3 3.1, removal of the duplicate row.

## 8. Robustness and ambiguity retest
| Check | Default v1 | Default v2 | Opus v1 | Opus v2 | v3 final |
|---|---|---|---|---|---|
| Missing steps or controls, wrong order (4 sources) | 0 | 0 | 0 | 0 | 0 (3 sources) |
| Planted vague phrases flagged in test copy 04 (3) | 0 | 3 | 0 | 3 | 3, plus "any needed" and "release" |
| Invented steps or numbers | 0 | 0 | 0 | 0 | 0 |

The v1 and v2 reruns used the sources before the owner decisions in section 7. Results: [output/rerun/](output/rerun), [output/rerun-opus/](output/rerun-opus).

## 9. Open items
None blocking. Optional:
1. Ask the procedure owner to resolve the two AMBIGUOUS notes in section F of checklist 02.
2. Try the prompts in an assistant from another vendor.
