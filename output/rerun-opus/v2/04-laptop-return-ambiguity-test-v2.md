# SOP-IT-01-T: Employee Laptop Return (Ambiguity Test Copy) - Checklist (Prompt v2)

## A. Extraction summary

**Roles**
- Employee
- Manager
- IT Service Desk Technician ("Technician")
- Asset Manager

**Prerequisites**
- 3.1 The Employee has copied any needed work files to the shared drive.
- 3.2 The Employee knows the asset tag printed on the laptop.

**Ordered steps**
- 4.1 Employee submits a "Device Return" ticket in the IT ticket portal, stating the asset tag.
- 4.2 Manager approves the ticket promptly.
- 4.3 Employee brings the laptop and charger to the IT Service Desk.
- 4.4 Technician compares the laptop serial number with the asset record.
- 4.5 Technician inspects the laptop for significant physical damage.
- 4.6 Technician runs the approved secure-wipe tool.
- 4.7 Technician saves the wipe certificate to the ticket.
- 4.8 The asset status is set to "In Stock" (no role named).
- 4.9 Technician closes the ticket soon after and gives the Employee a return receipt.

**Decisions**
- 4.4 Serial number does not match -> STOP, notify the Asset Manager and leave the ticket open. Matches -> continue.
- 4.5 If damaged -> photograph it and attach the photos to the ticket. (Not damaged -> no outcome stated in source.)

**Warnings**
- 4.2-W: Do not release the device until the ticket is approved.
- 4.3-W: Do not erase or reset the laptop yourself.
- 4.6-W: Start the wipe only after the serial number match in 4.4 is confirmed.

**Completion evidence (Section 5)**
- Approved ticket, wipe certificate, updated asset record, return receipt.

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C01 | PREREQ | Employee | Copy any needed work files to the shared drive. | (proposed) Confirmation that files are on the shared drive | Not started | 3.1 |
| C02 | PREREQ | Employee | Know the asset tag printed on the laptop. | (proposed) Asset tag noted | Not started | 3.2 |
| C03 | STEP | Employee | Submit a "Device Return" ticket in the IT ticket portal, stating the asset tag. | (proposed) Ticket number with asset tag | Not started | 4.1 |
| C04 | STEP | Manager | Approve the ticket promptly. | Approved ticket | Not started | 4.2 |
| C05 | WARNING | Not specified | Do not release the device until the ticket is approved. | (proposed) Ticket approval confirmed before device release | Not started | 4.2-W |
| C06 | STEP | Employee | Bring the laptop and charger to the IT Service Desk. | (proposed) Handover noted on ticket | Not started | 4.3 |
| C07 | WARNING | Employee | Do not erase or reset the laptop yourself. | (proposed) Technician confirms device not reset on arrival | Not started | 4.3-W |
| C08 | STEP | Technician | Compare the laptop serial number with the asset record. | (proposed) Serial number comparison noted on ticket | Not started | 4.4 |
| C09 | DECISION | Technician | Serial number check: **If the serial number does not match** -> STOP, notify the Asset Manager and leave the ticket open. **If it matches** -> continue. | (proposed) Match result and, if mismatch, Asset Manager notification recorded on ticket | Not started | 4.4 |
| C10 | STEP | Technician | Inspect the laptop for significant physical damage. | (proposed) Inspection result noted on ticket | Not started | 4.5 |
| C11 | DECISION | Technician | Damage check: **If damaged** -> photograph it and attach the photos to the ticket. **If not damaged** -> no action stated in source (continue). | Photos attached to the ticket (if damaged) | Not started | 4.5 |
| C12 | STEP | Technician | Run the approved secure-wipe tool. | (proposed) Wipe tool run log | Not started | 4.6 |
| C13 | WARNING | Technician | Start the wipe only after the serial number match in 4.4 is confirmed. | (proposed) Serial match confirmation recorded before wipe start | Not started | 4.6-W |
| C14 | STEP | Technician | Save the wipe certificate to the ticket. | Wipe certificate | Not started | 4.7 |
| C15 | STEP | Not specified | Set the asset status to "In Stock". | Updated asset record | Not started | 4.8 |
| C16 | STEP | Technician | Close the ticket soon after and give the Employee a return receipt. | Return receipt | Not started | 4.9 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite | C01 |
| 3.2 Prerequisite | C02 |
| 4.1 Step | C03 |
| 4.2 Step | C04 |
| 4.2-W Warning | C05 |
| 4.3 Step | C06 |
| 4.3-W Warning | C07 |
| 4.4 Step | C08 |
| 4.4 Decision | C09 |
| 4.5 Step | C10 |
| 4.5 Decision (if damaged) | C11 |
| 4.6 Step | C12 |
| 4.6-W Warning | C13 |
| 4.7 Step | C14 |
| 4.8 Step | C15 |
| 4.9 Step | C16 |
| 5 Completion evidence: approved ticket | C04 |
| 5 Completion evidence: wipe certificate | C14 |
| 5 Completion evidence: updated asset record | C15 |
| 5 Completion evidence: return receipt | C16 |

## D. FLAGS

**Ambiguous items**
- 4.2 "promptly" - AMBIGUOUS. No time limit given; copied as written, not replaced with a number.
- 4.5 "significant physical damage" - AMBIGUOUS. "Significant" is not defined.
- 4.9 "soon after" - AMBIGUOUS. No time limit given and "after" what is not stated.
- 4.5 No outcome stated for the "not damaged" branch (assumed continue).
- 4.6 "approved secure-wipe tool" - tool is not named. AMBIGUOUS.
- 4.4 "notify the Asset Manager" - method of notification not specified.

**Missing owners**
- 4.8 "The asset status is set to 'In Stock'" - no role named. Owner = Not specified (C15).
- 4.2-W "Do not release the device until the ticket is approved" - no role named. Owner = Not specified (C05).

**Missing evidence (proposed evidence used)**
- 3.1, 3.2, 4.1, 4.3, 4.3-W, 4.4, 4.5 (inspection), 4.6, 4.2-W, 4.6-W have no evidence named in the source; proposed evidence given in C01, C02, C03, C05, C06, C07, C08, C09, C10, C12, C13.

## E. Self-check

Source items with no checklist row: **none**.
