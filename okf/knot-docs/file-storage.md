---
description: Store files in buckets replicated to every server in the cluster, from the web UI, the knot CLI, inside spaces, or (Knot Pro) any S3 client.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/file-storage/
sources:
    - resource: https://getknot.dev/docs/file-storage/
status: stable
tags:
    - storage
title: File Storage
type: Overview
---
# File Storage

 File storage is experimental: its behaviour, commands and on-disk formats may change in later releases.

File storage keeps files in **buckets** that are replicated to every knot server in the cluster. Use it to share configuration files between spaces, hand files to teammates, or keep small artifacts close to where you work. Files can be reached through:

- the **Files** page in the web interface;
- the **`knot file`** commands, from your desktop or from inside a space with no configuration;
- the [**`knot.files`**](../knot-reference/libraries/files.md) scripting library, for scripts and MCP tools;
- the files **API** (`/api/files/*`, see the [API reference](../knot-reference/api.md)), with an [API token](api-tokens.md) that can be limited to the **Files** scope;
- an **NFS mount**, on macOS, Linux or as a Docker or Podman volume, served by [`knot nfs-server`](file-storage/nfs.md);
- any **S3 client** (rclone, the AWS CLI, SDKs) at `<server>/s3` .

Every server holds a full copy of every file, so reads are served locally and a server that is offline catches up when it returns. In Knot Pro , a cluster with several zones [keeps each file in the zone it was written in](file-storage/operations.md#files-stay-in-their-zone) instead, and other zones fetch it when it's opened. Because each file is stored on several servers, file storage suits configuration, dotfiles, scripts and modest artifacts rather than bulk data; set [quotas](file-storage/operations.md#quotas) to keep it that way.

---

## Quick Start

Once an administrator has [enabled file storage](#enabling-file-storage) and you have the **Use File Storage** permission, create a bucket and put a file in it. A file in a bucket is written `bucket:path`, the bucket's name, a colon and the file's path inside it, such as `configs:app/settings.toml`; anything without the colon is a local path.

```shell
knot file bucket create configs                    # a bucket of your own
knot file copy settings.toml configs:app/          # upload settings.toml into the app/ folder
knot file ls -r configs:                           # list everything in the bucket
knot file bucket share configs --user alice        # let alice read it
knot file copy configs:app/settings.toml .         # download it again, here or inside any space
```

Alice reaches the bucket by its full name, `paul--configs:` if you are `paul` (see [Bucket names](#bucket-names)). [Using Files](file-storage/using-files.md) covers the Files page and every `knot file` command.

---

## Permissions

Every user can use the buckets shared with them or their groups, at the access the bucket's owner granted, with no permission needed. They find them with `knot file`, over S3 and on the Files page. The Files page appears for users who can own buckets or have at least one bucket shared with them. Owning buckets takes permissions:

| Permission | Allows |
|---|---|
| **Use File Storage** | Create your own buckets, work with their files and delete them. |
| **Share Buckets** | Share your own buckets with users, groups or everyone, and stop sharing them. |
| **Transfer Buckets** | Give your own buckets to another user. |
| **Manage File Storage** | Full access to every bucket, including sharing and transferring any bucket. |

The built-in Admin role has all four. A user who loses **Use File Storage** keeps only the access their buckets' grants give them; a file storage manager can transfer those buckets to someone else. S3 access on Knot Pro needs no separate permission: it reaches exactly the buckets the user can reach otherwise.

---

## Buckets

A bucket belongs to the user who creates it and is private until shared.

### Bucket names

Buckets are namespaced by their owner. You choose a short name of 3–30 lowercase letters, digits and hyphens, starting and ending with a letter or digit and without `--`. The bucket's full name is `<username>--<name>`, with the username lowercased. For example, `configs` created by `paul` is `paul--configs`.

- Refer to **your own** buckets by the short name (`configs`) or the full name (`paul--configs`).
- Refer to **buckets shared with you** by their full name (`alice--configs`).
- Lists show your own buckets by their short name and others' by their full name. This applies on the Files page, in `knot file bucket list` and in an S3 ListBuckets.

Usernames and short names never contain `--`, so the part before the first `--` is always the owner. Two users can each have a `configs` bucket.

A bucket's name follows its owner's username. If an administrator changes a username, the user's buckets are renamed at once, `paul--configs` becoming `pauline--configs`, on every server, and shared users see the new name. The files, shares and quota are untouched, and each rename is recorded in the audit log as a **Bucket Rename**. Update scripts, sync jobs and S3 clients that use the old full name; the short name keeps working for the owner. In the unlikely case that the new name is already taken, the renamed bucket gets a suffix (`pauline--configs-2`).

```shell
knot file bucket create configs
knot file bucket list
knot file bucket info configs
knot file bucket delete configs            # must be empty, with no snapshots
knot file bucket delete configs --force    # deletes its files too
```

### Sharing

The owner chooses, for each user, group or all users the bucket is shared with, whether they get **read-only** access (the default) or **read-write** (`--write`). Changing sharing needs the **Share Buckets** permission and is limited to the owner and file storage managers.

```shell
knot file bucket share configs --group platform-team
knot file bucket share configs --user alice --write
knot file bucket share configs --all
knot file bucket unshare configs --user alice
```

A bucket can be shared with up to 256 users and groups. Sharing with the same user or group again replaces their access, so `share --user alice` after `--write` makes Alice read-only again. Read access allows listing and downloading; write access also allows uploading, changing and deleting files. Buckets you can't access are invisible to you.

Alice then reaches the bucket by its full name:

```shell
knot file ls paul--configs:
knot file cat paul--configs:app/settings.toml
```

### Listing permissions

```shell
knot file bucket permissions configs
```

```
TYPE   NAME           ACCESS
owner  paul           owner
group  platform-team  read
user   alice          write
```

The owner and file storage managers see every grant; anyone else sees the owner and their own access. `knot file bucket list` shows your access to each bucket.

### Transferring

An owner with the **Transfer Buckets** permission can give their bucket to another user, and a file storage manager can transfer any bucket. The bucket moves into the new owner's namespace and is **renamed**: `paul--configs` transferred to `bob` becomes `bob--configs`. Update any scripts, sync jobs or clients that use the old name. Files and shares move with it, nothing is copied, so even a bucket of millions of files transfers at once, and the old name is free again.

The new owner needs the **Use File Storage** permission (or Manage File Storage) but not Transfer Buckets. The Files page lists only users who qualify. A file storage manager can also transfer a bucket to themselves, for example to take back one they gave away.

The content then counts against the new owner's quota. The transfer is refused in three cases:

- The new owner doesn't have permission to use file storage.
- The new owner is over their bucket or storage limit. A file storage manager can override this with `--force`.
- The new owner already has a bucket with that short name.

```shell
knot file bucket transfer configs bob
```

### Deleting a user

Deleting a user deletes the buckets they own, with their files, along with their spaces and other resources; their access to buckets shared with them is removed. Transfer any bucket worth keeping to another user first.

Should a user ever be deleted without their buckets going, each server notices within the hour and removes them, logging a warning. A bucket whose owner isn't in the user database at all is only logged, since a new user may not have replicated to that server yet; an administrator can transfer or delete it.

---

## Scripting

Scripts, MCP tools and event sinks reach the same buckets through the [`knot.files`](../knot-reference/libraries/files.md) library, with the same access rules as the `knot file` commands:

```python
import knot.files as files

files.write_file("configs", "app/settings.toml", "debug = true\n")
print(files.read_text("configs", "app/settings.toml"))
for f in files.list_files("configs", "app/")["files"]:
    print(f["key"], f["size"])
```

---

## Enabling File Storage

File storage is off until a storage directory is set. Set it on each server that should store files:

```toml
[server.files]
path = "/var/lib/knot/files"
# default_quota_mb = 0    # quota only for users with no user or group limit, 0 = unlimited
# default_max_buckets = 0 # bucket limit only for users with no user or group limit, 0 = unlimited
# no_sync = false         # don't force writes to disk before reporting them done; see below
# zone_copies = 2         # Knot Pro: servers a zone needs to keep its files to itself, 0 = every server gets every file
```

| Setting | Flag / environment | Meaning |
|---|---|---|
| `path` | `--files-path` / `KNOT_FILES_PATH` | Storage directory. File storage, and on Knot Pro the S3 endpoint, are off when it is not set; remove it to turn them off. |
| `default_quota_mb` | `--files-default-quota-mb` / `KNOT_FILES_DEFAULT_QUOTA_MB` | Quota, in MB, used only for users whose own and group limits are all 0; any non-zero user or group value replaces it. Default `0` (unlimited). |
| `default_max_buckets` | `--files-default-max-buckets` / `KNOT_FILES_DEFAULT_MAX_BUCKETS` | How many buckets a user may own, used only when their own and group limits are all 0; any non-zero user or group value replaces it. Default `0` (unlimited). |
| `no_sync` | `--files-no-sync` / `KNOT_FILES_NO_SYNC` | Report writes done without forcing them to disk first. Default `false`. |
| `zone_copies`  | `--files-zone-copies` / `KNOT_FILES_ZONE_COPIES` | How many servers with file storage a zone needs for files written there to [stay in it](file-storage/operations.md#files-stay-in-their-zone). With fewer, and with `0`, they go to every server. Default `2`. Set the same value on every server. |

Every write is forced to disk before it is reported done, so a write that was reported successful survives a crash or power loss. Writes arriving together share one flush. On drives with power-loss protection, as server and datacenter SSDs have, a flush costs tens of microseconds and there is nothing to gain by skipping it. On drives without it, as most desktop and laptop drives are, a flush takes around a millisecond, which adds up when files are written one after another: a `git clone` of 1,600 files over [NFS](file-storage/nfs.md#speed) takes about a fifth less time with `no_sync`.

With `no_sync`, a crash or restart of the knot server still loses nothing, as the system holds what was written; a crash of the machine itself or a power cut can lose the last writes that were reported done, and can leave a file's record without its content, which [`knot admin file fsck`](file-storage/operations.md#checking-and-repairing) reports. In a cluster, another server that already had those writes gives them back. The server logs a warning at start when it is set. Use it where the speed matters more than the last moments of writes, such as a development server on a desktop machine.

The directory holds an embedded database with the bucket and file metadata and the content of files up to 64 KB, a folder of files for larger content, and in-progress multipart uploads; give it room for every user's files. Keeping small files beside their metadata makes millions of small files cheap: the server starts within moments however many there are, and its memory use doesn't grow with their number. Servers without file storage answer file requests with `503 file storage is not enabled on this server` and don't serve `/s3`.

In a cluster, servers with file storage find each other automatically and replicate over the cluster transport: a change to a bucket or file is sent to the others as soon as it is made (within a fraction of a second), with a reconcile every 30 seconds as a safety net for anything missed, and a server missing a file's content streams it directly from a peer over the same transport, secured like the rest of the cluster traffic (the cluster key on the gossip port, or TLS when `advertise_addr` is an `https://` URL). No extra ports or configuration are needed.

### Leaf nodes

A leaf node's buckets are local to it. Files never replicate between a leaf and its origin servers, in either direction. Leaves reach their origin over the leaf protocol, which carries no file data. Each server also advertises whether it is an origin or a leaf and only exchanges files with servers of the same kind. On a leaf, every user has full use of their own buckets: creating, sharing and transferring them needs no permission, as with spaces on a leaf.

---

## More

- [Using Files](file-storage/using-files.md): the Files page and the `knot file` commands
- [S3 Access](file-storage/s3.md) : use rclone, the AWS CLI or any S3 client
- [Quotas, Replication and Maintenance](file-storage/operations.md): limits, how files replicate, backups, checking and repairing
