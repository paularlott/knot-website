---
description: Give AI agents and automation a restricted space with no network beyond an allowlist and no use of knot from inside, while you work with it from outside as with any other space.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/templates/restricted-spaces/
sources:
    - resource: https://getknot.dev/docs/templates/restricted-spaces/
status: stable
tags:
    - templates
    - security
    - ai
title: Restricted Spaces
type: Guide
---
# Restricted Spaces

A restricted space is a place for AI agents and automation to work. It has no network device: it reaches the knot server and the destinations its template allows, and nothing else. From inside, almost all of the knot API is refused. From outside, you use it exactly as you use any other space: terminal, SSH, VS Code, file transfer, port forwards, run command, logs, start and stop.

A template makes its spaces restricted with a `restrictions:` block. Restricted spaces run on Docker, Podman and KVM on Linux servers, and on Apple containers on macOS servers.

These restrictions come from the template. A space can also be given run-time restrictions with `knot restrict`; see [space restrictions](../spaces/restrictions.md).

---

## Restricted, not sealed


A restricted space is a safe area for agents to work in, not a 100% secure way of containing a hostile or compromised agent. It is meant for AI agents that may be prompt-injected or misbehave, and for automation you don't fully trust.

- Docker and Podman spaces share the host's kernel. KVM and Apple container spaces run in their own virtual machine, a stronger boundary, but still not a promise.
- Anything the space is given, such as files, the buckets you grant it, or your SSH key and personal secrets when the template lets them in, can be sent to any destination it is allowed to reach. knot doesn't look at what is sent.

For hostile code, use dedicated, throwaway machines with no access to your systems.


---

## The restrictions block

Add a `restrictions:` block at the top level of a container or VM specification:

```yaml
restrictions:
  network:
    allow:
      - github.com:443
      - api.anthropic.com:443
  user_secrets: false
  ssh_key: false
  events: false
  update_custom_fields:
    - status
```

The block being there makes the space restricted. `restrictions: {}` is a restricted space with everything off.

| Key | Meaning | Default |
|---|---|---|
| `network.allow` | `host:port` destinations the space may reach through the egress proxy | None: only the knot server |
| `user_secrets` | The space may read its owner's [personal secrets](../variables/personal-secrets.md)  | `false` |
| `ssh_key` | The owner's [SSH private key](../spaces/ssh.md) is installed in the space; public keys always are | `false` |
| `events` | The space may raise [custom events](../../knot-reference/events.md) with `knot event` and `knot.event` | `false` |
| `update_custom_fields` | Custom fields the space may read and update itself, with `knot agent get-field` and `set-field` | None |

- Write `restrictions:` at the start of its own line. None of these keys does anything without the block: a template without it gives ordinary spaces.
- Whether a template is restricted is fixed when it's created; see [restricted is chosen at creation](#restricted-is-chosen-at-creation).
- Template variables, custom fields and conditions can be used inside the block. The allowlist is read with the space's values on every connection, so an edit to the template or a custom field applies to running spaces straight away. Which fields the space may update, even ones the block uses, is the template author's choice.
- An unknown key, an `allow` that isn't a list, a malformed entry, or a `user_secrets`, `ssh_key` or `events` that isn't `true` or `false` is an error in the template editor, and a space whose template has one doesn't start.
- What else the template mounts or grants is the author's choice, including host paths, host devices and, for containers, `privileged` and `cap_add`; see [host paths, devices and privileges](#host-paths-devices-and-privileges). Only settings that contradict having no network are refused; see [runtimes and placement](#runtimes-and-placement).
- The template's own use of the `secret` function while its specification is resolved is unaffected. The restriction is on what the running space can read.

In the [spec wizard](../configuration/spec-wizard.md#restrictions), the **Restrictions** section writes the block.

### Allow entries

| Entry | Matches |
|---|---|
| `api.example.com:443` | That host name, on that port |
| `"*.example.com:443"` | Any subdomain of `example.com`, on that port; not `example.com` itself |
| `203.0.113.10:443`, `"[2001:db8::10]:443"` | That address, when the client asks for the address itself |

- The port is required; list each port separately. Quote entries that start with `*`.
- A host name entry matches the name the client asked for, never an address.
- The server resolves names itself and refuses loopback, private, link-local, carrier-grade NAT, multicast, documentation and cloud metadata addresses, unless the entry names that address. To allow an internal service, list its address as an IP literal.

### Examples

A container template:

```yaml
container_name: ${{ .user.username }}-${{ .space.name }}
hostname: ${{ .space.name }}
image: "${{ .server.base_image_registry }}/knot-ubuntu:26.04"
volumes:
  - ${{ .space.name }}_home:/home
restrictions:
  network:
    allow:
      - api.anthropic.com:443
      - pypi.org:443
      - files.pythonhosted.org:443
      - github.com:443
```

The same specification works for an Apple container template on a Mac. A KVM template has no `network:` block; see the [VM specification](kvm-templates/vm-spec.md#restrictions):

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
```

---

## Inside the space

A request is from the space when it carries the space's own credential (the agent's, or the one the agent hands to the knot command and scripts in the space) or arrives through the space's egress proxy, whatever token it carries. A personal API token pasted into the space doesn't lift the rule. From inside, the knot API allows only:

| What | Allowed |
|---|---|
| [`knot restrictions`](../spaces/restrictions.md#what-a-space-is-restricted-to) and `knot.space.restrictions()` | For its own space |
| `knot agent get-field` and `set-field` | Fields listed in `update_custom_fields` only |
| `knot event` and `knot.event` | Only with `events: true` |
| [File storage](../file-storage.md): listing buckets, reading and writing files, copy, move, uploads, `knot file sync`, and listing, taking and restoring [snapshots](../file-storage/using-files.md#snapshots) | Only the [buckets the owner granted](#granting-buckets), each optionally read-only; none by default. Not deleting snapshots or setting schedules |
| Another space's web port | Only through a [port forward set up from outside](#port-forwards), to exactly that space and port |
| `/health` and `/api/ping` | Yes |

Everything else is refused, with `this space is restricted: the knot API is not available from inside it`. That includes [MCP](../ai/mcp.md) (`knot mcp`), chat and the OpenAI-compatible endpoints, running scripts, commands or file operations in other spaces, managing spaces, templates, buckets, users and API tokens, your profile, and port forwards and tunnels of every kind. In the space, `knot port forward`, `port stop`, `port throttle`, `knot tunnel` and `tunnel stop` are refused with `this space is restricted: port forwards and tunnels are set up from outside it`; listing forwards and tunnels works.

The space also gets:

- **Your SSH private key** only with `ssh_key: true`. Public keys are always installed, so SSH into the space works. Turn it on for git over SSH, preferably with a key made for the purpose, such as a deploy key.
- **Your personal secrets**  only with `user_secrets: true`; otherwise a request gets `this space is restricted: its template does not give it personal secrets`. Each refusal is recorded in the audit log as a **User Secret Access** event with the space, its owner and the secret asked for. The template's **Disable Personal Secrets** setting and the space's run-time restrictions still apply on top.
- **Events** only with `events: true`; otherwise `knot event` and `knot.event`, which deliver through the space's agent as in any space, get `this space is restricted: events are not enabled for it (events: true in its template's restrictions)`. An event can run server-side scripts (your [event sinks](../../knot-reference/events.md)), so turning events on lets the space trigger whatever those scripts do, with their access.
- **No server secrets.** Nothing in a space reads the server's [secret providers](../variables/secret-providers.md): the knot command and scripts in the space resolve personal secrets only. The server-side scripts that could read server secrets can't be triggered from inside, unless the template sets `events: true` and an event script reads them.

---

## From outside the space

Everything works under your normal permissions, as for any space: SSH and the web terminal, VS Code and code-server, web ports, file transfers and sync, run command, scripts, logs, start, stop and restart, editing the space and its custom fields. Only the space's owner grants it buckets (see below). Port forwards, including space-to-space forwards, are set up from outside.

### Granting buckets

A restricted space reaches no bucket until its owner grants it one. Only the owner can: a user the space is shared with, or one who manages spaces, is refused, though they can still narrow the list. Grant buckets when you create or edit your space: for a restricted template the form shows a **Buckets** list with a **Read-only** box for each. Or use the knot command outside the space:

```sh
knot space restrict agent-box --set-buckets --bucket notes:ro --bucket scratch
```

The list given replaces the space's, so you can add, remove or make buckets read-only in one go; `--set-buckets` with no `--bucket` leaves the space no buckets. A read-only grant refuses every write into the bucket. `--set-buckets` is refused from inside a space. Narrowing without `--set-buckets` can only drop buckets or make them read-only, never grant one. `knot space restrict --clear`, which only the owner can run, leaves a restricted space with no buckets.

### Port forwards

[Space-to-space forwards](../spaces/space-space-port-forwarding.md) set up from outside the space, with the knot command on your desktop, the web interface or the template, work with restricted spaces at either end: for example, a restricted space's port 3306 forwarded to your database space. A forward is a grant to exactly that space and port, for as long as it exists. The server records it once the space's agent runs it. Without `--persistent` it ends when the space stops or its agent restarts, and the grant goes with it. With `--persistent` it is kept and restored when the space starts again. Either way, `knot space port stop <space> <local-port>` ends it at once. The space can neither create, widen nor stop one.

`knot port` on your desktop, linking a local service into the space, works too. Public web tunnels, [agent tunnels](../tunnels/agent-tunnels.md) and the [VS Code tunnel](../spaces/vscode-tunnel.md) connect from inside the space and don't work.

---

## Using tools in the space

knot sets these variables in a restricted space, replacing any the template sets:

| Variable | Value |
|---|---|
| `HTTP_PROXY`, `HTTPS_PROXY`, `http_proxy`, `https_proxy` | `http://127.0.0.1:3128` |
| `NO_PROXY`, `no_proxy` | `localhost,127.0.0.1,::1` |
| `KNOT_EGRESS_PROXY_PORT` | `3128` |
| `KNOT_PEER_PORT` | `0`: the agent listens on no peer port, since there is no network for a direct path to it  |
| `KNOT_AGENT_DIAL` | The agent's channel to the server: `unix:/run/knot/agent.sock` (Docker, Podman), `listen:/tmp/.knot-agent.sock` (Apple containers), `vsock:2:<port>` (KVM) |

The agent serves HTTP `CONNECT`, plain HTTP and SOCKS5 on `127.0.0.1:3128`. Only software that uses a proxy gets out; most command-line tools and HTTP libraries honour `HTTPS_PROXY`. Node.js's built-in `fetch` needs `NODE_USE_ENV_PROXY=1` (Node.js 24 and later). `ALL_PROXY` isn't set, because some clients refuse to start when it names a SOCKS proxy; set it yourself where a tool needs it.

There is no DNS: `/etc/resolv.conf` names `127.0.0.1`, where the agent answers local names and refuses the rest at once. With SOCKS, send host names unresolved (`socks5h://` in curl).

**Git over SSH** needs a `ProxyCommand`. Allow the SSH port, such as `github.com:22`, set `ssh_key: true` (or put a deploy key in the space), and add to `~/.ssh/config` in the space:

```text
Host github.com
  ProxyCommand nc -X 5 -x 127.0.0.1:3128 %h %p
```

This needs an `nc` that speaks SOCKS5, such as `netcat-openbsd`; include it in the image.

**VS Code Remote-SSH** connects through `knot forward ssh` as for any space, then installs its server in the space. Either allow `update.code.visualstudio.com:443` and `vscode.download.prss.microsoft.com:443`, or set `remote.SSH.localServerDownload` to `always` in VS Code, so it downloads the server on your computer and copies it in over SSH.

---

## Runtimes and placement

| Runtime | Network | Agent's channel to the server |
|---|---|---|
| Docker, Podman | None | A unix socket, in a directory mounted read-only at `/run/knot` |
| Apple containers | None | The agent listens on `/tmp/.knot-agent.sock`, which Apple publishes to the host, and the server connects to it |
| KVM | No network device | vsock to the host |

Each server advertises the runtimes it can run restricted spaces on; the Cluster Info page shows them under **Restricted**. Spaces are placed only on a server that qualifies, and are never started with a network instead:

| Template platform | Placed on |
|---|---|
| Docker | Linux with Docker on a local unix socket |
| Podman | Linux with Podman on a local unix socket |
| Apple | macOS with Apple containers |
| Local Container | Linux with Docker or Podman on a local unix socket, or macOS with Apple containers (never Docker or Podman on a Mac) |
| KVM | Linux with KVM and vsock (`/dev/vhost-vsock`; load the `vhost_vsock` module) |

Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman machine, and Docker or Podman over `tcp://` can't run restricted spaces. Nomad and manual templates can't be restricted.

A restricted specification can't use what contradicts having no network:

- Docker, Podman and Apple containers: `network`, `ports`, `dns` and `add_host`.
- Docker, Podman and Apple containers: a volume at or above the agent binary, `/usr/local/bin/knot`, so not `/usr/local/bin`, `/usr/local`, `/usr` or `/`.
- Docker and Podman: a volume exactly at `/run/knot`, where the agent's socket directory is mounted, or at `/etc/resolv.conf`. Volumes above these, such as `/run` or `/etc`, are fine.
- Apple containers: a volume at `/etc/resolv.conf` or at a directory above it, such as `/etc`; and one at or above `/tmp/.knot-agent.sock`, where the agent's socket is, such as `/tmp`.
- KVM: a `network:` block. The template stores network mode `none`, so spaces get no IP address and the template can back a [pool](../spaces/pools.md).

A Local Container template runs on whichever of these runtimes the node has, so its volumes must meet the rules for all of them. A template save (create, edit, import or restore) refuses a specification that breaks these rules, and the editor's validation reports it. A volume written as a template expression is checked when a space starts, which refuses it with HTTP `400`.

### Host paths, devices and privileges

A restricted template may use host paths and host devices, in containers and VMs alike, and a Docker or Podman template may set `privileged` and `cap_add`. The template author decides.


Whatever the template hands the space comes under the control of whatever runs in it, such as a prompt-injected agent:

- `privileged` gives the container every capability and the host's device nodes. A privileged restricted space can read the host's disks, root filesystem included.
- A host device or disk passed through gives the space that device.
- A network card passed through to a VM gives the space a network of its own, outside knot's egress proxy and its allowlist.
- A host path mounted into the space exposes that path, read-write unless mounted read-only.
- `cap_add` gives the capabilities listed.

Use them only when the space needs them.


The space can't download the knot agent, so knot provides it: Docker and Podman copy it into the container at `/usr/local/bin/knot`, Apple containers get a copy mounted there, and KVM installs it from the cloud-init seed. The [knot base images](base-images.md#restricted-spaces) use it. A custom image's entrypoint must not download the agent when `KNOT_AGENT_DIAL` is set: use `/usr/local/bin/knot`, and let it bind `127.0.0.1:53` (`setcap CAP_NET_BIND_SERVICE=+eip /usr/local/bin/knot`, or run it as root).

### Restricted is chosen at creation

A template is restricted or ordinary from the moment it's created, and stays that way. Editing it, importing over it or restoring it from a backup can change what its `restrictions:` block says, such as the allowlist, but can't add or remove the block; knot refuses with `a template's restricted setting is fixed when it is created: to change it, create a new template`. In the spec wizard the **Restricted space** switch can't be changed on an existing template.

Nor can a space or pool be moved to another template: a space's or pool's template is fixed when it's created. Changing it is refused with `a space's template is fixed when it is created: to use another template, create a new space`, or the same for a pool, and a restore skips a space whose template differs from the existing space's. So no space is ever converted between ordinary and restricted.

To move to restricted spaces, or away from them, create a new template with or without the block, and create new spaces from it. A deleted template has no spaces left, so importing a template of the same name creates it afresh, either way.

---

## In a cluster

A restricted space's agent reaches every server in its zone through the relay of the server that started it, so the space can be used through any of them. While that server is down the space is unreachable; when it comes back, the agent reconnects to all of them.

Every server in the zone must have the same [`encrypt` key](../configuration/cluster-mode.md), and every server must be upgraded before restricted spaces are used: a server running an older version is never given one, and choosing it gives `node <name> runs an older knot version without restricted spaces, which would start the space with a network; upgrade all nodes before using restricted spaces`.

---

## Server configuration

No configuration is needed on a Linux server with Docker or Podman on their default sockets or with KVM and vsock, or on a Mac with a short home folder path.

| Config | Flag | Environment | Default | Description |
|---|---|---|---|---|
| `server.restricted.socket_dir` | `--restricted-socket-dir` | `KNOT_RESTRICTED_SOCKET_DIR` | `~/.knot/relay` | Directory of the relay socket, mounted into restricted Docker and Podman containers. The runtime must be able to mount it, so not a private `/tmp`. The whole directory is mounted into every restricted container, so use one only knot uses: never one holding other sockets, which restricted spaces could then reach. Two servers on one host must not share it. On macOS, restricted Apple containers publish their sockets in its `apple/` subdirectory, and those paths must fit macOS's 103-byte limit, so keep it short |
| `server.restricted.selinux_relabel` | `--restricted-selinux-relabel` | `KNOT_RESTRICTED_SELINUX_RELABEL` | `false` | Relabel the socket and `resolv.conf` mounts for SELinux (`:z`); SELinux hosts only |
| `server.restricted.vsock_port` | `--restricted-vsock-port` | `KNOT_RESTRICTED_VSOCK_PORT` | `3011` | vsock port for restricted KVM spaces' agents; `0` turns restricted KVM spaces off on this server |

```toml {filename="knot.toml"}
[server.restricted]
socket_dir = "/var/lib/knot/relay"
#selinux_relabel = true
vsock_port = 3011
```

---

## Auditing

Every connection a restricted space asks its egress proxy for, allowed or denied, is recorded in the [audit log](../configuration/logging.md#data-access-auditing) as a **Space Egress** event, with the space, destination, outcome and reason. Repeats within a minute are summarised in one event with a `count`.

Connections to the knot server itself, its URL, are served in process and deliberately not recorded as Space Egress: that is the knot API, not network access, and what a request does is audited where it is done.

Of what a restricted space is refused, the audit log records only denied egress and, in Knot Pro, refused personal secret requests (see [inside the space](#inside-the-space)). Refused commands, custom field reads and events go to the [server log](#server-log) instead.

---

## Server log

The server log records what a restricted space is refused and the connections it is allowed: refused custom field reads, commands and events, and egress denied and allowed. A space can ask for these as fast as it likes, so the log is rate limited: the first line is logged, then at most one every 10 seconds per space (per space and host for allowed egress), saying how many were left out. Refused commands, custom field reads and events are recorded here only, not in the audit log; see [auditing](#auditing). Other refusals, such as a knot API request from inside the space or an update to a custom field not in `update_custom_fields`, are answered to the space but not logged.

---

## Limits

- A custom field's value is limited to 1 MiB, on every path that sets it: the API, the agent, pools, stacks, restore and template defaults.
- An event from a space is limited to about 8 MiB after encoding. The agent's local `/event` answers `413` when it is over.
- Only proxy-aware software gets out.
- An allowed destination is as open as that service is: knot checks host and port, not content. Allowing `github.com` lets data go to any repository.
- Wildcard entries leak data through DNS, since the server looks up whatever name is asked for. Prefer exact names.
- If knot sits behind a shared ingress or load balancer, allowing another site served on the same address and port lets the space reach knot through it, since the ingress picks knot by SNI or `Host`. The space is then an ordinary client, judged only by its credential, and knot can't tell by address that it is a restricted space. Don't allow destinations that share knot's ingress address and port. An allow entry that resolves to this server's own address on its listen or URL port, or to the address the server URL or a zone member's URL resolves to, on that URL's port, is served in process like the server URL, so the space is judged as a restricted space. Not covered: another cluster member reached directly at its own address and listen port when the zone's URLs are names on a different port, such as behind an ingress on 443; knot can't tell that address is a knot server. Such an address is private, so it is reachable only when an entry names it as an IP literal. Don't allow knot servers' own addresses.
- KVM: any VM with a vsock device can connect to any vsock listener on the host. Keep the host free of other vsock listeners. VMs can't reach each other over vsock: the host's vsock driver drops a guest's packets addressed to anything but the host (Linux 5.5 and later).
- Scripts in the space can't use knot's API libraries or fetch script libraries from the server, and MCP and chat don't work inside.
- A process in the space can still kill a forward's listener locally; there is just no supported command for it.

---

## Upgrading

This release checks more when a template or space is saved. A template or space created by an earlier version that breaks one of these rules can't be saved again until it is fixed, and a restore from backup skips it, naming it in the errors:

- A custom field value, or a template's custom field default, over 1 MiB.
- A KVM `devices` entry in a form virt-install can't resolve, such as `usb_002_003`, or a node device name in upper case, such as `USB_1_1` or `PCI_0000_01_00_0`; see [devices](kvm-templates/vm-spec.md#devices) for the forms it takes.

Fix them before upgrading, or after it by editing the template or space.

---

## Troubleshooting

| Message | Meaning |
|---|---|
| `this space is restricted: the knot API is not available from inside it` | That part of knot isn't available from inside; do it from outside |
| `this space is restricted: port forwards and tunnels are set up from outside it` | Set the forward up from your desktop or the web interface |
| `this space is restricted: custom field "<name>" is not one it may update` | Add the field to `update_custom_fields`, or set it from outside |
| `this space is restricted: its template does not give it personal secrets` | Set `user_secrets: true` if the space should have them |
| `this space is restricted: events are not enabled for it (events: true in its template's restrictions)` | Set `events: true` if the space should raise events |
| `a space's bucket list is set from outside it; from inside it can only be narrowed` | Run `knot space restrict --set-buckets` outside the space |
| `only the space's owner can set its bucket list` | Ask the space's owner to grant the buckets |
| HTTP `403`, `refused by knot: not on the template's network allow list` | Add the host and port to `network.allow` |
| `refused by knot: destination not allowed` | The name resolves only to internal addresses; list the address as an IP literal if it should be reachable |
| `refused by knot: invalid destination` / `cannot resolve host` / `cannot connect to destination` | The server log and audit entry give the detail |
| `refused by knot: too many concurrent egress connections` | The space has 64 connections open, or the server 4,096 |
| `unknown restrictions field "<name>"` / `unknown restrictions network field "<name>"` | The block takes `network`, `user_secrets`, `ssh_key`, `events` and `update_custom_fields`, and `network` only `allow` |
| `restrictions ssh_key must be true or false` | Likewise for `user_secrets` and `events` |
| `<key> cannot be used in a restricted space, which has no network` | Remove `network`, `ports`, `dns` or `add_host` |
| `network cannot be used in a restricted virtual machine, which has no network device` | Remove the KVM `network:` block |
| `a restricted Apple container cannot mount a volume at /tmp, where its agent's socket is (/tmp/.knot-agent.sock)` | Mount the volume elsewhere; a Local Container template says `a restricted space cannot mount a volume at /tmp, where its agent's socket is (/tmp/.knot-agent.sock) in an Apple container` |
| `a restricted space cannot mount a volume at <path>, where its agent is put (/usr/local/bin/knot)` | Mount the volume somewhere that isn't the agent's path or above it; Apple containers say `a restricted Apple container cannot mount a volume at <path>, where its agent is` |
| `no node can run restricted <platform> spaces (this server: <reason>)` | No server qualifies; when this server has the runtime, its own reason follows in parentheses |
| `node <name> cannot run restricted <platform> spaces` | The server picked by hand can't run them |
| `restricted spaces need the <runtime> runtime on a local unix socket, not <host>` | The runtime is configured over `tcp://` |
| `restricted spaces cannot run on <runtime> Desktop, which runs containers in a virtual machine` | Use a Linux server with a native runtime, or Apple containers on a Mac |
| `restricted KVM spaces need vsock on the host: /dev/vhost-vsock is missing (load the vhost_vsock kernel module)` | Run `sudo modprobe vhost_vsock` |
| `restricted spaces unavailable: relay socket not started` (server log) | The socket directory's parent must be writable by the knot user |
| The space starts but its agent never connects | The image's entrypoint downloads the agent instead of using the one knot provided; on SELinux hosts, set `server.restricted.selinux_relabel` |
