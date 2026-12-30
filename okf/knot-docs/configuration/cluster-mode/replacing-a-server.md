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
| Template variables marked local | Come from the other servers in the same zone. If it was the only server in its zone, they **don't come back** |
| Earlier audit log entries | Don't come back |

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

The zone's other servers **don't need a restart**. If the zone always has the same servers, set [`expected_cluster_size`](../cluster-mode.md#zones-of-a-fixed-size) on all of them beforehand, so that spaces can be started within seconds of the new server joining, not only after about six minutes. For a zone of two servers, set both `min_cluster_size` and `expected_cluster_size` to `2`.


In a zone of two servers, restarting either one after a replacement can keep spaces from being started for up to about six minutes, as the lost server is still counted. The same goes for replacing a second one. Spaces that are running carry on. To avoid it, [forget the lost server](#forgetting-the-lost-server) and wait about six minutes first.


The new server counts as a different one, so the old one stays in **Cluster Info** as **Dead**. Servers in other zones drop it after about an hour, those in its own zone when it is forgotten or they have restarted. If its database survived, for example on a separate MySQL or PostgreSQL server, the rebuilt server is still the old one, and its spaces stay on it.

---

## Forgetting the Lost Server

Once the new server is there, an admin can have the others stop counting the lost one: choose **Forget** beside it in **Cluster Info**. The button is only shown to admins, and only for a server that is **Dead**. It takes effect after about six minutes.


Only forget a server that is **gone for good**. If it's only restarting, or still running but cut off from the others, a space could run twice.


Its spaces stay listed, and can still be [moved](#moving-its-spaces). In Knot Pro , those that [move by themselves](#spaces-that-move-by-themselves) do so within a few minutes. Volumes that are on it stay there, so a space that is moved starts without what was on them.

If a server still lists the lost one as **Dead** afterwards, forget it again from that server.

If a zone loses two or more servers at once and is left without a leader, forget them, so that the servers that are left can elect one. It still needs its [`min_cluster_size`](../cluster-mode.md) of servers running.

---

## Moving Its Spaces

A space whose server is offline shows **Host offline**, and says so if you start it. To run it on another server:

1. Edit the space and choose another server under **Node**. This works whatever the template says about migration, and even if the space is still shown as running.
2. Save, then start it.


The space starts with **empty volumes**, and what was on them, or on a KVM space's disk, is **deleted if the old server comes back**. If that server will be back, wait for it instead. Files on [network storage](../node-selection.md#what-happens-to-a-spaces-files-when-it-moves) are left, and the space can use them from its new server.


If the message says the space is **still running** on the old server, only knot has stopped there and people may still be using the space. Start knot on it again, or shut the machine down before moving the space.

### Spaces That Move by Themselves

In Knot Pro , a space that was running moves by itself when its template allows both node migration and auto-restart on failure. The same applies to its volumes. How long that takes depends on what the other servers saw:

| What happened | Its spaces move |
|---|---|
| A server fails while others of its zone are running | After about a minute |
| The servers left have restarted since, and none has seen the lost one | After about an hour, in case it's only slow to start |
| You [forget the server](#forgetting-the-lost-server) | Within a few minutes, or up to about six if the zone's other servers have only just started |
| Only one server is left, and it has restarted since | When you forget the lost server, not before: the one left can't tell whether it's the one that is cut off |

Spaces only move while the zone has a leader, so the zone needs its [`min_cluster_size`](../cluster-mode.md) of servers running. When you start a whole cluster, start all of its servers within an hour, or the spaces of those still missing are moved.

---

## If the Old Server Comes Back

The spaces you moved run only on their new server. The old server removes its copies of them, and deletes the volumes, paths and disks they had on its own storage. Files on network storage are left: see [what happens to a space's files](../node-selection.md#what-happens-to-a-spaces-files-when-it-moves).

To save something from the old server's disk, copy it off **before starting knot there**.

---

## A Server That Was Off for More Than 7 Days

It refuses to start in its cluster. The other servers forget what was deleted after 10 days, so a server that was away for longer could bring deleted files, spaces, users and API tokens back to all of them. Up to 7 days, it starts and catches up by itself. A server that isn't in a cluster always starts.

- **If the message shows a wrong time,** correct the machine's clock and start knot again.
- **If the whole cluster was off, or this is its only server,** nothing was deleted meanwhile: start every server once with `--cluster-force-start`.
- **If it hosts spaces you want to keep,** keep its database, which knows which spaces are its own:
  1. Empty the folder set as `path` under `[server.files]`, if you use file storage. It fills again from the other servers.
  2. Start it once with `--cluster-force-start`.
  3. Look for deleted items that have come back, and delete them again. Check **users and API tokens first**, as a deleted user could sign in again.
- **If it hosts nothing you need,** empty the file storage folder and the server's database, then start it normally. It joins as a new server and gets everything from the others.


**Clearing the database cuts a server off from the spaces it hosts.** They have to be [moved](#moving-its-spaces) as if the server were lost, and start with empty volumes. The old containers and volumes stay on the machine for you to remove. Also check that another server is running and up to date before you clear anything: whatever only this server had is lost.


`--cluster-force-start` can also be set as `force_start` under `[server.cluster]` or as `KNOT_CLUSTER_FORCE_START`. It's meant for one start: remove it once the server is up, or this check no longer protects you. The log warns about it on every start.

---

## Being Ready for It

- Take a [backup](../../best-practices/backup-restore.md) regularly and keep it off the servers. A second server protects against a failed disk, but a mistake, such as a deleted bucket, reaches both.
- Back up what matters in volumes, or keep it in [file storage](../../file-storage.md), which every server holds.
