---
description: Server configuration options for customizing your knot deployment.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/
sources:
    - resource: https://getknot.dev/docs/configuration/
status: stable
tags:
    - configuration
title: Configuration
type: Overview
---
# Configuration

This section covers server configuration options for customizing your Knot deployment.

---

## Choosing Your Setup

### Single Server (Standalone)

Best for:
- Individual developers
- Small teams (< 10 users)
- Development and testing
- Simple deployments

Use:
- BadgerDB for storage
- Docker or Podman for containers
- No cluster configuration needed

### Cluster Mode

Best for:
- Production deployments
- Distributed teams
- High availability requirements
- Multiple geographic locations

Use:
- BadgerDB, MySQL/MariaDB, PostgreSQL, or Redis for storage
- Nomad for container orchestration (optional - can use Local Containers)
- Multiple servers with cluster configuration

### Leaf Mode

Best for:
- Remote developers
- Local development with central management
- Bandwidth-constrained locations
- Hybrid deployments

Use:
- Local containers (Docker/Podman)
- Connection to central cluster
- Personal access token

---

## Storage Backend Selection

**BadgerDB**
- Embedded database
- No external dependencies
- Production-ready
- Simple setup
- Works in multi-server clusters (data synced via gossip)

**MySQL/MariaDB**
- External database
- Proven reliability
- Supports large-scale deployments
- Good for existing database infrastructure

**PostgreSQL**
- External database
- Stores sessions too, so they survive a restart without Redis
- Good for existing PostgreSQL infrastructure

**Redis/Valkey**
- In-memory database
- Highest performance
- Requires more memory
- Good for high-traffic deployments

---

## Configuration Topics

### [Storage Systems](configuration/storage-systems.md)
Configure BadgerDB, MySQL/MariaDB, PostgreSQL, or Redis/Valkey for data storage.

### [Cluster Mode](configuration/cluster-mode.md)
Set up multiple servers for high availability and geographic distribution.

### [Leaf Mode](configuration/leaf-mode.md)
Connect local instances to a central cluster for hybrid deployments.

### [Tunnel Server](configuration/tunnel-server.md)
Expose services to the internet securely through tunnels.

### [Local Containers](configuration/local-containers.md)
Configure Docker, Podman, or Apple Container for local execution.

### [Template Spec Wizard](configuration/spec-wizard.md)
Configure the base image registry and catalog that power the template spec wizard.

### [Two Factor Authentication](configuration/2fa.md)
Enable TOTP-based 2FA for enhanced security.

### [DNS Server](configuration/dns-server.md)
Serve the wildcard domain locally so space addresses resolve.

### [Restricted Spaces](templates/restricted-spaces.md)
Run spaces for AI agents with no network device, reaching only the knot server and an allowlist.

### [Node Selection](configuration/node-selection.md)
Control which server in a cluster runs each space.

### [Licensing](configuration/licensing.md)
Activate a Knot Pro license on the server. 

### [OAuth Authentication](configuration/oauth.md)
Allow users to sign in with GitHub or Google accounts. 

### [User Interface](configuration/ui.md)
Customize the web interface with logos and Gravatar support.

### [Logging](configuration/logging.md)
Forward structured logs to VictoriaLogs, Grafana Loki, or Elasticsearch.

### [File Storage](file-storage.md)
Replicated buckets for the Files page and the `knot file` commands (and S3 on Knot Pro), enabled by setting `server.files.path`.

### [Anomaly Detection](configuration/anomaly-detection.md)
Detect failed-login bursts, credential spraying and event sink failures over the audit stream. 

---

## Quick Configuration Examples

### Minimal Standalone

```toml
[server]
listen = "0.0.0.0:3000"
listen_agent = "0.0.0.0:3010"
agent_endpoint = "192.168.1.100:3010"
url = "https://knot.local:3000"
wildcard_domain = "*.knot.local:3000"
encrypt = "<generate with: knot genkey>"

# Required. All members of a zone must use the same encryption key: it
# derives agent registration keys, agent tokens and the zone's agent TLS
# certificate.

[server.badgerdb]
enabled = true
path = "./badgerdb/"
```

### Production Cluster

```toml
[server]
listen = "0.0.0.0:3000"
listen_agent = "0.0.0.0:3010"
agent_endpoint = "knot1.example.com:3010"
url = "https://knot1.example.com"
wildcard_domain = "*.knot1.example.com"
encrypt = "<generate with: knot genkey>"

[server.mysql]
enabled = true
host = "mysql.example.com"
port = 3306
user = "knot"
password = "<strong-password>"
database = "knot"

[server.cluster]
advertise_addr = "https://knot1.example.com"
key = "<generate with: knot genkey>"
peers = [
  "https://knot1.example.com",
  "https://knot2.example.com",
  "https://knot3.example.com"
]
```

---

## Space Web Addresses

Spaces' web ports are served under the wildcard domain, at `<user>--<space>--<port>`, `<user>--<space>` for the default web port, `<user>--<space>--vnc` for web VNC, and `<user>--<space>--code` for code-server (see [Web Addresses](spaces/web-server.md#web-addresses)). The server can also give users a subdomain of their own, `<space>.<user>.<wildcard domain>` and `<space>--<port>.<user>.<wildcard domain>`:

```toml
[server]
wildcard_domain = "*.knot.example.com"
user_subdomains = "web-developers"   # a group; "on" for every user
```

| Config | Flag | Environment | Default | Description |
|---|---|---|---|---|
| `server.wildcard_domain` | `--wildcard-domain` | `KNOT_WILDCARD_DOMAIN` | | The wildcard domain spaces' web ports are served under, such as `*.knot.example.com` |
| `server.user_subdomains` | `--user-subdomains` | `KNOT_USER_SUBDOMAINS` | `off` | Who gets per-user hosts: `off` for nobody, `on` for every user, or the name of a group for its members. Membership is checked on each request, so adding or removing a user takes effect at once |
| `server.user_domain` | `--user-domain` | `KNOT_USER_DOMAIN` | | The domain per-user hosts are under, such as `*.example.com`, when it isn't the wildcard domain; see [A separate domain for per-user hosts](#a-separate-domain-for-per-user-hosts) |

`on`, `off`, `true` and `false` are reserved words, in any case: `true` means `on`, and `false` or an empty value means `off`, so a group with one of those names can't be used here. Any other value is a group name, matched in any case. When no group has that name, the server logs a warning at start and nobody gets per-user hosts until the group exists; no restart is needed once it does.

When per-user hosts apply to a space's owner, the web interface, API, MCP tools, scripts and events give the per-user addresses; the flat addresses keep working for everyone. A username containing a dot, or longer than 63 characters, gets no per-user hosts and uses the flat addresses; web VNC and code-server have none.

Per-user hosts are two labels deep, so DNS must answer them (a wildcard record `*.knot.example.com` does, and so does knot's own [DNS server](configuration/dns-server.md)), and a TLS certificate for `*.knot.example.com` doesn't cover them: each user needs one for `*.<user>.knot.example.com`, for example from a reverse proxy that issues certificates on demand.

### A separate domain for per-user hosts

Per-user hosts are under the wildcard domain unless `user_domain` names another:

```toml
[server]
url = "https://knot.example.com"
wildcard_domain = "*.knot.example.com"
user_subdomains = "on"
user_domain = "*.example.com"
```

Alice's space `cms` is then at `cms.alice.example.com`, and its port 8080 at `cms--8080.alice.example.com`. Per-user hosts are no longer served under the wildcard domain, so `cms.alice.knot.example.com` answers 404. The flat addresses, web VNC and code-server stay under the wildcard domain. If the addresses need a port, give it in `user_domain`, as `*.example.com:8443`.

`user_domain` needs `wildcard_domain` and `user_subdomains` set too; without them it does nothing, and the server logs a warning at start.

- **DNS** must answer `*.<user>.<user_domain>` for each user, here `*.alice.example.com`. A wildcard record for the whole of `user_domain` does this for every user, as long as there are no other records at or below `<user>.<user_domain>`. With knot's own [DNS server](configuration/dns-server.md), add the record to `server.dns.records`
- **Certificates**: each user needs one for `*.<user>.<user_domain>`, here `*.alice.example.com`. knot's self-signed certificate doesn't cover these hosts
- **A reverse proxy** should pass `Host` on unchanged. knot finds the space by it, and the web server in the space sees it
- **Other names** under `user_domain` are left alone: knot only takes names with exactly two labels before it, so `uptime.example.com` never reaches a space
- **knot's own names come first**: the host in `server.url`, the tunnel server's host, the tunnel domain and the wildcard domain. A user whose `<user>.<user_domain>` is one of these, or has one of them under it, gets no per-user hosts and uses the flat addresses. In the example that is a user called `knot`

If the [tunnel domain](configuration/tunnel-server.md) is the same as the wildcard domain, the server logs a warning at start: a tunnel's host `<user>--<name>` has the same shape as a space's default web port host `<user>--<space>`, and the tunnel takes precedence.

---

## Server TLS

By default the server serves HTTPS. With no certificate configured it generates a self-signed certificate at startup covering the host in `server.url`, the wildcard domain, the tunnel server's host, `localhost` and `127.0.0.1`; point it at your own certificate for production:

```toml
[server.tls]
cert_file = "/etc/knot/tls/knot.crt"
key_file = "/etc/knot/tls/knot.key"
use_tls = true
```

| Config | Flag | Environment | Default | Description |
|---|---|---|---|---|
| `server.tls.cert_file` | `--cert-file` | `KNOT_CERT_FILE` | | PEM encoded certificate. Used only when `key_file` is also set |
| `server.tls.key_file` | `--key-file` | `KNOT_KEY_FILE` | | PEM encoded private key |
| `server.tls.use_tls` | `--use-tls` | `KNOT_USE_TLS` | `true` | Serve HTTPS. Set to `false` to serve plain HTTP, for example behind a TLS-terminating reverse proxy |

When the server runs in desktop mode with the default `http://127.0.0.1:3000` URL, it serves plain HTTP on loopback instead.

### Behind a Reverse Proxy

knot refuses changes and websockets that come from another site's page. Set `server.url` to the address people use, or have the proxy pass `Host` or `X-Forwarded-Host`; otherwise terminals and logs won't open.

With a wildcard domain set, the proxy must pass `Host` on unchanged: knot uses it to find its own pages and spaces.

---

## Other Server Options

| Config | Flag | Environment | Default | Description |
|---|---|---|---|---|
| `server.hostname` | `--hostname` | `KNOT_HOSTNAME` | System hostname | The name this server advertises to the other servers in a cluster |
| `server.timezone` | `--timezone` | `KNOT_TIMEZONE` | Server's local timezone | Timezone used to evaluate template schedules; exposed to templates as `${{ .server.timezone }}` |
| `server.auth_ip_rate_limiting` | `--auth-ip-rate-limiting` | `KNOT_AUTH_IP_RATE_LIMITING` | `true` | Rate limit failed logins per IP address and account (tuned with `server.auth_rate_limit_*`) |
| `server.disable_space_create` | `--disable-space-create` | `KNOT_DISABLE_SPACE_CREATE` | `false` | Stop all users creating new spaces; existing spaces keep working |
| `server.disable_user_activity`  | `--disable-user-activity` | `KNOT_DISABLE_USER_ACTIVITY` | `false` | Turn off filesystem write tracking in every space, so file changes no longer count as user activity (for example towards a template's idle timeout) |
| `server.mcp_tool_timeout` | `--mcp-tool-timeout` | `KNOT_MCP_TOOL_TIMEOUT` | `180` | Maximum time in seconds an MCP tool call may run |
| `server.mcp_tools_path` | `--mcp-tools-path` | `KNOT_MCP_TOOLS_PATH` | | Directory of MCP tools to use instead of the tools built into the server |
| `server.mcp.disable_builtin_tools` | `--mcp-disable-builtin-tools` | `KNOT_MCP_DISABLE_BUILTIN_TOOLS` | | Built-in MCP tool names to disable; see [MCP Tools](ai/mcp-tools.md) for the list |
| `server.download_path` | `--download-path` | `KNOT_DOWNLOAD_PATH` | | Directory whose files are served under `/download/` |
| `server.html_path` | `--html-path` | `KNOT_HTML_PATH` | | Directory of web files to serve instead of the ones built into the server |
| `server.template_path` | `--template-path` | `KNOT_TEMPLATE_PATH` | | Directory of web page templates to use instead of the built-in ones |
| `server.agent_path` | `--agent-path` | `KNOT_AGENT_PATH` | | Directory of agent archives to serve to spaces instead of the built-in ones |
| `server.package_path` | `--package-path` | `KNOT_PACKAGE_PATH` | | Directory of Scriptling packages to serve instead of the built-in ones |

---

## Restricted Spaces

[Restricted spaces](templates/restricted-spaces.md) need a Linux server, with Docker or Podman on a local unix socket, or KVM with vsock, or a macOS server with Apple containers. These options tune the relay their agents reach the server through; see [server configuration](templates/restricted-spaces.md#server-configuration):

| Config | Flag | Environment | Default | Description |
|---|---|---|---|---|
| `server.restricted.socket_dir` | `--restricted-socket-dir` | `KNOT_RESTRICTED_SOCKET_DIR` | `~/.knot/relay` | Directory holding the relay socket, mounted into restricted Docker and Podman containers; on macOS, restricted Apple containers publish their sockets in its `apple/` subdirectory, so keep its path short. The whole directory is mounted into every restricted container: use one only knot uses, not one holding other sockets, and don't share it between two servers on one host |
| `server.restricted.selinux_relabel` | `--restricted-selinux-relabel` | `KNOT_RESTRICTED_SELINUX_RELABEL` | `false` | Relabel the socket and `resolv.conf` mounts for SELinux (`:z`); SELinux hosts only |
| `server.restricted.vsock_port` | `--restricted-vsock-port` | `KNOT_RESTRICTED_VSOCK_PORT` | `3011` | vsock port for restricted KVM spaces' agents; `0` turns restricted KVM spaces off on this server |

---

## Security Considerations

- Always use HTTPS in production. With an `https://` `server.url`, knot's cookies take the `__Host-` prefix and are marked Secure, so a web server running in a space can't plant one for knot to read. This follows `server.url`, not the request, so it holds behind a load balancer that ends TLS, and every server in a zone agrees as long as they share the URL
- Where you can, serve the wildcard domain from a separate domain to knot's own (for example `url = "https://knot.example.com"` with `wildcard_domain = "*.knot-spaces.example.net"`), so web servers in spaces can't set cookies for knot at all. The same goes for `user_domain`
- Knot's own cookies are never passed on to web servers, code-server or tunnels in spaces. Web VNC and code-server, each on its own host, sign in with a one-time handoff from knot's host, and lose access when the knot session ends
- Generate strong encryption keys
- Enable 2FA for all users
- Run on private networks or behind VPN
- Regular backups of database
- Keep knot updated

See [Security](best-practices/security.md) for detailed guidance.
