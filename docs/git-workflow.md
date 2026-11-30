# Git Workflow

This page describes how work moves from a Backlog issue to production. It defines a default model based on git-flow. Projects may use a simpler flow, but they must document the difference in their README.

![Git workflow diagram](_media/git-workflow.png)

## 1. Repository and branch naming

### Repository names

- **Must** use lowercase words separated by hyphens, for example `project-deployer`.
- **Should** match the Backlog project name where practical.

### Branch names

| Branch | Purpose | Created from | Merged into |
| --- | --- | --- | --- |
| `main` | Production code | - | - |
| `staging` | Staging environment (when the project has one) | - | - |
| `develop` | Development environment and integration | - | - |
| `release/x.y.z` | Stable release preparation | `main` or the previous release branch | `main` (then tag) |
| `upgrade/x.y.z` | Concrete CMS upgrade | `main` | `main` |
| `feature/PROJ-123-short-description` | New functionality | `main` or the latest `release/*` | Upcoming `release/*` (or `develop` if the project has no release branch) |
| `fix/PROJ-123-short-description` | Bug fix | `main` or the latest `release/*` | Upcoming `release/*` |
| `hotfix/PROJ-123-short-description` | Urgent production fix | `main` | `main`, then back into `develop` |

Rules:

- **Must** use one of the prefixes `feature/`, `fix/`, `hotfix/`, `release/`, or `upgrade/`.
- **Should** include the Backlog key (for example, `PROJ-123`) and a short kebab-case description.
- **Must not** commit directly to `main` or `staging`. Changes arrive through a pull request.
- **Should** treat `develop` as protected too. Use a pull request unless the project documents a different rule.

> **Note:** Earlier versions of this handbook used `master` for production. Projects that still use `master` should keep that name and document it in their README.

### Epic branches

For a larger feature split into several tasks, create a `feature/PROJ-100-epic-name` branch. Create sub-task branches from it (`feature/PROJ-101-...`) and open pull requests into the epic branch. Merge the epic branch into the release branch when the whole feature is ready.

## 2. Standard flow

```text
Backlog issue -> feature/fix branch -> develop (self-test) -> pull request
  -> code review -> QA -> fixes and retest -> approval
  -> client test (when applicable) -> release/x.y.z -> staging -> main -> tag
```

### Feature and fix work

1. Update your local `main` (or the latest release branch): `git fetch origin` then `git switch main && git pull --ff-only`.
2. Create the branch: `git switch -c feature/PROJ-123-short-description`.
3. Make small commits. Run tests and linters before each commit.
4. Push your branch: `git push -u origin feature/PROJ-123-short-description`.
5. Deploy the branch to `develop` through the project's normal process, or let CI deploy it, and self-test (see [Testing and QA](testing-qa.md)).
6. Open a pull request into the target branch (see section 5).

**Should not** merge your branch into `develop` locally and push. Use a pull request so the review and CI checks apply. If the project allows direct merges to `develop`, the README must say so.

### Hotfixes

1. Branch from `main`: `git switch -c hotfix/PROJ-456-short-description`.
2. Keep the fix minimal. Do not include unrelated refactoring.
3. Test on `staging` if the project has one, or on the nearest environment that matches production.
4. Open a pull request into `main` and get the review required for production changes.
5. After release, merge `main` back into `develop` (or open a pull request) so the fix is not lost.

### Release preparation

1. Create `release/x.y.z` from `main` or the previous release branch.
2. Merge the approved feature and fix pull requests into the release branch.
3. Update `CHANGELOG.md` (see [Documentation Guidelines](documentation-standards.md#2-changelog)).
4. Deploy the release branch to `staging` and run release verification (see [Testing and QA](testing-qa.md#7-release-verification)).
5. Open a pull request from `release/x.y.z` into `main`.
6. After merging, create an annotated tag: `git tag -a vx.y.z -m "Release x.y.z"` and push it with `git push origin vx.y.z`.

Use [semantic versioning](https://semver.org/).

### Concrete CMS upgrades

- Work on `upgrade/x.y.z`, created from `main`.
- Treat it like a release branch. Change the Concrete version, run database updates, and test the full site.
- **Should** keep Concrete core updates and project changes in separate commits so they are easy to review.
- Check the [Concrete CMS upgrade notes](https://documentation.concretecms.org/) for the target version before you start.

## 3. Commit messages

- **Should** write the summary in the imperative mood, under 72 characters.
- **Should** start with the Backlog key when there is one.
- **Should** explain why in the body when the reason is not obvious.

```text
PROJ-123 Validate invoice due date before saving

Due dates earlier than the issue date were accepted and broke the
export report. Reject them in InvoiceService and add a test.
```

- **Must not** commit generated files, logs, `.env` files, or credentials.
- **Should** commit related changes together and avoid mixing refactoring with behavior changes.

## 4. Responsibilities

| Role | Responsibility |
| --- | --- |
| Developer (author) | Implements the change, self-tests, writes the PR description, responds to review |
| Reviewer | Reviews code quality and risk, asks for changes, approves when the PR is ready |
| QA engineer | Tests the change on `develop` or `staging`, reports defects with steps, confirms the fix |
| Project lead | Decides release scope, approves production release, owns client communication |

## 5. Pull requests

### Before you open a PR

- **Must** run the project's tests and linters locally or confirm CI passed.
- **Must** self-test the change and state what you tested.
- **Should** keep the PR small enough to review in one sitting. Split unrelated work.
- **Must not** open a PR with failing checks unless the failure is documented and accepted by the reviewer.

### PR description

Put the information reviewers and QA need near the top. Use this template:

```markdown
## Summary
One or two sentences on what changed and why.

## Links
- Backlog: PROJ-123
- Design or spec: (link or "none")

## How to test
1. Environment: develop
2. Steps
3. Expected result

## Deployment notes
- Database migration: yes/no
- Configuration or environment variables: none / list names only, never values
- Concrete version change: no / yes (version)

## Testing done
- [ ] Unit tests added or updated
- [ ] Self-tested on develop
- [ ] Not tested: (say what and why)

## Risk
Low / Medium / High, and what could break.
```

- **Must** write "Not tested" for anything you did not test. Do not tick a box you did not complete.
- **Should** keep the template short. Delete sections that do not apply rather than writing "N/A" throughout.

## 6. Code review and approval

- **Must** get the approvals the target branch requires before merge (see [Code Review](code-review.md)).
- **Must** resolve every blocking comment before merge. Authors should resolve threads they have addressed; reviewers resolve threads they accept.
- **Should** request re-review after significant changes rather than merging with unreviewed commits.
- **Should** use squash merge or rebase merge when the project requires a linear history.

Branch protection on `main`, `staging`, and `develop` is recommended. The settings in [GitHub's protected branch documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) include required reviews, required status checks, and required conversation resolution.

## 7. Deployment

| Environment | Branch | Who deploys | Gate |
| --- | --- | --- | --- |
| Development | `develop` or feature branch | Developer or CI | Self-test |
| Staging | `staging` or `release/*` | Developer or CI, per project | QA sign-off |
| Production | `main` | Approved release owner | Approval and release verification |

- **Must** deploy to production only from a tagged or approved `main` commit.
- **Must not** deploy production directly from a feature branch.
- **Should** record deployment time, version, and who deployed in the release notes or Backlog issue.

## 8. Rollback

Before a production release, confirm how you would roll back.

1. **Preferred:** redeploy the previous tagged version.
2. **If the change is in a single PR:** revert the merge commit with `git revert -m 1 <merge-commit>` and release again.
3. **Database changes:** a rollback of code is only safe if the migration is backward compatible with the previous version. Write migrations so the old code still works, or document a tested down step.
4. **Concrete CMS upgrades:** keep a database backup and the previous code release before running the upgrade.
5. Verify the rollback with the same smoke test used for release verification.

## 9. Tips

- Review your own diff before you push (`git diff --staged`).
- Commit often on your own branch. Rewrite history on feature branches only before review, not after.
- Do not force-push to a branch someone else is reviewing.
- Use `git push -u origin <branch>` to avoid pushing to the wrong branch.

## Further reading

- [Git flow cheat sheet (English)](https://danielkummer.github.io/git-flow-cheatsheet/index.html)
- [Atlassian: comparing workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
- [Semantic Versioning](https://semver.org/)
