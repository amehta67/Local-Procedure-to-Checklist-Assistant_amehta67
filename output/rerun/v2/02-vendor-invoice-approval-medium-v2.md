# SOP-FIN-02: Vendor Invoice Approval and Payment (Medium)

## A. Extraction summary
- **Roles:** AP Clerk; Budget Owner; Finance Manager; Finance Director; Procurement Officer; Receiver (the person who records goods or services received).
- **Prerequisites:** Procurement Officer confirms an approved and issued PO; Receiver records the goods or services receipt.
- **Decisions:** Required invoice fields present/missing; duplicate exists/does not exist; three-way-match difference at or below 2%, above 2%, or no PO; PO raiser versus alternate Budget Owner for approval; additional approvals for the stated amount bands.
- **Warnings:** Do not process an invoice with a matching vendor and invoice number already in the Invoice Register; the person who raised the PO must not approve the invoice and it must be routed to an alternate Budget Owner.
- **Completion evidence:** Invoice Register entry; three-way match record; approval record(s); remittance advice.

## B. Checklist
| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| P1 | PREREQ | Procurement Officer | Confirm a purchase order (PO) has been approved and issued. | (proposed) Approved and issued PO confirmation | Not started | 3.1 |
| P2 | PREREQ | Receiver | Record the goods or services receipt. | (proposed) Goods or services receipt record | Not started | 3.2 |
| S1 | STEP | AP Clerk | Log the invoice in the Invoice Register on the day it is received. | Invoice Register entry | Not started | 4.1 |
| S2 | STEP | AP Clerk | Check that the invoice shows the vendor name, invoice number, invoice date, PO number and amount. | (proposed) Invoice field-check record | Not started | 4.2 |
| D1 | DECISION | AP Clerk | If any listed field is missing: return the invoice to the vendor and do not process it. If no listed field is missing: continue. | (proposed) Field-check result and return record if applicable | Not started | 4.2 |
| S3 | STEP | AP Clerk | Check for duplicates in the Invoice Register. | Invoice Register entry | Not started | 4.3 |
| D2 | DECISION | AP Clerk | If the same vendor and invoice number already exist in the Invoice Register: do not process the invoice. If they do not already exist: the duplicate condition does not apply; no further outcome is specified here. | Invoice Register entry | Not started | 4.3 |
| W1 | WARNING | Not specified | Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register. | Invoice Register entry | Not started | 4.3-W |
| S4 | STEP | AP Clerk | Perform a three-way match of invoice, PO and goods receipt. | Three-way match record | Not started | 4.4 |
| D3 | DECISION | AP Clerk | If the difference is 2% or less: continue. If the difference is more than 2%: send to the Procurement Officer for review and hold payment. If there is no PO: reject the invoice and return it to the vendor. | Three-way match record | Not started | 4.4 |
| S5 | STEP | Budget Owner | Confirm the cost coding and approve the invoice. Obtain approvals within 3 calendar days. | Approval record(s) | Not started | 4.5 |
| D4 | DECISION | Budget Owner | If the person who raised the PO is the approver: route it to an alternate Budget Owner. Otherwise: the Budget Owner confirms cost coding and approves the invoice. | Approval record(s) | Not started | 4.5 |
| W2 | WARNING | Not specified | The person who raised the PO must not approve the invoice. Route it to an alternate Budget Owner. | Approval record(s) | Not started | 4.5-W |
| D5 | DECISION | Finance Manager; Finance Director | For an amount over 5,000 up to and including 25,000: Finance Manager approves. For an amount over 25,000: Finance Manager and Finance Director both approve. | Approval record(s) | Not started | 4.6 |
| S6 | STEP | AP Clerk | Schedule payment in the next weekly payment run (Thursday), following the vendor's payment terms. | (proposed) Payment schedule record | Not started | 4.7 |
| S7 | STEP | AP Clerk | After payment, attach the remittance advice to the invoice record and archive it. Retain for 7 years. | Remittance advice | Not started | 4.8 |

## C. Traceability
| Source item | Checklist ID(s) |
|---|---|
| 3.1 prerequisite | P1 |
| 3.2 prerequisite | P2 |
| 4.1 step | S1 |
| 4.2 field-check step | S2 |
| 4.2 missing-field decision | D1 |
| 4.3 duplicate-check step | S3 |
| 4.3 duplicate decision | D2 |
| 4.3 warning | W1 |
| 4.4 step | S4 |
| 4.4 decision | D3 |
| 4.5 step | S5 |
| 4.5 PO-raiser decision | D4 |
| 4.5 warning | W2 |
| 4.6 amount-based approval decision | D5 |
| 4.7 step | S6 |
| 4.8 step | S7 |

## D. FLAGS
- **Ambiguous items:** None identified.
- **Missing owners:** Owners are not explicitly repeated on the warning lines; warning owners are listed as Not specified.
- **Missing evidence:** Proposed evidence is marked for the PO confirmation and receipt prerequisites, invoice field-check/return, payment scheduling record. Other evidence is named in the procedure or completion-evidence section.

## E. Self-check
- Source items with no checklist row: none.
