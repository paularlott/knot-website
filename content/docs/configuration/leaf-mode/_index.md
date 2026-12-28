---
title: Leaf Node
description: Run a local knot server with access to cluster templates and resources.
type: Overview
tags: [deployment, networking, configuration]
weight: 30
---

Leaf node mode allows a Knot server to run on a local machine while maintaining access to templates and resources configured within the cluster. This setup is ideal for scenarios where performance is critical or when accessing resources that are only available in a local configuration.

By default, support for leaf mode is enabled. However, it can be disabled by setting `server.cluster.allow_leaf_nodes` to `false` in the `knot.toml` configuration file.

{{< mermaid >}}
flowchart LR
  K1["Knot Server 1"]
  K2["Knot Server 2"]
  K3["Knot Server 3"]
  Leaf["Leaf Node\n(Knot Server 4)"]
  K1 <-.->|gossip| K2
  K2 <-.->|gossip| K3
  K3 <-.->|gossip| K1
  K2 --> Leaf
{{< /mermaid >}}

---

## Configuring the Leaf Server

To configure a leaf server, follow these steps:

### 1. Set Up the Local Server

Begin by setting up a Knot server on the local workstation. Follow the [Local Containers Server Setup Guide](../../quick-start/local-containers/server-setup/), but **do not start the server yet**. Once the setup is complete, return to this guide.

---

### 2. Create a Personal Access Token

A personal access token with **Full Access** is required for the leaf server to connect to the cluster — a scoped token is rejected. To create one:

1. Log in to the Knot server that the leaf will connect to.
2. Click on `API Tokens` in the menu. If this option is unavailable, request permission from your site administrator.
3. Click `New API Token` and enter a **Token Name** (e.g., `Leaf Test`) to identify it. Leave **Full Access** selected.
   {{< zoom-picture src="/docs/api-tokens/images/token-form.webp" caption="New API Token Form" >}}
4. Click `Create Token` to generate the access token.
   {{< zoom-picture src="/docs/api-tokens/images/token-list.webp" caption="List of Available Tokens" >}}

---

### 3. Configure the Leaf Node

Give the leaf its own `server.encrypt` key (any `knot genkey` output — it is not shared with the cluster): the leaf's agent registration keys and its agent TLS certificate are derived from it, and the server refuses to start without one.

Add the token and server information to the `knot.toml` configuration file of the leaf node:

```toml
[server.origin]
server = "https://knot-server.internal"
token = "tk_dp2IlH_wQWIA_ad_UApHjAGYLZMcvn4vsH383N-AB2I="
```

#### Configuration Parameters

- **`server`**: The URL of the Knot server that the leaf will connect to.
- **`token`**: The API token generated in the previous step. Click the token in the list to copy it to your clipboard for easy pasting.

A leaf isn't a member of the cluster: leave `advertise_addr` out of its `[server.cluster]` section, or it won't start.

---

### 4. Start the Leaf Server

Start the Knot server on the local machine using the following command:

```shell
knot server --config knot.toml
```

Once the server is running, open the web interface of the local instance at `https://knot.internal:3000` (as per the Local Containers guide). Log in using your email address and password from the cluster.

---

## What a Leaf Receives

A leaf receives only what its user can see: global items allowed by zone and group, and the user's own. Restricted and local variables are never sent; protected ones are, as the leaf needs them to start spaces. Items are added and removed as the user's groups change.

Update leaves together with their origin server.

---

## Controlling Template Availability

Templates can be configured to be available only on leaf nodes or excluded from leaf nodes using the reserved **`<leaf-node>`** zone name. For more information, see [Limit to Zones](../../templates/managing/#zones-and-access-control) in the Managing Templates documentation.

{{< tip >}}
- **`<leaf-node>`**: The template is only shown on leaf node servers
- **`!<leaf-node>`**: The template is excluded from leaf node servers (available only on the cluster)
{{< /tip >}}

---

{{< tip "warning" >}}
Tokens that have not been used for access in over two weeks are automatically removed from the system.
{{< /tip >}}
