## Scope & Passive Reconnaissance

Before touching any target—even in a lab—confirm authorization and separate passive observation from active probing.

---

## 1. Pre-Engagement Checklist
- **Authorization:** Written scope, target list (domains/IPs/CIDRs), and approved testing window.
- **Exclusions:** Out-of-scope third-party SaaS, production billing endpoints, or rate-sensitive systems.
- **Noise Budget:** Whether passive-only OSINT is required before any active checks.

---

## 2. Passive Sources (No Direct Target Packets)
- **DNS Records:** `A`, `AAAA`, `MX`, `TXT` (SPF/DMARC), and `NS` records for mail/hosting posture.
- **Certificate Transparency:** Subdomain hints from issued TLS certificates.
- **Public Exposure:** Code/config leaks, job postings revealing stack details, and archived docs.

---

## 3. Triage Notes
- Treat third-party/CDN IPs carefully—ownership changes fast.
- Log every finding with a timestamp and source so reports stay reproducible.
