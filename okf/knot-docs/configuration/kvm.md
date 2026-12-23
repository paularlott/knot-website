---
description: Preparing and configuring nodes to run KVM virtual machine spaces.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/kvm/
sources:
    - resource: https://getknot.dev/docs/configuration/kvm/
status: stable
tags:
    - configuration
    - deployment
title: KVM Nodes
type: Guide
---
# KVM Nodes

KVM spaces run on cluster nodes that advertise the `kvm` runtime. This page covers preparing a node and the server configuration options that control KVM behaviour.

---

## Preparing a Node

A node advertises `kvm` when all of the following are true:

- `/dev/kvm` exists (virtualization enabled in firmware)
- `virsh` and `virt-install` are installed
- the knot user can reach the `qemu:///system` libvirt daemon (knot runs `virsh --connect qemu:///system list` to check)

Spaces also need, though the node advertises `kvm` without them:

- `qemu-img`, which knot runs to create each space's disk as an overlay of its base image
- an ISO tool for the cloud-init seed: `genisoimage`, `mkisofs` or `xorriso`

On a Debian/Ubuntu node:

```sh
# x86_64; on arm64 use qemu-system-arm instead of qemu-system-x86
sudo apt install qemu-system-x86 qemu-utils libvirt-daemon-system virtinst genisoimage
sudo usermod -aG libvirt <knot-user>
```

`qemu-system-x86` provides QEMU with KVM support, and `qemu-utils` provides `qemu-img`.

Joining the `libvirt` group takes effect only for new logins: log the knot user out and back in, and **restart the knot server**, since a running process keeps the groups it started with. Until then `virsh` can't reach the daemon and the node doesn't advertise `kvm`. Nodes check their runtimes every 30 seconds, so once the server has restarted with the group, `kvm` shows up without anything else.

Once up, the node lists `kvm` among its runtimes on the cluster info page, and KVM templates become schedulable there.

For [restricted KVM spaces](../templates/restricted-spaces.md), the node also needs vsock: load the `vhost_vsock` kernel module (`sudo modprobe vhost_vsock`) so that `/dev/vhost-vsock` exists.

### Storage permissions

Knot needs to create per-space directories under its images path, and the qemu user must be able to traverse every parent directory. The simplest arrangement is the default images path inside libvirt's tree, pre-created and owned by the knot user:

```sh
sudo mkdir -p /var/lib/libvirt/images/knot/cloud-images
sudo chown -R <knot-user>:<knot-user> /var/lib/libvirt/images/knot
```

knot does not need to run as root. libvirt's dynamic ownership chowns each VM's disk and seed to the qemu user when the domain starts, so the standard `/var/lib/...` parents (already world-traversable) work as-is.

If you keep images under a home directory instead, grant the qemu user (`libvirt-qemu` on Debian/Ubuntu, `qemu` on Fedora) search permission on every parent — home directories are commonly `0750`, which fails with `Cannot access storage file ... Permission denied`:

```sh
sudo setfacl -m u:libvirt-qemu:--x /home/<user>
```

Templates whose `image:` is an `http://` or `https://` URL download the base into the cache directory (`--kvm-base-image-path`, default `<images path>/base/`) on first use and reuse the cached file afterwards. To pre-seed a node (or to control exactly what runs on it), drop the qcow2 into that directory named as the URL's last path segment, or into the cloud-images library and reference it by bare name.

### Cloud images

Drop cloud-init capable images in qcow2 format (matching the node's architecture) into `/var/lib/libvirt/images/knot/cloud-images`, or point `--kvm-cloud-image-path` at your library. A spec's bare `image:` name resolves there: the name is tried as given and, unless it ends in `.qcow2` or `.img`, with `.qcow2` appended, so `ubuntu-26.04` finds `ubuntu-26.04.qcow2`. Images must have cloud-init installed; stock cloud images from Ubuntu, Debian and Fedora all qualify.

The [template spec wizard](spec-wizard.md#kvm-images) suggests the images in this directory as you fill in a KVM template's **Image** field. The suggestions come from the server you're using, and each node has its own directory: put the image on every node that runs the template.

Ubuntu publishes its cloud images at [cloud-images.ubuntu.com](https://cloud-images.ubuntu.com/) as `<codename>-server-cloudimg-<arch>.img`; despite the extension, they are qcow2. For Ubuntu 26.04 (Resolute) on x86_64:

```sh
sudo -u <knot-user> curl -fL -o /var/lib/libvirt/images/knot/cloud-images/ubuntu-26.04.qcow2 \
  https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64.img
```

Templates then use `image: ubuntu-26.04`. On arm64 nodes, download `resolute-server-cloudimg-arm64.img` instead.

Other distributions publish cloud-init capable qcow2 images too:

| Distribution | Official images | Which file |
|---|---|---|
| Ubuntu | [cloud-images.ubuntu.com](https://cloud-images.ubuntu.com/) | `<codename>-server-cloudimg-<arch>.img` |
| Debian | [cloud.debian.org](https://cloud.debian.org/images/cloud/) | `debian-<version>-genericcloud-<arch>.qcow2`; the `nocloud` images don't have cloud-init |
| Fedora | [fedoraproject.org](https://fedoraproject.org/cloud/download) | `Fedora-Cloud-Base-Generic-<version>.<arch>.qcow2` |
| AlmaLinux | [repo.almalinux.org](https://repo.almalinux.org/almalinux/10/cloud/) | `AlmaLinux-<version>-GenericCloud-latest.<arch>.qcow2` |
| Rocky Linux | [dl.rockylinux.org](https://dl.rockylinux.org/pub/rocky/10/images/) | `Rocky-<version>-GenericCloud-Base.latest.<arch>.qcow2` |

Ubuntu and Debian name the architecture `amd64` or `arm64`; the others use `x86_64` or `aarch64`.

When a VM starts, libvirt changes the ownership of its disks to the qemu user, and that includes the base image the space's disk is backed by. Expect the files in the cloud image library to end up owned by `libvirt-qemu` (Debian/Ubuntu) or `qemu` (Fedora) once a space has used them.

### Updating a base image

A space's disk holds only what has changed since the space was created; everything else is read from the base image.


Don't edit, replace, move or delete a base image while any space uses it, even a stopped one, or that space's disk stops working.


To move to a newer image:

1. Save it under a new file name, such as `ubuntu-26.04-2.qcow2`. Downloading over the old file breaks the spaces that use it.
2. Set the template's `image:` to the new name. New spaces use the new image, and existing spaces stay on the old one.
3. Delete the old image once no space uses it.

An image downloaded from a URL is kept in the cache and not downloaded again, even when a newer one is published at the same address. For a newer image, use a URL with a different file name, or save it to the cloud image library as above.

To see which base image each space on the node uses:

```sh
for d in /var/lib/libvirt/images/knot/*/disk.qcow2; do
  echo "$d: $(sudo qemu-img info -U "$d" | grep '^backing file:')"
done
```

When you back up a space's `disk.qcow2`, back up its base image too: neither the space's files nor its system can be read without it.

---

## Networking

### Bridged networking

Bridged mode requires a host Linux bridge with the physical NIC enslaved — the bridge is the VM's path onto the LAN. With netplan, move the host's LAN address onto the bridge:

```yaml
# /etc/netplan/01-kvm-bridge.yaml
network:
  version: 2
  bridges:
    br0:
      interfaces: [<physical-nic>]
      addresses: [192.0.2.50/24]
      routes: [{to: default, via: 192.0.2.1}]
      nameservers: {addresses: [192.0.2.1, 1.1.1.1]}
```

Apply with `sudo netplan try` — it auto-rolls-back after 30 seconds, which protects remote changes. On NetworkManager-managed hosts, create the bridge and a bridge-slave connection for the NIC with `nmcli` (or the GUI) and make sure the bridge connection has autoconnect enabled — a GUI-created bridge with no enslaved NIC passes no traffic.

Verify with `bridge link`: both the physical NIC and the VM's `vnet*` tap should show `master br0`.

**WiFi cannot bridge** — 802.11 rejects frames from foreign source MACs. On WiFi-only hosts use NAT mode.

### NAT networking

The VM attaches to libvirt's `default` NAT network (or any libvirt network you name), DHCPs its address, and reaches the world through the node. Choose it per template with `mode: nat` in the [VM specification](../templates/kvm-templates/vm-spec.md). There is no bridge to build, but two things on the host matter:

- **The VM must reach the knot server.** On every boot it downloads the agent from the server's URL (`server.url`), and the agent then connects to the agent endpoint (`server.agent_endpoint`). An address on the host's loopback interface is unreachable from a VM: `knot server` listens for agents on `127.0.0.1:3010` and defaults its URL to `http://127.0.0.1:3000`, which work for neither. Bind the agent listener to an address the VM can reach, such as `0.0.0.0:3010` or the libvirt bridge address (`192.168.122.1` on the `default` network), and advertise a URL and agent endpoint at an address the VM can reach, such as the host's LAN address or the bridge address:

  ```toml {filename="knot.toml"}
  [server]
  url = "https://knot.example.com:3000"      # resolves to an address the VM can reach
  listen_agent = "0.0.0.0:3010"
  agent_endpoint = "192.168.122.1:3010"
  ```

  The web listener (`server.listen`) defaults to `:3000`, all interfaces, so it is reachable unless you narrowed it. `${{ host_ip }}` in these values resolves to the host's primary address; see [Desktop Mode](../quick-start/desktop-mode.md).

  The download skips certificate checks, as the agent itself does, so a server on its own self-signed certificate works. To have it checked, add `KNOT_TLS_SKIP_VERIFY=false` to the spec's `environment`.
- **The network must be running.** On some distributions, Ubuntu 26.04 among them, libvirt's `default` network is installed inactive and not set to start at boot. When a NAT space starts and its network isn't active, knot starts it (`virsh net-start`); it doesn't set it to autostart. To have it up from boot regardless:

  ```sh
  sudo virsh net-autostart default
  sudo virsh net-start default
  ```

---

## Server configuration

| Option | Default | Description |
|---|---|---|
| `--kvm-images-path` | `/var/lib/libvirt/images/knot` | Working storage: per-space disk overlays and cloud-init seeds (one directory per space, named after the domain) |
| `--kvm-base-image-path` | *follows images path* (`<images path>/base`) | Cache for base images downloaded from URLs in KVM specs; files are named after the URL's last path segment and reused by later spaces |
| `--kvm-cloud-image-path` | *follows images path* (`<images path>/cloud-images`) | Read-only library of cloud images; bare `image:` names resolve here |
| `--kvm-resolvers` | `1.1.1.1, 1.0.0.1` | DNS servers handed to bridged VMs via cloud-init. The gateway is never injected implicitly — add your router's address here if it should answer DNS |

All four are also settable via environment (`KNOT_KVM_IMAGES_PATH`, `KNOT_KVM_BASE_IMAGE_PATH`, `KNOT_KVM_CLOUD_IMAGE_PATH`, `KNOT_KVM_RESOLVERS`) and config file (`server.kvm.images_path`, `server.kvm.base_image_path`, `server.kvm.cloud_image_path`, `server.kvm.resolvers`). Relative paths are resolved against the directory the server starts in.

## Troubleshooting

- **Boot fails, "bridge does not exist"** — create the bridge and enslave the NIC, or switch the template to `mode: nat`.
- **`Cannot access storage file ... Permission denied`** — the qemu user can't traverse the images path's parents; see storage permissions above.
- **VM boots, agent never connects**: check the VM's console (`virsh domdisplay <domain>`, service password login), then `journalctl -u knot-agent -b` inside. NAT mode: confirm the server's URL and agent endpoint are reachable from inside the VM, and not on the host's loopback address; see [NAT networking](#nat-networking).
- **`failed to start libvirt network` in the server log**: knot couldn't start the NAT network the template names; check it exists with `virsh net-list --all`.
- **Space fails to start, `qemu-img` not found**: install `qemu-utils` (Debian/Ubuntu).
- **Node doesn't list `kvm`**: check `virsh --connect qemu:///system list` works as the knot user; after adding the user to the `libvirt` group, restart the knot server.
- **NAT VMs have no outbound access on a host that also runs Docker**: Docker sets the host's forwarding policy to drop, which can block forwarded VM traffic on some hosts. Check the `FORWARD` chain (`sudo iptables -S FORWARD`) if NAT guests can't reach the network.
- **`virsh domifaddr` empty** — static-IP VMs have no DHCP leases; bridged installs `qemu-guest-agent` so `--source agent` works, NAT works with `--source lease`.
