# Roadmap

## Phase 1: Read-only diagnostics (in progress)

- [x] Edge agent: device, WAN, latency probes, per-radio and per-client Wi-Fi stats
- [x] Live pipeline: agent to MQTT broker to ingest (validation, anti-spoofing, clock sanity) to TimescaleDB
- [x] Diagnostics API with read-only database role
- [x] "Is it us or them?" connectivity verdict
- [x] Per-device Wi-Fi health card, worst-first
- [x] Device identification: hostname, OUI vendor lookup, private-MAC detection
- [x] Offline buffer with gap-free replay and de-duplicated ingest
- [x] Dashboard: router list, verdict banner, device table, auto-refresh
- [ ] Channel congestion verdict from radio utilization
- [ ] Intermittent-drop timeline: router reboot vs PPPoE drop vs upstream vs saturation vs single device
- [ ] Immediate events (reboot, WAN drop, new device) alongside per-minute metrics
- [ ] Dashboard: search, history graphs, login
- [ ] Technician-assigned device labels; DHCP fingerprinting

## Phase 2: Remote actions

Gated on authentication, role-based permissions and an audit log.

- [ ] Change Wi-Fi SSID and password (audited)
- [ ] Remote reboot

## Security and compliance

- [x] Broker ACLs, per-service database roles, localhost-only API, secrets out of source control
- [x] 90-day retention policy
- [x] Pinned images, per-container CPU and memory caps, log rotation
- [ ] API authentication; staff MFA and role-based access; append-only audit log
- [ ] TLS for MQTT; per-device credentials or certificates
- [ ] Encryption at rest
- [ ] Silent-router detection (stopped reporting flagged for review)
- [ ] Locked-down custom firmware image so configuration survives a factory reset
- [ ] GPL compliance for OpenWrt; agent stays a separate program

## Phase 3: Standards and scale

- [ ] TR-369 / USP transport and TR-181 data model naming
- [ ] Device enrollment and per-device identity
- [ ] TimescaleDB compression policy
- [ ] Additional hardware targets
