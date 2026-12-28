---
description: Configure knot servers in a leaderless cluster using the gossip protocol.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/cluster-mode/
sources:
    - resource: https://getknot.dev/docs/configuration/cluster-mode/
status: stable
tags:
    - deployment
    - configuration
title: Cluster Mode
type: Overview
---
# Cluster Mode

The Knot server supports a **leaderless cluster mode** built on the gossip protocol. This mode can operate within the same location/datacenter or across multiple geographic regions, providing flexibility and scalability.

Cluster mode allows Knot servers to be placed close to developers, minimizing latency and maximizing performance. Users and templates can be managed seamlessly from any location.

Cluster mode supports communication over both `https` and `TCP / UDP` connections. While `TCP / UDP` is the preferred method for its performance and reliability, `https` can be used when direct connections are unavailable.

Mesh networks like [Netbird](https://netbird.io) or [Tailscale](https://tailscale.com) can help establish secure worldwide connections between servers.

---

## Enabling Cluster Mode

To enable cluster mode, configure the `server.zone` option in the `knot.toml` file for each server. The `zone` setting identifies the location of each Knot server. For example, servers in Australia could use `zone = "au"`, while servers in the United Kingdom could use `zone = "gb"`. There are no restrictions on naming.


All servers must be using either `https` or `TCP / UDP` for communication, at this time it's not possible to mix transports within the same cluster.


---

### Configuring with HTTPS

In this mode, Knot servers communicate over `https`. All servers must be able to reach each other. Temporary network failures are handled gracefully, and depending on the number of servers in the cluster, data may be routed around the failure. If not, servers will catch up on missing data once connectivity is restored.

To enable cluster mode over `https`, add the following configuration to your `knot.toml` file and adjust as needed:

```toml {{filename="knot.toml"}}
[server]
zone = 'au'

[server.cluster]
advertise_addr = 'https://knot1.internal/'
key = 'NDJuIFxrRbWLp6tKhVzyqNs5H5fCK1Cl'
peers = ['https://knot1.internal', 'https://knot2.internal', 'https://knot3.internal']
```

#### Configuration Parameters

- **`advertise_addr`**: The address this server advertises to the cluster. Other servers will use this address to connect. A [leaf server](leaf-mode.md) can't have one, and won't start with it.
- **`key`**: A key used to authenticate nodes within the cluster. Generate it using `knot genkey`.
- **`peers`**: A list of known servers. These should be the most stable servers, as they are used by nodes during startup to find existing cluster members. Once a server joins the cluster, it discovers other members dynamically. If all connections are lost, the server will retry the peers listed here. The first server can go without while it is the only one. When you add a second, list it here too and raise `min_cluster_size` to `2`, or the two may each act as leader for a while after a restart, or not find each other again.


Use this mode only when `TCP / UDP` connections between Knot servers are unavailable.


---

### Configuring with TCP / UDP

In this mode, Knot servers communicate over `TCP` or `UDP`. The protocol is chosen dynamically for each message to balance performance and reliability. As with `https` mode, temporary network failures are handled gracefully, and servers will catch up on missing data once connectivity is restored.

To enable cluster mode over `TCP / UDP`, add the following configuration to your `knot.toml` file and adjust as needed:

```toml {{filename="knot.toml"}}
[server]
zone = 'au'

[server.cluster]
advertise_addr = 'knot1.internal:3100'
bind_addr = '0.0.0.0:3100'
key = 'NDJuIFxrRbWLp6tKhVzyqNs5H5fCK1Cl'
peers = ['knot1.internal:3100', 'knot2.internal:3100', 'knot3.internal:3100']
compression = true
```

#### Configuration Parameters

- **`advertise_addr`**: The address this server advertises to the cluster. Other servers will use this address to connect. A [leaf server](leaf-mode.md) can't have one, and won't start with it.
- **`bind_addr`**: The address and port this server binds to for cluster communication.
- **`key`**: A key used to encrypt data between cluster members. Generate it using `knot genkey`.
- **`peers`**: A list of known servers. These should be the most stable servers, as they are used by nodes during startup to find existing cluster members. Once a server joins the cluster, it discovers other members dynamically. If all connections are lost, the server will retry the peers listed here. The first server can go without while it is the only one. When you add a second, list it here too and raise `min_cluster_size` to `2`, or the two may each act as leader for a while after a restart, or not find each other again.
- **`compression`**: Enables or disables data compression for communication between cluster members. Compression is enabled by default and should work in most cases.
- **`tcp_only`**: Use `TCP` only for cluster communication — for environments where `UDP` is unavailable.
- **`min_cluster_size`**: The fewest servers of the zone that must be up and see each other before one of them can lead it, `1` by default. It must be more than half of the **largest** number of servers the zone will have, and the same on every one of them: `2` for up to three servers, `3` for four or five. Leave it at `1` only for a single server. While fewer servers than this can see each other, the zone has no leader: spaces that are running carry on, but none can be started, pools aren't kept at their size, and events wait. It all resumes once enough servers are back, though events more than about 10 minutes old are dropped.
- **`expected_cluster_size`**: How many servers the zone has when all are up, `0` (not set) by default. See [Zones of a Fixed Size](#zones-of-a-fixed-size).
- **`force_start`**: Start even if this server has been away from the cluster for more than 7 days, which is refused otherwise. For one start only: see [a server that was off for more than 7 days](cluster-mode/replacing-a-server.md#a-server-that-was-off-for-more-than-7-days).
- **`allow_leaf_nodes`**: Whether [leaf nodes](leaf-mode.md) may connect to this server, `true` by default.
- **`direct_url`**: The URL at which servers that share this one's `server.url` can call it directly, e.g. `https://10.0.0.5:3000`. It is worked out when not set: see [Servers Sharing One URL](#servers-sharing-one-url).

Every member of a zone must also be configured with the **same `encrypt` key** (`server.encrypt`, generated with `knot genkey`): it derives agent registration keys, agent tokens and the zone's agent TLS certificate. knot refuses to start without it. Servers in different zones can use different keys.

A space's agent connects to every server in its zone, so the space can be used through any of them. The agent checks each server against the fingerprint of the zone's agent TLS certificate. There is no agent certificate to configure: each server derives it from the `encrypt` key, so all servers with the same key serve the same certificate. A server with a different key serves a different certificate, and the agents of spaces started on the other servers refuse it. That server logs a warning naming each zone member whose agent certificate differs, and the server an agent refused logs `an agent rejected this server's agent TLS certificate`. Give every server in the zone the same `encrypt` key and restart it.

A [restricted space](../templates/restricted-spaces.md#in-a-cluster) has no network, so its agent reaches every server through the relay of the server that started it. While that server is down the space can't be used through the others; when it comes back, the agent reconnects to all of them.

Each option can also be set with a command line flag or environment variable, such as `--cluster-key` / `KNOT_CLUSTER_KEY`, `--allow-leaf-nodes` / `KNOT_ALLOW_LEAF_NODES`, `--min-cluster-size` / `KNOT_CLUSTER_MIN_CLUSTER_SIZE` and `--expected-cluster-size` / `KNOT_CLUSTER_EXPECTED_CLUSTER_SIZE`.

---

## Zones of a Fixed Size

If a zone always has the same servers, tell them how many there are:

```toml {{filename="knot.toml"}}
[server.cluster]
min_cluster_size = 3
expected_cluster_size = 4
```

When one server restarts while another is down, or a blank server takes the place of a lost one, spaces can then usually be started again within seconds. Without it they may have to wait, for up to about five and a half minutes, in case the server that is down knows of something still under way.

By setting it you promise that no other server joins the zone:

- **Adding a server**: stop all the zone's servers, change both settings on every one, then start them.
- **Replacing a server**: stop the old one normally if you can, make sure it stays off, and start the new one with an empty database. The other servers don't need a restart. In a zone of two, [restarting one later](cluster-mode/replacing-a-server.md#adding-the-new-server) can mean a wait.
- Only add or replace a server while the others can all see each other.

`min_cluster_size` can't be more than `expected_cluster_size`. Leave `expected_cluster_size` unset if servers come and go.

---

## Servers Sharing One URL

Servers in the same zone can share one `server.url`, for example behind a load balancer, for high availability or scale. Each zone must have its own URL: `https://knot.example.com` can cover every server in one zone, but a second zone needs another, such as `https://knot2.example.com`.

A space runs on one server, and that server starts, stops, restarts and deletes it, so a request that reaches another is passed on. While that server is offline, the space can't be started, unless it is [moved to another](cluster-mode/replacing-a-server.md#moving-its-spaces). Servers with the same `server.url` call each other directly for this, so each must be able to reach the others' web port as well as the cluster port. Certificates aren't verified on these calls.

The address used is the host of `advertise_addr` with the port of `server.listen`, or `advertise_addr` itself when the cluster uses `https`. Set `server.cluster.direct_url` (`--cluster-direct-url` / `KNOT_CLUSTER_DIRECT_URL`) on a server when that address doesn't reach its web port:

```toml {{filename="knot.toml"}}
[server.cluster]
direct_url = 'https://10.0.0.5:3000'
```

This is needed when `server.listen` is a loopback address, `advertise_addr` is an SRV name, or a proxy or firewall is in the way. A proxy between the servers must not route by host name, as these requests carry the host of `server.url`.

---

## Viewing Cluster Health

When Knot is running in cluster mode, a new menu item, `Cluster Info`, becomes available for admin users and those with the appropriate permissions. This menu displays a table of all servers in the cluster, including their zones and other relevant information.

The server shown as **Master** is its zone's leader, which these pages and the logs call the leader. Every other server shows its state, such as `Alive`. If a zone has no leader, a notice above the table names it: its running spaces carry on, but none can be started until it has one.
