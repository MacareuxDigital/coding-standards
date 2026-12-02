# Security

Security is part of every change. This page gives practical rules for Concrete CMS and PHP projects, with examples from the official Concrete CMS documentation. Use it as a reference while coding, and as a checklist during review.

Never put real credentials, API keys, private keys, or customer data in code, documentation, tickets, or AI prompts. Use placeholder names such as `DB_PASSWORD` in examples.

## 1. Validation, parameterization, and escaping are different jobs

Developers often mix these up. Each one protects against a different problem.

| Technique | Where | Purpose | Example |
| --- | --- | --- | --- |
| **Validation** | When data enters the system | Check that data is the right type, format, range, and business rule | An invoice amount is a positive decimal under the limit |
| **Parameterization** | When data is sent to the database | Keep data separate from SQL so it cannot change the query | `WHERE id = ?` with `[$id]` |
| **Escaping** | When data is written into HTML, attributes, JavaScript, or URLs | Make the data display as text in that context | `h($name)` in a template |

Rules:

- **Must** validate input on the server, even when the browser validates it too.
- **Must** use parameters for every value in SQL. Validation does not replace parameterization.
- **Must** escape output for its context. Escaping does not make stored data safe to use in SQL.
- **Should** store data as received, validated, and escape on output. Concrete's own guidance follows this model.

## 2. Authentication and authorization

- **Must** check authorization on the server for every action that reads or changes data. Hiding a button is not authorization.
- **Must** check that the current user may access the specific object, not only the type of object. Sequential IDs make it easy to try other IDs (insecure direct object reference).
- **Should** use Concrete's permission system (page, file, and task permissions) rather than custom user-ID checks where Concrete provides one.
- **Must not** trust IDs, roles, or prices sent from the browser. Look them up on the server.

## 3. XSS and output escaping

The core rule from the [official guidance](https://documentation.concretecms.org/developers/security/protecting-against-xss-with-output-sanitization) is to not trust input from visitors.

- **Must** escape values you print. In Concrete, use `h()` or the text helper:

```php
<?php
// controller
$this->set('query', h($this->request->query->get('query')));
```

```php
<!-- view -->
<h1>Search results</h1>
<p>You searched for: "<?= $query ?>"</p>
```

Escape again only if you have not already done so. Escaping the same value twice shows the wrong text.

- **Must** use `displaySanitized` when you show attributes that users can edit, such as profile biographies:

```php
print $userInfo->getAttribute('bio', 'displaySanitized');
```

- **Must not** use `v-html` in Vue, or `innerHTML` in JavaScript, with data that a user can influence unless it has been sanitized with a reviewed sanitizer.
- **Must** encode values placed into a `<script>` block or a `data-` attribute. Prefer passing data through an endpoint or a `data-` attribute that is escaped with `h()`.
- **Should** set a Content Security Policy for public sites when the project can support it. Test it before enabling it.

## 4. SQL injection

Concrete's [guidance](https://documentation.concretecms.org/developers/security/guarding-against-sql-injection) recommends the Concrete API first, then placeholders when raw SQL is necessary.

**Do not** build SQL with string interpolation:

```php
// Vulnerable
$rows = $db->fetchAll("SELECT cID FROM Pages WHERE uID = {$this->request->request->get('uID')}");
```

**Do** use the API when it exists:

```php
$list = new \Concrete\Core\Page\PageList();
$list->filterByUserID((int) $userID);
$results = $list->getResults();
```

**Do** use placeholders when you must write SQL:

```php
$uID = (int) $this->request->request->get('uID');
$rows = $db->fetchAll('SELECT cID FROM Pages WHERE uID = ?', [$uID]);
$pageIds = array_column($rows, 'cID');
```

Notes:

- Placeholders work for values only. They cannot be used for table names, column names, or `ORDER BY` direction. For those, use an allowlist:

```php
$allowedSort = ['created_at' => 'created_at', 'title' => 'title'];
$sort = $allowedSort[$requestedSort] ?? 'created_at';
```

- Concrete's developer docs show the older `GetCol()` style in some examples. Use `fetchAll()`, `fetchColumn()`, or `executeQuery()` with placeholders, and check the method name for your DBAL version.

## 5. CSRF protection

Every form, AJAX call, and action that changes data needs a token. Concrete's token library is the standard. See the [official CSRF guide](https://documentation.concretecms.org/developers/security/protecting-against-csrf-with-token-validation).

```php
<!-- view -->
<form method="post" action="<?= $view->action('change_password') ?>">
    <?= Core::make('token')->generate('perform_change_password') ?>
    <input type="password" name="new_password" />
    <button type="submit">Change password</button>
</form>
```

```php
// single page controller
public function change_password()
{
    if (!$this->app->make('token')->validate('perform_change_password')) {
        // Reject the request. Do not perform the action.
        return;
    }
    // Validate and perform the action here.
}
```

- **Must** validate the token before any state change.
- **Must** use `POST` for changes. A state-changing `GET` can be triggered from another site.
- Dashboard pages that extend `DashboardPageController` expose the token service as `$this->token` in the controller and `$token` in the view.
- When a token is missing or invalid, reject the request without revealing details. Reload guidance is fine for expired tokens.

## 6. File uploads

Follow the [official validation guidance](https://documentation.concretecms.org/developers/security/validating-file-uploads), and add these project rules:

- **Must** check that the file is an uploaded file and that the content is the type you expect. Use Concrete's file validation service:

```php
$file = $this->request->files->get('avatar'); // check this against your Concrete version
if ($file === null || !$file->isValid()) {
    // Handle the error.
    return;
}

$validator = $this->app->make('helper/validation/file');
if (!$validator->image($file->getPathname()) || !$validator->extension($file->getClientOriginalName())) {
    // Reject the upload.
    return;
}
```

- **Must** limit file size in the application, not only in the browser or `php.ini`.
- **Must** keep uploads out of PHP execution. Store them in Concrete's File Manager or in a directory the web server will not run as code.
- **Should** rename uploaded files on save. Do not use the client's file name as the path.
- **Should** re-encode user-submitted images with an image library to remove embedded data.
- **Must not** serve uploaded files from a path where PHP runs. Example Nginx rule (adjust the paths to your project):

```nginx
location ~* ^/application/files/.*\.(php|phtml|phar)$ {
    deny all;
}
```

## 7. Captcha and anti-spam

Concrete routes public forms through its anti-spam layer and supports captcha. For custom forms, follow the [official guide](https://documentation.concretecms.org/developers/security/anti-spam-and-captcha):

```php
$captcha = $this->app->make('captcha');
if (!$captcha->check()) {
    $this->error->add(t('The captcha was not correct.'));
    return;
}
```

- **Should** add captcha or anti-spam checks to every public form that stores data or sends email.
- **Must not** treat a captcha as an authorization check.

## 8. Passwords and encryption

- **Must** store passwords only as hashes. Use Concrete's password hasher for custom accounts:

```php
$hasher = $this->app->make(\Concrete\Core\Encryption\PasswordHasher::class);
$stored = $hasher->hashPassword($plainPassword);
$isValid = $hasher->checkPassword($inputPassword, $stored);
```

- **Must not** encrypt passwords with a reversible method.
- **Must not** use `helper/encryption` in new code. Concrete's documentation says it is removed in 9.2 and later, and it depends on `mcrypt`, which may be missing. If the value is missing, the helper may return it unencrypted.
- **Should** use a reviewed library for reversible encryption of stored secrets, such as PHP's `sodium` extension, with keys held outside the database.

## 9. Secrets and credentials

- **Must not** commit secrets to Git, including in history, examples, screenshots, or test fixtures.
- **Must** keep local configuration files, such as `application/config/database.php`, out of Git.
- **Should** load secrets from environment variables or a secret manager. Document only the variable names in the README.
- **Must** rotate a secret if it appears in Git, a log, a ticket, or a chat, and remove it from the place it was exposed.
- **Should** use GitHub Actions secrets with environment protection for deployments. Grant workflows only the permissions they need (see [GitHub's security hardening guide](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)).
- **Should** pin third-party GitHub Actions to a full commit SHA.

## 10. Logging and sensitive data

- **Must not** log passwords, tokens, session identifiers, card numbers, or full personal records.
- **Should** log what happened and which ID was involved, so the event can be traced.
- **Should** store logs outside the public web root and restrict who can read them.
- **Should** set a retention period for logs that contain any personal data.

## 11. Environment and secure deployment

- **Must** turn off `display_errors` in production. Log errors to a non-public location.
- **Must** use HTTPS for all public and administrative traffic.
- **Must** turn off Concrete's debug or development settings in production (check the setting name for your version).
- **Should** set file permissions to the minimum needed: `644` for files and `755` for directories as a baseline. Grant write access only to the directories Concrete requires, such as the file storage and cache directories. Do not use `777`.
- **Must not** put `phpinfo()` or other diagnostic scripts in the web root.
- **Must not** run PHP-FPM or the web server as `root`. Use a dedicated, restricted user.
- **Must not** keep backups, dumps, or test scripts in the web root, even with a changed extension. A file such as `index.php.bak` or `20250625_index.php` can still run.
- **Should** block direct access to `.git`, `.env`, and dotfiles at the web server.

## 12. Least privilege

- **Must** give the application's database user only the privileges it needs at runtime. Use a separate account for migrations and administration.
- **Must** enable multi-factor authentication for GitHub, AWS, Cloudflare, and hosting accounts.
- **Should** give each person access only to the environments and repositories their work needs.
- **Should** remove access when someone leaves the project.
- **Should** use an IAM role instead of long-lived keys for AWS workloads.

## 13. Dependencies

- **Should** run `composer audit` and `npm audit` (or the equivalent) in CI, and review the results.
- **Should** enable Dependabot alerts or a similar tool for each repository.
- **Should** apply Concrete CMS security releases promptly. Check the [Concrete security overview](https://documentation.concretecms.org/developers/security) for current guidance.
- **Must not** add a dependency with no maintenance history, a very low download count, or an unclear license without team review.

## 14. Backup and recovery

- **Must** back up the database and uploaded files, separately from the code repository.
- **Must** store backups outside the web root and encrypt them when they leave the server.
- **Should** keep backups in more than one location (for example, a second region or account).
- **Must** test a restore on a schedule the team agrees, and record the result.
- **Should** define how long backups are kept and who can access them.

## 15. Security checklist for pull requests

- [ ] Every new action checks authorization on the server
- [ ] Every new form or state-changing request validates a token
- [ ] Every value in SQL is a parameter, or an allowlisted identifier
- [ ] Output is escaped for its context
- [ ] Uploads are validated, renamed, size-limited, and not executable
- [ ] No secrets, credentials, or personal data in the diff, logs, or test data
- [ ] New dependencies were reviewed
- [ ] Logs do not contain sensitive values

## Reporting a vulnerability

If you find a security problem, tell the project lead privately. Do not describe the exploit in a public Backlog issue, a PR comment, or a chat channel that many people can read.

## Further reading

- [Concrete CMS security overview](https://documentation.concretecms.org/developers/security)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [GitHub: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
