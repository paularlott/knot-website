---
title: Logging
description: Collect, forward, and view service logs from a space using rsyslog and the HTTP log API.
type: Guide
tags: [spaces, logging]
weight: 110
---

Spaces built using the Knot base images utilize `rsyslog` to collect logs from services running within the space. These logs are forwarded by the Knot agent to the Knot server for storage and viewing.

---

## Viewing Logs

Once a space is running, logs can be accessed directly from the **Spaces** page:

1. Click the **`Logs`** button next to the space whose logs you want to view.
2. A window will open, tailing the logs in real-time.

{{< zoom-picture src="/docs/quick-start/local-containers/images/logs.webp" caption="Space Log Viewer" >}}

### The Start-up Log

Until a space's agent connects, its log shows each step of the start: preparing the volumes, pulling the image and starting the space. If the start fails, the last line says why, for example `Couldn't pull image …`.

- When a start fails, the **Spaces** page shows **Failed to start** and a **View start-up log** link beside the space until it is started again or stopped. `knot space list` shows it too, and the API has it as `start_failed`.
- `knot space logs <space>` shows the same log, or says why there is none.
- In a [cluster](/docs/configuration/cluster-mode/), any server in the space's zone shows the log, whichever one is starting the space.
- The log covers the latest start only. It is held in memory, so it is lost when the server that ran the start restarts, and it can be cleared about two hours after its last line. The space goes on being shown as failed to start.

### Logs in a Cluster

A running space sends its log to every server in its zone, and a server that the space connects to later is given the earlier lines too, up to the last 1,000 lines or about 1 MB. A server that restarts, or loses its connection to the space for a while, starts with an empty log for it and shows what comes from then on. For logs you need to keep, forward them to a [logging service](/docs/configuration/logging/).

### The Agent's Own Logs

The agent writes its own records to the space's log as well as to its output, which is the container's log (`docker logs`, `podman logs`), so you can see what it's doing without access to the container. Each is shown under the part of the agent it came from:

| Service | What it logs |
|---------|--------------|
| `knot_agent` | The agent itself: connecting to the server, failures, script errors |
| `knot_script` | What startup and shutdown scripts print, a line at a time, and what they log |
| `knot_sync` | [Sync projects](/docs/file-storage/using-files/#sync-projects) |
| `knot_jobs` | [Scheduled jobs](../jobs/) |

The agent's [log level](/docs/configuration/logging/) (`--log-level`, `KNOT_LOGLEVEL`) sets which of its records reach the container's log, and which `knot_agent` records reach the space's log. Records the agent writes while it isn't connected to the server are held and sent when it connects again.

---

## Sending Logs

The Knot agent supports two interfaces for sending logs:
- **Syslog Interface**
- **HTTP API** (supports native JSON, msgpack, Graylog GELF, and Loki formats)

### Default Ports:
- **HTTP API**: `12201`
- **Syslog Interface**: `1514`

---

### Sending Logs via `logger`

You can send messages to the syslog interface using the `logger` command:

```shell
logger test message
```

---

## HTTP API Formats

### Native JSON or Msgpack

The native JSON or msgpack format uses a simple JSON object with the following fields:

```json
{
  "service": "my-app",
  "level": "info",
  "message": "Logging a test message"
}
```

- **`service`**: The name of the service sending the log message.
- **`level`**: The log level (`debug`, `info`, or `error`).
- **`message`**: The log message content.

Any additional keys are carried through to log sinks and space log forwarding as structured fields, so this endpoint supports structured data too — e.g. `{"service":"api","level":"info","message":"done","request_id":"req-5","status":201}`.

Send the message using `curl`:

```bash
curl -X POST http://localhost:12201/logs \
  -H "Content-Type: application/json" \
  -d '{"service":"my-app", "level":"info", "message":"Logging a test message"}'
```

---

### Graylog GELF

The Graylog GELF format uses the following JSON structure:

```json
{
  "version": "1.1",
  "host": "example.org",
  "short_message": "A short message",
  "full_message": "Backtrace here\n\nmore stuff",
  "timestamp": 1291899928.412,
  "level": 3
}
```

Send the message using `curl`:

```bash
curl -X POST http://localhost:12201/gelf \
  -H "Content-Type: application/json" \
  -d '{"version":"1.1", "host":"example.org", "short_message":"A short message", "full_message":"Backtrace here\n\nmore stuff", "timestamp":1291899928.412, "level":3}'
```

{{< tip >}}
The interface accepts GELF messages but does not validate them, so non-conforming messages may still be sent. Additional fields (the `_`-prefixed kind) are carried through to log sinks and space log forwarding as structured data — e.g. `"_request_id":"req-9"`.
{{< /tip >}}

---

### Loki

The Loki-compatible endpoint accepts logs in the following JSON format:

```json
{
  "streams": [
    {
      "stream": {
        "label": "my-app"
      },
      "values": [
        [ "1620000000", "Logging a test message" ]
      ]
    }
  ]
}
```

Send the message using `curl`:

```bash
curl -X POST http://localhost:12201/loki/api/v1/push \
  -H "Content-Type: application/json" \
  -d '{"streams": [{"stream": {"label": "my-app"}, "values": [[ "1620000000", "Logging a test message" ]]}]}'
```

{{< tip >}}
- The interface accepts Loki messages but does not validate them, so non-conforming messages may still be sent.
- Only JSON-formatted log messages are supported.
- When a log line is a JSON object with a `msg` or `message` field, the remaining keys are carried through to log sinks and space log forwarding as structured data; plain lines pass through verbatim.
{{< /tip >}}

---

### VictoriaLogs

The agent natively accepts VictoriaLogs jsonline inserts, so shippers configured for VictoriaLogs can point at the agent unchanged. Each body line is a self-contained JSON object:

```json
{"_msg": "Logging a test message", "_time": "2026-08-15T10:00:00Z"}
```

Send the message using `curl`:

```bash
curl -X POST "http://localhost:12201/insert/jsonline" \
  -H "Content-Type: application/stream+json" \
  -d '{"_msg": "Logging a test message", "service": "my-app"}'
```

The endpoint honours the standard VictoriaLogs field-mapping query parameters — `_msg_field`, `_time_field` and `_stream_fields` — with the same defaults, e.g.:

```bash
curl -X POST "http://localhost:12201/insert/jsonline?_msg_field=message&_stream_fields=service" \
  -H "Content-Type: application/stream+json" \
  -d '{"message": "Logging a test message", "service": "my-app"}'
```

#### Structured data

Any extra fields on the line ride along through the agent to the server — they reach a log sink's VictoriaLogs as flat fields and space log forwarding as top-level record keys — so there is no schema to declare, and multiple lines can be sent in one request:

```json
{"_time":"2026-08-17T10:00:00Z","_msg":"request completed","service":"api","level":"info","method":"POST","path":"/v1/orders","status":201,"duration_ms":42,"request_id":"req-7f3a"}
{"_time":"2026-08-17T10:00:01Z","_msg":"request completed","service":"api","level":"error","method":"GET","path":"/v1/users","status":500,"duration_ms":873,"request_id":"req-8b1c"}
```

```bash
curl -X POST "http://localhost:12201/insert/jsonline" \
  -H "Content-Type: application/stream+json" \
  --data-binary @requests.jsonl
```

To make a field a stream field, name it in `_stream_fields` when inserting — the same batch with `service` and `level` as streams:

```bash
curl -X POST "http://localhost:12201/insert/jsonline?_stream_fields=service,level" \
  -H "Content-Type: application/stream+json" \
  --data-binary @requests.jsonl
```

Fields are then queryable in LogsQL, e.g. slow requests and errors:

```sql
service:="api" AND duration_ms > 100          -- slow requests
status:>=500 | stats by (path) count() _time  -- error counts per path
```

With `service` declared as a stream field the first query can also use the cheaper stream filter — `{service="api"} AND duration_ms > 100` — which VictoriaLogs can resolve without scanning field indexes.

{{< tip >}}
When mirrored to a log sink, `service` and `level` are automatically declared as stream fields in the sink's VictoriaLogs, so stream-filter queries work out of the box. Other fields arrive as regular (indexed) fields.
{{< /tip >}}

{{< tip >}}
- The service name shown in the log window is taken from a `service` field if present, else from the first `_stream_fields` field, else defaults to `victorialogs`.
- A `level` field (`debug`, `info`, `error`, or a numeric syslog level) sets the log level; the default is `info`.
- Invalid JSON lines are rejected with a 400; successful inserts return 204, matching VictoriaLogs.
{{< /tip >}}

{{< tip >}}
To carry space logs into a central store, enable `forward_space_logs` on the server so received logs are forwarded on to the server's configured log output — see [Logging Configuration](/docs/configuration/logging/).
{{< /tip >}}

{{< tip >}}
A space can also **receive** logs: with a Pro licence and the *Use Log Sinks* permission, a space advertising `KNOT_LOG_SINK_PORT` gets a mirror of the owner's other space logs — see [Log Sinks](../log-sinks/).
{{< /tip >}}
