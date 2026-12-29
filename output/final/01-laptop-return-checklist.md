# Checklist: SOP-IT-01 Employee Laptop Return (Simple)

## A. Extraction summary

Roles
- Employee
- Manager
- IT Service Desk Technician ("Technician")
- Asset Manager

Prerequisites
- 3.1 The Employee has copied any needed work files to the shared drive.
- 3.2 The Employee knows the asset tag printed on the laptop.

Ordered steps
- 4.1 Employee submits a "Device Return" ticket in the IT ticket portal, stating the asset tag.
- 4.2 Manager approves the ticket within 2 business days.
- 4.3 Employee brings the laptop and charger to the IT Service Desk.
- 4.4 Technician compares the laptop serial number with the asset record.
- 4.5 Technician inspects the laptop for physical damage.
- 4.6 Technician runs the approved secure-wipe tool.
- 4.7 Technician saves the wipe certificate to the ticket.
- 4.8 Technician sets the asset status to "In Stock".
- 4.9 Technician closes the ticket and gives the Employee a return receipt.

Decisions
- 4.4 Serial number does not match -> STOP, notify the Asset Manager, leave the ticket open. Serial number matches -> continue.
- 4.5 Laptop damaged -> photograph it and attach the photos to the ticket.

Warnings
- 4.2-W Do not release the device until the ticket is approved.
- 4.3-W Do not erase or reset the laptop yourself.
- 4.6-W Start the wipe only after the serial number match in 4.4 is confirmed.

Completion evidence (section 5)
- Approved ticket
- Wipe certificate
- Updated asset record
- Return receipt
- Also named in steps: damage photos attached to the ticket (4.5)

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C1-01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Employee confirmation noted in the ticket | Not started | 3.1 |
| C1-02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag recorded in the ticket | Not started | 3.2 |
| C1-03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | "Device Return" ticket stating the asset tag | Not started | 4.1 |
| C1-04 | STEP | Manager | Approve the ticket within 2 business days. | Approved ticket | Not started | 4.2 |
| C1-05 | WARNING | Employee | Do not release the device until the ticket is approved. | (proposed) Ticket approval timestamp precedes device hand-in | Not started | 4.2-W |
| C1-06 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Ticket note confirming laptop and charger received | Not started | 4.3 |
| C1-07 | WARNING | Employee | Do not erase or reset the laptop yourself. | (proposed) Technician note that device was received not reset | Not started | 4.3-W |
| C1-08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial number comparison result noted in the ticket | Not started | 4.4 |
| C1-09 | DECISION | Technician | If the serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. If it matches -> continue. | (proposed) Match result and, if mismatch, Asset Manager notification noted in the ticket | Not started | 4.4 |
| C1-10 | STEP | Technician | Inspect the laptop for physical damage. | (proposed) Inspection result noted in the ticket | Not started | 4.5 |
| C1-11 | DECISION | Technician | If damaged -> photograph it and attach the photos to the ticket. If not damaged -> outcome not stated in source. | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| C1-12 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe run logged in the ticket | Not started | 4.6 |
| C1-13 | WARNING | Technician | Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Serial match recorded before wipe start time | Not started | 4.6-W |
| C1-14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| C1-15 | STEP | Technician | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| C1-16 | STEP | Technician | Close the ticket and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: work files copied | C1-01 |
| 3.2 Prerequisite: asset tag known | C1-02 |
| 4.1 Submit "Device Return" ticket | C1-03 |
| 4.2 Manager approves within 2 business days | C1-04 |
| 4.2-W Do not release device until approved | C1-05 |
| 4.3 Bring laptop and charger to IT Service Desk | C1-06 |
| 4.3-W Do not erase or reset the laptop yourself | C1-07 |
| 4.4 Compare serial number with asset record | C1-08 |
| 4.4 Decision: mismatch / match | C1-09 |
| 4.5 Inspect for physical damage | C1-10 |
| 4.5 Decision: if damaged, photograph and attach | C1-11 |
| 4.6 Run approved secure-wipe tool | C1-12 |
| 4.6-W Wipe only after 4.4 match confirmed | C1-13 |
| 4.7 Save wipe certificate | C1-14 |
| 4.8 Set asset status to "In Stock" | C1-15 |
| 4.9 Close ticket and give return receipt | C1-16 |
| 5 Evidence: approved ticket | C1-04 |
| 5 Evidence: wipe certificate | C1-14 |
| 5 Evidence: updated asset record | C1-15 |
| 5 Evidence: return receipt | C1-16 |

## D. FLAGS

Ambiguous items
- AMBIGUOUS (4.6): "approved secure-wipe tool" - the source does not name which tool is approved or who approves it.
- AMBIGUOUS (4.2): no outcome stated if the Manager does not approve within 2 business days, or rejects the ticket.
- AMBIGUOUS (4.5): no outcome stated for an undamaged laptop beyond continuing; no instruction on what happens after damage is photographed.
- AMBIGUOUS (4.4): "notify the Asset Manager" - method of notification not stated.

Missing owners
- 4.2-W (C1-05): no role named for who must not release the device.

Missing evidence (proposed evidence used)
- 3.1 (C1-01), 3.2 (C1-02), 4.2-W (C1-05), 4.3 (C1-06), 4.3-W (C1-07), 4.4 (C1-08, C1-09), 4.5 inspection (C1-10), 4.6 (C1-12), 4.6-W (C1-13).

## E. Self-check

Source items with no checklist row: none.

## F. Human review edits (Aanchal Mehta, 12/29/2026)

The owner confirmed that a warning with no named role is owned by the role of the step it belongs to. Changed from the raw prompt output in [prompt-v2-raw/](prompt-v2-raw/01-laptop-return-checklist.md):

| ID | Source ref | Owner in raw output | Owner after review |
|---|---|---|---|
| C1-05 | 4.2-W | Not specified | Employee |
