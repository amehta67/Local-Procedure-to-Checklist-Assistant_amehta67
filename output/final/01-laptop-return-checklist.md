# Checklist: SOP-IT-01 Employee Laptop Return (v2, final)

Source: [01-laptop-return-simple.md](../../sample-input/01-laptop-return-simple.md) | Prompt: v2

## A. Extraction summary
- Roles: Employee, Manager, IT Service Desk Technician, Asset Manager
- Prerequisites: work files on shared drive; asset tag known
- Decisions: serial number match / mismatch (4.4)
- Warnings: 4.2 (no release before approval), 4.3 (no self-erase), 4.6 (wipe only after match)
- Completion evidence: approved ticket, wipe certificate, updated asset record, return receipt

## B. Checklist
| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C1-01 | PREREQ | Employee | Copy needed work files to the shared drive | (proposed) Employee note on ticket | Not started | 3.1 |
| C1-02 | PREREQ | Employee | Find the asset tag printed on the laptop | (proposed) Asset tag recorded | Not started | 3.2 |
| C1-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag | Ticket | Not started | 4.1 |
| C1-04 | STEP | Manager | Approve the ticket within 2 business days | Approved ticket | Not started | 4.2 |
| C1-05 | WARNING | Employee | Do NOT release the device until the ticket is approved | Approved ticket exists before handover | Not started | 4.2-W |
| C1-06 | STEP | Employee | Bring laptop and charger to the IT Service Desk | (proposed) Handover noted on ticket | Not started | 4.3 |
| C1-07 | WARNING | Employee | Do NOT erase or reset the laptop yourself | None named in source | Not started | 4.3-W |
| C1-08 | STEP | Technician | Compare laptop serial number with the asset record | (proposed) Result noted on ticket | Not started | 4.4 |
| C1-09 | DECISION | Technician | Serial does NOT match: STOP, notify Asset Manager, leave ticket open. Serial matches: continue | (proposed) Notification to Asset Manager | Not started | 4.4-D |
| C1-10 | STEP | Technician | Inspect for physical damage. If damaged, photograph and attach photos to the ticket | Photos on ticket (if damaged) | Not started | 4.5 |
| C1-11 | WARNING | Technician | Start the wipe ONLY after the serial match (C1-09) is confirmed | None named in source | Not started | 4.6-W |
| C1-12 | STEP | Technician | Run the approved secure-wipe tool | Wipe certificate | Not started | 4.6 |
| C1-13 | STEP | Technician | Save the wipe certificate to the ticket | Wipe certificate on ticket | Not started | 4.7 |
| C1-14 | STEP | Technician | Set asset status to "In Stock" | Updated asset record | Not started | 4.8 |
| C1-15 | STEP | Technician | Close the ticket and give the Employee a return receipt | Return receipt; closed ticket | Not started | 4.9 |
| C1-16 | STEP | Technician | Confirm all completion evidence is present: approved ticket, wipe certificate, updated asset record, return receipt | All four items | Not started | 5 |

## D. Flags
- Ambiguous: none.
- Missing owner: none. Warning owners for C1-05, C1-07, C1-11 are not named in the source; they were inferred from the parent step and confirmed by the owner on 12/29/2026.
- Missing evidence in source (marked "(proposed)"): C1-01, C1-02, C1-06, C1-08, C1-09.

## E. Self-check
Source items with no checklist row: none.
