# SOP-IT-01: Employee Laptop Return (Simple)

## A. Extraction summary
- **Roles:** Employee; Manager; IT Service Desk Technician ("Technician"); Asset Manager.
- **Prerequisites:** Employee copied needed work files to the shared drive; Employee knows the laptop asset tag.
- **Decisions:** Serial number match or mismatch; physical damage or no damage.
- **Warnings:** Do not release before ticket approval; do not erase or reset the laptop yourself; start the wipe only after the serial number match is confirmed.
- **Completion evidence:** Approved ticket; wipe certificate; updated asset record; return receipt.

## B. Checklist
| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| P1 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Confirmation that needed work files were copied | Not started | 3.1 |
| P2 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded | Not started | 3.2 |
| S1 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | Approved ticket | Not started | 4.1 |
| S2 | STEP | Manager | Approve the ticket within 2 business days. | Approved ticket | Not started | 4.2 |
| W1 | WARNING | Not specified | Do not release the device until the ticket is approved. | (proposed) Ticket approval status before release | Not started | 4.2-W |
| S3 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Device and charger received at the IT Service Desk | Not started | 4.3 |
| W2 | WARNING | Not specified | Do not erase or reset the laptop yourself. | (proposed) Confirmation the laptop was not erased or reset by the Employee | Not started | 4.3-W |
| S4 | STEP | Technician | Compare the laptop serial number with the asset record. | Updated asset record | Not started | 4.4 |
| D1 | DECISION | Technician | If the serial number does not match: STOP, notify the Asset Manager and leave the ticket open. If it matches: continue. | (proposed) Serial-number comparison and resulting action recorded | Not started | 4.4 |
| S5 | STEP | Technician | Inspect the laptop for physical damage. | (proposed) Inspection result | Not started | 4.5 |
| D2 | DECISION | Technician | If damaged: photograph it and attach the photos to the ticket. If not damaged: no further action is specified in this step. | (proposed) Photos attached to the ticket if damaged; otherwise inspection result | Not started | 4.5 |
| S6 | STEP | Technician | Run the approved secure-wipe tool. | Wipe certificate | Not started | 4.6 |
| W3 | WARNING | Not specified | Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Confirmed serial-number match before wipe start | Not started | 4.6-W |
| S7 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| S8 | STEP | Technician | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| S9 | STEP | Technician | Close the ticket and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability
| Source item | Checklist ID(s) |
|---|---|
| 3.1 prerequisite | P1 |
| 3.2 prerequisite | P2 |
| 4.1 step | S1 |
| 4.2 step | S2 |
| 4.2 warning | W1 |
| 4.3 step | S3 |
| 4.3 warning | W2 |
| 4.4 step | S4 |
| 4.4 decision | D1 |
| 4.5 step | S5 |
| 4.5 damage decision | D2 |
| 4.6 step | S6 |
| 4.6 warning | W3 |
| 4.7 step | S7 |
| 4.8 step | S8 |
| 4.9 step | S9 |

## D. FLAGS
- **Ambiguous items:** None identified.
- **Missing owners:** Owners are not explicitly repeated on the warning lines; warning owners are listed as Not specified.
- **Missing evidence:** Proposed evidence is marked for prerequisites, device handoff, the damage inspection/decision, warning controls, and serial-number comparison record because no specific evidence for those items is named. The source does name completion evidence used above.

## E. Self-check
- Source items with no checklist row: none.
