# UVEC ERP — HR Module

Custom ERP for UVEC Engineering Consultancy, built on **CodeIgniter 4.7 / PHP 8.2 / MariaDB**.

## About the source document

`docs/UVEC_ERP_HR_Module_Execution_Manual_f (1).docx` (ref `UVEC-ERP-HR-EXEC-001` v1.1) is written
as an **ERPNext / Frappe HR configuration manual**. We are not deploying ERPNext. The manual is read
as a **requirements specification**: its object names (Employee, Leave Type, Salary Component,
Appraisal Cycle…) are the data model we mirror, and its `bench` / Customize Form / fixtures tasks are
ignored. Migrations are the "version-controlled, never hand-built in Production" mechanism the manual
demands in Task 0.6.

Deferred by the manual itself: loans & deductions, increment & penalty adjustments, grievances.

## Setup

```bash
composer install
# .env already points at uvec_erp_dev
php spark migrate
php spark db:seed DatabaseSeeder
```

Served at <http://localhost/uvecerp> via the root `.htaccess`, which forwards into `public/`.
Demo sign-in: `admin` / `Uvec@2026`.

```bash
composer dump-autoload   # vendor/autoload.php is not in the repo
vendor/bin/phpunit tests/unit
```

> The legacy `uvec_erp` database is **frozen as a reference**. The live schema is `uvec_erp_dev`.

## Scheduled tasks

```bash
php spark hr:expiry-alerts        # daily;   --dry to preview
php spark hr:accrue-leave         # monthly; --catchup to backfill the period, --month YYYY-MM
php spark hr:process-attendance   # daily;   --from / --to / --employee
```

`hr:expiry-alerts` notifies HR and the employee about compliance documents nearing expiry. Each
document type carries its own notice period (passport 90 days, visa 45, Emirates ID 30), so one pass
covers them all.

`hr:accrue-leave` credits earned-leave instalments (2.5 days a month against the UAE 30-day annual
entitlement). Both commands are idempotent — a re-run credits and notifies nothing twice.

```bash
php spark payroll:email-slips --entry 1 --dry   # Task 10.6; refuses while encrypt_salary_slip is on
```

## Build order

The manual orders phases for *configuration*, where Workflow and permissions are pre-existing engines
configured late. In a code build they must come **first** — leave, attendance requests, timesheets and
expense claims all depend on approval routing. So Phase 15 (workflows) and Phase 14's permission model
were pulled into the foundation.

B8 was taken ahead of B7 for the same reason. Payroll (B9, B10) pulls its payable hours from approved
timesheets, and project cost and revenue have nowhere to come from until timesheets exist. B7 was then
built before B14, because Task 14.3 asks the ESS portal to confirm geofenced check-in works inside
self-service — so B7 was never the block nothing depended on, whatever this file used to say.

Two modules the manual treats as prerequisites owned by other streams do not exist, and HR cannot proceed
without them, so each got a deliberately thin slice: **Projects** (for Tasks 4.4 / 4.5 and Phase 8) and a
**Chart of Accounts with a general ledger** (for Task 9.3's account mapping and Task 10.3's posting).
Neither is the Finance or Projects module. Both are the minimum that lets HR be correct.

| Block | Manual phase | Status |
|---|---|---|
| B0 Scaffold, RBAC, approval engine, audit | 0, 14 (perms), 15 | ✅ |
| B1 Organisation | 1 | ✅ |
| B2 Settings & numbering | 2 | ✅ |
| B3 Employee master & compliance | 3 | ✅ |
| B4 Life cycle + minimal Projects | 4 | ✅ |
| B5 Leave | 5 | ✅ |
| B6 Attendance, shifts, overtime | 6 | ✅ |
| B7 Geofenced check-in (PWA) | 7 | ✅ |
| B8 Timesheets, cost & revenue | 8 | ✅ |
| B9 Payroll foundation | 9 | ✅ |
| B10 Payroll run, GL, WPS SIF | 10 | ✅ |
| B11 Expenses & travel | 11 | ✅ |
| B12 Appraisal & KPIs | 12 | ✅ |
| B13 Training & skills | 13 | ✅ |
| B14 ESS portal | 14 | ✅ |
| B15 Reports & dashboards | 16 | ✅ |

Every block is built. Phase 15 (data migration and cutover) is the manual's own go-live runbook rather
than software to write, and what it asks of the application already exists: a naming series that resumes
from a legacy counter, an opening leave balance that lands as a ledger entry, an opening GL balance that
posts as a journal.

## Things to know before the next phase

- **`employees.is_uae_national` is an explicit flag**, not derived from the free-text `nationality`
  column, because GPSSA eligibility must not depend on whether someone typed "UAE", "Emirati" or
  "United Arab Emirates".
- **`employment_types` gates statutory cost** via `gratuity_eligible` / `gpssa_eligible` /
  `leave_eligible`, per manual Task 1.6.
- **Payable hours are ready for the salary slip.** `TimesheetService::payableHours()` returns approved
  timesheet hours for a period, and `salary_structures.salary_slip_based_on_timesheet` is the switch.
  Task 8.6 says to validate it on a sample slip first, so it is off on all three seeded structures.
- **Task 10.6's pay slip encryption is not implemented, and the command says so.** Encrypting a slip
  means password-protecting a PDF, and there is no PDF layer. `payroll:email-slips` **refuses to run**
  while `payroll.encrypt_salary_slip` is on, rather than quietly emailing everybody's salary in plain
  text. Turning it off is a decision for HR to take deliberately. B14's ESS portal is the answer it
  pointed at: the slip is delivered in the application, at `/me/payslips`, and never leaves it.
- **The WPS field order must be confirmed with the bank.** The manual's own risk register and cutover
  checklist say so. Banks differ on the trailing optional fields, and a file the bank rejects is a
  payroll that does not arrive.
- **Task 11.4 was already delivered.** Visa, medical and insurance expiry tracking came with Phase 3;
  `php spark hr:expiry-alerts` is the notification. Phase 11 only had to confirm it, and it does — the
  seeded data has four documents inside their reminder windows, one of them already lapsed.
- **Removing a skill from a role profile erases everybody's gap in it.** That is the right answer when
  the role genuinely does not need it, and the wrong one when a training budget is tight. The role
  profile screen says so, because nothing else in the system will.
- **Deleting a training result does not undo the skill it earned.** A skill map records what somebody
  demonstrated on the day; deleting the paperwork later does not unteach them. Re-assess them by hand if
  the pass was wrong.
- **Task 12.7 recommends a salary band; it never writes one.** The manual says "any salary change is
  applied via a revised Salary Structure Assignment" and that the rating-to-outcome rule is HR's to
  agree. `AppraisalService::BANDS` is therefore a **starting point for that conversation**, not policy:
  4.5+ → 8%, 3.5+ → 5%, 2.5+ → 3%, below → nothing. Agree them with the HR owner before go-live.
- **Task 11.3's "reimbursement via payroll" is not built.** A claim is reimbursed by a payment out of
  the bank. Routing it through the salary slip instead would need an earning component fed from the
  claim, and would delay the money to the next payroll date; neither is obviously right, and the manual
  offers both. Decide with Finance before building it.
- **Phase 7 has no mobile app, and the geofence proves nothing on its own.** Check-in is a PWA using the
  browser Geolocation API, which is **spoofable**: a determined employee can post any coordinates they
  like. Validating on the server raises the cost of cheating; it does not prevent it. The control that
  actually holds is that an out-of-geofence punch is *refused* and the only way in is an attendance
  request somebody has to approve.
- **Task 8.5's Sales Invoice is deferred, not skipped.** Billable revenue is computed and a project's
  invoice-ready lines are shown as work in progress, but nothing marks a line as invoiced, because Sales
  Invoices belong to the unbuilt Sales module. Building the invoice here would mean inventing where it
  posts.

## Architecture notes

- `app/Libraries/Acl.php` — permissions plus **row scoping** (`all` / `branch` / `department` / `own`).
  Manual Task 14.1's "employees see only their own records" is a row-level rule applied to every
  query, and it **fails closed**: a permission the user does not hold yields `WHERE 1=0`.
- `app/Libraries/ApprovalEngine.php` — one doc_type-addressed engine for every approvable document.
  Approver resolution is the department's nominated approver, falling back to `reports_to`, and
  finally to an HR role inbox so a document is never stranded.
- `app/Libraries/NamingSeries.php` — `HR-EMP-.####`, `LV-.YYYY.-.####`; counters reserved under
  `SELECT … FOR UPDATE` so concurrent requests cannot collide.
- `app/Libraries/AuditLogger.php` — append-only trail; `update` entries store a diff, not a full row.
- `app/Libraries/LeaveService.php` — balances are **derived from `leave_ledger_entries`, never stored**.
  Every event (allocation, accrual, approved application, cancellation, encashment) appends a signed
  row; the balance is their sum. A stored counter drifts the moment an application is cancelled or
  back-dated. Two rules worth knowing:
  - The ledger is debited **only on approval**, and `consume()` is idempotent, so a double-submitted
    approve form cannot deduct the days twice.
  - The monthly accrual instalment derives from the **un-pro-rated** policy entitlement, with the
    pro-rated allocation acting purely as a ceiling. Dividing a pro-rated cap by 12 would under-credit
    a mid-year joiner — they have fewer months left, not a smaller monthly rate. A 1 July joiner
    accrues 2.5/month for six months and lands exactly on their 15-day pro-rated cap.
- `app/Libraries/LifecycleService.php` — onboarding/separation share one `employee_boardings` table,
  discriminated by `boarding_type`; template activities are **copied** onto a boarding, never joined,
  so editing a template cannot rewrite a completed checklist. `separationBlockers()` hard-blocks
  separating anyone who still has direct reports, department approver duties, open projects they
  manage, or documents awaiting their approval — disabling their login would strand live documents.
- `app/Libraries/AttendanceService.php` — auto attendance applies rules in strict precedence:
  before `process_attendance_after` → untouched; a `manual`/`request` row → never overwritten;
  approved leave → beats the punch log; a holiday **with** punches → Present (owed compensatory off);
  otherwise the punches decide. Two traps it avoids:
  - Worked hours are the **sum of IN→OUT pairs**, not last-minus-first — leaving site for three hours
    is not three hours worked.
  - A dangling IN reaches forward past `allow_checkout_after_minutes` (bounded, never into the next
    shift) for the punch that closes it. Otherwise someone working late loses their check-out *and*
    gets marked Half Day.
  - `minimum_overtime_minutes` (default 30) floors overtime. Without it, arriving five minutes early
    pays every employee overtime every day.
- `app/Libraries/TimesheetService.php` — project cost and revenue are **derived** by summing the lines
  of *approved* timesheets. Nothing is accumulated onto `projects`, so cancelling an approved timesheet
  withdraws its cost with no unwind step to forget. That is the leave ledger's lesson applied again, and
  the three rules that keep it honest are:
  - **Rates are snapshotted onto the line, cost is derived from them.** Repricing an activity type must
    not silently restate work that was already approved — the same reasoning that puts `balance_before`
    on a leave application. An approved timesheet refuses to be repriced at all.
  - **A rate is resolved against the work date, not today.** `activity_costs` carries an
    `effective_from`; a rate rise in July must not restate what June cost. Resolution order is the
    employee's override, then the activity type's default (Phase 9's salary-derived rate slots between).
  - **Billable is a conjunction, never a single flag.** An hour bills only if the employee asked to bill
    it, *and* the activity is billable, *and* it landed on a billable project. Trusting the line's own
    flag would invoice internal admin time booked under a billable activity. Non-billable work still
    costs; only the revenue is zeroed.

  Utilisation (Task 8.7) divides billable hours by **working days × standard hours, less approved
  leave**. Dividing by calendar days, or by days present, is not utilisation: a consultant on leave for
  a fortnight has not become 50% idle, because those hours were never available to bill. Where capacity
  is zero — a whole month of leave — utilisation is reported as *undefined*, not 0%.
- `app/Libraries/ExpressionEvaluator.php` — a recursive-descent parser over a closed grammar
  (arithmetic, comparison, boolean logic, and six whitelisted functions). Salary conditions and formulas
  are authored by HR through a web form, so `eval()` would hand whoever can edit a salary component the
  ability to run arbitrary PHP as the web user. Two of its refusals are the point of it:
  - **An unknown identifier throws.** `BASlC * 0.25` is a typo, not a zero. Resolving unknown names to
    0 — which naive implementations do — would post a salary of nought and look like a policy decision.
  - **Division by zero throws.** `gross_pay / payroll_days` in a period with no days is a bug in the
    caller, not an infinity to swallow.
- `app/Libraries/PayrollService.php` — a component's **type** decides where its money goes, and there
  are four, straight from Appendix B: `earning` and `deduction` move net pay, while
  `employer_contribution` and `provision` are company cost that net pay never looks at. Booking GPSSA -
  Employer (12.5%) as a deduction would take it out of the employee rather than out of UVEC. Also:
  - **Gratuity and GPSSA are mutually exclusive.** Nationals accrue a GPSSA pension and no gratuity;
    expatriates accrue gratuity and pay no GPSSA. The seeded conditions say so, rather than leaving it
    to whoever assigns the structure.
  - **Every fixed earning derives from `base`, never from another earning.** `HRA = BASIC * 0.25` reads
    naturally, but both are pro-rated by payment days, so an unpaid week would come off Housing twice.
    Percentages of `base` cannot compound, and they sum to `base` exactly (60 + 15 + 6 + 19).
  - **Overtime and Incentive are never pro-rated**, because overtime hours are what was actually worked.
  - **Earnings pro-rate; there is no Absence deduction on top.** `Absence / LWP` exists in the component
    library and is in no structure — applying both would charge the same unpaid day twice.
  - **The gratuity base is the *contractual* basic.** The slip is computed twice, once with
    `payment_days` forced to `payroll_days`, because an unpaid week does not shrink the daily wage an
    employee's end-of-service is settled at. UAE law: 21 days of basic per year for the first five
    years, 30 thereafter, nothing below one year, capped at two years' wage.
- `app/Libraries/LedgerService.php` — one rule holds the rest up: **a journal that does not balance is
  never written.** `post()` sums its own lines inside a transaction and refuses if debits and credits
  differ by a fil. It also refuses a negative amount, a line that is both a debit and a credit, a line
  worth nothing, and a posting to a group account (whose balance is the sum of its children, so the
  amount would be counted twice). Two more:
  - **Posting is idempotent.** `(source_doc_type, source_doc_id)` is unique, so a double-submitted
    "Post to ledger" cannot post the payroll twice.
  - **A reversed journal stays `posted`.** Its mirror image is posted beside it and the two net to
    nothing. Excluding the original from balances *and* posting a reversal subtracts the amount twice —
    every account ends up holding the negative of what it started with. That bug was written, caught by
    driving the app, and is what `reversed_at` exists to prevent.
- `app/Libraries/PayrollRunService.php` — a salary slip is **stored, not recomputed**. Phase 9's preview
  answers "what would this employee be paid"; a run answers "what were they paid", and those must not be
  the same query. `salary_slip_details` snapshots each component's name, amount and GL accounts, so
  repricing a component next month cannot restate a slip already paid. A component with no expense
  account makes the whole journal **refuse to post** rather than drop the line — a payroll journal
  missing one component still balances, which is exactly why dropping it must not be allowed.
- `app/Libraries/WpsExporter.php` — the UAE bank file. Nothing is generated for a run that does not
  validate: a SIF with a blank IBAN is not a partial file, it is a rejected one. Payroll still posts to
  the ledger; only the transfer file is held back.
- `app/Libraries/ExpenseService.php` — an advance is an **asset** while it is unspent: the company
  swapped cash for a receivable, and nothing is expensed until a claim settles it. Approving an advance
  does not pay it, and only *paid* money may be adjusted against a claim — offsetting against an unpaid
  advance would credit an asset the company never created. One invariant carries the module:
  **`sanctioned = advance adjusted + reimbursable`, always.** Three rules keep it true:
  - An allocation is capped at the tighter of the advance's unspent balance and the claim's unsettled
    sanctioned total. Adjusting a 5,000 advance against a 3,000 claim would credit 5,000 of asset
    against 3,000 of expense, and the journal could never balance.
  - An approver may reduce a line, never raise it above what was claimed — and **not below what an
    advance has already settled**, which is the same arithmetic seen from the other end. Deleting a line
    is refused for the same reason.
  - Money the employee still owes is **not** the claim's business. It stays on the advance, as the asset
    it still is, until they hand the cash back. There is no signed column that could quietly pay a refund
    out as a reimbursement.

  Expense lines carry a `project_id`, so non-labour cost lands on a job beside the labour cost approved
  timesheets already put there. Both are derived by summing lines; neither is accumulated onto the
  project. Booking a site trip to `PRJ-2026-001` takes its margin from 4,452.50 down to 152.50, which is
  the point.
- `app/Libraries/AppraisalService.php` — the scoring model (Task 12.6) turns on one rule:
  **a voice that stayed silent has its weight redistributed, never counted as zero.** A cycle weights
  self 30, manager 50, peers 20. Score an employee nobody left feedback for as
  `0.3·self + 0.5·manager + 0.2·0` and you mark them down a fifth for something they did not do — and
  the people most likely to lack peer feedback are the ones working alone on a remote site. Ramesh's
  seeded appraisal scores **3.95** redistributed; zero-filled it would read 3.16, which is the
  difference between "exceeds expectations" and a conversation about performance. Three more:
  - **A template's KRA weights must sum to 100** before a cycle may use it. A template summing to 90
    does not fail loudly; it scores everybody a tenth low, and a salary review is built on the result.
  - **An unrated KRA makes the whole voice null, not low.** A half-finished self-appraisal is unfinished,
    and averaging only the answered rows would flatter whoever skipped the ones they'd have done badly on.
  - **Weights and KRA titles are snapshotted onto the appraisal.** Reweighting a template next year must
    not restate one already signed off. A completed appraisal refuses to be changed at all.

  The employee does not see their manager's ratings until sign-off, and a peer who opens an appraisal to
  leave feedback sees the form and nothing else. Goal progress is derived, never stored — and a parent
  goal is the **mean of its children**, so its children must be commensurable: a revenue target in AED
  above a set of percentage goals rolls up to a number that means nothing.
- `app/Libraries/SkillService.php` — **a gap is measured against the role, not against the person.**
  Somebody at level 2 has a gap only if their *designation* asks for 3, so the requirement lives on
  `designation_skills` and `employee_skills` records only what somebody can actually do. A skill nobody's
  role requires is a strength, never something to train away — Ramesh holds PV Plant Design at
  Practitioner and it is correctly absent from his gap report. Two more:
  - **An assessment has a date, and dates go stale.** Past `ASSESSMENT_VALID_MONTHS` (24) a level is
    reported as expired rather than silently trusted. A skill last checked three years ago is not
    evidence about today, and a gap report that treats it as such sends the wrong person on a course.
  - **A program only closes a gap if it teaches the skill to at least the level the role requires.**
    Sending somebody on an awareness course to close a practitioner-level gap is worse than sending
    nobody: the gap looks closed.
- `app/Libraries/TrainingService.php` — **attendance is not competence, and enrolment is not
  attendance.** Only a *passed* result raises the skill map, and only to `max(current, delivered)`. The
  seeded data proves both halves: Ramesh's IEC course delivers ETAP at level 3 and he already held it at
  4, so it neither demoted him nor restamped his record as its own evidence; Sarra failed the HSE course
  and nothing of hers moved. Capacity is a room, not a suggestion; a result cannot be recorded for
  somebody never marked attended; and only somebody who attended may say whether it was any good.
- `app/Libraries/GeofenceService.php` — three rules, all of which the browser also applies so somebody
  walking towards the gate sees the button come alive, and all of which the **server** applies again
  because the browser cannot be trusted:
  - **Distance is haversine, never planar.** At Dubai's latitude a degree of longitude is about 0.9 of
    a degree of latitude. Treating them as equal makes an east–west fence 10.6% too generous — fifteen
    metres of car park on a 150 m radius. The probe confirms it.
  - **An imprecise fix proves nothing.** A device reporting a 500 m accuracy circle is not "inside" a
    120 m fence, whatever its centre coordinate says: the true position could be anywhere in that
    circle. Such a punch is refused, and says why.
  - **The fallback is not a bypass.** A refused punch sends the employee to the attendance-request
    screen, where a manager approves it. That approval, not the fence, is the control.

  `public/sw.js` caches the static shell and **nothing authenticated** — a payroll screen in a phone's
  cache outlives the session that fetched it. It also never queues a punch offline, because the *time*
  of a punch would then come from the device clock, which the employee controls. A check-in that cannot
  reach the server is not a check-in; it is an attendance request, and `public/offline.html` says so.
- `app/Controllers/Portal.php` — the ESS portal at `/me` is a **view over the modules that already
  exist**, never a second copy. Leave, timesheets, expenses and check-in run through the same services,
  the same approval engine and the same row scoping they do for HR; a portal that reimplemented any of
  that would drift from it within a month. The one thing Phase 14 genuinely adds is the pay slip:
  - **`payslip.view` is its own permission at `own` scope.** Reusing `payroll.view` would have opened
    the payroll run and everybody else's pay along with somebody's own slip.
  - Every method **re-checks the employee id on the row**, not just the permission. A slip id is
    guessable and a payroll leak is not recoverable.
  - Slips are shown here rather than emailed. This is the answer B10's `payroll:email-slips` pointed at
    when it refused to send a salary in plain text.

  Task 14.4's end-to-end test is what caught the leak it was for: `skills/gaps` ignored the row scope
  entirely, so an employee could read their colleagues' competency gaps. Screen-level thinking is exactly
  how Task 14.1 gets broken — the fix pushed the scope into `SkillService::trainingNeeds()`.
- `app/Libraries/ReportService.php` — every figure is **read back from what was recorded, never
  recomputed**. Overtime cost is the sum of the overtime lines on submitted pay slips, not
  `hours × rate × multiplier` derived again from attendance: the second calculation would be perfectly
  defensible and would eventually disagree with the first, and a report that disagrees with the pay slip
  is worse than no report. Three more:
  - **Attrition divides by average headcount, not closing headcount.** Closing flatters a shrinking
    company and punishes a growing one, because the leavers are missing from the very denominator meant
    to count them. One leaver out of five, one of whom left mid-period, is 1 ÷ 4.5 = 22.2%, not 25%.
  - **Only encashable leave is a liability**, capped at what the policy allows to be cashed. A
    sick-leave balance costs nothing when somebody resigns; valuing it would inflate the provision by an
    entitlement nobody can ever claim.
  - **An export is a renderer, not a second query.** `?export=csv` runs the same service method the
    screen ran. Two queries drift, and the one nobody looks at drifts first — the salary-register CSV
    initially dropped employer contributions in among the deductions, so its columns no longer summed to
    gross.

  A report is an aggregate over rows that are themselves scoped, and an aggregate leaks just as readily:
  `report.view` at `department` narrows every figure, and the salary register additionally demands
  `payroll.view`, because a salary register *is* everybody's pay.
- `app/Helpers/nav_helper.php` — the module tree, single source of truth for the sidebar and the
  header search palette. Unbuilt modules carry a `soon` label naming the block that delivers them.
- `_design/prototype.php` — the original static walkthrough prototype, kept as the design reference
  (Plus Jakarta Sans, UVEC turquoise `#4ADBD5`, Lucide icons, Chart.js).

## Gotchas already paid for

- `load`, `condition` and `lines` are **reserved words in MariaDB** — never alias a column to one.
  That is why a salary component's condition column is `apply_condition`, and why `COUNT(*) AS lines`
  is `AS line_count` (MariaDB reads it as `LOAD DATA … LINES TERMINATED BY`).
- `AuditLogger` runs from spark commands and the seeder as well as from a browser, and a `CLIRequest`
  has no `getUserAgent()`. Anything audited from the CLI — posting a journal, paying an advance —
  crashes if that is not guarded.
- `vendor/autoload.php` is not in the repository and CodeIgniter boots without it, so a missing
  autoloader only shows up when PHPUnit refuses to start. Run `composer dump-autoload`.
- Apache does not know `.webmanifest`. Served as `text/plain` it is silently ignored and the app simply
  stops being installable — `public/.htaccess` sets `application/manifest+json`, and tells the browser
  never to cache `sw.js`.
- Never set `session.savePath` in `.env`: the value is read as a literal string, so `null` becomes a
  directory named `null/`. Leave it unset.
- CI 4.7 requires an explicit validation rule for any field used as a `{placeholder}`
  (`'id' => 'permit_empty|is_natural'` alongside every `is_unique[...,id,{id}]`).
- Date offsets must use `sprintf('%+d days', $n)`. A naive `'+' . '-7'` builds `'+-7 days'`, which
  `strtotime` reads as **+7**.
