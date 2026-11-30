# Documentation Guidelines

Documentation helps the next person understand and operate the software. It should be accurate, short, and kept near the code. Write what people need to do their work, and avoid documentation that repeats the code or goes stale quickly.

## 1. README.md

Every repository **must** have a `README.md` at the root with:

1. **Purpose:** what the project does, in one or two sentences.
2. **Owner and contacts:** the team or person responsible.
3. **Requirements:** PHP, Concrete CMS, Node.js, database, and other versions.
4. **Setup:** how to run the project locally, step by step.
5. **Tests and checks:** the commands to run tests and linters.
6. **Configuration:** the names of required environment variables and where they are described. Never include values.
7. **Deployment:** a pointer to the deployment steps (see section 6).
8. **Branching:** the model the project uses, if it differs from [Git Workflow](git-workflow.md).

Keep it under a few screens. Link to longer documents instead of copying them.

## 2. CHANGELOG

- **Should** keep a `CHANGELOG.md` for packages, libraries, and any project that is released with version numbers.
- **Should** follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/): an `Unreleased` section at the top, then one section per version with the date.
- **Should** group entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, and `Security`.
- **Must** record breaking changes, deprecations, and removals, with the replacement.
- **Should** write entries for users of the software, not for developers. "Invoice export now includes tax" is better than "Refactor InvoiceExporter."

```markdown
## [Unreleased]

### Changed
- Invoice export includes tax columns.

### Removed
- `InvoiceService::legacyExport()`. Use `InvoiceExporter::export()` instead.
```

- **Should not** add an entry for every commit. Add entries for changes users or operators would notice.
- **Must** update the changelog in the release pull request, or in the PR that makes the change if the project does not use a release branch.

## 3. Technical documentation

Use a `docs/` folder in the project for information that does not fit the README: architecture overviews, integration notes, and operational runbooks.

- **Should** describe how things work and why, not what each line does.
- **Should** include diagrams only when they make the structure easier to understand. Keep them in text form (for example, Mermaid) so they can be reviewed.
- **Should** name the Concrete CMS and PHP versions the document describes.
- **Must not** document secrets, internal IP addresses, or customer data.

## 4. API documentation

- **Must** document new APIs with an [OpenAPI](https://spec.openapis.org/oas/latest.html) specification, kept in the repository next to the code.
- **Must** update the specification in the same pull request as the API change.
- **Should** include examples with fake data, the error codes, and the authentication method.
- **Should** publish the rendered documentation to the team, not to the public, unless the API is public.
- Existing projects that use ApiDocJS may keep it. Do not migrate only for documentation.

For API design rules, see [API Design](api-design.md).

## 5. Architecture decisions

For a decision that is hard to reverse or affects several parts of a project, write a short Architecture Decision Record (ADR).

- **Should** store ADRs in `docs/decisions/` as `NNNN-short-title.md`, numbered in order.
- **Should** include four parts: **Context** (the problem), **Decision** (what we chose), **Alternatives** (what we rejected and why), and **Consequences** (what becomes easier or harder).
- **Should** mark each ADR with a status: `Proposed`, `Accepted`, or `Superseded by NNNN`.
- **Should not** write an ADR for routine choices such as naming a variable or picking a helper function.

```markdown
# 0003 Use cursor pagination for invoice lists

Status: Accepted

## Context
Invoice lists grew beyond 100,000 rows. Offset pagination slowed down after page 500.

## Decision
Use cursor pagination for `/api/v1/invoices`.

## Alternatives
- Offset pagination: simple, but slow for large offsets.

## Consequences
- Clients cannot jump to an arbitrary page.
```

## 6. Setup and deployment instructions

- **Must** document setup in the README or in `docs/setup.md`, and test the steps on a clean machine or a fresh clone when the project changes.
- **Must** document deployment steps in the README or `docs/deployment.md`: the branch or tag to deploy, the commands or pipeline to run, migration steps, cache clearing, and the post-deployment check.
- **Must** list required environment variables by name, with a description of each. Never include the values.
- **Should** include the rollback steps (see [Git Workflow](git-workflow.md#8-rollback)).
- **Should** keep setup steps current. If a step fails for a new team member, fix the document in the same change.

## 7. When documentation is not required

Do not require documentation changes for every change. You do not need to update documentation for:

- typo fixes and wording changes in code comments;
- refactoring with no change in behavior or configuration;
- bug fixes that do not change how the software is used or configured;
- internal changes that are covered by the existing documentation.

Update documentation in the same pull request when the change affects:

- how users or operators use the software;
- configuration, environment variables, or deployment steps;
- a public or shared API;
- a supported version of PHP, Concrete CMS, or another dependency;
- a decision that future developers need to understand.

## Related pages

- [API Design](api-design.md)
- [Git Workflow](git-workflow.md)
- [Code Review](code-review.md)
