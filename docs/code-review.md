# Code Review

Code review finds defects and risks before they reach shared environments. It also spreads knowledge across the team. This page covers pull request reviews on shared branches. Formatting and style issues should be caught by the formatter and linter, not by reviewers.

## 1. Author checklist: before you request review

- [ ] CI passes (tests, linters, and static analysis the project configures)
- [ ] You self-tested the change and the PR says what you tested
- [ ] The diff contains only intended changes: no debug code, commented-out code, or unrelated formatting
- [ ] The Backlog issue is linked
- [ ] Deployment notes are present: migrations, configuration, environment variables (names only), and Concrete or PHP version changes
- [ ] Security-sensitive areas are flagged: authentication, authorization, uploads, SQL, payments, personal data
- [ ] Logic changes and bug fixes have tests, or the PR explains why not
- [ ] Documentation is updated where it is required (see [Documentation Guidelines](documentation-standards.md))

## 2. Reviewer focus, in priority order

1. **Correctness.** Does it solve the issue? Check edge cases, empty and null values, error paths, repeated submissions, and time zones.
2. **Security.** Check authorization for every action, input handling, output escaping, SQL, uploads, and secrets. Use the [Security](security.md) checklist.
3. **Data safety.** Review migrations, deletes, transaction boundaries, and whether existing data still works.
4. **Compatibility.** Check public APIs, block and attribute handles, database columns, and the PHP and Concrete versions the project supports.
5. **Maintainability.** Are responsibilities clear? Is there duplication? Does the code follow the patterns already in the project?
6. **Tests.** Do the tests check behavior? Would they fail without the change?
7. **Performance.** Look for queries inside loops, unbounded lists, and missing pagination.
8. **Deployment risk.** Consider config changes, migration order, cache clearing, and downtime.

Do not block a PR for personal style preferences when the code meets the project's standards.

## 3. Comment types

Prefix each comment so the author knows what is required.

| Prefix | Meaning | Merge impact |
| --- | --- | --- |
| `[blocking]` | Correctness, security, data-loss, broken-test, or Must-rule problem | Must be resolved before merge |
| `[question]` | You need to understand something | Answer it; it may become blocking |
| `[suggestion]` | An improvement the author can decide on | Optional |
| `[nit]` | Minor wording or naming | Optional |
| `[follow-up]` | Valid, but out of scope for this PR | Create a Backlog issue instead |

## 4. Giving feedback

- Comment on the code, not the person.
- Explain the risk or the reason, not only the change. "This query is built from request data, so a crafted value can read other users' rows" is more useful than "Use a placeholder."
- Describe the problem and let the author choose the fix when more than one fix works.
- Link to the relevant standard. Keep links to this handbook where possible.
- Mention good work briefly when you see it.
- If a thread goes back and forth for more than two rounds, talk in person or on a call, then write the outcome in the PR.

Example:

> `[blocking]` The `$id` value comes from the request and is concatenated into the SQL string. Use a placeholder (see [Security, section 4](security.md#4-sql-injection)).
>
> `[suggestion]` This method validates, saves, and sends an email. Splitting the email step out would make it easier to test. Not blocking.

## 5. Responding to comments (authors)

- Reply to every comment: fix it, explain why you did not, or ask a question.
- Understand any suggested code before you apply it. You own the change, so write or check the final code yourself.
- Resolve a thread after you have fixed it and replied with what changed. A reviewer may reopen it.
- If you disagree, give evidence (a test, documentation, or a measurement). After one exchange on the same point with no agreement, ask a second reviewer or the project lead to decide.

## 6. Resolving conversations

- **Authors** resolve threads they have addressed, with a reply describing the change.
- **Reviewers** resolve threads they accept, or when they agree the discussion is closed.
- **Blocking threads** are confirmed by the reviewer who raised them before merge.
- Branch protection can require all conversations to be resolved before merge (see [Git Workflow](git-workflow.md#6-code-review-and-approval)).

## 7. Requesting re-review

- Request a new review after changes to logic, security, or design.
- A small fix that the reviewer asked for, such as a rename, can be checked by the reviewer without a full re-review.
- If new commits change the logic after an approval, the approval no longer reflects the code. Ask for re-approval.

## 8. Ready for approval (reviewer checklist)

- [ ] No open `[blocking]` threads
- [ ] CI passes
- [ ] Tests cover the behavior that changed
- [ ] Security-sensitive areas were checked
- [ ] Deployment notes are complete
- [ ] QA test instructions are present, when QA is in scope
- [ ] Non-blocking items are either accepted, dropped, or logged as Backlog follow-ups

Approve with comments when only non-blocking items remain.

## 9. Follow-ups

Accepted improvements that are out of scope go into Backlog as issues, and the PR links to them. Do not leave them as informal promises in a review thread.

## 10. Tools

- Use the project's formatter, linter, and static analysis (for example, `c5:phpcs` or PHP-CS-Fixer for PHP, and ESLint or Prettier for JavaScript). Run them locally before you request review.
- AI-assisted review can find issues early. It does not replace a human approval (see [AI-Assisted Development](ai-assisted-development.md#7-ai-assisted-code-review)).
- Use [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) for sensitive paths when the project wants required reviewers for them.

## Further reading

- [Google: Code review developer guide](https://google.github.io/eng-practices/review/)
- [Phauer: Code review guidelines](https://phauer.com/2018/code-review-guidelines/)
