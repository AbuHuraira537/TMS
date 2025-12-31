# SPEC-001-Training Management System (TMS)

## Background

The company needs an internal Training Management System (TMS) to standardize how employee learning is planned, delivered, and measured. Today, training data is scattered across spreadsheets and emails, making it hard to:

- Ensure compliance with mandatory trainings (e.g., safety, data protection) by department and job title.
- Track class schedules, attendance, assessment outcomes, and certification/validity periods.
- Automate enrollment for new hires and employees who change roles.
- Produce consistent reports for managers, HR, and auditors.

This TMS will be built on ASP.NET Core and MS SQL Server and will implement core training policy concepts:

- **Mandatory & elective courses**: Courses can be required by department, job title, or individually.
- **Validity periods & refresher cycles**: Courses can expire (e.g., 12/24 months) and trigger re‑assignment before expiry.
- **Prerequisites & equivalency**: Courses may require prior completions or allow equivalent courses.
- **Attendance rules**: Define what counts as present/late/absent; minimum attendance to pass if applicable.
- **Assessment policy**: Online tests with pass marks, attempts, and retake windows; question banks and randomization.
- **Approvals & exceptions**: Optional manager/HR approval for enrollments or policy exceptions with audit trail.
- **Notifications & SLA**: Email/in-app reminders for upcoming classes, expiring certifications, failed assessments.
- **Audit & reporting**: Immutable logs for who assigned, completed, scored; exportable, filterable reports.

The MVP will focus on the modules listed in the request (courses, classes/scheduling, enrollment, attendance, assessments, and basic reporting) while laying the data model and services to support policy-driven assignments and compliance tracking.

## Requirements

**Must Have (MVP)**
- ASP.NET Core 8 (LTS) web app; MS SQL Server 2019+.
- Authentication via corporate AD (OpenID Connect/OAuth2); role-based authorization (Admin, Instructor, Manager, Employee, HR Auditor).
- Course management: create/update/archive, categorize (mandatory/elective), prerequisites, validity period (months), credit hours, delivery mode (Classroom/Virtual/Self-paced), owner.
- Class/session scheduling: start/end, time zone, capacity, location/virtual link, instructor, waitlist, cancellations.
- Employee data sync (nightly) from HRIS: employees, departments, job titles; change-tracking with soft-deletes.
- Enrollment: by department, job title, or individual; manual add/drop; manager approval (configurable per course); capacity & waitlist rules.
- Attendance per class: present/late/absent statuses; bulk upload (CSV) + inline edit; minimum attendance rule per course.
- Assessments: question banks (MCQ single/multiple choice, true/false), randomized items & order, timed attempt, pass mark %, attempt limits, retake cooling period; secure proctoring basic (no copy/paste + full-screen prompt).
- Reporting: course catalog, upcoming classes, enrollment lists, attendance registers, assessment results; exports (CSV/XLSX), filters, column selection.
- Notifications: email/in-app for enrollment confirmations, class reminders, reschedules/cancellations, expiring certifications (N days before), failed assessments.
- Audit logs: CRUD on courses/classes/enrollments/attendance/assessments; who/when; immutable event store.
- Accessibility (WCAG 2.1 AA) and localization-ready (en-US baseline).

**Should Have**
- Dashboard widgets: compliance % by department/title, upcoming expiries, pass/fail trends.
- Self-enrollment for elective courses with manager approval toggle.
- Equivalency mapping between courses.
- Instructor tools: roster download, QR code attendance capture, quick marks.
- Basic API endpoints for integration (read-only for reports at MVP).

**Could Have**
- Learning paths (sequences of courses) with progress tracking.
- Digital certificates/badges with expiry date & verification URL.
- Calendar integrations (Outlook iCal feed) for classes.
- Attendance via kiosk/QR with geofence.

**Won’t Have (MVP)**
- Full-blown proctoring (camera/AI).
- External content SCORM/xAPI playback.
- Auto re-assignment job (only reminders in MVP).

**Non-Functional**
- Security: OWASP ASVS L2 baseline; least privilege DB and app roles.
- Performance: P95 page load < 1.5s for 1k concurrent users; assessment submit < 500ms server time.
- Availability: 99.5% business-hours; backups (full nightly, log every 15 min) + point-in-time restore.
- Observability: structured logs, APM traces, centralized error reporting; audit exports.
- Data retention: assessment attempts 5 years; attendance 7 years; GDPR/PII deletion workflow.

## Method

### High-level Architecture

- **Frontend**: ASP.NET Core 10 MVC + Razor Pages (server-rendered) for reliability and internal network performance; minimal APIs for AJAX.
- **Backend**: ASP.NET Core 10 Web app with Clean Architecture layers:
  - **Presentation** (MVC/Razor + minimal APIs)
  - **Application** (CQRS + MediatR, validation with FluentValidation)
  - **Domain** (entities, domain events)
  - **Infrastructure** (EF Core 10 for SQL Server 2025, Quartz.NET scheduler, email via SMTP/Graph)
- **Identity**: OpenID Connect (Entra ID) + role-based authorization.
- **Database**: SQL Server 2025 (compatibility level 170), temporal tables for audit-critical entities, read replicas optional.
- **Scheduling**: Quartz.NET for reminders (class reminders, expiry reminders), nightly HR sync.
- **Observability**: Serilog (structured logs to SQL/ELK), OpenTelemetry traces, health checks endpoint.

```plantuml
@startuml
skinparam componentStyle rectangle
package "TMS" {
  [Web UI (ASP.NET Core MVC)] --> [Application Layer]
  [Application Layer] --> [Domain]
  [Application Layer] --> [Infrastructure]
  [Infrastructure] --> [SQL Server 2025]
  [Infrastructure] --> [Quartz Scheduler]
  [Infrastructure] --> [Email (SMTP/Graph)]
  [Web UI (ASP.NET Core MVC)] --> [Entra ID (OIDC)]
}
@enduml
```

### Core Entities & Schemas (MVP)

> **Notation**: PK=Primary Key, FK=Foreign Key, UQ=Unique, NN=Not Null; `Id` columns are GUID (sequential) unless stated.

**Organization & People**
- **Department**(Id, Code UQ, Name NN, IsActive)
- **JobTitle**(Id, Code UQ, Name NN, IsActive)
- **Employee**(Id, EmployeeNo UQ, FirstName, LastName, Email UQ, DepartmentId FK, JobTitleId FK, HireDate, IsActive, ManagerEmployeeId FK nullable, ExternalObjectId UQ [Entra ID])
- **HrSyncLog**(Id, Source, StartedAt, FinishedAt, Inserted, Updated, Deactivated, Status, Message)

**Training Catalog**
- **Course**(Id, Code UQ, Title NN, Description, Category [Mandatory/Elective], DeliveryMode [Classroom/Virtual/Self], DurationHours, ValidityMonths nullable, MinAttendancePct default 0, PassMarkPct nullable, MaxAttempts nullable, RetakeCooldownDays nullable, OwnerEmployeeId FK, IsArchived bit, CreatedAt)
- **CoursePrerequisite**(Id, CourseId FK, PrerequisiteCourseId FK, UQ(CourseId,PrerequisiteCourseId))
- **CourseEquivalency**(Id, CourseId FK, EquivalentCourseId FK, UQ(CourseId,EquivalentCourseId))

**Policy Assignment**
- **CourseAssignmentRule**(Id, CourseId FK, ScopeType [Department/JobTitle/Employee], ScopeId FK, IsRequired bit, EffectiveFrom, EffectiveTo nullable, CreatedBy, CreatedAt)

**Classes & Enrollment**
- **Class**(Id, CourseId FK, Code UQ, StartUtc, EndUtc, TimeZoneId, Location, VirtualLink, Capacity, InstructorEmployeeId FK, Status [Scheduled/Completed/Cancelled])
- **Enrollment**(Id, ClassId FK, EmployeeId FK, Status [Enrolled/Waitlisted/Dropped/Completed], EnrolledAt, ApprovedByEmployeeId FK nullable, ApprovalRequired bit, UQ(ClassId,EmployeeId))
- **Attendance**(Id, ClassId FK, EmployeeId FK, Status [Present/Late/Absent], MarkedAt, MarkedByEmployeeId FK, Note, UQ(ClassId,EmployeeId))

**Assessments**
- **Assessment**(Id, CourseId FK, Title, IsActive, TimeLimitMin nullable, PassMarkPct, MaxAttempts, RetakeCooldownDays)
- **Question**(Id, AssessmentId FK, Text, Type [Single/Multiple/TrueFalse], Points default 1, IsActive)
- **Choice**(Id, QuestionId FK, Text, IsCorrect bit)
- **Attempt**(Id, AssessmentId FK, EmployeeId FK, StartedAt, CompletedAt nullable, ScorePct, Passed bit, AttemptNo, Status [InProgress/Submitted/Expired])
- **AttemptAnswer**(Id, AttemptId FK, QuestionId FK, SelectedChoiceIds json, IsCorrect bit, EarnedPoints)

**Completion & Validity**
- **Completion**(Id, CourseId FK, EmployeeId FK, CompletedAt, Via [Class/Assessment/Equivalency], ExpiresAt nullable, SourceClassId FK nullable, AssessmentAttemptId FK nullable, UQ(CourseId,EmployeeId,CompletedAt))

**Audit & Notifications**
- **AuditEvent**(Id, EntityName, EntityId, Action, PerformedBy, PerformedAt, Payload json)
- **Notification**(Id, EmployeeId FK, Type, Subject, Body, CreatedAt, SentAt nullable, CorrelationId)

Indexes: Add composite indexes on foreign keys and common filters (e.g., `IX_Completion_EmployeeId_ExpiresAt`, `IX_Enrollment_ClassId_Status`). Use **system-versioned temporal tables** for Course, Class, Enrollment, Attendance, Attempt for point-in-time audit.

### Key Workflows

**1) Assignment Resolution (Policy Rules → Required Courses)**
- For an employee E, build required set R by union of CourseAssignmentRule where Scope matches (Department, JobTitle, Employee) and IsRequired=true and within Effective dates.
- Remove items already satisfied by **Completion** not expired (ExpiresAt IS NULL or ExpiresAt > NOW). Consider **Equivalency**.
- Output pending list P = R − Completed.

```plantuml
@startuml
start
:Load employee (dept, title);
:Select rules for dept/title/employee within dates;
:Resolve equivalent courses;
:Select completions (valid/non-expired);
if (Completed?) then (yes)
  :Exclude from required list;
else (no)
  :Add to pending list;
endif
:Return pending required courses;
stop
@enduml
```

**2) Enrollment & Waitlist**
- When an employee requests enrollment:
  - Validate prerequisites + capacity.
  - If capacity full, set Status=Waitlisted; else Enrolled.
  - If course requires approval, set `ApprovalRequired=true` and `Status=Enrolled` only after manager approval.

```plantuml
@startuml
actor Employee
participant UI
participant API
participant DB
Employee -> UI: Enroll in Class
UI -> API: POST /classes/{id}/enroll
API -> DB: Check capacity, prereqs
alt Capacity available & prereqs ok
  API -> DB: Create Enrollment (Enrolled)
else Capacity full
  API -> DB: Create Enrollment (Waitlisted)
end
API -> Employee: Confirmation/Waitlist notice
@enduml
```

**3) Attendance**
- Instructor opens roster; marks Present/Late/Absent (bulk upload CSV or QR scan optional).
- Rule: if Present or Late and attendance >= `MinAttendancePct`, eligible for completion (if class-based).

**4) Assessment**
- On start, generate randomized question order & choices.
- Enforce time limit; auto-submit on timeout.
- Score = sum(EarnedPoints)/sum(Points); pass if ≥ PassMarkPct.
- On pass, write **Completion** with ExpiresAt = CompletedAt + `ValidityMonths` (if set).

### Algorithms (pseudo)

**Assignment Resolution**
```csharp
IEnumerable<Guid> GetRequiredCourseIds(Employee e, DateTime now) {
  var rules = _db.CourseAssignmentRules.Where(r => r.EffectiveFrom <= now && (r.EffectiveTo == null || r.EffectiveTo > now))
    .Where(r => (r.ScopeType==Dept && r.ScopeId==e.DepartmentId)
             || (r.ScopeType==Job && r.ScopeId==e.JobTitleId)
             || (r.ScopeType==Emp && r.ScopeId==e.Id));
  var required = ResolveEquivalencies(rules.Select(r=>r.CourseId));
  var validCompletions = _db.Completions.Where(c=>c.EmployeeId==e.Id && (c.ExpiresAt==null || c.ExpiresAt>now)).Select(c=>c.CourseId);
  return required.Except(validCompletions);
}
```

**Expiry Reminder Job (Quartz)**
```csharp
public class ExpiryReminderJob : IJob {
  public async Task Execute(IJobExecutionContext ctx) {
    var threshold = DateTime.UtcNow.AddDays(30);
    var expiring = await _db.Completions
      .Where(c => c.ExpiresAt != null && c.ExpiresAt <= threshold)
      .Select(c => new { c.EmployeeId, c.CourseId, c.ExpiresAt })
      .ToListAsync();
    foreach (var g in expiring.GroupBy(x=>x.EmployeeId)) {
      await _notifier.SendExpiryDigest(g.Key, g.ToList());
    }
  }
}
```

### API Surface (MVP examples)
- `GET /api/courses` | `POST /api/courses` | `PUT /api/courses/{id}` | `DELETE /api/courses/{id}` (archive)
- `POST /api/classes` | `GET /api/classes?courseId=&from=&to=`
- `POST /api/classes/{id}/enroll` | `POST /api/classes/{id}/attendance` (bulk)
- `POST /api/assessments/{id}/start` | `POST /api/attempts/{id}/answer` | `POST /api/attempts/{id}/submit`
- `GET /api/reports/compliance?departmentId=&titleId=`

### UI Sketch (Server-rendered)
- **Catalog**: searchable list, tags (Mandatory/Elective), filters.
- **Class calendar**: month/week views, capacity chips, enroll button.
- **My Learning**: required courses (pending), enrollments, expiries; assessment launch.
- **Instructor**: class roster, attendance grid, bulk upload.
- **Admin**: course CRUD, rules (dept/title/employee), reports.

### Policy Defaults (MVP)
- Attendance pass threshold uses `Course.MinAttendancePct`.
- Assessment pass threshold uses `Course.PassMarkPct` OR Assessment-level override.
- Attempts limited by `MaxAttempts`; retake blocked until `RetakeCooldownDays` elapsed.
- Validity computed from completion date by `Course.ValidityMonths` (nullable → no expiry).

## Implementation

### Target Stack (On‑Prem)
- **OS/Hosting**: Windows Server 2022 (IIS 10) for ASP.NET Core hosting bundle.
- **Runtime**: .NET 10 (x64) self-contained publish.
- **DB**: SQL Server 2022/2025 Enterprise or Standard (with Agent, DB Mail disabled; use SMTP relay from app).
- **Auth**: Entra ID (OIDC) or AD FS OIDC (fallback). Reverse proxy via ARR optional.
- **Email**: SMTP relay (authenticated) over TLS to corporate relay.

### Solution Structure
```
Tms.sln
  src/
    Tms.Web (MVC/Razor, Minimal APIs)
    Tms.Application (CQRS/MediatR, validators)
    Tms.Domain (entities, events)
    Tms.Infrastructure (EF Core, Quartz, SMTP, AD/Graph client)
  tests/
    Tms.UnitTests, Tms.IntegrationTests, Tms.UITests (Playwright)
  deploy/
    iac/ (DB scripts, IIS app pool/site json, PowerShell)
    configs/ (appsettings.*.json)
```

### Key NuGet Packages
- `Microsoft.EntityFrameworkCore.SqlServer` (EF Core 10)
- `MediatR`, `FluentValidation`, `Quartz`, `Serilog*`, `OpenTelemetry.*`, `MailKit` (SMTP)
- `AspNetCore.Authentication.OpenIdConnect`, `Microsoft.Identity.Web`
- `ClosedXML` for XLSX exports; `CsvHelper` for CSV.

### Configuration
`appsettings.Production.json`
```json
{
  "ConnectionStrings": { "Sql": "Server=SQL01;Database=TMS;Trusted_Connection=True;Encrypt=True;TrustServerCertificate=True" },
  "Smtp": { "Host": "smtp.corp.local", "Port": 587, "User": "tms_noreply", "UseTls": true },
  "Oidc": { "Authority": "https://login.microsoftonline.com/<tenant>", "ClientId": "...", "CallbackPath": "/signin-oidc" },
  "Quartz": { "Schedules": { "HrSync": "0 0 2 * * ?", "ExpiryReminders": "0 0 6 * * ?", "ClassReminders": "0 0 7 * * ?" } }
}
```

### Database Provisioning
1) Create DB `TMS` (compat level 160/170), enable Query Store; set READ_COMMITTED_SNAPSHOT ON.
2) Create schemas: `catalog`, `policy`, `class`, `assess`, `people`, `ops`.
3) Apply DDL via EF Core Migrations; enable **system-versioned temporal** for `catalog.Course`, `class.Class`, `class.Enrollment`, `class.Attendance`, `assess.Attempt`.
4) Create indexes from Method section + filtered indexes for active rows.
5) Seed reference data (departments, job titles), admin account mapping.

> HR Sync: implement `IHrClient` reading nightly flat file (CSV/SFTP) or REST. Map to `people.Employee`, soft-delete missing, log to `ops.HrSyncLog`.

### Security Hardening
- IIS app pool: dedicated identity, no interactive logon; file ACL least-privilege; disable directory browsing.
- HSTS, HTTPS-only; SameSite=Lax cookies; anti-forgery tokens; input validation via FluentValidation.
- DB: separate `tms_app` user with CRUD on `TMS` only; no `db_owner`; rotate secrets via Windows DPAPI-protected user secrets or on-disk encrypted store.
- AuditEvents persisted with append-only semantics; protect via DENY DELETE to app principal.

### Features to Build (MVP Backlog)
- Courses: CRUD, prerequisites, validity, equivalency; list & archive.
- Classes: CRUD, calendar views, capacity & waitlist, instructor assignment, cancellation.
- Enrollment: manual + rule-based bulk assignment (by dept/title/employee), approval flow.
- Attendance: roster, CSV upload, inline edit; minimum attendance rule.
- Assessments: bank, randomized delivery, timing, scoring, attempts, retake cooldown.
- Reporting: compliance by org, course listings, class rosters, attendance, test results; CSV/XLSX export.
- Notifications: SMTP templates for confirmations, reminders, cancellations, expiries, failures.
- Dashboards: compliance %, expiries in 30/60/90 days, pass/fail.

### Background Jobs (Quartz)
- **HrSyncJob** 02:00 daily
- **ExpiryReminderJob** 06:00 daily (N=30/60/90 days windows)
- **ClassReminderJob** 07:00 daily (T‑1 day & T‑3 hours)
- **WaitlistPromotionJob** on enrollment or cancellation

### Deployment Pipeline
- CI: GitHub Actions/Azure DevOps build on PR → run unit/integration tests → publish self-contained win‑x64.
- Security gates: `dotnet list package --vulnerable`, SAST, license check.
- CD: Stage → Prod using Web Deploy (msdeploy) to IIS; blue/green via second IIS site/slot and DNS swap.
- DB: `dotnet ef database update` guarded by migration approval; backup taken before schema change.

### Monitoring & Ops
- Serilog → file rolling + Windows Event Log; ship to ELK/Splunk.
- OpenTelemetry traces to Jaeger/OTLP; health checks `/health` for liveness/ready.
- Alerts: job failures, mail send failures, auth errors, EF slow queries (>2s), exception rate.
- Backups: full nightly, diff every 6h, log every 15m; test restores quarterly.

### Testing Strategy
- Unit tests for Application layer handlers and validators.
- Integration tests (Testcontainers for SQL Server dev) for repositories and API endpoints.
- Playwright UI smoke for critical flows: create course, schedule class, enroll, mark attendance, take test, report export.
- Performance test with k6/JMeter: 1k virtual users; monitor P95 thresholds.

### Sample DDL Snippets
```sql
CREATE TABLE catalog.Course (
  Id UNIQUEIDENTIFIER NOT NULL PRIMARY KEY,
  Code NVARCHAR(50) NOT NULL UNIQUE,
  Title NVARCHAR(200) NOT NULL,
  Category TINYINT NOT NULL,
  ValidityMonths INT NULL,
  MinAttendancePct TINYINT NOT NULL DEFAULT 0,
  PassMarkPct TINYINT NULL,
  IsArchived BIT NOT NULL DEFAULT 0,
  CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
) WITH (SYSTEM_VERSIONING = OFF);
```

```sql
ALTER TABLE catalog.Course
SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE = catalog.CourseHistory));
```

### Rollout Plan
1) Stand up non-prod (DEV/TEST) IIS + SQL; configure SMTP relay.
2) Connect OIDC to Entra ID or AD FS; map roles via app roles/groups.
3) Import HR seed; validate org hierarchy.
4) Pilot with 2 departments; migrate any legacy spreadsheets → CSV imports.
5) Train instructors/admins; go-live in waves; harden alerts.

## Milestones
1) **M0 – Foundation (2 weeks)**: Solution skeleton, auth, CI/CD, DB provisioning, HR sync stub.
2) **M1 – Catalog & Classes (3 weeks)**: Course CRUD, class scheduling, calendar UI, instructor tools.
3) **M2 – Enrollment & Attendance (3 weeks)**: Rules-based assignment, approvals, waitlist, attendance flows.
4) **M3 – Assessments (3 weeks)**: Question bank, delivery, scoring, completions.
5) **M4 – Reporting & Notifications (2 weeks)**: Reports, exports, SMTP templates, dashboards.
6) **M5 – Hardening & Pilot (2 weeks)**: Perf tests, security review, backups/restore test, pilot rollout.

## Gathering Results
- **Functional KPIs**: compliance % per department/title; average time to completion; assessment pass rate; attendance compliance.
- **Operational KPIs**: P95 page load < 1.5s; job success rate > 99%; email bounce < 1%.
- **Auditability**: 100% actions logged; ability to reproduce state via temporal tables.
- **Adoption**: weekly active users per role; self-enrollment rate for electives.
- **Post-Production Review**: 30/60/90-day check; backlog for Phase 2 (auto re-assignment job, learning paths, certificates, calendar integrations).

---

## Need Professional Help in Developing Your Architecture?
Please contact me at [sammuti.com](https://sammuti.com) :)

