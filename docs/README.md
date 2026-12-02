# Worpen Documentation

Welcome to the Worpen documentation portal. All documentation is maintained in English.

## Guides

| Guide | Description |
| :--- | :--- |
| [Getting Started](guides/getting-started.md) | Installation, `worpen init`, `worpen doctor`, and running your first workflow. |
| [YAML & Expressions](guides/yaml-and-expressions.md) | Workflow Spec `v1`, `{{...}}` expression syntax, schema validation, and JSON-to-YAML migration. |
| [Logic Engine](guides/logic-engine.md) | Control flow, bounded loops, custom functions, transforms, error handling, and parallel steps. |
| [Operations & Extensions](guides/operations-and-extensions.md) | `sql` allowlists, SSRF-hardened `http` calls, `approval` gates, Redis, and custom extensions. |

## Architecture & Security

- [Threat Model](../THREAT_MODEL.md) — STRIDE analysis, trust boundaries, and cryptographic audit chain.
- [Architecture Decision Records](../DECISIONS.md) — Historical context and engineering decisions (`ADR-0001` onward).
- [Security Policy](../SECURITY.md) — Responsible vulnerability disclosure.
- [About Worpen](../ABOUT.md) — Problem statement and core capabilities.

## Project Status & Audits

- [Current State](../STATE.md) — Delivery status across implementation phases.
- [Codebase Audit](../AUDIT.md) — Claims and implementation verification.
- [Transformation Report](../REPORT.md) — Full architectural transformation summary.
- [Backlog](../BACKLOG.md) — Tracked engineering phases.
- [Changelog](../CHANGELOG.md) — Release history.

## Backend References

- [Backend Overview](../backend/README.md)
- [Example YAML Routes](../backend/EXAMPLE_ROUTES.md)
- [Expression Syntax Guide](../backend/EXPRESSION_GUIDE.md)
- [Converter CLI Tools](../backend/tools/README.md)
