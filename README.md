# fleet

**Remote diagnostics for ISP-deployed OpenWrt routers.**

fleet lets a support technician answer the first question of every "my internet is slow" call in seconds: *is it the line, the upstream network, or the customer's Wi-Fi?* A lightweight agent on the router reports health once a minute, a server-side pipeline stores it, and a diagnostics service turns raw counters into a plain-English health card.

> **Source available on request.** This repository is a showcase: it documents what fleet does, how it is built and why it is built that way. The implementation (router agent, ingest service, diagnostics engine and dashboard) lives in a private repository.

---

## The problem

Small and regional ISPs and MSPs field a steady stream of support calls that end one of three ways: a truck roll, a vendor escalation, or "try rebooting the router." The technician on the phone usually can't see inside the customer's home network, so they guess.

Most of those calls come down to one of a handful of causes:

| What the customer says | What is often actually wrong |
|---|---|
| "The internet is down" | The WAN link, the provider's local equipment, or a single upstream route |
| "It's slow" | High latency upstream, or one device on a weak 2.4 GHz connection |
| "It keeps dropping" | Router reboots, PPPoE drops, upstream loss, or one misbehaving device |

fleet gives the technician the evidence instead of the guess.

## What it does today

- **"Is it us or them?" connectivity verdict.** Probes are checked closest-first (router WAN, provider gateway, then multiple public internet targets) so the nearest broken link gets the blame. Verdicts include WAN down, provider local issue, upstream outage, single-route issue, high latency, and healthy.
- **Wi-Fi health card per device.** Signal quality and link speed for every connected client, sorted worst-first, with plain-English explanations ("very weak signal, device is at the edge of Wi-Fi range").
- **Device identification.** Best-guess device names from DHCP hostname, then manufacturer lookup against the IEEE OUI registry, then detection of randomized (private) MAC addresses, so a tech sees "Unknown Espressif device" or "Private-address device (likely phone)" instead of a bare MAC.
- **Offline buffering with gap-free replay.** If the router can't reach the server, snapshots queue in RAM (24 hours max, oldest dropped first) and replay oldest-first on reconnect. The server de-duplicates replays. Verified with a forced broker outage: zero gaps in the stored timeline.
- **Live dashboard.** Router list with online/offline status, a verdict banner, and a device table, refreshing every 30 seconds.

## Architecture

```mermaid
flowchart LR
    subgraph home["Customer premises"]
        R["OpenWrt router<br/><b>fleet-agent</b><br/>(shell, cron 1/min)"]
        Q[("RAM queue<br/>24h offline buffer")]
        R --- Q
    end

    subgraph server["fleet server (Docker Compose)"]
        B["MQTT broker<br/>(Mosquitto, ACLs)"]
        I["ingest<br/>(Python)<br/>validate, de-dup"]
        D[("TimescaleDB<br/>raw snapshots<br/>90-day retention")]
        BR["brain<br/>(FastAPI)<br/>verdict engine"]
    end

    UI["Dashboard<br/>(React + Vite)"]
    T(("Support<br/>technician"))

    R -- "telemetry, QoS 1<br/>outbound only" --> B
    B -- "durable session" --> I
    I -- "insert-only role" --> D
    D -- "read-only role" --> BR
    BR -- "JSON health card" --> UI
    UI --> T
```

Full write-up: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Design decisions

These rules shaped every component. They are the part of the project I would most want to talk through in an interview.

1. **The router collects, the server thinks.** The agent ships raw counters only. Every verdict and threshold lives server-side, so diagnostic logic can be improved for the whole fleet without touching a single router.
2. **Any OpenWrt router, no extra runtime.** The agent uses only tools that ship with stock OpenWrt (POSIX shell, `ubus`, `iwinfo`, `iw`, the libubox JSON helpers and the MQTT client). No Python, no containers, nothing to compile per device.
3. **Read-only first.** Phase 1 cannot change anything on a customer router. Remote actions are deliberately deferred until authentication, role-based access and an audit log exist.
4. **No flash wear.** Temporary data and the offline buffer live in RAM (`/tmp`) only. Consumer router flash has limited write cycles.
5. **Least privilege everywhere.** Each component gets exactly the access it needs, enforced by the broker and the database, not by convention (see below).
6. **Raw data is replayable.** Snapshots are stored exactly as received. If a diagnostic rule changes, history can be re-evaluated instead of lost.

## Security model

| Layer | Control |
|---|---|
| MQTT broker | No anonymous access. Per-user ACLs: routers may only **write** telemetry topics, the ingest service may only **read** them. |
| Ingest | Rejects malformed topics, oversized payloads and invalid JSON. **Anti-spoofing:** the router ID inside the payload must match the topic it was published on. Clock-sanity window on timestamps. |
| Database | Separate roles per service. Ingest can insert and update, never delete or drop. The diagnostics API role is read-only (verified: `DELETE` is denied). |
| Network | Database and API bound to localhost. Routers connect outbound only, no listening ports on customer equipment. |
| Secrets | Environment files only, never committed. Container images pinned by version or digest. |
| Resources | CPU and memory caps on every container, log rotation, so one service can't starve a shared host. |
| Retention | 90-day retention policy on telemetry. |

## Tech stack

| Area | Tools |
|---|---|
| Edge agent | POSIX `ash` shell on OpenWrt, `ubus`, `iwinfo`, `iw`, `jshn`, `mosquitto_pub`, cron |
| Transport | MQTT (Eclipse Mosquitto), QoS 1, persistent sessions |
| Ingest | Python, paho-mqtt, psycopg 3 |
| Storage | PostgreSQL 16 + TimescaleDB (hypertables, retention policies) |
| API | Python, FastAPI |
| Dashboard | React 19, Vite |
| Ops | Docker Compose, pinned images, per-container resource limits |
| Hardware tested | Cudy WR3000H running OpenWrt 25.12 |

## What this project demonstrates

- **Systems administration:** Linux and embedded Linux (OpenWrt), Docker Compose service design, resource limits, log rotation, image pinning, database role design.
- **Networking:** WAN and PPPoE status, gateway and upstream latency probing, Wi-Fi radio and per-client metrics (signal, bitrate, channel utilization), MAC/OUI identification.
- **Monitoring and observability:** a full telemetry pipeline from edge collector to time-series storage to an operator-facing view, built around the question a support tech actually needs answered.
- **Reliability engineering:** offline buffering, idempotent ingest, durable message sessions, stale-lock recovery on the edge, tested against a real outage.
- **Security by default:** least privilege at every hop, input validation, anti-spoofing, no inbound exposure, secrets kept out of source control.
- **Automation:** replaces manual "can you read me the lights on your modem" troubleshooting with an automated, consistent first-pass diagnosis.

## Sample output

A health card for a synthetic router, trimmed: [docs/sample-health-card.json](docs/sample-health-card.json)

## Screenshots

_Coming soon._ Dashboard screenshots will go in [docs/screenshots/](docs/screenshots/).

<!--
![Router list and health card](docs/screenshots/dashboard.png)
![Device table, worst-first](docs/screenshots/devices.png)
-->

## Deployment shape

[deploy/](deploy/) contains a skeleton of the server stack with placeholder values: the Compose layout, the environment variables each service expects, and the broker ACL. It shows structure only and does not run on its own.

## Roadmap

High-level plan: [docs/ROADMAP.md](docs/ROADMAP.md)

## Status

Phase 1 (read-only diagnostics) is running end to end on real hardware: agent v0.3, diagnostics API v0.2, dashboard v0.2.

## License

Proprietary. This repository contains documentation only. See [LICENSE](LICENSE).
