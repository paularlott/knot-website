---
title: Transfer Spaces
description: Reassign ownership of a stopped space to another user on the same knot server.
type: Guide
tags: [spaces, storage]
weight: 70
---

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
- KVM spaces and spaces that belong to a [pool](/docs/spaces/pools/) can't be transferred.
- Transferring a space you don't own also needs **Manage Spaces**.
- People the space is shared with keep their access.
- A VS Code tunnel stays with the GitHub or Microsoft account that signed it in, so that account keeps its access until the new owner [signs it out](/docs/spaces/vscode-tunnel/#who-can-use-the-tunnel).

{{< zoom-picture src="/docs/spaces/images/space-transfer.webp" caption="The Transfer Space Dialog" >}}

{{< tip >}}
To give another user access to a running space without stopping it, use the **`Share`** space option instead.
{{< /tip >}}

{{< tip "warning" >}}
Ensure the target user's name is clicked in the dropdown list to confirm the selection.
{{< /tip >}}
