# Penetration Testing Roadmap (2027 Edition)

<div align="center">

[![Stars](https://img.shields.io/github/stars/SagarBiswas-MultiHAT/penetration-testing-roadmap?style=flat-square&color=gold&label=⭐%20Stars)](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap)
[![Forks](https://img.shields.io/github/forks/SagarBiswas-MultiHAT/penetration-testing-roadmap?style=flat-square&color=blue&label=🍴%20Forks)](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/SagarBiswas-MultiHAT/penetration-testing-roadmap?style=flat-square&color=green&label=🕒%20Updated)](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/commits/main)
[![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-blue?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![Free Labs](https://img.shields.io/badge/Free%20Labs-472%20Rooms-purple?style=flat-square)](resources/tryhackme-rooms.md)
[![Sponsor SagarBiswas-MultiHAT on Polar.sh](https://img.shields.io/badge/Sponsor-Polar.sh-0062FF?style=flat-square&logo=githubsponsors&logoColor=white)](https://buy.polar.sh/polar_cl_I7DT5UQNUs1Qjb4VrFYOiRA2nkb3RVVUJCnjr3o5SGK)

**A unified, gatekeeper-driven Zero-to-Elite 2027 curriculum taking you from Day-1 fundamentals to commercial penetration testing (Phases 0-6, ~1,150h) and specialized security research (Tracks A-E).**

[Master Syllabus](master-roadmap.md) | [Start Phase 0](phases/phase-0-foundations-and-internals.md) | [472 Free Labs](resources/tryhackme-rooms.md) | [Tools Directory](resources/tools-directory.md) | [Certifications](resources/certifications.md) | [Support The Open Source Ecosystem](#Support-the-Open-Source-Ecosystem) | [Support MultiHAT Open-Source](#support-multihat-open-source) | [Contribute](CONTRIBUTING.md)

</div>

---

## Legal and Ethical Authorization Disclaimer

> [!CAUTION]
> **Authorized Testing and Data Governance Only:** Penetration testing without explicit written authorization is illegal and prosecutable under computer crime statutes (such as the Computer Fraud and Abuse Act in the United States and the Computer Misuse Act in the United Kingdom). Execute techniques from this repository strictly inside isolated lab environments you own, authorized training platforms, or engagements governed by signed Rules of Engagement (RoE) and coordinated vulnerability disclosure policies.
>
> **Client NDA and AI Data Hygiene:** Never paste proprietary client source code, customer PII, session tokens, internal hostnames, or raw vulnerability artifacts into public or consumer AI web interfaces. Follow strict RoE data-handling rules using air-gapped local inference or approved zero-data-retention enterprise endpoints as detailed in [Phase 2](phases/phase-2-methodology-and-recon.md) and [Phase 6](phases/phase-6-reporting-compliance-and-portfolio.md).

---

<details>
<summary><strong>Reading Guide</strong></summary>

<br/>

- It is recommended to use a <b>mobile device</b> because there are 100+ high-quality diagrams, which you can easily zoom in and out on mobile.
- Avoid using the GitHub app on mobile; instead, access GitHub through your browser in desktop view.
- Are you facing any problems? Is there anything difficult to understand? Do you have any suggestions? Join the conversation and drop a comment in [GitHub Discussions](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/discussions/1). Community feedback and contributions are always welcome.
- For broken links, typos, payload errors, or bug reports, please [open an issue](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/issues).

</details>

## Day-1 Start Here

Earlier versions [![v2.0.0](https://img.shields.io/badge/v2.0.0-blue)](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/releases/tag/v2.0.0) of cybersecurity roadmaps often stall beginners with fragmented playlists, premature exploitation labs before basic scripting, or enterprise lab assumptions that exclude modest laptops. This 2027 edition replaces competing outlines with a **single linear core track (Phases 0-6)** followed by **Year 2+ Elite Specializations (Tracks A-E)**.

Follow these four steps in exact order:

1. **Orient Yourself and Pick a Cadence:** Read the [Master Roadmap and Syllabus](master-roadmap.md) and choose a realistic weekly schedule in the [Study Schedule Guide](guides/study-schedule.md) (`12-15h`, `25h`, or `40h/week`).
2. **Provision Your Day-1 Safe Workstation:** Start directly in [Phase 0: Foundations and Internals](phases/phase-0-foundations-and-internals.md). Whether you study on an **8GB budget laptop or Apple Silicon ARM64 Mac**, a **16GB modular laptop**, or a **32-64GB+ Proxmox VE host**, follow the tiered isolation architecture in the [Home Lab Blueprint](guides/home-lab-blueprint.md).
3. **Never Skip Competency Gates (`G0`-`G6`):** Every phase ends with a reproducible **Gatekeeper Capstone**. You advance only when your deliverable passes every objective Pass/Fail criterion.
4. **Specialize After `Gate G6`:** Once you complete Phase 6 (commercial reporting, `CVSS v4.0`, and your Proof-of-Work portfolio), use the Specialization Decision Tree in [master-roadmap.md](master-roadmap.md) to select 1-2 Year 2+ tracks (`Tracks A-E`, Mastery Capstones `MA`-`ME`).

---

## The Elite Learning System

Passive video watching creates the illusion of competence while failing under real assessment pressure. Every phase in this repository enforces five operational habits:

- **80/20 Execution Split:** Spend 20% of your session reading RFCs, official documentation, and OS/protocol internals, and 80% executing commands, debugging failures, and breaking targets inside isolated labs.
- **45-Minute Struggle Timer:** When stuck on a lab or exploit primitive, spend 45 uninterrupted minutes inspecting packet captures, error logs, source behavior, and documentation before checking a walkthrough. Write down the exact hypothesis that broke the deadlock.
- **Blue-Team Telemetry Loop:** Every offensive technique must be observed from the defender's perspective. After executing an action in your lab, inspect the resulting Windows Security Event IDs, `Sysmon`, `Wazuh`, `auditd`, WAF, or CloudTrail logs so you understand detection engineering and OPSEC trade-offs from Phase 0 onward.
- **Obsidian Playbook and Custom Tooling Rule:** Maintain structured personal runbooks and build small, single-purpose scripts (CLI enumerators, parsers, exploit PoCs) rather than relying blindly on black-box auto-pwn wrappers.
- **Safe AI-Assisted Study Discipline:** Use AI assistants to quiz mental models, explain protocol RFCs, or refactor your own lab scripts, never as a crutch that replaces manual debugging, and never with sensitive engagement data.

<div align="center">
<table><tr><td>

<img src="assets/diagrams/README.md/Diagram_1_The_Elite_Learning_System.png" alt="The Elite Learning System" width="850"/>

</td></tr></table>
</div>

---

## Master Zero-to-Elite Progression

<div align="center">
<table><tr><td>

<img src="assets/diagrams/README.md/Diagram_2_Master_Zero-to-Elite_Progression.png" alt="Master Zero-to-Elite Progression" width="500"/>

</td></tr></table>
</div>

---

## Unified Curriculum Navigation

### Syllabus and Operational Guides

| Guide | Purpose | Key Deliverable |
|---|---|---|
| [Master Roadmap and Syllabus](master-roadmap.md) | Full architectural syllabus, Gatekeeper Matrix (`G0`-`G6`, `MA`-`ME`), and Track Decision Tree | Complete Year 1 to Year 2+ progression map |
| [Home Lab Blueprint](guides/home-lab-blueprint.md) | Segmented lab architecture across **8GB/ARM64**, **16GB modular**, and **32-64GB+ Proxmox VE `9.3`** hosts | Isolated VLAN subnets, `GOAD`, `Ollama`/MCP, and `Wazuh 4.14+` SOC |
| [Study Schedule](guides/study-schedule.md) | Pacing frameworks for `12-15h`, `25h`, and `40h/week` learners across `~1,150h` Core | Phase-by-phase time budgets and struggle-loop cadence |

### Core Curriculum (Year 1: Phases 0-6)

| Phase | Handbook | Gate | 2027 Core Scope |
|---|---|---|---|
| **Phase 0** | [Foundations and Internals](phases/phase-0-foundations-and-internals.md) | `G0` | Day-1 workstation, 8GB/ARM64 readiness, TCP/IP, DNS, HTTP/1-3, TLS 1.3, PKI, `JA4+`, `testssl.sh`, NIST PQC (`FIPS 203`/`204`/`205`, `X25519MLKEM768`), Linux and Windows internals |
| **Phase 1** | [Offensive Programming](phases/phase-1-offensive-programming.md) | `G1` | 3-tier fluency split: Write (Python 3, Bash, PowerShell), Read/Query (JavaScript, SQL), Conceptual/Compile Bridge (C memory model, compiling Go/Rust tools) |
| **Phase 2** | [Methodology, Threat Modeling and ASM](phases/phase-2-methodology-and-recon.md) | `G2` | PTES, OWASP WSTG v4.2/v5.0, NIST 800-115, `MITRE ATT&CK v20` (`Stealth`/`Defense Impairment`), Offensive Threat Modeling, Safe AI Recon & NDA rules, OSINT, and `ProjectDiscovery` ASM |
| **Phase 3** | [Modern Web, API and Thick-Client](phases/phase-3-web-and-api-exploitation.md) | `G3` | `OWASP Top 10:2025`, `API Top 10:2023`, JWT/OAuth/OIDC/SAML, FIDO2/Passkey downgrade realities, HTTP/2 smuggling, race conditions, cache poisoning, Electron (`ElectroNG`), `jwt_tool`, `InQL`, `grpcurl`, `Burp Suite`, `Caido` |
| **Phase 4** | [Network, PrivEsc and 2027 Enterprise AD](phases/phase-4-network-privesc-and-ad.md) | `G4` | Cross-OS PrivEsc (`Linux`/`Windows`/`SSSD`/dev stores), `Ligolo-ng`, Server 2025 hardened defaults, 3-phase NTLM deprecation (`IAKerb`/`Local KDC`), `dMSA` (`CVE-2025-53779`), AD CS `ESC1`-`ESC17`, `bloodyAD`, SCCM, `BloodHound CE` v8+ |
| **Phase 5** | [Cloud, Containers, CI/CD and Agentic AI](phases/phase-5-cloud-containers-cicd-and-ai.md) | `G5` | AWS IAM/IMDSv2, Azure/Entra Hybrid + PRT (`AzureHound`), core GCP IAM/Workload Identity, Docker/K8s, GitHub Actions/GitLab CI (`zizmor`), `OWASP LLM 2025` (`LLM01`-`10`), `OWASP Agentic 2026` (`ASI01`-`10`), `MITRE ATLAS v2026.11+`, MCP and RAG |
| **Phase 6** | [Reporting, Compliance and Portfolio](phases/phase-6-reporting-compliance-and-portfolio.md) | `G6` | RoE/SoW/Legal, Safe AI-Assisted Reporting & NDA governance, `CVSS v4.0`, `SysReptor` (`reptor`), `age` encrypted delivery, cleanup & secret redaction, VDP and Proof-of-Work engineering |

### Year 2+ Elite Specializations (Tracks A-E)

| Track | Handbook | Capstone | Focus and Senior Target Outcome |
|---|---|---|---|
| **Track A** | [Red Teaming and Evasion](specializations/track-a-red-teaming-and-evasion.md) | `MA` | `TIBER-EU`/`MITRE ATT&CK v20` (`Stealth`/`Defense Impairment`), FIDO2/PRT/OAuth/device-code initial access, tiered C2 (`Sliver`/`Mythic`/`AdaptixC2`), custom Go/Rust/C telemetry, Windows (`ETW-Ti`/`AMSI`) + macOS 26 Tahoe+ (`TCC`/`EndpointSecurity`/`eslogger`/MDM) + Linux (`eBPF`/`Tetragon`/`auditd`) |
| **Track B** | [White-Box AppSec and Code Audit](specializations/track-b-whitebox-appsec-and-code-audit.md) | `MB` | Architectural threat modeling, sink-to-source variant analysis, `Semgrep`/`CodeQL` (`DataFlow::ConfigSig`), `Joern`, `.NET`/Java/Electron (`ElectroNG`) auditing, comment-stripped local-LLM triage paired with deterministic SAST |
| **Track C** | [VR, Binary Exploitation and RE](specializations/track-c-vr-binary-exploitation-and-re.md) | `MC` | `x86_64`/`ARM64` reverse engineering (`Ghidra 12.x`/`pwndbg` `GDB`/`LLDB`), `Safe-Linking`, `Intel CET`/`ARM64 PAC & MTE`, `AFL++`/`LibAFL` coverage-guided fuzzing, crash triage, and `CVD`/`GHSA` research |
| **Track D** | [Cloud, Hybrid and AI Research](specializations/track-d-cloud-hybrid-and-ai-research.md) | `MD` | Advanced research above Phase 5: cross-tenant AWS/Entra/GCP internals, K8s admission TOCTOU/`runc`/`eBPF` vs `gVisor`/`Kata` runtime escapes, `MITRE ATLAS v2026.11+` adversarial ML, and frontier MCP (`RFC 8707`/rug-pull)/`GGUF`/Jinja 0-day VR |
| **Track E** | [Mobile, Wireless and Hardware/IoT](specializations/track-e-mobile-hardware-and-iot.md) | `ME` | `OWASP MASVS v2.1.0`/`MASWE`/`MASTG` (Android/iOS), `Frida` instrumentation, Enterprise Wireless (`WPA2/WPA3-Enterprise 802.1X`, `EAP-TLS` + `PMF`, `mac80211_hwsim`), `UART`/`JTAG`/`SWD`/`SPI`, and `Binwalk v3`/`EMBA`/`QEMU`/`Ghidra 12.x` firmware RE |

### Curated 2027 Resources

| Resource | Purpose |
|---|---|
| [Free TryHackMe Practice Checklist](resources/tryhackme-rooms.md) | Deduplicated `[ ]` checklist of **472 verified free rooms** + High-ROI Core Sprint mapped to Phases 0-6, with **12 subscriber-only legacy rooms** cleanly isolated |
| [2027 Offensive Tools Directory](resources/tools-directory.md) | Actively maintained 2027 offensive arsenal mapped to Phases 0-6 and Tracks A-E (`NetExec`, `Legba`, `testssl.sh`, `BloodHound CE`, `Caido`, `ProjectDiscovery`, `PyRIT`, and more) |
| [2027 Certification and ROI Matrix](resources/certifications.md) | Verified 2026-2027 exam formats, transparent pricing, hands-on vs HR compliance separation, and budget-aware progression |
| [Community Channels and Literature](resources/community-channels.md) | Essential books, MultiHAT Research Notebooks & Blogs, Tier-1 vulnerability research blogs, podcasts, and English + optional `[Arabic]` educator channels |

---

## What Defines the 2027 Edition

- **Current Standards and Taxonomies:** Replaces outdated 2021 checklists with **`OWASP Top 10:2025`** (including SSRF merged into `A01`, `A03` Software Supply Chain Failures, and `A10` Mishandling of Exceptional Conditions), **`OWASP API Security Top 10 (2023)`**, **`OWASP WSTG v4.2`** (with `v5.0` structural awareness), **`OWASP LLM Top 10 (2025)`** (`LLM01`-`LLM10`), **`OWASP Agentic Top 10 (2026)`** (`ASI01`-`ASI10`), **`OWASP MASVS v2.1.0` + `MASWE` + `MASTG`**, **`MITRE ATT&CK v20`** (`Stealth` `TA0005` / `Defense Impairment` `TA0112`, `Detection Strategies & Analytics`), **`MITRE ATLAS` (`v2026.11+`)**, **`CVSS v4.0`**, and **NIST Post-Quantum Cryptography (`FIPS 203`/`204`/`205`, hybrid TLS 1.3 `X25519MLKEM768`)**.
- **2027 Enterprise Active Directory and Cross-OS Reality:** Covers Windows Server 2025 hardened defaults (default inbound/outbound SMB signing, default DC LDAP signing, Credential Guard VBS, LSA `RunAsPPL`, Windows LAPS), Microsoft's 3-phase NTLM deprecation (`IAKerb`, `Local KDC`, Kerberos-only tradecraft), `dMSA` (`BadSuccessor` / `CVE-2025-53779`), AD CS `ESC1`-`ESC17`, `BloodHound CE` v8.0+ OpenGraph, plus Linux AD (`SSSD`/keytabs) and macOS/Linux endpoint credential stores.
- **Safe AI-Assisted Security Operations:** Teaches both offensive auditing of enterprise LLM/RAG/MCP pipelines (`promptfoo`, `garak`, `PyRIT`) and strict client NDA, prompt-injection defense, and secret-redaction rules when operators use AI tooling during engagements.
- **Built-In Accessibility Without Watering Down Depth:** Gives Day-1 learners on 8GB or Apple Silicon ARM64 machines a viable modular lab path instead of assuming 64GB `Proxmox VE 9.3` + `Wazuh 4.14+` homelabs upfront.

---

## 2027 Certification and Lab Snapshot

Pair hands-on practice from our **[Free TryHackMe Practice Checklist](resources/tryhackme-rooms.md)** and PortSwigger Web Security Academy (\$0 training) with realistic credential planning from the **[2027 Certification and ROI Matrix](resources/certifications.md)**:

| Tier | Hands-On Operator Credentials (High Signal) | HR / Compliance Checkboxes (Context Only) |
|---|---|---|
| **Entry & Foundational** | `TryHackMe PT1` (48h Web/Network/AD + Report, \$349), `TCM PJPT` (\$249), `INE eJPT` (~\$249), `PortSwigger BSCP` (\$99 exam + \$499/yr Burp Pro; training free) | `ISC2 CC` (\$199 + \$50/yr AMF; free enrollment ended May 20, 2026), `CompTIA Security+`, `CompTIA PenTest+` |
| **Professional Operator** | `HTB CPTS` (\$210 voucher + path), `HTB CWES` (formerly `CBBH`, \$210 voucher), `TCM PNPT` (\$499 incl. training + debrief), `OffSec OSCP/OSCP+` (\$1,749 CCB / \$2,749 Learn One; `100-500` scaled, `400` pass, Assumed Compromise AD), `Altered Security CRTP/CARTP` | `EC-Council CEH` (\$1,199-\$1,699 HR/DoD 8140 filter only), `GIAC GCIH` |
| **Expert & Specialized** | `OffSec OSCE3` (`OSEP` + `OSWE` + `OSED`; replaces retired `OSCE`), `OffSec OSAI/OSAI+` (`AI-300`), `HTB CAPE` (\$350 voucher), `HTB CWEE` (\$350 voucher), `Zero-Point CRTO` (24h/7d, `85/100` OPSEC rubric) | `ISC2 CISSP`, `GIAC GXPN/GPEN` |

> **Looking for broader cybersecurity career maps?** Check out **[Awesome Cybersecurity Paths](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths)** for 35 distinct role roadmaps across Offensive, Defensive, and GRC, 100+ tools, certification tracks, and 10 enterprise architectures.

---
<a id="companion-ecosystem"></a><a id="flagship-ecosystem"></a><a id="Support-the-Open-Source-Ecosystem"></a>
## Support the Open-Source Ecosystem

If you find this roadmap or our companion resources helpful, please consider starring the repositories on GitHub. Your support increases visibility, helps more aspiring security professionals discover free high-quality education, and keeps these community projects thriving:

### [The BlackHAT Roadmap 2027](https://github.com/SagarBiswas-MultiHAT/The-BlackHAT-roadmap)
[![Stars](https://img.shields.io/github/stars/SagarBiswas-MultiHAT/The-BlackHAT-roadmap?style=flat-square&color=gold&label=⭐%20Stars)](https://github.com/SagarBiswas-MultiHAT/The-BlackHAT-roadmap)
[![Forks](https://img.shields.io/github/forks/SagarBiswas-MultiHAT/The-BlackHAT-roadmap?style=flat-square&color=blue&label=🍴%20Forks)](https://github.com/SagarBiswas-MultiHAT/The-BlackHAT-roadmap/network/members)

**The complete hacking & penetration testing roadmap from beginner to elite.**
* **Massive Technical Scope**: 44,982 lines of rigorous technical documentation accompanied by 150+ visual diagrams covering attack chains, systems architecture, and exploitation flows.
* **Specialized Offensive Operations**: In-depth coverage of OPSEC survival, web security, Active Directory dominance, binary exploitation, EDR evasion mechanisms, and 0-day vulnerability research.
* **Arsenal & Payloads**: 300+ cataloged tools, 200+ MITRE ATT&CK techniques, custom weaponized C & Rust payloads, and modern AI security resources.
* **Learning Assets**: Hands-on lab setup guides, curated books, top courses, technical blogs, and CTF/practice platform recommendations.

**[Access The BlackHAT Roadmap 2027](https://github.com/SagarBiswas-MultiHAT/The-BlackHAT-roadmap)**

---

### [Awesome Cybersecurity Paths](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths)
[![Stars](https://img.shields.io/github/stars/SagarBiswas-MultiHAT/awesome-cybersecurity-paths?style=flat-square&color=gold&label=⭐%20Stars)](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths)
[![Forks](https://img.shields.io/github/forks/SagarBiswas-MultiHAT/awesome-cybersecurity-paths?style=flat-square&color=blue&label=🍴%20Forks)](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths/network/members)

**A comprehensive cybersecurity career roadmap and handbook.**
* **35 Industry Roles**: Comprehensive role breakdowns and skill profiles across Offensive Security, Defensive Operations (SOC Analyst, Incident Responder, Threat Hunter), and Governance, Risk & Compliance (GRC).
* **Tool & Skill Matrix**: 100+ industry tools mapped directly to job expectations, daily responsibilities, and technical proficiencies.
* **Certification Milestones**: Tailored credential tracks guiding learners from entry-level foundational certs to specialized professional credentials.
* **Enterprise Architectures**: 10 real-world cybersecurity architecture blueprints showing enterprise defense and operational workflows.

**[Access Awesome Cybersecurity Paths](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-paths)**

---

### [Awesome Cybersecurity Books](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-books)
[![Stars](https://img.shields.io/github/stars/SagarBiswas-MultiHAT/awesome-cybersecurity-books?style=flat-square&color=gold&label=⭐%20Stars)](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-books)
[![Forks](https://img.shields.io/github/forks/SagarBiswas-MultiHAT/awesome-cybersecurity-books?style=flat-square&color=blue&label=🍴%20Forks)](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-books/network/members)

**A curated collection of 70+ free cybersecurity books organized by domain and difficulty.**
* **Difficulty Progression**: Structured learning tracks organized from Beginner to Intermediate to Advanced to build knowledge step by step.
* **Comprehensive Domains**: Curated titles covering ethical hacking, penetration testing, exploit development, malware analysis, reverse engineering, web security, and mobile security.
* **Zero Paywall**: 100% free, community-maintained collection ensuring high-quality security literature is accessible without paywalls or subscriptions.

**[Access Awesome Cybersecurity Books](https://github.com/SagarBiswas-MultiHAT/awesome-cybersecurity-books)**

---

### [Research Notebooks & Field Manuals](https://sagarbiswas-multihat.github.io/notebooks/)

**Curated technical notebooks and field manuals with an interactive in-browser reader.**
* **Interactive In-Browser Reader**: Over 32 modular notebooks, field manuals, and study vaults equipped with dark-mode reading and code demonstrations.
* **Core Cybersecurity & OSINT**: Handbooks including Google Dorks: The Complete Handbook, Understanding Phishing, and strategic career path guides.
* **Networking & Infrastructure**: Technical field manuals detailing computer networking fundamentals, DNS architecture, and network protocols.
* **Programming for Security**: Complete practical tracks for Python in cybersecurity, Bash automation, C/C++ data structures, and web technologies.

**[Access Research Notebooks & Field Manuals](https://sagarbiswas-multihat.github.io/notebooks/)**

---
<a id="support-multihat-open-source"></a>
## Support MultiHAT Open-Source

If you find this project useful in your workflow, development, or security research, consider supporting **SagarBiswas-MultiHAT** in its ongoing maintenance and future updates (supports both One-Time and Monthly backing):

[![Support on Polar.sh](https://img.shields.io/badge/Support%20on-Polar.sh-0062FF?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://buy.polar.sh/polar_cl_I7DT5UQNUs1Qjb4VrFYOiRA2nkb3RVVUJCnjr3o5SGK)
&nbsp;
[![Portfolio](https://img.shields.io/badge/Portfolio-sagarbiswas.multihat.dev-2563EB?style=for-the-badge&logo=todoist&logoColor=white)](https://sagarbiswas.multihat.dev/)
&nbsp;
[![Agency](https://img.shields.io/badge/Agency-multihat.dev-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://multihat.dev)

---

## Contributing and Community

Contributions make this roadmap stronger for learners worldwide. All core documentation and pull requests follow our unified technical English standard and active-tooling policy:

- Read our **[CONTRIBUTING.md](CONTRIBUTING.md)** guide before submitting changes.
- Track curriculum editions, structural updates, and resource audits in **[CHANGELOG.md](CHANGELOG.md)**.
- Suggest an active tool or lab via **[Resource Suggestion Template](.github/ISSUE_TEMPLATE/resource-suggestion.md)**.
- Report dead or newly paywalled links via **[Broken Link Report Template](.github/ISSUE_TEMPLATE/broken-link-report.md)**.
- Report unattributed copies via **[Attribution Report Template](.github/ISSUE_TEMPLATE/attribution-report.md)**.

---

## Attribution and Content Integrity

This repository is the canonical source for the **SagarBiswas-MultiHAT Penetration Testing Roadmap**. If you quote, mirror, translate, or adapt any part of it, preserve the author credit, link back to this repository, identify your changes, and keep the work under the [CC BY-SA 4.0 License](LICENSE).

Please use the repository's [citation metadata](CITATION.cff) when referencing this roadmap in an article, course, video, or project. If you find an unattributed copy or a copy with altered attribution, open an issue using the [Attribution Report Template](.github/ISSUE_TEMPLATE/attribution-report.md) with the URL and the affected files so the original source can be documented.

**Suggested attribution:**
> Sagar Biswas, *Penetration Testing Roadmap*, SagarBiswas-MultiHAT, 2027. https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap

---

<div align="right">

*Maintained by [@SagarBiswas-MultiHAT](https://github.com/SagarBiswas-MultiHAT) and the global InfoSec community under the [CC BY-SA 4.0 License](LICENSE).*

</div>
