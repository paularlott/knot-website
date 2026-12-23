---
description: Webhook sinks POST matching events to a URL with an HMAC-signed, Go-templated JSON body for full payload control.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/reference/events/webhook-sinks/
sources:
    - resource: https://getknot.dev/reference/events/webhook-sinks/
status: stable
tags:
    - api
    - events
title: Webhook Sinks
type: Reference
---
# Webhook Sinks

Webhook sinks POST an HTTP request to a configured URL when a matching event fires. The request body is rendered through a Go template giving you full control over the payload structure.

---

## Configuration

| Field | Description |
|-------|-------------|
| **URL** | Target URL to POST to. Must accept `application/json`. |
| **Secret** | HMAC-SHA256 signing key. Auto-generated on creation. Masked in list view; click the eye icon to reveal in the edit form. |
| **Headers** | Custom HTTP headers appended to every request. |
| **Body Template** | Go template rendered into the JSON request body. Leave empty to use the default template. |

Webhooks can't be sent to a cloud provider's metadata address, such as `169.254.169.254`, except on a leaf node.

---

## Request Format

### Headers

Every webhook request includes these headers:

| Header | Description |
|--------|-------------|
| `Content-Type` | `application/json` |
| `X-Knot-Event-Id` | UUIDv7 event identifier |
| `X-Knot-Event-Type` | Event type string (e.g. `space.started`) |
| `X-Knot-Event-Ts` | Event time (RFC 3339) |
| `X-Knot-Signature` | `sha256=<hex HMAC-SHA256 of body using secret>` |

Any custom headers from the sink configuration are appended.

### Signature Verification

To verify the request is from knot, compute the HMAC-SHA256 of the raw body and compare:

```python
import hmac, hashlib

def verify(body, signature, secret):
    expected = "sha256=" + hmac.new(
        secret.encode(), body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)

# usage
# verify(request.body, request.headers["X-Knot-Signature"], "your-secret")
```

### Success Criteria

HTTP 2xx within the 10-second timeout is success. Any other status code or network error triggers a retry (3 attempts, 5s / 15s backoff).

---

## Template Variables

The body template uses Go template syntax with `${{ }}` delimiters. The following variables are available:

### `.event`

The firing event.

| Variable | Description |
|----------|-------------|
| `${{ .event.id }}` | UUIDv7 event identifier |
| `${{ .event.type }}` | Event type string |
| `${{ .event.ts }}` | Event time, an RFC 3339 UTC string |
| `${{ .event.data }}` | Event payload as a map (use `${{ json .event.data }}` to embed as JSON) |

### `.space`

The source space.

| Variable | Description |
|----------|-------------|
| `${{ .space.id }}` | Space UUID |
| `${{ .space.name }}` | Space name |
| `${{ json .space.urls }}` | URLs of the web (`http` and `https`) ports as a JSON object, keyed by port name |
| `${{ .space.default_url }}` | URL of the space's default web port, `https://<username>--<spacename>.<domain>`; empty when the template declares no web ports |

`.space.urls` has an entry for each `http` and `https` port the template declares: `https://<username>--<spacename>--<port>.<domain>`, lowercased. `tcp` and `shared` ports have no URL, so they are left out. When the server's `user_subdomains` setting gives the space's owner per-user hosts, the URLs take that form instead: `https://<spacename>--<port>.<username>.<domain>`, and `https://<spacename>.<username>.<domain>` for `.space.default_url`, where the domain is the server's `user_domain` when it sets one. A pool member's URLs use the pool's name. When the part before the first dot would pass the 63 characters DNS allows, the space name is cut short and ends with a hyphen and an 8-character hash of the full name, which knot routes by. For example, if the template defines ports `web` (80) and `web2` (8080):

```json
"urls": {
  "web": "https://alice--myspace--80.knot.example.com",
  "web2": "https://alice--myspace--8080.knot.example.com"
}
```

### `.actor`

Who or what triggered the event. For a custom event raised through the API, that is the caller, even when the space belongs to someone else.

| Variable | Description |
|----------|-------------|
| `${{ .actor.id }}` | User ID of whoever raised the event, or of the space's owner for system events |
| `${{ .actor.username }}` | Actor username, empty for system events |
| `${{ .actor.kind }}` | `User` for custom events, `System` for system events |

### `.custom`

Custom fields defined on the source space's template and entered at space-creation time. Each field is accessible by its name:

| Variable | Description |
|----------|-------------|
| `${{ .custom.MY_FIELD }}` | Value of a custom field named `MY_FIELD` |

For example, if your template defines custom fields `GITHUB_REPO` and `DEPLOY_ENV`, you can include them:

```json
{
  "repo": "${{ .custom.GITHUB_REPO }}",
  "env":  "${{ .custom.DEPLOY_ENV }}"
}
```

A field saved blank renders as an empty string; one the space has no value for renders as `<no value>`. See [Custom Variables](../../knot-docs/variables/custom-variables.md) for how to define custom fields on templates.

---

## Template Functions

| Function | Description | Example |
|----------|-------------|---------|
| `json` | Marshal a value to JSON | `${{ json .space.urls }}` |
| `quote` | Escape double quotes in a string | `${{ quote .space.name }}` |
| `toUpper` | Convert to uppercase | `${{ toUpper .actor.kind }}` |
| `toLower` | Convert to lowercase | `${{ toLower .event.type }}` |
| `map` | Build a map from key-value pairs | `${{ map "k" "v" "k2" "v2" }}` |

---

## Default Template

When the body template is left empty, knot uses this default:

```json
{
  "event_id":   "${{ .event.id }}",
  "event_type": "${{ .event.type }}",
  "event_ts":   "${{ .event.ts }}",
  "data": ${{ json .event.data }}
}
```

The `.space` and `.actor` scopes are omitted from the default — space info is included directly in the `data` block for `space.*` events (see below). Use a custom template if you need actor or port URLs in the webhook body.

---

## System Event Payloads

The `data` block for system events. Space lifecycle events include `space_name` and `space_id` directly in `data`; `space.created` and `space.started` also include `space_urls` and `space_default_url`:

| Event | `data` fields |
|-------|---------------|
| `space.created` | `space_name`, `space_id`, `space_urls`, `space_default_url`, `template_id`, `startup_script_id` |
| `space.started` | `space_name`, `space_id`, `space_urls`, `space_default_url`, `node_id`, `started_at` |
| `space.stopped` | `space_name`, `space_id`, `stopped_at` |
| `space.deleted` | `space_name`, `space_id`, `deleted_at` |
| `space.healthy` | `space_name`, `space_id`, `previous`, `current`, `checked_at` |
| `space.unhealthy` | `space_name`, `space_id`, `previous`, `current`, `consecutive_failures`, `checked_at` |

For custom events, `data` is whatever was passed to `knot event` / `POST /event` / `knot.event.emit()`.
