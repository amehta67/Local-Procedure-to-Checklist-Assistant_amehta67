# validation.md

Status: Signed off by Aanchal Mehta, 12/29/2026 11:34 AM. Re-confirmed by Aanchal Mehta (date 12/29/2026, time 11:34 AM as given) after the independent rerun in section 2. The Claude Opus 5.5 rerun in section 2b was added afterwards.

## 1. How this was validated
Two stages:
1. **Stage 1 - illustrative first run.** The assistant that wrote this project produced a first-pass v1 checklist for samples 01-03 ([output/v1/](output/v1)) and the refined v2 checklists ([output/final/](output/final)). The v1 files were written while the assistant already knew the sources and the refined rules, so they exaggerate what a first run produces. **Their defect counts are NOT a measurement.** They are kept only as an example of what a weak first run can look like.
2. **Stage 2 - independent rerun (the measurement).** Two separate AI agents, each in a fresh context that could not see the earlier outputs, ran the prompts literally on all four sources: [v1](prompts/prompt-v1-initial.md) and [v2](prompts/prompt-v2-refined.md). Results: [output/rerun/v1/](output/rerun/v1) and [output/rerun/v2/](output/rerun/v2). The assistant then compared each result with its source line by line, using the checks in the [compare prompt](prompts/prompt-compare-validate.md). A person should still spot-check this comparison.

Sources: samples 01-03 plus [04-laptop-return-ambiguity-test.md](sample-input/04-laptop-return-ambiguity-test.md), a copy of 01 with three vague phrases ("promptly", "significant", "soon after") and one step with no owner (4.8).
Data: synthetic only. Limitation: stage 2 used the session's default subagent model; stage 2b repeated it with Claude Opus 5.5 (section 2b). Both were run from the same assistant tool; an assistant from another vendor was not tried.

## 2. Independent rerun results (measured)

| Check (4 sources) | Prompt v1 | Prompt v2 |
|---|---|---|
| Missing steps, branches, warnings, prerequisites | 0 | 0 |
| Incorrect ordering | 0 | 0 |
| Source warnings kept (12 = 9 + 3 in test copy) | 12 of 12, but merged into step rows | 12 of 12, each its own row |
| Decision branches kept | all | all |
| Vague phrases flagged (test copy, 3 phrases) | 0 of 3 (copied silently, not converted to numbers) | 3 of 3 |
| Step with no owner left as "Not specified" (test 4.8) | Yes | Yes |
| Owner assigned with no source support | 3 | 0 |
| Evidence attached to the wrong step | 0 | 5 |
| Redundant duplicate rows | 0 | 3 |
| Source ref on each row | No | Yes |
| Traceability table | No | Yes (omits Section 5 completion evidence, which is not a step) |
| FLAGS and self-check sections | No | Yes |

### Findings, prompt v1 (independent run)
- Kept every control and the right order. My stage 1 claim that v1 loses warnings and reorders steps was **not reproduced**.
- Unsupported owners: S2 completion-evidence row owned by "AP Clerk"; S3 completion-evidence row owned by "Privacy Officer"; S3 prerequisite 3.1 owned by "Intake Analyst" (source names no owner for 3.1).
- Vague phrases ("promptly", "significant", "soon after") passed through unflagged.
- Warnings are embedded in step text, so they cannot be ticked off separately.
- No source refs, traceability or self-check.

### Findings, prompt v2 (independent run)
- Evidence attached to the wrong step: S1 and test copy step 4.1 "Approved ticket" (should be the ticket), step 4.4 "Updated asset record" (not a comparison result); S3 step 4.1 "Closed register entry" (should be the register entry). 5 rows in total.
- Duplicate rows: S2 duplicate check (D2 and W1), S2 PO-raiser rule (D4 and W2), S3 urgent response (D3 repeats S6).
- Invented "otherwise" branches that say "no further action is specified". Harmless but noisy.
- Warning rows say "Not specified" for owner, which is strict and correct.
- Section 5 completion evidence has no checklist row.
- Used the owner-defined values correctly: 3 calendar days, the urgent definition, the redaction standard, and the C3-02/C3-03 owners as they stood at run time. Both reruns used the interim swapped owners for S3 3.2/3.3. The source was later set back by meaning (section 4), so the S3 rerun files show the older owners for those two prerequisites only. No conclusion depends on this.

### Conclusion
v1 already preserves controls on these samples. v2's measurable gains are: ambiguity flagging, separate warning rows, source refs, traceability and self-check. v2 also introduces its own small defects (evidence placement, duplicates). Recommended prompt change for next time: "Attach evidence only to the step the source names it for; do not repeat a warning as a decision row."

## 2b. Second independent rerun - Claude Opus 5.5
Same method, same four sources, two fresh agents explicitly running Claude Opus 5.5. Results: [output/rerun-opus/v1/](output/rerun-opus/v1) and [output/rerun-opus/v2/](output/rerun-opus/v2). Run on 12/29/2026, before the C3-02/C3-03 owners were set back by meaning (section 4).

| Check (4 sources) | Opus v1 | Opus v2 | Default model v1 / v2 (section 2) |
|---|---|---|---|
| Missing steps, branches, warnings, prerequisites | 0 | 0 | 0 / 0 |
| Incorrect ordering | 0 | 0 | 0 / 0 |
| Source warnings kept (12) | 12, merged into step rows | 12, each its own row | same |
| Vague phrases flagged (test copy, 3) | 0 of 3 | 3 of 3 | 0 / 3 |
| Test 4.8 (no owner) left "Not specified" | No - assigned "Technician" | Yes | Yes / Yes |
| Owner assigned with no source support | 1 (test 4.8) | 0 invented roles; 7 warning rows given the parent step's owner (inferred, against rule 6) | 3 / 0 |
| Evidence attached to the wrong step | 0 | 0 | 0 / 5 |
| Redundant duplicate rows | 0 | 4 pairs (S2 4.2 decision/warning, S2 4.5 SoD warning/decision, S3 4.6 urgency decision/warning, S3 4.9 extension decision/warning) | 0 / 3 |
| Section 5 completion evidence traced | Listed, not traced | Yes | No / No |
| Non-vague items flagged as AMBIGUOUS (noise) | - | Many (e.g. tool not named, currency, clock start) | - / none |
| Invented steps, numbers or deadlines | 0 | 0 | 0 / 0 |

### Findings, Opus
- Both prompts kept every control in the right order, as in section 2. The control-loss claim of stage 1 is again not reproduced.
- Opus v1 owned test step 4.8 to "Technician" although the source names nobody. This is the kind of silent assumption v2 is designed to stop.
- Opus v2 flagged all 3 test vague phrases. It also raised many extra flags, some useful (start point of "3 calendar days" in S2 4.5 and of retention in S3 4.12), most noise.
- Opus v2 independently flagged the C3-02/C3-03 owners as "look swapped - confirm with procedure owner". The owner then reset them by meaning (section 4).
- Opus v2 treated every "must" sentence as a separate WARNING row, as rule 4 says, which caused the duplicate pairs. Rules 4 and 5 overlap.

### Cross-model conclusion
- Stable across both models: v1 and v2 keep all controls and order; v2 flags vague wording (3 of 3 both times) and v1 does not (0 of 3 both times).
- Model-dependent: evidence placement (default model v2 had 5 errors, Opus v2 none), duplicate rows (3 vs 4 pairs) and owner strictness on warnings.
- Recommended prompt v3 changes (not applied, to keep this validation reproducible):
  1. "A 'must' sentence that is already a step or decision is not repeated as a WARNING row."
  2. "Attach evidence only to the step the source names it for."
  3. "Flag as AMBIGUOUS only vague qualifiers (e.g. promptly, significant, soon, appropriate). List other gaps under a separate GAPS heading."

## 3. Review of the assistant-written final checklists (output/final)
Compared with the sources after the independent rerun:
| Finding | Category | Action |
|---|---|---|
| C3-01 owner "Intake Analyst" is not in the source (3.1 names no owner) | Unsupported | Corrected to "Not specified" |
| 9 warning rows had an owner not named in the source (C1-05, C1-07, C1-11, C2-07, C2-11, C3-07, C3-13, C3-15, C3-18) | Unsupported (inferred) | Confirmed by owner 12/29/2026; kept, with a note in each checklist's Flags |
| Missing, ordering, hallucinated steps or numbers | - | None found |
| Source items traced | - | 56 of 56 (traceability.md) |
| Rows with source ref | - | 56 of 56 |
| Warnings kept | - | 9 of 9 |
| Evidence marked "(proposed)" | - | 22 rows; accepted by owner 12/29/2026 |

## 4. Owner decisions applied (12/29/2026)
- S2 4.5: approval within 3 calendar days (replaced "promptly").
- S3 4.6: urgent = Requester states a legal or time-critical need; response within 3 calendar days.
- S3 4.7: redact names, IDs and contact details of other individuals.
- Owners: C2-01 Procurement Officer; C3-02 Privacy Case Registrar; C3-03 Data Owner; C3-22 Privacy Officer. C3-02/C3-03 were swapped once on request, then set back by meaning (owner's final choice, 12/29/2026) after the Opus run flagged the swapped version.
- 9 inferred warning owners confirmed by the owner.
- All 22 "(proposed)" evidence entries accepted.

## 5. Ambiguity retest
The samples no longer contain undefined phrases, so a test copy (sample 04) was created. Prompt v2 flagged all 3 phrases with both models and invented no values. Prompt v1 flagged none with either model. For step 4.8, which names no owner, v2 kept "Not specified" with both models. Opus v1 assigned "Technician" instead. The test copy has no checklist in output/final. Its v2 results are in [output/rerun/v2/](output/rerun/v2/04-laptop-return-ambiguity-test-v2.md) and [output/rerun-opus/v2/](output/rerun-opus/v2/04-laptop-return-ambiguity-test-v2.md).

## 6. Stage 1 illustrative first run (not measured)
For reference, the stage 1 v1 files in [output/v1/](output/v1) were hand-built examples of typical first-run failures: dropped warnings, a wrong order, invented numbers and owners, and an invented regulator-notification step. Do not cite their counts as evidence about the prompts.

## 7. Open items
None blocking. Optional follow-ups:
1. Create prompt v3 with the three changes in section 2b and rerun.
2. Try the prompts in an assistant from a different vendor.
