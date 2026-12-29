# Checklist: SOP-FIN-02 Vendor Invoice Approval and Payment (Medium)

## A. Extraction summary

- Roles: AP Clerk; Budget Owner; Finance Manager; Finance Director; Procurement Officer; Receiver (the person who records goods or services received).
- Prerequisites:
  - 3.1 Procurement Officer confirms a purchase order (PO) has been approved and issued.
  - 3.2 Receiver has recorded the goods or services receipt.
- Ordered steps: 4.1 AP Clerk logs invoice in Invoice Register on the day received -> 4.2 AP Clerk checks required fields -> 4.3 AP Clerk checks for duplicates -> 4.4 AP Clerk performs three-way match -> 4.5 Budget Owner confirms cost coding and approves (within 3 calendar days) -> 4.6 additional approval by amount -> 4.7 AP Clerk schedules payment in next weekly payment run (Thursday) following vendor payment terms -> 4.8 after payment, AP Clerk attaches remittance advice, archives, retains 7 years.
- Decisions:
  - 4.2 Missing field: any field missing -> return invoice to vendor, do not process; all fields present -> outcome not stated in source.
  - 4.4 Three-way match: difference 2% or less -> continue; more than 2% -> send to Procurement Officer for review and hold payment; no PO -> reject invoice and return it to vendor.
  - 4.6 Amount: over 5,000 up to and including 25,000 -> Finance Manager approves; over 25,000 -> Finance Manager and Finance Director both approve; 5,000 or less -> outcome not stated in source.
- Warnings:
  - 4.3-W (owner: AP Clerk): Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register.
  - 4.5-W (segregation of duties; owner: Budget Owner): The person who raised the PO must not approve the invoice. Route it to an alternate Budget Owner. (gate)
- Evidence named in source: Invoice Register entry; three-way match record; approval record(s); remittance advice.

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C2-01 | PREREQ | Procurement Officer | Confirm a purchase order (PO) has been approved and issued. | (proposed) PO number and approval status recorded | Not started | 3.1 |
| C2-02 | PREREQ | Receiver | Record the goods or services receipt. | (proposed) Goods/services receipt record | Not started | 3.2 |
| C2-03 | STEP | AP Clerk | Log the invoice in the Invoice Register on the day it is received. | Invoice Register entry | Not started | 4.1 |
| C2-04 | STEP | AP Clerk | Check the invoice shows: vendor name, invoice number, invoice date, PO number and amount. | (proposed) Field check result noted on Invoice Register entry | Not started | 4.2 |
| C2-05 | DECISION | AP Clerk | Required fields. If any field is missing -> return the invoice to the vendor; do not process it. If all fields are present -> outcome not stated in source. | (proposed) Record of return to vendor (if returned) | Not started | 4.2 |
| C2-06 | STEP | AP Clerk | Check for duplicates. | (proposed) Duplicate check result noted on Invoice Register entry | Not started | 4.3 |
| C2-07 | WARNING | AP Clerk | Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register. | (proposed) Invoice Register search result showing no existing vendor + invoice number | Not started | 4.3-W |
| C2-08 | STEP | AP Clerk | Perform a three-way match of invoice, PO and goods receipt. | Three-way match record | Not started | 4.4 |
| C2-09 | DECISION | AP Clerk | Three-way match result. If the difference is 2% or less -> continue. If the difference is more than 2% -> send to the Procurement Officer for review and hold payment. If there is no PO -> reject the invoice and return it to the vendor. | (proposed) Match outcome and routing / rejection recorded | Not started | 4.4 |
| C2-10 | WARNING | Budget Owner | GATE (segregation of duties): The person who raised the PO must not approve the invoice. Route it to an alternate Budget Owner. | (proposed) Check that approver is not the PO raiser; routing to alternate Budget Owner recorded | Not started | 4.5-W |
| C2-11 | STEP | Budget Owner | Confirm the cost coding and approve the invoice. Approvals must be obtained within 3 calendar days. | Approval record(s) | Not started | 4.5 |
| C2-12 | DECISION | Finance Manager; Finance Director | Additional approval by amount. Over 5,000 up to and including 25,000 -> Finance Manager approves. Over 25,000 -> Finance Manager and Finance Director both approve. 5,000 or less -> outcome not stated in source. | Approval record(s) | Not started | 4.6 |
| C2-13 | STEP | AP Clerk | Schedule payment in the next weekly payment run (Thursday), following the vendor's payment terms. | (proposed) Payment run schedule entry | Not started | 4.7 |
| C2-14 | STEP | AP Clerk | After payment, attach the remittance advice to the invoice record and archive it. Retain for 7 years. | Remittance advice | Not started | 4.8 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: PO approved and issued | C2-01 |
| 3.2 Prerequisite: goods/services receipt recorded | C2-02 |
| 4.1 Log invoice in Invoice Register | C2-03 |
| 4.2 Check required fields | C2-04 |
| 4.2 Decision: missing field -> return to vendor, do not process | C2-05 |
| 4.3 Check for duplicates | C2-06 |
| 4.3-W Do not process duplicate invoice | C2-07 |
| 4.4 Three-way match | C2-08 |
| 4.4 Decision: 2% or less / more than 2% / no PO | C2-09 |
| 4.5-W Segregation of duties: PO raiser must not approve | C2-10 |
| 4.5 Budget Owner confirms coding and approves within 3 calendar days | C2-11 |
| 4.6 Additional approval by amount (decision) | C2-12 |
| 4.7 Schedule payment in weekly run (Thursday) | C2-13 |
| 4.8 Attach remittance advice, archive, retain 7 years | C2-14 |
| Evidence (5): Invoice Register entry | C2-03 |
| Evidence (5): Three-way match record | C2-08 |
| Evidence (5): Approval record(s) | C2-11, C2-12 |
| Evidence (5): Remittance advice | C2-14 |

## D. FLAGS

AMBIGUOUS
- 4.5 "Approvals must be obtained within 3 calendar days" - start point not stated (e.g. from receipt, logging or routing is not specified). (C2-11)
- 4.8 "Retain for 7 years" - start point not stated (e.g. from payment or archiving is not specified). (C2-14)

GAPS
- 4.2 All-fields-present branch: outcome not stated in source. (C2-05)
- 4.3 / 4.3-W What to do with a duplicate invoice (return, reject, notify) is not stated. (C2-07)
- 4.4 Basis of the "difference" (amount, quantity, price) is not defined. (C2-09)
- 4.4 More-than-2% branch: what happens after Procurement Officer review is not stated. (C2-09)
- 4.5-W Who identifies or assigns the alternate Budget Owner is not stated. (C2-10)
- 4.5 What happens if approval is not obtained within 3 calendar days is not stated. (C2-11)
- 4.6 5,000 or less branch: outcome not stated in source; currency of amounts not stated; whether amount includes tax is not stated. (C2-12)
- 4.7 How to resolve a conflict between the next weekly payment run and the vendor's payment terms is not stated; payment system not named. (C2-13)
- 4.8 Who executes the payment is not stated; archive location/system not named. (C2-14)

Missing owners
- None. Every row has an owner named in the source.

Missing evidence (source names none; proposed evidence used)
- C2-01, C2-02, C2-04, C2-05, C2-06, C2-07, C2-09, C2-10, C2-13.

## E. Self-check

- Source items with no checklist row: none.
- Gates placed after the step they control: none. (4.5-W C2-10 is before 4.5 C2-11.)
