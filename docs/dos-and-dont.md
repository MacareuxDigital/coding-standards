# Quick Reference: Do's and Don'ts

A short daily checklist. Each item links to the page that explains it.

## Coding

Details: [PHP / Concrete CMS](php-concrete-cms.md)

- **Do** use Concrete's APIs and services for pages, users, files, and permissions.
- **Do** inject dependencies through the constructor or `$this->app->make()`.
- **Do** declare parameter and return types on new code.
- **Don't** use `Core::`, `Loader::`, `Database::get()`, or class aliases in new code.
- **Don't** call `die()` or `exit` in application code. Throw an exception.

```php
// Don't
$db = \Database::get();

// Do
public function __construct(Connection $db) { $this->db = $db; }
```

## Refactoring

- **Do** keep refactoring in its own pull request, separate from behavior changes.
- **Do** keep existing tests green before and after a refactor.
- **Don't** rename or remove public methods, block handles, or database columns without a plan.
- **Don't** make breaking changes without team confirmation.

## Testing

Details: [Testing and QA](testing-qa.md)

- **Do** self-test your change in development before you request review.
- **Do** write a test that fails without your fix for every bug you fix.
- **Do** write down what you did not test.
- **Don't** claim a test passed unless you ran it.

## Git

Details: [Git Workflow](git-workflow.md)

- **Do** branch from the correct base and use the `feature/`, `fix/`, or `hotfix/` prefix with the Backlog key.
- **Do** commit related changes together, with a clear message.
- **Do** review `git diff --staged` before each commit.
- **Don't** commit directly to `main` or `staging`.
- **Don't** commit `.env` files, credentials, dumps, or generated files.
- **Don't** force-push to a branch someone else is reviewing.

## Pull Requests

Details: [Git Workflow, section 5](git-workflow.md#5-pull-requests)

- **Do** put the Backlog link, test steps, and deployment notes near the top.
- **Do** keep the PR focused on one change.
- **Don't** open a PR with failing checks unless the reason is documented and accepted.
- **Don't** tick a testing checkbox you did not complete.

## Code Reviews

Details: [Code Review](code-review.md)

- **Do** label comments as `[blocking]`, `[suggestion]`, `[question]`, or `[nit]`.
- **Do** explain the risk, not only the change.
- **Don't** resolve a thread without reading the reply.
- **Don't** use review comments to judge a person.

## Security

Details: [Security](security.md)

- **Do** check authorization on the server for every action.
- **Do** use a token for every state-changing request.
- **Do** use placeholders for values in SQL.

```php
// Don't
$db->fetchAll("SELECT cID FROM Pages WHERE uID = $uID");

// Do
$db->fetchAll('SELECT cID FROM Pages WHERE uID = ?', [(int) $uID]);
```

- **Do** escape output for its context: `h()` in templates.
- **Don't** use `v-html` or `innerHTML` with user-influenced data.
- **Don't** store passwords reversibly or use `helper/encryption` in new code.
- **Don't** put secrets in code, logs, tickets, or AI prompts.
- **Don't** store backups or PHP files where the web server can run them.

## AI-Generated Code

Details: [AI-Assisted Development](ai-assisted-development.md)

- **Do** read and understand every line before you commit it.
- **Do** check that every method, config key, and package exists in your project's version.
- **Do** run the tests and test the feature yourself.
- **Don't** paste secrets, customer data, or private URLs into a prompt.
- **Don't** accept unrelated refactoring or new dependencies without review.
- **Don't** describe AI-generated code as tested if you did not test it.
