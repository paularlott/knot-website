---
description: The YAML schema for volumes and managed host paths used by local container templates and standalone volumes.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/templates/local-containers/volume-spec/
sources:
    - resource: https://getknot.dev/docs/templates/local-containers/volume-spec/
status: stable
tags:
    - templates
    - storage
    - configuration
title: Volume Specification
type: Guide
---
# Volume Specification

Local Container templates and local standalone volumes use the same `volumes` YAML schema for `container`, `docker`, `podman`, and `apple` platforms. Templates can also define managed host paths with `paths`.

The definition is a top-level `volumes` map whose keys are the local volume names:

```yaml
volumes:
  workspace:
  cache:
paths:
  - workspace-${{ .space.id }}
  - ~/knot-workspaces/${{ .space.id }}
  - /storage/${{ .space.id }}/data
```

---

## Volume Specification Details

### **volumes**

A map of local volume names to create. When a space or volume is started, Knot instructs the selected container runtime to create these volumes automatically.

For template volume definitions you can define multiple entries. For standalone volumes the definition must contain exactly one volume.


When knot removes a Docker or Podman space's container, it also removes any volumes the image made for itself (its `VOLUME` paths). To keep that data, mount a named volume at that path.


### **paths**

A list of host directories to create before a local-container space starts and remove when the space is deleted. Use paths when the container should bind mount a host directory instead of using a runtime-managed named volume.


**Put the space ID in every path**, as in `/storage/${{ .space.id }}/data`. knot deletes the directory and everything in it with the space, so each space needs its own. This matters most on storage that several servers share, such as NFS.

A username or user ID alone isn't enough, as all of that user's spaces would use the same directory. Nor is a space name, which can be changed and used again.

If spaces should share a directory, create it yourself and mount it in the container specification without listing it in `paths`. knot then never creates or deletes it.


Path resolution follows the agent process:

- `~/example` is created under the server user's home directory.
- `/example` is treated as an absolute path.
- `example` is relative to the agent working directory.

On Docker and Podman, knot also removes files in the directory that the container's root user made, even when knot itself doesn't run as root. If something can't be removed, the space is still deleted, and the server log names the directory to remove by hand.

Declare the path in the template volume definition, then reference the same value as the source in the container specification:

```yaml
paths:
  - workspace-${{ .space.id }}
```

```yaml
volumes:
  - workspace-${{ .space.id }}:/workspace
```

Standalone volumes do not support `paths`; they must contain exactly one entry in the `volumes` map.

### **driver** and **driver_opts**

A volume can be made with a volume driver and its options, as `docker volume create --driver ... --opt ...` and a Compose file's `driver_opts` do. They are supported on the `docker` and `podman` platforms, and on `container` templates when the space runs on Docker or Podman; Apple Containers has no volume drivers, so its templates and volumes are refused with them.

```yaml
volumes:
  <volume name>:
    driver: <driver, default local>
    driver_opts:
      <option>: <value>
```

`driver` defaults to `local` when `driver_opts` is given.

### **sync**

A template's volumes can hold a `sync` block: a list of sync jobs that every space made from the template runs, keeping folders of the space in step with [file storage](../../file-storage.md) buckets, so a space can be deleted and made again with its files back. See [sync projects](../../file-storage/using-files.md#sync-projects). With sync alone, changes that haven't reached the bucket are lost when the space stops: [use a volume as well](../../file-storage/using-files.md#keep-unsent-changes-on-a-volume) if that matters.

```yaml
volumes:
  cache:
sync:
  - local: ~/src
    remote: code:projects/${{ .space.name }}/
    snapshot: code:templates/go/
```

---

## Renaming Spaces and Users

A space keeps its volumes and folders when it is renamed or transferred, or its owner's username or email changes. They keep their original names in the runtime. If another space later takes the old name, its volumes have its space ID added.

knot refuses the change when it can't match the template's volumes to the new name or owner. If a space starts with volumes that may be from an earlier name but can't be matched, knot keeps them until the space is deleted, logs a warning naming them, and doesn't give them to other spaces.

A volume or folder that several spaces use is deleted with the last of them.

---

## NFS Volumes

The `local` driver's `nfs` type mounts an NFS export as a volume, so each space can have a [file storage bucket](../../file-storage.md) mounted, served by [`knot nfs-server`](../../file-storage/nfs.md). Docker or Podman mounts it when the space starts; nothing is needed in the image.

This template mounts the bucket `configs` at `/configs` in every space, over NFSv4, from a `knot nfs-server` running on the same Mac as Docker Desktop or OrbStack (on Linux, use `addr=127.0.0.1`):

**Volumes:**

```yaml
volumes:
  ${{ .space.name }}-configs:
    driver: local
    driver_opts:
      type: nfs
      o: addr=host.docker.internal,port=2049,vers=4.0
      device: ":/configs"
```

**Container specification:**

```yaml
container_name: ${{ .space.name }}
image: alpine
volumes:
  - ${{ .space.name }}-configs:/configs
```

- `type` is `nfs`.
- `o` is the mount options: `addr`, the address of `knot nfs-server` (`host.docker.internal` reaches the host from Docker Desktop and OrbStack; on Linux, Docker mounts from the host itself, so use `127.0.0.1` for a `knot nfs-server` on the same machine, or another machine's address, allowing the Docker host there with `--nfs-allow`), its `port`, and the NFS version, `vers=4.0`, or for NFSv3, `mountport=<port>,nfsvers=3,tcp,nolock`.
- `device` is the export to mount, `:/` followed by the path: `":/"` for every bucket, `":/configs"` for one bucket, `":/configs/app"` for a folder in it. An `nfs` volume without a `device` is refused when the template is saved.

The volume belongs to the space: it is unmounted and removed when the space is deleted, and the files stay in their bucket. Every space mounting the volume reaches the files of the one user `knot nfs-server` acts as, not those of the space's owner, and [space restrictions](../../spaces/restrictions.md) don't apply to it. A volume the space already has is not made again when the template changes, so to change an NFS volume's options for an existing space, give the volume a new name.

The files' owner seen in the space is set by `knot nfs-server` (see [ownership](../../file-storage/nfs.md#ownership-and-permissions)): for spaces that run as root, start it with `--uid 0 --gid 0`.
