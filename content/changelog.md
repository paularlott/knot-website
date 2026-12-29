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

{{< changelog-item "breaking" >}}
- **Don't run `knot admin file fsck --repair` before you upgrade.** In versions 0.37.0 to 0.48.3 it can delete good files of 16 KB to 64 KB, for good on a single server ([what to do if you already have](/docs/file-storage/operations/#checking-and-repairing))
- **In a cluster, stop every server before you start any on the new version.** Old and new servers can't run together: both could start the same space
- **Check `min_cluster_size` in a cluster**: it must be more than half of the servers the zone will ever have, so 2 for up to three and 3 for four or five. The earlier advice was wrong ([docs](/docs/configuration/cluster-mode/))
- **In a cluster with several zones, new and changed files now stay in the zone they're written in**, and other zones fetch them when they're opened. If you count on another zone having a copy, turn on **Keep on all servers** for the bucket, or set `zone_copies = 0` in `[server.files]` on every server to keep everything everywhere as before. Files you already have stay on every server until they're changed, and zones with a single server aren't affected ([docs](/docs/file-storage/operations/#files-stay-in-their-zone)) {{< pro-badge >}}
- **Remove `--terminal-webgl` from the command that starts the server**, or it won't start. The web terminal now uses WebGL whenever the browser supports it; the old config setting and environment variable can stay
- **code-server now needs a [wildcard domain](/docs/configuration/#space-web-addresses)**: it opens at `<user>--<space>--code.<wildcard domain>`, and settings the browser kept for the old address start fresh
- **Behind a reverse proxy, set `server.url` to the address people use**, or have the proxy pass `Host` or `X-Forwarded-Host`. Otherwise terminals and logs won't open, and over plain HTTP changes are refused too. If you use a wildcard domain, the proxy must pass `Host`
- **Some space names change when the server first starts** (PostgreSQL, BadgerDB and Redis): if a user has both `App` and `app`, one becomes `App-1`, and an alternative name on two spaces stays with only one. The server log lists each change, and any space you need to rename yourself
- **A server that has been away from its cluster for more than 7 days won't start** until you clear its storage or force it, as it could bring deleted files, spaces and users back. This applies once it has run on this version ([docs](/docs/configuration/cluster-mode/replacing-a-server/#a-server-that-was-off-for-more-than-7-days))
- **A leaf server with a cluster `advertise_addr` won't start.** Before, it ran without ever connecting to its origin server. Remove `advertise_addr`, or the `[server.origin]` settings if it should be in the cluster
- **PostgreSQL 14 is no longer supported**; use 15 or later. With `sslmode` set to `verify-ca` and no root certificate installed, the database's host name must now match its certificate
- **Custom field values over 1 MiB and some KVM device names are refused**: the template or space can't be saved or restored until it's fixed. Write `usb_002_003` as `002.003`, and `USB_1_1` as `usb_1_1`
- **A space or pool can't be moved to another template** by a script, the API or a restore. Editing its template still updates it
- **Starting a stack now keeps to the owner's compute units, and to the templates' schedules**, as starting a single space does. Nothing in the stack starts if one of its spaces can't. A pool keeps to them as well: members there is no room for stay stopped, and knot says how many
- **S3 requests knot doesn't support are refused** instead of being taken for a plain upload or delete, which could destroy the file. So are uploads that ask for encryption with your own key or an object lock, which were never applied ([docs](/docs/file-storage/s3/#supported-operations)) {{< pro-badge >}}
- A pool's space can no longer be transferred to another user, which left the pool one short
- **You can only give roles whose permissions you hold**, unless you're an admin, and transferring someone else's space also needs Manage Spaces
- **Once you've upgraded:**
  - If you use file storage, run `knot admin file fsck --repair` once on each server to clear old leftovers. It's safe from this version on
  - Replace your API tokens if anyone else can read your audit log or its backups (see Security)
  - If you have a cluster or leaf servers on BadgerDB or Redis, save each protected template variable again: they could arrive unreadable on the other servers
  - If you have leaf servers, check them for users you don't recognise, and change any webhook secret you want to be sure of (see Security)
{{< /changelog-item >}}

{{< changelog-item "security" >}}
- **A web page inside a space could act in knot as the person viewing it**, through code-server, a job's name or the AI chat
- **Leaf servers were sent other users' private items**, such as webhooks with their secrets
- **Anyone who could reach a new leaf server could create its first admin**, until it had synced with its origin server
- **Someone given a presigned S3 upload link could use it to copy any file its creator could read**, in versions 0.37.0 to 0.48.3. If you've given such links to people you don't fully trust, check what was stored through them {{< pro-badge >}}
- **The audit log held API tokens in full** when they were created or changed, so anyone who could read it could use them
- **Someone who could manage users could give out permissions they didn't have**, or take over the account of someone with more
- **Stored AI responses (`/v1/responses`) could be read or deleted by other users** of the web assistant who had the ID
- **People a space was shared with could delete it**; now only its owner, or someone with Manage Spaces, can. Deleting a user or a stack no longer deletes spaces others shared with them
- API tokens limited to some scopes could still follow every live event (`/api/events`). Now only those with the Files scope can, and they get file storage changes only
- A deleted template variable could still be read by its ID for about three days, value included. Its value is now wiped as it's deleted
- A user you disabled at just the wrong moment could stay active for up to an hour, and a deleted API token could work for up to 30 seconds
- The values of variables marked local could be sent to servers in other zones when a server joined or caught up
- Webhooks and people's own MCP servers can no longer reach a cloud provider's metadata service, which can hand out credentials
- **Disabling a user now stops everything of theirs, and it stays stopped.** Schedules and pools could start their spaces again, and web tunnels already open stayed open
- Removing someone from a shared space now takes away their SSH keys and closes their open connections to it
- Single sign-on roles and groups can no longer be used to gain permissions {{< pro-badge >}}
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- **Restricted spaces**: a safe place for AI agents to work, with no network except the destinations the template lists, and almost no use of knot from inside. For Docker, Podman and KVM on Linux, and Apple containers on macOS ([docs](/docs/templates/restricted-spaces/))
- **Shorter web addresses**: open a space's main web port at `<user>--<space>`, without the port number. Star a port in the template to make it the main one ([docs](/docs/spaces/web-server/#web-addresses))
- **Per-user subdomains**: reach spaces at `<space>.<user>` under the wildcard domain, or one of its own set with `user_domain`, for everyone or for one group, with the `user_subdomains` setting ([docs](/docs/configuration/#space-web-addresses))
- **Snapshots for file storage**: take a snapshot of a bucket or folder on the Files page, put it back later, or have them taken on a schedule. `knot file snapshot` and scripts can too ([docs](/docs/file-storage/using-files/#snapshots)) {{< experimental-badge >}}
- **`expected_cluster_size`** for zones that always have the same servers: spaces can be started again within seconds when one restarts while another is down, or when a new server replaces a lost one ([docs](/docs/configuration/cluster-mode/#zones-of-a-fixed-size))
- **Admins can forget a server that is gone for good** in Cluster Info, so that its zone no longer waits for it. In Pro, its spaces that can move do so straight away ([docs](/docs/configuration/cluster-mode/replacing-a-server/#forgetting-the-lost-server))
- **Cluster Info shows each zone's leader** as **Master**, and says when a zone has none. The API and `knot.server.cluster_info` have it as `leader` ([docs](/docs/configuration/cluster-mode/#viewing-cluster-health))
- **Low disk space warnings**: the server log warns when the disk holding BadgerDB or file storage is nearly full, and a server without enough space to start says so ([docs](/docs/configuration/storage-systems/badgerdb/#disk-space))
- `knot nfs-server --only-owner` keeps other users of the same machine out of your files; without it, anyone with an account there can reach them ([docs](/docs/file-storage/nfs/#keeping-other-local-users-out)) {{< experimental-badge >}}
- The template spec wizard suggests the images in the server's cloud image directory for KVM templates ([docs](/docs/configuration/spec-wizard/#kvm-images))
- Scripts can set a user's shell, timezone, roles and groups when creating them, and a template's schedule
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- Anyone can add their own HTTP MCP servers. One that runs a command needs an admin, or any user on a leaf node ([docs](/docs/ai/mcp-remote/))
- BadgerDB uses less disk space, and no longer reserves more than 2 GB for its files
- **In a cluster with several zones, files cross to another zone about once**, not once for each server there, which saves time and traffic on slow links ([docs](/docs/file-storage/operations/#how-replication-works)) {{< experimental-badge >}}
- `knot file sync --delete` passes on every deletion, even when most of the files go. It still refuses when one side starts out empty, such as a disk that isn't mounted ([docs](/docs/file-storage/using-files/#safety))
- Removing a Docker or Podman space's container also removes its anonymous volumes, such as an image's `VOLUME`; named volumes are kept
- **Variables marked local are now shared by all servers in a zone**, not kept on one server. If servers in a zone have different local variables with the same name, the one changed most recently is used on all of them, so check those before you upgrade ([docs](/docs/variables/user-defined-variables/))
- Two groups can't have the same name
- In a template, a comment straight after a quoted value (`'x'#note`) is now an error: put a space before the `#`
- Update to scriptling v0.47.0, xterm.js 6 and go-nfs v0.1.1
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
**Spaces**
- **Renaming or transferring a space, or changing a username, no longer loses its volumes**
- **Spaces that were running when a server restarts start again by themselves**, with their files kept. Podman and KVM spaces used to stay down ([docs](/docs/spaces/managing/#after-a-server-restart))
- **In a cluster, starting or restarting a space no longer makes a second copy of it on another server.** Stacks, pools, schedules and restarts from inside a space now always act on the server the space is on
- **A server that can't see the rest of its zone no longer acts as its leader** when `min_cluster_size` is above 1. It starts no spaces until enough servers are back ([docs](/docs/configuration/cluster-mode/))
- The first server of a cluster starts when no other server is listed in `peers`. Before, it stopped with "failed to join cluster"
- Starting a space twice at the same moment no longer leaves it running but shown as stopped, and starting a stack twice no longer makes second copies of its spaces
- **Servers in a zone can share one address**, such as behind a load balancer: starting, stopping or deleting a space on another of them no longer fails ([docs](/docs/configuration/cluster-mode/#servers-sharing-one-url))
- **A space on Podman no longer fails to start when its image takes over 10 seconds to download**
- **A space that failed to start says so** in the web interface, `knot space list` and the API, with a link to its start-up log. That log now gives the reason for KVM and Apple containers too, and in a cluster it can be read from any server in the zone
- In a cluster, a running space's log no longer lacks its first lines on some servers
- A server that goes down while it is starting a space no longer leaves the space stuck on "Starting"
- **Stopping a space while it is starting or restarting now stops it.** Before, it came up anyway once its image had downloaded or the restart went on ([docs](/docs/spaces/managing/#stopping-a-space))
- **A space on Nomad no longer stays on "Starting" for good** when Nomad has nowhere to run it. After 30 minutes its job is stopped and the space is shown as failed to start
- Deleting a user while one of their spaces is starting no longer leaves its container or Nomad job running
- **Stopping or deleting a Nomad space now works whichever server in the zone you use.** Before, a restart still under way on another server could start it again. The job of a deleted space is also stopped later if Nomad couldn't be reached at the time
- **A space on a server that has failed can always be moved to another one**, whatever its template allows, and if that server comes back it removes its old copy ([docs](/docs/configuration/cluster-mode/replacing-a-server/))
- **Spaces move off a failed server even if the other servers have restarted since**, after about an hour. Before, they stayed on it until you moved them yourself ([docs](/docs/configuration/cluster-mode/replacing-a-server/#spaces-that-move-by-themselves)) {{< pro-badge >}}
- **A stack that can't start again is no longer stopped by a restart**, nor is a KVM space without the address it needs. Both are now refused first, and say why
- When a zone can't start or change spaces for a few minutes, after losing a server for example, knot says so and why, not "failed to lock space"
- A server that has trouble reading its database as it starts no longer takes a new identity and loses its spaces. It stops with an error
- Scheduled starts work for users with no compute limit
- When a server fails, all the spaces that can move do, even if some are refused at first, and a server that was only restarting keeps its own {{< pro-badge >}}
- **Moving a space to another server no longer deletes a folder both servers share**, such as a template path on NFS. Files on the old server's own disks still go ([docs](/docs/configuration/node-selection/#what-happens-to-a-spaces-files-when-it-moves))
- Spaces no longer show "not found" for up to 30 seconds after a server restarts: requests wait a few seconds for a running space to reconnect.
- **Restarting a server no longer cuts off requests under way.** They get up to 5 seconds to finish; before, a visitor could get an error page
- A space no longer fails to start on a server that already runs many of them, just after knot was restarted {{< pro-badge >}}
- **A space can be deleted when its container's root user made files in a template path.** Before, it stayed listed and its template couldn't be deleted either
- Deleting a user also deletes the volumes of any of their spaces that are running. Before, they were left behind
- Fix an occasional server crash as a space connects
- An SSH private key you put in a space yourself is no longer replaced or deleted
- Space and pool names work whatever their capital letters
- Web ports, web VNC and code-server work for users with a dot in their username
- Stacks created from the web interface or `knot stack create` get their dependencies and startup scripts
- Throttling a port from outside the space follows its download limit and timeout
- A direct connection no longer uses another port forward's throttle {{< pro-badge >}}

**KVM**
- Spaces work with a server using a self-signed certificate, and for users named like an account in the image, such as `admin`
- Spaces keep their SSH host keys when restarted, and take a changed service password at the next start
- The `knot` command is found on AlmaLinux and Rocky Linux
- Saving a template without changing it no longer marks its spaces as needing an update

**Storage, databases and clusters**
- **File storage no longer loses some uploads, or deletes a bucket along with its previous owner**
- **In a cluster, a change made just after a server whose clock runs fast had changed the same thing is no longer quietly undone.** This goes for files, users, spaces, templates and everything else the servers share
- A template deleted on one server while spaces on another still use it now comes back everywhere. Before, the servers disagreed about it for good
- In clusters of five or more servers, a new file could take up to a minute to show on one of them
- **Renaming or moving a file or folder in a bucket no longer loses a change saved while it runs.** Large folders move faster too, and a full quota no longer stops a move
- **`knot admin file fsck --repair` no longer deletes good files**, and keeps a damaged one until there's a good copy to replace it
- `knot admin backup` names the files it couldn't back up, and gets a good copy from another server when this one's is corrupt
- `knot admin restore` names the files whose content is missing or damaged in the backup, and `knot admin file restore` keeps their custom metadata
- **Two-way `knot file sync` waits when its folder's disk isn't mounted**, so old files on it no longer replace newer ones in the bucket ([docs](/docs/file-storage/using-files/#safety))
- **On a Mac, `knot file sync` and `knot file cp` no longer lose a file whose name differs from another's only in how its accents are stored.** One is kept on the Mac, and the other is skipped with a warning and stays in the bucket ([docs](/docs/file-storage/using-files/#safety))
- A faulty NFS client can no longer make `knot nfs-server` use gigabytes of memory
- Sync picks up changes within a second or so inside a space, not up to 15, and usually starts again within seconds of the server coming back
- **Two-way sync carries on correctly when the server stops, or the connection drops, just as a file is sent.** Before, it could make a conflict copy of its own change, bring back a file you had deleted, or delete one you had just put back
- **Two-way sync keeps a file that someone puts back in the bucket after you deleted it**, and no longer takes a file replaced while it was downloading for the earlier version
- **Uploads over S3 obey "only if there is no such file" and "only if unchanged"** (`If-None-Match: *` and `If-Match`). Before, they overwrote the file regardless {{< pro-badge >}}
- **Sync no longer stores another file's content under a file's name.** It could when a file with the same content was changed at the same moment
- Sync recovers in about 30 seconds when the server's address moves to another machine. It could stall for up to 16 minutes
- **`knot file sync` between two buckets follows `--exclude`**. Before, excluded files were copied, and `--delete` removed them
- BadgerDB and Redis: changes to a space's alternative names take effect, a transfer can't lose the space, and deleting a space no longer breaks its owner's space list days later
- Redis: signing in works on every server of a cluster, and pools can be created
- A space no longer occasionally loses touch with one server of its zone as servers join or leave
- Methods subscribed to events no longer miss some when a cluster's lead server changes

**Accounts and secrets** {{< pro-badge >}}
- You can't unlink your only way to sign in
- Personal secrets no longer fail when 1Password takes more than 5 seconds to answer

**AI, scripts and API**
- AI responses survive a server restart, stay deleted or cancelled, and report their token usage
- The `update_space` MCP tool no longer clears custom fields it wasn't given
- `knot.user.create()`, and `knot.template.create()` with a schedule, are no longer always refused, and `knot.stack.create()` cleans up if a step fails
- The user API and `knot.user` functions take a username as well as an ID, except for linking users
- The scriptling CLI's knot plugin can run commands in spaces, read and write their files, and search for text containing a space or `&`
- Plugin forms: filter forms with `auto_submit` submit by themselves, and `autocomplete` fields send the option's key
- Events and webhooks list web addresses only for `http` and `https` ports
- The API documentation page is no longer blank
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

---

{{< version "v0.47.0" >}}

{{< changelog-item "fixed" >}}
- **Data loss:** fix `knot nfs-server` losing writes when it was stopped or killed. The macOS NFS client could treat writes as saved that the server had not yet saved, so a file synced without error could lose data. The server now keeps those writes on disk and saves them when it starts again ([docs](../docs/file-storage/nfs/#how-files-are-saved)) {{< experimental-badge >}}
- Fix `knot nfs-server` waiting on clients when stopped; it now closes connections and saves what was written {{< experimental-badge >}}
- Fix file storage occasionally failing to save a file on macOS with `invalid argument` {{< experimental-badge >}}
- Make `knot space mirror` safer: an interrupted upload no longer leaves a part-written file in the space, a file is no longer written through an old symlink, and a path that changed between file, folder and symlink now mirrors correctly
- Make `knot space mirror --watch` dependable on large, busy trees: it no longer runs out of open files on macOS, retries failed uploads without holding up other changes, and no longer misses changes made during the initial mirror or while events are lost. A second Ctrl+C now exits straight away
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- `knot space mirror` now mirrors empty folders and permissions in both directions, and sends a permission change alone, such as `chmod +x`, without sending the file again ([docs](../reference/cli/knot/#mirroring-a-directory-tree))
- `knot nfs-server --staging-dir` chooses where writes wait until they are saved ([docs](../docs/file-storage/nfs/)) {{< experimental-badge >}}
- `mkdir`, `chmod` and `rename` modes for the space file write API
{{< /changelog-item >}}

---

{{< version "v0.46.2" >}}

{{< changelog-item "changed" >}}
- Update packages
{{< /changelog-item >}}

---

{{< version "v0.46.1" >}}

{{< changelog-item "added" >}}
- Add PHP 8.6 base images to the template spec wizard: PHP 8.6, FrankenPHP 8.6, FrankenScriptling 8.6 and FrankenScriptling Runtime 8.6. PHP 8.5 stays the recommended version, and the FrankenPHP and FrankenScriptling 8.6 images go without the redis, spx and xdebug extensions until those support PHP 8.6 ([docs](../docs/templates/base-images/))
- Add Valkey 9.2 to the template spec wizard
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- Update the template spec wizard's base images to Adminer 6.3, Mailpit 1.34 and VictoriaLogs 1.54
{{< /changelog-item >}}

---

{{< version "v0.46.0" >}}

{{< changelog-item "changed" >}}
- Update the embedded scriptling to [v0.43.0](https://scriptling.dev/docs/changelog/). Scripts and plugins run faster, use less memory and behave more like Python, which changes some results: errors raise Python's exception types, so `except ValueError` catches what it does in Python; a misspelt keyword argument raises `TypeError` instead of being ignored; a date parsed without an offset is local time rather than UTC; `json.dumps()` raises `TypeError` for a value it cannot encode, so pass `default=str` for the old output; and `type(x)` returns the type rather than its name, so compare with `type(x) is int` or `type(x).__name__ == "int"`. The scriptling changelog lists every change
{{< /changelog-item >}}

---

{{< version "v0.45.1" >}}

{{< changelog-item "fixed" >}}
- Fix `knot admin template import` leaving a template deleted when it matched a deleted template of the same name; the import now overwrites and restores it
{{< /changelog-item >}}

---

{{< version "v0.45.0" >}}

{{< changelog-item "added" >}}
- Let the AI assistant write and run its own scripts against the knot API with the new `run_script` MCP tool, and read the scripting guide with `script_docs`. Scripts run as the user and only read unless the user approves a change. They cannot touch credentials, secrets or accounts, are limited in time, API calls, memory and output, and are recorded in the audit log ([docs](../docs/ai/mcp-tools/#ai-written-scripts))
- Add the Run AI Scripts permission to control who may use `run_script`. It is not part of the Admin role, so grant it through a role you create ([docs](../docs/access-control/roles/))
- Cover the whole API in the script libraries, including the new `knot.event_sink`, `knot.mcp_server` and `knot.tunnel` libraries ([docs](../reference/libraries/))
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- **Breaking:** rename the MCP tool that runs a named script in a space from `run_script` to `run_space_script`. Update any skills or prompts that call it by name ([docs](../docs/ai/mcp-tools/#commands))
- **Breaking:** remove the Link Users permission from the Admin role, as it lets its holder act as any account. Admins who switch between linked users need a role you create with Link Users; existing links keep working ([docs](../docs/access-control/users/#linked-users-fast-user-switching))
- **Breaking:** `knot.space.run()` raises when the command fails or times out, instead of returning as if it succeeded. Pass `check=False` to get the result instead ([docs](../reference/libraries/space/#runname-command-argsnone-timeout30-workdir-checktrue))
- MCP clients such as Claude Desktop and Claude Code now ask before calling tools that set `requires_approval = true`, and the new `always_confirm` setting makes the web assistant ask before every call, with no **Always Allow** ([docs](../docs/scripting/#parameter-schema))
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix looking up the built-in Admin role by its ID, which returned not found
- Fix updating a template variable without a value clearing the value
- Fix updating a remote MCP server without a namespace
- Fix space method calls waiting forever; they now stop after at most 300 seconds, or when the caller goes away
- Fix many `knot.*` script library functions that failed, ignored arguments or returned wrong values, among them `knot.skill`, the `knot.space` file, port and tunnel functions, and `knot.user` and `knot.group` updates resetting storage quotas ([docs](../reference/libraries/))
{{< /changelog-item >}}

---

{{< version "v0.44.0" >}}

{{< changelog-item "changed" >}}
- Update the embedded scriptling to [v0.40.0](https://scriptling.dev/docs/changelog/). The script libraries available in each environment are unchanged, so existing scripts and plugins import what they did before. Scripts now run under scriptling's stricter parser (two statements on one line without `;` and a line indented where no block starts are refused) and `json.loads()` raises `JSONDecodeError` when text follows the JSON value, as Python does
- Build with Go 1.27.4
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix a `scriptling.mercure` subscription ending early when its client was not kept in a variable, as in `mercure.Client(...).subscribe(...)`
{{< /changelog-item >}}

---

{{< version "v0.43.1" >}}

{{< changelog-item "changed" >}}
- Dependency updates
{{< /changelog-item >}}

---

{{< version "v0.43.0" >}}

{{< changelog-item "added" >}}
- Run provisioning steps in a space as root with `become=True`, through sudo, and install packages and run commands with `scriptling.provision.package` and `scriptling.provision.command` ([docs](../docs/spaces/provisioning/#running-as-root))
- Add `scriptling.mercure` to every scripting environment, to publish to and subscribe at Mercure hubs; subscriptions a script leaves open close when it ends ([docs](../docs/scripting/#library-availability))
{{< /changelog-item >}}

---

{{< version "v0.42.1" >}}

{{< changelog-item "fixed" >}}
- Closed dependabot security alerts
{{< /changelog-item >}}

---

{{< version "v0.42.0" >}}

{{< changelog-item "changed" >}}
- **Breaking:** refuse to register a `private` method that lists `groups`, which were ignored; a method that lists `groups` without a `scope` is now `shared` ([docs](../docs/spaces/methods/#visibility))
- **Breaking:** store file modes in the octal form rclone uses. After upgrading, run `knot admin file fsck --repair` once, on one server, to rewrite the modes stored before ([docs](../docs/file-storage/operations/)). **Upgrade to 0.49.0 or later before you do**: until then `--repair` can delete good files ([details](../docs/file-storage/operations/#checking-and-repairing))
- Make the caller of `POST /api/spaces/{id}/emit-event` the event's actor, not the space owner ([docs](../reference/events/webhook-sinks/#actor))
- Speed up authenticated API requests, and document parallel checkout for faster git over NFS ([docs](../docs/file-storage/nfs/#speed))
- Limit usernames of new users to 24 characters, so spaces' web addresses and tunnel addresses fit in DNS; existing usernames are kept ([docs](../docs/access-control/users/))
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Deliver custom events to other users' shared methods that subscribe to them ([docs](../reference/events/json-rpc-sinks/#scope))
- Keep file modes, symbolic links and empty folders through `knot file copy -r` and `sync` ([docs](../docs/file-storage/using-files/))
- Make `knot file sync` much faster on large trees, resume interrupted uploads, and add `--hash-file` to choose where checksums are kept ([docs](../docs/file-storage/using-files/#large-directories))
- Encrypt file content in backups made with `--encrypt-key`, not only the records ([docs](../docs/best-practices/backup-restore/#encrypted-backups))
- Add `server.files.no_sync` to report file storage writes done without forcing them to disk, for drives without power-loss protection ([docs](../docs/file-storage/#enabling-file-storage))
- Report when each version of a file was saved, as `changed_at` and `X-Knot-Changed`, alongside its own modification time
- Add `knot file snapshot` and `POST /api/files/snapshot`, to copy a folder on the server as it was at one moment ([docs](../docs/file-storage/using-files/#working-with-files))
- Add sync projects, to keep folders in step with file storage from a template, a space or the desktop, so a space's code is still there after the space is deleted ([docs](../docs/file-storage/using-files/#sync-projects))
- Add `snapshot`, `move`, `stat` and `set_attrs` to the `knot.files` script library, and `knot.files.sync` to run sync projects from scripts in a space ([docs](../reference/libraries/files/))
- Add an optional `timeout` to `knot.apiclient` requests ([docs](../reference/libraries/apiclient/#functions))
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix NFS mounts hanging or reporting "stale file handle", especially on macOS
- Fix `knot nfs-server` exiting when started while the knot server is unreachable, NFS writes failing with "permission denied" while a knot server restarts, and changes to a large file over NFS being dropped when another client had shortened it
- Fix file storage failing under heavy concurrent writes, and file modes being lost when files were replaced, restored or downloaded
- Fix `knot file sync` missing some edits and waiting indefinitely on stalled transfers
- Fix some script errors in MCP tools and event sinks giving only the HTTP status, not the server's reason
- Refuse a tunnel whose address would be too long for DNS, saying how long its name may be, rather than starting one that can't be reached
- Fix a space's agent logging only to the container's log, and startup and shutdown scripts' output being lost: both now reach the container's log and the space's log ([docs](../docs/spaces/logging/#the-agents-own-logs))
- Fix the web ports of spaces with long names not resolving: an address longer than DNS allows now has the space name shortened, with a hash ([docs](../docs/troubleshooting/dns/#a-space-with-a-long-name-doesnt-resolve))
- Fix operations in a busy space failing after 5 seconds
- Fix re-registering methods sometimes dropping a space's methods
- Fix shell history being lost when a web terminal is closed or an SSH connection drops
{{< /changelog-item >}}

---

{{< version "v0.41.1" >}}

{{< changelog-item "fixed" >}}
- Fixed URL validation
{{< /changelog-item >}}

---

## October 2026

{{< version "v0.41.0" >}}

{{< changelog-item "changed" >}}
- **Breaking:** require the knot command and the server to share major and minor version ([docs](../reference/cli/knot/))
- **Breaking:** tighten knot's cookies — `__Host-` prefix on HTTPS, kept off space web servers, code-server and tunnels — so everyone signs in again after upgrading an HTTPS server; web VNC signs in through a one-time handoff instead ([docs](../docs/configuration/#security-considerations))
- **Breaking:** sign in `knot connect` by approving a code in the web interface, so it works with two-factor authentication, sign-in providers and over SSH; `--username` and `--use-web-auth` are removed ([docs](../reference/cli/knot/#knot-connect))
- Receive API replies as msgpack in the knot command
- **Breaking:** `knot.secret.get()` takes only a complete `op://vault/item/field` reference; the `field` argument and `vault/item` shorthand are removed, and `knot.space.restrictions()` no longer returns `secrets_available` ([docs](../reference/libraries/secret/)) {{< pro-badge >}}
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Add passkey sign-in, with passkeys added and removed from your profile ([docs](../docs/configuration/passkeys/))
- Add `knot nfs-server` to mount file storage buckets over NFSv4 and NFSv3 on macOS, Linux and as Docker, Podman or template volumes ([docs](../docs/file-storage/nfs/)) {{< experimental-badge >}}
- Add a Microsoft Entra ID sign-in provider ([docs](../docs/configuration/oauth/#microsoft-setup)) {{< pro-badge >}}
- Add PKCE to OAuth sign-in for every provider ([docs](../docs/configuration/oauth/#prerequisites)) {{< pro-badge >}}
- Add OpenID Connect back-channel logout ([docs](../docs/configuration/oauth/#back-channel-logout)) {{< pro-badge >}}
- Add `link_by_email` and `insecure_skip_tls` auth provider options ([docs](../docs/configuration/oauth/#full-configuration-reference)) {{< pro-badge >}}
- Assign roles and groups from an OIDC provider's claims with `sync_roles`, matching each role's and group's new Identity Provider Name ([docs](../docs/configuration/oauth/#roles-and-groups-from-the-provider)) {{< pro-badge >}}
- Add `require_sso`, so users linked to a provider must sign in through it ([docs](../docs/configuration/oauth/#requiring-single-sign-on)) {{< pro-badge >}}
- Add `oauth_server`, so MCP clients sign in through an OIDC provider instead of knot ([docs](../docs/configuration/oauth/#mcp-clients-signing-in-through-the-provider)) {{< pro-badge >}}
- Add `check_interval`, so knot checks sign-ins with their provider, ending the sessions of users it refuses and keeping roles and groups up to date ([docs](../docs/configuration/oauth/#checking-sign-ins-with-the-provider)) {{< pro-badge >}}
- Add secret path restrictions to `knot restrict` ([docs](../docs/spaces/restrictions/#limit-personal-secrets-by-path)) {{< pro-badge >}}
- Add downloading to `knot space mirror` ([docs](../reference/cli/knot/#mirroring-a-directory-tree))
- Add the `scriptling.oauth` library to space scripts, to sign in to an identity provider and verify access tokens
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- **Breaking:** verify generic OIDC ID tokens and require `issuer` and `jwks_uri` in discovery ([docs](../docs/configuration/oauth/#how-knot-verifies-a-sign-in)) {{< pro-badge >}}
- **Breaking:** require a verified email to match an OAuth sign-in to an account or `allowed_domains`, and never match one by email to an admin, a TOTP account or one linked to another identity ([docs](../docs/configuration/oauth/#user-experience)) {{< pro-badge >}}
- Start linking a sign-in provider with a POST, so another site can't link an identity to your account; refuse to link while switched to another user; show why a sign-in or account link failed {{< pro-badge >}}
- Stop requesting offline access or storing providers' access and refresh tokens unless `check_interval` is set, clear ones already stored, and time out and size-limit requests to OAuth providers {{< pro-badge >}}
- Only remove an unused, auto-created account when its identity is linked to another account, and clean usernames from sign-in providers to knot's rules, numbering them when taken {{< pro-badge >}}
- Fix logouts being undone by in-flight requests or cluster gossip
- Fix an open redirect after signing in
- Fix `knot space read-file` failing with "path is required", binary files coming back corrupted, and `knot space mirror` running from an empty or missing source
{{< /changelog-item >}}

---

## October 2026

{{< version "v0.40.0" >}}

{{< changelog-item "changed" >}}
- Show a space's CPU in cores as well as its share of what the space may use, and treat a space as busy for idle shutdown from a quarter of a core
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Add space restrictions: a space can keep only chosen buckets, make file storage read-only, switch off personal secrets or lock its processes out of everything else, until lifted from outside, with `knot restrict` ([docs](../docs/spaces/restrictions/))
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix a space's logs going missing when written before its agent connects to the server, or while it reconnects
- Fix space CPU, memory and disk usage, and CPU history, showing the host's figures rather than the space's own
- Fix `knot secret get` failing with an i/o timeout when 1Password takes more than a few seconds to answer, as it does for a mistyped reference {{< pro-badge >}}
- Fix the usage history chart showing disk at 0% for spaces without a disk limit: it now shows the space used, on its own axis
{{< /changelog-item >}}

---

{{< version "v0.39.0" >}}

{{< changelog-item "changed" >}}
- Keep each space's agent forwarding setting in `knot ssh-config update`, including changes made by hand; add `--reset` to apply the defaults again ([docs](../reference/cli/knot/#knot-ssh-config))
- Turn off agent forwarding for spaces shared with you in `knot ssh-config update`
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Add personal secrets: users store their own 1Password token and read their secrets in their spaces {{< pro-badge >}} ([docs](../docs/variables/personal-secrets/))
- Add 1Password service account support to secret providers {{< pro-badge >}} ([docs](../docs/variables/secret-providers/#1password-service-account))
- Add a template option to disable file storage in its spaces ([docs](../docs/templates/managing/#custom-fields-and-features))
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix scripts that check `knot.permission.USE_LOG_SINKS` failing on Knot Core
{{< /changelog-item >}}

---

{{< version "v0.38.2" >}}

{{< changelog-item "changed" >}}
- Tell MCP clients what knot is and how to find its on-demand tools, including through `knot mcp`
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix `knot mcp` not connecting when the server address ends in `/mcp`
{{< /changelog-item >}}

---

{{< version "v0.38.1" >}}

{{< changelog-item "added" >}}
- Add knot to Claude as a custom connector, signing in with OAuth2 ([docs](../docs/ai/mcp/#claude))
{{< /changelog-item >}}

---

{{< version "v0.38.0" >}}

{{< changelog-item "changed" >}}
- **Breaking:** reject pool custom fields that are unknown, leave a required field without a value or template default, or give a select field a value outside its options ([docs](../docs/spaces/pools/#custom-fields))
- **Breaking:** pass each argument of `knot space run`, the `run_command` MCP tool and `knot.space.run()` to the command unchanged, without shell splitting or expansion; give pipes and redirection as one quoted command ([docs](../reference/cli/knot/#running-commands-and-scripts))
- **Breaking:** pass everything after the command in `knot space run` to it, flags included; give knot's own flags before the space name ([docs](../reference/cli/knot/#running-commands-and-scripts))
- Report a failed command: `knot space run` exits with its exit code (124 on timeout) and writes its stderr to stderr, and `run_command` returns `success`, `exit_code`, `error` and the output
- Start new pool members in the background, so creating or starting a pool returns straight away
- Make the pool MCP tools discoverable; `knot mcp --show-all` lists them ([docs](../docs/ai/mcp-tools/))
- Show template names in `knot pool list` and hide Masked values in `knot pool update`
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Add `knot pool create`, with `--lease-time` and `--lease-extensions` for member leases ([docs](../docs/spaces/pools/#creating-a-pool))
- Add pool custom fields, given to each member when it is created or started; set them in the pool form, `knot pool create --custom-field`, `knot pool update`, the API, `knot.pool` and the `create_pool` MCP tool ([docs](../docs/spaces/pools/#custom-fields))
- Add the MCP tools `list_pools`, `acquire_pool_member`, `extend_pool_lease`, `release_pool_member` and `list_pool_leases` ([docs](../docs/ai/mcp-tools/))
- Add lease settings to the `create_pool` MCP tool and to `knot.pool.create()` and `update()` ([docs](../reference/libraries/pool/))
- Serve the server's skills through `knot mcp` ([docs](../reference/cli/knot/#knot-mcp))
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix `knot mcp` not finding or running discoverable tools, and showing no tools instead of an error when the server's MCP endpoint is off
- Fix a command's own short flag being read as a global one, such as `-t` on `knot space run` as `--token`
- Fix `knot space mirror` succeeding when files failed to upload
- Fix importing a template YAML without a maximum uptime
{{< /changelog-item >}}

---

{{< version "v0.37.0" >}}

{{< changelog-item "changed" >}}
- **Breaking:** back up through the API into a folder, and restore into a running new server; backup files made by earlier versions can't be restored ([docs](../docs/best-practices/backup-restore/))
- Template export and import now require the Manage Templates permission and moved to `knot admin template export|import`; `knot template list` remains available to all users ([docs](../docs/templates/managing/))
- Start API tokens with `tk_`, so none can begin with `-`; existing tokens keep working
- Limit usernames of new users to 30 characters ending in a letter or digit
- Use the chat `provider` setting on its own, with `base_url` defaulting to the provider's API; `type` with `base_url` is for other OpenAI-compatible servers, and takes precedence ([docs](../docs/ai/ai-assistant/))
- Match custom field values case-insensitively, ignoring decoration around a pasted reference such as `#1234` or `[1234]`
- Improve accessibility and usability across the web interface, and tidy the login page
- Warn before the web session expires, with the option to stay signed in
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- Add file storage {{< experimental-badge >}}: buckets replicated across the cluster, with sharing, quotas, the Files page, `knot file` commands, the `knot.files` library and an API ([docs](../docs/file-storage/))
- Add S3 access to file storage at `<server>/s3` {{< pro-badge >}}{{< experimental-badge >}} ([docs](../docs/file-storage/s3/))
- Add the Backup Server permission and a `backup` API token scope; a new server creates a Backup User role and gives it, with Admin, to its first user
- Improve usage visualization for the Usage and Users pages
- Add the buckets each user can reach to the Users access overview {{< pro-badge >}}
- Add Grok (xAI) support: set the chat `provider` to `grok`, or use `provider=ai.GROK` with `scriptling.ai` in scripts ([docs](../docs/ai/ai-assistant/))
- Add PostgreSQL as a database; it stores sessions too, so they survive a restart without Redis / Valkey, which still takes the sessions when enabled ([docs](../docs/configuration/storage-systems/postgres/))
- Add two-way and continual sync between a directory and a bucket with `knot file sync --two-way` and `--watch` ([docs](../docs/file-storage/))
- Add `knot file move` (alias `mv`), and move files on the Files page by dragging them onto a folder
- Add the template custom field option Always Show When Creating a Space ([docs](../docs/templates/managing/))
- Cache API tokens and groups to cut database reads
- Suggest the closest commands, with their aliases, when the CLI is given an unknown command
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- Fix new installations failing to create their tables on MySQL 8 and later
- Fix tunnel clients reconnecting after a tunnel was deleted on a busy server
- Fix `knot admin` ignoring `server.redis.hosts`
- Fix creating templates through the API without an idle timeout unit
- Fix the Users page showing no users when one was created without roles or groups
- Fix the chat ignoring `provider` and never sending `reasoning_effort` to the model
- Fix a slow direct connection blocking a port forward from accepting further connections
- Fix syslog lines without a priority, such as web access logs, being logged as errors
- Fix space health checks ignoring the template's timeout and skip SSL verification settings
- Fix `knot.template.update()` turning off VNC on KVM templates
- Fix `knot.role.get()` leaving out plugin permissions, so `knot.role.update()` cleared them
- Fix `knot.stack.list()` reporting every space as not running
- Fix the OAuth provider `scopes` setting being ignored {{< pro-badge >}}
- Fix listing sessions through the API failing when authenticated with an API token
- Fix the chat `temperature` and `max_tokens` settings never reaching the model; with `temperature` unset, the provider's default now applies
- Fix the AI assistant refusing on-demand tools: every approved `execute_tool` or `tool_search` call failed with "not callable from this context"
- Fix a mistyped CLI subcommand running a different command, such as `knot file buket list` running `knot file list`
{{< /changelog-item >}}

---

{{< version "v0.36.2" >}}

{{< changelog-item "fixed" >}}
- **UI stacks**: stack name auto completion on the space form offered no suggestions to users without permission to set space dependencies.

- **UI port forwarding**: the target picker lists other users' spaces that share a port, narrowed to those sharing the remote port entered {{< pro-badge >}}.

- **Apple Containers**: fixed an issue where it wasn't possible to delete the container.
{{< /changelog-item >}}

---

## September 2026

{{< version "v0.36.1" >}}

{{< changelog-item "fixed" >}}
- **The spaces page broke for users with only the share permission**: it requested the user list without being allowed it, and the resulting error stopped the page loading anything. The share permission now grants the user list read the share dialog needs, and the page keeps working if that request fails.

- **UI improvements**: the Clients page command block is readable in dark mode, and share/transfer dropdown avatars load only when opened instead of on every page view.
{{< /changelog-item >}}

---

{{< version "v0.36.0" >}}

{{< changelog-item "added" >}}
- **Outbound network restrictions for server-side scripts**: a new `server.script_net_policy` setting points MCP tool and event sink scripts at a network policy file — the network equivalent of `server.script_fs_allowed_paths`. See [Network Policy](../docs/scripting/network-policy/).

- **MCP over stdio (`knot mcp`)**: run knot as a local MCP server — the command proxies the remote server's `/mcp` endpoint over stdio, authenticating from the stored connection (`--alias`) or `--server`/`--token`, never from the host's config. Also built into the agent binary, so inside a space `knot mcp` connects through the agent socket with no configuration. See [`knot mcp`](../reference/cli/knot/#knot-mcp).

- **MCP Apps in the AI chat**: a tool call linked to a `ui://` resource (the MCP Apps extension) now renders its app view inline in the conversation instead of staying buried in the tool-call disclosure. Remote MCP servers' tools and resources are exposed to the chat too, and the MCP servers management page badges app tools and shows their icons.

- **Skills served over the MCP skills extension**: knot's skills are now exposed the standard way on `/mcp`: `skills/list` and `skills/get`, with each `SKILL.md` readable as a `skill://` resource, scoped to the requesting user's access. The web assistant and the OpenAI-compatible endpoints list available skills in the system prompt — including skills from attached remote MCP servers — and pull the full content on demand. See [Skills](../docs/ai/skills/).

- **Exclusive pool member leases**: `knot pool acquire` checks out one healthy pool member for a caller's exclusive use — shared routing skips it while held, and the holder works with it by its space name, the same way they would ssh to it. The default is the simple allocate → use → release with no timeout; optional lease limits and extension caps cover shared pools and CI, and `release --destroy` swaps the member for a fresh one so the next acquire starts clean. See [Space Pools](../docs/spaces/pools/).

- **Scriptling: `knot.pool` leases**: `acquire(name, time=None, wait=None)`, `extend(space, time=None)`, `release(space, destroy=False)`, `leases(name)` and a `leased()` context manager; extend and release take the member's space name or id, durations accept `"5m"`-style strings or `"none"`. See [knot.pool](../reference/libraries/pool/).

- **Idle auto-stop for spaces**: a new template idle timeout stops a running space after it has had no user activity, an open terminal, SSH or web-port session (even idle), method calls, sustained CPU, and on Pro filesystem writes — for the configured time. Held pool leases are exempt. Set it next to Maximum Uptime in the template form, the API (`idle_timeout`, `idle_timeout_unit`), template export/import, and `knot.template.create`/`update`. See [Managing Templates](../docs/templates/managing/#runtime-limits).

- **Shared ports and cross-user forwarding**: template ports gain a **shared** type (alongside http, https and tcp), not published anywhere but reachable by every user in the same zone through port forwards, addressed as `user--space`. `knot space port forward client 5432 paul--shared-pg 5432`. Forward targets resolve as your own space, your own pool (round-robin across healthy members, leased members excluded), or another user's space/pool on shared ports; access is re-checked on every connection. Templates, pool membership and users are now cached in memory on each node, invalidated on every write. See [Space Forwarding](../docs/spaces/space-space-port-forwarding/).

- **Template port forward wiring** {{< pro-badge >}}: templates can carry port forwards seeded into every new space. Client spaces connect to their services (or a pool) automatically on start. Edited in the Pro template form; available through the API, export/import and `knot.template` everywhere.
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- **The `/mcp` endpoint serves knot's own tools only**: remote MCP servers are no longer federated through the public endpoint, so its tool list describes knot alone and doesn't churn when a remote server is added, removed or changes. The web chat, the OpenAI-compatible endpoints and `knot.mcp` in scripts still list and call remote tools under their namespace prefix; external MCP clients that want a remote server's tools should connect to that server directly. See [Remote MCP Servers](../docs/ai/mcp-remote/).

- **The `get_skill` MCP tool is removed**: skills are no longer exposed as a tool on any surface. External MCP clients use the skills extension instead (`skills/list`, `skills/get`, `resources/read` on the `skill://` URI). The CLI, the `knot.skill` scripting library and the skills API are unchanged.
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- **`knot.mcp` works again**: the scriptling library's `list_tools()`, `call_tool()`, `tool_search()` and `execute_tool()` called API routes that were removed when chat moved to the OpenAI endpoints in February, so every call failed. The routes are back, resolving tools exactly like the web chat: knot's own tools plus remote MCP servers under their namespace prefix. See [knot.mcp](../reference/libraries/mcp/).

- **CSI volume deletes survive an in-flight operation**: Nomad rejects a concurrent delete with `Aborted — an operation with the given Volume ID already exists`; knot now retries for up to five minutes until the earlier operation clears, and if it stays wedged says so — with the remedy — instead of failing with the raw error.

- **The template form could never enable Maximum Uptime**: the unit was submitted as `disabled` for every platform, so the setting silently did nothing regardless of what was chosen.

- **Persistent forwards created on a stopped space never came up**: they stored the target as a space ID, which the proxy rejected, so the forward sat dead after the space started. Targets are now stored by name (`user--space` for other users' targets) and the proxy accepts names, qualified names and IDs.

- **Non-admins got an empty space list from the CLI**: `knot space list` and every other client that calls the spaces API without a `user_id` filter received nothing back, because the endpoint only allowed admins an unfiltered list. An omitted `user_id` now means the requester's own spaces; asking for another user's id still returns nothing without the manage-spaces permission.
{{< /changelog-item >}}

---

{{< version "v0.35.0" >}}

{{< changelog-item "added" >}}
- **KVM virtual machines**: a new template platform that runs spaces as full VMs on KVM-capable nodes — their own kernel and systemd, booted from a cloud-init image, with everything interactive (terminal, VS Code, SSH, scripts, jobs) working as with containers. Bridged or NAT networking per template, persistent stop/start, device passthrough, serial and graphical consoles in the browser, and full spec-wizard support. Nodes advertise the `kvm` runtime automatically. See [KVM Nodes](../docs/configuration/kvm/) and the [VM Specification](../docs/templates/kvm-templates/vm-spec/).
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- **Scriptling**: `knot.space` gains KVM IP support — `create()` and `update()` accept `ip_address`, new `get_ip_address()`/`set_ip_address()` helpers, and every space dict carries `ip_address`; `knot.template` responses expose the KVM network fields.
{{< /changelog-item >}}

{{< changelog-item "added" >}}
- **Tunnel domain everywhere the wildcard domain is**: new `server.tunnel_domain` spec/stack variable with editor autocomplete; the server-info API and `knot.server.info()` now return `tunnel_domain` alongside `wildcard_domain`.
{{< /changelog-item >}}

{{< changelog-item "changed" >}}
- **Spaces list**: the log window action is hidden for KVM spaces — a VM has no container runtime to stream logs from.
{{< /changelog-item >}}

{{< changelog-item "fixed" >}}
- **Tunnels now survive a knot server restart**: instead of giving up after a few seconds, tunnel clients (daemon-mode web tunnels especially) retry with backoff indefinitely and reform the tunnel, same URL, once the server is back.
{{< /changelog-item >}}
