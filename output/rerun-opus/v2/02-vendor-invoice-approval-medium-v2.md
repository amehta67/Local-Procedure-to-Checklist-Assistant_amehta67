# SOP-FIN-02: Vendor Invoice Approval and Payment (Medium) - Checklist (Prompt v2)

## A. Extraction summary

**Roles**
- AP Clerk
- Budget Owner
- Finance Manager
- Finance Director
- Procurement Officer
- Receiver (the person who records goods or services received)

**Prerequisites**
- 3.1 The Procurement Officer confirms a purchase order (PO) has been approved and issued.
- 3.2 The Receiver has recorded the goods or services receipt.

**Ordered steps**
- 4.1 AP Clerk logs the invoice in the Invoice Register on the day it is received.
- 4.2 AP Clerk checks the invoice shows vendor name, invoice number, invoice date, PO number and amount.
- 4.3 AP Clerk checks for duplicates.
- 4.4 AP Clerk performs a three-way match of invoice, PO and goods receipt.
- 4.5 Budget Owner confirms the cost coding and approves the invoice; approvals must be obtained within 3 calendar days.
- 4.6 Additional approval by amount.
- 4.7 AP Clerk schedules payment in the next weekly payment run (Thursday), following the vendor's payment terms.
- 4.8 After payment, AP Clerk attaches the remittance advice to the invoice record and archives it. Retain for 7 years.

**Decisions**
- 4.2 If any field is missing -> return the invoice to the vendor; do not process it. (All fields present -> continue.)
- 4.4 Difference 2% or less -> continue. Difference more than 2% -> send to the Procurement Officer for review and hold payment. No PO -> reject the invoice and return it to the vendor.
- 4.5 If the person who raised the PO would approve -> route to an alternate Budget Owner.
- 4.6 Over 5,000 up to and including 25,000 -> Finance Manager approves. Over 25,000 -> Finance Manager and Finance Director both approve.

**Warnings ("do not" / "must" / "never")**
- 4.2-W: Do not process it (invoice with missing field).
- 4.3-W: Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register.
- 4.5-W1: Approvals must be obtained within 3 calendar days.
- 4.5-W2 (segregation of duties): The person who raised the PO must not approve the invoice. Route it to an alternate Budget Owner.

**Completion evidence (Section 5)**
- Invoice Register entry, three-way match record, approval record(s), remittance advice.

## B. Checklist table

| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C01 | PREREQ | Procurement Officer | Confirm a purchase order (PO) has been approved and issued. | (proposed) Approved and issued PO reference | Not started | 3.1 |
| C02 | PREREQ | Receiver | Record the goods or services receipt. | (proposed) Goods/services receipt record | Not started | 3.2 |
| C03 | STEP | AP Clerk | Log the invoice in the Invoice Register on the day it is received. | Invoice Register entry | Not started | 4.1 |
| C04 | STEP | AP Clerk | Check the invoice shows: vendor name, invoice number, invoice date, PO number and amount. | (proposed) Field check noted on Invoice Register entry | Not started | 4.2 |
| C05 | DECISION | AP Clerk | Field check: **If any field is missing** -> return the invoice to the vendor. **If all fields are present** -> continue (implied; not stated in source). | (proposed) Record of return to vendor (if returned) | Not started | 4.2 |
| C06 | WARNING | AP Clerk | Do not process an invoice with any missing field. | (proposed) Invoice status shows not processed | Not started | 4.2-W |
| C07 | STEP | AP Clerk | Check for duplicates. | (proposed) Duplicate check result noted | Not started | 4.3 |
| C08 | WARNING | AP Clerk | Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register. | (proposed) Invoice Register search result | Not started | 4.3-W |
| C09 | STEP | AP Clerk | Perform a three-way match of invoice, PO and goods receipt. | Three-way match record | Not started | 4.4 |
| C10 | DECISION | AP Clerk | Three-way match result: **If the difference is 2% or less** -> continue. **If the difference is more than 2%** -> send to the Procurement Officer for review and hold payment. **If there is no PO** -> reject the invoice and return it to the vendor. | Three-way match record; (proposed) Procurement Officer referral / rejection record | Not started | 4.4 |
| C11 | STEP | Budget Owner | Confirm the cost coding and approve the invoice. | Approval record | Not started | 4.5 |
| C12 | WARNING | Not specified | Approvals must be obtained within 3 calendar days. | (proposed) Approval timestamps within 3 calendar days of request | Not started | 4.5-W1 |
| C13 | WARNING | Budget Owner | Segregation of duties: The person who raised the PO must not approve the invoice. | (proposed) Approver name differs from PO raiser | Not started | 4.5-W2 |
| C14 | DECISION | Not specified | SoD routing: **If the Budget Owner is the person who raised the PO** -> route it to an alternate Budget Owner. **Otherwise** -> Budget Owner approves (C11). | Approval record; (proposed) routing record to alternate Budget Owner | Not started | 4.5-W2 |
| C15 | DECISION | Finance Manager; Finance Director | Additional approval by amount: **Over 5,000 up to and including 25,000** -> Finance Manager approves. **Over 25,000** -> Finance Manager and Finance Director both approve. **5,000 or less** -> no additional approval stated in source. | Approval record(s) | Not started | 4.6 |
| C16 | STEP | AP Clerk | Schedule payment in the next weekly payment run (Thursday), following the vendor's payment terms. | (proposed) Payment run schedule entry | Not started | 4.7 |
| C17 | STEP | AP Clerk | After payment, attach the remittance advice to the invoice record and archive it. | Remittance advice | Not started | 4.8 |
| C18 | STEP | AP Clerk | Retain the archived record for 7 years. | (proposed) Archive retention setting of 7 years | Not started | 4.8 |

## C. Traceability table

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite | C01 |
| 3.2 Prerequisite | C02 |
| 4.1 Step | C03 |
| 4.2 Step | C04 |
| 4.2 Decision (missing field -> return) | C05 |
| 4.2-W "Do not process it" | C06 |
| 4.3 Step | C07 |
| 4.3-W Warning (duplicate) | C08 |
| 4.4 Step | C09 |
| 4.4 Decision (≤2% / >2% / no PO) | C10 |
| 4.5 Step | C11 |
| 4.5-W1 "must be obtained within 3 calendar days" | C12 |
| 4.5-W2 Warning (segregation of duties) | C13 |
| 4.5-W2 Route to alternate Budget Owner | C14 |
| 4.6 Additional approval by amount | C15 |
| 4.7 Step | C16 |
| 4.8 Step (attach and archive) | C17 |
| 4.8 Retain for 7 years | C18 |
| 5 Completion evidence: Invoice Register entry | C03 |
| 5 Completion evidence: three-way match record | C09, C10 |
| 5 Completion evidence: approval record(s) | C11, C14, C15 |
| 5 Completion evidence: remittance advice | C17 |

## D. FLAGS

**Ambiguous items**
- 4.2 No outcome stated when all fields are present (assumed continue).
- 4.3 No action stated when a duplicate is found other than "do not process" (e.g. whether to notify anyone).
- 4.4 "difference" - not stated whether this is amount, quantity or price, or what the percentage is measured against. AMBIGUOUS.
- 4.4 Order of the "no PO" check vs. the percentage check is not stated; also no PO conflicts with prerequisite 3.1.
- 4.4 >2% branch: outcome after Procurement Officer review is not stated.
- 4.5 "within 3 calendar days" - start point of the 3 days is not stated. AMBIGUOUS.
- 4.5 "alternate Budget Owner" - how the alternate is identified is not stated. AMBIGUOUS.
- 4.6 Currency of amounts not stated; no additional approval stated for 5,000 or less.
- 4.7 "following the vendor's payment terms" - how this interacts with "next weekly payment run" is not stated. AMBIGUOUS.
- 4.8 Retention start point and archive location are not stated.

**Missing owners**
- 4.5-W1 "Approvals must be obtained within 3 calendar days" - no role named for ensuring this (C12: Not specified).
- 4.5-W2 Routing to an alternate Budget Owner - no role named for performing the routing (C14: Not specified).

**Missing evidence (proposed evidence used)**
- 3.1, 3.2, 4.2, 4.2-W, 4.3, 4.3-W, 4.4 (referral/rejection), 4.5-W1, 4.5-W2, 4.7, 4.8 retention - no evidence named in source; proposed evidence given in C01, C02, C04, C05, C06, C07, C08, C10, C12, C13, C14, C16, C18.

## E. Self-check

Source items with no checklist row: **none**.
