# Security

## Reporting a vulnerability

Please report security issues **privately**, not as public issues. See the repository's
[SECURITY.md](https://github.com/laveshparyani/Payroll-System/blob/main/.github/SECURITY.md)
and use the [Security tab](https://github.com/laveshparyani/Payroll-System/security) to
**Report a vulnerability**.

## Automated scanning enabled

| Feature | Status |
|---------|:------:|
| Secret scanning | On |
| Push protection (blocks committing secrets) | On |
| Dependabot alerts | On |
| Private vulnerability reporting | On |
| PHP lint CI (syntax check on every push/PR) | On |

> **Note:** GitHub CodeQL does not support PHP, so the PHP lint workflow provides the
> automated code-quality gate in its place.

## Known hardening areas

This app was written as a learning exercise. The following are documented improvement areas
rather than a claim of production security:

- **Password hashing:** store password hashes (for example with `password_hash`) instead of plain text.
- **Parameterised queries everywhere:** some queries build SQL from input; these should use prepared statements consistently to remove SQL-injection risk.
- **Session-based access control:** protect the dashboard pages behind a verified login session.

These are tracked as part of the project's ongoing improvement.
