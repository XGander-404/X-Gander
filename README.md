# XGander Security Research

**Zero-Root Android Hardening · OPSEC & Network Architect (L3–L7) · Independent Security Researcher**

Specializing in high-assurance privacy architectures on **stock, non-rooted Android devices without custom ROMs**. Focused on metadata-resistant routing, mixnet protocols, defensive monitoring, and offensive vulnerability research.

---

## Architecture & Research Overview

```text
[Stock Android (No Root / No Custom ROM)]
       │
       ├──► OPSEC & Network Engineering (L3–L7) ──► DoMix, InviZible Pro, sing-box, TUN/FakeDNS
       ├──► Mixnet R&D & Open-Source          ──► Nym Mixnet (Pollux Contributor, Castor Beta)
       ├──► WhiteHat Penetration Testing      ──► Web / Telegram Bots / API Rate-Limit Bypass
       └──► Independent OSINT & SOC Analysis  ──► Attack-Surface Mapping & Traffic Telemetry
```

---

## Core Domains & Key Achievements

### 1. OPSEC Architect, SOC Analyst & Network Engineer (L3–L7)
*Engineered an impenetrable mobile network fortress without root privileges:*

* **Created [DoMix](https://github.com) — OS-Level DNS over Mixnet:** Designed a zero-root Android architecture that eliminates ISP metadata correlation and DNS leaks by chaining **InviZible Pro** (local VPN interception), **dnscrypt-proxy**, and **Pollux** inside **Termux**.
  * **Multi-Layered Pipeline:** `App DNS` → `InviZible Pro` → `dnscrypt-proxy (TCP)` → `Pollux (5-hop Nym Mixnet with Sphinx packets & Poisson delays)` → `DoTor (optional Tor bootstrap hardening)` → `Multi-Hop Anonymized DNSCrypt & ODoH`.
  * **Jurisdiction & No-Log Hardening:** Traffic exits strictly through audited, no-log relays and resolvers located in privacy-friendly, non-14-Eyes jurisdictions (**Switzerland**, **Finland**, **Iceland**) with ephemeral keys and enforced DNSSEC.
* **Hardening Blueprints & Guides:** Authoring reproducible OPSEC guides and deep-dive configuration standards for zero-root mobile environments (including advanced `InviZible Pro`, `sing-box`, and local TUN routing setups).

---

### 2. WhiteHat Pentest (Web / Telegram Bots / Systems)
* **Vulnerability Discovery in [@CryptoBot](https://t.me):** Identified and responsibly disclosed an **L7 DDoS & Rate Limit Bypass** vulnerability affecting service availability. The security report was triaged and accepted by the development team for remediation.

---

### 3. Open-Source Contributor
* **Contributor to [Pollux](https://github.com):** Contributed mobile routing workflows and Android integration documentation to `Ch1ffr3punk`'s lightweight Nym Mixnet SOCKS5 client, connecting it with the **[DoMix](https://github.com)** architecture.

---

### 4. Closed Beta Tester
* **Beta Tester for [Castor](https://github.com):** Selected for private pre-release security and functional testing of **Castor** — an anonymous email and Usenet client built over the Nym Mixnet and the Hermes gateway using blind RSA signature tokens to prevent metadata leakage.

---

### 5. Independent OSINT Analyst
* **Infrastructure Mapping & Threat Intelligence:** Conducting digital footprint assessments, attack-surface discovery, and cross-platform entity correlation using automated recon pipelines (`Shodan`, `Maltego`, `Maigret`, `Sherlock`, `ExifTool`) to identify OPSEC gaps and malicious infrastructure.

---

## Technical Stack

| Domain | Technologies & Protocols |
| :--- | :--- |
| **Anonymity & Mixnets** | Nym Mixnet (`Pollux`), Tor, I2P, Yggdrasil, Reticulum, IPFS, GNUnet |
| **Network & DNS (L3–L7)** | DNSCrypt, ODoH, SOCKS5h, `sing-box`, `Xray`, WireGuard / MASQUE, FakeDNS, TUN |
| **Systems & Tooling** | Stock Android (Non-Root / ADB / Shizuku), Termux, Linux, Rust, Python, Bash |
| **Security & Recon** | Web/API Auditing, Rate-Limit Bypass, SOC Traffic Analysis, OSINT Automation |

---

## Contact & Collaboration

Open to security audits, mixnet architecture reviews, and private beta testing of privacy-enhancing technologies.

* **GitHub:** [XGander-404](https://github.com)
* **Telegram:** [X-Gander](https://X_Gander.t.me)
* **Email:** `XGander404@gmail.com` · `XGS@keemail.me`