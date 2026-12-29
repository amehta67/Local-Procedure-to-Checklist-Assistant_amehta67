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
Independent rerun (see validation.md): v1 keeps controls on the samples but
- does not flag vague wording (0 of 3 in the test copy)
- merges warnings into step rows
- has no source refs, traceability or self-check
- assigned owners the source does not name (3 rows)
The "keep it short" wording and the missing no-invention rule are the likely causes.
