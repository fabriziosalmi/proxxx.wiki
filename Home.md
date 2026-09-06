# proxxx Wiki

Terminal cockpit for Proxmox VE and PBS: one static Rust binary that is CLI, TUI, MCP server and daemon, with no agent installed on the cluster.

The [documentation site](https://fabriziosalmi.github.io/proxxx/) is thorough and is the reference. This wiki does not restate it. It exists for the questions the reference does not answer in one place: **what stops this thing from breaking my cluster**, **which of the many documents do I open**, and **where is it going next**.

## Pages

- **[Safety model](Safety-Model)**: every layer that refuses a destructive action, from the per-guest risk gate to read-only profiles, incident freeze, HITL and the MCP fail-closed defaults. Collected from six different documents
- **[Verifying a release](Verifying-A-Release)**: the checksum, signature and SBOM trio, what each one actually proves, and which to skip when
- **[Documentation map](Documentation-Map)**: which of the README, the docs site, ARCHITECTURE, THREAT_MODEL and the audit note answers your question
- **[Roadmap](Roadmap)**: what is being built, taken from the open issues

## Start on the docs site

| You are | Start at |
| --- | --- |
| Homelab, 1 to 3 nodes | [5-minute homelab quickstart](https://fabriziosalmi.github.io/proxxx/guide/quickstart-homelab) |
| Platform or SRE, on call | [Production checklist](https://fabriziosalmi.github.io/proxxx/guide/production-checklist) and [HITL](https://fabriziosalmi.github.io/proxxx/integrations/hitl) |
| Scripting Proxmox in pipelines | [CLI reference](https://fabriziosalmi.github.io/proxxx/reference/cli) and [exit codes](https://fabriziosalmi.github.io/proxxx/reference/exit-codes) |
| Wiring an LLM agent to a cluster | [LLM and MCP quickstart](https://fabriziosalmi.github.io/proxxx/guide/quickstart-llm-mcp) |
| Evaluating it for security | [THREAT_MODEL.md](https://github.com/fabriziosalmi/proxxx/blob/main/THREAT_MODEL.md) and [Safety model](Safety-Model) |

## The one-line version

Reads are cheap and fast, writes have to get past a gate, and the gate is on by default. If you are evaluating proxxx for a cluster you care about, read [Safety model](Safety-Model) before the feature list: the interesting engineering is in what it refuses to do.
