# POCKET MONkEY

![POCKET MONkEY logo](https://raw.githubusercontent.com/wiki/eG-dev/MONkEY/assets/monkey-face.png)

POCKET MONkEY records children's pocket money and savings without holding or
transferring money. Track signed opening balances, deposits, withdrawals and
monthly allowances in one shared instance, in German or English.

Managers manage users and financial data. Members can read all accounts; accounts
are not private to individual members. Amounts use exact two-decimal arithmetic.
Currency is a display unit, not a currency-conversion service.

## Start Here

* [Getting Started](https://github.com/eG-dev/MONkEY/wiki/Getting-Started): install a published image and create the first Manager.
* [Configuration](https://github.com/eG-dev/MONkEY/wiki/Configuration): environment variables, persistent storage and HTTPS.
* [Technical guide](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/docs/development.md): existing detailed development, recovery and operational procedures.
* [Release notes and deployment assets](https://github.com/eG-dev/MONkEY/releases): choose an exact published version.

## Scope and Limits

The published pre-releases are for acceptance testing, not a production-readiness
claim. The supported image platform is Linux amd64, with one application instance
and SQLite on local disk. Do not run multiple application replicas against the
same data directory.

There is no public registration, email recovery, tenancy or Azure data import.
HTTPS is required for production authentication. Use synthetic financial data
when evaluating a beta, and preserve full backups before upgrades.

The application bundles its runtime assets, translations, license and third-party
notices locally. See [the project license](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/LICENSE) and
[third-party notices](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/THIRD-PARTY-NOTICES.txt).

## Documentation Scope

These guides describe the maintained deployment contract. For an exact release,
use that release's digest-pinned deployment bundle and installation instructions.
Architecture decisions remain in the [repository ADRs](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/docs/ADR/README.md), and
unfinished acceptance work remains in the [finish-line plan](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/plans/migration/README.md).

---

[Edit source](https://github.com/eG-dev/MONkEY/edit/main/docs/wiki/Home.md) | [Source snapshot](https://github.com/eG-dev/MONkEY/blob/3920d3e47163bfc62a363f77138065e1508ad8ac/docs/wiki/Home.md)
