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
| `prompts/` | `prompt-v1-initial.md`, `prompt-v2-refined.md`, `prompt-compare-validate.md` |
| `output/v1/` | First output: prompt v1 run on samples 01-03 |
| `output/final/prompt-v2-raw/` | Final prompt output before human review |
| `output/rerun/` | Robustness reruns of prompts v1 and v2 on all four sources (default model) |
| `output/rerun-opus/` | Same reruns with Claude Opus 5.5 |
| `output/final/` | Final checklists, `traceability.md`, `all-checklists.csv` |
| `spec.md`, `plan.md`, `tasks.md` | Requirements, approach, work status |
| `validation.md` | Test results, corrections, unsupported AI assumptions |

## Step by step
1. **Pick a procedure.** Open a file in `sample-input/`, or put your own sanitized procedure there as a `.md` or `.txt` file. Numbered steps and words like WARNING and Decision work best.
2. **Generate the checklist.** Open `prompts/prompt-v2-refined.md`, copy the text in the box, and paste it into your AI assistant. Replace `<paste procedure here>` with the procedure text. Send it.
3. **Save the result.** Copy the answer into a new file in `output/`, for example `output/final/my-checklist.md`. For a spreadsheet, copy the table into Excel and save as CSV.
4. **Compare with the source.** Open `prompts/prompt-compare-validate.md`, copy it, and paste the source and your checklist where indicated. The assistant lists missing, out-of-order, ambiguous and unsupported items.
5. **Check it yourself.** Read each finding against the source. The AI can be wrong. Look at the FLAGS section and every row marked "(proposed)" or "Not specified".
6. **Refine and rerun.** If problems repeat, add a rule to a copy of the prompt (for example `prompt-v3.md`) and rerun the same procedures. Compare old and new results.
7. **Record changes.** In `validation.md`, write what changed between the first and final output, and why.
8. **Sign off.** A person approves the checklist before it is used for real work.

## How to read a checklist
- **Type:** PREREQ (before you start), STEP, DECISION (branches), WARNING (a control that must not be broken).
- **Owner:** role named in the source. "Not specified" means the source gave none.
- **Required evidence:** what proves it was done. "(proposed)" means the AI suggested it and the source did not require it.
- **Status:** all rows start "Not started". Change to In progress or Done as you work.
- **Source ref:** the step number in the source. Use [traceability.md](output/final/traceability.md) to confirm nothing was skipped.

## Results summary
Measured on genuine runs of both prompts (details in [validation.md](validation.md)):
- **First output (prompt v1):** kept the steps in order and invented nothing, but changed 7 of 17 deadlines and thresholds (e.g. "10 calendar days" became "10 days"), dropped 2 rules, merged all 9 warnings into steps, and showed 13 AI-suggested evidence items as if required.
- **Final output (prompt v2):** kept 17 of 17 values exactly, all 9 warnings as their own rows, every AI suggestion labelled "(proposed)", 58 rows with source refs and 72 source items traced. One duplicate row remains.
- **Robustness:** two more reruns, including one on Claude Opus 5.5, gave the same core result; prompt v2 flagged 3 of 3 vague phrases in the test copy every time.
