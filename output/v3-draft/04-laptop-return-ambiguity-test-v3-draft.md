# Checklist: SOP-IT-01-T Employee Laptop Return (Ambiguity Test Copy)

## A. Extraction summary

- Roles: Employee; Manager; IT Service Desk Technician ("Technician"); Asset Manager.
- Prerequisites:
  - 3.1 Employee has copied any needed work files to the shared drive.
  - 3.2 Employee knows the asset tag printed on the laptop.
- Ordered steps: 4.1 Employee submits "Device Return" ticket -> 4.2 Manager approves ticket promptly -> 4.3 Employee brings laptop and charger to IT Service Desk -> 4.4 Technician compares serial number with asset record -> 4.5 Technician inspects for significant physical damage -> 4.6 Technician runs approved secure-wipe tool -> 4.7 Technician saves wipe certificate to ticket -> 4.8 asset status is set to "In Stock" (no owner named) -> 4.9 Technician closes ticket soon after and gives Employee a return receipt.
- Decisions:
  - 4.4 Serial number match: does not match -> STOP, notify Asset Manager, leave ticket open; matches -> continue.
  - 4.5 Damage: if damaged -> photograph and attach photos to ticket; not damaged -> outcome not stated in source.
- Warnings (no owner labels in source):
  - 4.2-W: Do not release the device until the ticket is approved. (gate)
  - 4.3-W: Do not erase or reset the laptop yourself.
  - 4.6-W: Start the wipe only after the serial number match in 4.4 is confirmed. (gate)
- Evidence named in source: damage photos (4.5); wipe certificate (4.7); completion evidence (section 5): approved ticket, wipe certificate, updated asset record, return receipt.

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| T4-01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Employee confirmation in ticket that files are copied | Not started | 3.1 |
| T4-02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded in ticket | Not started | 3.2 |
| T4-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | (proposed) Ticket number with asset tag | Not started | 4.1 |
| T4-04 | STEP | Manager | Approve the ticket promptly. | Approved ticket | Not started | 4.2 |
| T4-05 | WARNING | Not specified | GATE: Do not release the device until the ticket is approved. | (proposed) Ticket approval visible before hand-over | Not started | 4.2-W |
| T4-06 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Hand-over noted in ticket | Not started | 4.3 |
| T4-07 | WARNING | Not specified | Do not erase or reset the laptop yourself. | (proposed) Technician note that device was received un-reset | Not started | 4.3-W |
| T4-08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial comparison result noted in ticket | Not started | 4.4 |
| T4-09 | DECISION | Technician | Serial number check. If the serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. If it matches -> continue. | (proposed) Match / no-match result and Asset Manager notification recorded in ticket | Not started | 4.4 |
| T4-10 | STEP | Technician | Inspect the laptop for significant physical damage. | (proposed) Inspection result noted in ticket | Not started | 4.5 |
| T4-11 | DECISION | Technician | Damage check. If damaged -> photograph it and attach the photos to the ticket. If not damaged -> outcome not stated in source. | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| T4-12 | WARNING | Not specified | GATE: Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Confirmed serial match recorded before wipe start | Not started | 4.6-W |
| T4-13 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe tool run log | Not started | 4.6 |
| T4-14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| T4-15 | STEP | Not specified | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| T4-16 | STEP | Technician | Close the ticket soon after and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: work files copied | T4-01 |
| 3.2 Prerequisite: asset tag known | T4-02 |
| 4.1 Submit ticket | T4-03 |
| 4.2 Manager approves promptly | T4-04 |
| 4.2-W Do not release device until approved | T4-05 |
| 4.3 Bring laptop and charger | T4-06 |
| 4.3-W Do not erase or reset yourself | T4-07 |
| 4.4 Compare serial number | T4-08 |
| 4.4 Decision: serial match / no match | T4-09 |
| 4.5 Inspect for significant physical damage | T4-10 |
| 4.5 Decision: if damaged, photograph and attach | T4-11 |
| 4.6-W Wipe only after serial match confirmed | T4-12 |
| 4.6 Run secure-wipe tool | T4-13 |
| 4.7 Save wipe certificate | T4-14 |
| 4.8 Asset status set to "In Stock" | T4-15 |
| 4.9 Close ticket soon after, give return receipt | T4-16 |
| Evidence (5): Approved ticket | T4-04 |
| Evidence (5): Wipe certificate | T4-14 |
| Evidence (5): Updated asset record | T4-15 |
| Evidence (5): Return receipt | T4-16 |

## D. FLAGS

AMBIGUOUS
- 4.2 "promptly" - vague qualifier; no time limit stated. (T4-04)
- 4.5 "significant" physical damage - vague qualifier; no criteria stated. (T4-10, T4-11)
- 4.9 "soon after" - vague qualifier; also the start point ("after" what) is not stated. (T4-16)

GAPS
- 4.4 No-match branch: what happens after the ticket is left open (who resolves, how the process resumes) is not stated. (T4-09)
- 4.5 Not-damaged branch: outcome not stated in source; whether damage below "significant" is recorded is not stated. (T4-11)
- 4.6 "approved secure-wipe tool" is not named. (T4-13)
- 4.4 / 4.8 The system holding the "asset record" is not named. (T4-08, T4-15)
- 3.1 The "shared drive" location is not named; no check of the prerequisite is assigned. (T4-01)
- 4.9 Form of the return receipt and how it is given is not stated. (T4-16)

Missing owners
- 4.2-W (T4-05): no owner label in source -> "Not specified".
- 4.3-W (T4-07): no owner label in source -> "Not specified".
- 4.6-W (T4-12): no owner label in source -> "Not specified".
- 4.8 (T4-15): step is written in passive voice with no role -> "Not specified".

Missing evidence (source names none; proposed evidence used)
- T4-01, T4-02, T4-03, T4-05, T4-06, T4-07, T4-08, T4-09, T4-10, T4-12, T4-13.

## E. Self-check

- Source items with no checklist row: none.
- Gates placed after the step they control: none. (4.2-W T4-05 is before 4.3 T4-06; 4.6-W T4-12 is before 4.6 T4-13.)
