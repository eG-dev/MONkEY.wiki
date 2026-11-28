# POCKET MONkEY

![POCKET MONkEY logo](https://raw.githubusercontent.com/wiki/eG-dev/MONkEY/assets/monkey-face.png)

POCKET MONkEY records children's pocket money and savings without holding or
transferring money. Track signed opening balances, deposits, withdrawals and
monthly allowances in one shared instance, in German or English.

Managers manage users and financial data. Members can read assigned active accounts;
accounts are shared resources, not private to individual members. Amounts use exact two-decimal arithmetic.
Currency is a display unit, not a currency-conversion service.

## For Users

* [Accounts and Transactions](https://github.com/eG-dev/MONkEY/wiki/Accounts-and-Transactions): shared accounts, opening balances, deposits, withdrawals, images and history.
* [Monthly Allowances](https://github.com/eG-dev/MONkEY/wiki/Monthly-Allowances): next-month settings, automatic credits, catch-up and failure status.
* [Users and Access](https://github.com/eG-dev/MONkEY/wiki/Users-and-Access): roles, user administration, passwords, sessions and personal preferences.

## For Operators

Install and look after a POCKET MONkEY instance:

* [Getting Started](https://github.com/eG-dev/MONkEY/wiki/Getting-Started): install a published image and create the first Manager.
* [Configuration](https://github.com/eG-dev/MONkEY/wiki/Configuration): environment variables, persistent storage and HTTPS.
* [Release Deployment Quick Reference](https://github.com/eG-dev/MONkEY/wiki/Release-Deployment): short instructions for an extracted release bundle.
* [Backup, Restore and Upgrades](https://github.com/eG-dev/MONkEY/wiki/Backup-Restore-and-Upgrades): complete backups, financial snapshots, upgrades and recovery.
* [Troubleshooting](https://github.com/eG-dev/MONkEY/wiki/Troubleshooting): logs, readiness, HTTPS, access and storage diagnostics.
* [Release notes and deployment assets](https://github.com/eG-dev/MONkEY/releases): choose an exact published version.

## For Contributors

* [Development and Testing](https://github.com/eG-dev/MONkEY/wiki/Development-and-Testing): local setup, locked builds, real-image tests and failure diagnostics.
* [Translation Contributions](https://github.com/eG-dev/MONkEY/wiki/Translation-Contributions): catalog changes, language registration, completeness and layout review.
* [Technical guide](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/docs/development.md): detailed development, recovery and operational procedures.

## For Maintainers

* [Builds and Releases](https://github.com/eG-dev/MONkEY/wiki/Builds-and-Releases): protected tags, candidate review, approval, same-artifact publication and failure handling.

## Scope and Limits

The published pre-releases are for acceptance testing, not a production-readiness
claim. The supported image platform is Linux amd64, with one application instance
and SQLite on local disk. Do not run multiple application replicas against the
same data directory.

There is no public registration, email recovery, tenancy or Azure data import.
HTTPS is required for production authentication. Use synthetic financial data
when evaluating a beta, and preserve full backups before upgrades.

The application bundles its runtime assets, translations, license and third-party
notices locally. See [the project license](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/LICENSE) and
[third-party notices](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/THIRD-PARTY-NOTICES.txt).

## Documentation Scope

These guides describe the maintained deployment contract. For an exact release,
use that release's digest-pinned deployment bundle and installation instructions.
Architecture decisions remain in the [repository ADRs](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/docs/ADR/README.md), and
unfinished acceptance work remains in the [finish-line plan](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/plans/migration/README.md).

---

[Edit source](https://github.com/eG-dev/MONkEY/edit/main/docs/wiki/Home.md) | [Source snapshot](https://github.com/eG-dev/MONkEY/blob/a31a41846117a5a9c14b034227f0ae3b00026597/docs/wiki/Home.md)
