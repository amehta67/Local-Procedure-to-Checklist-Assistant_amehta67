# Prompt: Compare Checklist With Source

Run this after generating a checklist. Paste the source and the checklist.

```
Compare the CHECKLIST with the SOURCE. Use only the SOURCE as truth.
Report these categories, each with the source ref and checklist ID:
1. MISSING - source step, decision branch, warning, prerequisite or evidence
   that has no checklist row.
2. ORDER - checklist rows in a different order than the source, or a step
   that happens before a gate the source requires first.
3. AMBIGUOUS - vague source wording that the checklist silently turned into a
   specific value, or left unflagged.
4. UNSUPPORTED - anything in the checklist (owner, deadline, number, step,
   system, outcome) that is not in the source or contradicts it.
For each finding give: category, severity (High if a mandatory control),
evidence quote from the source, and a suggested correction.
If a category has no findings, write "None found".

SOURCE:
<paste source>

CHECKLIST:
<paste checklist>
```

A human must confirm every finding. The comparison itself can be wrong.
