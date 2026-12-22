---
description: Share a space with one or more users so they can SSH in and use its terminal and web interface.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/spaces/share-space/
sources:
    - resource: https://getknot.dev/docs/spaces/share-space/
status: stable
tags:
    - spaces
    - networking
title: Sharing Spaces
type: Guide
---
# Sharing Spaces

Spaces can be shared between users on the same Knot server, allowing users to access and manage the space collaboratively. Shared spaces enable users to:
- SSH into the space.
- Access its web interface.
- Use its web terminal.

---

## Key Details

- **Core**: A space can be shared with **one user at a time**.
- **Pro**: A space can be shared with **multiple users** simultaneously.
- Shared users can use the space, but only its owner, or a user with the **Manage Spaces** permission, can delete it. Stack actions (start, stop, restart and delete) leave out spaces shared with you.

---

## How to Share a Space



1. Navigate to the **`Spaces`** page.
2. Select the space you want to share.
3. Click the **`Share`** menu item.

4. A dialog will appear, allowing you to select the target user from a dropdown list.
   - Click the target user's name in the dropdown to select them.

5. Click the **`Share Space with`** button to complete the sharing process.

---

## Cancelling a Shared Space

- The owner can cancel sharing at any time by selecting the `Stop Sharing` menu item.
- Shared users can leave a shared space from the same menu.
- Once cancelled:
  - The space will no longer be accessible to the removed user.
  - SSH keys belonging to the removed user will be removed from the space.
  - Any connections the removed user has open to the space, such as SSH, terminals, VNC and logs, are closed. Web ports that are open to anyone with the URL, and anything they left running in the space, are not affected.
  - A VS Code tunnel they signed in with their own GitHub or Microsoft account still gives them access: [sign it out](vscode-tunnel.md#who-can-use-the-tunnel).

---

## Sharing via Scripting

Use the `knot.space` library to share and unshare spaces programmatically:

```python
import knot.space as space

# Share a space with a user (accepts user ID, username, or email)
space.share("my-space", "alice@example.com")

# Remove sharing for a specific user
space.unshare("my-space", user_id="alice@example.com")

# Stop all sharing (owner only)
space.unshare("my-space")
```

---

## Important Notes


Ensure the target user's name is clicked in the dropdown list to confirm the selection.
