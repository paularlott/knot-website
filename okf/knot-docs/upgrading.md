---
description: How to upgrade a knot server or cluster, and what to check before moving to 0.49.0.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/upgrading/
sources:
    - resource: https://getknot.dev/docs/upgrading/
status: stable
tags:
    - upgrading
    - cluster
title: Upgrading
type: Guide
---
# Upgrading

How to upgrade a knot server or cluster, and what to check first.

---

## Before Any Upgrade

1. **Read the notes for the version you're moving to**, below or in the [changelog](/changelog/).
2. **Take a [backup](best-practices/backup-restore.md).** It doesn't include the contents of space volumes or the server's configuration file, so copy those separately if you need them.
3. **Upgrade the server**, then check that it starts and that its log has no errors.

---

## Upgrading to 0.49.0

Start with these, then read the parts that match your setup:

- **Don't run `knot admin file fsck --repair` before you upgrade**
- **In a cluster, stop every server before you start any on 0.49.0**
- **[Once you've upgraded](#once-youve-upgraded)**, there are a few things to do


**In versions 0.37.0 to 0.48.3, `knot admin file fsck --repair` can delete good files** of 16 KB to 64 KB, for good on a single server. It's safe from 0.49.0 on. If you've already run it, see [what to do](file-storage/operations.md#checking-and-repairing).


### Clusters

- **Stop every server before you start any on the new version.** Old and new servers can't run together: both could start the same space.
- **Check `min_cluster_size`.** It must be more than half of the servers the zone will ever have, so 2 for up to three and 3 for four or five. The earlier advice was wrong ([docs](configuration/cluster-mode.md)).
- **In a cluster with several zones, new and changed files now stay in the zone they're written in**, and other zones fetch them when they're opened. If you count on another zone having a copy, turn on **Keep on all servers** for the bucket, or set `zone_copies = 0` in `[server.files]` on every server to keep everything everywhere as before. Files you already have stay on every server until they're changed, and zones with a single server aren't affected ([docs](file-storage/operations.md#files-stay-in-their-zone)). 
- **Check variables marked local.** They're now shared by all servers in a zone, not kept on one server. If servers in a zone have different local variables with the same name, the one changed most recently is used on all of them ([docs](variables/user-defined-variables.md)).
- **A server that has been away from its cluster for more than 7 days won't start** until you clear its storage or force it, as it could bring deleted files, spaces and users back. This applies once it has run on 0.49.0 ([docs](configuration/cluster-mode/replacing-a-server.md#a-server-that-was-off-for-more-than-7-days)).

### Leaf Servers

- **A leaf server with a cluster `advertise_addr` won't start.** Before, it ran without ever connecting to its origin server. Remove `advertise_addr`, or the `[server.origin]` settings if it should be in the cluster.

### Start Command, Addresses and Proxies

- **Remove `--terminal-webgl` from the command that starts the server**, or it won't start. The web terminal now uses WebGL whenever the browser supports it; the old config setting and environment variable can stay.
- **Behind a reverse proxy, set `server.url` to the address people use**, or have the proxy pass `Host` or `X-Forwarded-Host`. Otherwise terminals and logs won't open, and over plain HTTP changes are refused too. If you use a wildcard domain, the proxy must pass `Host`.
- **code-server now needs a [wildcard domain](configuration.md#space-web-addresses).** It opens at `<user>--<space>--code.<wildcard domain>`, and settings the browser kept for the old address start fresh.

### Databases

- **PostgreSQL 14 is no longer supported**; use 15 or later. With `sslmode` set to `verify-ca` and no root certificate installed, the database's host name must now match its certificate.
- **Some space names change when the server first starts** (PostgreSQL, BadgerDB and Redis). If a user has both `App` and `app`, one becomes `App-1`, and an alternative name on two spaces stays with only one. The server log lists each change, and any space you need to rename yourself.

### Templates, Spaces and Stacks

- **Custom field values over 1 MiB and some KVM device names are refused**: the template or space can't be saved or restored until it's fixed. Write `usb_002_003` as `002.003`, and `USB_1_1` as `usb_1_1`.
- **In a template, a comment straight after a quoted value (`'x'#note`) is now an error.** Put a space before the `#`.
- **A space or pool can't be moved to another template** by a script, the API or a restore. Editing its template still updates it.
- **Starting a stack now keeps to the owner's compute units, and to the templates' schedules**, as starting a single space does. Nothing in the stack starts if one of its spaces can't. A pool keeps to them as well: members there is no room for stay stopped, and knot says how many.
- **A pool's space can no longer be transferred to another user**, which left the pool one short.
- **Removing a Docker or Podman space's container also removes its anonymous volumes**, such as an image's `VOLUME`. Named volumes are kept.

### Files and S3

- **S3 requests knot doesn't support are refused** instead of being taken for a plain upload or delete, which could destroy the file. So are uploads that ask for encryption with your own key or an object lock, which were never applied ([docs](file-storage/s3.md#supported-operations)). 
- **`knot file sync --delete` passes on every deletion**, even when most of the files go. It still refuses when one side starts out empty, such as a disk that isn't mounted ([docs](file-storage/using-files.md#safety)).

### Users and Permissions

- **You can only give roles whose permissions you hold**, unless you're an admin, and transferring someone else's space also needs Manage Spaces.
- **Two groups can't have the same name.**

### Once You've Upgraded

- **If you use file storage**, run `knot admin file fsck --repair` once on each server to clear old leftovers. It's safe from this version on.
- **If anyone else can read your audit log or its backups**, replace your API tokens. The log held them in full when they were created or changed.
- **If you've given presigned S3 upload links to people you don't fully trust**, check what was stored through them. In versions 0.37.0 to 0.48.3 such a link could be used to copy any file its creator could read. 
- **If you have a cluster or leaf servers on BadgerDB or Redis**, save each protected template variable again: they could arrive unreadable on the other servers.
- **If you have leaf servers**, check them for users you don't recognise, as anyone who could reach a new one could create its first admin until it had synced. Change any webhook secret you want to be sure of too: leaf servers were sent other users' webhooks, secrets included.

The [full list of changes](/changelog-archive/v0-49-0/) has every security fix in this release.
