# Source-to-Checklist Traceability

Built from the traceability section (C) the refined prompt produced for each procedure. A source item can map to more than one checklist row. Section 5 completion evidence is mapped to the rows that produce it.

## Coverage summary

| Procedure | Source items traced | Checklist rows | Checklist rows not traced | Trace refs to rows that do not exist |
|---|---|---|---|---|
| SOP-IT-01 Laptop Return | 20 | 16 | none | none |
| SOP-FIN-02 Vendor Invoice | 21 | 17 | none | none |
| SOP-PRV-03 Data Access Request | 31 | 25 | none | none |
| **Total** | **72** | **64** | | |

## SOP-IT-01 Laptop Return
From section C of [01-laptop-return-checklist.md](01-laptop-return-checklist.md).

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

## SOP-FIN-02 Vendor Invoice
From section C of [02-vendor-invoice-checklist.md](02-vendor-invoice-checklist.md).

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: PO approved and issued | C2-01 |
| 3.2 Prerequisite: goods/services receipt recorded | C2-02 |
| 4.1 Log invoice in Invoice Register on day received | C2-03 |
| 4.2 Check required invoice fields | C2-04 |
| 4.2 Decision: any field missing -> return to vendor | C2-05 |
| 4.2-W Do not process it | C2-06 |
| 4.3 Check for duplicates | C2-07 |
| 4.3-W Do not process duplicate vendor + invoice number | C2-08 |
| 4.4 Three-way match | C2-09 |
| 4.4 Decision: 2% or less / more than 2% / no PO | C2-10 |
| 4.5 Budget Owner confirms coding and approves | C2-11 |
| 4.5-W Approvals must be obtained within 3 calendar days | C2-12 |
| 4.5-W2 PO raiser must not approve; route to alternate Budget Owner | C2-13 |
| 4.6 Decision: additional approval by amount | C2-14 |
| 4.7 Schedule payment in next weekly run (Thursday) | C2-15 |
| 4.8 Attach remittance advice and archive | C2-16 |
| 4.8 Retain for 7 years | C2-17 |
| 5 Evidence: Invoice Register entry | C2-03 |
| 5 Evidence: three-way match record | C2-09, C2-10 |
| 5 Evidence: approval record(s) | C2-11, C2-14 |
| 5 Evidence: remittance advice | C2-16 |

## SOP-PRV-03 Data Access Request
From section C of [03-data-access-request-checklist.md](03-data-access-request-checklist.md).

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: request received via privacy mailbox or web form | C3-01 |
| 3.2 Prerequisite: Privacy Case Register available | C3-02 |
| 3.3 Prerequisite: Data Owner list current | C3-03 |
| 4.1 Log request, case ID, receipt date; 30-day clock starts | C3-04 |
| 4.2 Acknowledgment within 3 business days | C3-05 |
| 4.3 Verify identity with two approved identifiers | C3-06 |
| 4.3-W No search or release before identity verified | C3-07 |
| 4.3 Decision: not verified / no reply in 14 days / verified | C3-08 |
| 4.4 Determine scope and validity | C3-09 |
| 4.4 Decision: manifestly unfounded or excessive / otherwise | C3-10 |
| 4.5 Data search request, due date 10 calendar days | C3-11 |
| 4.6 Data Owner searches and returns via secure share | C3-12 |
| 4.6 Decision: urgent -> 3 calendar days | C3-13 |
| 4.6-W Must respond within 3 calendar days if urgent | C3-14 |
| 4.6-W2 Do not send personal data as email attachment | C3-15 |
| 4.7 Consolidate and redact other individuals | C3-16 |
| 4.7-W Never disclose others' information without Legal Counsel approval | C3-17 |
| 4.8 Legal Counsel review for exemptions | C3-18 |
| 4.8 Decision: exemption applies -> document and withhold | C3-19 |
| 4.8-W Do not mention the legal hold | C3-20 |
| 4.9 Decision: extension once by up to 30 further days | C3-21 |
| 4.9-W Must notify Requester with reasons before day 30 | C3-22 |
| 4.10 Send via secure link expiring after 7 days | C3-23 |
| 4.11 Record response details and close case | C3-24 |
| 4.12 Retain case file for 3 years | C3-25 |
| 5 Evidence: identity verification record | C3-06, C3-08 |
| 5 Evidence: acknowledgment | C3-05 |
| 5 Evidence: Data Owner returns | C3-12, C3-13 |
| 5 Evidence: Legal Counsel sign-off | C3-18 |
| 5 Evidence: response and delivery record | C3-23 |
| 5 Evidence: closed register entry | C3-24 |

