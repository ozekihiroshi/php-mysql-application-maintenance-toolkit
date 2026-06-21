# PHP / MySQL Web Application Maintenance
## Initial Technical Intake and Change-Control Checklist

**Purpose:** Working checklist for taking over maintenance of an existing PHP/MySQL web application.  
**Use:** Complete before production changes, and retain the completed record with the maintenance ticket.  
**Rule:** Unknown items are recorded as **Unknown**, not assumed to be safe.

---

## 0. Work Record

| Item | Record |
|---|---|
| Client / application | |
| Ticket / request reference | |
| Date opened | |
| Maintainer | Hiroshi Ozeki |
| Requester / decision-maker | |
| Production URL | |
| Staging / test URL | |
| Repository / branch | |
| Planned maintenance window | |
| Emergency contact during change | |
| Scope approved by | |
| Current status | `Intake` / `Investigation` / `Ready for change` / `Changed` / `Rolled back` / `Closed` |

---

## 1. Request Definition — Do Not Start From a Vague Symptom

### Reported behavior

- [ ] Exact symptom has been written in the requester’s words.
- [ ] First known occurrence date/time is recorded, including timezone.
- [ ] Affected URL, screen, API endpoint, command, or scheduled job is identified.
- [ ] Affected users, roles, tenants, or records are identified.
- [ ] Frequency is known: always / intermittent / time-dependent / unknown.
- [ ] Expected behavior is stated separately from the proposed solution.
- [ ] Business impact is classified: critical / high / normal / low.
- [ ] A recent deployment, content update, plugin/library update, configuration change, or infrastructure event has been checked.

### Reproduction notes

| Step | Action | Expected result | Actual result | Evidence |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

### Stop and clarify when

- [ ] The requested behavior conflicts with existing authorization, billing, audit, or data-retention rules.
- [ ] The request changes data ownership, user access, or a calculation rule without written approval.
- [ ] The symptom cannot be reproduced and there is no log, timestamp, or user evidence.
- [ ] The requester asks for a production change before recovery and rollback conditions are known.

---

## 2. Access, Boundaries, and Operating Environment

### Access inventory

| Access type | Available | Verified | Account / method | Notes |
|---|---:|---:|---|---|
| Application login: administrator | [ ] | [ ] | | |
| Application login: normal user | [ ] | [ ] | | |
| Source repository read access | [ ] | [ ] | | |
| Source repository write access | [ ] | [ ] | | |
| Deployment access | [ ] | [ ] | | |
| Server SSH / console access | [ ] | [ ] | | |
| Web hosting control panel | [ ] | [ ] | | |
| Database read-only access | [ ] | [ ] | | |
| Database write / migration access | [ ] | [ ] | | |
| Error log access | [ ] | [ ] | | |
| Web server / PHP log access | [ ] | [ ] | | |
| Queue / worker access | [ ] | [ ] | | |
| Cron / scheduler access | [ ] | [ ] | | |
| External service dashboards | [ ] | [ ] | | |
| Backup location access | [ ] | [ ] | | |

### Boundary confirmation

- [ ] Production, staging, development, and local environments are distinguished.
- [ ] The permitted environment for investigation is confirmed.
- [ ] Live customer data may not be copied locally without explicit approval.
- [ ] Secrets are not placed in tickets, chat messages, commits, screenshots, or PDFs.
- [ ] MFA, shared accounts, and credential handover procedures are documented where relevant.
- [ ] The person authorized to approve production changes is identified.
- [ ] The person authorized to authorize emergency rollback is identified.

---

## 3. System Map — Establish Facts Before Editing Code

### Application and infrastructure baseline

| Area | Confirmed value | Source / command / screen checked | Date checked |
|---|---|---|---|
| PHP version | | | |
| Framework / CMS and version | | | |
| Composer dependencies / lock file present | | | |
| JavaScript build tool / package manager | | | |
| Web server / reverse proxy | | | |
| Operating system | | | |
| Database engine and version | | | |
| Database hostname / connection type | | | |
| Cache / session store | | | |
| Queue system / worker process | | | |
| Scheduler / cron jobs | | | |
| File storage location | | | |
| Email delivery method | | | |
| External APIs / webhooks | | | |
| Authentication / SSO method | | | |
| Monitoring / alerting | | | |
| Deployment method | | | |

### Required evidence

- [ ] `.env` or equivalent configuration is understood without exposing secrets.
- [ ] Configuration differs by environment only where intended.
- [ ] Source branch and deployed revision are identified.
- [ ] Any uncommitted server-side changes are identified.
- [ ] Scheduled jobs are listed with command, frequency, owner, and last known result.
- [ ] Queue workers, background processes, and process manager settings are identified.
- [ ] External integrations are listed with purpose, failure effect, and credential owner.
- [ ] Error reporting level and log retention location are confirmed.
- [ ] Disk capacity and free space are checked before log-heavy investigation or backup generation.

### Application dependency map

| Component | Depends on | Failure effect | Evidence / location |
|---|---|---|---|
| Web request handling | | | |
| User authentication | | | |
| Primary database writes | | | |
| Scheduled processing | | | |
| Email / notifications | | | |
| File uploads / exports | | | |
| External API integration | | | |

---

## 4. Recovery Readiness — Confirm Before Data or Production Changes

### Backup and restore facts

| Item | Confirmed | Last successful date/time | Location | Restore method tested? |
|---|---:|---|---|---:|
| Database backup | [ ] | | | [ ] |
| Uploaded / generated files backup | [ ] | | | [ ] |
| Application source / deployment artifact | [ ] | | | [ ] |
| Environment configuration backup | [ ] | | | [ ] |
| Infrastructure / server configuration backup | [ ] | | | [ ] |
| DNS / reverse-proxy configuration record | [ ] | | | [ ] |

### Recovery questions

- [ ] Can the database be restored to a separate environment first?
- [ ] Is the backup complete for all tables used by the affected function?
- [ ] Does the file backup include uploads and user-generated assets?
- [ ] Is the restore procedure documented, current, and executable by the available team?
- [ ] Is there a known-good application revision or deployment artifact?
- [ ] Can the previous deployment be restored without manual reconstruction?
- [ ] Are schema migrations reversible? If not, is a database recovery point available?
- [ ] Is there enough disk capacity and time to complete recovery if necessary?

### Production-change stop conditions

Do **not** apply a production change until each applicable item is resolved or explicitly accepted in writing:

- [ ] No usable database backup or recovery point exists.
- [ ] The affected table, job, or integration is not understood.
- [ ] The deployment method is unknown or cannot be reversed.
- [ ] The request includes destructive data operations without a reviewed query and recovery plan.
- [ ] A migration changes a large or business-critical table without estimated lock/impact review.
- [ ] The maintenance window and responsible contact are unknown.
- [ ] Test results cannot be obtained before release.
- [ ] The change affects authentication, authorization, payment, personal data, or scheduled processing without explicit scope approval.

---

## 5. Investigation Log — Evidence Before Theory

### Initial evidence capture

| Evidence | Captured | Location / reference | Notes |
|---|---:|---|---|
| Screenshot / user report | [ ] | | |
| Request timestamp and timezone | [ ] | | |
| Browser / device / account role | [ ] | | |
| HTTP status and response details | [ ] | | |
| Application error log excerpt | [ ] | | |
| PHP / web server error log excerpt | [ ] | | |
| Database error / slow query evidence | [ ] | | |
| Queue / scheduler output | [ ] | | |
| Recent deployment / commit history | [ ] | | |
| Relevant configuration difference | [ ] | | |
| Database record state before change | [ ] | | |

### Investigation sequence

1. [ ] Reproduce the issue in the least risky environment available.
2. [ ] Confirm the request path: browser/API → application route/controller → business logic → database/integration.
3. [ ] Correlate logs using time, user, request ID, job ID, or affected record ID.
4. [ ] Inspect authorization and tenant/account boundaries before changing query logic.
5. [ ] Inspect database state with read-only queries first.
6. [ ] Compare known-good and failing records or requests.
7. [ ] Review recent code, dependency, configuration, and deployment changes.
8. [ ] Check scheduled jobs, queues, retries, and failed-job records when timing is involved.
9. [ ] Write the smallest testable hypothesis.
10. [ ] Record evidence that supports or rejects that hypothesis.

### Hypothesis record

| ID | Hypothesis | Supporting evidence | Contradicting evidence | Status |
|---|---|---|---|---|
| H-01 | | | | Open / rejected / confirmed |
| H-02 | | | | Open / rejected / confirmed |

### Database safety notes

- [ ] Read-only queries were used before any `UPDATE`, `DELETE`, migration, or repair script.
- [ ] Target rows were counted and sampled before modification.
- [ ] Query predicates were reviewed for tenant/account/role constraints.
- [ ] Affected table relationships and foreign keys were checked.
- [ ] Timezone, soft-delete, status, and audit columns were considered.
- [ ] A transaction, export, or recovery method is available for data repair.
- [ ] Bulk update/delete statements have an explicit expected row count.

---

## 6. Change Plan — Small, Reviewable, Reversible

### Proposed change

| Field | Detail |
|---|---|
| Change ID | |
| Root cause / confirmed finding | |
| Objective | |
| Files / modules affected | |
| Tables / columns affected | |
| Configuration affected | |
| Scheduled jobs / queues affected | |
| External services affected | |
| Expected user-visible behavior | |
| Out-of-scope items | |
| Estimated operational risk | Low / Medium / High |
| Approval reference | |

### Implementation checklist

- [ ] The change addresses a confirmed finding, not merely a plausible theory.
- [ ] The smallest viable change has been selected.
- [ ] Existing conventions in the codebase are followed.
- [ ] Input validation, authorization, and error handling are preserved or improved.
- [ ] Sensitive values are not logged.
- [ ] Database changes have explicit forward and rollback procedures.
- [ ] Migration impact is assessed: duration, locks, table size, and compatibility.
- [ ] Cache invalidation / config reload / worker restart requirements are identified.
- [ ] Dependency updates are separated from functional fixes unless explicitly required.
- [ ] Change is committed with a meaningful message and linked to the request record.

### Test plan

| Test case | Environment | Steps | Expected result | Actual result | Evidence |
|---|---|---|---|---|---|
| Original reported issue | | | | | |
| Normal successful path | | | | | |
| Invalid input / boundary case | | | | | |
| Authorization / role boundary | | | | | |
| Affected database record check | | | | | |
| Background job / scheduled task | | | | | |
| Regression check for adjacent function | | | | | |

### Rollback plan

| Trigger | Rollback action | Owner | Maximum decision time |
|---|---|---|---|
| Critical error rate increases | | | |
| Data integrity issue detected | | | |
| Login / core workflow fails | | | |
| Scheduled processing fails | | | |
| Unexpected performance degradation | | | |

---

## 7. Production Release Record

### Before release

- [ ] Approved change reference is present.
- [ ] Latest backup/recovery point is confirmed.
- [ ] Deployment revision and previous revision are recorded.
- [ ] Maintenance window and active contact are confirmed.
- [ ] Monitoring/log view is open.
- [ ] Cache, queue, scheduler, and process restart steps are ready if needed.
- [ ] Rollback command or procedure is ready and verified.

### Release execution

| Time | Action | Operator | Result / evidence |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### Immediate validation

- [ ] Original issue is re-tested.
- [ ] A normal user workflow is re-tested.
- [ ] Authorization / tenant boundary is re-tested where applicable.
- [ ] Application, PHP, web server, and queue logs are checked.
- [ ] Database writes and side effects are checked.
- [ ] Scheduled processing is monitored if the change affects it.
- [ ] Performance indicators are checked where relevant.
- [ ] No unexpected errors, retries, or failed jobs are observed.

---

## 8. Close-Out Record

### Outcome

| Item | Record |
|---|---|
| Final status | Resolved / mitigated / rolled back / needs further investigation |
| Root cause | |
| Change delivered | |
| Validation completed by | |
| Remaining risk / limitation | |
| Follow-up task | |
| Documentation updated | |
| Client update sent | |
| Closed date | |

### Maintenance notes for future work

- [ ] A missing backup, monitoring, test environment, documentation item, or access issue was converted into a follow-up task.
- [ ] Repeated manual work was identified for possible automation.
- [ ] A recurring failure pattern was documented with detection and response steps.
- [ ] Credentials, private URLs, personal data, and secrets were excluded from the final record.

---

## Appendix A — Minimum First-Day Questions

1. What is the production URL, and is there a staging or test environment?
2. Which PHP framework/CMS and database version are currently deployed?
3. Where is the source repository, and how is production deployed?
4. What is the latest confirmed database and file backup, and how would it be restored?
5. Which issues are urgent, and what is their business impact?
6. Which users, roles, tenant accounts, or records are affected?
7. Are cron jobs, queue workers, imports, exports, or external APIs involved?
8. Who approves production changes and who can make a rollback decision?
9. What maintenance window is acceptable?
10. What evidence is available: timestamps, screenshots, logs, request IDs, affected record IDs, or recent change history?

---

## Appendix B — Typical Evidence Locations to Identify

- Application log directory and retention policy
- PHP-FPM / Apache / Nginx error logs
- Access logs and reverse-proxy logs
- Database error log and slow query log
- Cron definitions, scheduler output, and job logs
- Queue dashboard, failed-job table, worker supervisor configuration
- Deployment history and repository tags/commits
- Backup job logs and restore runbook
- Environment configuration and secrets-management location
- Monitoring, uptime, error tracking, and alert notification channels

---

**Document status:** Internal working checklist  
**Version:** 1.0  
**Maintainer:** Hiroshi Ozeki
