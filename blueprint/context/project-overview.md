# Elite Domain Portal - Project Overview

<!-- blueprint:source-hash b5967c7cf6464f17b160480511984f90ac2fdd782c67e0f550805eadd29be9d8 -->

> Centralized portal for managing technical domains, learning levels, resources, practice and main assessments, coding submissions, results, and points for institutional students and staff.

## Problem

Technical learning resources, practice activities, coding assessments, and student performance records are managed through disconnected systems or manual workflows. This makes it hard to maintain consistent learning paths, configure assessments, evaluate practical coding work, enforce eligibility rules, and give students a reliable view of their progress.

## Users

- **Students** - sign in with approved institutional Google accounts, onboard, select domains, access resources, attempt practice and eligible main assessments, track results and points.
- **Administrators** - manage platform access, student/staff roles, domains, settings, policies, reports, and audit records.
- **Level Assessment Managers** - manage assigned domains, levels, prerequisites, resources, practice questions, test cases, evaluation rules, and level completion.
- **Main Assessment Managers** - configure assessments, schedules, eligibility, question banks, imports, allocation, marks, points, and participation monitoring.

## Usage model

- Target scale: ~2,000-5,000 registered students.
- Browser-based access with institutional Google authentication and approved email domains.
- Managed Supabase services as the backend foundation.
- Untrusted student code requires a separate isolated execution boundary.
- Domains, levels, prerequisites, assessments, question allocation, and points are data-driven and configurable.
- Authorization enforced in trusted backend/database layers, not only frontend route visibility.
- Hidden tests, answer keys, OTP secrets, and privileged credentials never exposed to student clients.
- Assessment deadlines based on trusted server/database timestamps; reconnect must not reset timers or change question allocation.
- Finalization, scoring, and points are trusted, auditable, and idempotent.
- Excluded: attendance, timetables, fees, payroll, hostel, library, AI as sole scoring authority, unreviewed PDF question publication.

## Features

1. **Authentication and onboarding** - Student Google sign-in, institutional email validation, OTP verification, profile setup.
2. **Role-based access control** - Student, Administrator, Level Assessment Manager, Main Assessment Manager permissions.
3. **Dynamic technical-domain management** - Create, edit, publish, archive, enroll in technical domains.
4. **Main assessment management** - Create and configure assessments, schedules, duration, eligibility, attempts, marks, points.
5. **Learning-level and prerequisite management** - Create levels, define order, configure progression prerequisites.
6. **Question bank and import workflow** - Create questions, import Excel/PDF, validate imports, human review before publication.
7. **Learning-resource management** - Upload, organize, publish, access materials per domain and level.
8. **Level practice assessment management** - Configure practice questions, marks, difficulty, languages, test cases, pass criteria.
9. **Student learning dashboard and progress** - Display enrolled domains, learning paths, resources, completed levels, progress.
10. **Practice assessment attempts and evaluation** - Attempt practice assessments, submit answers, view results, unlock eligible levels.
11. **Main assessment student workspace** - Instructions, question navigation, answer saving, Monaco Editor coding workspace.
12. **Isolated coding execution and evaluation** - Sandboxed code execution with visible and hidden test cases.
13. **Assessment OTP and timer management** - Verify start, enforce server-side deadlines, preserve attempts on reconnect, finalize safely.
14. **Results, scoring, and points management** - Trusted results, result history, immutable points ledger.
15. **Admin and manager dashboards** - User, domain, learning-progress, assessment, performance management views.
16. **Analytics and audit logs** - Platform activity, assessment outcomes, privileged actions, operational events.
17. **Security, privacy, and accessibility hardening** - Authorization, database security, hidden-test confidentiality, execution isolation, privacy, accessible workflows.
18. **End-to-end testing and institutional pilot readiness** - Complete journeys, failure recovery, capacity, backups, pilot acceptance.
19. **Production deployment and operational handover** - Deploy, configure monitoring/backups, document maintenance and incident procedures.

Headline feature: trusted, server-authoritative assessment execution with isolated code sandboxing.

## Data model

### User
- `id` (uuid) - unique identifier
- `email` (text) - institutional Google email
- `role` (text) - student, administrator, level_assessment_manager, main_assessment_manager
- `approved_domain` (text) - institutional email domain
- `created_at` (timestamp) - account creation time
- relationship: many DomainEnrollment, many LevelProgress, many Attempt, many PointsTransaction

### Domain
- `id` (uuid) - unique identifier
- `name` (text) - technical domain name
- `slug` (text) - URL-safe identifier
- `is_published` (boolean) - visible to students
- `is_archived` (boolean) - soft-deleted
- `created_at` (timestamp)
- relationship: many Level, many DomainEnrollment, many LevelAssessmentManager

### DomainEnrollment
- `id` (uuid) - unique identifier
- `student_id` (uuid) -> User
- `domain_id` (uuid) -> Domain
- `enrolled_at` (timestamp)
- relationship: links a student to a domain

### Level
- `id` (uuid) - unique identifier
- `domain_id` (uuid) -> Domain
- `title` (text)
- `order` (integer) - configurable ordering
- `prerequisite_level_id` (uuid) -> Level (optional)
- `created_at` (timestamp)
- relationship: many Resource, many LevelAssessment, many LevelProgress

### Resource
- `id` (uuid) - unique identifier
- `level_id` (uuid) -> Level
- `title` (text)
- `file_url` (text) - Supabase Storage reference
- `is_published` (boolean)
- `created_at` (timestamp)

### LevelProgress
- `id` (uuid) - unique identifier
- `student_id` (uuid) -> User
- `level_id` (uuid) -> Level
- `is_completed` (boolean)
- `completed_at` (timestamp, nullable)
- relationship: records a student's level completion

### LevelAssessment
- `id` (uuid) - unique identifier
- `level_id` (uuid) -> Level
- `title` (text)
- `config` (jsonb) - marks, difficulty, languages, pass criteria
- `created_at` (timestamp)
- relationship: many Question, many Attempt

### Question
- `id` (uuid) - unique identifier
- `assessment_id` (uuid) -> LevelAssessment or MainAssessment
- `type` (text) - multiple_choice, coding, short_answer
- `content` (text)
- `visible_test_cases` (jsonb) - shown to students
- `hidden_test_cases` (jsonb) - server-side only
- `correct_answer` (text) - answer key, not exposed to clients
- `created_at` (timestamp)

### MainAssessment
- `id` (uuid) - unique identifier
- `title` (text)
- `schedule_start` (timestamp)
- `schedule_end` (timestamp)
- `duration_minutes` (integer)
- `eligibility_rules` (jsonb)
- `attempt_limit` (integer)
- `marks` (integer)
- `points` (integer)
- `created_at` (timestamp)
- relationship: many Question, many Attempt

### Attempt
- `id` (uuid) - unique identifier
- `student_id` (uuid) -> User
- `assessment_id` (uuid) -> LevelAssessment or MainAssessment
- `status` (text) - started, in_progress, submitted, finalized, locked
- `started_at` (timestamp) - server-authoritative
- `deadline_at` (timestamp) - server-enforced
- `submitted_at` (timestamp, nullable)
- `finalized_at` (timestamp, nullable)
- `score` (integer, nullable)
- `passed` (boolean, nullable)
- `otp_verified` (boolean)
- `integrity_events` (jsonb)
- relationship: many Submission, one PointsTransaction

### Submission
- `id` (uuid) - unique identifier
- `attempt_id` (uuid) -> Attempt
- `question_id` (uuid) -> Question
- `answer` (text)
- `code` (text, nullable) - for coding questions
- `test_results` (jsonb) - visible test case results
- `submitted_at` (timestamp)
- `is_autosave` (boolean)

### PointsTransaction
- `id` (uuid) - unique identifier
- `student_id` (uuid) -> User
- `amount` (integer)
- `event_type` (text) - assessment_pass, level_complete, etc.
- `reference_id` (uuid) -> Attempt or LevelProgress
- `idempotency_key` (text) - prevents double-award
- `created_at` (timestamp) - immutable

### AuditLog
- `id` (uuid) - unique identifier
- `actor_id` (uuid) -> User
- `action` (text)
- `target` (text)
- `metadata` (jsonb)
- `created_at` (timestamp)

Locked shapes for later features: `Attempt.status`, `Attempt.deadline_at`, `Question.hidden_test_cases`, `PointsTransaction.idempotency_key` - features 10, 13, 14 depend on these being server-trusted.

## Tech stack

- **React** - frontend UI library
- **TypeScript** - type-safe frontend code
- **Vite** - frontend build tool and dev server
- **Monaco Editor** - coding assessment interface
- **Playwright** - end-to-end browser testing
- **Supabase Auth** - Google OAuth and session management
- **Supabase PostgreSQL** - application data with Row Level Security
- **Supabase Storage** - learning resources and private import files
- **Supabase Edge Functions** - privileged workflows and trusted operations
- **Isolated code-execution provider** - separate sandboxed worker for untrusted student code (provider not yet selected)
- **Git and GitHub** - version control
- **Supabase CLI** - reviewed database migrations

## Monetization

Not in v1. Institutional deployment decision; no advertising, subscriptions, payment processing, or paid student tiers in the MVP.

## UI/UX

Professional, minimal, consistent, responsive, light and dark themes. Follows the supplied UI/UX Design Document.

- `/` - landing and role-based entry
- `/dashboard` - student dashboard and domain selection
- `/domains/[slug]` - domain learning path, levels, resources
- `/assessments/practice/[id]` - practice assessment experience
- `/assessments/main/[id]` - main assessment experience and coding workspace
- `/results` - student results, progress, points history
- `/admin` - administrator management dashboard
- `/manager/levels` - Level Assessment Manager workspace
- `/manager/main-assessments` - Main Assessment Manager workspace
- `/analytics` - analytics, audit, platform settings

## Deployment

- Application type: internet-facing, browser-based web application (React + TypeScript + Vite frontend, Supabase-managed backend).
- Frontend hosting provider: > TODO
- Production domain and DNS owner: > TODO
- Supabase region and production plan: > TODO
- Code-execution provider: > TODO
- Build command: `npm run build`
- Build output directory: `dist`
- Static frontend hosting serves the generated build with client-side route fallback.
- Environment variables: Supabase URL, public/anon key, service-role credential (server-side only), code-execution endpoint and credential, email/OTP provider config, approved email domains, base URL and auth redirect URLs.
- Never commit secrets or expose privileged credentials in frontend bundles.

## Open questions

- Code-execution provider not yet selected (language support, isolation, quotas, throughput, cost).
- Frontend hosting provider, production domain, DNS ownership TBD.
- Supabase region, plan, quota, backup, recovery arrangements TBD.
- Exact institutional email domain(s) and account lifecycle policy TBD.
- OTP email delivery provider and verified sending domain TBD.
- Approved peak concurrent assessment cohort and load-test thresholds TBD.
- Institutional privacy, retention, accessibility, and assessment-integrity policies TBD.
- Final production operating cost and support ownership TBD.

No contradictions found between project-plan.md and build-plan.md; the 19 build-plan features map directly to the 18 MVP features in project-plan.md section 3 plus security/pilot/deployment work.
