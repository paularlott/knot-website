---
description: Event emission in space-side scripts and payload accessors in sink scripts.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/reference/libraries/event/
sources:
    - resource: https://getknot.dev/reference/libraries/event/
status: stable
tags:
    - events
    - api
    - scripting
title: knot.event
type: API Reference
---
# knot.event

The `knot.event` library provides event emission and access functions. The module is **context-sensitive** — `emit()` is available in space-side scripts, MCP tool execution, plugin handlers, and external standalone scripts, while `get_*()` and metadata functions are available only in server-side sink scripts.

---

## Execution Environment

`knot.event` exposes different functions depending on where the script runs.

| Environment | Behaviour |
|-------------|-----------|
| Remote/space scripts, `knot run-script`, Scriptling in a space | `emit()` only. Raises custom events through the space's local agent API, in every space, restricted or not (the `custom.` prefix is added automatically). Events are associated with the originating space. |
| MCP tool execution, plugin handlers | `emit()` only. Raises user-scoped custom events (as the requesting user) through the server's loopback API. There is no space context, so events use the nil space id and are not space-associated. |
| External (standalone scripts outside a space) | `emit()` only. With no local agent present, falls back to `knot.apiclient` and the server's `/api/events/emit` endpoint. User-scoped (nil space id). |
| Event sink scripts (server-side) | Payload and metadata accessors only (`get_string()`, `get_int()`, `get_bool()`, `get_list()`, `get_dict()`, `type()`, `id()`, `ts()`, `space()`, `space_urls()`, `actor()`, `custom()`). `emit()` is not available. |
| Health check scripts | `emit()` only. Through the local agent, space-associated, as for other scripts in the space. |

---

## Space-side: emit()

Available everywhere except event sink scripts: inside a space (startup scripts, run-scripts) the event is space-associated; in MCP tools, plugin handlers and external scripts it is user-scoped.

| Function | Description |
|----------|-------------|
| `emit(event_type, payload=None)` | Emit a custom event and return `True` once accepted; raises on delivery failure. The `custom.` prefix is added automatically. |

### Usage

```python
import knot.event

knot.event.emit("myapp.deployed", {"version": "1.0"})
# Becomes custom.myapp.deployed

knot.event.emit("build.complete", {
    "commit": "abc123",
    "status": "success"
})
```

---

## Server-side: sink script accessors

Available only in scripts running as event sinks (server-side).

### Payload accessors

| Function | Description |
|----------|-------------|
| `get_string(name, default="")` | Get payload parameter as string |
| `get_int(name, default=0)` | Get payload parameter as integer |
| `get_bool(name, default=False)` | Get payload parameter as boolean |
| `get_list(name, default=[])` | Get payload parameter as list |
| `get_dict(name, default={})` | Get payload parameter as dict |

### Metadata functions

| Function | Description |
|----------|-------------|
| `type()` | Event type string |
| `id()` | Event UUIDv7 id |
| `ts()` | Event time, an RFC 3339 UTC string |
| `space()` | Source space dict: `id`, `name`, `urls` and `default_url`, the URL of its default web port |
| `space_urls()` | URL of each web (`http` or `https`) port the source space's template declares, keyed by port name; empty without a wildcard domain |
| `actor()` | Actor dict (id, username, kind) |
| `custom()` | Custom fields dict |

### Usage

```python
import knot.event

# Access payload
version = knot.event.get_string("version", "unknown")
count = knot.event.get_int("count", 0)
tags = knot.event.get_list("tags", [])

# Access metadata
event_type = knot.event.type()
space = knot.event.space()
actor = knot.event.actor()
```
