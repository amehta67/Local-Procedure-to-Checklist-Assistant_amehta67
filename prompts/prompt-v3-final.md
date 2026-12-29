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
   in that step's row. Place each WARNING at whichever comes first: (a) its
   source position (immediately after its step), or (b) immediately BEFORE the
   first step it restricts (for example "only after ...", "must not approve",
   "do not send ... as an email attachment" restrict how or when that step is
   done), so it is read before acting. Never place a warning later than its
   source position. Mark a moved warning "(moved before <step>)".
5. Every decision becomes a row, type DECISION, listing EVERY branch with its
   exact condition and outcome (numbers, days, amounts, day types such as
   "calendar" or "business", and quantifiers such as "each", "every", "once",
   "all", "both" copied exactly). If the source gives no outcome for
   a branch, write "outcome not stated in source". Do not fill a missing outcome
   from another step; mention the related step under GAPS instead. If a branch
   outcome is an action by a different role (for example an approval or a
   decision by another role), also add a STEP row for that action, owned by that
   role, directly after the DECISION row.
6. Owner = the role named in the source, including "owner: <role>" labels on
   warnings. The owner of a DECISION row is the role that performs the step the
   decision belongs to, unless the source names a different role as deciding.
   If no role is named, write "Not specified" - never guess.
7. Evidence = evidence named in the source, attached only to the row the source
   names it for. If the source names none, write "(proposed) <suggestion>" so a
   human can tell it is not from the source.
8. Never invent deadlines, thresholds, approvers, systems or steps. Flag as
   AMBIGUOUS: (a) vague qualifiers (e.g. "promptly", "significant", "soon",
   "appropriate", "time-critical", "any needed"), (b) durations whose start
   point or day type (calendar or business) is not stated, (c) words whose
   scope is unclear (e.g. a plural that could also cover other steps, an
   undefined action verb such as "release", a list in brackets that may be
   examples only). Copy the wording; never replace it with a number.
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
E. Self-check: list source items with no checklist row (must be "none"), any
   warning placed after a step it restricts (must be "none"), and any warning
   placed later than its source position (must be "none").

PROCEDURE:
<paste procedure here>
```

## Changes from v2 and why
| Change | Rule | Problem found in testing |
|---|---|---|
| A warning goes before the first step it restricts, never later than its source position | 4 | v2 compare test: "wipe only after serial match" after the wipe step; segregation-of-duties check after approval (2 High). v3 draft: identity and disclosure gates pushed later than the source (2 Medium). Later test: "do not erase/reset" and "do not email personal data" after the step they restrict (2 Medium) |
| Action by another role in a decision branch gets its own STEP row | 5 | Finance Manager / Finance Director approvals and Legal Counsel's decision existed only inside another role's decision row |
| No row that repeats another row; "must" inside a step stays in the step | 3, 4 | Duplicate rows (C3-13/C3-14 and 3-4 pairs in reruns); step deadlines typed as WARNING |
| "Outcome not stated in source"; no outcome filled in from another step | 5 | Unlabelled inferred branch (v2); inferred branch written as an outcome (v3 draft) |
| Owner labels on warnings recognised; DECISION owner = role performing the step, unless the source names another decider | 6 | Owner decisions now written into the sources; v3 draft gave the urgency decision to the Data Owner without source support; a stricter wording left 6 in-step decisions unowned |
| Evidence only on the row the source names it for | 7 | Evidence attached to the wrong step in one rerun (5 rows) |
| Quantifiers ("each", "once", "all", "both") copied exactly | 5 | Second v3 test: "Each Data Owner" shortened to "Data Owner" |
| AMBIGUOUS covers vague words, unclear durations and unclear scope; other gaps under GAPS | 8, D | 21 AMBIGUOUS flags in v2, mostly gaps; start points, "time-critical", "any needed", plural "Approvals" not flagged |
| Self-check for gate order and late warnings | E | Catches the ordering defects automatically |

The v3 draft (before the rule 4, 5, 6 and 8 corrections above) and its test report are kept in `output/v3-draft/`.
