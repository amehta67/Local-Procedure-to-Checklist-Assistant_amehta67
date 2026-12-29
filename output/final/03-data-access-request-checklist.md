# Checklist: SOP-PRV-03 Personal Data Access Request (v2, final)

Source: [03-data-access-request-complex.md](../../sample-input/03-data-access-request-complex.md) | Prompt: v2

## A. Extraction summary
- Roles: Requester, Intake Analyst, Privacy Officer, Data Owner, Legal Counsel, Privacy Case Registrar
- Prerequisites: request received via mailbox/form; case register available; Data Owner list current
- Decisions: identity verified or not (4.3); unfounded/excessive (4.4); exemption applies (4.8); extension (4.9)
- Warnings: 4.3, 4.6, 4.7, 4.8
- Completion evidence: identity verification record, acknowledgment, Data Owner returns, Legal Counsel sign-off, response and delivery record, closed register entry

## B. Checklist
| ID | Type | Owner | Action | Required evidence | Status | Source ref |
|---|---|---|---|---|---|---|
| C3-01 | PREREQ | Not specified | Confirm request came through the privacy mailbox or web form | (proposed) Source channel in register | Not started | 3.1 |
| C3-02 | PREREQ | Privacy Case Registrar | Ensure the Privacy Case Register is available | None named in source | Not started | 3.2 |
| C3-03 | PREREQ | Data Owner | Ensure the Data Owner list is current | None named in source | Not started | 3.3 |
| C3-04 | STEP | Intake Analyst | Log request, assign case ID, record receipt date. 30 calendar day clock starts at receipt | Register entry | Not started | 4.1 |
| C3-05 | STEP | Intake Analyst | Send acknowledgment to Requester within 3 business days | Acknowledgment | Not started | 4.2 |
| C3-06 | STEP | Privacy Officer | Verify Requester identity using two approved identifiers | Identity verification record | Not started | 4.3 |
| C3-07 | WARNING | Privacy Officer | Do NOT search for or release any data before identity is verified | None named in source | Not started | 4.3-W |
| C3-08 | DECISION | Privacy Officer | Not verified: request additional information ONCE and pause the clock; no reply in 14 calendar days: close case as "Unverified". Verified: continue | (proposed) Request and closure recorded in register | Not started | 4.3-D |
| C3-09 | STEP | Privacy Officer | Determine scope of the request and whether it is valid | (proposed) Scope note in register | Not started | 4.4 |
| C3-10 | DECISION | Privacy Officer; Legal Counsel | Manifestly unfounded or excessive: refer to Legal Counsel for a decision. Otherwise: continue | (proposed) Referral recorded | Not started | 4.4-D |
| C3-11 | STEP | Privacy Officer | Send a data search request to the Data Owner of each in-scope system, due in 10 calendar days | (proposed) Copies of search requests | Not started | 4.5 |
| C3-12 | STEP | Data Owner | Search and return results to Privacy Officer through the secure share. If the request is urgent, respond within 3 calendar days. Urgent = the Requester states a legal or time-critical need | Data Owner returns | Not started | 4.6 |
| C3-13 | WARNING | Data Owner | Do NOT send personal data as an email attachment | None named in source | Not started | 4.6-W |
| C3-14 | STEP | Privacy Officer | Consolidate results and redact the names, IDs and contact details of other individuals | (proposed) Redacted package | Not started | 4.7 |
| C3-15 | WARNING | Privacy Officer | NEVER disclose information about other individuals without Legal Counsel approval | Legal Counsel approval (see 5) | Not started | 4.7-W |
| C3-16 | STEP | Legal Counsel | Review the package and check for exemptions (legal privilege, legal hold) | Legal Counsel sign-off | Not started | 4.8 |
| C3-17 | DECISION | Legal Counsel | Exemption applies: document the reason and withhold affected items. None: continue | (proposed) Documented reason | Not started | 4.8-D |
| C3-18 | WARNING | Legal Counsel | Do NOT mention the legal hold itself in the response to the Requester | None named in source | Not started | 4.8-W |
| C3-19 | DECISION | Privacy Officer | Any time: if response cannot finish within 30 calendar days, may extend ONCE by up to 30 further calendar days and must notify Requester with reasons BEFORE day 30 | (proposed) Extension notice | Not started | 4.9 |
| C3-20 | STEP | Privacy Officer | Send response through a secure download link that expires after 7 days | Response and delivery record | Not started | 4.10 |
| C3-21 | STEP | Privacy Officer | Record response date, content summary and any exemptions in the register; close the case | Closed register entry | Not started | 4.11 |
| C3-22 | STEP | Privacy Officer | Retain the case file for 3 years | (proposed) Retention date on case | Not started | 4.12 |
| C3-23 | STEP | Privacy Officer | Confirm completion evidence is present (see Section 5 of source) | All six items | Not started | 5 |

## D. Flags
- Note (C3-12): "urgent" is not defined in the source; a human should define it.
- Ambiguous: none.
- Missing owner: C3-01 (the source names none). Warning owners for C3-07, C3-13, C3-15, C3-18 are not named in the source; they were inferred from the parent step and confirmed by the owner on 12/29/2026.
- Evidence marked "(proposed)" was reviewed and accepted by the owner on 2026-12-29. The marker is kept to show the source does not require it.
- C3-19 is an any-time rule, not a sequential step. It is kept at its source position and must be watched throughout.
- Missing evidence in source (marked "(proposed)"): C3-01, C3-08, C3-09, C3-10, C3-11, C3-14, C3-17, C3-19, C3-22.

## E. Self-check
Source items with no checklist row: none.
