# References

External resources the team uses. Check the date and version on each resource before you rely on it.

## Concrete CMS

- [Concrete CMS developer documentation](https://documentation.concretecms.org/developers): the primary reference for APIs, packages, blocks, and themes.
- [Coding style guidelines](https://documentation.concretecms.org/developers/appendix/coding-style-guidelines): the official PHP, HTML, JavaScript, and CSS style rules.
- [Deprecated code reference](https://documentation.concretecms.org/developers/appendix/deprecated-code-reference-ongoing): use it to find modern replacements for old APIs.
- [Security overview](https://documentation.concretecms.org/developers/security): the entry point for the security guides, including CSRF, XSS, SQL injection, and uploads.
- [Clean Code PHP](https://github.com/jupeter/clean-code-php): general PHP guidance that applies well to Concrete code. Concrete's own guidelines take precedence where they differ.

## PHP

- [PHP supported versions](https://www.php.net/supported-versions.php): check which PHP releases still receive security fixes.
- [PSR-12: Extended coding style](https://www.php-fig.org/psr/psr-12/): the coding style used by Concrete 9 and later.
- [PHP: The Right Way](https://phptherightway.com/): a quick reference to current PHP practice.
- [PHP-CS-Fixer](https://cs.symfony.com/): the formatter behind Concrete's `c5:phpcs` command.
- [Carbon](https://carbon.nesbot.com/docs/): date and time handling.

## Database

- [Doctrine DBAL](https://www.doctrine-project.org/projects/dbal.html): the database abstraction layer that Concrete builds on. Check the version your project uses, because the method names differ between major versions.

## Frontend

- [Vue.js guide](https://vuejs.org/guide/introduction.html): the official Vue 3 guide, including Single-File Components and the Composition API.
- [Vue.js style guide](https://vuejs.org/style-guide/): component naming and template conventions.
- [Tailwind CSS documentation](https://tailwindcss.com/docs): utility classes and installation for each build tool.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/): the accessibility standard our interfaces should meet.

## API

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html): the standard format for documenting HTTP APIs.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the definitive reference for methods and status codes.

## Security

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): focused guidance for input validation, authentication, file uploads, and more.

## Versioning and changelogs

- [Semantic Versioning](https://semver.org/): version number rules.
- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/): changelog format and principles.

## GitHub and Git

- [Git flow cheat sheet (English)](https://danielkummer.github.io/git-flow-cheatsheet/index.html)
- [Atlassian: comparing workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
- [GitHub: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

## Code review

- [Google: Code review developer guide](https://google.github.io/eng-practices/review/)
- [Phauer: Code review guidelines](https://phauer.com/2018/code-review-guidelines/)

## Documentation

- [Docsify documentation](https://docsify.js.org/): the tool this handbook uses. Check its docs before changing `index.html` or the sidebar.
