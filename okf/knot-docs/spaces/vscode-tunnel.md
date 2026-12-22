---
description: Connect to a space from desktop Visual Studio Code through a managed VSCode tunnel.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/spaces/vscode-tunnel/
sources:
    - resource: https://getknot.dev/docs/spaces/vscode-tunnel/
status: stable
tags:
    - spaces
    - networking
title: VSCode Tunnel
type: Guide
---
# VSCode Tunnel

Knot enables the management of Visual Studio Code Tunnels directly from its web interface, providing seamless access to a fully-featured VSCode editor for your spaces.

The VSCode tunnel doesn't work in a [restricted space](../templates/restricted-spaces.md): it connects out from inside the space.

---

## Accessing the VSCode Tunnel

1. Start a space from the `Spaces` page.
2. Once the space is running, the **`VSCode Tunnel`** icon  will appear.

---

## Configuring the VSCode Tunnel

- If the tunnel has not been configured, the icon will appear **red**.
- Click the red **`VSCode Tunnel`** icon to open a terminal window.
- Follow the instructions in the terminal to complete the tunnel registration using your **GitHub** or **Microsoft** account.
- Once the URL of the new tunnel is displayed, close the terminal window.

---

## Using the VSCode Tunnel

- After the tunnel is successfully established, the **`VSCode Tunnel`** icon will no longer be red.
- Click the icon to open a new tab or window with the Visual Studio Code editor.

---

## Who Can Use the Tunnel

A VS Code tunnel belongs to the GitHub or Microsoft account that signed it in and doesn't pass through knot, so removing a share or transferring the space doesn't end that account's access. To end it, run this in the space, restart the space, then sign in again with your own account:

```shell
~/.local/bin/code tunnel user logout
```

---

## Persistence Across Restarts

If the space template includes a volume for `/home/`, the following configurations will persist across space restarts:
- Tunnel configuration.
- Changes made to Visual Studio Code, including themes and extensions.
