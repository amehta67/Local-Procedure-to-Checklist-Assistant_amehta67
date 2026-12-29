# Compare Report: Checklists vs Source Procedures

Method: `prompts\prompt-compare-validate.md` (code box text only), run once per SOURCE/CHECKLIST pair. Only the SOURCE is treated as truth. Moving a warning earlier, to just before the step it restricts, is an intended method rule. It is reported only if it weakens a control. A human must confirm every finding.

## Totals

| Procedure | MISSING | ORDER | AMBIGUOUS | UNSUPPORTED | Total | High | Medium | Low | Duplicate rows | Owner "Not specified" |
|---|---|---|---|---|---|---|---|---|---|---|
| 01 Laptop Return | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 02 Vendor Invoice | 0 | 0 | 2 | 0 | 2 | 0 | 1 | 1 | 0 | 0 |
| 03 Data Access Request | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| **Total** | **0** | **1** | **2** | **0** | **3** | **0** | **1** | **2** | **0** | **0** |

Observation (not counted): Every row marked "(proposed)" in the Required evidence column has evidence that the source does not name. These rows are clearly labelled and listed under "Missing evidence" in each checklist's FLAGS. They are not counted as UNSUPPORTED, but a human must confirm or replace each one.

---

## 01 - Employee Laptop Return
SOURCE: `sample-input\01-laptop-return-simple.md` | CHECKLIST: `output\final\01-laptop-return-checklist.md`

### 1. MISSING
None found. Prerequisites 3.1 and 3.2, steps 4.1-4.9, decisions 4.4 and 4.5, warnings 4.2-W, 4.3-W and 4.6-W, and all section 5 evidence each have a row (C1-01 to C1-16).

### 2. ORDER
None found.
- 4.3-W is in C1-06 and was moved before 4.3 (C1-07). This is intended and makes the control stronger.
- 4.6-W is in C1-12 and was moved before 4.6 (C1-13). This is intended and makes the control stronger.

### 3. AMBIGUOUS
None found. The checklist flags the vague source wording ("any needed work files", "within 2 business days", "release the device", and the unnamed "approved secure-wipe tool"). It does not turn any of it into a specific value.

### 4. UNSUPPORTED
None found. All owners, numbers ("2 business days"), statuses ("In Stock") and outcomes match the source.

### Structural checks
- Duplicate rows: None found.
- Rows with owner "Not specified": None found.
- Warnings placed after a step they restrict: None found. 4.2-W (C1-05) comes before the hand-over in C1-07, 4.3-W (C1-06) comes before C1-07, and 4.6-W (C1-12) comes before C1-13.
- Warnings placed later than their source position: None found.

---

## 02 - Vendor Invoice Approval and Payment
SOURCE: `sample-input\02-vendor-invoice-approval-medium.md` | CHECKLIST: `output\final\02-vendor-invoice-checklist.md`

### 1. MISSING
None found. Prerequisites 3.1 and 3.2, steps 4.1-4.8, decisions 4.2, 4.4 and 4.6, warnings 4.3-W and 4.5-W, and all section 5 evidence each have a row (C2-01 to C2-17).

### 2. ORDER
None found.
- 4.5-W is in C2-11 and was moved before 4.5 (C2-12). This is intended and makes the segregation-of-duties control stronger.

### 3. AMBIGUOUS

**A2-1. The duplicate check conflicts with the earlier logging step, and the checklist does not flag it**
- Category: AMBIGUOUS
- Severity: Medium. This affects how the mandatory duplicate control is read, but the checklist copies the control word for word and does not weaken it.
- Source ref: 4.1, 4.3-W
- Checklist ID: C2-03, C2-07
- Quote: "The AP Clerk logs the invoice in the Invoice Register on the day it is received." / "Do not process the invoice if the same vendor and invoice number already exist in the Invoice Register."
- Issue: The invoice is logged in 4.1, before the duplicate check in 4.3. Its own entry will therefore always "already exist" in the Invoice Register. The source does not say whether the current entry is excluded from the check. The checklist leaves this unflagged.
- Suggested correction: Add an AMBIGUOUS flag: "4.3-W 'already exist in the Invoice Register' - the invoice was logged in 4.1, so it is unclear whether the check excludes the current entry. Confirm the rule with the AP Clerk process owner."

**A2-2. Prerequisite 3.1 conflicts with the 'no PO' branch, and the checklist does not flag it**
- Category: AMBIGUOUS
- Severity: Low
- Source ref: 3.1, 4.2, 4.4
- Checklist ID: C2-01, C2-05, C2-09
- Quote: "The Procurement Officer confirms a purchase order (PO) has been approved and issued." / "If there is no PO, reject the invoice and return it to the vendor."
- Issue: The prerequisite assumes that an approved PO exists. 4.2 also returns invoices that have no PO number. The 4.4 "no PO" branch therefore contradicts the prerequisite, or covers a case that is not defined (for example, a PO number that does not match an issued PO). The checklist copies both statements but does not flag the conflict.
- Suggested correction: Add an AMBIGUOUS flag: "3.1 vs 4.4 'If there is no PO' - the prerequisite says a PO is confirmed, so it is unclear when the no-PO branch applies."

### 4. UNSUPPORTED
None found.
- C2-10 (Procurement Officer review) comes from the source text "send to the Procurement Officer for review and hold payment".
- C2-14 and C2-15 match the 4.6 thresholds exactly: "Over 5,000 up to and including 25,000" and "Over 25,000".

### Structural checks
- Duplicate rows: None found. C2-09 and C2-10 share source ref 4.4 but have different owners and actions.
- Rows with owner "Not specified": None found.
- Warnings placed after a step they restrict: None found. 4.3-W (C2-07) comes before the processing steps in C2-08 onward, and 4.5-W (C2-11) comes before C2-12.
- Warnings placed later than their source position: None found.

---

## 03 - Personal Data Access Request
SOURCE: `sample-input\03-data-access-request-complex.md` | CHECKLIST: `output\final\03-data-access-request-checklist.md`

### 1. MISSING
None found. Prerequisites 3.1-3.3, steps 4.1-4.12, decisions 4.3, 4.4, 4.5 (urgency), 4.8 and 4.9, warnings 4.3-W, 4.6-W, 4.7-W and 4.8-W, and all six section 5 evidence items each have a row (C3-01 to C3-24).

### 2. ORDER

**O3-1. Within 4.5, the urgency decision comes before the send step**
- Category: ORDER
- Severity: Low. This is not a mandatory control, and the new order is logically needed.
- Source ref: 4.5
- Checklist ID: C3-12, C3-13
- Quote: "The Privacy Officer sends a data search request to the Data Owner of each in-scope system, with a due date of 10 calendar days. The Privacy Officer decides whether the request is urgent and states this in the search request."
- Issue: The source sentences list the send step first and the urgency decision second. The checklist puts the decision (C3-12) before the send step (C3-13). The urgency has to be stated in the request, so it must be decided before sending. The reorder is therefore reasonable, but the checklist does not mark it as a change.
- Suggested correction: Keep the order, and add a note to C3-12 such as "(moved before send: urgency must be stated in the search request, 4.5)".

### 3. AMBIGUOUS
None found. The checklist flags the vague wording and missing start points: "within 3 business days", "within 14 calendar days", "manifestly unfounded or excessive", "due date of 10 calendar days", "time-critical need", "within 3 calendar days", "expires after 7 days", "for 3 years", "release any data", "two approved identifiers", and the paused clock versus the extension. It does not turn any of it into a specific value.

### 4. UNSUPPORTED
None found.
- C3-11 (Legal Counsel decision) comes from the source text "refer it to Legal Counsel for a decision".
- C3-12 combines the 4.5 decision with the 4.6 urgency criterion. Both source refs are cited, and the wording is quoted from the source.

### Structural checks
- Duplicate rows: None found. C3-12 and C3-13 share source ref 4.5 but have different actions.
- Rows with owner "Not specified": None found.
- Warnings placed after a step they restrict: None found.
  - 4.3-W (C3-07) comes before the search steps in C3-13 and C3-15 and before the release in C3-22.
  - 4.6-W (C3-14) comes before C3-15.
  - 4.7-W (C3-17) comes before the disclosure in C3-22.
  - 4.8-W (C3-20) comes before the response in C3-22.
- Warnings placed later than their source position: None found.
- Note (not counted): 4.9 says the extension "applies at any point", and the Requester must be notified "before day 30". C3-21 is at the source position, so it is not later than the source. Users should still watch this deadline throughout the case, not only after C3-20.
