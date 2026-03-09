# Hi, I'm Sharad Bade

I'm a security engineer building tools for offensive security, vulnerability assessment, and penetration testing.

---

## HexaVault — AI-Powered VAPT Security Audit Platform

> **Access is restricted. [Request access below.](#request-access)**

HexaVault is a full-stack security audit platform that orchestrates 20+ scanning tools through a unified dashboard, powered by AI-driven analysis and automated exploit validation.

### What it does

| Capability | Details |
|---|---|
| **Multi-tool Scanning** | Nmap, Nuclei, Nikto, OpenVAS, SQLMap, Dirsearch, Subfinder, WhatWeb, JSScan and more |
| **AI Co-Pilot** | Chat-based scan control, deep finding analysis, attack chain detection |
| **Exploit Validation** | Automated PoC engine (SQLi, XSS, SSRF, IDOR, CORS, Open Redirect) |
| **Enterprise Reports** | PDF pentest reports with OWASP/PCI DSS/NIST/ISO 27001 compliance mapping |
| **Real-time Dashboard** | Live scan progress, WebSocket logs, finding management |
| **Attack Path Engine** | Detects multi-stage attack chains across findings |
| **Pentest Memory** | Retains historical scan knowledge per target across sessions |
| **Scan Profiles** | Quick / Standard / Full / Custom presets |

### Architecture

```
          +------------------------------+
          |        Nginx Gateway         |
          |          (port 8080)         |
          +--------------+---------------+
                         |
           +-------------+-------------+
           |                           |
    +------+------+           +--------+--------+
    |  FastAPI    |           |  Web Dashboard  |
    |  REST API   |           |   (Flask/WS)    |
    +------+------+           +-----------------+
           |
  +--------+--------+
  |        |        |
+--+  +----+  +-----+
| PG  |Redis  |MinIO|
+--+  +--+----+-----+
       |
  +----+------+
  |   Worker  |
  +----+------+
       |
  Nmap . Nuclei . Nikto . OpenVAS . SQLMap . ...
```

### Key Features

- **AI Chat Interface** — describe what to scan, AI routes to the right tool and analyzes results
- **Evidence Verifier** — automatically re-tests findings to confirm true positives
- **Correlation Engine** — groups findings across scanners, boosts confidence on agreement
- **Baseline Store** — soft-404 detection to eliminate false positives
- **Confidence Scoring** — 12-signal formula per finding
- **Webhook & Schedule Support** — trigger scans on events, schedule recurring audits
- **HTTP Traffic Logger** — full request/response capture per scan session

### Tech Stack

`Python` `Flask` `FastAPI` `Docker` `PostgreSQL` `Redis` `Nginx` `Ollama` `WeasyPrint` `Chart.js`

---

## Request Access

This project is **private**. To request install access:

1. Open a [GitHub Issue](https://github.com/SharadSAT/SharadSAT/issues/new?title=Access+Request:+HexaVault&body=**Name:**%0A**Organization:**%0A**Use+case:**%0A**Contact+email:**) with:
   - Your name & organization
   - Intended use case
   - Contact email
2. I will review and grant access manually.

> Unauthorized redistribution or installation without approval is not permitted.

---

## Other Work

- Security tooling & automation
- Penetration testing & red team tooling
- AI-assisted vulnerability research

---

*Built by Sharad Bade*
