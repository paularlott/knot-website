---
description: Reassign ownership of a stopped space to another user on the same knot server.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/spaces/transfer/
sources:
    - resource: https://getknot.dev/docs/spaces/transfer/
status: stable
tags:
    - spaces
    - storage
title: Transfer Spaces
type: Guide
---
# Transfer Spaces

Spaces can be transferred between users on the same Knot server. This feature allows ownership of a space to be reassigned to another user.

---

## How to Transfer a Space

1. Navigate to the **`Spaces`** page.
2. Select the space you want to transfer.
3. Click the **`Transfer To...`** button from the space's menu.
4. A dialog will appear, allowing you to select the target user from a dropdown list.
   - Click the target user's name in the dropdown to select them.

5. Click the **`Transfer Space to`** button to complete the transfer.

---

## Important Notes

- Once the space is transferred, it will no longer be available to the original user.
- Only **stopped spaces** can be transferred. If the space is running, the transfer option will not be available.
- KVM spaces and spaces that belong to a [pool](pools.md) can't be transferred.
- Transferring a space you don't own also needs **Manage Spaces**.
- People the space is shared with keep their access.
- A VS Code tunnel stays with the GitHub or Microsoft account that signed it in, so that account keeps its access until the new owner [signs it out](vscode-tunnel.md#who-can-use-the-tunnel).




To give another user access to a running space without stopping it, use the **`Share`** space option instead.



Ensure the target user's name is clicked in the dropdown list to confirm the selection.
