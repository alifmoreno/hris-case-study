# HRIS for an Indonesian Islamic Rural Bank: Case Study

> Employee self-service and HR back office for a regulated bank with about 80 employees.
> Built from a written product spec to production in about seven weeks (Oct to Dec 2026).
> The source code is private because it belongs to the client. This page describes the problem, the design and the results.

**Stack:** Python, Django 6, PostgreSQL, server-rendered HTML with plain JavaScript, Progressive Web App, Web Push, Waitress behind Caddy on Windows Server.

![Home screen with today's check-in, leave balance, discipline score and the to-do list](screenshots/beranda.png)

---

## The problem

The bank ran attendance, leave, overtime and expense claims on paper forms, WhatsApp messages and Excel. Payroll staff retyped overtime hours every month. Supervisors approved requests by signing paper, and HR could not see what was waiting or who was late. Audit findings asked for a traceable approval trail and for separation of duties on anything involving money.

Constraints:

- **Reachable only through the office VPN.** No public cloud and no CDN.
- **Employees' own phones.** iPhone and Android, with no app store distribution.
- **Strict privacy rules.** Supervisors may see hours but never salaries, health-related leave stays hidden from colleagues, and bank account numbers must not be stored.
- **Rules still being decided.** Several rules depended on the labour agreement and regulations that were still under discussion, so many values had to change without a code release.

## What I built

One app with menus that change by role (employee, coordinator, manager, director, HR staff, HR coordinator, operations manager, logistics). It has seven modules:

| Module | Highlights |
|---|---|
| **Attendance** | Check-in with server time, GPS accuracy and a live-camera selfie. A geofence counts check-ins outside the person's own office as off-site and asks for a reason. Suspicious check-ins (implied travel speed, a second account on the same spot, a new device) are flagged, never blocked. Correction window and fingerprint-machine import for comparison. |
| **Security guard shifts** | Monthly shift calendar with a saved team rotation and a "brush" mode for quick painting on a phone. The squad leader proposes, the operations manager approves. Shift swaps between guards, 24-hour back-to-back duty and automatic overtime records from the schedule and check-out time. |
| **Leave** | Leave types are data (paid or unpaid, attachment rules, once per career, women only, notification only). The balance is computed, never stored. Working days follow the holiday calendar, and for guards the shift calendar. Team calendar that hides sensitive leave types. |
| **Overtime** | Manager assignment, staff consent, actual hours, manager approval, HR verification. Duration is rounded down to 30-minute steps. Payroll period runs from the 16th to the 15th. Versioned Excel export that matches the payroll team's sheet column for column. |
| **Expense claims** | Employee, logistics check, manager decision, payment, employee confirmation. Duplicate receipts are detected across all employees by file hash and by normalised receipt number, date, vendor and amount. |
| **Payroll** | Monthly run that reproduces the bank's existing payslip to the rupiah. Income tax under the 2024 monthly-rate scheme with gross-up and the December annual reconciliation, social security and pension contributions, religious alms, holiday bonus. Maker-checker approval up to the board, a core-banking journal file and payslips published in the app. |
| **HR decrees** | Transfers, promotions and salary changes for one or many employees, filled into the bank's existing Word template. Directors' signature images, a QR verification code on every copy, a public check page and server-side PDF conversion. |

Shared foundations:

- **Configurable approval engine.** Each request type has its own chain of steps. The engine walks the reporting line, skips levels that don't exist, allows stand-in approvers for a date range and handles resubmission rounds. A chain that has already been used is never edited. Changes take effect as a new version from a future date.
- **Effective-dated settings instead of constants.** More than 100 business values (hours, rates, radii, deadlines, tax tables) live in the database with an effective date. Each change follows propose, check, approve, with a third step when money is involved. HR switches undecided rules from a screen, with no code release.
- **Append-only audit trail.** Updates and deletes are refused even through bulk queries. A plain-language history page and Excel export sit on top of it.
- **To-do list across modules.** Every module adds the items waiting for the user to one home-page list. A bell refreshes every minute, and Web Push notifications show only kinds and counts ("12 attendance permits and 2 leave requests are waiting for your approval"), never names, because they appear on the lock screen.
- **Excel import framework.** Template, upload, check (inside a rolled-back transaction), save through the same service functions as manual entry, then approval by the HR coordinator on the same page.

## Engineering decisions

- **Rules live in a service layer, not in models or admin.** Views, imports, admin actions and scheduled jobs all call the same functions. These functions check the role server-side, enforce that one person never holds two steps of the same approval, and write the audit trail.
- **Server time only.** Every important timestamp comes from the server. Tests freeze the clock, and services set timestamps explicitly so frozen-time tests stay honest.
- **Privacy by design.** Supervisors never see rupiah, even through exports. Health reasons are not stored. Selfies and coordinates expire under a retention setting, and private files are served only through a view that checks access.
- **PWA without caching personal data.** The service worker caches only static files and icons. Pages always come from the server, and an offline page tells the user to turn on the VPN. Versioned assets trigger a "new version available" prompt, and the app never reloads while a form is half-filled.
- **Performance at office scale.** A per-request read cache bulk-loads reporting lines, settings and running approvals. Query-count tests make sure busy pages don't slow down as the number of employees grows.
- **Deployable by a small IT team.** Environment-based settings, custom deployment checks, a one-command release script, daily database backups with row-count manifests for restore drills, and a login-free health check.
- **White-label.** Bank name, logo, colours and app icons come from one settings screen and pass contrast checks.

## Results

- In production since December 2026 after a pilot with real users. Full rollout is planned for January 2027.
- **136 commits, about 26,000 lines of application Python, 8,000 lines of tests (540 automated tests)** and 8,000 lines of templates.
- The payroll calculation reproduces the bank's October 2026 payslip exactly. A test guards it.
- The overtime export matches the payroll team's existing spreadsheet, so overtime hours no longer need retyping.
- An employee guide in Indonesian (41 pages, in the bank's document template) is generated from source, so it is rebuilt whenever a feature changes.

## My role

<!-- Edit this section to describe your role accurately. -->
Sole developer, working with the HR department (SDI), the operations manager and IT. I covered requirements workshops, the product spec, data model and architecture, implementation, automated tests, deployment packaging, the user guide and pilot support. I used AI pair-programming tools during development.

## Screenshots

All screenshots use sample data with a neutral brand ("Sample Bank"). Names and figures are fictional. The interface is in Indonesian, the language the users work in.

| On the phone | |
|---|---|
| <img src="screenshots/presensi.png" width="300" alt="Check-in screen"> | <img src="screenshots/persetujuan.png" width="300" alt="Approvals in the bell"> |
| Check-in with server time, GPS and selfie, with the last 35 days below | The bell lists decisions waiting for this person first |

**Guard shift calendar.** The saved team rotation fills empty days (dashed) across months, and brush mode paints cells by tapping.

![Shift calendar](screenshots/jadwal-shift.png)

**Attendance dashboard for managers and HR.** Today's counts open name lists, with a composition bar and a 7-day attendance chart. Hours only, never rupiah.

![Dashboard](screenshots/dashboard.png)

---

*The client's name and source code are withheld because they belong to the client. A walkthrough is available on request.*
