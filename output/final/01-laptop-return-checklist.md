# Checklist: SOP-IT-01 Employee Laptop Return (Simple)

## A. Extraction summary

- Roles: Employee; Manager; IT Service Desk Technician ("Technician"); Asset Manager.
- Prerequisites:
  - 3.1 The Employee has copied any needed work files to the shared drive.
  - 3.2 The Employee knows the asset tag printed on the laptop.
- Ordered steps: 4.1 submit "Device Return" ticket (Employee); 4.2 approve ticket within 2 business days (Manager); 4.3 bring laptop and charger to IT Service Desk (Employee); 4.4 compare serial number with asset record (Technician); 4.5 inspect for physical damage (Technician); 4.6 run approved secure-wipe tool (Technician); 4.7 save wipe certificate to ticket (Technician); 4.8 set asset status to "In Stock" (Technician); 4.9 close ticket and give return receipt (Technician).
- Decisions:
  - 4.4 Serial number does not match -> STOP, notify the Asset Manager and leave the ticket open; matches -> continue.
  - 4.5 If damaged -> photograph it and attach the photos to the ticket; not damaged -> outcome not stated in source.
- Warnings:
  - 4.2-W (owner: Employee): Do not release the device until the ticket is approved.
  - 4.3-W (owner: Employee): Do not erase or reset the laptop yourself.
  - 4.6-W (owner: Technician): Start the wipe only after the serial number match in 4.4 is confirmed.
- Completion evidence (section 5): Approved ticket; wipe certificate; updated asset record; return receipt. Also named in 4.5: photos of damage attached to the ticket (if damaged).

## B. Checklist

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C1-01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Employee confirmation in the ticket that files were copied | Not started | 3.1 |
| C1-02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded in the ticket | Not started | 3.2 |
| C1-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | (proposed) Ticket number with asset tag | Not started | 4.1 |
| C1-04 | STEP | Manager | Approve the ticket within 2 business days. | Approved ticket | Not started | 4.2 |
| C1-05 | WARNING | Employee | Do not release the device until the ticket is approved. | (proposed) Ticket approval status checked before hand-over | Not started | 4.2-W |
| C1-06 | WARNING | Employee | (moved before 4.3) Do not erase or reset the laptop yourself. | (proposed) Employee confirmation that the laptop was not erased or reset | Not started | 4.3-W |
| C1-07 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Hand-over noted in the ticket | Not started | 4.3 |
| C1-08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial number comparison result noted in the ticket | Not started | 4.4 |
| C1-09 | DECISION | Technician | If the serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. If it matches -> continue. | (proposed) Match result and, if no match, Asset Manager notification noted in the ticket | Not started | 4.4 |
| C1-10 | STEP | Technician | Inspect the laptop for physical damage. | (proposed) Inspection result noted in the ticket | Not started | 4.5 |
| C1-11 | DECISION | Technician | If damaged -> photograph it and attach the photos to the ticket. If not damaged -> outcome not stated in source. | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| C1-12 | WARNING | Technician | (moved before 4.6) Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Confirmed serial match (C1-09) recorded before wipe start | Not started | 4.6-W |
| C1-13 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe tool run log | Not started | 4.6 |
| C1-14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| C1-15 | STEP | Technician | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| C1-16 | STEP | Technician | Close the ticket and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: work files copied | C1-01 |
| 3.2 Prerequisite: asset tag known | C1-02 |
| 4.1 Submit ticket | C1-03 |
| 4.2 Manager approves ticket | C1-04 |
| 4.2-W Do not release device until approved | C1-05 |
| 4.3 Bring laptop and charger | C1-07 |
| 4.3-W Do not erase or reset | C1-06 |
| 4.4 Compare serial number | C1-08 |
| 4.4 Decision: serial match / no match | C1-09 |
| 4.5 Inspect for physical damage | C1-10 |
| 4.5 Decision: if damaged, photograph and attach | C1-11 |
| 4.6 Run secure-wipe tool | C1-13 |
| 4.6-W Wipe only after serial match confirmed | C1-12 |
| 4.7 Save wipe certificate | C1-14 |
| 4.8 Set asset status "In Stock" | C1-15 |
| 4.9 Close ticket, give return receipt | C1-16 |
| Evidence: Approved ticket | C1-04 |
| Evidence: Wipe certificate | C1-14 |
| Evidence: Updated asset record | C1-15 |
| Evidence: Return receipt | C1-16 |
| Evidence: Photos of damage (4.5) | C1-11 |

## D. FLAGS

AMBIGUOUS
- 3.1 "any needed work files" - vague qualifier; which files are needed is not defined.
- 4.2 "within 2 business days" - start point not stated (from ticket submission or another event).
- 4.2-W "release the device" - undefined action verb; unclear whether it means hand-over to IT (4.3) or something else.

GAPS
- 4.2: Outcome if the Manager does not approve or rejects the ticket is not stated.
- 4.4: After the Asset Manager is notified of a mismatch, no further action or owner is stated.
- 4.5: Outcome if the laptop is not damaged is not stated (related step: 4.6 follows in source order).
- 4.6: The "approved secure-wipe tool" is not named, and who approves it is not stated.
- Asset record system and shared drive location are not named.
- 3.1/3.2: No check or owner is stated for confirming prerequisites are met.

Missing owners
- None. All steps, decisions and warnings name a role.

Missing evidence (source names none; proposed evidence used)
- C1-01, C1-02, C1-03, C1-05, C1-06, C1-07, C1-08, C1-09, C1-10, C1-12, C1-13.

## E. Self-check

- Source items with no checklist row: none.
- Warnings placed after a step they restrict: none (4.3-W moved before 4.3; 4.6-W moved before 4.6; 4.2-W is at its source position, before 4.3).
- Warnings placed later than their source position: none.
