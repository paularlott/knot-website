---
description: Call plugins' declared handlers as the requesting user - in-process between plugins, over the authenticated loopback from user-created tools.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/reference/libraries/plugin/
sources:
    - resource: https://getknot.dev/reference/libraries/plugin/
status: stable
tags:
    - api
    - scripting
    - plugins
title: knot.plugin
type: API Reference
---
# knot.plugin

The `knot.plugin` library calls a plugin's **declared** handlers — the `[[tool.knot.handlers]]` contract the browser's `pluginFetch` uses — as the requesting user. One call contract, two transports: the environment decides which, and both behave identically — same signature (`method` kwarg included), same name validation, declared-handlers-only, the declaration's gate enforced before any plugin code runs. Only the transport differs.

---

## Execution Environment

| Environment | Behaviour |
|-------------|-----------|
| Plugin handler environments (pages, MCP tools plugins expose, field handlers) | In-process bridge between plugins of the same trust domain. The declaration's gate is checked at the call boundary. |
| MCP server (user-created tools, event sinks) | The call rides the in-process loopback — the same authenticated transport the other `knot.*` libraries use — through the real web dispatch, so gates apply exactly as for a browser fetch. |
| Agent / spaces | Not available. |

---

## Functions

| Function | Description |
|----------|-------------|
| `call(plugin, handler, params=None, method="GET")` | Call a plugin's declared handler as the requesting user. `params` (a dict) become the query string for `GET`, the default. Returns the handler's JSON answer converted to Scriptling values (normally a dict). |
| `call(plugin, handler, params, method="POST")` | POST variant: `params` travel as a JSON body, for handlers that branch on `request["method"]`. `method` must be `GET` or `POST`. |

`params` and `method` may be passed positionally or by keyword; any other keyword argument raises an error.

Errors raise: `permission denied` when the requesting user fails the declaration's gate, `not addressable` for a handler without a `[[tool.knot.handlers]]` declaration (or an unknown plugin), and the handler's own failure otherwise. The called handler gets the usual [`request` argument](../../knot-docs/plugins/writing-plugins/scriptling.md#the-request-argument) and `knot.identity`, so it can self-check exactly as a page handler does.

```python
import knot.plugin as kp

result = kp.call("metrics", "export_all", {"range": "1h"})
# Submit-style handler (branches on request["method"]):
result = kp.call("metrics", "submit", {"range": "1h"}, method="POST")
```

---

## See also

- [MCP Tools — calling plugins from tools](../../knot-docs/plugins/writing-plugins/mcp-tools.md) — the trust boundary the two transports draw.
- [Plugin Pages](../../knot-docs/plugins/writing-plugins/pages.md) — the handler-URL and gate contract underneath every call.
