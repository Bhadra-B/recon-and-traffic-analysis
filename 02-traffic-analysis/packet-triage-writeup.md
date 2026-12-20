## Packet Triage Writeup: Suspicious DNS & Outbound Beacon

A simulated packet-capture analysis documenting how an unusual DNS query spike and periodic outbound HTTP requests from an internal workstation were investigated and contained.

---

## 1. Incident Summary

- **Severity:** Medium
- **Source Host:** `192.168.10.24` (internal workstation)
- **Trigger:** Elevated `NXDOMAIN` responses and repeating outbound connections to an unfamiliar external IP every ~60 seconds.

---

## 2. Capture Observations

- **DNS Activity:**
  - Host `192.168.10.24` bypassed the internal resolver and queried an external DNS server directly on `53/udp`.
  - Multiple randomized, high-entropy subdomains generated repeated `NXDOMAIN` replies.
- **HTTP / TLS Activity:**
  - Repeating `TCP/80` GET requests to a bare IP address (no domain/SNI) with a minimal, non-browser `User-Agent`.
  - Consistent 60-second interval indicated automated beaconing rather than user browsing.

---

## 3. Triage & Correlation Steps

1. Filtered capture by source IP (`ip.addr == 192.168.10.24`) and inspected DNS/HTTP streams.
2. Verified NTP/UTC timestamps against firewall egress logs to confirm the exact start of the beacon.
3. Checked whether any other internal hosts communicated with the same destination IP (no lateral spread observed).
4. Escalated the host for endpoint inspection (`ps aux`, `ss -tulnp`, and scheduled task/cron review).

---

## 4. Containment & Remediation

- Blocked outbound traffic to the destination IP and restricted direct external DNS (`53/udp,tcp`) at the firewall so all hosts must use the internal resolver.
- Isolated `192.168.10.24` from internal server VLANs until the offending process was removed.
- Added alert rules for direct-to-IP HTTP requests and sustained `NXDOMAIN` bursts.

---

## 5. Key Takeaway

Pairing protocol-level anomalies (like direct external DNS and regular beacon intervals) with firewall egress logs turns noisy captures into fast, actionable containment.
