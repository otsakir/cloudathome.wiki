# How `use_backend` works in haproxy.cfg

## Basic syntax

```
use_backend <backend_name> if <condition>
use_backend <backend_name> unless <condition>
```

Inside a `frontend`, HAProxy evaluates `use_backend` rules **top to bottom** and picks
the first one whose condition is true. If none match, it falls through to
`default_backend`. A frontend can have any number of `use_backend` lines; this config
uses just one each, but with a dynamic name instead of a static one.

## The dynamic form: `%[...]`

Instead of `use_backend name if condition`, you can compute the backend name itself
from a request property:

```
use_backend %[<fetch>,<converter1>,<converter2>,...]
```

`%[...]` is a **sample expression** — it fetches some piece of data from the request,
pipes it through converters, and the final string becomes the backend name to route
to. This is the trick that lets one line replace what would otherwise be hundreds of
`if` rules — one per home/port.

### Example 1 — HTTPS by SNI (docker/haproxy/haproxy.cfg:27)

```
use_backend %[req_ssl_sni,lower,map(/usr/local/etc/haproxy/maps/sni_backends.map)]
```

Read left to right as a pipeline:
- `req_ssl_sni` — **fetch**: pulls the SNI hostname out of the TLS ClientHello (this
  only works because `tcp-request content accept if { req_ssl_hello_type 1 }` on the
  line above forced HAProxy to buffer/parse the handshake first).
- `lower` — **converter**: lowercases it, so `MyHome.Example.com` and
  `myhome.example.com` match the same map key.
- `map(/path/to/file)` — **converter**: looks the resulting string up as a *key* in
  that map file, returns the matching *value*. If no key matches, the whole `%[...]`
  fetch returns empty/unset.

The map file itself (`sni_backends.map`) is just plain text, one entry per line:

```
myhome.example.com    tunnel_2003
otherhome.example.com tunnel_2105
```

So `use_backend %[req_ssl_sni,lower,map(...)]` for a request with SNI
`myhome.example.com` effectively becomes `use_backend tunnel_2003`. This is exactly
what `HAProxyService` edits at runtime via the `9999` Runtime API socket — it's not
editing haproxy.cfg, it's adding/removing lines in that map file live.

If the SNI has no entry in the map, the fetch resolves to empty, no `use_backend`
matches, and control falls to `default_backend default_backend`
(docker/haproxy/haproxy.cfg:28).

### Example 2 — raw TCP by port (docker/haproxy/haproxy.cfg:36)

```
use_backend %[dst_port,map_int(/usr/local/etc/haproxy/maps/tcp_backends.map)]
```

- `dst_port` — fetch: the TCP destination port the client connected to (one of
  10000-10099).
- `map_int(...)` — same idea as `map()`, but expects **integer** keys in the map file
  (`map_int` vs the string-keyed `map`). File looks like:

```
10005    tunnel_2201
10012    tunnel_2450
```

### Example 3 — HTTP by Host header (docker/haproxy/haproxy.cfg:44)

```
use_backend %[req.hdr(host),lower,map(/usr/local/etc/haproxy/maps/host_http_backends.map)]
```

- `req.hdr(host)` — fetch: the `Host` request header (only available because this
  frontend is `mode http`, so HAProxy actually parses HTTP instead of treating it as
  opaque TCP).
- `lower` then `map(...)` — same as example 1.

## Why the three converters differ

| Frontend | Fetch | Converter | Because... |
|---|---|---|---|
| `https_frontend` | `req_ssl_sni` (TCP mode) | `map` (string) | reads TLS ClientHello without terminating TLS |
| `tcp_public` | `dst_port` | `map_int` (integer) | routing by numeric port, no HTTP/TLS involved |
| `http_frontend` | `req.hdr(host)` (HTTP mode) | `map` (string) | plain HTTP, header is just text |

So the one-line `use_backend %[...]` pattern is doing the job of a giant lookup table,
and the actual routing table lives in the `.map` files (mutated at runtime), not in
`haproxy.cfg` (which only defines the pre-created backend *pool* —
`tunnel_2000`...`tunnel_2909` — that those map values are allowed to point to).


# Where plain TCP forward backends are defined

The plain TCP backends are the `backend tunnel_<port>` blocks at
docker/haproxy/haproxy.cfg:51-259 — one per SSH tunnel port, e.g.:

```
backend tunnel_2000
  server tunnel tunnelagent:2000
```

These are the ones both `sni_backends.map` (HTTPS passthrough) *and*
`tcp_backends.map` (raw TCP public forwards) point their map values at. There's no
separate backend set just for raw TCP — TCP mappings reuse the same `tunnel_<port>`
pool as HTTPS SNI routing.

That works because none of these backends declare `mode` themselves, so they inherit
`mode tcp` from `defaults` (docker/haproxy/haproxy.cfg:15) — plain TCP passthrough to
`tunnelagent:<port>`. Contrast with the *other* pool, `http_tunnel_<port>`
(docker/haproxy/haproxy.cfg:262-570), which explicitly sets `mode http` and is only
used by `host_http_backends.map` for the plain-HTTP frontend.

So the split is:

| Map file | Frontend | Backend pool used |
|---|---|---|
| `sni_backends.map` | `https_frontend` (TLS SNI) | `tunnel_<port>` (tcp) |
| `tcp_backends.map` | `tcp_public` (raw TCP passthrough) | `tunnel_<port>` (tcp) — **same pool** |
| `host_http_backends.map` | `http_frontend` (Host header) | `http_tunnel_<port>` (http) |

The reason HTTPS and raw-TCP share the tcp-mode pool while plain HTTP gets its own
http-mode pool: both HTTPS-SNI and raw-TCP forwarding are opaque-bytes passthrough
(HAProxy never parses payload), whereas the `:80` frontend is genuinely doing HTTP
request parsing (`req.hdr(host)`), which requires `mode http` end-to-end for that
connection.

One nuance: since a home's SSH tunnel port range (e.g. 2000-2009) is shared across
*both* the HTTPS-SNI and raw-TCP-forward use cases, a single tunnel port backing an
HTTPS mapping can't simultaneously back a TCP mapping — the port allocator must be
treating that whole range as one pool regardless of which map it writes into. (See
`haproxy-port-allocator-services.md` for how `HAProxyService` confirms this.)
