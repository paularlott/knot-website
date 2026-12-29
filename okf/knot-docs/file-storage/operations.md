---
description: File storage limits, how buckets replicate across the cluster, backups, and checking and repairing storage.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/file-storage/operations/
sources:
    - resource: https://getknot.dev/docs/file-storage/operations/
status: stable
tags:
    - storage
title: Quotas, Replication and Maintenance
type: Guide
---
# Quotas, Replication and Maintenance

 File storage is experimental: its behaviour, commands and on-disk formats may change in later releases.

## Quotas

Each user and group has two file storage limits alongside the other resource limits:

- **File Storage (MB)**, the size of the files in buckets the user owns;
- **Maximum Buckets**, how many buckets the user may own.

A user's limit is their own value plus that of each group they belong to, for each of the two limits separately:

- If the total is **greater than `0`**, that is the limit. The server defaults are **not used**, not even as a floor or a ceiling.
- If the total is **`0`**, the server default applies: `default_quota_mb` for storage and `default_max_buckets` for buckets. Both default to `0`, which means unlimited.

So a user is unlimited only when their own value, every group's value and the server default are all `0`. Once a user or any of their groups has a non-zero value, that user has a limit and can't be made unlimited, as `0` on the user means "use the next level", not "no limit"; and while a server default is set, no user with `0` everywhere can be unlimited either. To give some users more, set a larger value on the user or on a group they belong to. See [Managing Users](../access-control/users.md) and [Managing Groups](../access-control/groups.md).

Usage is counted against the bucket's **owner** — files written by others into a shared bucket count against its owner. The parts of a multipart upload count as they arrive, so uploads that are never completed cannot exceed the quota. An upload that would exceed the owner's limit is refused (`413` from the API, `QuotaExceeded` over S3 on Knot Pro), as is creating a bucket beyond the limit (`TooManyBuckets` over S3). A transfer is refused if the new owner is over either limit, unless forced.

Quotas are enforced by the server receiving the write against its view of the cluster, so simultaneous uploads to different servers can overshoot a limit slightly.

The Users page shows each user's file storage and bucket use in the **Files** column, and the usage view shows both as bars against their limits.

---

## How Replication Works

- Bucket and file records are replicated to every server, newest change wins. A bucket is identified by an id that never changes, so renames and transfers are a change to one record. If two servers create buckets with the same name at the same moment, both keep their files and the one created later is renamed with a suffix such as `-2`. Each server keeps them in an embedded database in the storage directory.
- File content is stored once per server by its SHA-256, so identical files share storage and copies cost nothing.
- Each change is sent to every other server as soon as it is made: a write waits at most 50 ms, so a burst of uploads travels in a few messages rather than one per file, and a single write goes out almost at once. The periodic reconcile below doesn't carry new changes, it only repairs messages that were lost.
- A server that learns of content it doesn't hold streams it over a direct connection from the server that wrote it, or any other server, and verifies the checksum. A transfer that breaks resumes from where it stopped. A read that arrives before the content does fetches it on demand.
- Between [zones](../configuration/cluster-mode.md), content normally crosses once per zone, not once per server: one server in the zone fetches it from the zone it was written in, and the others copy it from that server. If that server is down or stops making progress, the others fetch it across themselves. Every server still ends up with every file, and there is nothing to configure. In Knot Pro , this applies to files kept on all servers; others [stay in their zone](#files-stay-in-their-zone). Someone opening a file that hasn't arrived yet doesn't wait for this: their server fetches it straight away, so a file read at once on several servers can cross more than once.
- Every 30 seconds each server reconciles with a random peer, and a server that rejoins reconciles straight away, so missed updates and outages heal on their own. Each bucket's records are summarised in 64 parts, and only the records of parts that differ are exchanged. A few changes in a bucket of a million files therefore move a few thousand records, not the whole bucket.
- Deletes are remembered for 10 days, the same as deleted records elsewhere in knot, so a server returning from an outage cannot bring deleted files back. One that was off for more than 7 days [refuses to start](../configuration/cluster-mode/replacing-a-server.md#a-server-that-was-off-for-more-than-7-days) until you decide what to do with its data.
- Each server numbers the changes it applies to a bucket, its own and those from other servers, so a client can follow a bucket by asking for what changed since it last looked (`/api/files/changes/{bucket}`, used by `knot file sync --watch` and the VS Code extension) instead of listing it again. The numbering belongs to that server: a client that moves to another server, or follows one that stopped uncleanly (it renumbers on start-up), is told to read the bucket again in full.

## Files Stay in Their Zone

 In a cluster with several [zones](../configuration/cluster-mode.md), a file belongs to the zone of the server it was written through, and every server in that zone keeps a copy. Servers in other zones list the file like any other, and fetch it the first time someone opens it there. That copy then stays until the file is changed or deleted, so only the first read crosses between zones.

There is nothing to choose when creating a bucket. One bucket can hold files of several zones, and a file someone changes from another zone moves to that zone.

| | Where the file is kept |
|---|---|
| The writer's zone has at least `zone_copies` servers with file storage running (`2` by default) | On every server in that zone |
| It has fewer, such as a zone of one server | On every server of the cluster |
| The bucket is set to **Keep on all servers** | On every server of the cluster |
| The file is copied, moved, renamed or put back from a snapshot | Where it was before |
| The file was there before you upgraded, or was restored from a backup | On every server of the cluster, until it's next changed |

This is decided when the file is written, and isn't looked at again if servers are added or removed later. With a single zone, nothing changes: every server keeps every file.


**A file kept in one zone is lost if that whole zone is lost**, unless it was opened in another one. While the zone can't be reached, opening the file elsewhere fails with a message naming the zone. Keep the files you can't do without on all servers, and take [backups](#backups).


### Keeping a Bucket on All Servers

For shared configuration, or files that have to survive the loss of a zone, turn on **Keep on all servers** when you create the bucket, or later with **Edit** on the Files page, or run:

```shell
knot file bucket all-servers configs on
```

Files already in the bucket are then copied to every server. Turning it off removes nothing: files written while it was on stay on every server until they're changed. The bucket's owner and file storage managers can change it.

### Turning It Off for the Cluster

Set `zone_copies = 0` in `[server.files]` on **every** server and restart them. Each server then fetches the files it doesn't have, so make sure there is room for them.

### When a Zone Loses Servers

If a zone has had fewer than `zone_copies` servers for 6 hours, the other zones fetch its files too, from the servers it has left. A shorter outage, such as an upgrade, copies nothing. If none of its servers can be reached there is nothing to copy from, and its files can be opened again once one is back.

### Renaming a Zone

The files keep the old zone's name in their records. Once no server uses that name any more, every zone fetches them, so make sure there is room.

### Shutting Down a Zone for Good

Files kept only in that zone go with it, so have the other zones fetch them first:

1. Set `zone_copies = 0` on every server in the zones that stay, and restart them.
2. Run `knot admin file fsck` on each of those servers until it reports nothing missing.
3. Shut the zone down, then set `zone_copies` back.

## Writing From Several Places at Once

Any number of clients may write to a bucket at once, on any number of servers: from spaces on different hosts, the web interface, the knot command, S3 and NFS.

- **Different files** never get in each other's way. Every write reaches every server, with its content.
- **The same file written at once** from different places, on one server or several, ends the same on every server: the version written last, never a mix of two. Each writer is told its write succeeded, since it did happen before being replaced, as when two programs save one local file in turn. "Last" is decided by the cluster's clock, so it holds across servers.
- **Conditional writes** (`If-Match`, `If-None-Match`, which `knot file sync --two-way` uses so it never overwrites a change it hasn't seen) are checked by the server receiving them, against what it holds at that moment. They don't lock a file across servers: a write on another server a moment earlier may not have arrived yet.
- **Over NFS**, a file is saved whole when a client closes or flushes it, and [locks](nfs.md#nfsv4-or-nfsv3) hold only between clients of the same `knot nfs-server`. Two clients editing one file through different NFS servers, or through NFS and another route, can each overwrite the other's edit. Keep a file that several writers change in place, such as an SQLite database, to one writer, or to clients of one `knot nfs-server`.

This is tested with two clustered servers, each with its own database and storage, taking writes at once: 48 writers making about 90,000 writes to the same 8 files in 40 seconds, while others write files of their own, share content, delete and write over NFS. Every write succeeded, the servers agreed on every file within about 2 seconds of the last write (files of their own within a third of a second), and `fsck` found nothing wrong on either.

## Backups

`knot admin backup` copies buckets, sharing, file details and every file's content, from the running server, into a folder; `knot admin restore` rebuilds a lost server from it, and `knot admin file ls` and `knot admin file restore` list the files in a backup and put one file or folder back without a full restore.

- `backup` and `restore` need the **Backup Server** permission, which administrators don't have unless they are given it, and a token scoped to **Backup** is enough for them.
- `file ls` reads the backup folder alone and needs no server or permission.
- `file restore` puts files back with the modification times and modes they had when backed up.
- `file restore` writes through the files API, as the user the token belongs to: that user needs **Manage File Storage** to restore into other users' buckets, and a scoped token needs the **Files** scope.
- `file fsck --from-backup` needs both **Manage File Storage** and **Backup Server**, and a scoped token needs both the **Files** and **Backup** scopes.

In Knot Pro , a backup taken from any server holds the files of every zone. Those of other zones are read from there without being kept, so the zones have to be reachable, and it takes longer.

See [Backup and Restore](../best-practices/backup-restore.md).

## Checking and Repairing


**Don't use `--repair` on versions 0.37.0 to 0.48.3.** They report sound files of 16 KB to 64 KB as corrupt, and `--repair` deletes their content: for good on a single server, and in a cluster until it's fetched back from another server. Upgrade first. If you've already run it and files can't be read, upgrade, then restore them with `--repair --from-backup`.


`knot admin file fsck` checks a running server's file storage for damage and can repair it:

```shell
knot admin file fsck --server https://knot.example.com --token $TOKEN            # report only
knot admin file fsck --server https://knot.example.com --token $TOKEN --repair   # and fix
knot admin file fsck --deep ...                                                  # also check every file's checksum
knot admin file fsck --repair --from-backup /backups/knot ...                    # and restore content nothing else holds
```

The token belongs to a user with the **Manage File Storage** permission, and `--from-backup` also needs **Backup Server** (a scoped token needs the **Files** scope, and **Backup** too for `--from-backup`). Choose the server with `--server` and `--token`, or `--alias`, as for other commands. It finds:

- file content that is missing from the server, or is damaged (a plain check notices content of the wrong size, `--deep` any change to it), such as after a disk failure or a restore of part of the storage directory;
- reference counts, the queue of content to fetch, the index of deleted files and bucket statistics that disagree with the file records;
- content files and records that nothing uses, and buckets whose owner was deleted;
- file modes in the decimal form knot wrote before 0.42, which are no longer read.

With `--repair`, missing or damaged content is fetched from the other servers in the cluster, counts, indexes and statistics are rebuilt from the file records, buckets of deleted users are removed, and modes are rewritten in the octal form knot and rclone read, changing nothing else about the files. A file whose mode is rewritten counts as changed, so if you deleted it in a synced folder and the sync hasn't passed that on yet, it can come back. If no server holds some content, `--from-backup` restores it from a [backup](../best-practices/backup-restore.md) folder, checked against its checksum. Content is reported as corrupt only after it has been read and its checksum found wrong, and it is never removed: it stays as it is, still readable, until a good copy from another server or a backup replaces it, or the file is written again. In a cluster that happens by itself once a server with a good copy can be reached.

Files [kept in another zone](#files-stay-in-their-zone)  aren't missing: the check only says how many there are. Run it in each zone to check them all.

A check never removes a file record, so a file whose content nothing holds is reported and stays listed, with reads failing, until you restore its content or delete it. Deleting such a file, or its bucket, always works. The command exits with an error while problems remain, so it can run from cron.

A server notices lost content only when a file is read or when fsck runs, so run it on each server after a disk problem. After upgrading to 0.42, and after restoring a backup made before 0.42, run `fsck --repair` once, on one server, to rewrite file modes: the rewritten records reach the rest of the cluster. Until then a file with an old mode shows no mode (0666 over NFS), and a link set up over NFS shows as a folder. A leaf server keeps its own storage, so run it there too. Writes pause briefly while counts are rebuilt, and only if they were wrong.

## Disk Cleanup

Nothing is left behind on disk:

- Deleting or overwriting a file removes its content an hour after no file references it (identical content shared by several files stays until the last goes). For that hour the bucket can take the content back without it being sent again, which is how a renamed file, or a change undone, is synced without uploading it. Content held this way doesn't count against quotas. In Knot Pro , it's held until every server in the other zones has compared its file records with this one since, as one may have renamed or copied the file meanwhile. That normally takes an hour or two, but content stays for as long as another zone is out of touch, up to 10 days. A server that is gone for good is no longer waited for once you [forget it](../configuration/cluster-mode/replacing-a-server.md#forgetting-the-lost-server). The server log names those that have held it up for over a day.
- Deleting a bucket, or a user and with them their buckets, removes its files' content and records straight away on every server.
- An hourly sweep, also run shortly after start-up, removes anything that slipped through: content no file references (for example after a crash between writing and recording it), temporary files of uploads and fetches abandoned for an hour, multipart uploads older than 7 days or whose bucket was deleted, and empty directories.
- Deletion records are removed once they are 10 days old, and the space of removed small files is reclaimed in the background.
- S3 multipart upload parts (Knot Pro) stay on the server that received them until the upload completes, so a client should send all parts of one upload to the same server (behind a load balancer, use sticky sessions).
