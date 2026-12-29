# tasks.md

Legend: Done = created and checked in this repository. Pending = needs the human.

| ID | Task | Maps to | Status |
|---|---|---|---|
| T1 | Draft spec.md | R1-R10 | Done |
| T2 | Draft plan.md | R7, R8 | Done |
| T3 | Human approval of spec and plan | Gate | Done (owner instructed to proceed to completion, 2026-12-29) |
| T4 | Create 3 synthetic sources | R2, R10, AC1 | Done |
| T5 | Write prompt v1 (initial) | R3, R4 | Done |
| T6 | First run on all three sources, save to output/v1 | R8 | Done (genuine prompt v1 run on the final sources) |
| T7 | Write compare prompt | R7 | Done |
| T8 | Compare v1 with sources, log defects | R7, AC10 | Done |
| T9 | Write prompt v2 (refined) from findings | R3, R8 | Done |
| T10 | Rerun all three with v2 | R5, R9, AC2 | Done (genuine run; kept in output/v2) |
| T11 | Generate all-checklists.csv (57 rows) | R9 | Done |
| T12 | Build traceability.md | R6, AC5, AC6 | Done |
| T13 | Compare v2 with sources | AC3-AC9 | Done |
| T14 | Write validation.md (results, corrections, assumptions) | R8, AC10, AC11 | Done |
| T15 | Write README.md | R1 | Done |
| T16 | Update speckit audit and state records | Governance | Done |
| T17 | Independent rerun of prompts v1 and v2 on all sources, compare with sources | R8 | Done (separate agent contexts; results in output/rerun/ and validation.md) |
| T18 | Reviewer sign-off in validation.md | AC12 | Done: Aanchal Mehta, 12/29/2026 11:34 AM; re-confirmed after rerun |
| T19 | Ambiguity retest with test copy (sample 04) | AC9 | Done |
| T20 | Confirm warning owners; set C3-02/C3-03 owners | AC8 | Done (now written into the sources) |
| T21 | Second independent rerun with Claude Opus 5.5 | R8 | Done (output/rerun-opus/, validation.md section 7) |
| T22 | Independent compare test of v2 output | R7 | Done (17 findings, 2 High; output/v2/compare-report-v2.md) |
| T23 | Write prompt v3 from test findings; rerun, retest and refine until 0 High and nothing missing or unsupported | R3, R8 | Done (output/v3-draft, output/final, validation.md section 3) |
| T24 | Write owner decisions into the sources | AC8 | Done (validation.md section 7) |
| T25 | Rerun prompt v1 on final sources for a like-for-like first-vs-final comparison | R8, AC11 | Done |
| T26 | Reviewer additions for remaining compare findings | R7 | Done (section F of checklists 02 and 03) |
