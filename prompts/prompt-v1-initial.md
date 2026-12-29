# Prompt v1 (Initial)

Paste this into your AI assistant, then paste or attach one file from `sample-input/`.

```
Read the procedure below and turn it into a checklist.
Include the roles, prerequisites, steps, decisions, warnings and completion evidence.
Make the checklist short and easy to use.
Use a table with Owner, Action, Evidence and Status.

PROCEDURE:
<paste procedure here>
```

## Known weaknesses
Measured on genuine runs (see validation.md sections 2-4). v1 keeps steps in order but
- shortens precise values (7 of 17 changed, e.g. "calendar" dropped)
- drops some rules (2 items)
- merges warnings into step rows
- shows AI-suggested evidence as if required (13 items)
- does not flag vague wording (0 of 3 in the test copy)
- has no source refs, traceability or self-check
The "keep it short" wording and the missing exact-copy and no-invention rules are the likely causes.
