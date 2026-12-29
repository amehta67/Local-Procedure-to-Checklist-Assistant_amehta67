# Compare Report: Checklists vs Source Procedures

Independent review produced by running `prompts\prompt-compare-validate.md` (code-box text only) for each SOURCE / CHECKLIST pair. Only the SOURCE was treated as truth. A human must confirm every finding. The comparison itself can be wrong.

## Totals

| Procedure | MISSING | ORDER | AMBIGUOUS | UNSUPPORTED | Total | High | Duplicate rows | Owner "Not specified" |
|---|---|---|---|---|---|---|---|---|
| 01 Laptop Return | 0 | 1 | 2 | 0 | 3 | 0 | 0 | 0 |
| 02 Vendor Invoice | 0 | 1 | 1 | 0 | 2 | 0 | 0 | 0 |
| 03 Data Access Request | 0 | 2 | 2 | 2 | 6 | 0 | 0 | 0 |
| **All** | **0** | **4** | **5** | **2** | **11** | **0** | **0** | **0** |

Severity scale: High = a mandatory control is affected (in effect, missing, weakened or bypassed); Medium = a control row is moved or an owner/outcome is assigned that could mislead; Low = wording or clarity only.

Notes that apply to all three checklists (not counted as findings):
- Rows marked "(proposed)" in Required evidence are not in the source. They are clearly labelled as proposals and the checklist lists them under "Missing evidence". A human must confirm or remove them before use.
- Owner labels on WARNING rows match the "(owner: <role>)" decisions recorded in the source.

---

## 01 - SOP-IT-01 Employee Laptop Return

SOURCE: `sample-input\01-laptop-return-simple.md`
CHECKLIST: `output\final\01-laptop-return-checklist.md`

### 1. MISSING
None found. Every prerequisite (3.1-3.2), step (4.1-4.9), decision (4.4, 4.5), warning (4.2-W, 4.3-W, 4.6-W) and section 5 evidence item has a row.

### 2. ORDER

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 1-O1 | Low | 4.6 / 4.6-W | C1-12, C1-13 | "4.6 The Technician runs the approved secure-wipe tool. - WARNING (owner: Technician): Start the wipe only after the serial number match in 4.4 is confirmed." | The source lists the warning after step 4.6. The checklist puts the gate (C1-12) before the step (C1-13). This is a different order, but it puts the gate first, which is correct. The control is not weakened. | No change needed. A human should confirm that the gate-first placement is intended. |

### 3. AMBIGUOUS

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 1-A1 | Low | 3.1 | C1-01 | "The Employee has copied any needed work files to the shared drive." | "any needed" is vague (who decides which files are needed is not stated). The FLAGS cover only the shared drive location. This vagueness is not flagged. | Add an AMBIGUOUS flag: "'any needed work files' - criteria and decision-maker not stated." |
| 1-A2 | Low | 4.2-W | C1-05 | "Do not release the device until the ticket is approved." | "release" is not defined. The proposed evidence ("Ticket approval visible before hand-over") quietly reads it as hand-over to the IT Service Desk, and this reading is not flagged. | Add an AMBIGUOUS flag: "'release' not defined; assumed to mean hand-over at 4.3." Or keep the source wording in the evidence. |

Already flagged correctly in the checklist: 4.2 "within 2 business days" start point; physical damage criteria; unnamed wipe tool and asset system; return receipt form.

### 4. UNSUPPORTED
None found. Owners, deadlines ("2 business days"), statuses ("In Stock") and evidence names match the source. Branch outcomes the source does not give are marked "outcome not stated in source".

### Duplicate rows
None found. (C1-08/C1-09 and C1-10/C1-11 each split one source item into STEP and DECISION rows. They are not duplicates.)

### Rows with owner "Not specified"
None found.

### Gate warnings placed after the step they control
None found. C1-05 (4.2-W) comes before C1-06 (hand-over). C1-12 (4.6-W) comes before C1-13 (wipe).

---

## 02 - SOP-FIN-02 Vendor Invoice Approval and Payment

SOURCE: `sample-input\02-vendor-invoice-approval-medium.md`
CHECKLIST: `output\final\02-vendor-invoice-checklist.md`

### 1. MISSING
None found. Every prerequisite (3.1-3.2), step (4.1-4.8), decision (4.2, 4.4, 4.6), warning (4.3-W, 4.5-W) and section 5 evidence item has a row. This includes "hold payment", "Do not process it", the "Thursday" run and "Retain for 7 years".

### 2. ORDER

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 2-O1 | Low | 4.5 / 4.5-W | C2-10, C2-11 | "4.5 The Budget Owner confirms the cost coding and approves the invoice. ... - WARNING (segregation of duties; owner: Budget Owner): The person who raised the PO must not approve the invoice." | The source lists the warning after step 4.5. The checklist puts the gate (C2-10) before the approval (C2-11). This is a different order, but it puts the gate first, which is correct. The control is not weakened. | No change needed. A human should confirm that the gate-first placement is intended. |

### 3. AMBIGUOUS

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 2-A1 | Low | 4.5 / 4.6 | C2-11, C2-12 | "Approvals must be obtained within 3 calendar days." | "Approvals" is plural and could also cover the 4.6 Finance Manager / Finance Director approvals. The checklist applies the 3-day limit only to C2-11 and gives C2-12 no deadline. It does not flag the unclear scope (only the unclear start point). | Add an AMBIGUOUS flag: "whether the 3 calendar day limit also applies to 4.6 approvals is not stated (C2-11, C2-12)." |

Already flagged correctly in the checklist: start point of the 3 calendar days; start point of the 7-year retention; basis of the "difference"; currency and tax for the amounts; payment run vs payment terms conflict.

### 4. UNSUPPORTED
None found. Thresholds ("2% or less", "more than 2%", "Over 5,000 up to and including 25,000", "Over 25,000"), "3 calendar days", "Thursday" and "7 years" match the source. The "5,000 or less" branch is marked "outcome not stated in source".

### Duplicate rows
None found.

### Rows with owner "Not specified"
None found.

### Gate warnings placed after the step they control
None found. C2-07 (4.3-W) comes before further processing (C2-08 onward). C2-10 (4.5-W) comes before C2-11.

---

## 03 - SOP-PRV-03 Personal Data Access Request

SOURCE: `sample-input\03-data-access-request-complex.md`
CHECKLIST: `output\final\03-data-access-request-checklist.md`

### 1. MISSING
None found. Every prerequisite (3.1-3.3), step (4.1-4.12), decision (4.3, 4.4, 4.6, 4.8, 4.9), warning (4.3-W, 4.6-W, 4.7-W, 4.8-W) and section 5 evidence item has a row. This includes "pause the clock", "once", "before day 30" and "expires after 7 days".

### 2. ORDER

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 3-O1 | Medium | 4.3-W | C3-10 (after C3-07, C3-08, C3-09) | "4.3 The Privacy Officer verifies the Requester's identity ... - WARNING (owner: Privacy Officer): Do not search for or release any data before identity is verified." | The source puts this warning right after 4.3, before the 4.3 decision and before 4.4. The checklist moves it after the 4.4 scope/validity rows (C3-08, C3-09). It still comes before the first search (C3-11), so the control still works. However, scoping in 4.4 now takes place before the identity gate is ticked. | Move C3-10 to directly after C3-06, before C3-07, to match the source. Or place it right after C3-07 and before C3-08. |
| 3-O2 | Medium | 4.7-W | C3-20 (after C3-16 to C3-19) | "4.7 The Privacy Officer consolidates the results and redacts ... - WARNING (owner: Privacy Officer): Never disclose information about other individuals without Legal Counsel approval." | The source puts this warning at 4.7 (consolidation and redaction), before Legal Counsel's 4.8 review. The checklist moves it after 4.8 and 4.9, to just before 4.10. It still comes before release (C3-21), so the control still works. However, it is no longer next to the redaction step where third-party information is handled, and it now comes after the Legal Counsel review where approval would normally be obtained. | Move C3-20 to directly after C3-15 (source position). If a final check before release is wanted, add a source-referenced pre-release check that does not replace the source-position row. |

### 3. AMBIGUOUS

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 3-A1 | Low | 4.6 | C3-13 | "A request is urgent when the Requester states a legal or time-critical need." | "time-critical" is vague (no criteria). The checklist flags who decides urgency but not this vague term. | Add an AMBIGUOUS flag: "'legal or time-critical need' - criteria not defined (C3-13)." |
| 3-A2 | Low | 4.8 | C3-16, C3-17 | "checks for exemptions (legal privilege, legal hold)" | The source does not say whether the two exemptions in parentheses are the full list or only examples. The checklist copies them without flagging this. | Add an AMBIGUOUS flag: "whether legal privilege and legal hold are the only exemptions is not stated." |

Already flagged correctly in the checklist: start points for 3 business days, 14, 10 and 3 calendar days, 7 days and 3 years; "manifestly unfounded or excessive"; how paused-clock time counts; "two approved identifiers" not listed.

### 4. UNSUPPORTED

| # | Severity | Source ref | Checklist ID | Source quote | Finding | Suggested correction |
|---|---|---|---|---|---|---|
| 3-U1 | Medium | 4.6 | C3-13 | "If the request is urgent, the Data Owner must respond within 3 calendar days." | The checklist makes the Data Owner the owner of the urgency DECISION. The source makes the Data Owner responsible only for meeting the 3-day response time, not for deciding urgency. The checklist's own GAPS say "Who decides whether a request is urgent ... is not stated", which contradicts the owner it assigns. | Set the C3-13 decision owner to "Not specified" and flag it. Or split the row: a DECISION with owner "Not specified" for the urgency decision, and a STEP owned by the Data Owner for "respond within 3 calendar days". |
| 3-U2 | Low | 4.5 / 4.6 | C3-13 | "with a due date of 10 calendar days" (4.5) | The branch "If not urgent -> due date of 10 calendar days (inferred from 4.5)" is not in the source. 4.6 states no non-urgent outcome. The inference is labelled, but it is placed in the action as a branch outcome. | Replace it with "If not urgent -> outcome not stated in source (4.5 due date of 10 calendar days may apply)". Or move the inference to FLAGS for a human to confirm. |

### Duplicate rows
None found.

### Rows with owner "Not specified"
None found. (See 3-U1: C3-13 should arguably be "Not specified" for the urgency decision.)

### Gate warnings placed after the step they control
None found. C3-10 (4.3-W) comes before C3-11, C3-12 and C3-21. C3-20 (4.7-W) comes before C3-21 (release). See 3-O1 and 3-O2 for gates moved later than where the source places them.
