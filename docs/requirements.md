# Requirements: Payments and Student Records System

| | |
| --- | --- |
| **Client** | Bright Minds Tuition Centre (Leicester, UK) |
| **Version** | 1.0 |
| **Status** | Approved by the client (simulated for this practice project), 30 Nov 2026 |
| **Source of truth** | The client's *Scope & Plan v1.0* document. This file is the developer version of it. |

> **Keep this file in sync with the client's Scope & Plan.** Every criterion the client can see must mean the same thing in both. If the client approves a change request, update the Scope & Plan version, this file, and the change log (section 12) in the same pull request as the code.

---

## 1. Goal

Every payment is recorded once, with who took it, so the centre always knows who has paid and who hasn't.

Today, payments are written in a notebook and copied into Excel weekly. Some are never recorded, so when a parent says "I paid in October," there is no reliable record to check.

---

## 2. Glossary

| Term | Meaning |
| --- | --- |
| **Admin** | The centre owner. Full access, including corrections, money totals and staff accounts. |
| **Staff** | Front-desk staff (3 people). Can manage students and batches and record payments. |
| **Batch** | A class group with a subject and a monthly fee, e.g. "Maths Y9". |
| **Monthly fee** | The amount a student owes per month. Stored as an **integer in pence** (£67.50 → `6750`). Never a float. |
| **Month** | A billing month, stored as a string in `YYYY-MM` format, e.g. `2027-01`. |
| **Active / Left** | A student's status. Students who leave are marked `LEFT`; they are never deleted. |
| **Archived** | A batch that is no longer used. Archived, never deleted. |
| **Amount due** | For one student and one month: monthly fee minus the sum of that month's payments, never below zero. |
| **Fully paid** | A month where the amount due is zero. |
| **Audit log** | A permanent record of every edit or deletion of a payment: who, when, old values, new values. |

---

## 3. Users and permissions

| Action | Admin | Staff |
| --- | :---: | :---: |
| Log in | ✅ | ✅ |
| Add and edit students and batches | ✅ | ✅ |
| Record a payment | ✅ | ✅ |
| See the unpaid list (names and amounts due) | ✅ | ✅ |
| Edit or delete a payment | ✅ | ❌ |
| See money totals (collected, still due) | ✅ | ❌ |
| Create and deactivate staff accounts | ✅ | ❌ |
| Import students from Excel | ✅ | ❌ |
| View the audit log | ✅ | ❌ |

Parents and students do not log in.

**Rule:** permissions are enforced **on the server**, in every server action and data query. Hiding a button in the UI is never enough.

---

## 4. Business rules

These rules apply across several features. Each feature must follow them.

1. **Fees:** a student's monthly fee defaults to their batch's fee and can be changed (sibling discounts, special rates).
2. **Money:** all amounts are integers in pence. Forms show pounds; the server converts. Totals are sums of integers, never floating-point maths.
3. **Amount due:** `max(0, student.monthlyFee − sum(payments for that student and month))`.
4. **Partial payments:** a month can receive any number of payments.
5. **Multi-month payments:** one payment action can cover several months. It is stored as **one payment row per month**, all created together.
6. **Duplicate protection:** there is no database rule against a second payment for the same month (partial payments are allowed). Instead, staff are warned when a month is already fully paid, and every correction is audited.
7. **Unpaid list:** includes only `ACTIVE` students with an amount due above zero for the chosen month.
8. **Time:** "this month" and all displayed dates use **UK time** (`Europe/London`). Timestamps are stored in UTC.
9. **Soft deletes:** students become `LEFT`, batches become archived. Payments are the only records that can be deleted, by admin only, and every deletion is audited.

---

## 5. Scope: MVP (Version 1)

The MVP is the smallest system that solves the problem in section 1. Each story below becomes one GitHub Issue with the same number.

Criteria marked **(tech)** are internal: the client never sees them, but they must be built and tested. All other criteria match the client's Scope & Plan.

### US-1 Staff logins

**As** the admin or a staff member, **I can** log in with my email and password, **so that** only the centre's people can see student and payment data.

- [ ] Login with email and password
- [ ] There is no public sign-up; the admin creates staff accounts
- [ ] The admin can deactivate a staff account; a deactivated user can't log in
- [ ] Anyone not logged in sees only the login page
- [ ] A wrong email or password shows a clear error message
- [ ] **(tech)** Every server action checks the session and role with `requireUser()`, not only the route middleware
- [ ] **(tech)** The first admin account is created by a seed script, not through the UI
- [ ] **(tech)** STAFF calling an admin-only action gets `FORBIDDEN`

### US-2 Batches

**As** the admin or a staff member, **I can** create and edit batches with a name, subject and monthly fee, **so that** students can be grouped and given a default fee.

- [ ] A batch has a name, subject and monthly fee (in pounds on screen)
- [ ] Batches can be archived, never deleted, so past payments stay intact
- [ ] Archived batches don't appear when adding a new student
- [ ] **(tech)** Fee validated as a positive integer in pence; "65.50" converts exactly to `6550`
- [ ] **(tech)** A logged-out call gets `UNAUTHENTICATED`

### US-3 Students

**As** the admin or a staff member, **I can** add, edit and search students, **so that** there is one reliable student list.

- [ ] A student has name, age, batch, parent's name, parent's phone and a monthly fee
- [ ] The fee is pre-filled from the chosen batch and can be changed
- [ ] Students who leave are marked "Left," not deleted
- [ ] The list can be searched by name and filtered by batch and status
- [ ] **(tech)** Search, filters and page number live in the URL (`/students?q=…&batch=…&page=2`)
- [ ] **(tech)** Pagination happens on the server; the browser never loads every student
- [ ] **(tech)** Only the fields above are stored (UK GDPR data minimisation)

### US-4 Excel import

**As** the admin, **I can** import the centre's existing Excel sheet of students once, **so that** staff don't re-type 180 students by hand.

- [ ] The admin uploads the `.xlsx` file
- [ ] A preview shows how many rows are valid and lists each invalid row with its row number and reason (e.g. missing name, unknown batch)
- [ ] Nothing is saved until the admin confirms
- [ ] **(tech)** Each row is validated with the same Zod schema as the student form
- [ ] **(tech)** All valid rows are saved in one transaction: all or nothing
- [ ] **(tech)** The uploaded file is not stored after the import
- [ ] **(tech)** Real student data is never committed, used in tests or loaded on staging; testing uses a fake copy with the same columns

### US-5 Record payments

**As** the admin or a staff member, **I can** record a payment for a student, **so that** every payment has a permanent record of who took it and when.

- [ ] Payment method: cash or bank transfer
- [ ] The amount defaults to the student's monthly fee and can be changed
- [ ] Who took the payment and when are saved automatically
- [ ] A month can receive several payments (partial payments)
- [ ] One payment can cover several months (paying upfront)
- [ ] A warning appears before recording a payment for a month that is already fully paid; staff can confirm and record it anyway
- [ ] **(tech)** A multi-month payment creates one row per month in a single transaction; if one fails, none are saved
- [ ] **(tech)** `amountDue()` is a pure, unit-tested function
- [ ] **(tech)** Test: a partial payment leaves the correct amount due

### US-6 Correct payments

**As** the admin, **I can** edit or delete a payment, **so that** mistakes can be fixed without losing the history.

- [ ] Only the admin can edit or delete a payment
- [ ] Every edit and deletion is recorded: who, when, old values and new values
- [ ] The admin can view the change history (audit log)
- [ ] **(tech)** The change and its audit row are written in the same transaction
- [ ] **(tech)** STAFF calling update or delete gets `FORBIDDEN`

### US-7 Unpaid list

**As** the admin or a staff member, **I can** see who hasn't fully paid for a chosen month, **so that** we know who to ask for payment.

- [ ] Shows each active student with an amount due for the chosen month: name, batch, fee, paid, due
- [ ] Defaults to the current month (UK time)
- [ ] A "Record payment" button on each row opens the payment form with the student and month filled in
- [ ] Only the admin sees money totals (collected and still due)
- [ ] The dashboard shows this month's unpaid count
- [ ] **(tech)** Amounts are calculated in the database (grouped sums), not by loading every payment into JavaScript
- [ ] **(tech)** The server never returns totals to STAFF

### US-8 Payment history

**As** the admin or a staff member, **I can** see a student's full payment history, **so that** I can answer "I paid in October" immediately.

- [ ] Each student's page lists every payment: month, amount, method, who took it, and the date
- [ ] Newest first
- [ ] Edit and delete buttons appear only for the admin (see US-6)

---

## 6. Milestones

| Milestone | Stories | Due |
| --- | --- | --- |
| **M1** | Project setup, wireframes approved, US-1, US-2, US-3, US-4 (on staging) | 15 Dec 2026 |
| **M2** | US-5, US-6, US-7, US-8 (on staging) | 29 Dec 2026 |
| **M3** | Production launch, real data import, staff training, handover | 2 Jan 2027 |

These match the GitHub Milestones.

---

## 7. Later (future versions)

Agreed with the client as good ideas for after launch. Each is a separate, paid change request.

- WhatsApp payment reminders to parents
- Receipts to send to parents
- Attendance tracking
- Parent or student logins

---

## 8. Out of scope

This project does **not** include the following. Listed in the client's Scope & Plan.

- Online card payments from parents
- Accounting, tax or financial reports beyond the monthly totals
- A native mobile app (App Store or Google Play); the web app works in phone browsers
- More than one centre location
- Importing any data other than the current student Excel sheet
- Hosting management or monitoring after the 30-day support period

---

## 9. Non-functional requirements

### Agreed with the client

- **Devices:** works on the front-desk laptop and on staff phones (responsive design).
- **Data protection (UK GDPR):** stores only the fields listed in US-3; hosted in a UK/EU region; HTTPS only; visible only to logged-in staff; real data never used in testing.
- **Backups:** daily database backups.
- **Currency and time:** GBP; UK time.

### Internal targets (ours, not promised to the client)

- Lists stay fast (under about 1 second) with 1,000 students and 3 years of payments.
- Works in the current versions of Chrome, Edge, Safari and Firefox.
- Every pull request passes lint, type checks, tests and a build in CI before merging.
- Production errors are reported to Sentry.

---

## 10. Assumptions

- Fewer than 1,000 students and 10 staff over the next two years.
- One centre location.
- The client pays hosting costs directly, in accounts in the client's name.
- The admin is the contact for data protection requests from parents.

---

## 11. Open questions

- None at approval. Add new questions here with a date, and move the answer into the relevant section once the client replies.

---

## 12. Change log

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 30 Nov 2026 | First approved version, from Scope & Plan v1.0 |
