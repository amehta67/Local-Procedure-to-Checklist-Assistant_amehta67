# Local Procedure Checklist Assistant

Turn a business procedure (SOP) into an actionable checklist with an AI assistant, without losing mandatory controls, warnings or decision points. Everything runs from this folder. No code, database, cloud or paid service.

## Prerequisites
- This folder on your laptop.
- A text editor (Notepad or VS Code) and, optionally, Excel to open the CSV.
- An AI assistant that your organisation approves for this use (for example Copilot Chat).
- **Data rule:** use only synthetic or sanitized procedures. Never paste real names, customer data, credentials or confidential material.

## Folder map
| Path | What it is |
|---|---|
| `sample-input/` | Three synthetic procedures (simple, medium, complex) plus `04-...ambiguity-test.md` for retesting vague wording |
| `prompts/` | `prompt-v1-initial.md` (first), `prompt-v2-refined.md` (second), `prompt-v3-final.md` (**use this one**), `prompt-compare-validate.md` |
| `output/v1/` | First output: prompt v1 on samples 01-03 |
| `output/v2/`, `output/v3-draft/` | Intermediate iterations with their compare-test reports |
| `output/final/` | Final output from prompt v3: checklists, `traceability.md`, `all-checklists.csv`, `compare-report.md` |
| `output/rerun/` | Robustness reruns (default model): prompts v1, v2 and v3, including the ambiguity test copy |
| `output/rerun-opus/` | Robustness reruns of prompts v1 and v2 with Claude Opus 5.5 |
| `spec.md`, `plan.md`, `tasks.md` | Requirements, approach, work status |
| `validation.md` | Test results, corrections, unsupported AI assumptions |

## Step by step
1. **Pick a procedure.** Open a file in `sample-input/`, or put your own sanitized procedure there as a `.md` or `.txt` file. Numbered steps and words like WARNING and Decision work best.
2. **Generate the checklist.** Open `prompts/prompt-v3-final.md`, copy the text in the box, and paste it into your AI assistant. Replace `<paste procedure here>` with the procedure text. Send it.
3. **Save the result.** Copy the answer into a new file in `output/`, for example `output/final/my-checklist.md`. For a spreadsheet, copy the table into Excel and save as CSV.
4. **Compare with the source.** Open `prompts/prompt-compare-validate.md`, copy it, and paste the source and your checklist where indicated. The assistant lists missing, out-of-order, ambiguous and unsupported items.
5. **Check it yourself.** Read each finding against the source. The AI can be wrong. Look at the FLAGS section and every row marked "(proposed)" or "Not specified".
6. **Refine and rerun.** If problems repeat, add a rule to a copy of the prompt (for example `prompt-v4.md`) and rerun the same procedures. Compare old and new results.
7. **Record changes.** In `validation.md`, write what changed between the first and final output, and why.
8. **Sign off.** A person approves the checklist before it is used for real work.

## How to read a checklist
- **Type:** PREREQ (before you start), STEP, DECISION (branches), WARNING (a control that must not be broken; placed before the step it restricts, marked "(moved before ...)" if moved).
- **Owner:** role named in the source. "Not specified" means the source gave none.
- **Required evidence:** what proves it was done. "(proposed)" means the AI suggested it and the source did not require it.
- **Status:** all rows start "Not started". Change to In progress or Done as you work.
- **Source ref:** the step number in the source. Use [traceability.md](output/final/traceability.md) to confirm nothing was skipped.

## Results summary
Measured on genuine runs of each prompt on the same final sources (details in [validation.md](validation.md)):
- **First output (prompt v1):** steps in order and nothing invented, but 8 of 17 deadlines and thresholds altered (e.g. "10 calendar days" became "10 days"), 3 rules dropped, one condition dropped (exemption made unconditional), all 9 warnings merged into steps, and 13 AI-suggested evidence items shown as if required.
- **Final output (prompt v3):** 17 of 17 values exact, 9 of 9 warnings as their own rows and placed before the step they restrict, 57 rows all with an owner and source ref, 72 source items traced, every AI suggestion labelled "(proposed)".
- **Independent test:** the compare prompt, run by a separate agent, found 17 issues (2 High) in v2 and 3 (0 High, nothing missing or unsupported) in the final output. The 3 remaining are source ambiguities, noted for the procedure owner.