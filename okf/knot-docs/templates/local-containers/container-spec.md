---
description: The unified YAML container specification used by local container templates across all local runtimes.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/templates/local-containers/container-spec/
sources:
    - resource: https://getknot.dev/docs/templates/local-containers/container-spec/
status: stable
tags:
    - templates
    - configuration
title: Container Specification
type: Guide
---
# Container Specification

Local Container templates use a single YAML container specification for `container`, `docker`, `podman`, and `apple` platforms. The same schema is used in the editor for all local runtimes, and runtimes ignore fields they do not support.



Below is the unified container specification:

```yaml
container_name: <container name>
hostname: <host name>
image: "<container image>"
auth:
  username: <username>
  password: <password>
ports:
  - <host port>:<container port>/<transport>
volumes:
  - <host path>:<container path>[:<mode>]
command: [
  "<1>",
  "<2>"
]
privileged: <true | false>
network: <network mode>
environment:
  - "<variable>=<value>"
cap_add:
  - <cap>
cap_drop:
  - <cap>
devices:
  - <host path>:<container path>
dns:
  - <nameserver ip>
add_host:
  - <host name>:<ip>
dns_search:
  - <domain name>
memory: <memory>[G|M]
cpus: <number of cpus>
restrictions:
  network:
    allow:
      - <host>:<port>
  user_secrets: <true | false>
  ssh_key: <true | false>
  events: <true | false>
  update_custom_fields:
    - <custom field name>
```

---

## Container Specification Details

### **container_name**
The unique name assigned to the container. Ensure it does not conflict with other containers on the host.

### **hostname**
The hostname to set inside the container.

### **image**
The container image to use. This can be pulled from public registries like Docker Hub or private registries.

**Note**: When using Podman or Apple Container with images from Docker Hub, use fully qualified names (e.g., `registry-1.docker.io/image:tag`).

### **auth**
Authentication credentials for private registries:
- **username**: The registry username.
- **password**: The registry password.

**Note**: Some runtimes may ignore this field when it is not supported.

### **ports**
Defines port mappings between the host and container in the format `<host port>:<container port>/<transport>`. The transport protocol (`tcp` or `udp`) is optional.

### **volumes**
Specifies volume mappings in the format `<host path>:<container path>`. This ensures data persists beyond the container's lifecycle.

An optional third field sets the mount mode: `ro`, `rw`, `z`, `Z` or `nocopy` (comma-separated combinations such as `ro,z` are allowed). For example `/etc/hosts:/etc/hosts:ro` mounts the host file read-only.

### **command**
Overrides the default command specified in the container image. Provide commands as a list of strings.

### **privileged**
When set to `true`, grants the container extended privileges on the host. Use cautiously due to potential security risks.

**Note**: Some runtimes may ignore this field when it is not supported.

### **network**
Specifies the network mode for the container. Options include:
- `bridge`: Default network.
- `host`: Shares the host's network stack.
- `none`: Disables networking.
- `container:<name|id>`: Shares the network stack of another container.
- `slirp4netns`: Podman only, rootless user-mode networking; see [stopping rootless Podman spaces on Ubuntu 26.04](../../configuration/local-containers.md#ubuntu-2604-stopping-rootless-podman-spaces-fails).

With `none` the space's agent can't reach the server either. To run a space without network access that still works with knot, use a [`restrictions`](#restrictions) block instead, which sets the network itself and refuses `network` in the same spec.

### **environment**
Defines environment variables in the format `<variable>=<value>`.

### **cap_add / cap_drop**
Adds or removes Linux capabilities for the container, controlling privileged operations.

**Note**: Some runtimes may ignore this field when it is not supported.

### **devices**
Maps devices from the host to the container in the format `<host path>:<container path>`.

**Note**: Some runtimes may ignore this field when it is not supported.

### **dns**
Specifies custom DNS servers for the container.

### **add_host**
Adds custom host-to-IP mappings to the container's `/etc/hosts` file.

**Note**: Some runtimes may ignore this field when it is not supported.

### **dns_search**
Defines custom DNS search domains for the container.

### **memory**
Defines the amount of memory to allocate to the container with a M or G suffix.

### **cpus**
Defines the number of CPUs to allocate to the container.

### **restrictions**
Makes the template's spaces [restricted](../restricted-spaces.md): no network device, the knot server and the `network.allow` destinations reached through the agent's egress proxy, and almost none of the knot API from inside. `user_secrets` lets the space read your personal secrets , `ssh_key` installs your SSH private key, `events` lets it raise custom events (which can run your event scripts on the server), and `update_custom_fields` lists the custom fields the space may update itself; all are off by default, and `restrictions: {}` turns everything off:

```yaml
restrictions:
  network:
    allow:
      - api.anthropic.com:443
      - "*.githubusercontent.com:443"
  ssh_key: true
```

Entries are `host:port`, `*.domain:port` or an IP literal with a port; see [allow entries](../restricted-spaces.md#allow-entries). A restricted spec can't set `network`, `ports`, `dns` or `add_host`, and an Apple container can't have a volume at `/tmp`. Restricted spaces run with Docker and Podman on a Linux server with the runtime on a local unix socket, and Apple containers on a macOS server.

Put a space before a `#` comment: `'x' #note`, not `'x'#note`, which is an error.

A key the specification doesn't have is an error (`unknown field "<name>"`), and the template can't be saved.
