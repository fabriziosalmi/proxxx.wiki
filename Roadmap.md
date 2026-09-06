# Roadmap

What the open issues say is being built. This is a snapshot: the [issue tracker](https://github.com/fabriziosalmi/proxxx/issues) is the live version.

Worth noting that the open issues are **all feature work**. There is no backlog of open bug reports, which is the more interesting fact about this repository's tracker.

## Extending GitOps to more of the cluster

`proxxx state` covers ten state families today. Three open issues extend that:

- **[#180](https://github.com/fabriziosalmi/proxxx/issues/180) RBAC as code**: users, groups and tokens as a state family under `/access/*`. The obvious next family, and the one with the sharpest edges, since an export that contains token material is a different kind of file from a pool definition
- **[#178](https://github.com/fabriziosalmi/proxxx/issues/178) secret-ref and elide-on-export**: a convention for state families that carry secrets, which is what #180 needs to exist first
- **[#181](https://github.com/fabriziosalmi/proxxx/issues/181) metric servers**: InfluxDB and Graphite endpoints as a state family under `/cluster/metrics/server`

Read in order, those three are one piece of work: you cannot put RBAC in a git repository until you have decided how secrets leave the export.

## Nodes and storage

- **[#177](https://github.com/fabriziosalmi/proxxx/issues/177) create ZFS pools from raw disks**, through `POST /nodes/{node}/disks/zfs`. Notable because it crosses from configuring a cluster into provisioning the hardware under it, which is a boundary the project has kept so far

## Distribution

- **[#179](https://github.com/fabriziosalmi/proxxx/issues/179) Proxmox VE Community Scripts** as a third distribution channel, alongside Homebrew and the `.deb`

## Recently landed

For context on the pace, from the closed issues: cluster state export and reconcile (the GitOps epic), the LLM context digest, the bundled error knowledge base, MCP server-sent notifications, the latency heatmap, cross-node log tail, rolling-baseline anomaly detection, console session recording with replay, unified VM import, fleet view search and sort, multi-profile init, and conservative safety refinements to the unmanned auto-converge path.

That last one is the tell: the safety refinements were done as their own tracked work rather than folded into the feature. It is the same instinct described in the [safety model](Safety-Model).
