<div align="center">
  <a href="https://wallisonws.github.io/WallisonWS/">
    <img src="assets/hero-threejs.png" width="100%" alt="Wallison Araujo — Interactive Three.js 3D Hub" />
  </a>
  <br /><br />
  <a href="https://wallisonws.github.io/WallisonWS/"><b>Interactive 3D Hub (Three.js)</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.4devtools.com.br/"><b>4DevTools (180+ Free Tools)</b></a>
  &nbsp;·&nbsp;
  <a href="https://adventistaplay.com/"><b>Adventista Play</b></a>
  &nbsp;·&nbsp;
  <a href="https://wallison-dev.vercel.app/">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/osintpaw/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sponsors/WallisonWS">GitHub Sponsors</a>
  &nbsp;·&nbsp;
  <a href="README.pt-BR.md">Português (BR)</a>
</div>

---

### About

Hi, I'm **Wallison Araujo** (`@WallisonWS`), a Systems Analyst working in the healthcare and diagnostic medicine sector in Brazil. I hold a degree in Systems Analysis and Development (ADS) and am currently pursuing a Postgraduate degree in Software Engineering.

Before moving into systems analysis, I spent my day-to-day on the front line of IT infrastructure—administering FortiGate and pfSense firewalls, Aruba switches, VLAN segmentation, Active Directory, UniFi wireless, and virtualized servers. Having started from the network and help desk side shapes how I build software today: practical, reliable, and mindful of privacy (LGPD).

Outside work, I turn repetitive engineering, data, and security problems into free, local-first, zero-telemetry open-source tools. You can browse everything on my **[Portfolio (Three.js + Gemini)](https://wallison-dev.vercel.app/)** or explore interactively in the **[Three.js 3D Hub](https://wallisonws.github.io/WallisonWS/)**.

---

### Selected Work

* **[4DevTools](https://www.4devtools.com.br/)** — Free, zero-signup portal with **180+ browser-first utilities** running on Cloudflare Workers (Next.js + `vinext`, Workers AI & KV): [Developer, AI & Cyber Hub](https://www.4devtools.com.br/ferramentas/dev-ia), [Local-First PDF & Image Suite](https://www.4devtools.com.br/ferramentas/pdf), and [Brazil 2027 Labor & Finance Calculators](https://www.4devtools.com.br/ferramentas/trabalhistas).
* **[Adventista Play](https://adventistaplay.com/)** — Free Christian platform on Cloudflare Pages + D1 featuring [Audio Bible](https://adventistaplay.com/biblia), [39 Adventist Hymnals (15,672+ Hymns)](https://adventistaplay.com/hinario), [Sabbath School Lesson](https://adventistaplay.com/escola-sabatina), and [100 Pathfinder Honors](https://adventistaplay.com/desbravadores).
* **[headroom-shield](https://github.com/WallisonWS/headroom-shield)** — Zero-dependency LLM context compressor (60–95% token reduction) with a Stage-0 OWASP prompt-injection shield, reversible PII/LGPD vault, SQLite WAL CCR store, standalone MCP server, CIS-hardened Dockerfile, and Google Gemini / Azure OpenAI examples. ([live studio](https://wallisonws.github.io/headroom-shield/))
* **[cloud-iam-zero-trust](https://github.com/WallisonWS/cloud-iam-zero-trust)** — Multi-cloud IAM privilege escalation auditor for Google Cloud (GCP), Microsoft Azure (Entra/RBAC), and AWS, generating Sentinel KQL, Google SecOps YARA-L 2.0, Azure Bicep, and Terraform templates. ([live studio](https://wallisonws.github.io/cloud-iam-zero-trust/))
* **[aegis-llm-guard](https://github.com/WallisonWS/aegis-llm-guard)** — OWASP Top 10 for LLM prompt-injection firewall paired with a client-side reversible LGPD/PII redaction vault in Python and JavaScript. ([live playground](https://wallisonws.github.io/aegis-llm-guard/))
* **[sre-osv-sentinel](https://github.com/WallisonWS/sre-osv-sentinel)** — Google SRE multi-burn-rate SLO alert generator (`PromQL`) and live `api.osv.dev` CVE dependency scanner. ([live console](https://wallisonws.github.io/sre-osv-sentinel/))

<details>
<summary>All 22 browser tools &amp; CLIs (EN / PT-BR / ES)</summary>

<br />

**AI Security & LLM Defense**

| Repository | Summary | Live |
| :--- | :--- | :--- |
| [headroom-shield](https://github.com/WallisonWS/headroom-shield) | Zero-dep LLM context compressor (60–95% token savings) + OWASP/PII shield, SQLite WAL CCR & MCP server | [open](https://wallisonws.github.io/headroom-shield/) |
| [aegis-llm-guard](https://github.com/WallisonWS/aegis-llm-guard) | OWASP LLM Top 10 firewall & reversible PII/LGPD vault for Gemini, Vertex AI & MCP | [open](https://wallisonws.github.io/aegis-llm-guard/) |
| [mcp-sentinel-firewall](https://github.com/WallisonWS/mcp-sentinel-firewall) | Zero-trust MCP server auditor detecting tool-poisoning, SHA-256 rug-pulls & cloud SSRF | [open](https://wallisonws.github.io/mcp-sentinel-firewall/) |
| [rag-poison-guard](https://github.com/WallisonWS/rag-poison-guard) | RAG & Vector DB sanitizer against invisible Unicode tags (`U+E0000`), BiDi Trojans & Markdown exfil | [open](https://wallisonws.github.io/rag-poison-guard/) |
| [ai-code-sec-scanner](https://github.com/WallisonWS/ai-code-sec-scanner) | Zero-dependency multi-file SAST (22 CWE rules) with PR Markdown & SARIF v2.1.0 export | [open](https://wallisonws.github.io/ai-code-sec-scanner/) |
| [slopsquat-guard](https://github.com/WallisonWS/slopsquat-guard) | Defends against AI package hallucination (*Slopsquatting*), typosquatting & `postinstall` hooks | [open](https://wallisonws.github.io/slopsquat-guard/) |
| [deepfake-phish-shield](https://github.com/WallisonWS/deepfake-phish-shield) | IDN/Punycode homograph spoofing, typosquatting & SPF/DKIM/DMARC analyzer | [open](https://wallisonws.github.io/deepfake-phish-shield/) |
| [ai-bot-defense](https://github.com/WallisonWS/ai-bot-defense) | Honeypot traps, adaptive rate limiters & WAF/Nginx/Fail2Ban/FastAPI rules vs AI bots | [open](https://wallisonws.github.io/ai-bot-defense/) |

**Cloud, SRE & Zero-Trust Infrastructure**

| Repository | Summary | Live / Repo |
| :--- | :--- | :--- |
| [cloud-iam-zero-trust](https://github.com/WallisonWS/cloud-iam-zero-trust) | Multi-cloud IAM auditor (GCP, Azure, AWS) exporting Sentinel KQL, YARA-L 2.0, Bicep & Terraform | [open](https://wallisonws.github.io/cloud-iam-zero-trust/) |
| [sre-osv-sentinel](https://github.com/WallisonWS/sre-osv-sentinel) | Google SRE multi-burn-rate SLO generator (`PromQL`) + live `api.osv.dev` CVE scanner | [open](https://wallisonws.github.io/sre-osv-sentinel/) |
| [k8s-zero-trust-lab](https://github.com/WallisonWS/k8s-zero-trust-lab) | Kubernetes `NetworkPolicy` generator & CIS Pod Security Standards YAML auditor | [open](https://wallisonws.github.io/k8s-zero-trust-lab/) |
| [devsecops-toolkit](https://github.com/WallisonWS/devsecops-toolkit) | 18-in-1 workbench: Firewall Transpiler, CIDR, CVSS 3.1, HS256 JWT, File SHA-256 & PIX EMV | [open](https://wallisonws.github.io/devsecops-toolkit/) |
| [passvault-audit](https://github.com/WallisonWS/passvault-audit) | Offline auth lab: RFC 6238 TOTP 2FA live debugger, GPU crack estimator & Diceware | [open](https://wallisonws.github.io/passvault-audit/) |
| [netguard-audit](https://github.com/WallisonWS/netguard-audit) | Zero-dependency TLS & HTTP security headers grader, Git secret audit & HTML reports | [open](https://wallisonws.github.io/netguard-audit/) |
| [zero-leak-env](https://github.com/WallisonWS/zero-leak-env) | `.env` entropy auditor & converter to `.env.example`, Kubernetes Secrets & `gh secret` | [open](https://wallisonws.github.io/zero-leak-env/) |
| [awesome-secure-infrastructure](https://github.com/WallisonWS/awesome-secure-infrastructure) | Zero-Trust network blueprints, CLI cheat sheets & daily threat intel blocklists | [repo](https://github.com/WallisonWS/awesome-secure-infrastructure) |
| [tactical-rmm-enhanced](https://github.com/WallisonWS/tactical-rmm-enhanced) | Full-stack RMM monorepo (`Django` + `Vue 3` + `Go`) with telemetry & diagnostics | [repo](https://github.com/WallisonWS/tactical-rmm-enhanced) |

**Data, Systems & Developer Utilities**

| Repository | Summary | Live |
| :--- | :--- | :--- |
| [sql-sandbox-studio](https://github.com/WallisonWS/sql-sandbox-studio) | Browser-native SQL engine: drop any CSV/JSON to run `SELECT / WHERE / GROUP BY / SUM / AVG` | [open](https://wallisonws.github.io/sql-sandbox-studio/) |
| [datasense-bi](https://github.com/WallisonWS/datasense-bi) | Zero-upload browser BI dashboard with KPIs, Pivot tables & charts | [open](https://wallisonws.github.io/datasense-bi/) |
| [api-blueprint-studio](https://github.com/WallisonWS/api-blueprint-studio) | JSON to OpenAPI 3.1 YAML, TypeScript Zod, Python Pydantic v2, Go Structs & HMAC webhooks | [open](https://wallisonws.github.io/api-blueprint-studio/) |
| [git-ops-commander](https://github.com/WallisonWS/git-ops-commander) | Git recovery wizard (`reflog`, secret scrub, detached HEAD) & multi-stack `.gitignore` | [open](https://wallisonws.github.io/git-ops-commander/) |
| [pixelcraft-studio](https://github.com/WallisonWS/pixelcraft-studio) | HD code screenshots, local WebP/PNG optimizer, CSS glassmorphism & WCAG contrast checker | [open](https://wallisonws.github.io/pixelcraft-studio/) |
| [markflow-studio](https://github.com/WallisonWS/markflow-studio) | Split Markdown editor with ATS tech resume, README & RFC templates + clean PDF export | [open](https://wallisonws.github.io/markflow-studio/) |
| [quickbox-tools](https://github.com/WallisonWS/quickbox-tools) | Static EMV PIX QR (`CRC16`), Wi-Fi QR, printable invoice PDF, USD-BRL PJ simulator & Pomodoro | [open](https://wallisonws.github.io/quickbox-tools/) |

</details>

---

### Stack

`Python` · `TypeScript` · `Go` · `SQL` · `PowerShell` · `Three.js` · `Linux` · `FreeBSD` · `Docker` · `Kubernetes` · `Terraform` · `GCP` · `Azure` · `FortiGate / pfSense`

---

### Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WallisonWS/WallisonWS/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/WallisonWS/WallisonWS/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/WallisonWS/WallisonWS/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

---

<sub>Brazil · Open to Systems Analysis, Cloud Security &amp; Open-Source collaborations worldwide · <a href="mailto:wallisonoficial85@gmail.com">wallisonoficial85@gmail.com</a> · <a href="https://www.4devtools.com.br/"><b>4DevTools (180+ Free Tools)</b></a>
  &nbsp;·&nbsp;
  <a href="https://adventistaplay.com/"><b>Adventista Play</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.4devtools.com.br/">4DevTools</a> · <a href="https://wallison-dev.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/osintpaw/">LinkedIn</a> · <a href="https://github.com/sponsors/WallisonWS">Sponsor</a></sub>
