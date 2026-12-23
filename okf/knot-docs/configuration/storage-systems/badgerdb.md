---
description: Configure the embedded BadgerDB database for single and multi-server deployments.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/storage-systems/badgerdb/
sources:
    - resource: https://getknot.dev/docs/configuration/storage-systems/badgerdb/
status: stable
tags:
    - storage
    - configuration
title: BadgerDB
type: Guide
---
# BadgerDB

The Knot server can be configured to use the embedded BadgerDB for its database. BadgerDB is production-ready and works well for single-server and multi-server deployments (data is synced between servers via gossip protocol). To enable BadgerDB, update the configuration file as shown below.

---

### Configuration

To use BadgerDB, set `badgerdb.enabled` to `true` in the configuration file and specify the storage path:

```toml {{filename="knot.toml"}}
[server.badgerdb]
  enabled = true
  path = "/badgerdb/"
```

The same settings via flags or environment variables:

```shell
knot server --badgerdb-enabled --badgerdb-path /var/lib/knot/badger
```

| Config | Flag | Environment |
|---|---|---|
| `server.badgerdb.enabled` | `--badgerdb-enabled` | `KNOT_BADGERDB_ENABLED` |
| `server.badgerdb.path` | `--badgerdb-path` | `KNOT_BADGERDB_PATH` |

---

### Configuration Parameters

- **`enabled`**: Must be set to `true` to enable the use of BadgerDB.

- **`path`**: The directory, `./badger` by default, where BadgerDB files will be stored. This directory **must** be mounted to persistent storage to ensure configurations are preserved between restarts of the Knot server.

---

### Disk Space

BadgerDB reserves space in advance, so a file listing shows over 600 MB even for a new database. Most of it is empty: `du -sh` shows what is really used. Backup and copy tools that don't handle sparse files write out the full size.

Keep some disk space free: when the disk fills up, the server can crash. It logs a warning when free space falls below 1 GB (on a disk smaller than 10 GB, below 10% or 256 MB, whichever is more), and repeats it every hour until there is more space.

With less than 128 MB free the server doesn't start, and the error names the directory. Free some space, then start it again. The same checks cover the disk that holds [file storage](../../file-storage.md).

---

### Sessions

BadgerDB doesn't store sessions. Without Redis / Valkey, sessions are held in memory on each server, so restarting the server signs users out. To keep users signed in across restarts, use [PostgreSQL](postgres.md) or enable [Redis / Valkey](redis.md) alongside BadgerDB for sessions.
