<!-- docflow: feature doc. Command reference clarity and docs portal cleanup. -->
# Feature — Clear Command Docs Portal

> **Status (2026-06-03):** shipped
> **Owner:** Maintainer
> **Surface:** `README.md`, `docs/references/commands.md`, `templates/index.html`

DocFlow now explains each command by use case, command name, and output instead of scattering examples across prose.
The generated browser portal uses a clean light interface with clearer document rows, filtering, active state, and mobile layout.

Reference docs:
- Product: [`product-spec/00-overview.md`](../../product-spec/00-overview.md)
- Spec: [`specs/(jun-26)-plugin-workflow.md`](<../../specs/(jun-26)-plugin-workflow.md>)
- Commands: [`references/commands.md`](../../references/commands.md)

Decisions:
- [ADR 0001](../../decisions/0001-plain-markdown-bash.md)

## In flight

| Item | Status |
|------|--------|
| README command table and examples | shipped |
| Command reference rewrite | shipped |
| Clean portal theme | shipped |
| Plugin version bump for reinstall detection | shipped |

## Feature log

| Date | Change | Ref |
|------|--------|-----|
| 2026-06-03 | Updated command docs and browser portal theme. | local |

## Next

1. Add a screenshot to the README after the portal design settles.
