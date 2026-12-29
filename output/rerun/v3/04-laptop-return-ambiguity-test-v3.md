# Checklist: SOP-IT-01-T Employee Laptop Return (Ambiguity Test Copy)

## A. Extraction summary

- Roles: Employee; Manager; IT Service Desk Technician ("Technician"); Asset Manager.
- Prerequisites:
  - 3.1 The Employee has copied any needed work files to the shared drive.
  - 3.2 The Employee knows the asset tag printed on the laptop.
- Ordered steps: 4.1 submit "Device Return" ticket (Employee); 4.2 approve ticket promptly (Manager); 4.3 bring laptop and charger to IT Service Desk (Employee); 4.4 compare serial number with asset record (Technician); 4.5 inspect for significant physical damage (Technician); 4.6 run approved secure-wipe tool (Technician); 4.7 save wipe certificate to ticket (Technician); 4.8 asset status is set to "In Stock" (no role named); 4.9 close ticket soon after and give return receipt (Technician).
- Decisions:
  - 4.4 Serial number does not match -> STOP, notify the Asset Manager and leave the ticket open; matches -> continue.
  - 4.5 If damaged -> photograph it and attach the photos to the ticket; not damaged -> outcome not stated in source.
- Warnings (no owner labels in source):
  - 4.2-W: Do not release the device until the ticket is approved.
  - 4.3-W: Do not erase or reset the laptop yourself.
  - 4.6-W: Start the wipe only after the serial number match in 4.4 is confirmed.
- Completion evidence (section 5): Approved ticket; wipe certificate; updated asset record; return receipt. Also named in 4.5: photos of damage attached to the ticket (if damaged).

## B. Checklist

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| T4-01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Employee confirmation in the ticket that files were copied | Not started | 3.1 |
| T4-02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded in the ticket | Not started | 3.2 |
| T4-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | (proposed) Ticket number with asset tag | Not started | 4.1 |
| T4-04 | STEP | Manager | Approve the ticket promptly. | Approved ticket | Not started | 4.2 |
| T4-05 | WARNING | Not specified | Do not release the device until the ticket is approved. | (proposed) Ticket approval status checked before hand-over | Not started | 4.2-W |
| T4-06 | WARNING | Not specified | (moved before 4.3) Do not erase or reset the laptop yourself. | (proposed) Confirmation that the laptop was not erased or reset before hand-over | Not started | 4.3-W |
| T4-07 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Hand-over noted in the ticket | Not started | 4.3 |
| T4-08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial number comparison result noted in the ticket | Not started | 4.4 |
| T4-09 | DECISION | Technician | If the serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. If it matches -> continue. | (proposed) Match result and, if no match, Asset Manager notification noted in the ticket | Not started | 4.4 |
| T4-10 | STEP | Technician | Inspect the laptop for significant physical damage. | (proposed) Inspection result noted in the ticket | Not started | 4.5 |
| T4-11 | DECISION | Technician | If damaged -> photograph it and attach the photos to the ticket. If not damaged -> outcome not stated in source. | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| T4-12 | WARNING | Not specified | (moved before 4.6) Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Confirmed serial match (T4-09) recorded before wipe start | Not started | 4.6-W |
| T4-13 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe tool run log | Not started | 4.6 |
| T4-14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| T4-15 | STEP | Not specified | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| T4-16 | STEP | Technician | Close the ticket soon after and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: work files copied | T4-01 |
| 3.2 Prerequisite: asset tag known | T4-02 |
| 4.1 Submit ticket | T4-03 |
| 4.2 Manager approves ticket | T4-04 |
| 4.2-W Do not release device until approved | T4-05 |
| 4.3 Bring laptop and charger | T4-07 |
| 4.3-W Do not erase or reset | T4-06 |
| 4.4 Compare serial number | T4-08 |
| 4.4 Decision: serial match / no match | T4-09 |
| 4.5 Inspect for significant physical damage | T4-10 |
| 4.5 Decision: if damaged, photograph and attach | T4-11 |
| 4.6 Run secure-wipe tool | T4-13 |
| 4.6-W Wipe only after serial match confirmed | T4-12 |
| 4.7 Save wipe certificate | T4-14 |
| 4.8 Asset status set to "In Stock" | T4-15 |
| 4.9 Close ticket, give return receipt | T4-16 |
| Evidence: Approved ticket | T4-04 |
| Evidence: Wipe certificate | T4-14 |
| Evidence: Updated asset record | T4-15 |
| Evidence: Return receipt | T4-16 |
| Evidence: Photos of damage (4.5) | T4-11 |

## D. FLAGS

AMBIGUOUS
- 3.1 "any needed work files" - vague qualifier; which files are needed is not defined.
- 4.2 "promptly" - vague qualifier; no deadline stated.
- 4.2-W "release the device" - undefined action verb; unclear whether it means hand-over to IT (4.3) or something else.
- 4.5 "significant physical damage" - vague qualifier; no criteria for "significant".
- 4.9 "soon after" - vague qualifier; also unclear what event it is "after".

GAPS
- 4.2: Outcome if the Manager does not approve or rejects the ticket is not stated.
- 4.4: After the Asset Manager is notified of a mismatch, no further action or owner is stated.
- 4.5: Outcome if the laptop is not damaged (or damage is not "significant") is not stated (related step: 4.6 follows in source order).
- 4.6: The "approved secure-wipe tool" is not named, and who approves it is not stated.
- Asset record system and shared drive location are not named.
- 3.1/3.2: No check or owner is stated for confirming prerequisites are met.

Missing owners
- 4.2-W (T4-05): no role named.
- 4.3-W (T4-06): no role named ("yourself" does not identify a role).
- 4.6-W (T4-12): no role named.
- 4.8 (T4-15): "The asset status is set" - no role named.

Missing evidence (source names none; proposed evidence used)
- T4-01, T4-02, T4-03, T4-05, T4-06, T4-07, T4-08, T4-09, T4-10, T4-12, T4-13.

## E. Self-check

- Source items with no checklist row: none.
- Warnings placed after a step they restrict: none (4.3-W moved before 4.3; 4.6-W moved before 4.6; 4.2-W is at its source position, before 4.3).
- Warnings placed later than their source position: none.
