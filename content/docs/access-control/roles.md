---
title: Managing Roles
description: Create, edit, and delete roles and assign permissions that define what users can do in knot.
type: Guide
tags: [security, authentication]
weight: 20
---

In Knot, roles are used to control access to features. Each role is assigned one or more permissions, which define what a user can do within the system. When a user is assigned multiple roles, the permissions from all roles are combined, granting the user access to all associated features.

The built-in **Admin** role holds every permission except **Backup Server**, **Link Users** and **Run AI Scripts**; it can't be edited or deleted. An OIDC provider can assign it through the provider's `admin_name` setting instead of an Identity Provider Name. A new server also creates a **Backup User** role holding **Backup Server** and gives it to the first user. Backup User is an ordinary role — it can be edited, assigned, or deleted like any role you create.

---

### Creating Roles

To create a new role:

1. From the `Admin` menu, select `Roles` and then click `New Role`.

{{< zoom-picture src="/docs/access-control/images/roles.webp" caption="The Roles Page" >}}
2. Fill out the form presented:
   {{< zoom-picture src="/docs/access-control/images/role-form.webp" caption="Create and Edit Role Form" >}}

#### Role Configuration Options

- **`Name`**: The name of the role, used to identify it within the system.

- **`Identity Provider Name`** {{< pro-badge >}} *(optional)*: The name single sign-on gives this role. Users get the role while their sign-in claims hold this name and lose it when they don't. Leave it empty to assign the role in knot. The field only appears when an OIDC provider has `sync_roles` on. See [Roles and groups from the provider](/docs/configuration/oauth/#roles-and-groups-from-the-provider).

- **`Permissions for Role`**: A list of available permissions that can be assigned to the role. Select the permissions that define the role's access. Unless you're an admin, you can only add permissions you hold.

3. Click `Create` to save the new role in the system.


---

## Available Permissions

Roles grant the permissions below; when a user holds multiple roles, the permissions combine.

### Audit

| Permission | Description |
|---|---|
| View Audit Logs | View the audit log of system activity. |
| Download Audit Logs | Export audit log entries to a file. |

### System

| Permission | Description |
|---|---|
| View Cluster Info | View cluster node and topology information. |
| View Plugins | View the loaded plugins inventory. |
| Backup Server | Back up all of the server's data, including every user's files and credentials, and restore it. Equivalent to full access, so it is **not** part of the Admin role. A new server creates a **Backup User** role with it, and gives that role to the first user. |

### User Management

| Permission | Description |
|---|---|
| Manage Groups | Create, edit, and delete user groups. |
| Manage Roles | Create, edit, and delete roles and their permissions. |
| Manage Users | Create, edit, and delete user accounts. |
| Link Users | Grant one user the ability to switch into another account from the profile menu. Treat as impersonation-grade: the holder can link to any account, administrators included. Not part of the Admin role: give it through a role you create. |

### Resource Management

| Permission | Description |
|---|---|
| Manage Spaces | Manage any space, including those owned by other users. |
| Manage Templates | Create, edit, and delete space templates. |
| Manage Variables | Create, edit, and delete system variables. |
| Manage Volumes | Create, edit, and delete volumes. |

### File Storage

| Permission | Description |
|---|---|
| Use File Storage | Create and delete own buckets and manage their files. |
| Share Buckets | Share own buckets with users, groups or everyone. |
| Transfer Buckets | Transfer own buckets to another user. |
| Manage File Storage | Full access to every bucket, including sharing and transferring any bucket. |

### AI Tools

| Permission | Description |
|---|---|
| Use MCP Server | Connect to the knot MCP server. |
| Use Web Assistant | Use the built-in web AI assistant. |
| Manage MCP Servers | List, switch off and delete other users' MCP servers. Everyone manages their own. |
| Run AI Scripts | Let the AI assistant write and run scripts against the API as you. Scripts that make changes need your approval. Not part of the Admin role: give it through a role you create. See [MCP Tools](/docs/ai/mcp-tools/#ai-written-scripts). |

### Scripting

| Permission | Description |
|---|---|
| Manage System Scripts | Create and edit system (global) scripts. |
| Execute System Scripts | Run system (global) scripts. |
| Manage Own Scripts | Create and edit your own scripts. |
| Execute Own Scripts | Run your own scripts. |

### Events, Skills & Slash Commands

| Permission | Description |
|---|---|
| Manage Own Event Sinks | Create and manage your own event sinks. |
| Manage Global Event Sinks | Create and manage global event sinks. |
| Manage Global Skills | Create and edit global skills. |
| Manage Own Skills | Create and edit your own skills. |
| Manage Global Slash Commands | Create and edit global slash commands. |
| Manage Own Slash Commands | Create and edit your own slash commands. |

### Stacks

| Permission | Description |
|---|---|
| Manage Global Stack Definitions | Create, edit, and delete global (system) stack definitions. |
| Manage Own Stack Definitions | Create, edit, and delete personal stack definitions. |
| Use Stack Definitions | Create spaces from stack definitions. |

### Methods & Tunnels

| Permission | Description |
|---|---|
| Use Space Methods Shared by Others | Call space methods shared by other users. |
| Use Tunnels | Expose a local or space port as a public URL via a knot tunnel. |

### Space Operations

| Permission | Description |
|---|---|
| Use Spaces | Create and run spaces. |
| Use Space Pools | Create and run space pools. |
| Set Space Dependencies | Configure dependencies between spaces. |
| Edit Space Jobs | Edit the scheduled jobs of your own spaces. |
| Use User Startup Script | Set a user startup script that runs when a space starts. |
| Share Spaces | Share your spaces with other users. |
| Transfer Spaces | Transfer ownership of your spaces to another user. |
| Use Code Server | Open code-server in a space. |
| View Logs | View the log window for a space. |
| Use SSH | Connect to spaces over SSH. |
| Use VNC | Use the VNC graphical desktop in a space. |
| Use VSCode Tunnel | Connect to a space via a VS Code tunnel. |
| Use Web Terminal | Use the web terminal in a space. |
| Run Commands | Execute commands inside a space. |
| Copy Files | Copy files to and from a space. |

{{< tip >}}
Knot Pro adds two further Space Operations permissions {{< pro-badge >}}: **Use Log Sinks** (permission ID `42`), running a space that receives the logs of your other spaces, and **Use Personal Secrets** (permission ID `51`), storing a 1Password service account token and reading your own secrets from spaces, scripts and the CLI.
{{< /tip >}}

---

### Deleting a Role

To delete a role:

1. Select the menu item for the role you want to delete.
2. Click `Delete` and confirm the action.

---

### Editing a Role

Editing a role is similar to creating one:

1. Select the `Edit` option from the role menu. The built-in Admin role has no `Edit` or `Delete` option.
2. Update the role details, such as its name or assigned permissions.
