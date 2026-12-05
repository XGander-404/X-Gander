XGander Security 

Zero-Root Android Hardening · OPSEC & Network Architect (L3–L7) · Independent Security Researcher
Specializing in high-assurance privacy architectures on stock, non-rooted Android devices without custom ROMs. Focused on metadata-resistant routing, mixnet protocols, defensive monitoring, and offensive vulnerability research.

Core Domains & Key Achievements


1. OPSEC Architect, SOC Analyst & Network Engineer (L3–L7)

Engineered an impenetrable mobile network fortress without root privileges:
• Created DoMix — OS-Level DNS over Mixnet: Designed a zero-root Android architecture that eliminates ISP metadata correlation and DNS leaks by chaining InviZible Pro (local VPN interception), dnscrypt-proxy, and Pollux inside Termux.
	• Multi-Layered Pipeline: App DNS → InviZible Pro → dnscrypt-proxy (TCP) → Pollux (5-hop Nym Mixnet with Sphinx packets & Poisson delays) → DoTor (optional Tor bootstrap hardening) → Multi-Hop Anonymized DNSCrypt & ODoH.
	• Jurisdiction & No-Log Hardening: Traffic exits strictly through audited, no-log relays and resolvers located in privacy-friendly, non-14-Eyes jurisdictions (Switzerland, Finland, Iceland) with ephemeral keys and enforced DNSSEC.
• Hardening Guides & Standards: Publishing reproducible OPSEC blueprints and deep-dive configuration guides (e.g., advanced InviZible Pro, sing-box, and zero-root TUN routing).

2. WhiteHat Pentest (Web / Telegram Bots / Systems)

• Vulnerability Discovery in @CryptoBot: Identified and responsibly disclosed an L7 DDoS & Rate Limit Bypass vulnerability affecting service availability. The security report was triaged and accepted by the team for remediation.

3. Open-Source Contributor

• Contributor to Pollux: Contributed mobile routing documentation and Android integration workflows to Ch1ffr3punk's lightweight Nym Mixnet SOCKS5 client, bridging the project with the DoMix architecture.

4. Closed Beta Tester

• Beta Tester for Castor: Selected for private pre-release security and functional testing of Castor — an anonymous email and Usenet client built over the Nym Mixnet and the Hermes gateway using blind RSA signature tokens to prevent metadata leakage.

5. Independent OSINT Analyst

• Infrastructure Mapping & Threat Intelligence: Conducting digital footprint assessments, attack-surface discovery, and cross-platform entity correlation using automated recon pipelines (Shodan, Maltego, Maigret, Sherlock, ExifTool) to identify OPSEC gaps and malicious infrastructure.

Technical Stack

• Network & Anonymity (L3–L7): Nym Mixnet (Pollux), Tor, I2P, Yggdrasil, Reticulum, IPFS, DNSCrypt, ODoH, SOCKS5h, sing-box, Xray, WireGuard / MASQUE, FakeDNS
• Platforms & Systems: Stock Android (Non-Root / ADB / Shizuku), Termux, Linux
• Security & Recon: Web/API Penetration Testing, Rate-Limit Bypass, SOC Traffic Analysis, OSINT Automation

Contact & Collaboration

Open to security audits, mixnet architecture reviews, and private beta testing of privacy-enhancing technologies.
• GitHub: XGander-404# X-Gander