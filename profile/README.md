<div align="center">

<img src="https://raw.githubusercontent.com/VulnRadar/.github/main/profile/logo.png" width="110" height="110" alt="VulnRadar logo" />

# VulnRadar

**Open-source web vulnerability scanner.**
Paste a URL, get a structured security report in seconds — no agent to install.

<br />

[![Live at vulnradar.dev](https://img.shields.io/badge/live-vulnradar.dev-3b82f6?style=for-the-badge&labelColor=0f172a)](https://vulnradar.dev)
[![Docs](https://img.shields.io/badge/docs-read-60a5fa?style=for-the-badge&labelColor=0f172a)](https://vulnradar.dev/docs)
[![License GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-fbbf24?style=for-the-badge&labelColor=0f172a)](https://github.com/VulnRadar/vulnradar.dev/blob/main/LICENSE)

</div>

<br />

VulnRadar scans a website across **795+ deterministic checks in 18 categories** — security
headers, TLS and certificates, cookies, DNS and email records, exposed secrets, server
misconfiguration, information disclosure, client-side risks, supply-chain exposure, and
common AI-generated-code antipatterns. Every finding comes with a severity, the response
evidence behind it, and a concrete fix. Hosted for free (no card), and fully self-hostable
under GPL-3.0.

<br />

## What you get

| | |
|---|---|
| 🛰️ **Deterministic, not guessy** | 795+ checks with stable finding IDs, so results diff between runs and gate a CI build. |
| 🧭 **Attack surface in one place** | Subdomain discovery, DNS and port intelligence, TLS grade, software inventory, and CVE correlation. |
| 🔐 **Real accounts & teams** | Two-factor auth, role-based teams, scheduled scans, API keys with scopes, and webhooks. |
| 📄 **Reports that travel** | Export a finished scan as SARIF, PDF, Markdown, JSON, or a PCI/SOC 2/ISO/HIPAA/GDPR crosswalk. |
| 🤖 **AI where it helps** | An assistant for triage and remediation, plus optional AI code review of a GitHub repo — bring your own key. |
| 🧩 **Meet it where you are** | A REST API with an in-browser playground, a command-line tool, and a Chrome/Firefox extension. |

<br />

## Start scanning

<div align="center">

### [**→ Scan a URL at vulnradar.dev**](https://vulnradar.dev)

Try it with no account on the [**live demo**](https://vulnradar.dev/demo) &nbsp;·&nbsp;
Read the [**docs**](https://vulnradar.dev/docs) &nbsp;·&nbsp;
Browse the [**changelog**](https://vulnradar.dev/changelog)

</div>

<br />

## Run it yourself

VulnRadar is GPL-3.0 and self-hostable. Everything the hosted app does, your own instance
does too.

```bash
git clone https://github.com/VulnRadar/vulnradar.dev.git
cd vulnradar.dev
cp .env.example .env      # set DATABASE_URL and API_KEY_ENCRYPTION_KEY
docker compose up -d
```

Full instructions live in the [**Self-Hosting Guide**](https://vulnradar.dev/docs/self-hosting).

<br />

## Repositories

| Repository | What it is |
|---|---|
| [**vulnradar.dev**](https://github.com/VulnRadar/vulnradar.dev) | The scanner: Next.js app, detection engine, REST API, CLI, and browser extension. |

<br />

<div align="center">

**Built for developers and security teams.** &nbsp;·&nbsp;
Questions or a security report? &nbsp;[support@vulnradar.dev](mailto:support@vulnradar.dev)

<sub>Scan responsibly — only test sites you own or are authorized to assess.</sub>

</div>
