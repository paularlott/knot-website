---
description: Troubleshooting DNS server issues.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/troubleshooting/dns/
sources:
    - resource: https://getknot.dev/docs/troubleshooting/dns/
status: stable
tags:
    - troubleshooting
    - networking
title: DNS
type: Guide
---
# DNS

Troubleshooting DNS server issues.

---

## DNS Not Resolving

**Symptom**: Cannot resolve knot domains.

**Test DNS resolution**:

```shell
dig @192.168.1.100 -p 3053 knot.internal
nslookup knot.internal 192.168.1.100
```

**Verify client configuration**:

```shell
# Linux
resolvectl status

# macOS
scutil --dns

# Windows
Get-DnsClientNrptPolicy
```

**Solutions**:
- Verify DNS server is running
- Check DNS server listen address and port
- Ensure client is configured to use knot DNS
- Check firewall rules allow DNS traffic
- Verify DNS records are configured correctly

---

## Slow DNS Resolution

**Symptom**: DNS queries take long time to resolve.

**Solutions**:
- Check upstream nameserver performance
- Reduce number of upstream nameservers
- Use local caching DNS resolver
- Check network latency to upstream servers
- Monitor DNS server resource usage

---

## A Space With a Long Name Doesn't Resolve

**Symptom**: Other spaces' web ports open, but one whose name is long gives "DNS not found" or "server not found".

DNS refuses any name with more than 63 characters before the first dot, and `<user>--<space>--<port>` can pass that when the space name is long. knot shortens it: the space name is cut and ends with a hyphen and an 8-character hash. The same applies to the default web port's host, `<user>--<space>`, and to the per-user hosts, `<space>` and `<space>--<port>` before `.<user>.`. Open the port from the web interface, or take its URL from the API, an event, `knot.server.host_label`, `default_host_label` or `user_host_label`, rather than typing the full name. A shortened address made by hand must match the name's hash exactly.

---

## Per-User Hosts Don't Open

**Symptom**: `<user>--<space>.knot.example.com` opens, but `<space>.<user>.knot.example.com` doesn't.

- Check the server's `user_subdomains` setting gives the user per-user hosts: `on`, or the name of a group the user is in. Otherwise the server answers 404
- Check the server's log for a warning at start that `user_subdomains` names a group that does not exist. Any value other than `on`, `off`, `true` and `false` is read as a group name, so a mistyped one gives nobody per-user hosts
- Check whether the server sets [`user_domain`](../configuration.md#a-separate-domain-for-per-user-hosts). Per-user hosts are then only under that domain, `<space>.<user>.<user_domain>`: the same host under the wildcard domain answers 404, and DNS and certificates must cover `*.<user>.<user_domain>`. A reverse proxy must pass `Host` on unchanged
- With `user_domain` set, a user whose `<user>.<user_domain>` is, or has under it, the server's own host, the tunnel server's host, the tunnel domain or the wildcard domain gets no per-user hosts
- Check DNS answers a name two labels deep: `dig web.alice.knot.example.com`. A wildcard record `*.knot.example.com` does, and so does knot's DNS server
- A browser certificate error means the certificate covers `*.knot.example.com` but not `*.alice.knot.example.com`: wildcard certificates cover one label only

---

## Wildcard Domains Not Working

**Symptom**: Specific domains resolve but wildcard doesn't.

**Test wildcard**:
```shell
dig @192.168.1.100 -p 3053 test.knot.internal
```

**Solutions**:
- Verify wildcard record in configuration: `A|*.knot.internal|IP`
- Check client DNS resolver supports wildcards
- Test with different DNS tools
- Verify no conflicting DNS records
