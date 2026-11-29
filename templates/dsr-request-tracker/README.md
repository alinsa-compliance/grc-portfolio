# DSR Request Tracker

*Prepared by Alexandra Sanchez | Portfolio sample template | November 2026*

**Portfolio sample notice:** the sample cases are fictional (Harborline Financial, Inc.). This is not legal advice.

**Live Google Sheet:** [DSR Request Tracker](https://docs.google.com/spreadsheets/d/19B_av32rdwCk5YAaD09-U90qVH3_b23bq96VRJvhu9c/edit)

**Excel version:** `DSR_Request_Tracker.xlsx` (same tabs and formulas).

## What it does

A working log for privacy rights requests that follows the [DSR Operating Model](../../02-dsr-operating-model/dsr-operating-model.md). You enter the facts of each request. The sheet works out the legal due date, the internal target, whether an extension or a GDPR clock pause is valid, and flags cases that are overdue or at risk. The Dashboard tab rolls it up into KPIs.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use it and the deadline rules, with legal citations |
| Dashboard | `dashboard.csv` | Totals, on-time rate, median days to complete, extension rate, late notices, pause errors, QA pass rate, complaints, counts by request type and channel |
| Intake Log | `intake-log.csv` | 10 sample cases. Columns A to Q are inputs; R to AC are calculated; AD to AF log complaints and the monthly QA sample |
| Lists | `lists.csv` | Dropdown values (jurisdiction, request type, channel, verification, owner, status) |
| Holidays | `holidays.csv` | US federal holidays for 2026 and 2027, used by WORKDAY |
| Standards Alignment | `standards-alignment.csv` | Crosswalk of the tracker to IAPP and ISACA domains (self-assessment, not a certification) |

## Deadline rules built in

| Request | Legal deadline | Extension | Internal target |
|---|---|---|---|
| CCPA know, delete, correct | 45 calendar days (Civ. Code 1798.130(a)(2)(A); 11 CCR 7021(b)) | Up to 90 days total, notice within the first 45 days | 30 days |
| CCPA opt-out of sale/sharing, limit sensitive PI | 15 business days (11 CCR 7026(f), 7027) | None | 5 business days |
| CCPA acknowledgement | 10 business days (11 CCR 7021(a)) | None | Same |
| GDPR | One month (Art. 12(3)), next working day if it lands on a weekend or holiday | Two further months, notice in the first month | 21 days |
| Other US states | 45 days default | Usually 45 more; check the state law | 30 days |

**Clock pause:** GDPR only, when we ask for ID or scope details without undue delay. CCPA and other US state clocks never pause, and the sheet flags any pause entered on a non-GDPR case.

## Sample cases worth looking at

| Case | What it shows |
|---|---|
| DSR-0002 | Authorized agent, deletion partly denied (GLBA and BSA records kept). See Letter 1 in the sample letters. |
| DSR-0004 | Overdue case |
| DSR-0005 | Valid extension, new due date |
| DSR-0006 | GDPR clock paused while waiting on ID. See Letter 2. |
| DSR-0007 | Opt-out on the 15 business day clock |
| DSR-0008 | Pause entered on a CCPA case, flagged as not allowed |
| DSR-0010 | Extension notice sent late, so the 45-day deadline still applies and the case closed late |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of November 29, 2026. "Days remaining" and "Overdue" depend on today's date, so they change in the live sheet. Use the Google Sheet or the .xlsx file to work with live formulas.
