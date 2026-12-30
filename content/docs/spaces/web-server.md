---
title: Accessing Web Pages
linkTitle: Web Pages
description: View web pages and services exposed by a space directly in the browser with the web button and the Ports menu.
type: Guide
tags: [spaces, networking]
weight: 60
---

When a space is configured to expose web ports (e.g., for a web server), you can open them from the Spaces page: the globe opens its default web port, and the **`Ports`** menu lists any others.

---

## Viewing Exposed Ports

1. Ensure the space is running.
2. Click the globe next to the running space to open its [default web port](#web-addresses) in a new browser tab.
3. If the space has other ports, a **`Ports`** icon is shown beside the globe. Click it to list them:
   - **Clickable Ports**: The top group of ports in the menu are clickable. Clicking a port name or number will open a new browser tab pointing to that port.
   - **Informational Ports**: The bottom group of ports is for use with command-line port forwarding and is shown for informational purposes only.

4. For example, clicking the globe of a space whose web port is 80 will open the web interface exposed by the space.

{{< zoom-picture src="/docs/quick-start/local-containers/images/ports-menu.webp" caption="The Globe and the Ports Menu" >}}

---

## Web Addresses

Each web port is reached at its own host under the server's wildcard domain, here `*.knot.example.com`:

| Address | Opens |
|---|---|
| `https://alice--myspace.knot.example.com` | The space's default web port |
| `https://alice--myspace--8080.knot.example.com` | Port 8080 |
| `https://alice--myspace--vnc.knot.example.com` | The web VNC desktop, signed in |
| `https://alice--myspace--code.knot.example.com` | code-server, signed in |

The default web port is the template's HTTP or HTTPS port marked as the default with its star in the template form, or its first HTTP or HTTPS port when none is marked. A space whose template declares no web ports, such as a manual space, uses the first `--http-port` its agent was started with, or the first `--https-port` when it has no `--http-port`. The globe on the Spaces page opens it at the address without a port; the numbered address for every port keeps working.

A space's alt names and pools work the same way: `alice--myalias`, `alice--mypool--8080`. Names too long for DNS are shortened with a hash, as described in [DNS Troubleshooting](/docs/troubleshooting/dns/). A username with a dot can't be part of one DNS name, so its addresses use a form without one, ending in a hash: `john.smith` is `0-john-smith-f10b01a9`. The web interface, API and `knot.server.host_label` give the right address.

### Per-user subdomains

When the server's [`user_subdomains`](/docs/configuration/#space-web-addresses) setting gives you them, because it is `on` or names a group you're in, your spaces are also reached under a subdomain of your own, and the web interface, API, MCP tools and events show these addresses first:

| Address | Opens |
|---|---|
| `https://myspace.alice.knot.example.com` | The space's default web port |
| `https://myspace--8080.alice.knot.example.com` | Port 8080 |

The server can put these under another domain with its [`user_domain`](/docs/configuration/#a-separate-domain-for-per-user-hosts) setting, such as `https://myspace.alice.example.com`; they are then not served under the wildcard domain.

The flat addresses above keep working. Web VNC and code-server are only on the flat address. A username containing a dot, or longer than 63 characters, has no subdomain of its own, and nor does one that clashes with one of the server's own names under `user_domain`.

---

## Example: Caddy File Browser

{{< zoom-picture src="/docs/quick-start/local-containers/images/space-web.webp" caption="A PHP Page on Port 80" >}}

If the space is running the Knot PHP image, clicking the globe will open the Caddy file browser, or your own page once you add one, as shown here.

Other container images may display different content depending on their configuration.

---

## Important Notes

- **Authentication**: Ports exposed via the web interface do not require authentication to access them.
- **Port Groups**:
  - The **top group** in the Ports menu is interactive and allows direct access to web pages or services.
  - The **bottom group** is for advanced users who need to forward ports via the command line.

{{< tip "warning" >}}
Be cautious when exposing ports via the web interface, as they are accessible without authentication.
{{< /tip >}}
