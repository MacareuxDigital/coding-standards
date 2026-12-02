# Testing and QA

This page defines what we test, who tests it, and what evidence we keep. It is intentionally lightweight. Each project chooses its tools and test cases, but the minimum expectations below apply to every project.

## 1. Test levels

| Level | What it checks | Usual owner | Tools (project choice) |
| --- | --- | --- | --- |
| Unit | A single class or function, in isolation | Developer | PHPUnit (PHP), Vitest or Jest (JavaScript) |
| Integration | Components working together, including the database | Developer | PHPUnit with the test database |
| Functional (end to end) | A user flow through the real interface | Developer or QA | Browser-testing tool chosen by the project |
| Regression | Previously working behavior still works | QA and CI | Automated suite plus manual checklist |
| Exploratory | Unscripted testing for unexpected behavior | QA | Manual |
| Non-functional | Performance, security, accessibility | Developer or specialist | Tools chosen per risk |

## 2. Required and risk-based activities

### Required for every change

- **Must** have CI tests pass before merge, where the project has automated tests.
- **Must** self-test the changed behavior in a development environment before review (section 3).
- **Must** add or update unit tests for new business logic and for bug fixes, or explain in the PR why not.
- **Must** record what was tested and what was not (section 6).

### Risk-based (decide per change and record the decision)

Use the risk level to decide how much more to test. Ask: what breaks if this is wrong, and who is affected?

| Area | Typical extra testing |
| --- | --- |
| Authentication, permissions, personal data | Negative tests (unauthorized users), security review, QA on each role |
| Payments, billing, financial calculations | Integration tests with realistic amounts and rounding, QA with production-like data |
| Database migrations | Run on a copy of production-like data, rollback or restore test |
| Concrete CMS upgrade | Full regression of key pages, forms, dashboard features, and scheduled jobs |
| Public-facing UI | Cross-browser check on the browsers the client uses, accessibility check |
| Performance-sensitive pages | Query count and response time check before and after |
| Email or external API integration | Test with sandbox accounts; check failure handling |

## 3. Developer self-testing

Before you request review, check this list:

- [ ] I ran the automated tests and linters locally or confirmed CI passed.
- [ ] I tested the main path in `develop` (or the project's development environment).
- [ ] I tested at least one failure path (invalid input, missing permission, or an error from an external service).
- [ ] I tested with each user role the change affects.
- [ ] I checked the change on a narrow screen if it changes the layout.
- [ ] I checked that no debug output, test data, or console errors remain.
- [ ] I noted anything I could not test in the PR.

## 4. Unit testing

- **Should** test business rules, calculations, and validation with unit tests.
- **Should** keep tests independent of the network, the clock, and random values. Inject them.
- **Should** test behavior, not private implementation details.
- **Must** make tests fail for the bug they cover. Confirm that by reverting the fix once.
- **Should** name tests so the failure message explains the behavior, for example `it_rejects_due_dates_before_issue_date`.

## 5. Integration and functional testing

- **Should** run integration tests against the same database engine and version as production.
- **Should** write functional tests for critical flows: login, checkout or payment, form submission, and key dashboard tasks.
- **Must not** run functional tests against production data or with production credentials. Use test accounts from the project's password manager, and keep them out of Git.
- **Should** make test data repeatable. Use fixtures or a seed script, not manual setup.

## 6. QA handoff and test evidence

### QA handoff

When a PR is ready for QA, the author provides:

- the Backlog issue key and the PR link;
- the environment URL and the branch or version deployed;
- test accounts or the way to request them, without passwords in the ticket;
- step-by-step test instructions, with the expected result for each step;
- data setup needed before testing;
- configuration, migration, or Concrete version changes;
- known issues and anything not yet tested.

### Test evidence

- **Must** record evidence in the Backlog issue or a PR comment: test case ID or name, date, environment, result, and tester.
- **Should** attach screenshots or a short screen recording for UI changes. Crop or redact personal data.
- **Should** link CI runs for automated results.
- **Must not** attach customer data, personal data, or credentials as evidence.

### Defect reports

A useful defect report includes:

1. What you expected.
2. What happened instead.
3. Steps to reproduce, from a clean starting point.
4. Environment, role, and browser.
5. Screenshot, error message, or log excerpt (with sensitive data removed).

## 7. Release verification

After a release reaches staging or production, run this smoke test before announcing it:

- [ ] Home page and the main public pages load without errors
- [ ] Login and logout work for each role
- [ ] The main new or changed feature works end to end
- [ ] A form submission succeeds and sends its email (if any)
- [ ] Scheduled jobs and queues are running, if the release touches them
- [ ] Error logs show no new errors in the first 30 minutes
- [ ] Rollback steps are known and available (see [Git Workflow](git-workflow.md#8-rollback))

Record the result and who performed it in the release notes or Backlog issue.

## 8. Regression testing

- **Should** keep a short list of critical flows that must work after every release. Add to it when a defect escapes.
- **Should** automate regression checks that run often and are stable. Keep manual checks for flows that change often or need judgment.
- **Should** run the regression list before each release to `main`.

## Related pages

- [Code Review](code-review.md)
- [Git Workflow](git-workflow.md)
- [Security](security.md)
