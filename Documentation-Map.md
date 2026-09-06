# Documentation map

proxxx documents itself in five places. This page says which one to open.

## The documentation site

[fabriziosalmi.github.io/proxxx](https://fabriziosalmi.github.io/proxxx/) is the reference and the place to start.

| Section | Pages |
| --- | --- |
| **Guide** | [installation](https://fabriziosalmi.github.io/proxxx/guide/installation), [quick start](https://fabriziosalmi.github.io/proxxx/guide/quick-start), [homelab quickstart](https://fabriziosalmi.github.io/proxxx/guide/quickstart-homelab), [LLM and MCP quickstart](https://fabriziosalmi.github.io/proxxx/guide/quickstart-llm-mcp), [configuration](https://fabriziosalmi.github.io/proxxx/guide/configuration), [production checklist](https://fabriziosalmi.github.io/proxxx/guide/production-checklist), [pre-commit gate](https://fabriziosalmi.github.io/proxxx/guide/pre-commit-gate), [bypass policy](https://fabriziosalmi.github.io/proxxx/guide/bypass-policy), [troubleshooting](https://fabriziosalmi.github.io/proxxx/guide/troubleshooting) |
| **Reference** | [CLI](https://fabriziosalmi.github.io/proxxx/reference/cli), [TUI](https://fabriziosalmi.github.io/proxxx/reference/tui), [configuration](https://fabriziosalmi.github.io/proxxx/reference/configuration), [errors](https://fabriziosalmi.github.io/proxxx/reference/errors), [exit codes](https://fabriziosalmi.github.io/proxxx/reference/exit-codes) |
| **Architecture** | [overview](https://fabriziosalmi.github.io/proxxx/architecture/overview), [Elm pattern](https://fabriziosalmi.github.io/proxxx/architecture/elm-pattern), [error handling](https://fabriziosalmi.github.io/proxxx/architecture/error-handling), [security](https://fabriziosalmi.github.io/proxxx/architecture/security) |
| **Integrations** | [PVE](https://fabriziosalmi.github.io/proxxx/integrations/pve), [PBS](https://fabriziosalmi.github.io/proxxx/integrations/pbs), [MCP](https://fabriziosalmi.github.io/proxxx/integrations/mcp), [HITL](https://fabriziosalmi.github.io/proxxx/integrations/hitl), [alerts](https://fabriziosalmi.github.io/proxxx/integrations/alerts), [console](https://fabriziosalmi.github.io/proxxx/integrations/console) |

## In the repository

| File | When to open it |
| --- | --- |
| [README.md](https://github.com/fabriziosalmi/proxxx#readme) | The tour: what it does, install with verification, worked command examples, and the honest non-goals. Long, and the fastest way to see whether proxxx does the thing you need |
| [ARCHITECTURE.md](https://github.com/fabriziosalmi/proxxx/blob/main/ARCHITECTURE.md) | You are changing the code |
| [THREAT_MODEL.md](https://github.com/fabriziosalmi/proxxx/blob/main/THREAT_MODEL.md) | You are deciding whether to let this near a production cluster |
| [SECURITY.md](https://github.com/fabriziosalmi/proxxx/blob/main/SECURITY.md) | You found a vulnerability. Private disclosure, not an issue |
| [CONTRIBUTING.md](https://github.com/fabriziosalmi/proxxx/blob/main/CONTRIBUTING.md) | You are sending a pull request, and want to know what the gate will demand |
| [CHANGELOG.md](https://github.com/fabriziosalmi/proxxx/blob/main/CHANGELOG.md) | Something changed under you |
| [docs/AUDIT-2026-05-20.md](https://github.com/fabriziosalmi/proxxx/blob/main/docs/AUDIT-2026-05-20.md) | A point-in-time audit record. Read it with its date in mind |
| [pre-commit/](https://github.com/fabriziosalmi/proxxx/tree/main/pre-commit) | The invariants the project holds itself to: feature coverage, error handling, security invariants, resiliency and chaos, plus an explicit accepted-risks note |

That last directory is unusual and worth a look even if you never contribute. `ACCEPTED-RISKS.md` is a project writing down what it decided *not* to defend against, which tells you more about its engineering than a feature list does.

## Answers by question

| Question | Go to |
| --- | --- |
| How do I install it safely? | [Verifying a release](Verifying-A-Release) |
| What stops it breaking my cluster? | [Safety model](Safety-Model), then THREAT_MODEL.md |
| What does this exit code mean? | [Exit codes](https://fabriziosalmi.github.io/proxxx/reference/exit-codes), or `proxxx explain <error-id>`, which ships in the binary and needs no network |
| Which flag do I need? | [CLI reference](https://fabriziosalmi.github.io/proxxx/reference/cli) |
| Why will it not do X? | The non-goals section of the README. Several are deliberate refusals, not gaps |
| Is feature Y planned? | [Roadmap](Roadmap) and the [open issues](https://github.com/fabriziosalmi/proxxx/issues) |
| Something is broken | [Troubleshooting](https://fabriziosalmi.github.io/proxxx/guide/troubleshooting), then `proxxx doctor` |
