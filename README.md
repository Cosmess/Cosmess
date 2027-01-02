<div align="center">

<a href="https://github.com/Cosmess"><img src="https://img.shields.io/badge/lang-English-2F81F7?style=for-the-badge" alt="English" /></a>
<a href="https://github.com/Cosmess/Cosmess/blob/main/README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-009C3B?style=for-the-badge" alt="Português (Brasil)" /></a>

# Hi, I'm Cosme Sousa 👋

### Back-end Developer · Security Researcher · Open Source

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=600&lines=.NET+%7C+C%23+%7C+Node.js+%7C+NestJS+%7C+Python;APIs%2C+microservices+and+databases;Bug+bounty+and+application+security;AI+automation+and+agents" alt="Typing SVG" /></a>

<a href="https://www.linkedin.com/in/cosmess" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a>
<a href="mailto:cosmesousa17@gmail.com"><img src="https://img.shields.io/badge/-Gmail-%23D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://github.com/sponsors/Cosmess" target="_blank"><img src="https://img.shields.io/badge/-Sponsor-%23EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor" /></a>
<img src="https://komarev.com/ghpvc/?username=Cosmess&style=for-the-badge&color=2F81F7&label=PROFILE+VIEWS" alt="Profile views" />

</div>

---

## 🧑‍💻 About me

I'm a back-end developer working at **B2B startups**, building systems that other companies rely on every day: APIs, integrations, back-offices and services that need to be reliable, secure and scalable.

- 🏢 Experience at **startups serving businesses (B2B)**, working closely with the world of **fintechs, regulation and risk**
- 🔐 On my own, I do **security research**: I take part in **bug bounty** programs and test/harden the infrastructure and applications I host
- 📦 I maintain **open source libraries** in **.NET**, **Node.js** and **Python**
- 🤖 I build **AI agent and multi-agent systems** (Microsoft Agent Framework, Python, MCP, Claude Code) to automate code review, CI diagnosis, QA, recon and reporting
- ⚙️ I build **multi-agent systems for operations automation** at the companies I work for, serving **operations, product, finance, HR and customer support** teams, and I also create **intelligent chats** integrated with internal systems
- 🛡️ I work with **AppSec**, **AI Security** and **DevSecOps**: security across the development lifecycle, pipelines with security gates and risk assessment of AI-powered applications
- 🗄️ I have extensive experience with **databases**, data modeling and query performance

---

## 🚀 What I'm working on

| Project | Description |
|---|---|
| 🛡️ **Bug bounty automation** | Recon, testing and reporting pipeline using **Claude Code** skills and local CLIs |
| ⚒️ **[SecForge Pipelines](https://github.com/Cosmess/secforge-pipelines)** | Open source **DevSecOps** framework (Python, Apache-2.0): reusable security pipelines on **GitHub Actions** with SAST, SCA, secrets, IaC and container scanning (Semgrep, Trivy, Gitleaks), normalized reporting, SBOM/SARIF and a deterministic, fail-closed **Security Gate** for pull requests |
| 💰 **[SecForge FinOps](https://github.com/Cosmess/secforge-fionops)** | Open source **AWS FinOps** agent (Python, Apache-2.0): cost reports, anomalies explained by an LLM that never does the math, waste detection and **human-approved remediation** with dry-run, a restricted executor role and a hash-chained audit log. Runs as a CLI, scheduled job, **Slack** bot, **MCP server** and **Claude Code** mode. Latest release: **[v0.3.0](https://github.com/Cosmess/secforge-fionops/releases/tag/v0.3.0)**, tested on a real AWS account, on [PyPI](https://pypi.org/project/secforge-finops/) |
| 🛰️ **[vibe-dome](https://github.com/Cosmess/vibe-dome)** | The iron dome for vibecoders: open source **Claude Code** plugin (TypeScript, Apache-2.0) that stops fake, malicious or AI-invented **npm** and **PyPI** packages before the agent installs them. Checks the whole dependency tree, fails closed and works with npm, pip and uv; **deterministic code decides, not the LLM**. Install it and that's it, no setup. First version: **0.1** |
| 🔍 **[Code Review Crew](https://github.com/Cosmess/code-review-crew)** | **Multi-agent** code reviewer for pull requests (.NET 10 + Microsoft Agent Framework): security, **OWASP Top 10**, performance and style agents review the diff in parallel and comment on the exact line, with **SARIF** output, MCP context and support for OpenAI, Claude and Ollama |
| 🚨 **[CI Failure Crew](https://github.com/Cosmess/ci-failure-crew)** | When CI fails on a PR, a team of **AI agents** (.NET 10 + Microsoft Agent Framework) reads the logs and the diff, pinpoints the line that broke the build, detects flaky tests and suggests a **one-click** fix right in the PR |
| 📄 **[Ajeita CSV](https://github.com/Cosmess/ajeita-csv)** | **Google Chrome** extension (React + TypeScript, published on the Chrome Web Store) that opens, fixes, formats and creates CSVs: broken accents, CPF/CNPJ missing leading zeros, delimiters, conversions and Excel export, all processed locally in the browser |

---

## 🌍 Open source contributions

I like giving back to the projects I use and study. When I find a bug while reading or testing a project's code, I open an issue or send the fix. These are my contributions that have already been merged:

| Project | Contribution | Link | Status |
|---|---|---|---|
| [Container](https://github.com/apple/container) (Apple) | Reject a `--mount` directive that is only `=` with an error instead of crashing the CLI | [PR #2658](https://github.com/apple/container/pull/2658) | ✅ Merged |
| [Container](https://github.com/apple/container) (Apple) | Keep `--output` export values that contain `=` instead of dropping them | [PR #2659](https://github.com/apple/container/pull/2659) | ✅ Merged |
| [Pkl](https://github.com/apple/pkl) (Apple) | Netrc parser: keep comment lines inside a `macdef` from ending the macro (the rest of the macro was read as credentials); shipped in [Pkl 0.33.2](https://pkl-lang.org/main/current/release-notes/changelog.html#release-0.33.2) | [PR #2069](https://github.com/apple/pkl/pull/2069) | ✅ Merged |
| [Trivy](https://github.com/aquasecurity/trivy) (Aqua Security) | CloudFormation: keep `Fn::Split` unresolved when its inputs are not strings | [PR #11924](https://github.com/aquasecurity/trivy/pull/11924) | ✅ Merged |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) (NSA) | FdtHeader: stop markup on unknown structure block tokens (a malformed DTB hung the analysis) | [PR #10523](https://github.com/NationalSecurityAgency/ghidra/pull/10523) | ✅ Merged |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) (NSA) | FdtProperty: keep the property length separate from its padding | [PR #10525](https://github.com/NationalSecurityAgency/ghidra/pull/10525) | ✅ Merged |
| [Postgres.js](https://github.com/porsager/postgres) | Reject a `RowDescription` message with an unterminated column name with `PROTOCOL_ERROR` instead of hanging the process at 100% CPU | [PR #1416](https://github.com/porsager/postgres/pull/1416) | ✅ Merged |
| [Ro-dou](https://github.com/gestaogovbr/Ro-dou) (Brazilian federal government) | Send Discord embeds in batches of 10 | [PR #394](https://github.com/gestaogovbr/Ro-dou/pull/394) | ✅ Merged |
| [SmartProxy](https://github.com/salarcode/SmartProxy) | Private browsing profile: apply its own rules instead of the rules of the active profile | [PR #596](https://github.com/salarcode/SmartProxy/pull/596) | ✅ Merged |
| [TDLib](https://github.com/tdlib/td) (Telegram) | End-to-end key import: derive the private key from the mnemonic once instead of twice (about half the time) | [PR #3856](https://github.com/tdlib/td/pull/3856) | ✅ Merged |

---

## 🔐 Security advisories

Vulnerabilities I found and reported privately, published by the maintainers after the fix:

| Project | Advisory | Class | Severity |
|---|---|---|---|
| [AVideo](https://github.com/WWBN/AVideo) (WWBN) | [GHSA-8m42-xf4j-88h4](https://github.com/WWBN/AVideo/security/advisories/GHSA-8m42-xf4j-88h4): incomplete SSRF fix, first request made without the DNS pin and an IPv4-only address check | SSRF (CWE-918) | Medium |
| [xprem](https://github.com/mercuretechnologies/xprem) | [GHSA-cm4h-m47r-36w2](https://github.com/mercuretechnologies/xprem/security/advisories/GHSA-cm4h-m47r-36w2): a publish API key could take over a dashboard admin through a file served from `/assets` | Stored XSS (CWE-79) | Medium |
| [xprem](https://github.com/mercuretechnologies/xprem) | [GHSA-v5w6-6pqm-4qcj](https://github.com/mercuretechnologies/xprem/security/advisories/GHSA-v5w6-6pqm-4qcj): an API key limited to preview branches could overwrite production bundles | Authorization bypass (CWE-639) | Medium |
| [SimpleDMS](https://github.com/simpledms/simpledms) | [GHSA-6vjq-rgq5-hw7m](https://github.com/simpledms/simpledms/security/advisories/GHSA-6vjq-rgq5-hw7m): a space member could list the names and emails of organization users outside the space | Missing authorization (CWE-862) | Medium |
| [adm-zip](https://github.com/cthackers/adm-zip) | [GHSA-qgv3-gq6p-rjv5](https://github.com/cthackers/adm-zip/security/advisories/GHSA-qgv3-gq6p-rjv5): an archive with a NUL byte in a file name could crash the Node.js process in `extractAllToAsync` | Uncaught exception (CWE-248) | High |
| [Stormkit](https://github.com/stormkit-io/stormkit-io) | [GHSA-36qc-2q26-p27p](https://github.com/stormkit-io/stormkit-io/security/advisories/GHSA-36qc-2q26-p27p): magic link and verification emails used the raw `Host` header, so a visitor could receive the sign-in code of another user | Account takeover (CWE-640) | Medium |
| [Stormkit](https://github.com/stormkit-io/stormkit-io) | [GHSA-832h-pcv2-75wm](https://github.com/stormkit-io/stormkit-io/security/advisories/GHSA-832h-pcv2-75wm): path traversal and symlinks in the zip deploy let an app owner overwrite files of other customers' sites, read server files and stop the server | Path traversal (CWE-22, CWE-59) | High |
| [mc-router](https://github.com/itzg/mc-router) | [GHSA-3v3x-36mw-ch4r](https://github.com/itzg/mc-router/security/advisories/GHSA-3v3x-36mw-ch4r): with the Prometheus backend enabled, server and player names sent by a client became metric labels, so anyone could exhaust the memory of the router; I also contributed the fix, shipped in 1.59.0 | Resource exhaustion (CWE-770) | High |
| [LibreSign](https://github.com/LibreSign/libresign) | [GHSA-gg38-v2xg-w39r](https://github.com/LibreSign/libresign/security/advisories/GHSA-gg38-v2xg-w39r): the six-digit code sent to a signer could be tried without a limit, so someone with the signing link of another person could guess it and sign as them; an earlier fix had been announced but was not in the releases | Missing attempt limit (CWE-307) | Medium |
| [LibreSign](https://github.com/LibreSign/libresign) | [GHSA-qrm9-v4rq-6fcp](https://github.com/LibreSign/libresign/security/advisories/GHSA-qrm9-v4rq-6fcp): creating an account while signing did not ask for the code sent by email, so someone with the signing link who knew the signer's email address could sign as them | Authentication bypass (CWE-288) | Medium |
| [SolidInvoice](https://github.com/SolidInvoice/SolidInvoice) | [GHSA-jrvg-q73h-g5jc](https://github.com/SolidInvoice/SolidInvoice/security/advisories/GHSA-jrvg-q73h-g5jc): a user who had not passed the second factor yet could mark an invoice of another company as paid, using its payment link | Incorrect authorization (CWE-863) | High |
| [SolidInvoice](https://github.com/SolidInvoice/SolidInvoice) | [GHSA-x6rq-2ff9-3p28](https://github.com/SolidInvoice/SolidInvoice/security/advisories/GHSA-x6rq-2ff9-3p28): when two companies used the same gateway name, an online payment could go through the payment gateway of the other company | Incorrect name resolution (CWE-706) | Medium |
| [Open Data Capture](https://github.com/DouglasNeuroInformatics/OpenDataCapture) (Douglas Neuroinformatics) | [GHSA-w8mw-5pg5-995f](https://github.com/DouglasNeuroInformatics/OpenDataCapture/security/advisories/GHSA-w8mw-5pg5-995f): a group manager could assign any instrument repository to their own group, which bypassed an earlier fix; I also proposed the fix, shipped in 2.8.1 | Missing authorization (CWE-862) | Medium |
| [Kuvasz](https://github.com/kuvasz-uptime/kuvasz) | [GHSA-pc4c-qp4w-4w94](https://github.com/kuvasz-uptime/kuvasz/security/advisories/GHSA-pc4c-qp4w-4w94): a few monitored sites that answered the TLS handshake one byte at a time could stop the checks of every monitor, with no alert | Missing total timeout (CWE-400) | Medium |

Also reported privately and fixed, with credit from the maintainer:

| Project | Fix | Severity |
|---|---|---|
| [An Otter Wiki](https://github.com/redimp/otterwiki) | [Commit 569b502](https://github.com/redimp/otterwiki/commit/569b502bbff52452003da2b56d8de957c8c7cbcc), to be included in the next release | Medium |
| [NutriTrace](https://github.com/TraceApps/nutritrace) | [NutriTrace 1.5.1](https://github.com/TraceApps/nutritrace/releases/tag/v1.5.1): the sign-in link of the Android app was shown again to anyone who knew the address of that sign-in, so another person could get the session | High (as reported) |
| [NutriTrace](https://github.com/TraceApps/nutritrace) | [NutriTrace 1.5.1](https://github.com/TraceApps/nutritrace/releases/tag/v1.5.1): an account could set the email address of someone else and receive the first single sign-on of that person (also reported by other researchers) | Medium (as reported) |

---

## 🛠️ Tech stack

**Languages and frameworks**

<p>
<img src="https://skillicons.dev/icons?i=cs,dotnet,java,kotlin,spring,python,nodejs,nestjs,ts,js,swift&perline=11" />
</p>

**Databases and messaging**

<p>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,rabbitmq,kafka&perline=7" />
<img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" height="48" />
</p>

**Cloud, DevOps and tools**

<p>
<img src="https://skillicons.dev/icons?i=docker,linux,git,github,githubactions,azure,aws,vercel,supabase&perline=9" />
<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" height="48" />
</p>

**Security and automation**

<p>
<img src="https://img.shields.io/badge/Bug%20Bounty-black?style=for-the-badge&logo=hackerone&logoColor=white" />
<img src="https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white" />
<img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" />
<img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
</p>

---

## 💡 Areas of interest

`Software architecture` · `Microservices` · `AppSec` · `AI Security` · `DevSecOps` · `Multi-agent systems` · `Fintechs & payments` · `KYC/KYB and compliance` · `Database performance`

---

<div align="center">

### 🤝 Let's talk!

Open to exchanging ideas about **back-end, security, open source and AI automation**.
Reach me on [LinkedIn](https://www.linkedin.com/in/cosmess) or by [email](mailto:cosmesousa17@gmail.com).

</div>
