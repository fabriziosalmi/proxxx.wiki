# Safety model

proxxx has several independent layers that refuse destructive work. They are documented in different places, which makes it hard to see that they compose. This page puts them in one list, ordered from the widest blast radius to the narrowest.

## 1. Read-only profiles

```toml
read_only = true
```

A profile with this set refuses **every** mutation client-side. Reads keep working.

Pair it with a `PVEAuditor` token on the Proxmox side and the lock is enforced twice: once by proxxx before the request is built, once by the server if something slips past. The intended shape is to observe production with a read-only profile and write only against a test cluster.

This is the layer to use when the risk is *you*, on the wrong terminal, at the wrong hour.

## 2. Incident freeze

```bash
proxxx incident freeze --reason "investigating storage" --ttl 4h
proxxx incident thaw
```

Halts every mutation cluster-wide. `POST`, `PUT` and `DELETE` refuse with exit code 8, while reads keep working so investigators can still see what is happening.

The TTL matters: a freeze that expires on its own cannot be forgotten in place. Use it at the start of an incident, not at the end.

## 3. The pre-flight risk gate

Two families of check, both refusing the action unless explicitly overridden.

**Per guest**, the state of the thing you are about to touch: `Locked`, `Running`, `LongUptime`, `TaggedProd`, `ActiveNetTraffic`, `HaManaged`, and more.

**Per state change**, the shape of the change itself: deleting a non-empty pool, deleting a root-role ACL, deleting shared storage, deleting a backup job or notification matcher, deleting or strict-flipping an HA rule, changing an HA resource's state, and a bulk-change count threshold.

The pattern is worth internalising: proxxx does not ask "do you have permission", the API answers that. It asks "does this look like the kind of change people regret", and makes you say so out loud with `--allow-risk`. `--interactive` adds a per-Severe `[y/N]` prompt instead.

## 4. GitOps convergence never auto-applies a Severe change

`proxxx state {export,diff,apply}` covers ten state families, and `reconcile` runs the loop continuously: `reconcile run` is a drift check you can gate CI on, `reconcile converge` pushes the changes through the same safety gate.

The opt-in unmanned mode, `auto_converge = true`, self-heals drift on a timer. **It never applies a Severe change on its own**: it alerts for human review instead. That boundary is the whole difference between automation you can leave running and automation you have to watch.

## 5. HITL, human approval in the loop

A Telegram-mediated approval gate with **deny on timeout** at 120 seconds, driven by policy on tag, vmid or wildcard.

Deny-on-timeout is the right default and the one people get wrong: an approval gate that allows on timeout is a delay, not a gate.

## 6. MCP defaults are fail-closed

For an LLM agent driving the cluster:

- **Destructive tools are refused** unless a matching `[[policies]]` entry routes them through HITL approval. Not warned about: refused
- **`serve-http` binds loopback only**, and refuses a non-loopback bind unless `mcp_token` is set
- The tool registry is **fixed at compile time**, with the surface SHA-256 pinned, so what an agent can call is auditable and cannot grow at runtime

## 7. The audit log

Every mutation is written to a local SQLite database with a per-entry HMAC-SHA256 chain. `proxxx audit verify` recomputes the chain and reports the first broken link, exiting 1 on violation so it can be wired into a pipeline. Export to JSON or CSV for a SIEM.

Two honest limits, stated by the project itself: this is integrity assurance for the local mutation log, not a substitute for a SIEM or for a formal audit trail. And key files are checked: proxxx refuses to start if an HMAC or audit key is world-readable.

## What this does not protect you from

- **Anything done outside proxxx.** The audit log records proxxx's mutations, not what someone did in the web UI or over SSH
- **A correct command with a wrong argument.** The gate classifies risk, it does not read your intent. `--allow-risk` on a wrong vmid is still destructive
- **Snapshot rollback**, deliberately: the TUI shows a read-only impact preview and hands the actual rollback to `qm rollback` or the web UI. Read-only inspector views never expose destructive entry points

## The design rule underneath

From the project's own non-goals: no multi-cluster **writes** from one TUI. The fleet view aggregates every profile but stays strictly read-only, and drilling in with `Enter` gives you a single-profile TUI to act in. The boundary is writable aggregation, not aggregation.

That is the same instinct as everything above: make the wide view read-only, and make writing narrow, explicit and one cluster at a time.
