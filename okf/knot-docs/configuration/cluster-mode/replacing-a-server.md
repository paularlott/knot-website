---
description: What to do when a server in a cluster fails for good, and what comes back.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/cluster-mode/replacing-a-server/
sources:
    - resource: https://getknot.dev/docs/configuration/cluster-mode/replacing-a-server/
status: stable
tags:
    - deployment
    - configuration
    - troubleshooting
title: Replacing a Lost Server
type: Guide
---
# Replacing a Lost Server

When a server in a cluster dies, put a new one in its place: it takes the shared records and every stored file from the others. What was only on the lost server's disk, such as the volumes of its spaces, needs its own backup.

| | On the new server |
|---|---|
| Users, groups, roles, templates, spaces, scripts and other shared records | Come from the other servers |
| [File storage](../../file-storage.md): buckets, files, sharing and snapshots | Comes from the other servers, contents included |
| Spaces that ran on the lost server | Are still listed, but have to be [moved](#moving-its-spaces) |
| Volumes and disks of those spaces | **Lost with the server's disk** |
| Earlier audit log entries, and template variables marked local | Don't come back |

A file saved just before the failure may not have reached another server yet, and is then lost too.

If it was the only server, there is nothing to copy from: [restore a backup](../../best-practices/backup-restore.md#restoring-a-lost-server) instead.

---

## Adding the New Server

1. Make sure the old server won't come back while you work. If it may only be restarting, wait for it.
2. Install knot with the lost server's configuration file: the same `zone`, `server.encrypt` key, cluster `key` and `peers`. It can use the same address.
3. Start it with an empty database and empty file storage. It joins the cluster and fetches the records and files by itself.
4. Check that it is listed in **Cluster Info**, then check its files:

   ```shell
   knot admin file fsck --server https://knot2.example.com --token $TOKEN
   ```

   While files are still being fetched they are reported as missing, so run it again until nothing is. If servers share one address, use the new server's own.

The new server counts as a different one, so the old one shows as offline until it drops off the list, about an hour later. If its database survived, for example on a separate MySQL or PostgreSQL server, the rebuilt server is still the old one, and its spaces stay on it.

---

## Moving Its Spaces

A space whose server is offline shows **Host offline**, and says so if you start it. To run it on another server:

1. Edit the space and choose another server under **Node**. This works whatever the template says about migration, and even if the space is still shown as running.
2. Save, then start it.


The space starts with **empty volumes**: what was on them, or on a KVM space's disk, stays on the old server. If that server will be back, wait for it instead.


If the message says the space is **still running** on the old server, only knot has stopped there and people may still be using the space. Start knot on it again, or shut the machine down before moving the space.

In Knot Pro , spaces move by themselves when their template allows both node migration and auto-restart on failure. The same applies to their volumes.

---

## If the Old Server Comes Back

The spaces you moved run only on their new server. The old server removes its copies of them, but keeps their named volumes, and shuts down KVM spaces and keeps their disks. Anything saved elsewhere inside a container, or on a volume without a name, goes.

- **To get the old files back**, move the space back to that server and start it. It finds its volumes as they were when the server was lost, without the work done since.
- **Copy out any newer work first.** Moving a stopped space between two working servers deletes its volumes on the one it leaves.
- Moving it back needs a template that allows node migration, unless the server the space is on now is offline. KVM spaces can't be moved between working servers.
- **Deleting the space** also deletes the volumes the old server kept.

A server that was off for more than 3 days should have its file storage cleared before it rejoins, as deleted files could otherwise come back: see [file storage in a cluster](../../file-storage/operations.md).

---

## Being Ready for It

- Take a [backup](../../best-practices/backup-restore.md) regularly and keep it off the servers. A second server protects against a failed disk, but a mistake, such as a deleted bucket, reaches both.
- Back up what matters in volumes, or keep it in [file storage](../../file-storage.md), which every server holds.
