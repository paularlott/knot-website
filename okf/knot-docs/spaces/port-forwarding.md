---
description: Securely forward local ports to ports inside a remote space using the knot client.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/spaces/port-forwarding/
sources:
    - resource: https://getknot.dev/docs/spaces/port-forwarding/
status: stable
tags:
    - spaces
    - networking
title: Port Forwarding
type: Guide
---
# Port Forwarding

Port forwarding allows you to securely access ports within a remote space from your local machine. This requires the Knot [client](../quick-start/client.md) to be installed on your computer, as it handles forwarding a local port to a port within the remote container.

---

## Viewing Advertised Ports

1. Ensure the space is running.
2. Click the arrow beside the running space's globe, which lists the ports besides its default web port. A space with no web ports has a **`Ports`** icon instead.
3. The list of advertised ports will appear below the dividing line. These ports cannot be clicked but are available for port forwarding.
   - For example, **SSH (2222)** in the picture below is a port to forward, while **Admin (8080)** opens in the browser.



---

## Setting Up Port Forwarding

### Step 1: Connect to the Knot Server

1. Open a terminal on your local machine.
2. Run the following command, replacing the URL with the address of your Knot server:

   ```shell
   knot connect https://knot.internal:3000
   ```

3. Approve the code in the browser window that opens, signing in if asked. On a machine without a browser, open the address shown on any device and enter the code.
4. The generated API token is stored in `~/.config/knot/knot.toml`, or in the config file in use if there is one, for future use.

---

### Step 2: Forward a Local Port to the Space

1. Forward a local port (e.g., `9010`) to a port within the space (e.g., `80`) by running the following command:

   ```shell
   knot forward port 127.0.0.1:9010 phptest 80
   ```

   - **`127.0.0.1:9010`**: The local port to forward.
   - **`phptest`**: The name of the space.
   - **`80`**: The port within the space to forward to.

2. Open a web browser and navigate to `http://127.0.0.1:9010`.
   - If everything is set up correctly, the Caddy file browser (or the service running on port 80) will open in your browser.

---

## Important Notes

- **Authentication**: Ports forwarded in this way require authentication and are not publicly accessible.
- **Security**: The Knot client ensures secure communication between your local machine and the remote space.


Port forwarding is a secure way to access services within a space without exposing them publicly.



For port forwarding between spaces within the same zone, see [Space-to-Space Port Forwarding](space-space-port-forwarding.md).
