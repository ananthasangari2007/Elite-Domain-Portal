# Project Plan

> Project: Technical Learning and Coding Assessment Portal  
> Planning approach: AI Blueprint Model + Agile, phase-gated implementation  
> Status: Working baseline derived from the supplied PRD, Project Planning Document, System Architecture Document, UI/UX Design Document, and Testing & Production Readiness Document.

## 1. Problem - What problem are we solving?

Technical learning resources, practice activities, coding assessments, major assessments, and student performance records are often managed through disconnected systems or manual workflows. This makes it difficult to maintain consistent learning paths, configure assessments, evaluate practical coding work, enforce eligibility rules, and provide a reliable view of student progress.

The Technical Learning and Coding Assessment Portal is a centralized web application for managing technical domains, structured learning levels, learning resources, practice assessments, main assessments, coding submissions, results, and points.

The platform must support dynamic configuration rather than hardcoding domains, levels, question counts, assessment rules, or progression paths. It must protect student information and assessment content, and it must use trusted server-side operations for authorization, evaluation, timing, scoring, and points.

## 2. Users - Who is this for?

### Primary users

- **Students:** Sign in with approved institutional Google accounts, complete onboarding, select technical domains, access learning materials, complete practice assessments, participate in eligible main assessments, and track results and points.
- **Administrators:** Manage platform access, students and staff roles, technical domains, platform settings, policies, reports, and audit records.
- **Level Assessment Managers:** Manage assigned domains, learning levels, prerequisites, learning resources, practice questions, test cases, evaluation rules, and level completion.
- **Main Assessment Managers:** Configure main assessments, schedules, eligibility, question banks, imports, question allocation, marks, points, and participation monitoring.

### Stakeholders involved in planning and validation

Students, educators, assessment owners, institutional administrators, technical developers, and security reviewers should participate in relevant design, acceptance, and review activities.

## 3. Features - What does the MVP need?

- Institutional Google authentication, approved-domain validation, first-time OTP verification, and student onboarding.
- Role-based access for Students, Administrators, Level Assessment Managers, and Main Assessment Managers.
- Student profile management.
- Dynamic technical-domain creation, editing, publication, archiving, and enrollment.
- Learning-level management with configurable ordering and prerequisites.
- Learning-resource upload and access management.
- Student learning dashboard and persisted learning progress.
- Level practice assessment configuration and question management.
- Practice assessment attempts, trusted evaluation, scoring, and level progression.
- Main assessment configuration, scheduling, eligibility, and attempt limits.
- Question bank management and validated Excel/PDF import with human review before publication.
- Persistent per-student question allocation for main assessment attempts.
- Coding assessment interface using Monaco Editor.
- Isolated code execution for supported languages and browser-based tasks where configured.
- Assessment start OTP, server-authoritative timer, autosave/recovery, deadline locking, and configured completion verification.
- Trusted results, marks, pass/fail decisions, and immutable points transactions.
- Student, manager, and administrator dashboards with analytics and audit logs.
- Responsive interface with consistent light and dark themes.

The initial scope excludes general college ERP features such as attendance, timetables, fees, payroll, hostel management, and library management.

## 4. Data - What are we storing?

The exact schema and columns are to be finalized through database design and migrations. The logical data areas include:

- **Identity and access:** User profiles, institutional identity attributes required by the portal, role assignments, manager-to-domain assignments, OTP challenges, and relevant session or verification metadata.
- **Domains and learning:** Technical domains, domain enrollments, learning levels, level prerequisites, learning resources, resource progress, and student level progress.
- **Level assessments:** Level assessment definitions, questions, visible test cases, protected test cases, attempts, submissions, evaluation results, and completion records.
- **Main assessments:** Assessment definitions, schedules, prerequisites, question banks, question metadata, visible and hidden test cases, import jobs, import errors, student attempts, assigned questions, answers, submissions, and results.
- **Assessment integrity:** Attempt status, trusted start/deadline/submission/finalization timestamps, OTP purpose and expiry metadata, and relevant integrity-event metadata.
- **Points and achievements:** Points configuration, immutable points transactions, references to qualifying events, and idempotency keys.
- **Operations and governance:** Audit logs, system settings, deployment configuration references, and operational events needed for support and incident investigation.

Data minimization applies: collect and retain only information required for identity, learning, assessment, reporting, security, and approved institutional operations. OTP values, passwords, access tokens, and privileged secrets must not be logged or exposed to clients.

## 5. Tech - What stack are we using?

### Frontend

- React
- TypeScript
- Vite
- UI styling and component system aligned with the approved UI/UX design document
- Monaco Editor for the coding assessment interface
- Playwright for end-to-end browser testing and controlled browser-task evaluation where required

### Backend and managed services

- Supabase Auth for Google OAuth and session management
- Supabase PostgreSQL for application data
- PostgreSQL Row Level Security (RLS) for data access enforcement
- Supabase Storage for learning resources and private question/import files
- Supabase Edge Functions and trusted database operations for privileged workflows

### Code execution

- A separate isolated code-execution provider or controlled worker is required for untrusted student code.
- The provider is **not yet selected** and must be evaluated for language support, isolation controls, quotas, throughput, data handling, reliability, and cost.
- An execution adapter should keep the portal independent of a specific execution vendor.
- Student code must not execute in the React application, ordinary application server processes, PostgreSQL, or unrestricted Edge Functions.

### Development and quality

- Git and GitHub for version control.
- Supabase CLI and reviewed database migrations.
- Unit, component, integration, end-to-end, security, performance, and user-acceptance testing.
- A controlled load-testing tool such as k6 or Locust may be selected for capacity validation.

### AI Blueprint Model

The AI Blueprint Model is used as the project’s responsible-design and continuous-improvement framework. It does not replace the portal’s deterministic assessment rules.

1. **Foundational Assessment:** Confirm stakeholder needs, educational context, learning objectives, constraints, risks, and ethical boundaries.
2. **Participatory Design:** Validate workflows and interface decisions with students, educators, assessment managers, and domain experts.
3. **Ethical and Responsible Implementation:** Apply transparency, privacy, security, fairness, accessibility, academic-integrity safeguards, and clear human responsibilities.
4. **Continuous Evaluation and Refinement:** Review learning effectiveness, cognitive impact where measurable, usability, system reliability, security, and stakeholder feedback; improve through controlled iterations.

AI assistance, if introduced for feedback or explanations, must remain assistive. It must not be the sole authority for coding assessment pass/fail decisions, marks, eligibility, timers, or points.

## 6. Monetize - How will this make money?

The supplied project documents do not establish a monetization model. Treat monetization as **TBD / institutional deployment decision**.

The initial project plan is focused on delivering and validating the institutional learning and assessment portal. Do not introduce advertising, subscriptions, payment processing, or paid student tiers into the MVP unless the project owner and institution explicitly approve that scope.

Any future institutional licensing, hosted-service, or support model requires a separate business decision and should not change the MVP’s learning and assessment requirements.

## 7. UI/UX - How should this look and feel?

The interface should be professional, minimal, consistent, responsive, and focused on learning and assessment tasks. Follow the supplied UI/UX Design Document as the source of truth for visual decisions.

### Experience principles

- Provide distinct, role-appropriate experiences for students, administrators, and both assessment-manager roles.
- Use consistent navigation, typography, spacing, forms, tables, cards, and feedback states.
- Support light and dark themes consistently.
- Provide clear loading, empty, validation, success, failure, and retry states.
- Make learning paths, prerequisites, completion status, assessment eligibility, deadlines, and results understandable.
- Keep high-stakes assessment actions clear and deliberate; communicate timer and submission state prominently.
- Make interfaces responsive and accessible, while documenting any coding-editor workflows that require a desktop browser for a complete experience.
- Do not represent browser focus/fullscreen signals as definitive proof of misconduct.

### Main interface areas

- Student dashboard and domain selection.
- Domain learning path, levels, and resources.
- Practice assessment experience.
- Main assessment experience and coding workspace.
- Student results, progress, and points history.
- Administrator management dashboard.
- Level Assessment Manager workspace.
- Main Assessment Manager workspace.
- Analytics, audit, and platform settings.

## 8. Deployment - Where and how will this ship?

### Application type

Internet-facing, browser-based web application. The planned frontend is React + TypeScript + Vite, with Supabase-managed backend services.

### Hosting and environments

- Frontend hosting provider: **TBD**.
- Production domain and DNS owner: **TBD**.
- Supabase region and production plan: **TBD**.
- Code-execution provider: **TBD**.
- Maintain separate local/development, staging, and production environments wherever practical.
- Use synthetic student and assessment data outside production.

### Build and runtime

- Frontend build command: `npm run build` (confirm against the final repository scripts).
- Build output directory: `dist` (Vite default; confirm repository configuration).
- Static frontend hosting should serve the generated build and support client-side route fallback.
- Supabase Auth, PostgreSQL, Storage, and Edge Functions provide the managed backend services.
- Code execution runs through a separately isolated service, integrated through a provider-independent adapter.

### Environment variables

Use environment variable names appropriate to the chosen providers and repository. Expected categories include:

- Supabase project URL.
- Supabase public/anonymous client key.
- Server-side Supabase service-role credential, only in trusted server-side environments where required.
- Code-execution provider endpoint and server-side credential.
- Email/OTP delivery provider configuration.
- Approved institutional email-domain configuration.
- Application base URL and allowed authentication redirect URLs.

Never commit secrets to source control or expose privileged credentials in frontend bundles. Exact variable names and values must be documented in the deployment runbook after provider selection.

### Storage, background work, and operations

- Keep learning resources and source import files in appropriately permissioned storage buckets.
- Keep hidden tests, answer keys, OTP verifiers, and privileged assessment data inaccessible to student clients.
- Use asynchronous execution jobs or queues if required by the selected code-execution provider.
- Define cleanup and retry behavior for failed or timed-out execution jobs.
- Health-check path: **TBD** based on the selected hosting and backend arrangement.
- Define backup, restore, monitoring, alerting, incident response, and rollback procedures before production launch.

### Production release condition

A development deployment or free-tier environment is not automatically production-ready for 2,000–5,000 registered students. Validate actual provider quotas, concurrency, assessment-start bursts, submission bursts, code-execution throughput, email delivery, storage, backups, and expected costs before institutional rollout.

## 9. Usage model and constraints

### Known usage expectations

- Initial target scale: approximately 2,000–5,000 registered students, as stated in the PRD.
- Primary users: students and institution-designated staff in the four defined roles.
- Browser-based access.
- Institutional Google authentication for students, with configurable approved email domains.
- Managed Supabase services are the planned backend foundation.
- Untrusted student code requires a separate isolated execution boundary.
- Domains, levels, prerequisites, assessments, question allocation, and points policies must be data-driven and configurable.

### Security and assessment constraints

- Authorization must be enforced in trusted backend/database layers, not only through frontend route visibility.
- RLS and role-scope tests must cover student and staff data access.
- Hidden tests, answer keys, OTP secrets, and privileged credentials must never be exposed to student clients.
- Assessment deadlines must be based on trusted server/database timestamps.
- Refreshing or reconnecting must not reset an assessment timer or change a persisted question allocation.
- Finalization, scoring, and points awarding must be trusted, auditable, and idempotent.
- Code execution must enforce resource limits, isolation, cleanup, and safe failure handling.
- Provider outages must never result in fabricated successful execution or assessment results.
- Browser integrity signals are best-effort signals and must not be presented as perfect cheating detection.
- PDF-extracted questions require human review before publication.
- Privacy, retention, access, and institutional policy requirements must be confirmed with the institution.

### Explicit exclusions

- Attendance, timetable, fees, payroll, hostel, library, and unrelated ERP administration.
- An institution-owned always-running application server.
- Claims of perfect AI-agent, browser-extension, external-application, or second-device detection.
- AI as the sole authority for assessment evaluation or scoring.
- Automatic publication of unreviewed PDF-extracted questions.
- Production launch before security, assessment integrity, recovery, and capacity gates pass.

### Open decisions to resolve before production

- Exact institutional email domain(s) and account lifecycle policy.
- OTP email delivery provider and verified sending domain.
- Isolated code-execution provider, supported languages, limits, and cost.
- Frontend hosting provider, production domain, and DNS ownership.
- Supabase region, plan, quota, backup, and recovery arrangements.
- Approved peak concurrent assessment cohort and load-test thresholds.
- Institutional privacy, retention, accessibility, and assessment-integrity policies.
- Final production operating cost and support ownership.

## AI Blueprint governance and project review cadence

The four AI Blueprint phases are interconnected and continue throughout the project rather than being treated as one-time sequential sign-offs.

|Blueprint phase|Main project activity|Evidence / review output|
|---|---|---|
|Foundational Assessment|Requirements, stakeholder needs, context, objectives, risk and ethical boundaries|Approved requirements, assumptions, risk register, acceptance criteria|
|Participatory Design|Student/staff workflow review, prototypes, usability and accessibility validation|Reviewed workflows, design decisions, usability findings|
|Ethical and Responsible Implementation|Security, privacy, fairness, transparency, academic integrity, human oversight|Access-control tests, privacy decisions, security review, operational controls|
|Continuous Evaluation and Refinement|Pilot feedback, learning and usability evaluation, reliability and security monitoring|Test evidence, pilot review, defect backlog, improvement releases|

## Project delivery rules

- Build in small, reviewable increments.
- Keep the PRD, architecture, UI/UX, and testing documents as the governing specifications.
- Map each feature to requirements, implementation tasks, tests, and acceptance evidence.
- Review each implementation phase before proceeding to dependent phases.
- Record completed work, pending work, known limitations, migrations, and test results in `DEVELOPMENT_STATUS.md`.
- Do not silently change product scope or weaken security boundaries to meet a schedule.
- Treat unresolved provider choices and institutional policies as explicit dependencies, not assumptions.