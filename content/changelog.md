---
title: Changelog
description: Keep track of all changes, updates, and improvements to knot.
type: Changelog
tags: [changelog]
layout: "changelog"
draft: false
weight: 100
navSection: docs
---

## December 2026

{{< version "v0.49.0" >}}

This release gives AI agents a safe place to work, lets you put files back from snapshots, makes spaces easier to reach, and gets them running again after a server restarts or fails.

**Upgrading?** Read [Before you upgrade](#before-you-upgrade) first, above all if you run a cluster or use file storage.

### Highlights

**Restricted spaces: a safe place for AI agents**

Give an agent a space of its own with no network except the destinations you list, and almost no use of knot from inside. It works with Docker, Podman and KVM on Linux, and Apple containers on macOS. [Set up a restricted space](/docs/templates/restricted-spaces/)

**Snapshots: get your files back** {{< experimental-badge >}}

Take a snapshot of a bucket or folder from the Files page, the command line or a script, or have them taken on a schedule. Put back a single file, a folder or everything. [Use snapshots](/docs/file-storage/using-files/#snapshots)

**Shorter, friendlier web addresses**

Star a port in the template and its site opens at `<user>--<space>`, with no port number, and from the globe on the Spaces page. Or turn on per-user subdomains and reach spaces at `<space>.<user>`, under your wildcard domain or one of its own. [Choose your addresses](/docs/configuration/#space-web-addresses)

**Spaces that come back by themselves**

Spaces that were running when a server restarts start again with their files kept, on Podman and KVM too. If a cluster loses a server, any space on it can be started on another one, and in Pro {{< pro-badge >}} those that can move do so by themselves. [Replace a server](/docs/configuration/cluster-mode/replacing-a-server/)

### Also new

{{< changelog-item "added" >}}
- **Faster recovery for clusters of a fixed size**: with `expected_cluster_size`, spaces can be started again within seconds of a server being replaced ([docs](/docs/configuration/cluster-mode/#zones-of-a-fixed-size))
- **A clearer Cluster Info page**: see which server leads each zone, and forget one that is gone for good ([docs](/docs/configuration/cluster-mode/#viewing-cluster-health))
- **Files stay close to where they're used**: in a cluster with several zones, new files are kept in the zone they're written in and fetched by others when opened, or kept on every server if you choose ([docs](/docs/file-storage/operations/#files-stay-in-their-zone)) {{< pro-badge >}}
- **Less traffic between zones**: a file crosses to another zone about once, not once for each server there ([docs](/docs/file-storage/operations/#how-replication-works)) {{< experimental-badge >}}
- **Bring your own MCP servers**: anyone can add HTTP ones for themselves ([docs](/docs/ai/mcp-remote/))
- **Low disk space warnings** in the server log, before it becomes a problem ([docs](/docs/configuration/storage-systems/badgerdb/#disk-space))
- **Private NFS mounts**: `knot nfs-server --only-owner` keeps other users of the same machine out of your files ([docs](/docs/file-storage/nfs/#keeping-other-local-users-out)) {{< experimental-badge >}}
- **Easier KVM templates**: the spec wizard suggests the images your server already has ([docs](/docs/configuration/spec-wizard/#kvm-images))
- **More for scripts**: set a user's shell, timezone, roles and groups when creating them, and a template's schedule
{{< /changelog-item >}}

### Improvements

{{< changelog-item "changed" >}}
- **Smoother restarts**: when a server stops, requests under way get up to 5 seconds to finish, and once it's back, requests wait briefly for a space to reconnect
- **Stop means stop**: stopping a space works while it's starting or restarting, and for Nomad from any server in the zone
- **Know why a space didn't start**: it says so in the web interface, `knot space list` and the API, with its start-up log readable from any server in the zone
- **More dependable clusters**: one copy of each space, servers that can share one address behind a load balancer, and no changes lost to a server whose clock runs fast
- **Volumes follow their space** when it's renamed or transferred, or its owner's username changes
- **Safer file sync**: it picks up changes within a second or so inside a space, carries on after a dropped connection, and waits when a disk isn't mounted
- **Stronger file storage**: uploads, moves, repairs and backups all take better care of your files, and backups name anything they couldn't save
- **Better KVM spaces**: they keep their SSH host keys, and work with self-signed certificates and on AlmaLinux and Rocky Linux
- **AI responses last**: they survive a server restart and report their token usage
- **Leaner storage**: BadgerDB uses less disk space, and no longer reserves more than 2 GB for its files
{{< /changelog-item >}}

These are the main ones. See [everything that changed in 0.49.0](/changelog-archive/v0-49-0/), including every fix.

### Security

{{< changelog-item "security" >}}
We recommend this upgrade for everyone, above all if you share your server with others. It closes these gaps:

- **Web pages inside a space** could act in knot as the person viewing them
- **Leaf servers** were sent other users' private items, such as webhook secrets, and a new one could be claimed by anyone who could reach it before it first synced
- **API tokens** were written in full to the audit log
- **Permissions**: someone who could manage users could give out permissions they didn't have, or take over an account with more
- **Shared spaces** could be deleted by the people they were shared with, who could also keep access after being removed
- **Disabled users**: their schedules, pools and open web tunnels could carry on
- **AI responses** could be read or deleted by other users who had the ID
- **Presigned S3 upload links** could be used to copy other files their creator could read {{< pro-badge >}}

Some need a step from you [once you've upgraded](/docs/upgrading/#once-youve-upgraded). See [every security fix](/changelog-archive/v0-49-0/#security).
{{< /changelog-item >}}

### Before you upgrade

{{< changelog-item "breaking" >}}
The [upgrade guide](/docs/upgrading/#upgrading-to-0490) covers every change that may need something from you. The main ones:

- **Don't run `knot admin file fsck --repair` until you've upgraded.** In versions 0.37.0 to 0.48.3 it can delete good files, for good on a single server ([what to do if you already have](/docs/file-storage/operations/#checking-and-repairing))
- **In a cluster, stop every server before you start any on 0.49.0**, and check `min_cluster_size`: the earlier advice was wrong
- **In a cluster with several zones**, new files are no longer copied to every zone unless you ask for it {{< pro-badge >}}
- **Remove `--terminal-webgl`** from the command that starts the server, or it won't start
- **Remove `advertise_addr` from leaf servers**, or they won't start
- **Behind a reverse proxy**, set `server.url` or pass the `Host` header
- **code-server needs a wildcard domain**
- **PostgreSQL 14** is no longer supported; use 15 or later
{{< /changelog-item >}}

---

{{< version "v0.48.3" >}}

{{< changelog-item "changed" >}}
- Build with Go 1.27.5; update to scriptling [v0.46.1](https://scriptling.dev/docs/changelog/)
{{< /changelog-item >}}

---

## November 2026

{{< version "v0.48.2" >}}

{{< changelog-item "added" >}}
- The `script_docs` tool and `docs()` in scripts cover the scriptling libraries a script can import beyond the Python standard library: `msgpack`, `csv`, `xml`, `yaml`, `toml`, `scriptling.similarity` and `scriptling.template.text`
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- A tool's question form in the web chat has more room between its fields, and slightly taller inputs and selects
- Update to lmchatkit v0.14.1
{{< /changelog-item >}}

---

{{< version "v0.48.1" >}}

{{< changelog-item "fixed" >}}
- A script tool's `tool.recall()` returns a kept whole number as an `int`, also inside lists and dicts, instead of a `float`: a kept `3` used to come back as `3.0`, so `range()` and indexing failed on it
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- Update to scriptling v0.45.3 and mcp v0.41.0
{{< /changelog-item >}}

---

{{< version "v0.48.0" >}}

{{< changelog-item "added" >}}
- Tools can ask you a question while they run (MCP elicitation): in the web chat the question appears as a form on the tool call, and the tool carries on with your answer. Script tools ask with `tool.confirm()` and `tool.ask()`, and MCP clients that support elicitation are asked the same way through `/mcp`
- A tool's question can be answered through any server in a cluster, and after a restart: the key that signs it is generated once, stored in the database and shared across the cluster automatically
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- Update to scriptling v0.45.1 and mcp v0.39.0: idle MCP session state is cleaned up automatically, and gorilla/websocket is past GO-2026-6278
{{< /changelog-item >}}
