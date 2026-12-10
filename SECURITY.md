# Security policy

This applies to every repository of the `javanix-portal` organization that has no `SECURITY.md` of its own.

## Reporting a vulnerability

Please do not open a public issue. Use **private vulnerability reporting**: on the page of the affected repository open
*Security* > *Report a vulnerability*. Include what is affected (repository, version or commit), steps to reproduce and the
impact you see.

This is a personal project run by one maintainer. I aim to answer within a week and to fix a confirmed problem as soon as I
can; there is no bug bounty and no support SLA.

## Scope

- Supported: the `main` branch and the latest release of each repository (apps, shared libraries, charts, `@javanix-portal/widgets`).
- Leaked credentials: if you find a secret in a repository, report it the same way; it will be revoked, not only removed.
- Out of scope: findings that need a local environment of the reporter (the k3d setup runs on plain HTTP on purpose, with
  development secrets) and issues in third-party dependencies that have no fix upstream.
