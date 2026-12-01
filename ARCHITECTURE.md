Architecture and Addressing Plan

This document describes the network topology, subnets, IP addresses, ports, devices and the
communication flows of the project. All values come from [`config.sh`](config.sh) and
[`network/topology_up.sh`](network/topology_up.sh).

---

1. Topology

Three Linux network namespaces on one machine act as three separate hosts. They are connected by
two virtual Ethernet (veth) cables. The router namespace forwards IPv4 between the two subnets and
is the only path between them.

```mermaid
flowchart LR
    subgraph S["dash-server namespace<br/>Server subnet 192.168.10.0/24"]
        N["Nginx origin<br/>192.168.10.10<br/>TCP 80 HTTP/1.1<br/>TCP 443 HTTP/2 + TLS 1.3"]
    end
    subgraph R["dash-router namespace (bottleneck)"]
        RS["rtr-srv<br/>192.168.10.1/24"]
        RC["rtr-cli<br/>10.0.0.1/24<br/>tc TBF rate limit"]
        RS --- RC
    end
    subgraph C["dash-client namespace<br/>Client subnet 10.0.0.0/24"]
        B["Chrome + dash.js player<br/>10.0.0.10"]
        K["Event collector<br/>10.0.0.10:8080"]
        B -- "page load + POST /api/events<br/>(loopback, not shaped)" --- K
    end
    N -- "veth: srv-eth0 to rtr-srv" --- RS
    RC -- "veth: rtr-cli to cli-eth0" --- B
```

The same picture as text:

```
 Server subnet 192.168.10.0/24                         Client subnet 10.0.0.0/24
+---------------------------+      +------------------------------+      +----------------------------+
|  namespace: dash-server   |      |   namespace: dash-router     |      |  namespace: dash-client    |
|                           |      |                              |      |                            |
|  Nginx origin             |      |  IPv4 forwarding             |      |  Chrome + dash.js player   |
|  192.168.10.10            |<---->|  192.168.10.1 (rtr-srv)      |      |  Event collector :8080     |
|  :80  HTTP/1.1            | veth |  10.0.0.1     (rtr-cli) <----+----->|  10.0.0.10                 |
|  :443 HTTP/2 (TLS 1.3)    |      |   ^ tc TBF bandwidth limit   | veth |                            |
+---------------------------+      |     (trace replay)           |      +----------------------------+
                                   +------------------------------+
```

---

2. Devices

| Device (role) | Implemented as | Software | Interfaces |
|---|---|---|---|
| Origin Server | namespace `dash-server` | Nginx 1.24+ (static files, CORS, MIME types), self-signed TLS certificate | `srv-eth0` |
| Router / bottleneck | namespace `dash-router` | Linux IPv4 forwarding, `tc` Token Bucket Filter, `network/replay_trace.sh` | `rtr-srv`, `rtr-cli` |
| Client Host | namespace `dash-client` | Google Chrome running the dash.js 4.7.4 player; Python event collector (`client/collector.py`) | `cli-eth0`, `lo` |
| Control host | the Linux machine itself (root namespace) | `experiments/run_experiments.py` starts and stops processes inside the namespaces with `ip netns exec`; it sends no traffic over the topology | – |

---

3. Subnets and IP addresses

| Subnet | Purpose | Host | Interface | IP address | Default gateway |
|---|---|---|---|---|---|
| 192.168.10.0/24 | Server subnet | Origin Server | `srv-eth0` | 192.168.10.10/24 | 192.168.10.1 |
| 192.168.10.0/24 | Server subnet | Router | `rtr-srv` | 192.168.10.1/24 | – |
| 10.0.0.0/24 | Client subnet | Router | `rtr-cli` | 10.0.0.1/24 | – |
| 10.0.0.0/24 | Client subnet | Client Host | `cli-eth0` | 10.0.0.10/24 | 10.0.0.1 |

Routing tables

```
dash-server:  default via 192.168.10.1 dev srv-eth0
              192.168.10.0/24 dev srv-eth0  src 192.168.10.10

dash-router:  10.0.0.0/24     dev rtr-cli   src 10.0.0.1        (net.ipv4.ip_forward = 1)
              192.168.10.0/24 dev rtr-srv   src 192.168.10.1

dash-client:  default via 10.0.0.1 dev cli-eth0
              10.0.0.0/24 dev cli-eth0      src 10.0.0.10
```

No NAT is used: the router forwards packets between the two directly connected subnets.

---

4. Ports and services

| Host | Address:port | Protocol | Service | Used by |
|---|---|---|---|---|
| Origin Server | 192.168.10.10:80 | TCP, HTTP/1.1 | Nginx: `/dash/manifest.mpd`, `/dash/init-<rep>.m4s`, `/dash/chunk-<rep>-<n>.m4s` | dash.js player (default) |
| Origin Server | 192.168.10.10:443 | TCP, TLS 1.3, HTTP/2 (ALPN `h2`) | Same files over HTTP/2 | dash.js player with `--proto h2` / Protocol menu |
| Client Host | 10.0.0.10:8080 | TCP, HTTP/1.0 responses | Collector: serves the player page (`/`, `player.js`, `lib/dash.all.min.js`), `GET /api/config`, `GET /api/health`, `POST /api/events` | Chrome (same host), experiment runner health check |
| Client Host | 10.0.0.10:ephemeral | TCP | Chrome's client sockets | – |

HTTP response headers set by Nginx on `/dash/`:

| Header | Value |
|---|---|
| `Content-Type` | `application/dash+xml` (.mpd), `video/iso.segment` (.m4s) |
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Allow-Methods` | `GET, HEAD, OPTIONS` |
| `Access-Control-Allow-Headers` | `Range, Origin, Accept, Content-Type` |
| `Access-Control-Expose-Headers` | `Content-Length, Content-Range, Date` |

CORS is needed because the player page is served by the collector (origin `http://10.0.0.10:8080`)
while the media comes from a different origin (`http://192.168.10.10`).

---

5. Bottleneck (link emulation)

| Setting | Value |
|---|---|
| Where | Egress of `rtr-cli` in `dash-router` (server-to-client, i.e. the download direction) |
| Queueing discipline | Token Bucket Filter: `tc qdisc replace` for the first step, then `tc qdisc change` |
| Rate | From the trace file, changed over time by `network/replay_trace.sh` |
| Burst | About 20 ms of traffic at the current rate (minimum 3200 bytes) |
| Queue limit | `latency 300ms` (the queue holds 300 ms of traffic at the current rate) |
| Offloads | TSO, GSO and GRO switched off on all four veth interfaces so `tc` shapes real MTU-sized packets |

| Condition | Trace file | Pattern |
|---|---|---|
| Stable | `network/traces/stable.trace` | 3000 kbit/s constant |
| Step-down | `network/traces/stepdown.trace` | 5000 kbit/s for 60 s, then 1000 kbit/s |
| Oscillating | `network/traces/oscillating.trace` | 4500 kbit/s and 900 kbit/s alternating every 10 s |

---

6. Content on the origin

| Representation id | Resolution | Video bitrate | Files |
|---|---|---|---|
| 0 | 426x240 | 300 kbps | `init-0.m4s`, `chunk-0-00001.m4s` ... |
| 1 | 640x360 | 750 kbps | `init-1.m4s`, `chunk-1-*.m4s` |
| 2 | 854x480 | 1500 kbps | `init-2.m4s`, `chunk-2-*.m4s` |
| 3 | 1280x720 | 2500 kbps | `init-3.m4s`, `chunk-3-*.m4s` |
| 4 | 1920x1080 | 4000 kbps | `init-4.m4s`, `chunk-4-*.m4s` |
| 5 (audio) | AAC stereo 48 kHz | 96 kbps | `init-5.m4s`, `chunk-5-*.m4s` |

H.264 video, 24 fps, 4-second segments with a keyframe every 4 s, static MPD (`isoff-live` profile,
`SegmentTemplate` with `$RepresentationID$` and `$Number%05d$`).

---

7. Communication flows

```mermaid
sequenceDiagram
    autonumber
    participant B as Chrome / dash.js<br/>10.0.0.10
    participant K as Collector<br/>10.0.0.10:8080
    participant R as Router<br/>10.0.0.1 / 192.168.10.1
    participant N as Nginx origin<br/>192.168.10.10:80/443
    B->>K: GET / , player.js, dash.all.min.js, GET /api/config
    K-->>B: player page + origin address from config.sh
    B->>R: TCP SYN to 192.168.10.10:80 (or TLS 1.3 to :443, ALPN h2)
    R->>N: forwarded
    B->>N: GET /dash/manifest.mpd (through the router)
    N-->>B: 200 OK application/dash+xml + CORS headers (shaped by tc on rtr-cli)
    B->>N: GET init-<rep>.m4s for video and audio
    loop every 4-second segment
        B->>B: ABR rule picks a representation (throughput, BOLA or dynamic)
        B->>N: GET /dash/chunk-<rep>-<n>.m4s
        N-->>B: 200 OK video/iso.segment (download time measured by dash.js)
    end
    loop every second
        B->>K: POST /api/events (JSON batch of playback events)
        K-->>B: 200 OK {"stored": n}
    end
```

| # | Flow | Path | Protocol | Captured in |
|---|---|---|---|---|
| 1 | Player page load (HTML, CSS, dash.js) and `/api/config` | Chrome to collector, inside `dash-client` (loopback) | HTTP over TCP 8080 | `captures/04_client_player_and_collector.pcapng` |
| 2 | Manifest request | 10.0.0.10 to 192.168.10.10:80 via router | HTTP/1.1 over TCP | `captures/01_http1_dash_session.pcapng` |
| 3 | Init and media segment requests (one GET per segment, keep-alive connections) | 10.0.0.10 to 192.168.10.10:80 via router | HTTP/1.1 over TCP | `captures/01_http1_dash_session.pcapng`, `captures/03_router_bottleneck_stepdown.pcapng` |
| 4 | Same as 2 and 3 over HTTP/2: one TLS 1.3 connection, one stream per request | 10.0.0.10 to 192.168.10.10:443 via router | HTTP/2 over TLS 1.3 over TCP | `captures/02_http2_tls_session.pcapng` (TLS keys embedded) |
| 5 | Playback events (startup, stalls, switches, samples) | Chrome to collector (loopback), written to `results/raw/<run>.jsonl` | HTTP POST JSON over TCP 8080 | `captures/04_client_player_and_collector.pcapng` |
| 6 | Bandwidth changes | `replay_trace.sh` runs `tc` inside `dash-router` | netlink (local, not network traffic) | logged to `results/raw/<run>.tc.log` |
| 7 | Experiment control | runner on the control host starts Chrome, the trace and the collector with `ip netns exec` | local processes | `results/collector.log`, `results/raw/<run>.browser.log` |

Only flows 2–4 cross the router, so only the video traffic is affected by the bandwidth limit.
