# Cache Name Validation

<!-- description: Check which cache names the SDK and server accept and how to interpret a rejection. -->

Choose a cache name that every client can send in the same form. The SDK validates it at the API boundary, and
the server validates it again on receipt. Use this reference to check accepted names and interpret rejections.

## Rules

Use 1–128 ASCII characters. Letters, digits, dots, underscores, and hyphens are accepted. The entire names `.` and `..`
are reserved. Spaces, slashes, non-ASCII characters, and a missing name fail validation.

| Name | Result |
| --- | --- |
| `users.v2`, `team_42-sessions` | Accepted. |
| `user sessions`, `équipe`, `users/orders` | Rejected for characters outside the accepted set. |
| `.`, `..` | Rejected as reserved names. |

[Cache keys](api.md#cache-keys) follow a separate set of rules.

## Error Mapping

The SDK rejects invalid names with `ArgumentException`. The binary endpoint returns `InvalidArgument` and does not echo the rejected input. Correct the name before retrying.

## Upgrade Notes

Audit existing application cache names before an upgrade that enforces validation. Change incompatible names
consistently across clients. Opening the new name does not move data from the old cache.
