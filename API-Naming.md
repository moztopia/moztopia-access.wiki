# API Naming Decision

Recorded 9 November 2026, from the owner's explicit direction during initial package implementation. Applies locally to Moztopia Access; it is not a global naming rule for other applications.

## Preferred vocabulary

Use `assignRole()`, `assignPermission()` and `assignTeam()` as the primary commands in documentation, examples and new integrations:

```php
$user->assignRole('editor');
$user->assignPermission('documents.edit', team: 'editorial');
$user->assignTeam('editorial');
```

These identify the target user. Every command is a trusted server-side mutation; the host separately authorizes the acting user. Assigning a team means adding membership only. Teams must exist beforehand, and membership must exist before assigning scoped roles or permissions.

## Supported flexibility

Allow users to choose familiar spellings and transition existing code without changing semantics:

- `grantRole()` is an alias of `assignRole()`.
- `grantPermission()`, `givePermission()` and `allow()` are aliases of `assignPermission()`.

The original `grantRole`/`grantPermission` contract remains compatible. These are supported aliases, not deprecated methods or separate implementations. Every spelling uses identical scope, definition validation, membership enforcement, UUID relationships, concurrency protection and `void` return behavior. Mixing spellings cannot create duplicate grants. No alias bypasses authorization or membership rules.

`allow()` is a pleasant short verb, but may be ambiguous for readers—particularly readers using English as an additional language. It can sound like a boolean authorization decision. The explicit `assignPermission()` is therefore our documented preference; `hasPermission()` remains the check. We offer flexibility without changing which vocabulary the package teaches first.

No fluent builder, broad alias catalogue, automatic role creation or second authorization framework is introduced. `revokeRole` and `revokePermission` remove only their explicit assignment scope. Do not interpret permission revocation as an explicit deny.

## Team names and objects

```php
$team = $access->createTeam('editorial', displayName: 'Editorial');
$user->assignTeam('editorial');
$user->assignTeam($team); // Equivalent membership operation.
```

Names in examples are illustrative, never built-in package conventions. Each host defines its own unique stable team names. Display labels can change independently. The same name-or-model vocabulary works across membership management, scoped assignments and checks. A string means an exact team lookup name, not a display label, wildcard or UUID overload. Unknown named teams fail during mutation and fail closed during checks; they are never created implicitly.
