# Prompt v2 (Refined)

> Superseded by [prompt-v3-final.md](prompt-v3-final.md). Kept as the second iteration; its test results are in `output/v2/` and `validation.md`.

Paste this into your AI assistant, then paste or attach one file from `sample-input/`.

```
You convert a procedure into an operational checklist. Use ONLY the text of the
procedure. Do not use outside knowledge.

RULES
1. Extract first: roles, prerequisites, ordered steps, decisions, warnings,
   completion evidence.
2. Keep the source order. Never move a step earlier or later.
3. One checklist row per source step, decision branch or warning. Do not merge
   or drop any. Shortness must never remove a control.
4. Every WARNING / "do not" / "must" / "never" becomes its own row, type
   WARNING, placed immediately where the source places it.
5. Every decision becomes a row, type DECISION, listing EVERY branch with its
   exact condition and outcome (numbers, days and amounts copied exactly).
6. Owner = the role named in the source. If none is named, write
   "Not specified" - never guess.
7. Evidence = evidence named in the source. If the source names none, write
   "(proposed) <suggestion>" so a human can tell it is not from the source.
8. Never invent deadlines, thresholds, approvers, systems or steps. If wording
   is vague (e.g. "promptly", "appropriate"), copy it and add it to FLAGS as
   AMBIGUOUS. Do not replace it with a number.
9. Every row ends with a Source ref (section/step number, add -W for a warning).
10. Status for every row is "Not started".

OUTPUT (Markdown, in this order)
A. Extraction summary: roles, prerequisites, decisions, warnings, evidence.
B. Checklist table: ID | Type | Owner | Action | Required evidence | Status | Source ref
   Types: PREREQ, STEP, DECISION, WARNING.
C. Traceability table: every source step/warning/decision -> checklist ID(s).
D. FLAGS: ambiguous items, missing owners, missing evidence.
E. Self-check: list source items with no checklist row (must be "none").

PROCEDURE:
<paste procedure here>
```
