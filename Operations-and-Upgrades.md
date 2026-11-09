# Operations, Limitations and Upgrades

## Installation and schema ownership

Follow the [README installation sequence](https://github.com/moztopia/moztopia-access/blob/wip/0/1-access-package-foundation/README.md): configure the host user model, ensure its UUID table exists, publish migrations once, review and migrate. Package discovery registers only config/publication resources. No migrations run automatically and no consumer source files are modified.

The user model and all package tables must share the default database connection. Supported storage is canonical UUID strings, not binary UUIDs, polymorphic users or multiple authentication models/guards. The configured user model must be an Eloquent authenticatable. Its primary-key column may have a custom name if the table and UUID type are compatible. Keep the model/table/key/connection configuration stable after installation; changes require an explicit migration plan.

Run with foreign-key checks enabled, MariaDB InnoDB and strict SQL mode, or supported SQLite with foreign keys enabled on every connection. Disabling integrity constraints defeats cleanup and membership enforcement. The package currently permits SQLite and MariaDB drivers; the Laravel `mysql` driver is used for MariaDB verification, but that driver name does not establish MySQL server support.

Definition names follow the API's bounded lowercase ASCII convention. Team lookup names are unique stable lowercase ASCII identifiers. Their separate display labels are bounded text and may repeat. Updating a label leaves both lookup name and UUID intact. No assignment audit trail, actor storage, events, suspension state or reversible membership removal is provided. Hosts requiring audit records must record actor, target, scope and outcome in their own trusted operations.

## Runtime behavior

No cache stores effective permissions. No manual reset command, queues, scheduler, network service or long-running package worker is needed. A reused service keeps no user/team state. Revocations and role-set changes affect subsequent fresh checks subject to normal database transaction isolation and in-flight operations. Host-created caches and loaded Eloquent collections remain host responsibilities.

Global roles and permissions are never considered in a team context without active membership. Membership is hard-delete state; soft-deleting a host user does not itself remove grants or memberships. The host owns suspended/deleted account authentication and lifecycle policy. Host user hard deletion cascades package relationships.

All public mutation methods are trusted PHP operations. They do not authenticate callers or prevent arbitrary trusted code from invoking them. Use the host's Gates/policies before management operations. Check a resource's actual team and apply host query filters; Access never isolates application data automatically.

Database errors are not swallowed by checks. Mutations retry recognized deadlocks up to five times; exhausted deadlocks, lock timeouts, unsupported topology and integrity failures surface to the host. Translate domain/validation/database errors deliberately at the host boundary and never turn an integrity error into a successful management response.

Use the service for supported mutations. Direct model/relationship/raw SQL mutations bypass validation and serialization. No entity ID update API is provided; IDs are stable. Team deletion, member removal and definition deletion cascade dependent records permanently. Back up before destructive operations; restoring a backup is distinct from rejoining a team.

## Version-one exclusions

No authentication, OAuth, OTP, invitations, nested teams, role inheritance, explicit deny rules, wildcard permission matching, billing, data tenancy, frontend, HTTP routes, automatic policy override or administrator bypass. There is one configured user model and one database connection. No persistent caching or benchmark-based performance guarantee is claimed. Inspection returns effective definitions, not grant provenance. SQLite writer serialization limits write throughput.

## Upgrade and release control

There is no published release yet. `VERSION` starts at `0.0.0`; the first accepted integration must prepare `0.0.1` and follow the owner's exact merge/tag controls. A WIP branch is for evaluation and is not a stable distribution contract. No Packagist registration, package publication, GitHub release or deployment is authorized by this implementation.

Before upgrading a future release, read its changelog, verify PHP/Laravel/database compatibility, back up the package tables and test in a separate host. Do not republish an already-installed create migration under a new timestamp. New schema changes must arrive through separate forward migrations, with rollback consequences documented. Do not drop/recreate production authorization tables as an upgrade strategy.

## Licensing

Copyright © 2026 Moztopia. The owner has not selected a license for this package. No license is copied from the Notifications reference and no redistribution permission is granted by this documentation. Composer intentionally omits a license declaration and warns during validation. Strict Composer validation cannot be fully green until the owner authorizes a license. License selection and public distribution remain pending decisions; do not treat an accessible repository as a license grant.
