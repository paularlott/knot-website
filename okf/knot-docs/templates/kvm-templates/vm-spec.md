---
description: The YAML virtual machine specification used by KVM templates.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/templates/kvm-templates/vm-spec/
sources:
    - resource: https://getknot.dev/docs/templates/kvm-templates/vm-spec/
status: stable
tags:
    - templates
    - configuration
title: VM Specification
type: Guide
---
# VM Specification

KVM templates use a YAML specification that the template wizard generates and that can be hand-edited. Knot variables like `${{ .user.username }}` resolve at deploy time like all templates.

```yaml
name: <libvirt domain name>
hostname: <VM hostname>
image: <cloud image>
memory: <e.g. 2G>
cpus: <vCPU count>
disk: <overlay size, e.g. 20G>
network:
  mode: <bridged | nat>
  bridge: <host bridge or libvirt network>
  cidr: <network CIDR>              # bridged only
  ip_range_start: <address>         # bridged only
  ip_range_end: <address>           # bridged only
  gateway: <address>                # bridged only, optional
environment:
  - "<variable>=<value>"
devices:
  - <hostdev spec>
restrictions:                       # instead of network: above
  network:
    allow:
      - <host>:<port>
  user_secrets: <true | false>
  ssh_key: <true | false>
  events: <true | false>
  update_custom_fields:
    - <custom field name>
```

Put a space before a `#` comment: `'x' #note`, not `'x'#note`, which is an error.

A KVM template's volumes hold no volumes, but may hold a `sync` block, which the VM's agent runs to keep folders in step with [file storage](../../file-storage.md) buckets; see [sync projects](../../file-storage/using-files.md#sync-projects).

---

## Fields

### `name`
The libvirt domain name. Defaults to `${{ .user.username }}-${{ .space.name }}`.

### `hostname`
The VM's hostname. Defaults to the space name.

### `image`
A cloud-init capable image in qcow2 format, matching the node's architecture: knot creates each space's disk as a qcow2 overlay backed by it, so a raw image doesn't work. The file name doesn't matter; Ubuntu's `.img` cloud images are qcow2 inside. Three forms:

- **Bare name** (`ubuntu-26.04`): resolved against the node's cloud image directory (`--kvm-cloud-image-path`, default `<images path>/cloud-images`). The name is tried as given, then, unless it ends in `.qcow2` or `.img`, with `.qcow2` appended: `ubuntu-26.04` finds `ubuntu-26.04.qcow2`. Stock Ubuntu/Debian/Fedora cloud images work as-is; see [cloud images](../../configuration/kvm.md#cloud-images) for where to download them.
- **URL** (`https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64.img`, `http://` works too): downloaded into the node's base-image cache on first use and reused from then on, so only the first space of that image pays the download. The file name is taken from the last path segment of the URL (query strings are stripped); the cache directory is `--kvm-base-image-path`, which defaults to following the images path (`<images path>/base/`). Downloads are not checksum-verified, so pull from sources you trust. The node must be able to reach the URL (DNS and egress), and the download counts against the first boot's startup time.
- **Path** — a file on the node, as an absolute path (`/var/lib/libvirt/images/base.qcow2`).

The image must have cloud-init installed; a plain server image ignores the provisioning seed entirely.

Changing `image` affects only new spaces.


Spaces keep reading from the image after they're created, so don't replace or delete it while any use it; see [updating a base image](../../configuration/kvm.md#updating-a-base-image).


### `memory`
VM memory, e.g. `2G`. Defaults to 512M when unset.

### `cpus`
vCPU count. Defaults to 1.

### `disk`
Caps the VM disk's virtual size, e.g. `20G`. Empty keeps the base image's size. The disk is a copy-on-write overlay of the base image — space data lives on it and persists across restarts.

### `environment`
Entries written into the agent's environment file inside the VM. Values are single-quoted automatically; spaces and special characters are safe.

### `devices`
Host devices passed through to the VM, in the forms virt-install's `--hostdev` accepts:

- PCI address: `pci_0000_01_00_0`
- USB bus.device, as `lsusb` shows Bus and Device: `2.3` or `002.003`
- USB node device name, as `virsh nodedev-list --cap usb_device` lists it: `usb_1_1`
- vendor:product hex pair: `0x8086:0x1234`

Node device names are written in lower case, as `virsh nodedev-list` lists them. A template save refuses any other form, such as `usb_002_003`, `USB_1_1` or `1.1.1`, for restricted and ordinary VMs alike; an entry written as a template expression isn't checked.

A USB device's bus.device number can change when it is unplugged or the node reboots; vendor:product stays the same but matches only when one such device is attached.

PCI devices (e.g. GPUs) require IOMMU enabled and the device bound to `vfio-pci` on the node; the VM holds the device exclusively while running. The list is edited in the raw YAML and the wizard's Host Devices section.

Devices can be used in a [restricted](#restrictions) VM, but whatever runs in it then controls them, and a passed-through network card gives it a network outside knot's egress proxy; see [host paths, devices and privileges](../restricted-spaces.md#host-paths-devices-and-privileges).

---

## The `network:` block

A KVM spec without a network block is rejected at save time, unless it has a [`restrictions:` block](#restrictions), in which case it must not have one. Its shape depends on the mode.

### `mode: bridged` (default)

The VM attaches to a **host Linux bridge** and carries a **static IP** chosen from the template's range at space creation time, directly reachable on the network.

| Field | Required | Description |
|---|---|---|
| `mode` | recommended | `bridged` when omitted |
| `bridge` | optional | Host bridge name, default `br0`. Must exist on the node with the physical NIC enslaved (see [KVM nodes](../../configuration/kvm.md#bridged-networking)) |
| `cidr` | yes | The IPv4 network the VMs live on, e.g. `192.0.2.0/24` |
| `ip_range_start` / `ip_range_end` | optional | The address range spaces pick their IP from (validated at creation against the range and addresses already in use). Omit both to use the network's whole usable address space — right for a subnet dedicated to VMs; set a range to carve a slice from a shared subnet. Both or neither |
| `gateway` | optional | Defaults to the network's first usable address |

Values must be literal — template variables are rejected, since they're validated at save time and used to validate space IPs at creation time.

### `mode: nat`

The VM attaches to a **libvirt NAT network** (named by `bridge`, default `default`) and gets its address by DHCP. If the network is not active when a space starts, knot starts it with `virsh net-start`; it doesn't mark it to start at boot. No addresses to configure or assign. The VM is only directly reachable from the node itself (`virsh domifaddr <domain> --source lease` shows its address), but the terminal, VS Code and SSH don't need that: they reach the VM over its agent's connection to the knot server. The VM must be able to reach the server's URL and agent endpoint; see [NAT networking](../../configuration/kvm.md#nat-networking).

Static addressing fields (`cidr`, `ip_range_start`, `ip_range_end`, `gateway`) must **not** be set in nat mode; validation rejects them.

NAT is the right choice for laptops and WiFi-only hosts — 802.11 cannot bridge VM traffic onto a wireless LAN.

---

## Restrictions

A `restrictions:` block makes the template's VMs [restricted](../restricted-spaces.md): they get **no network device**, the agent reaches the knot server over vsock, and everything else leaves through the agent's egress proxy to the destinations listed under `network.allow`:

```yaml
name: ${{ .user.username }}-${{ .space.name }}
hostname: ${{ .space.name }}
image: ubuntu-26.04
memory: 4G
cpus: 2
disk: 20G
restrictions:
  network:
    allow:
      - api.anthropic.com:443
      - "*.githubusercontent.com:443"
```

- The spec has **no top-level `network:` block**. `devices` may be used, with care: see [host paths, devices and privileges](../restricted-spaces.md#host-paths-devices-and-privileges). The template is stored with network mode `none`, so spaces get no IP address and the template can back a pool.
- `user_secrets`, `ssh_key`, `events` and `update_custom_fields` work as for containers, and are off by default; see [the restrictions block](../restricted-spaces.md#the-restrictions-block).
- The node needs `/dev/vhost-vsock` and the relay's vsock listener (`server.restricted.vsock_port`, default `3011`). Placement only picks such nodes.

A restricted guest's provisioning differs from a normal VM's:

- virt-install gets `--network none` and a vsock device; there is no guest-agent channel, and `qemu-guest-agent` is not installed (there is no package mirror to install it from).
- The agent archive for the node's architecture is on the cloud-init seed, and the install script copies it from the seed (the ISO labelled `cidata`) to `/usr/local/bin/knot` on every boot, so a restarted space runs the agent of the server that started it. It gives the binary `cap_net_bind_service` with `setcap`, or, without `setcap`, lowers `net.ipv4.ip_unprivileged_port_start` to 53, so the agent's resolver can listen on `127.0.0.1:53`.
- `KNOT_AGENT_DIAL`, `KNOT_EGRESS_PROXY_PORT` and the proxy variables are in the agent's environment, and the spec's `environment` cannot override them; every session, including commands run over SSH, gets the proxy variables from `/etc/environment`, and login shells also from `/etc/profile.d/knot-restricted.sh`.
- `/etc/resolv.conf` is replaced with one naming only `127.0.0.1`, and `/etc/knot/restricted` marks the VM as restricted for knot's own tools.
- No network configuration is written, and the agent's unit doesn't wait for the network.
- The VM display and serial console work as for any VM: libvirt serves them on the host. `virsh domifaddr` has nothing to show.

The cloud image needs cloud-init, the virtio vsock driver (`vmw_vsock_virtio_transport`), `blkid` and `mount`, and `unzip` or `python3`. With no NIC, systemd-networkd's wait for the network would hold up the first boot for its whole timeout (two minutes on Ubuntu); knot hands the guest's systemd a drop-in that ends the wait at once, which systemd 256 and later apply. With an older systemd, the agent connects about two minutes later on the first boot. The Ubuntu 26.04 and AlmaLinux 10 cloud images have been tested.

---

## Provisioning

On first boot, cloud-init configures the VM from a seed knot generates:

- The OS account is the **space owner's knot username**, with sudo, and its password set to the owner's knot service password (console debugging via `virsh domdisplay`; SSH stays key-only with the owner's keys pushed by the agent).
- A username that is already a group in the image (`admin` in the Ubuntu cloud image) gets that group as its primary group. A username that is already an account in the image (a system account such as `games`, any but root) is reused: its home moves to `/home/<username>`, and a `nologin`, `false` or empty shell becomes `/bin/bash`.
- The knot agent is installed to `/usr/local/bin/knot` (re-fetched from the server once per boot, without certificate checks unless the spec's `environment` sets `KNOT_TLS_SKIP_VERIFY=false`; a restricted VM installs it from the seed instead) and runs as the owner via systemd.
- `qemu-guest-agent` is installed in bridged mode so `virsh domifaddr --source agent` can see the static address. Installing it needs a package mirror the VM can reach.
- Network configuration per the `network:` block (static in bridged mode; DHCP fallback in nat mode; none for a restricted VM).

An unchanged space keeps its cloud-init instance-id, and so its SSH host keys, from one start to the next. After a change — IP, name, service password, or any edit to the template — the next start uses a new instance-id: cloud-init applies the change and the VM gets new SSH host keys.
