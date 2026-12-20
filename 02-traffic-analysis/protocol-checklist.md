## Protocol Traffic Analysis Checklist

A quick-reference checklist for inspecting packet captures and flow logs across common protocols during defensive triage.

---

## 1. Protocol Review Matrix

| Protocol | Primary Indicators to Inspect | Common Red Flags |
| :--- | :--- | :--- |
| **DNS** | Query types, response codes (`NXDOMAIN`), TTLs, destination resolvers | High-entropy subdomains (possible tunneling), unexpected external resolvers |
| **HTTP / HTTPS** | Host headers, status codes, User-Agent strings, TLS SNI/cert issuers | Beacon-like intervals, raw IP hosts, mismatched SNI vs. certificate |
| **SSH** | Source/dest IPs, connection duration, auth failure bursts | Brute-force sweeps, logins outside maintenance windows |
| **SMB** | Share access events, authentication failures, lateral hops | Admin share (`C$`, `ADMIN$`) access from workstations, signing disabled |
| **ICMP** | Type/code counts, payload sizes, unidirectional bursts | Oversized payloads, sustained echo replies carrying data |

---

## 2. Capture Hygiene

- **Time sync first:** Confirm NTP/UTC alignment across endpoints, firewalls, and sensors before correlating events.
- **Filter before concluding:** Narrow by IP, port, or BPF/display filters, and verify whether a flow actually completed a handshake.
- **Separate noise from impact:** Distinguish routine scanners/telemetry from internal-to-internal lateral movement.

---

## 3. Escalation Triggers

- Internal host initiating outbound connections to newly seen ASNs or rare ports.
- Repeated failed auth followed by a single success from the same source.
- Unexplained spikes in DNS queries or large outbound transfers.
