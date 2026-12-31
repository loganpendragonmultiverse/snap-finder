# Changelog

## 1.1.4 - 2026-12-30

- Refresh the Laravel and Symfony dependency locks, frontend build tools and workflow dependencies.
- Retain the self-hosted directory, account and moderation behavior. Existing installations should back up operator data, install the locked dependencies and rebuild frontend assets.

Use PHP 8.3 or later. The release contains a built frontend and does not include an operator database, environment file or credentials.

## 1.1.3 - 2026-11-16

- Update locked Laravel and Symfony dependencies to patched versions. Composer audit reports no advisories.

## 1.1.2 — 2026-10-27

- Update the locked Node build dependency follow-redirects to 1.16.1, addressing two high-severity advisories.
- Require PHP 8.3 to match the locked dependencies and tested runtime.
- Explain the decision to open-source this former Forge lab and clarify the introduction; application behavior and the as-is release scope are unchanged.

## 1.1.1 — 2026-10-17

- Preserve empty runtime directory markers in the source archive while rejecting logs, databases and private configuration.

## 1.1.0 — 2026-10-17

- Standalone open-source release with installation and deployment documentation.
- No production accounts, content, credentials, analytics or Forge integrations in distribution.
- Gold: released as-is; future maintenance and features are discretionary.
