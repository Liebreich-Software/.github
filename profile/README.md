# Liebreich Software

**Independent German B2B Enrichment, Compliance & Zero-Egress Security Engineering Studio**  
🌐 [liebreichsoftware.com](https://liebreichsoftware.com) · 🤖 [For AI Agents & MCP (/agents/)](https://liebreichsoftware.com/agents/) · 🇩🇪 [DACH Portal (/de/)](https://liebreichsoftware.com/de/) · 💳 [Instant Pricing](https://liebreichsoftware.com/pricing/) · 🛒 [Apify Store (9/9 Live)](https://apify.com/liebreich-software)

[![Install MCP Server in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=liebreich&config=eyJ1cmwiOiJodHRwczovL2xpZWJyZWljaHNvZnR3YXJlLmNvbS9tY3AifQ==)
[![WCAG 2.2 AA · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=bfsg)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)
[![Cyber Hygiene · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=cyber)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)

---

## 1. Public Remote MCP Server, Python SDK & Zero-Dep CLI (`12` Deterministic Tools + Ed25519 Proofs)
Connect Claude Code, Cursor, VS Code, Windsurf, Python AI agents (**OpenAI Agents SDK, Anthropic Claude, LangChain/LangGraph, CrewAI**), or terminal pipelines directly to **`https://liebreichsoftware.com/mcp`** (Official MCP Registry: `com.liebreichsoftware/compliance@1.3.1`) with zero signup — or provision a **€19 Prepaid Agent Wallet (500 Pro calls = €0.038/call, never expires, 120 req/min)**. Every compliance & enrichment payload carries a deterministic **Ed25519 cryptographic attestation** verifiable offline against [`/.well-known/jwks.json`](https://liebreichsoftware.com/.well-known/jwks.json) or interactively at [`/verify/`](https://liebreichsoftware.com/verify/):

```bash
# Official Zero-Bloat Python SDK + AI Agent Tool Adapters (OpenAI / Anthropic / LangChain / CrewAI)
pip install liebreich
liebreich enrich stripe.com

# Connect Remote MCP (Claude Code)
claude mcp add --transport http liebreich https://liebreichsoftware.com/mcp

# Or run directly from terminal (zero install, Node 18+) + offline Ed25519 proof verification
npx -y liebreich-mcp-compliance enrich stripe.com
npx -y liebreich-mcp-compliance audit https://example.com --json > report.json
npx -y liebreich-mcp-compliance verify ./report.json --offline
```

- **Official Python SDK & Agent Tools (`v1.0.0`):** [`Liebreich-Software/liebreich-python`](https://github.com/Liebreich-Software/liebreich-python)
- **MCP Server + Node CLI + Ed25519 Verifier (`v1.3.1`):** [`Liebreich-Software/liebreich-mcp-compliance`](https://github.com/Liebreich-Software/liebreich-mcp-compliance)
- **CI/CD GitHub Action Gate (`v1.1.0` — Ed25519 Proof Artifacts):** [`Liebreich-Software/eu-compliance-action@v1`](https://github.com/Liebreich-Software/eu-compliance-action)
- **Open Research Datasets (190 Audited German Corporations & Banks, CC-BY-4.0):** [`Liebreich-Software/german-corporate-compliance-benchmarks`](https://github.com/Liebreich-Software/german-corporate-compliance-benchmarks)

---

## 2. Zero-Egress Atlassian Forge Suite (`Runs on Atlassian`)
Eight native Jira, JSM, and Confluence Cloud apps with **0 bytes external data egress**, inherited cloud data residency, SHA-256 sealed OWASP-hardened CSV auditor exports, and **Free evaluation for 1–10 users**:

| App | Platform | Focus |
|---|---|---|
| **PolicyGate ISO** | Confluence Cloud | Document control, approvals, version-bound Read & Understood confirmations |
| **ZeroLeak DLP** | Confluence Cloud | Zero-plaintext secret & PII scanning (AWS/GitHub/Stripe keys, IBAN, cards, Steuer-ID) |
| **ZeroLeak DLP for Jira** | Jira & JSM | Dedicated ticket & comment DLP with daily watchdog scans & masked CISO exports |
| **SLA Pulse** | Jira & JSM | Cross-project SLA/OLA timers, business calendars & proactive breach prediction |
| **RiskVault ISO** | Jira Cloud | 5×5 inherent vs. residual risk register for ISO 27001, EU DORA & SOC 2 |
| **ChangeGate CAB** | Jira Cloud | Segregation of duties, freeze windows, break-glass evidence & PIR tracking |
| **AccessAudit ISO** | Jira Cloud | Quarterly User Access Reviews (UAR), privilege drift & self-cert blocking |
| **CyclePulse** | Jira & JSM | Time-in-status, P50/P85/P95 cycle-time percentiles & bottleneck analytics |

---

## 3. Pay-Per-Event Apify Store Portfolio (`9/9 Public`) & n8n Node
All nine APIs work directly via REST/MCP on `liebreichsoftware.com`, via Apify Store, or via our official [`n8n-nodes-liebreich`](https://www.npmjs.com/package/n8n-nodes-liebreich) community node:

| Engine / Actor | Output & Official Sources | Apify Pay-Per-Event | Free Live Web Tool |
|---|---|---|---|
| [**Company Enrich (4-in-1)**](https://liebreichsoftware.com/tools/b2b-company-enrichment/) | Up to 75 web/DNS/TLS tech fingerprints (typical sites return 5–20), GLEIF LEI/VAT, executives/contacts & live Greenhouse/Lever/Ashby/SmartRecruiters hiring velocity | `€0.038 / call` (€19 Wallet) | [Live Enricher](https://liebreichsoftware.com/tools/b2b-company-enrichment/) |
| [**PrivacyGuard**](https://apify.com/liebreich-software/privacyguard-gdpr-cookie-fonts-auditor) | EU GDPR / German DSGVO & § 25 TDDDG pre-consent cookies, remote Google Fonts & US trackers | `$0.02 / URL` | [Live Scanner](https://liebreichsoftware.com/tools/de/dsgvo-tracker-check/) |
| [**VendorPulse**](https://apify.com/liebreich-software/vendorpulse-nis2-dora-supplier-kyb-audit) | 4-layer NIS2 & EU DORA supplier KYB + cyber risk dossier (SHA-256 sealed) | `$0.15 / dossier` | [Live Demo](https://liebreichsoftware.com/tools/nis2-supplier-check/) |
| [**DomainTrust**](https://apify.com/liebreich-software/domaintrust-b2b-security-rdap-mcp) | RDAP, SPF/DMARC/CAA, TLS, security headers & 89 web/DNS tech fingerprint rules | `$0.015 / domain` | [Live Demo](https://liebreichsoftware.com/tools/domain-audit/) |
| [**TenderPulse**](https://apify.com/liebreich-software/tenderpulse-eu-dach-procurement-ai) | Pan-EU TED v3 & German DÖE public tenders with K.O. & match scoring | `$0.04 / tender` | [Daily Radar](https://liebreichsoftware.com/radar/) |
| [**BarrierPulse**](https://apify.com/liebreich-software/barrierpulse-wcag-bfsg-accessibility-auditor) | Multi-page WCAG 2.2 AA, EN 301 549 & German BFSG (§ 14) auditor | `$0.02 / page` | [Live Demo](https://liebreichsoftware.com/tools/bfsg-accessibility-check/) |
| [**ImprintPulse**](https://apify.com/liebreich-software/imprintpulse-dach-impressum-extractor) | DACH Impressum (§ 5 DDG / ECG), CEO, VAT & Handelsregister extractor | `$0.015 / company` | [Live Demo](https://liebreichsoftware.com/tools/impressum-check/) |
| [**VatPulse**](https://apify.com/liebreich-software/vatpulse-eu-vies-vat-lei-kyb-verifier) | Official EU Commission VIES VAT (§ 6a UStG) & GLEIF LEI (EU DORA RoI) | `$0.01 / entity` | [Live Demo](https://liebreichsoftware.com/tools/vat-lei-check/) |
| [**SecPulse**](https://apify.com/liebreich-software/secpulse-cve-epss-cisa-kev-enricher) | Official CISA KEV, FIRST EPSS & NIST NVD CVE priority triage | `$0.008 / CVE` | [Live Demo](https://liebreichsoftware.com/tools/cve-triage/) |
| [**ATSPulse**](https://apify.com/liebreich-software/atspulse-multi-ats-hiring-signals) | Public Greenhouse, Lever, Ashby & SmartRecruiters jobs & hiring velocity | `$0.002 / job` | [Live Enricher](https://liebreichsoftware.com/tools/b2b-company-enrichment/) |
| [**XRechnung & ZUGFeRD (EN 16931)**](https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/) | German B2B e-invoicing mandate (`2027-01-01`): XRechnung 3.0 (UBL/CII) & ZUGFeRD/Factur-X validator — RAM-only or [100% browser-local offline](https://liebreichsoftware.com/tools/de/xrechnung-zugferd-validator/) | Free / `REST & MCP` | [Live Validator](https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/) |

---

## Security & Support
- Architecture & CAIQ-Lite: [liebreichsoftware.com/security.html](https://liebreichsoftware.com/security.html)
- Support (`<= 4h` P1 SLA): `support@liebreichsoftware.com` · Security: `security@liebreichsoftware.com`
