---
description: Control which server hosts a space via automatic or manual selection.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/node-selection/
sources:
    - resource: https://getknot.dev/docs/configuration/node-selection/
status: stable
tags:
    - deployment
    - configuration
title: Node Selection
type: Guide
---
# Node Selection

Node selection determines which server in the zone will host a space. Knot can automatically select the best server based on availability and runtime requirements, or you can manually specify a server during space creation. For local-container spaces, that assignment can still be changed while the space remains stopped when the template allows node migration.

---

## Overview

When multiple servers are available in a zone, you can choose where a space is deployed:
- **Automatic Selection** (default): Knot selects the best available server
- **Manual Selection**: You choose a specific server when creating the space

If a local-container space has not been started yet, you can still edit it and change the assigned server before the first start. After a space has been started, reassignment is only available for stopped spaces whose template explicitly allows node migration, unless its server is offline or gone: then any space can be [moved to another server](cluster-mode/replacing-a-server.md#moving-its-spaces).

If only one server in the zone can run the space, that server is automatically selected.

---

## Automatic Selection

When creating a space, leave the server selection set to **Auto** to let Knot choose the best server.

### Selection Criteria

Knot evaluates servers in the zone and selects based on the following priorities:

1. **Runtime Requirements**
   - If the template specifies a container runtime, only servers with that runtime are considered
   - If no runtime is specified, Knot uses the auto-detection order (Docker > Podman > Apple Containers unless reordered by `server.enabled_backends`)

2. **Zone Affinity**
   - Only servers in the same zone as the request are considered for local containers (Docker, Podman, Apple Containers)
   - Nomad deployments are handled separately by the Nomad scheduler

3. **Load Balancing**
   - The server with the lowest number of allocated spaces is selected
   - If servers have equal load, one is chosen at random

### Runtime Detection and Configuration

Each server in the zone exposes which container runtimes it supports:
- **Docker**: Detected via `docker info`
- **Podman**: Detected via `podman info`
- **Apple Containers**: Detected via `container system status`

Knot automatically detects available runtimes and picks the first available in this order:

1. Docker
2. Podman
3. Apple Containers (macOS only)

Container backends are probed in the order listed in `server.enabled_backends` (`--enabled-backends`, `KNOT_ENABLED_BACKENDS`); with an empty list (the default) the order is Docker, Podman, Apple Containers. The list is also a platform allowlist, so a non-empty list must name every backend templates may use, `manual` included — see [Available Platforms](../templates.md#available-platforms).

```toml {filename="knot.toml"}
[server]
  enabled_backends = ["podman", "docker", "manual"]
```


If a template specifies a container runtime, only that runtime is used regardless of the global preference order.


Only servers capable of running the space's required runtime are shown as options when creating a space.

For a [restricted](../templates/restricted-spaces.md) template, only servers that can run restricted spaces on the template's runtime qualify: each server advertises those runtimes separately (a Linux server with Docker or Podman on a local unix socket, or with KVM and vsock; a macOS server with Apple containers), and a server running a version without restricted spaces advertises none. See [runtimes and placement](../templates/restricted-spaces.md#runtimes-and-placement).

---

## Manual Selection

To manually select a server for your space:

1. Navigate to the space creation dialog
2. In the server selection dropdown, choose a specific server instead of **Auto**
3. Complete the space creation as normal

### When to Use Manual Selection

- You need to place a space on a server with specific resources
- You're testing deployment on a particular server
- You have affinity requirements (e.g., database and application on the same server)
- A server has specialized hardware or configurations



## Node Affinity

Spaces can be configured with node affinity for persistent placement:

- **Automatic** (default): No specific server preference; Knot chooses based on current load
- **Manual**: Space is assigned to a specific server and will prefer that server on restart

For stopped local-container spaces, you can edit the space and switch the assigned server before starting it. Before first start this is always available; after that it depends on the template's node migration setting. This is the manual migration path in OSS. Automatic failed-node recovery, detecting a failed node and migrating spaces to a live node, requires Knot Pro .

Node affinity is stored with the space configuration and persists across space restarts.

---

## What Happens to a Space's Files When It Moves

Moving a space moves the space, not its files. The server it leaves deletes what the space had on its own disks, straight away or, if it was offline, as soon as it comes back. Files on network storage are left, as the space may be using them from its new server.

| Storage in the template | On the server it leaves | On the new server |
|---|---|---|
| Volume on the server's own disk | **Deleted** | Starts empty |
| NFS or CIFS volume (`driver: local` with a network `type`) | The volume goes, its files stay | The same files |
| Volume of another driver | Left as it is | Depends on the driver |
| Path on a local disk | **Deleted**, with what is in it | Starts empty |
| Path on network storage | Left as it is | The same files, if it is mounted there at the same path |
| Disk of a KVM space, moved off a lost server | **Deleted** if it is on a local disk | A new disk if it was local |
| Files elsewhere in the container | **Deleted** | Start from the image |
| Nomad volumes | Managed by Nomad | Managed by Nomad |

- A path counts as local only when knot recognises its file system as one, such as ext4, XFS, Btrfs, ZFS or APFS. Anything else is left for you to remove.
- Whatever is mounted inside a local path is left, along with the folders leading to it.
- A volume or path that another space on that server uses is left too.
- Deleting a space, rather than moving it, deletes its volumes and paths wherever they are, except a path on network storage that a space on another server uses too. Put the space ID in each path so that [no two spaces share one](../templates/local-containers/volume-spec.md#paths).


**If a server shares out a folder on its own disk**, for example over NFS, that folder is a local disk to that server. Don't use it by its local path in a template whose spaces can move: moving a space off that server deletes the files. Mount the share there as well, and use the mounted path on every server.


### Spaces That Must Keep Running

If spaces should move by themselves when a server fails , keep their files on storage every server can reach: an NFS volume, a path on network storage, or [file storage](../file-storage.md) kept in step with [sync](../file-storage/using-files.md#sync-projects). A space with local volumes starts empty on its new server, and its old files are deleted when the failed server returns, even after a short outage.

A server that has only lost its network connection looks the same as one that has failed. If its spaces were started elsewhere meanwhile, its copies of them and their local files are deleted when the connection is back, including anything saved in them during the outage.

---

## Cluster Considerations

In a multi-server cluster:

- Server load information is updated in real-time
- Automatic selection ensures even distribution across available servers

For high availability, consider:
- Distributing spaces across multiple servers
- Using manual selection for critical services
- Monitoring server resource utilization

---

## Troubleshooting

### No Servers Available

If no servers appear in the selection dropdown:
- Verify servers are online and in the same zone
- Check that the required container runtime is available on at least one server
- Ensure your user has permissions to create spaces on the servers

### Server Not Listed

If an expected server doesn't appear:
- Confirm the server is in the same zone
- Verify the container runtime matches the template requirements
- Check the server's connectivity and agent status

### Wrong Server Selected

If automatic selection chooses an unexpected server:
- Review the backend order in `server.enabled_backends`
- Check current space allocation across servers
- Use manual selection to override automatic behavior
