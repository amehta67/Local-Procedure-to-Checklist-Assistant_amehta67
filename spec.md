# spec.md

Status: DRAFT for human approval.

## 1. Outcome
A non-developer can turn a procedure (SOP) into an operational checklist using an AI assistant and files in this folder, with no mandatory control, warning or decision point lost, and can check the result against the source.

## 2. Scope
In: local Markdown/CSV files, documented prompts, checklist, traceability, validation.
Out: cloud deployment, database, external API, paid tools, real or sensitive data, automatic approval of results.

## 3. Requirements
| ID | Requirement |
|---|---|
| R1 | The repository runs from one local folder. No install, code or account is needed beyond an approved AI assistant. |
| R2 | At least three synthetic sources of different complexity are in `sample-input/`. |
| R3 | An initial and refined prompts are in `prompts/` (v1, v2, final v3) plus a compare prompt. |
| R4 | The prompt extracts roles, prerequisites, ordered steps, decisions, warnings and completion evidence. |
| R5 | Each checklist row has owner, action, required evidence and completion status. |
| R6 | A traceability table maps every source step, decision, warning and prerequisite to checklist rows. |
| R7 | A comparison step flags missing, incorrect-order, ambiguous and unsupported items. |
| R8 | The prompt is refined, the same examples are rerun, and the change between first and final output is recorded with reasons. |
| R9 | Results are in `output/` in Markdown and CSV. |
| R10 | Only synthetic or sanitized data is used. |

## 4. Business rules
| ID | Rule |
|---|---|
| B1 | Source text is the only truth. No outside knowledge. |
| B2 | Source order is preserved. |
| B3 | Every warning ("do not", "must", "never") is its own row. |
| B4 | Every decision lists all branches with exact conditions and values. |
| B5 | Missing owner is written "Not specified"; never guessed. |
| B6 | Evidence not in the source is marked "(proposed)". |
| B7 | Vague wording is flagged AMBIGUOUS, never replaced with an invented value. |
| B8 | Every row has a source ref. A row without one is unsupported. |
| B9 | AI output is draft until a human signs off in `validation.md`. |

## 5. Measurable acceptance criteria
| ID | Criterion | Target | Result (see validation.md) |
|---|---|---|---|
| AC1 | Source procedures in `sample-input/` | 3 or more | 3 |
| AC2 | Checklist per procedure with the four required columns | 3 of 3 | 3 of 3 |
| AC3 | Source warnings present as checklist rows | 100% | 9 of 9 |
| AC4 | Decision branches present | 100% | all |
| AC5 | Source items traced to a checklist row | 100% | 72 of 72 source items; 57 of 57 rows traced |
| AC6 | Checklist rows without a source ref | 0 | 0 |
| AC7 | Ordering errors in final output | 0 | 0 |
| AC8 | Unsupported assumptions in final output | 0 (proposed evidence excluded, shown as "(proposed)") | 0 (40 suggestions labelled "(proposed)"; owner decisions recorded in the sources) |
| AC9 | Ambiguous source phrases flagged | 100% | 3 of 3 (test copy 04; prompt v2 with both models and prompt v3) |
| AC10 | Validation report covers missing, ordering, ambiguity, hallucination | all four | yes |
| AC11 | First-to-final change recorded with reasons | yes | validation.md sections 2-4 (v1 -> v2 -> v3) |
| AC12 | Human reviewer sign-off | recorded | Aanchal Mehta, 12/29/2026 11:34 AM; validation extended afterwards with prompt v3 (re-read requested) |

## 6. Assumptions
- The user has an approved local or enterprise AI assistant that accepts pasted text.
- Sources are short enough to paste in one message.
- Sources are numbered and use words like WARNING and Decision; if not, a person should mark them first.

## 7. Edge cases
- Any-time rule that is not a sequential step (S3 4.9): kept at its source position with a note.
- Conditional branches that stop the process (S1 4.4, S2 4.4).
- No owner or evidence named in the source.
- Source with no warnings: the self-check should say "none".

## 8. Risks
| Risk | Mitigation |
|---|---|
| AI drops or invents controls | Prompt rules, traceability, compare prompt, human sign-off |
| Reviewer trusts the AI comparison blindly | Compare prompt states a human must confirm findings |
| Sensitive data pasted by mistake | README data rule; synthetic samples only |
