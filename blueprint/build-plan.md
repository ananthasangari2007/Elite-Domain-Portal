# Build Plan

List the features that make up your project, high level and in rough build order.  
Keep each item to one line; the details come later in `/feature`.

Plain bullets are fine. When both planning docs are ready, run `/overview`.  
It adds tracking numbers and checkboxes to your feature list before generating  
the project overview.

Run `/feature` to spec the next unchecked item, or `/feature 2` to pick one.  
Keep completed items checked and append new features as the project grows.  
Do not renumber completed features; their archived specs refer to those IDs.

Scaffolding the app and prototyping its look are pre-build steps, not features.  
Start with your first real slice of functionality.

## Your features

Replace these examples with your own features:

- [ ] 1. **Authentication and onboarding** - Student Google sign-in, institutional email validation, OTP verification, and profile setup. (Person 1)
- [ ] 2. **Role-based access control** - Student, Administrator, Level Assessment Manager, and Main Assessment Manager permissions. (Person 1)
- [ ] 3. **Dynamic technical-domain management** - Create, edit, publish, archive, and manage technical domains. (Person 1)
- [ ] 4. **Main assessment management** - Create and configure main assessments, schedules, duration, eligibility, attempts, marks, and points. (Person 2)
- [ ] 5. **Learning-level and prerequisite management** - Create levels, define their order, and configure progression prerequisites. (Person 1)
- [ ] 6. **Question bank and import workflow** - Create questions, import Excel/PDF content, validate imports, and review extracted questions before publication. (Person 2)
- [ ] 7. **Learning-resource management** - Upload, organize, publish, and access learning materials for each domain and level. (Person 1)
- [ ] 8. **Level practice assessment management** - Configure practice questions, marks, difficulty, programming languages, test cases, and pass criteria. (Person 2)
- [ ] 9. **Student learning dashboard and progress** - Display enrolled domains, learning paths, resources, completed levels, and learning progress. (Person 1)
- [ ] 10. **Practice assessment attempts and evaluation** - Allow students to attempt practice assessments, submit answers, view results, and unlock eligible levels. (Person 2)
- [ ] 11. **Main assessment student workspace** - Provide assessment instructions, question navigation, answer saving, and coding editor using Monaco. (Person 2)
- [ ] 12. **Isolated coding execution and evaluation** - Run submitted code through a separate sandboxed execution service with visible and hidden test cases. (Person 2)
- [ ] 13. **Assessment OTP and timer management** - Verify assessment start, enforce server-side deadlines, preserve attempts on reconnect, and finalize submissions safely. (Person 2)
- [ ] 14. **Results, scoring, and points management** - Calculate trusted results, maintain student result history, and award points through an immutable ledger. (Person 2)
- [ ] 15. **Admin and manager dashboards** - Provide user, domain, learning-progress, assessment, and performance management views. (Person 1 + Person 2)
- [ ] 16. **Analytics and audit logs** - Track platform activity, assessment outcomes, privileged actions, and relevant operational events. (Person 1 + Person 2)
- [ ] 17. **Security, privacy, and accessibility hardening** - Validate authorization, database security, hidden-test confidentiality, execution isolation, privacy, and accessible workflows. (Person 1 + Person 2)
- [ ] 18. **End-to-end testing and institutional pilot readiness** - Test complete user journeys, failure recovery, capacity, backups, and pilot acceptance. (Person 1 + Person 2)
- [ ] 19. **Production deployment and operational handover** - Deploy the application, configure monitoring and backups, and document maintenance and incident procedures. (Person 1 + Person 2)