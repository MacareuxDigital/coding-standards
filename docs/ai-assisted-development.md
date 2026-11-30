# AI-Assisted Development

This page sets expectations for using AI coding assistants, such as Cursor, Junie, Claude Code, and Codex, on Macareux Digital projects. It is tool-neutral. Tool-specific settings belong in each project's repository and are reviewed like any other file.

## Core principle

AI-generated code must meet the same quality, security, and testing standards as code written by hand. The person who opens the pull request is responsible for the change, whichever tool produced it.

## 1. Appropriate uses

Good uses:

- drafting boilerplate that follows an existing pattern in the project;
- writing a first set of tests for code you understand;
- explaining unfamiliar code or a stack trace;
- finding where a behavior is implemented;
- summarizing a diff or drafting a PR description, which you then check;
- drafting documentation from code you have reviewed;
- suggesting a fix for a specific, reproducible bug.

Uses that need extra care or team agreement:

- code that handles authentication, authorization, payments, or personal data;
- database migrations on shared data;
- architecture changes, new frameworks, or new dependencies;
- large refactors across many files;
- anything that touches production configuration or secrets.

## 2. Understanding AI-generated code

- **Must** read every line before you commit it. If you cannot explain a line, do not commit it.
- **Must** understand what the change does at runtime, not only that it looks right.
- **Should** ask the tool to explain the change, then check the explanation against the code.
- **Must not** keep code you do not understand because it passes the tests.

## 3. Context and data protection

- **Must not** paste secrets into a prompt: passwords, API keys, tokens, private keys, connection strings, or `.env` contents.
- **Must not** paste customer data, personal data, or production records. Use invented or anonymized examples.
- **Must not** share private URLs, unreleased client content, or internal incident details unless the tool is approved for that content.
- **Should** give the tool only the files it needs. Exclude secret files from its context with the tool's ignore settings and `.gitignore`.
- **Should** check which AI tools and account types the company has approved, and use only those for project code. Confirm this with the project lead, because approved tools and data policies change.

## 4. Reviewing changes before commit

Review the diff yourself before you commit:

- [ ] Every changed file is one you intended to change.
- [ ] No unrelated formatting, renames, or refactoring.
- [ ] No new dependencies, or a dependency that the team has agreed to.
- [ ] No generated logs, test output, temporary files, or secret files.
- [ ] No hard-coded values that should be configuration.
- [ ] Error handling and edge cases are handled, not just the happy path.
- [ ] Security-sensitive code was checked against the [Security](security.md) page.

## 5. Testing AI-generated changes

- **Must** run the project's tests and linters.
- **Must** test the feature yourself in a development environment, including a failure case.
- **Should** check that new tests fail without the change. A test that passes on broken code proves nothing.
- **Should** check that the tests assert behavior and do not simply copy the implementation.

## 6. Maintaining architecture and scope

- **Should** tell the tool which patterns to follow, and point to an existing file as the example.
- **Must not** let the tool restructure code outside the task. Ask for a separate change for cleanup.
- **Should** keep each AI-assisted change small enough to review in one sitting.
- **Should** follow the layering in the [PHP / Concrete CMS](php-concrete-cms.md) and [Frontend](frontend.md) pages. Generated code often puts business logic in controllers or templates. Move it.

## 7. AI-assisted code review

AI review is a useful first pass. It can find missing null checks, unescaped output, and obvious SQL issues.

- **Should** use AI review before requesting human review, to catch obvious issues early.
- **Must not** treat an AI review as approval. A human reviewer makes the decision (see [Code Review](code-review.md)).
- **Should** verify each AI finding before acting on it. Some findings are wrong.
- **Should** mention in the PR if AI review found and fixed a blocking issue, so reviewers can focus on the rest.

## 8. Project rules and AGENTS.md

Many tools read project instruction files. Use them for stable project facts, not personal preferences.

- **Should** keep an `AGENTS.md` at the repository root with: the project purpose, how to run tests and linters, the supported PHP and Concrete versions, directory conventions, and what the assistant must not change (for example, generated files or the database schema without a migration).
- **Should** keep other tool-specific rule files (such as `.cursor/rules`) short, and point them to `AGENTS.md` where possible, so each project has one source of truth.
- **Must not** put secrets, customer data, or personal preferences in shared instruction files.
- **Should** review instruction-file changes in pull requests like code.

## 9. Reusable agent skills

Some tools support reusable skills: task instructions that an assistant loads when a task matches (for example, "create a Concrete block" or "write an API endpoint test").

- **Should** store shared skills in the repository, or in a team location, after review.
- **Must** review a skill before you use it. A skill can tell an assistant to run commands or change files.
- **Must not** include secrets or customer data in a skill.
- **Should** keep a skill to one task, and update it when the standard it describes changes.

## 10. Avoiding hallucinated APIs and dependencies

AI tools sometimes invent methods, configuration keys, package names, or versions.

- **Must** check that every Concrete CMS, Doctrine, or Vue method exists in the version the project uses. Use the official documentation or the source code in `vendor/` or the Concrete repository.
- **Must** check that a package exists on its registry, is maintained, and has a license the project accepts, before adding it.
- **Must not** add a dependency without the team agreeing to it.
- **Should** run the code. A method that does not exist fails at runtime or in static analysis.

## 11. Accountability

- The author of a pull request is responsible for every line in it, including AI-generated lines.
- **Should** mention in the PR description when AI assistance produced a significant part of the change, so reviewers know where to look.
- **Must not** describe a test as run, or a check as passed, unless you ran it.
- **Must** tell the reviewer if you do not understand a part of the change. A question is better than an unreviewed commit.

## Related pages

- [Security](security.md)
- [Code Review](code-review.md)
- [Testing and QA](testing-qa.md)
- [Quick Reference](dos-and-dont.md#ai-generated-code)
