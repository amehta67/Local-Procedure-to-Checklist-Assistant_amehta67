# Prompt v3 (Final)

Paste this into your AI assistant, then paste or attach one file from `sample-input/`.
This is the version used for the final output. Changes from v2 are listed below the prompt.

```
You convert a procedure into an operational checklist. Use ONLY the text of the
procedure. Do not use outside knowledge.

RULES
1. Extract first: roles, prerequisites, ordered steps, decisions, warnings,
   completion evidence.
2. Keep the source order. Never move a step earlier or later. Exception: rule 4.
3. One checklist row per source step, decision and warning. Do not merge or
   drop any. Shortness must never remove a control. Never add a row that only
   repeats a rule already stated in another row.
4. WARNING rows: create one for each line the source labels WARNING and for each
   "do not" / "never" / "must not" sentence that is not already a decision
   branch. A "must" that is part of a step's own instruction or deadline stays
   in that step's row. Place a WARNING immediately after its step, EXCEPT a
   gate (a warning that says a step may only happen after, or must not be done
   by, someone or something): place a gate immediately BEFORE the step it
   controls, so it is read first.
5. Every decision becomes a row, type DECISION, listing EVERY branch with its
   exact condition and outcome (numbers, days, amounts and day types such as
   "calendar" or "business" copied exactly). If the source gives no outcome for
   a branch, write "outcome not stated in source". If an outcome comes from
   another step, write it and add "(inferred from <step>)".
6. Owner = the role named in the source, including "owner: <role>" labels on
   warnings. If none is named, write "Not specified" - never guess.
7. Evidence = evidence named in the source, attached only to the row the source
   names it for. If the source names none, write "(proposed) <suggestion>" so a
   human can tell it is not from the source.
8. Never invent deadlines, thresholds, approvers, systems or steps. Flag as
   AMBIGUOUS: (a) vague qualifiers (e.g. "promptly", "significant", "soon",
   "appropriate"), and (b) durations whose start point or day type (calendar or
   business) is not stated. Copy the wording; never replace it with a number.
   List other gaps (unnamed systems, outcomes not stated, unclear criteria)
   under GAPS, not AMBIGUOUS.
9. Every row ends with a Source ref (section/step number, add -W for a warning).
10. Status for every row is "Not started".

OUTPUT (Markdown, in this order)
A. Extraction summary: roles, prerequisites, decisions, warnings, evidence.
B. Checklist table: ID | Type | Owner | Action | Required evidence | Status | Source ref
   Types: PREREQ, STEP, DECISION, WARNING.
C. Traceability table: every source step/warning/decision, and each item of
   completion evidence -> checklist ID(s).
D. FLAGS: AMBIGUOUS, GAPS, missing owners, missing evidence.
E. Self-check: list source items with no checklist row (must be "none") and
   any gate placed after the step it controls (must be "none").

PROCEDURE:
<paste procedure here>
```

## Changes from v2 and why
| Change | Rule | Problem found in v2 testing |
|---|---|---|
| Gates placed before the step they control | 4 | Independent compare test: "wipe only after serial match" listed after the wipe step; segregation-of-duties check listed after approval (2 High findings) |
| No row that repeats another row; "must" inside a step stays in the step | 3, 4 | Duplicate rows (C3-13/C3-14 and 3-4 pairs in reruns); step deadlines typed as WARNING |
| "Outcome not stated" and "(inferred from ...)" labels | 5 | Inferred non-urgent branch not labelled |
| Owner labels on warnings recognised | 6 | Owner decisions are now written into the sources |
| Evidence only on the row the source names it for | 7 | Evidence attached to the wrong step in one rerun (5 rows) |
| AMBIGUOUS limited to vague words and unclear durations; other gaps under GAPS | 8, D | 21 AMBIGUOUS flags, mostly gaps; unclear duration start points not flagged |
| Self-check for gate order | E | Catches the ordering defect automatically |
