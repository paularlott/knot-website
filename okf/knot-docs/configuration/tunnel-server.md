---
description: Securely expose local HTTP and HTTPS services to the internet via a knot server.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/configuration/tunnel-server/
sources:
    - resource: https://getknot.dev/docs/configuration/tunnel-server/
status: stable
tags:
    - networking
    - configuration
title: Tunnel Server
type: Overview
---
# Tunnel Server

Tunnels allow local HTTP and HTTPS services to be securely exposed on the internet via a Knot server.

---

## Configuring the Server

To enable tunneling, the Knot server must be configured to allow tunnel traffic. Add the following configuration to the `knot.toml` file adjusting as required:

```toml
[server]
listen_tunnel = "0.0.0.0:3001"
# tunnel_server = "https://knot.internal:3001"
tunnel_domain = "*.tunnel.knot.internal"
```

### Configuration Parameters

- **`listen_tunnel`**: The address and port the server will listen on for tunnel traffic. Ensure your firewall is configured to allow traffic to this port.

- **`tunnel_server`** *(optional)*: The address of the tunnel server. By default, this is the URL of the Knot server instance. This setting is only required when multiple Knot instances are behind a load balancer. In such cases, this URL should point to each individual Knot server.

- **`tunnel_domain`**: The wildcard domain name under which tunnels will appear. For example: `<user>--<tunnel name>.tunnel.knot.internal`.

  Use a different domain to the `wildcard_domain`: a tunnel's host, `<user>--<tunnel name>`, has the same shape as the host of a space's default web port, `<user>--<space>`. With the two domains the same, a tunnel and a space of the same name clash and the tunnel takes precedence; the server logs a warning at start.
