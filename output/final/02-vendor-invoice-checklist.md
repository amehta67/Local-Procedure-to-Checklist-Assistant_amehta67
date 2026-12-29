# Checklist: SOP-FIN-02 Vendor Invoice Approval and Payment (v2, final)

Source: [02-vendor-invoice-approval-medium.md](../../sample-input/02-vendor-invoice-approval-medium.md) | Prompt: v2

## A. Extraction summary
- Roles: AP Clerk, Budget Owner, Finance Manager, Finance Director, Procurement Officer, Receiver
- Prerequisites: PO approved and issued; receipt recorded
- Decisions: missing invoice fields (4.2); three-way match difference (4.4); approval level by amount (4.6)
- Warnings: 4.3 (duplicates), 4.5 (segregation of duties)
- Completion evidence: register entry, match record, approval record(s), remittance advice

## B. Checklist
| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C2-01 | PREREQ | Procurement Officer | Confirm a PO has been approved and issued | (proposed) PO number | Not started | 3.1 |
| C2-02 | PREREQ | Receiver | Record the goods or services receipt | Receipt record | Not started | 3.2 |
| C2-03 | STEP | AP Clerk | Log the invoice in the Invoice Register on the day received | Invoice Register entry | Not started | 4.1 |
| C2-04 | STEP | AP Clerk | Check invoice shows vendor name, invoice number, invoice date, PO number and amount | (proposed) Check noted in register | Not started | 4.2 |
| C2-05 | DECISION | AP Clerk | Any field missing: return invoice to vendor, do NOT process. All present: continue | (proposed) Return notice to vendor | Not started | 4.2-D |
| C2-06 | STEP | AP Clerk | Check for duplicates | (proposed) Register search result | Not started | 4.3 |
| C2-07 | WARNING | AP Clerk | Do NOT process if the same vendor and invoice number already exist in the Invoice Register | (proposed) Register search result | Not started | 4.3-W |
| C2-08 | STEP | AP Clerk | Perform three-way match of invoice, PO and goods receipt | Three-way match record | Not started | 4.4 |
| C2-09 | DECISION | AP Clerk | Difference 2% or less: continue. More than 2%: send to Procurement Officer for review and hold payment. No PO: reject and return to vendor | Match record; Procurement review or rejection notice | Not started | 4.4-D |
| C2-10 | STEP | Budget Owner | Confirm cost coding and approve the invoice within 3 calendar days | Approval record | Not started | 4.5 |
| C2-11 | WARNING | Budget Owner | The person who raised the PO must NOT approve. Route to an alternate Budget Owner | (proposed) Approver differs from PO raiser | Not started | 4.5-W |
| C2-12 | DECISION | Finance Manager | Over 5,000 up to and including 25,000: Finance Manager approves | Approval record | Not started | 4.6a |
| C2-13 | DECISION | Finance Manager; Finance Director | Over 25,000: Finance Manager AND Finance Director both approve | Both approval records | Not started | 4.6b |
| C2-14 | STEP | AP Clerk | Schedule payment in the next weekly payment run (Thursday), following the vendor's payment terms | (proposed) Payment schedule entry | Not started | 4.7 |
| C2-15 | STEP | AP Clerk | After payment, attach remittance advice to the invoice record and archive | Remittance advice | Not started | 4.8 |
| C2-16 | STEP | AP Clerk | Retain the record for 7 years | (proposed) Retention date on record | Not started | 4.8-R |
| C2-17 | STEP | AP Clerk | Confirm completion evidence: register entry, match record, approval record(s), remittance advice | All items | Not started | 5 |

## D. Flags
- Ambiguous: none.
- Missing owner: none. Warning owners for C2-07, C2-11 are not named in the source; they were inferred from the parent step and confirmed by the owner on 12/29/2026.
- Evidence marked "(proposed)" was reviewed and accepted by the owner on 2026-12-29. The marker is kept to show the source does not require it.
- Missing evidence in source (marked "(proposed)"): C2-01, C2-04, C2-05, C2-06, C2-07, C2-11, C2-14, C2-16.

## E. Self-check
Source items with no checklist row: none.
