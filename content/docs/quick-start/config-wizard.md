---
title: Config Wizard
description: Generate a knot.toml with a guided web-based wizard — the fastest way to get started.
type: Guide
tags: [installation, deployment]
weight: 5
---

The **config wizard** generates a `knot.toml` through a guided, step-by-step web UI. It explains each choice, applies sensible defaults based on your deployment type, and lets you review the result in an embedded editor before writing to disk.

---

## Running the Wizard

```shell
knot server config-wizard
```

This starts a local web server on `http://127.0.0.1:8080`. Open the URL in your browser.

{{< zoom-picture src="/docs/quick-start/images/config-wizard.webp" caption="Wizard: Deployment Type" >}}

{{< tip >}}
In [desktop mode](/docs/quick-start/desktop-mode/) the wizard runs automatically on the first run — no command needed. Afterwards it stays available from the tray menu's **Setup** entry, served at `/setup` while the server runs.
{{< /tip >}}

{{< tip >}}
The wizard binds to loopback (`127.0.0.1`) by default. Use `--port` to change the port, `--listen` to change the address, and `--config` to target a specific output path.
{{< /tip >}}

If a config file already exists at the target path, the wizard still runs — the editor shows the generated config for review or copy, but the write button is disabled so you don't accidentally clobber an existing setup.

---

## What the Wizard Covers

The wizard walks through ten steps.

### 1. Deployment Type
Choose **Single Server**, **Cluster**, or **Desktop / Leaf Mode**. This sets the defaults for the remaining steps, which you can change as you go:

- **Single Server**: MySQL / MariaDB with Redis for sessions, local Docker and Podman, the system nameservers, and failed-login blocking.
- **Cluster**: MySQL / MariaDB with Redis for sessions, Nomad on `http://127.0.0.1:4646`, custom nameservers (for Consul SRV lookups, etc.), failed-login blocking, and the cluster settings.
- **Desktop / Leaf Mode**: BadgerDB, local Docker and Podman, the web UI on `http://127.0.0.1:3000`, the built-in DNS server answering `knot.internal`, and an optional origin server to link to.

### 2. Database

{{< zoom-picture src="/docs/quick-start/images/config-wizard-settings.webp" caption="Wizard: Database" >}}

Pick **BadgerDB** (embedded, no external dependencies), **MySQL / MariaDB** (external, proven at scale), **PostgreSQL** (external, stores sessions too), or **Redis / Valkey** (in-memory, highest performance). PostgreSQL keeps sessions over a server restart by itself. When the primary database is BadgerDB or MySQL, you can optionally enable **Redis for session storage** so sessions survive server restarts. When Redis is the primary database, sessions go to Redis automatically.

{{< tip "warning" >}}
Never use the same database (same MySQL or PostgreSQL database name, or Redis DB number) for multiple knot instances — each server must have its own.
{{< /tip >}}

### 3. Server Address
Enter the server URL, wildcard domain (auto-derived from the URL), who also gets [per-user subdomains](/docs/configuration/#space-web-addresses) (nobody, all users or the members of a group you name, which can't be called `on`, `off`, `true` or `false`) and under which domain, agent endpoint, timezone (searchable), listen addresses, and encryption key. The wizard explains what each field is for. For **Cluster** deployments a cluster section appears: advertise address, shared cluster key (with regen), peer addresses, and the allow-leaf-nodes toggle.

### 4. DNS Resolution
Choose system nameservers or specify custom ones (for Consul SRV lookups, etc.). Optionally enable the built-in DNS server with A/AAAA/CNAME records to serve your wildcard domain locally.

### 5. Container Runtimes
Configure Nomad, Docker, and Podman. Leave a field blank to skip that runtime. You can also set the relay options for [restricted spaces](/docs/templates/restricted-spaces/#server-configuration); the defaults suit most servers.

### 6. Tunnel Server
Expose services running inside spaces to the public internet for testing — webhooks, preview URLs, external integrations. Disabled by default.

### 7. Security & UI
Enable TOTP two-factor authentication (works with Google Authenticator, Microsoft Authenticator, etc.), Gravatar avatars, and failed-login blocking. The block parameters are configurable: failures allowed, the counting window, and how long auth stays blocked (defaults: 10 failures per minute, 5-minute block). Tracking and blocking are cluster-wide — failures and blocks are shared between servers, in and out of zone; desktop leaf nodes keep local state.

### 8. Optional Features
Enable AI/Chat (OpenAI, Anthropic, Google, Ollama) and MCP server.

### 9. Logging & Audit
Configure external log output (VictoriaLogs, Loki, Elasticsearch or Graylog endpoint, with optional basic auth or bearer token credentials) and audit log routing/retention. The Pro wizard additionally configures space log forwarding {{< pro-badge >}}, the on-disk log spool {{< pro-badge >}} and audit anomaly detection {{< pro-badge >}} (per-rule thresholds and windows — failed logins, successes after failure bursts, blocked attempts, admin grants, bulk deletions, distinct login IPs, and more). The external logging service is the long-term log store — the internal audit store expires entries after the retention period. See [Logging Configuration](/docs/configuration/logging/).

### 10. Review
The generated `knot.toml` is shown in an embedded TOML editor with syntax highlighting. Edit anything directly, then click **Write to Disk** or **Copy to Clipboard**.

---

## After the Wizard

Once the config is written, start the server:

```shell
knot server
```

On first launch the web UI prompts you to create the initial admin user.

For more advanced configuration options, see the [full configuration reference](../../configuration/).

---

## What's Next

- [Local Containers Setup](../local-containers/server-setup/) — manual setup alternative
- [Nomad Setup](../nomad/server-setup/) — deploy to a Nomad cluster
- [Configuration](../../configuration/) — complete configuration reference
