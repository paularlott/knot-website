---
description: Command-line reference for the knot agent that runs inside a space.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/reference/cli/agent/
sources:
    - resource: https://getknot.dev/reference/cli/agent/
status: stable
tags:
    - api
    - cli
title: knot agent
type: Overview
---
# knot agent

The **knot agent** is a separate binary (`knot-agent`, built from `agent/`) that runs inside a space's container and connects it to the knot server. Inside the space it is invoked as `knot`.

These commands act on the space the agent is running in. They are started automatically by the container entrypoint, but are documented here for scripting, debugging, and manual use.

The main `knot` binary includes the same `knot agent …` subcommands (`start`, `wait-for-start`, `shutdown`, `restart`, `get-field`, `set-field`, `set-note`), so a space whose image ships the full `knot` binary can run them too.

## `knot agent start`

Start the agent daemon and connect to the knot server.

```shell
knot agent start --endpoint https://knot.example.com:3000 --space-id <space-id>
```

Usually started automatically by the container entrypoint. Key options:

| Flag | Config key | Environment | Default | Description |
| ---- | ---------- | ----------- | ------- | ----------- |
| `--endpoint` | `agent.endpoint` | `KNOT_AGENT_ENDPOINT` | | Server address to connect to |
| `--space-id` | `agent.space_id` | `KNOT_SPACEID` | | ID of the space this agent provides |
| `--config`, `-c` | | `KNOT_CONFIG` | `knot.toml` | Configuration file (global flag) |
| `--ssh-port` | `agent.port.ssh` | `KNOT_SSH_PORT` | `22` | Port sshd runs on; `0` disables SSH |
| `--code-server-port` | `agent.port.code_server` | `KNOT_CODE_SERVER_PORT` | `49374` | Port for code-server; `0` disables |
| `--disable-terminal` | `agent.disable_terminal` | `KNOT_DISABLE_TERMINAL` | `false` | Disable terminal access |
| `--disable-space-io` | `agent.disable_space_io` | `KNOT_DISABLE_SPACE_IO` | `false` | Disable command execution and file copy |
| `--tcp-port` | `agent.port.tcp_port` | `KNOT_TCP_PORT` | | TCP ports to expose (repeatable) |
| `--http-port` | `agent.port.http_port` | `KNOT_HTTP_PORT` | | HTTP ports to expose via the web UI (repeatable) |
| `--https-port` | `agent.port.https_port` | `KNOT_HTTPS_PORT` | | HTTPS ports to expose via the web UI (repeatable) |
| `--vnc-http-port` | `agent.port.vnc_http` | `KNOT_VNC_HTTP_PORT` | `0` | Port for VNC over HTTP |
| `--methods-file` | `agent.methods_file` | `KNOT_METHODS_FILE` | | `.toml` or `.py` file registering JSON-RPC methods at startup |
| `--plugin` | `agent.plugins` | `KNOT_PLUGIN` | | Scriptling plugin executable to load into space scripts (repeatable) |
| `--plugin-dir` | `agent.plugin_dirs` | `KNOT_PLUGIN_DIR` | | Directory of Scriptling plugin executables to load into space scripts (repeatable) |
| `--syslog-port` | `agent.syslog_port` | `KNOT_SYSLOG_PORT` | `1514` | Syslog listen port; `0` disables |
| `--api-port` | `agent.api_port` | `KNOT_API_PORT` | `12201` | API/log listen port; `0` disables |
| `--update-authorized-keys` | `agent.update_authorized_keys` | `KNOT_UPDATE_AUTHORIZED_KEYS` | `true` | Keep the user's SSH authorized_keys up to date |
| `--vscode-tunnel` | `agent.vscode_tunnel` | `KNOT_VSCODE_TUNNEL` | `vscodetunnel` | Screen running the VS Code tunnel; blank disables |
| `--use-tls` | `agent.tls.use_tls` | `KNOT_USE_TLS` | `true` | Enable TLS |
| `--cert-file` / `--key-file` | `agent.tls.cert_file` / `agent.tls.key_file` | `KNOT_CERT_FILE` / `KNOT_KEY_FILE` | | PEM certificate and key |
| `--tls-skip-verify` | `tls.skip_verify` | `KNOT_TLS_SKIP_VERIFY` | `true` | Skip TLS verification when talking to the server |
| `--registration-key` | `agent.registration_key` | `KNOT_REGISTRATION_KEY` | | The space's registration key, required to register with the server (shown in the web UI next to the space ID) |
| `--server-cert-fingerprint` | `agent.server_cert_fingerprint` | `KNOT_SERVER_CERT_FINGERPRINT` | | SHA-256 fingerprint of the server's agent certificate public key, used to verify the TLS connection |
| `--service-password` | `agent.service_password` | `KNOT_SERVICE_PASSWORD` | | Password for the agent service |
| `--peer-port`  | `agent.peer_port` | `KNOT_PEER_PORT` | `12202` | Port for direct peer-to-peer connections; `0` disables |
| `--peer-external-port`  | `agent.peer_external_port` | `KNOT_PEER_EXTERNAL_PORT` | | External port peers should dial for direct connections; `0` if `--peer-port` is `0` |
| `--dns-resolver` | `agent.dns.resolver` | `KNOT_AGENT_DNS` | | Run a resident DNS resolver on `127.0.0.1:53` forwarding queries to the server's DNS |

In a [restricted space](../../knot-docs/templates/restricted-spaces.md), knot sets `KNOT_AGENT_DIAL` in the agent's environment: `unix:/run/knot/agent.sock` in a Docker or Podman container, `listen:/tmp/.knot-agent.sock` in an Apple container, `vsock:2:<port>` in a KVM virtual machine. The agent then reaches the server through that channel instead of the network, runs its egress proxy (HTTP and SOCKS5) on `127.0.0.1:3128` (the port knot sets in `KNOT_EGRESS_PROXY_PORT`), and runs a resolver on `127.0.0.1:53` that answers only local names, in place of `--dns-resolver`.

### `knot agent wait-for-start`

Block until the agent daemon is running and accepting commands, then exit. Used by the container entrypoint before running setup commands.

```shell
knot agent wait-for-start [--timeout SECONDS]
```

It waits up to 60 seconds by default, and exits with an error if the agent isn't ready by then. The timeout can also be set with `agent.wait_timeout` or `KNOT_WAIT_TIMEOUT`.

### Configuration file

Every `knot agent start` option can be set in a TOML configuration file instead of on the command line. The agent looks for `knot.toml` in the current directory, then `$HOME/`, then `$HOME/.config/knot/`; point it at a specific file with `--config <path>` (or `KNOT_CONFIG`). Precedence is command-line flag → environment variable → config file → default, so a flag always wins over the file.

Options live under an `[agent]` table, except `tls.skip_verify`, with the keys shown in the table above. Because the container entrypoint usually invokes `knot agent start` with a fixed command, baking a config file into the image (or mounting one) is the cleanest way to configure an agent per template — including which Scriptling plugins it loads.

```toml
[agent]
endpoint = "https://knot.example.com:3000"
space_id = "..."

# Scriptling plugins loaded into space scripts (see below)
plugins = ["/opt/knot/plugins/sql", "/opt/knot/plugins/valkey"]
plugin_dirs = ["/opt/knot/plugins"]

[agent.port]
ssh = 22
```

---

## Space lifecycle (from inside the space)

### `knot agent shutdown`

Request shutdown of this space.

```shell
knot agent shutdown
```

### `knot agent restart`

Request a restart of this space.

```shell
knot agent restart
```

### `knot agent set-note`

Set the note shown for this space.

```shell
knot agent set-note "Deployment completed"
```

### `knot agent get-field`

Read a custom field value from this space's template.

```shell
knot agent get-field <field-name>
```

### `knot agent set-field`

Set a custom field value on this space.

```shell
knot agent set-field <field-name> <value>
```

On success it prints `Custom field set.`; if the server refuses the change, the command prints the reason and exits with status 1. In a [restricted space](../../knot-docs/templates/restricted-spaces.md) only the fields listed in the template's `update_custom_fields` can be set, and read with `knot agent get-field`; any other is refused:

```text
Error: error setting custom field: this space is restricted: custom field "branch" is not one it may update
```

Set such a field from outside the space.

---

## `knot restrict`

Restrict what this space can reach, until the restrictions are lifted from outside the space: keep only the buckets listed (`:ro` for read-only), make file storage read-only or switch it off, switch off personal secrets or keep only those under chosen prefixes, and with `--lock` lock the space's processes out of everything else, apart from restart and shut down. Restrictions only tighten and confine the space; see [Space Restrictions](../../knot-docs/spaces/restrictions.md). A [restricted space](../../knot-docs/templates/restricted-spaces.md) can't run it: its owner [grants it buckets](../../knot-docs/spaces/restrictions.md#grant-buckets-to-a-restricted-space) from outside.

```shell
knot restrict [--bucket <name>[:ro]]... [--files ro|none] [--no-files] [--no-secrets] [--secret-allow <prefix>]... [--secret-deny <prefix>]... [--lock] [--json]
```

## `knot restrictions`

Show this space's restrictions: for a [restricted space](../../knot-docs/templates/restricted-spaces.md), what its template allows it (the network allowlist, the SSH key, personal secrets, events and the custom fields it may update), then its run-time restrictions; see [what a space is restricted to](../../knot-docs/spaces/restrictions.md#what-a-space-is-restricted-to). It works in a restricted space. With `--json` the template's part is in `template_restrictions`.

```shell
knot restrictions [--json]
```

---

## `knot event`

Emit a custom event from this space. The event type is prefixed with `custom.` automatically. The payload is a JSON string, or read from stdin if omitted.

```shell
knot event <type> [payload]
```

Examples:

```shell
knot event myapp.deployed '{"version": "1.2.3"}'

echo '{"version": "1.2.3"}' | knot event myapp.deployed
```

In a [restricted space](../../knot-docs/templates/restricted-spaces.md) the server accepts events only when the template's `restrictions:` block sets `events: true`; otherwise the command prints the server's refusal and exits with status 1.

---

## `knot methods`

Register and unregister JSON-RPC methods for this space.

### `knot methods register`

Register methods from a `.toml` registration file or a `.py` Scriptling script that calls `server.register()`.

```shell
knot methods register <file>
```

### `knot methods unregister`

Remove all registered methods and stop the method server.

```shell
knot methods unregister
```

---

## `knot jobs`

Inspect this space's jobs (see [Space Jobs](../../knot-docs/spaces/jobs.md)). Jobs are managed from the web UI, `knot space jobs` on your machine, or the scriptling `knot.jobs` library.

```shell
knot jobs list
knot jobs run <job>
```

`run` triggers a job immediately — it works for disabled and manual-only jobs too.

---

## `knot port`

Forward ports from this space to ports in other spaces. Both spaces must be running, in the same zone, and owned by the same user.

### Forward a port

```shell
knot port forward <local-port> <space> <remote-port>
```

Options:
- `--persistent`: persist the forward across agent restarts
- `--force`: create the forward even if the target space is not running

```shell
knot port forward 8080 backend-api 3000
```

### List active forwards

```shell
knot port list
```

### Stop a forward

```shell
knot port stop <local-port>
```

### Throttle a forward

Apply network simulation to an existing forward; `--reset` clears all limits. It reaches only connections opened while the forward has a throttle ([how it works](../../knot-docs/spaces/space-space-port-forwarding.md#how-it-works)).

```shell
knot port throttle <local-port> [--latency ms] [--jitter ms] [--bandwidth kb/s] [--timeout ms] [--down] [--reset]
```

In a [restricted space](../../knot-docs/templates/restricted-spaces.md) `knot port list` works, but `forward`, `stop` and `throttle` are refused with `this space is restricted: port forwards and tunnels are set up from outside it`; set the forward up with [`knot space port forward`](knot.md) on your desktop or in the web interface.

---

## `knot tunnel`

Expose a local port in this space publicly via the knot server.

```shell
knot tunnel http <port> <name> [--daemon]
knot tunnel https <port> <name> [--daemon]
knot tunnel list
knot tunnel stop <name>
```

- **Protocols**: `http`, `https`
- `--daemon`: hand the tunnel to the knot agent and exit; the tunnel then lives for the life of the agent
- `-s, --server` / `-t, --token` (or `KNOT_SERVER` / `KNOT_TOKEN`): target another knot server instead of the space's own, in foreground or daemon mode — the token must be valid on that server. `--tunnel-server` / `--tunnel-token` are accepted as synonyms, matching `knot space tunnel`
- `-a, --alias`: use a `client.connection.<alias>` entry from the config file as the target server, in foreground or daemon mode (must be given explicitly — the `default` alias is not consulted implicitly inside a space). `--tunnel-alias` is accepted as a synonym
- `--tls-skip-verify` (default `true`): skip TLS verification when talking to that server
- `--port-tls-name`: for `https`, the TLS server name to present to the local port
- `--port-tls-skip-verify` (default `true`): for `https`, accept a self-signed certificate on the local port

```shell
knot tunnel http 8080 myapp
```

In a [restricted space](../../knot-docs/templates/restricted-spaces.md) `knot tunnel list` works, but starting and stopping tunnels is refused with `this space is restricted: port forwards and tunnels are set up from outside it`.

Creates a tunnel at `<user>--myapp.<tunnel-domain>`.

---

## `knot file`

The [`knot file`](knot.md#knot-file) commands are built into the agent, so inside a space they work with no configuration, connecting through the agent as the space's owner:

```shell
knot file copy configs:app/settings.toml ~/.config/app/settings.toml
knot file copy -r ./build artifacts:builds/$(date +%F)/
```

---

## `knot secret` 

Read one of the space owner's own [personal secrets](../../knot-docs/variables/personal-secrets.md) from 1Password and write its value to stdout. `--no-newline` leaves out the newline after the value.

```shell
knot secret get <op://vault/item/field> [--no-newline]
```

---

## `knot mcp`

Serve the knot MCP server over stdio for an MCP host running in the space. Inside a space it connects through the agent socket with no configuration; an explicit `--server`/`--token` pair targets another server instead. It takes the same options as [`knot mcp`](knot.md#knot-mcp) on your machine, including `--show-all` to also expose discoverable tools.

```shell
knot mcp
```

In a [restricted](../../knot-docs/spaces/restrictions.md#a-restricted-space-is-confined) space the server refuses the space's credential on the MCP endpoint, so `knot mcp` gets an error there. In a [restricted space](../../knot-docs/templates/restricted-spaces.md#inside-the-space) MCP is not available either.

---

## `knot run-script`

Execute a named script or a local `.py` file in this space (eval only).

```shell
knot run-script <script-or-file> [args...]
```

Options:
- `--no-fail`: exit successfully if the named script does not exist
- `--plugin` / `--plugin-dir`: Scriptling plugins to load for this run (repeatable). By default `run-script` inherits the agent's configured plugins (`agent.plugins` / `agent.plugin_dirs`), so a space set up with a database driver has it here too; passing either flag overrides the configured value for that run. See [Loading Scriptling plugins](#loading-scriptling-plugins).

Serving (JSON-RPC / HTTP / MCP) and the interactive REPL belong to the real Scriptling CLI in the space — use a template built from the Scriptling [base image](../../knot-docs/templates/base-images.md) (for example `paularlott/knot-scriptling:0.30`). Load the `knot.*` libraries and your `lib` scripts via the agent's package endpoints (`--package http://127.0.0.1:$KNOT_API_PORT/packages/knot.zip --package http://127.0.0.1:$KNOT_API_PORT/packages/libs.zip`, or a scriptling config file), and `knot.apiclient` configures itself from the agent's `/connect` endpoint.

### Loading Scriptling plugins

The agent can load Scriptling plugins into the environment its scripts run in, the same way the standalone Scriptling CLI does. This is how a space reaches heavyweight libraries — most notably the Scriptling database drivers (`scriptling.sql`, `scriptling.sqlite`, `scriptling.badgerdb`, `scriptling.valkey`) — without those drivers being compiled into the agent binary. Both `knot agent start` (the daemon, for remotely-executed and system scripts) and `knot run-script` (ad-hoc scripts) accept the same flags and read the same config keys.

```shell
# one or more explicit plugin executables
knot agent start ... --plugin /opt/knot/plugins/sql --plugin /opt/knot/plugins/valkey

# or a directory of plugin executables (repeatable)
knot agent start ... --plugin-dir /opt/knot/plugins

# ad-hoc, for a single run-script invocation
knot run-script report.py --plugin-dir /opt/knot/plugins
```

Both flags can also be set from the environment or `knot.toml`:

| Flag | Environment variable | Config key |
| ---- | -------------------- | ---------- |
| `--plugin` | `KNOT_PLUGIN` | `agent.plugins` |
| `--plugin-dir` | `KNOT_PLUGIN_DIR` | `agent.plugin_dirs` |

Explicit `--plugin` executables load first, in order; each `--plugin-dir` is then scanned. A plugin's identity is its resolved path, so the same binary named explicitly and found again in a directory loads once. Once loaded, a script imports it by the name the plugin declares in its handshake, for example `import scriptling.sql as sql`. If a configured plugin fails to start the process exits, rather than run as though the plugin were present.

Standard CLI precedence applies to both commands: a `--plugin` / `--plugin-dir` flag overrides the config file for that invocation (it does not add to it), so `knot run-script` with no flag inherits the space's configured plugins, and with a flag uses exactly what you pass.

---

## See also

- [knot CLI](knot.md) — the main `knot` command run from your machine
- [Events](../events.md) — event sinks and the events system
- [Scripting](../../knot-docs/scripting.md) — authoring scripts and MCP tools
