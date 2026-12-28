# HeaderGuard

**Live API & Email Security Posture Auditor** built for the **Zoho Developer Community Hackathon 2026** using **Zoho Catalyst** and **Zia Agents**.

HeaderGuard combines deterministic security checks (HTTP response headers, TLS posture, CORS behavior, and SPF/DKIM/DMARC DNS records) with an agentic **Security Architect** workflow that turns raw findings into stack-specific, copy-paste remediation kits.

---

## Why HeaderGuard

Small engineering teams and startups frequently ship web apps, APIs, and custom mail domains with silent gaps:
- Missing or weak **CSP**, **HSTS**, **X-Content-Type-Options**, **Referrer-Policy**, or **Permissions-Policy** headers
- Overly permissive **CORS** configurations (`Access-Control-Allow-Origin: *` paired with credentials or sensitive APIs)
- Legacy **TLS** negotiation or weak cipher exposure
- Missing, malformed, or non-enforcing **SPF**, **DKIM**, and **DMARC** DNS records that leave domains exposed to spoofing and deliverability penalties

Instead of dumping RFC specs or noisy checklists, HeaderGuard computes an objective **Security Posture Grade (A–F)**, persists audit snapshots, and lets a **Zia Agent** prioritize fixes by exploitability and generate ready-to-apply patches.

---

## Planned Architecture

```text
[React / Vite Dashboard]
          │
          ▼
[Zoho Catalyst Serverless Functions / APIs]
  ├── HTTP Header, CORS & TLS Inspector
  ├── DNS Record Auditor (SPF / DKIM / DMARC / Selector probes)
  └── Deterministic Grading Engine (A–F + weighted risk breakdown)
          │
          ├──────────────────────────┐
          ▼                          ▼
[Catalyst Data Store]        [Zia Agents (Agent Studio)]
 (Scans, diffs, history)      ├── Exploitability prioritization
                              └── Stack patch kits:
                                  • Nginx    • Vercel
                                  • Express  • Cloudflare DNS
