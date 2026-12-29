# Checklist: SOP-IT-01 Employee Laptop Return (Simple)

## A. Extraction summary

- Roles: Employee; Manager; IT Service Desk Technician ("Technician"); Asset Manager.
- Prerequisites:
  - 3.1 Employee has copied any needed work files to the shared drive.
  - 3.2 Employee knows the asset tag printed on the laptop.
- Ordered steps: 4.1 submit "Device Return" ticket -> 4.2 Manager approves within 2 business days -> 4.3 Employee brings laptop and charger to IT Service Desk -> 4.4 Technician compares serial number with asset record -> 4.5 Technician inspects for physical damage -> 4.6 Technician runs approved secure-wipe tool -> 4.7 Technician saves wipe certificate to ticket -> 4.8 Technician sets asset status to "In Stock" -> 4.9 Technician closes ticket and gives Employee a return receipt.
- Decisions:
  - 4.4 Serial number match: does not match -> STOP, notify Asset Manager, leave ticket open; matches -> continue.
  - 4.5 Damage: if damaged -> photograph and attach photos to ticket; not damaged -> outcome not stated in source.
- Warnings:
  - 4.2-W (owner: Employee): Do not release the device until the ticket is approved. (gate)
  - 4.3-W (owner: Employee): Do not erase or reset the laptop yourself.
  - 4.6-W (owner: Technician): Start the wipe only after the serial number match in 4.4 is confirmed. (gate)
- Evidence named in source: damage photos (4.5); wipe certificate (4.7); completion evidence (section 5): approved ticket, wipe certificate, updated asset record, return receipt.

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C1-01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Employee confirmation in ticket that files are copied | Not started | 3.1 |
| C1-02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded in ticket | Not started | 3.2 |
| C1-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | (proposed) Ticket number with asset tag | Not started | 4.1 |
| C1-04 | STEP | Manager | Approve the ticket within 2 business days. | Approved ticket | Not started | 4.2 |
| C1-05 | WARNING | Employee | GATE: Do not release the device until the ticket is approved. | (proposed) Ticket approval visible before hand-over | Not started | 4.2-W |
| C1-06 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Hand-over noted in ticket | Not started | 4.3 |
| C1-07 | WARNING | Employee | Do not erase or reset the laptop yourself. | (proposed) Technician note that device was received un-reset | Not started | 4.3-W |
| C1-08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial comparison result noted in ticket | Not started | 4.4 |
| C1-09 | DECISION | Technician | Serial number check. If the serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. If it matches -> continue. | (proposed) Match / no-match result and Asset Manager notification recorded in ticket | Not started | 4.4 |
| C1-10 | STEP | Technician | Inspect the laptop for physical damage. | (proposed) Inspection result noted in ticket | Not started | 4.5 |
| C1-11 | DECISION | Technician | Damage check. If damaged -> photograph it and attach the photos to the ticket. If not damaged -> outcome not stated in source. | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| C1-12 | WARNING | Technician | GATE: Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Confirmed serial match recorded before wipe start | Not started | 4.6-W |
| C1-13 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe tool run log | Not started | 4.6 |
| C1-14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| C1-15 | STEP | Technician | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| C1-16 | STEP | Technician | Close the ticket and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: work files copied | C1-01 |
| 3.2 Prerequisite: asset tag known | C1-02 |
| 4.1 Submit ticket | C1-03 |
| 4.2 Manager approves within 2 business days | C1-04 |
| 4.2-W Do not release device until approved | C1-05 |
| 4.3 Bring laptop and charger | C1-06 |
| 4.3-W Do not erase or reset yourself | C1-07 |
| 4.4 Compare serial number | C1-08 |
| 4.4 Decision: serial match / no match | C1-09 |
| 4.5 Inspect for physical damage | C1-10 |
| 4.5 Decision: if damaged, photograph and attach | C1-11 |
| 4.6-W Wipe only after serial match confirmed | C1-12 |
| 4.6 Run secure-wipe tool | C1-13 |
| 4.7 Save wipe certificate | C1-14 |
| 4.8 Set asset status "In Stock" | C1-15 |
| 4.9 Close ticket, give return receipt | C1-16 |
| Evidence (5): Approved ticket | C1-04 |
| Evidence (5): Wipe certificate | C1-14 |
| Evidence (5): Updated asset record | C1-15 |
| Evidence (5): Return receipt | C1-16 |

## D. FLAGS

AMBIGUOUS
- 4.2 "within 2 business days" - start point not stated (e.g. from ticket submission is not specified). (C1-04)

GAPS
- 4.4 No-match branch: what happens after the ticket is left open (who resolves, how the process resumes) is not stated. (C1-09)
- 4.5 Not-damaged branch: outcome not stated in source. (C1-11)
- 4.5 Criteria for "physical damage" not defined. (C1-10, C1-11)
- 4.6 "approved secure-wipe tool" is not named. (C1-13)
- 4.4 / 4.8 The system holding the "asset record" is not named. (C1-08, C1-15)
- 3.1 The "shared drive" location is not named; no check of the prerequisite is assigned. (C1-01)
- 4.9 Form of the return receipt and how it is given is not stated. (C1-16)

Missing owners
- None. Every row has an owner named in the source.

Missing evidence (source names none; proposed evidence used)
- C1-01, C1-02, C1-03, C1-05, C1-06, C1-07, C1-08, C1-09, C1-10, C1-12, C1-13.

## E. Self-check

- Source items with no checklist row: none.
- Gates placed after the step they control: none. (4.2-W C1-05 is before 4.3 C1-06; 4.6-W C1-12 is before 4.6 C1-13.)
