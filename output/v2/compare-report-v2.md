# Compare Report: Checklists vs Source

Reviewer: independent run of `prompts\prompt-compare-validate.md` (code-box text only), 12/29/2026.
Inputs: the three `sample-input\` sources and the matching `output\final\` checklists only.
Owners set in each checklist's section F (signed by the procedure owner) are treated as owner-approved and are not reported as UNSUPPORTED.

> A human must confirm every finding. The comparison itself can be wrong.

## Totals

| Procedure | MISSING | ORDER | AMBIGUOUS | UNSUPPORTED | Total findings | High | Duplicate rows | Owner "Not specified" |
|---|---|---|---|---|---|---|---|---|
| 01 Laptop return | 0 | 1 | 2 | 1 | 4 | 1 | 0 | 0 |
| 02 Vendor invoice | 0 | 1 | 2 | 3 | 6 | 1 | 0 | 0 |
| 03 Data access request | 0 | 0 | 4 | 3 | 7 | 0 | 1 pair (C3-13 / C3-14) | 1 (C3-01) |
| **Total** | **0** | **2** | **8** | **7** | **17** | **2** | **1 pair** | **1** |

---

## 01 - SOP-IT-01 Employee Laptop Return

Source: `sample-input\01-laptop-return-simple.md`. Checklist: `output\final\01-laptop-return-checklist.md`.

### 1. MISSING
None found.

### 2. ORDER

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| O1-1 | High | 4.6 WARNING | C1-13 (after C1-12) | "WARNING: Start the wipe only after the serial number match in 4.4 is confirmed." | The gate row C1-13 is listed after the wipe step C1-12 it controls. A user working top-down runs the wipe before reaching the gate. (The 4.4 decision C1-09 does come earlier, which reduces but does not remove the risk.) | Move C1-13 above C1-12, or merge it into C1-12 as a precondition ("Only after C1-09 match is confirmed: run the approved secure-wipe tool"). |

### 3. AMBIGUOUS (vague source wording left unflagged)

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| A1-1 | Low | 4.2 | C1-04 | "The Manager approves the ticket within 2 business days." | The start point of the 2 business days (ticket submission? assignment?) is not stated and not flagged. Section D flags only the missing outcome. | Add a flag: "start point of the 2 business days not stated". |
| A1-2 | Low | 3.1 | C1-01 | "The Employee has copied any needed work files to the shared drive." | "any needed work files" (who decides what is needed) and "the shared drive" (which drive) are vague and not flagged. | Add an AMBIGUOUS flag for 3.1. |

### 4. UNSUPPORTED

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| U1-1 | Low | 3.1, 3.2, 4.2-W, 4.3, 4.3-W, 4.4, 4.5, 4.6, 4.6-W | C1-01, C1-02, C1-05, C1-06, C1-07, C1-08, C1-09, C1-10, C1-12, C1-13 | Section 5: "Approved ticket, wipe certificate, updated asset record, return receipt." | The "(proposed)" evidence items (e.g. "Ticket approval timestamp precedes device hand-in") are not in the source. They are labelled and listed in section D, so this is low risk, but they are not source requirements. | Keep the "(proposed)" label and get owner sign-off before treating them as required evidence. |

### Duplicate rows
None found.

### Rows with owner "Not specified"
None found. (C1-05 was changed from "Not specified" to Employee in section F; owner-approved.)

### Reviewer notes (not counted as findings)
- Section F says a warning with no named role belongs to "the role of the step it belongs to". 4.2 is the Manager's step, but C1-05 was set to Employee. Employee is a sensible owner for "Do not release the device", but it does not match the stated rule. The owner should confirm.
- Section D "Missing owners" still lists C1-05 although section F has since assigned an owner. This is a stale flag.

---

## 02 - SOP-FIN-02 Vendor Invoice Approval and Payment

Source: `sample-input\02-vendor-invoice-approval-medium.md`. Checklist: `output\final\02-vendor-invoice-checklist.md`.

### 1. MISSING
None found.

### 2. ORDER

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| O2-1 | High | 4.5 WARNING (segregation of duties) | C2-13 (after C2-11) | "WARNING (segregation of duties): The person who raised the PO must not approve the invoice. Route it to an alternate Budget Owner." | The segregation-of-duties check is listed after the approval step C2-11 it controls. The check must happen before approval. | Move C2-13 above C2-11, or make it a precondition of C2-11. |

### 3. AMBIGUOUS (vague source wording left unflagged)

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| A2-1 | Low | 4.3 WARNING | C2-08 | "Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register." | The source does not say what to do with a duplicate (return, reject, or record), and this is not flagged. | Add a flag: "action for a detected duplicate not stated". |
| A2-2 | Low | 4.5 | C2-12 | "Approvals must be obtained within 3 calendar days." | The start point of the 3 calendar days is not stated, and it is unclear whether the limit covers the 4.6 additional approvals ("Approvals", plural). Section D flags only the missing outcome. | Add a flag covering the start point and scope of the 3-day limit. |

### 4. UNSUPPORTED

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| U2-1 | Low | 4.2 | C2-06 | "If any field is missing, return the invoice to the vendor. Do not process it." | The checklist types this as WARNING with ref "4.2-W", but the source does not label it as a WARNING. It is part of the 4.2 decision. | Type it as part of the DECISION C2-05, or mark the type as a checklist classification. |
| U2-2 | Low | 4.5 | C2-12 | "Approvals must be obtained within 3 calendar days." | The checklist types this as WARNING with ref "4.5-W", but it is step text, not a source WARNING. | Retype it as STEP/deadline, or fold it into C2-11. |
| U2-3 | Low | 3.1, 3.2, 4.2, 4.2-W, 4.3, 4.3-W, 4.5-W, 4.5-W2, 4.7, 4.8 | C2-01, C2-02, C2-04, C2-05, C2-06, C2-07, C2-08, C2-12, C2-13, C2-15, C2-17 | Section 5: "Invoice Register entry, three-way match record, approval record(s), remittance advice." | The "(proposed)" evidence items are not in the source. They are labelled and listed in section D. | Keep the label and get owner sign-off before treating them as required. |

### Duplicate rows
None found.

### Rows with owner "Not specified"
None found. (C2-13 was changed to Budget Owner in section F; owner-approved.)

### Reviewer notes (not counted as findings)
- Section D "Missing owners" still lists 4.5-W2 (C2-13) although section F assigned an owner. This is a stale flag.

---

## 03 - SOP-PRV-03 Personal Data Access Request

Source: `sample-input\03-data-access-request-complex.md`. Checklist: `output\final\03-data-access-request-checklist.md`.

### 1. MISSING
None found.

### 2. ORDER
None found. (Gates come before the steps they control: C3-07/C3-08 identity gate before the C3-11 search, and C3-10 validity before C3-11. The 4.9 "applies at any point" placement is already flagged in section D.)

### 3. AMBIGUOUS (vague source wording left unflagged)

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| A3-1 | Low | 4.2 | C3-05 | "The Intake Analyst sends an acknowledgment to the Requester within 3 business days." | The start point of the 3 business days (receipt or logging) is not stated and not flagged. | Add a flag. |
| A3-2 | Low | 4.5 | C3-11, C3-13 | "with a due date of 10 calendar days" | The start point of the 10 calendar days is not stated and not flagged. The equivalent gap for 4.6 is flagged. | Add a flag. |
| A3-3 | Low | 4.10 | C3-23 | "a secure download link that expires after 7 days" | The source does not say whether these are calendar or business days, and this is not flagged. Other durations in the source specify the type. | Add a flag. |
| A3-4 | Low | 3.3 | C3-03 | "The Data Owner ensures the Data Owner list is current." | Section 2 says there is one Data Owner "per in-scope system", so it is unclear which Data Owner maintains the list. This is not flagged. | Add a flag. |

### 4. UNSUPPORTED

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| U3-1 | Low | 4.6 | C3-14 | "If the request is urgent, the Data Owner must respond within 3 calendar days." | The checklist types this as WARNING with ref "4.6-W", but it is step text, not a source WARNING. It also duplicates C3-13 (see below). | Delete C3-14 and keep C3-13. |
| U3-2 | Low | 4.5 / 4.6 | C3-13 | "with a due date of 10 calendar days" (4.5) | "If not urgent -> due date of 10 calendar days from 4.5 applies" is an inferred branch. 4.6 does not state the non-urgent outcome. The inference is reasonable but should be labelled. | Label it "(inferred from 4.5)" or "outcome not stated in source". |
| U3-3 | Low | 3.1-3.3, 4.1, 4.3-W, 4.4, 4.5, 4.6-W, 4.6-W2, 4.7, 4.7-W, 4.8, 4.8-W, 4.9, 4.9-W, 4.12 | C3-01-C3-04, C3-07, C3-09-C3-11, C3-14-C3-17, C3-19-C3-22, C3-25 | Section 5: "Identity verification record, acknowledgment, Data Owner returns, Legal Counsel sign-off, response and delivery record, closed register entry." | The "(proposed)" evidence items are not in the source. They are labelled and listed in section D. | Keep the label and get owner sign-off before treating them as required. |

### Duplicate rows
- **C3-13 and C3-14**: both state the urgent 3-calendar-day response from 4.6 ("If the request is urgent, the Data Owner must respond within 3 calendar days."). Keep C3-13 and delete C3-14.

### Rows with owner "Not specified"
- **C3-01** (3.1, "The request was received through the privacy mailbox or web form."): the source names no role, and section F does not assign one. Suggested: the owner should assign one (e.g. Intake Analyst, who logs the request in 4.1), or keep it as a state check.

### Reviewer notes (not counted as findings)
- Section D "Missing owners" still lists C3-07, C3-15, C3-17 and C3-20 although section F assigned owners. This is a stale flag.
- C3-20 ("Do not mention the legal hold itself in the response") is owned by Legal Counsel per section F, but the Privacy Officer sends the response (4.10, C3-23). The owner may want to confirm who checks the final response.
