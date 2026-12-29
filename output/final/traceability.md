# Source-to-Checklist Traceability

Built from the traceability section (C) that prompt v3 produced for each procedure. A source item can map to more than one checklist row. Section 5 completion evidence is mapped to the rows that produce it.

## Coverage summary

| Procedure | Source items traced | Checklist rows | Checklist rows not traced | Trace refs to rows that do not exist |
|---|---|---|---|---|
| SOP-IT-01 Laptop Return | 21 | 16 | none | none |
| SOP-FIN-02 Vendor Invoice | 21 | 17 | none | none |
| SOP-PRV-03 Data Access Request | 30 | 24 | none | none |
| **Total** | **72** | **57** | | |

## SOP-IT-01 Laptop Return
From section C of [01-laptop-return-checklist.md](01-laptop-return-checklist.md).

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

## SOP-FIN-02 Vendor Invoice
From section C of [02-vendor-invoice-checklist.md](02-vendor-invoice-checklist.md).

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: PO approved and issued | C2-01 |
| 3.2 Prerequisite: receipt recorded | C2-02 |
| 4.1 Log invoice in Invoice Register | C2-03 |
| 4.2 Check required fields | C2-04 |
| 4.2 Decision: field missing -> return, do not process | C2-05 |
| 4.3 Check for duplicates | C2-06 |
| 4.3-W Do not process duplicate | C2-07 |
| 4.4 Three-way match | C2-08 |
| 4.4 Decision: 2% or less / more than 2% / no PO | C2-09 |
| 4.4 Procurement Officer review (branch action by other role) | C2-10 |
| 4.5 Budget Owner confirms coding and approves | C2-12 |
| 4.5-W Segregation of duties | C2-11 |
| 4.6 Decision: additional approval by amount | C2-13 |
| 4.6 Finance Manager approval | C2-14 |
| 4.6 Finance Director approval | C2-15 |
| 4.7 Schedule payment | C2-16 |
| 4.8 Attach remittance advice, archive, retain | C2-17 |
| Evidence: Invoice Register entry | C2-03 |
| Evidence: Three-way match record | C2-08 |
| Evidence: Approval record(s) | C2-12, C2-14, C2-15 |
| Evidence: Remittance advice | C2-17 |

## SOP-PRV-03 Data Access Request
From section C of [03-data-access-request-checklist.md](03-data-access-request-checklist.md).

| Source item | Checklist ID(s) |
|---|---|
| 3.1 Prerequisite: received via privacy mailbox or web form | C3-01 |
| 3.2 Prerequisite: Privacy Case Register available | C3-02 |
| 3.3 Prerequisite: Data Owner list entry current | C3-03 |
| 4.1 Log request, case ID, receipt date, clock start | C3-04 |
| 4.2 Acknowledgment within 3 business days | C3-05 |
| 4.3 Verify identity | C3-06 |
| 4.3-W No search or release before identity verified | C3-07 |
| 4.3 Decision: identity verified / not verified / no reply | C3-08 |
| 4.4 Determine scope and validity | C3-09 |
| 4.4 Decision: manifestly unfounded or excessive | C3-10 |
| 4.4 Legal Counsel decision (branch action by other role) | C3-11 |
| 4.5 Decision: urgency (criterion in 4.6) | C3-12 |
| 4.5 Send data search request | C3-13 |
| 4.6 Each Data Owner searches and returns results | C3-15 |
| 4.6-W No personal data as email attachment | C3-14 |
| 4.7 Consolidate and redact | C3-16 |
| 4.7-W No disclosure about other individuals without Legal Counsel approval | C3-17 |
| 4.8 Legal Counsel review | C3-18 |
| 4.8 Decision: exemption applies | C3-19 |
| 4.8-W Do not mention legal hold | C3-20 |
| 4.9 Extension | C3-21 |
| 4.10 Send response via secure download link | C3-22 |
| 4.11 Record and close case | C3-23 |
| 4.12 Retain case file 3 years | C3-24 |
| Evidence: Identity verification record | C3-06 |
| Evidence: Acknowledgment | C3-05 |
| Evidence: Data Owner returns | C3-15 |
| Evidence: Legal Counsel sign-off | C3-18 |
| Evidence: Response and delivery record | C3-22 |
| Evidence: Closed register entry | C3-23 |

