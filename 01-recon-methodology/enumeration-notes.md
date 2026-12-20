## Service & Port Enumeration Notes

A structured checklist for mapping exposed services in authorized lab environments, verifying banners, and avoiding noisy or inaccurate assumptions.

---

## 1. Common Service Ports to Verify

| Port / Protocol | Service | What to Check First |
| :--- | :--- | :--- |
| `22/tcp` | SSH | Auth methods (key vs. password), version exposure, root login policy |
| `53/udp,tcp` | DNS | Recursion status, zone transfer restrictions, stale records |
| `80/tcp`, `443/tcp` | HTTP / HTTPS | Redirect behavior, TLS version/certs, default pages, admin panels |
| `445/tcp` | SMB | Signing requirements, anonymous/guest share access |
| `3306/tcp`, `5432/tcp` | MySQL / PostgreSQL | Confirm databases aren't exposed publicly without ACLs/VPN |

---

## 2. Banner & Version Sanity Checks

- **Verify before assuming:** Service banners can be spoofed, backported (e.g., Ubuntu/Debian security patches), or hidden behind a reverse proxy/WAF.
- **Record exact context:** Note IP, port, protocol, timestamp, and whether the response came from a direct host or a load balancer.

---

## 3. Common False Positives

- **Filtered vs. Open:** Firewalls or rate limiters can make closed ports look filtered or drop probes mid-scan.
- **Honeypots / Catch-all Responders:** All ports appearing open with identical responses is a red flag worth validating manually.
- **CDN/Shared Hosting IPs:** Scanning an edge IP can reflect the provider's infrastructure rather than the target app.

---

## 4. Cleanup & Documentation

- Save notes by host/subnet so findings feed cleanly into traffic analysis or vulnerability triage.
- Double-check that all probes stayed strictly inside the approved scope.
