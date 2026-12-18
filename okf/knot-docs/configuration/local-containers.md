---
description: Configure Docker, Podman, and Apple Containers runtimes for local execution.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/local-containers/
sources:
    - resource: https://getknot.dev/docs/configuration/local-containers/
status: stable
tags:
    - deployment
    - configuration
title: Container Runtimes
type: Overview
---
# Container Runtimes

Knot supports Docker, Podman, and Apple Containers (on macOS) locally and simultaneously. This flexibility allows you to configure and use multiple container runtimes as needed. The socket used to communicate with each service can be specified in the Knot configuration file.

---

## Supported Runtimes

### Docker
The most common container runtime, widely supported across different platforms.

### Podman
A daemonless container engine that is compatible with Docker but offers enhanced security features.

### Apple Containers (macOS only)
Native macOS container runtime available on Apple Silicon machines. This uses the built-in macOS containerization technology.

---

## Runtime Detection

Knot automatically detects which container runtimes are available on your system:

1. **Docker**: Detected via `docker info`
2. **Podman**: Detected via `podman info`
3. **Apple Containers**: Detected via `container system status`

The detected runtimes are used for:
- **Node Selection**: Determining which servers can run a given space
- **Template Defaults**: Selecting the appropriate runtime when not specified
- **[Cluster Operations](cluster-mode.md)**: Exposing runtime capabilities across the cluster


**Important**: Container runtime daemons must be running for detection to work. If a runtime daemon is not running or is unresponsive, Knot will not detect it as available.


---

## Configuration

### Docker Configuration

- **`server.docker.host`**: Specifies the Docker host to communicate with.

```toml {filename="knot.toml"}
[server.docker]
  host = "unix:///var/run/docker.sock"
```

### Podman Configuration

- **`server.podman.host`**: Specifies the Podman service to communicate with.

```toml {filename="knot.toml"}
[server.podman]
  host = "unix:///var/run/podman.sock"
```

### Apple Containers Configuration

Apple Containers use the native macOS container runtime and have no configuration section. The runtime is automatically detected on Apple Silicon machines.

---

## Example Configuration

Below is an example of how to configure Knot to support multiple container runtimes:

```toml {filename="knot.toml"}
[server]
  [server.docker]
    host = "unix:///Users/demo/.colima/default/docker.sock"

  [server.podman]
    host = "unix:///var/folders/4x/840000gn/T/podman/podman-machine-default-api.sock"
```

- Replace the paths with the appropriate socket paths for your environment
- Ensure the specified sockets are accessible and properly configured
- On macOS with Apple Silicon, Apple Containers are detected automatically

---

## Restricted Spaces

[Restricted spaces](../templates/restricted-spaces.md) need the knot server on Linux with Docker or Podman reached through a local unix socket (`unix://...`, or the default when `host` is unset), or on macOS with Apple containers. A `tcp://` host, and Docker Desktop and similar products that run containers in a virtual machine (Colima, OrbStack, Rancher Desktop, Podman machine), can't run them. A restricted Local Container template runs on Apple containers on a Mac, even when Docker or Podman is also installed there.

---

## Runtime Preference Order

When a template doesn't specify a container runtime, Knot uses the following preference order:

1. **Docker**
2. **Podman**
3. **Apple Containers** (macOS only)

This preference is applied when automatically selecting a server for deployment. See [Node Selection](node-selection.md) for more details on how spaces are assigned to servers.

Container backends are probed in the order listed in `server.enabled_backends` (`--enabled-backends`, `KNOT_ENABLED_BACKENDS`); with an empty list (the default) the order is Docker, Podman, Apple Containers. The list is also a platform allowlist, so a non-empty list must name every backend templates may use, `manual` included — see [Available Platforms](../templates.md#available-platforms).

---

## Troubleshooting

### Runtime Not Detected

If a container runtime is not detected:
- Verify the runtime daemon is running (`docker info`, `podman info`, or `container system status`)
- Check that the socket path in `knot.toml` is correct
- Ensure the knot user has permissions to access the socket

### Multiple Runtimes Available

When multiple runtimes are available:
- Templates can specify which runtime to use
- If not specified, the preference order (Docker > Podman > Apple) is used unless reordered with `server.enabled_backends`
- Only servers with the required runtime will be considered for space deployment

### Rootless Podman: reaching the knot server

Rootless Podman 5.x networks containers with `pasta`, which copies the host's primary IP address into each container. A container then can't reach the host at that address, so a space told to reach the server at the host's own IP, knot's default (`${{ host_ip }}`), can't download its agent or connect.

Rootful Podman, Docker, Podman with the knot server on another host, and restricted spaces (which have no network) are not affected.

**The fix.** On the host running the spaces, add this to the Podman user's `~/.config/containers/containers.conf` (or the system `/etc/containers/containers.conf`):

```toml
[network]
pasta_options = ["-a", "10.0.2.100", "-n", "24", "-g", "10.0.2.2"]
```

This gives containers their own address, so traffic to the host's IP reaches the host. Pick a subnet that isn't used on the host's network. Containers still reach the internet.

Restart the Podman API service so it reads the change, for example `systemctl --user restart podman.socket` and any running `podman system service`. Existing spaces need restarting to pick it up.

With this setting `host.containers.internal` no longer reaches the host, so don't use it in templates; use the host's IP or a name for it.

### Ubuntu 26.04: stopping rootless Podman spaces fails

On Ubuntu 26.04 with rootless Podman, stopping or removing a container can fail with:

```text
rootless netns: kill network process: permission denied
```

In knot, an ordinary Podman space can then not be stopped or deleted cleanly. Restricted spaces, which have no network, and spaces using slirp4netns networking are not affected. This was seen on Ubuntu 26.04.1 LTS with kernel 7.0, Podman 5.7.0 and passt/pasta 0.0~git20260120.

It happens with rootless bridge networking, the default for containers created through the Podman API, which is how knot creates them: Podman runs `pasta` for a shared "rootless netns", the one the error names. Containers run with `--network pasta` fail the same way.

**The cause.** To stop the network, Podman sends `SIGTERM` to the `pasta` process. That process runs under the AppArmor profile `pasta` (`/etc/apparmor.d/usr.bin.pasta`), which has no rule letting it receive signals from Podman, so AppArmor blocks the signal. The kernel log shows the denial:

```sh
sudo journalctl -k -b | grep -i 'apparmor.*DENIED.*pasta'
```

```text
apparmor="DENIED" operation="signal" profile="pasta" requested_mask="receive" signal=term peer="podman"
```

The shipped profile also lacks the usual `include if exists <local/usr.bin.pasta>` line, so a local override isn't read until it is added.

**The fix.** As root:

1. Put the rule in `/etc/apparmor.d/local/usr.bin.pasta`:

   ```text
   signal (receive) set=(term, kill) peer=podman,
   ```

2. If `/etc/apparmor.d/usr.bin.pasta` doesn't already have it, add this line inside the profile block, before its closing `}`:

   ```text
   include if exists <local/usr.bin.pasta>
   ```

3. Reload the profile:

   ```sh
   sudo apparmor_parser -r /etc/apparmor.d/usr.bin.pasta
   ```

`pasta` processes already running keep the old rules until their container is recreated. An upgrade of the `passt` package may replace the profile and drop the `include` line; add it again afterwards. With the rule in place, rootless containers on the default bridge network and on `--network pasta` start, stop and are removed cleanly, through the Podman command and through the API socket.

**The alternative: slirp4netns.** Spaces that use slirp4netns rather than pasta are not affected. Set it for one template in its [container specification](../templates/local-containers/container-spec.md#network):

```yaml
network: slirp4netns
```

or for every container the Podman API service creates, by pointing `CONTAINERS_CONF_OVERRIDE` in the service's environment at a file containing:

```toml
[network]
default_rootless_network_cmd = "slirp4netns"
```
