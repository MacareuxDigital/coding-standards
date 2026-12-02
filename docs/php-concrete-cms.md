# PHP and Concrete CMS

This page covers PHP 8.x code and Concrete CMS v8 and v9 projects, including packages, blocks, single pages, and themes.

When this page and the official Concrete CMS documentation disagree, follow the official documentation for the Concrete version the project runs. Raise the difference with the team so this page can be corrected.

## 1. Version targets

- **Must** check the PHP range and Concrete version in the project's `composer.json` before writing code. Do not use syntax newer than the project's minimum PHP version.
- **Should** use a PHP version that is in active or security support. Check [php.net supported versions](https://www.php.net/supported-versions.php) before upgrading a project.
- **Should** check the Concrete CMS requirements for the exact version you target. For example, Concrete 9.4.x declares `php: ^7.3||^8.0` in its core `composer.json`, so a package that targets 9.4 must still run on PHP 7.3 unless the project drops that support.

## 2. Coding style

- **Must** follow the official Concrete style guideline: PSR-1 and PSR-2 for v8, and PSR-1 and PSR-12 for v9 and later.
- **Should** run the same formatter in your IDE and in CI. Concrete provides `c5:phpcs` (run `./concrete/bin/concrete5 c5:phpcs --help` to check the options for your version). PHP-CS-Fixer is the underlying tool.
- **Should** keep HTML templates indented with 4 spaces, as the official guideline recommends.
- **Should** use the [PHP manual](https://www.php.net/manual/en/index.php) as the first reference for built-in functions and their edge cases (for example, single vs double quoted strings).

## 3. Naming

| Item | Convention | Example |
| --- | --- | --- |
| Classes, interfaces, traits | PascalCase; file name matches class name | `InvoiceExporter` in `InvoiceExporter.php` |
| Methods, properties, local variables | camelCase | `calculateTotal()`, `$dueDate` |
| Constants | UPPER_SNAKE_CASE | `STATUS_PAID` |
| Package handle | `md_` prefix | `md_invoice_tools` |
| Single-page actions | Follow the existing controller | `save_invoice()` in a controller that already uses snake_case |

Notes:

- Block, attribute, and single-page controllers use Concrete's lowercase file layout (for example, `blocks/page_list/controller.php`). Keep that layout; do not rename those files to match PSR-4.
- Single-page action methods in existing Concrete code often use snake_case. Match the file you are editing.
- Use full namespaces. Class aliases such as `Page` or `Block` are deprecated; write `Concrete\Core\Page\Page` instead.

## 4. When to follow Concrete conventions

Use Concrete's own APIs for anything Concrete owns: pages, users, files, permissions, tokens, captcha, mail, attributes, and configuration. Do not build a parallel implementation.

Follow Concrete conventions over generic PHP advice when the two conflict. Examples:

- Concrete's dependency injection container (`$this->app`, `$app->make()`, `$app->build()`) is the expected way to get services.
- Concrete's request object (`$this->request`) is preferred over superglobals such as `$_POST`.
- Concrete templates are plain PHP views. Keep logic in controllers and services, and use element files for repeated markup.

Avoid these deprecated patterns in new code (see the [Deprecated Code Reference](https://documentation.concretecms.org/developers/appendix/deprecated-code-reference-ongoing)):

| Avoid | Use instead |
| --- | --- |
| `Core::make()` or `Loader::db()` in classes you control | Constructor injection, or `$this->app->make()` in controllers |
| `Database::get()` | `$this->app->make(Connection::class)` or `Database::connection()` |
| `$this->post()` and `$this->get()` for request data | `$this->request->request->get()` and `$this->request->query->get()` |
| Class aliases (`use Page;`) | Full namespaces |

## 5. Architecture and responsibilities

- **Controllers** (single page, block, dashboard) validate the request, call a service, set view data, and return. They should stay short.
- **Services** hold business rules. They receive dependencies through their constructor and do not read superglobals.
- **Views and elements** render output. They contain no database calls and little logic.
- **Should** prefer composition over inheritance. Use traits only for small, shared behavior.
- **Should** mark service classes `final` unless the project intends them to be extended.

```php
<?php

namespace Vendor\Package\Invoice;

use Concrete\Core\Database\Connection\Connection;

final class InvoiceRepository
{
    private Connection $db;

    public function __construct(Connection $db)
    {
        $this->db = $db;
    }

    public function countByStatus(string $status): int
    {
        return (int) $this->db->fetchColumn(
            'SELECT COUNT(*) FROM md_invoices WHERE status = ?',
            [$status]
        );
    }
}
```

The example uses typed properties (PHP 7.4+). Use constructor property promotion only when the project's minimum PHP version is 8.0 or later.

Resolve the service through the container rather than calling `new` for classes with dependencies:

```php
$repository = $this->app->make(\Vendor\Package\Invoice\InvoiceRepository::class);
```

## 6. Type declarations

- **Must** declare parameter and return types on new code.
- **Should** type properties and use nullable types (`?Type`) only when null is a valid value.
- **Should** use `declare(strict_types=1);` in new files after the project's test suite passes. It changes how calls from that file coerce types, so test it.
- **Should** avoid `mixed` and untyped arrays for data crossing layers. Prefer a small value object or a typed array shape documented in a docblock.

## 7. Error and exception handling

- **Must** throw exceptions for failures. Do not return `false` for some errors and `null` for others in the same method.
- **Must** catch exceptions only where you can act on them: at a controller, command, or job boundary.
- **Must not** swallow exceptions silently. Log them or rethrow them.
- **Must not** call `die()` or `exit` in application code.
- **Should** use a domain-specific exception class when callers need to handle the case differently.

## 8. Logging

- **Must** use Concrete's logging services. `LoggerFactory::createLogger($channel)` returns a PSR-3 logger, so use one channel per feature.
- **Must not** log passwords, tokens, session IDs, card data, or unnecessary personal data.
- **Should** log identifiers (for example, invoice ID and user ID) and the exception message, not full request bodies.
- **Should** log errors with the exception object so the stack trace is kept.

## 9. Database queries and transactions

- **Must** use placeholders for values. Never concatenate user input into SQL. See [Security](security.md#4-sql-injection).
- **Should** use Concrete's API or the Doctrine DBAL query builder before writing raw SQL.
- **Should** wrap related writes in a transaction. Concrete's DBAL connection exposes `transactional()`, which commits on success and rolls back on exception.

```php
$db->transactional(function ($db) use ($invoiceId, $amount) {
    $db->update('md_invoices', ['status' => 'paid'], ['id' => $invoiceId]);
    $db->insert('md_payments', ['invoice_id' => $invoiceId, 'amount' => $amount]);
});
```

- **Should** avoid queries inside loops. Load the rows you need in one query, or use the Concrete list classes.
- **Should** check the DBAL version in `composer.lock`. Concrete 8.5 and 9.4 use DBAL 2.x; newer Concrete releases may use a different major version, so confirm method names before you copy code.

## 10. Reusable components

- Put repeated template markup in an element file (`View::element()`), not a helper function in the view.
- Move repeated business logic into a service and inject it.
- Only extract a helper after you see the same code three times, or when the second copy would make a bug harder to fix. This matches the DRY guidance in the [Code Review](code-review.md) page.

## 11. Performance

- **Should** measure before optimizing. Check query counts on the page before and after a change.
- **Should** use Concrete's caching API for expensive results that change rarely. Include cache invalidation in the same change.
- **Should** paginate large lists. Do not load all records to display a page of 20.

## 12. Backward compatibility

- **Must** keep public method signatures, block and attribute handles, and database column names stable unless the change is planned.
- **Should** mark a method `@deprecated` with the replacement before removing it, and note the removal in the [CHANGELOG](documentation-standards.md#2-changelog).
- **Should** check packages against the lowest Concrete version they claim to support before release.

## 13. Templates and presentation

- Keep logic out of templates. Assign variables in the controller.
- Escape all output (see [Security](security.md#3-xss-and-output-escaping)).
- Use `<?= ?>` for short output and a single PHP block for several statements.

## Related pages

- [Security](security.md)
- [Testing and QA](testing-qa.md)
- [Code Review](code-review.md)
