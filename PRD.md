# StandUp — Product Requirements Document

## 1. Overview

**StandUp** is a mobile-first employee experience app — "your company in your pocket." It gives employees a single, focused mobile surface for the things they touch daily (tasks, time, leave, pantry orders, company happenings) without exposing the complexity of a full ERP.

StandUp is a Flutter client on top of a Frappe/ERPNext (HRMS) backend. ERPNext remains the system of record for HR, projects, and timesheets; StandUp is the consumer-grade front door to it.

## 2. Problem Statement

ERPNext/Frappe is powerful but is built as a desktop-first, admin-dense ERP. Day-to-day employee interactions — checking a task, logging an hour, applying for leave, ordering a snack, seeing who's on leave or celebrating a birthday — require navigating a heavy back-office UI that wasn't designed for quick, mobile, in-the-moment use. Employees need a lightweight, opinionated mobile app that surfaces only what's relevant to them and writes back to ERPNext transparently.

## 3. Goals

- Give every employee a single daily-briefing home screen.
- Make task and time tracking fast enough to do from a phone between meetings.
- Make leave balance/status and applications self-service.
- Turn the office pantry into a self-service, real-time request queue.
- Surface lightweight social/recognition mechanics (energy points, achievements, leaderboard, employee of the month) to drive engagement.
- Keep ERPNext as the single source of truth — no data forks; StandUp reads/writes via REST APIs.

### Non-Goals

- Replacing ERPNext/HRMS as the system of record or admin console.
- Full project management (Gantt charts, resourcing, budgets) — StandUp exposes only the employee's assigned tasks.
- Payroll, expense management, or recruitment workflows.
- Desktop/web client (mobile-first only, for now).

## 4. Target Users & Roles

| Role | What they get |
|---|---|
| **Employee** | Home feed, tasks, time logs, leave balance/applications, pantry orders, leaderboard |
| **Leave Approver** | Everything an Employee gets, plus review/approve/reject team leave requests |
| **HR Manager** | Full access to leave, employee data, and announcements |
| **Pantry Staff** | Dedicated queue to accept, reject, and complete pantry requests |

Roles are additive and map to existing ERPNext/HRMS role assignments — StandUp does not introduce its own auth/role system beyond token-based login.

## 5. Features & Requirements

### 5.1 Home
A personalized daily briefing:
- Energy points balance and open task count
- Achievements carousel (recognition moments)
- Weekly recurring meetings
- Upcoming company events (outings, celebrations, all-hands)
- Birthdays this month
- Work anniversaries
- Next public holiday countdown

### 5.2 Tasks
- View tasks grouped by project, organized as Overdue / Today / Upcoming / Completed
- Search and filter by Today, High/Urgent priority, In Progress, Completed
- Create a task with priority, due date, and optional related document
- Start, pause, resume, complete a task from list or detail view
- Backed by ERPNext Projects/Tasks

### 5.3 Time Logging
- Live timer per task: start, pause, resume, stop
- Select activity type (Communication, Execution, Planning, etc.)
- Manual entry: date, start/end time, optional notes; hours auto-computed
- All entries sync to the employee's ERPNext Timesheet

### 5.4 Leave Management
- View remaining balance by leave type (Casual, Sick, Privilege)
- Apply for leave from the app
- Track application status (Approved / Pending / Rejected)
- Leave Approvers/HR can review and act on requests

### 5.5 Pantry
- Browse snack/drinks catalog
- Place a request with delivery location (desk, conference room, cabin)
- Pantry Staff accept, reject, or complete requests in real time

### 5.6 Leaderboard
- Monthly ranking by energy points
- Employee of the Month with citation/reason

### 5.7 Holidays
- Full-year company holiday calendar, chronologically ordered

## 6. System Architecture

| Layer | Technology |
|---|---|
| Backend | Frappe v16 + ERPNext HRMS |
| Mobile | Flutter 3.22+ (iOS & Android) |
| Auth | Token-based (api_key + api_secret) via `flutter_secure_storage` |
| State management | Riverpod |
| Custom backend surface | Custom Doctypes (Pantry, Weekly Meetings, Upcoming Events) + REST endpoints in `standup/api.py` |

StandUp extends Frappe with custom doctypes where ERPNext/HRMS has no native concept (e.g., Pantry requests, Weekly Meetings, Upcoming Events), and reuses native doctypes elsewhere (Tasks/Projects, Timesheet, Leave Application).

## 7. Success Metrics (proposed)

- % of employees logging in weekly (adoption)
- % of time entries logged via StandUp vs. desktop ERPNext
- % of leave applications submitted via StandUp
- Median time from task assignment to first status update
- Pantry request fulfillment time
- Weekly active users on the leaderboard/achievements features (engagement proxy)

*(No analytics/telemetry pipeline exists yet in the codebase — this section defines targets for future instrumentation.)*

## 8. Out of Scope / Future Considerations

- Push notifications for task assignments, leave approvals, pantry order status
- Offline mode for time tracking
- Manager-facing team dashboards beyond leave approval
- Web/desktop companion client
- Announcements/company-wide broadcast feature (mentioned as HR Manager access but not yet a built feature)

## 9. Delivery Status

Based on current repository history, the following are implemented end-to-end (UI + API integration):
- Login (token-based auth)
- Home screen sections (achievements, leaderboard-linked energy points, meetings, events, holidays)
- Tasks (browse, create, status transitions, project linkage)
- Time tracking (live timer + manual logging, synced to Timesheet)
- Leave management (balance, apply, status tracking)
- Pantry (catalog, request, staff fulfillment queue)
- Holidays calendar
- Leaderboard

CI enforces backend (`frappe-tests.yml`: bench install → run-tests → ruff lint) and mobile (`flutter-tests.yml`: flutter test → android build) checks on relevant path changes.
