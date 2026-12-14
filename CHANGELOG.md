# Changelog

[Back to Main README](README.md) | [Master Roadmap](master-roadmap.md) | [Contributing](CONTRIBUTING.md) | [472 Free Labs](resources/tryhackme-rooms.md) | [Tools Directory](resources/tools-directory.md)

All notable changes to the **Penetration Testing Roadmap** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Starting with `2026.1`, this repository uses Edition/Calendar Versioning (`YYYY.N`, synchronized with [CITATION.cff](CITATION.cff)) after transitioning from Semantic Versioning (`1.0.0`, `2.0.0`).

---

## Release Overview

| Version | Release Date | Milestone Summary |
|---|---|---|
| **`2027.1`** | `2026-12-14` | **2027 Edition Architectural Relaunch:** Unified Phases 0-6 (`~1,150h`, Gates `G0`-`G6`), Year 2+ Tracks A-E (`MA`-`ME`), 99 diagrams, tiered lab blueprint, audited 472 free rooms, full CC BY-SA 4.0 license text, and hardened CI link checking |
| **`2026.1`** | `2026-11-10` | **Ecosystem, Attribution & Sustainability:** Companion MultiHAT ecosystem showcase, `CITATION.cff`, Attribution Report template, and Polar.sh sponsorship configuration |
| **`2.0.0`** | `2026-07-22` | **Modular Repository Restructure:** Canonical `penetration-testing-roadmap` naming, dedicated `roadmaps/` and `resources/` directories, contributor guidelines, and automated weekly `lychee` link checks |
| **`1.0.0`** | `2025-12-07` | **Initial Public Release:** Foundational penetration testing roadmap in `README.md`, 27 weekly/topic `Subpages/`, lab recommendations, and InfoSec community channels |

---

## [Unreleased]

- Ongoing maintenance of active 2027 tool links, certification pricing updates, and free-tier TryHackMe room status audits.

---

## [2027.1] - 2026-12-14

### Added

- **Unified Master Syllabus & Gatekeeper Framework:**
  - Added [master-roadmap.md](master-roadmap.md) defining a single linear Year 1 Core Curriculum (**Phases 0-6**, `~1,150h`, Competency Gates `G0`-`G6`), five Year 2+ Elite Specializations (**Tracks A-E**, Mastery Capstones `MA`-`ME`), a 2027 Canonical Standards Matrix, a Specialization Decision Tree, and dual-track pairings.
- **Year 1 Core Curriculum Handbooks (`phases/`):**
  - [Phase 0: Foundations, Networking, Crypto and OS Internals](phases/phase-0-foundations-and-internals.md) (`Gate G0`): Day-1 workstation isolation, 8GB/ARM64 workflow, TCP/IP, DNS, HTTP/1-3, TLS 1.3, `JA4+`, NIST Post-Quantum Cryptography (`FIPS 203`/`204`/`205`, hybrid TLS 1.3 `X25519MLKEM768`), and Linux/Windows internals.
  - [Phase 1: Offensive Programming](phases/phase-1-offensive-programming.md) (`Gate G1`): 3-tier fluency model separating Write Fluently (Python 3, Bash, PowerShell), Read/Query (JavaScript/TypeScript, SQL), and Conceptual/Compile Bridge (C memory model, compiling Go/Rust tools).
  - [Phase 2: Methodology, Threat Modeling, Recon and ASM](phases/phase-2-methodology-and-recon.md) (`Gate G2`): PTES, `OWASP WSTG v4.2`/`v5.0`, `NIST SP 800-115`, `MITRE ATT&CK v20` (`Stealth` `TA0005`, `Defense Impairment` `TA0112`), offensive threat modeling, `ProjectDiscovery` ASM pipeline, and safe AI-assisted recon under client NDA rules.
  - [Phase 3: Modern Web, API, Identity and Thick-Client Exploitation](phases/phase-3-web-and-api-exploitation.md) (`Gate G3`): `OWASP Top 10:2025`, `OWASP API Security Top 10 (2023)`, JWT/OAuth/OIDC/SAML, FIDO2/Passkey downgrade and recovery flaws, HTTP/2 request smuggling, single-packet race conditions, web cache poisoning/deception, Electron (`ElectroNG`), and Burp Suite / Caido workflows.
  - [Phase 4: Network, Cross-OS PrivEsc and 2027 Enterprise Active Directory](phases/phase-4-network-privesc-and-ad.md) (`Gate G4`): `Ligolo-ng` pivoting, cross-OS PrivEsc (Linux, Windows, `SSSD`/keytabs, developer credential stores), Windows Server 2025 hardened defaults (default SMB/LDAP signing, Credential Guard VBS, LSA `RunAsPPL`, Windows LAPS), 3-phase NTLM deprecation (`IAKerb`, `Local KDC`), `dMSA` (`CVE-2025-53779`), AD CS `ESC1`-`ESC17`, SCCM, and `BloodHound CE` v8+.
  - [Phase 5: Cloud, Containers, CI/CD and Agentic AI Security](phases/phase-5-cloud-containers-cicd-and-ai.md) (`Gate G5`): Multi-cloud AWS/Azure Entra ID/GCP identity pivoting, Docker/Kubernetes security, GitHub Actions/GitLab CI Poisoned Pipeline Execution (`zizmor`), `OWASP LLM Top 10 (2025)`, `OWASP Agentic Top 10 (2026)`, `MITRE ATLAS v2026.11+`, RAG poisoning, and MCP testing (`promptfoo`, `garak`, `PyRIT`).
  - [Phase 6: Legal Governance, Safe AI Workflows, CVSS v4.0 Reporting and Portfolio](phases/phase-6-reporting-compliance-and-portfolio.md) (`Gate G6`): RoE/SoW governance, safe AI-assisted reporting and NDA redaction, `CVSS v4.0` scoring, `SysReptor` (`reptor`), `age` encrypted delivery, pre-closure artifact cleanup, and Proof-of-Work portfolio engineering.
- **Year 2+ Elite Specializations (`specializations/`):**
  - [Track A: Red Teaming, Identity Ops and Cross-OS Evasion](specializations/track-a-red-teaming-and-evasion.md) (`Capstone MA`): `TIBER-EU`/`MITRE ATT&CK v20` adversary emulation, tiered C2 (`Sliver`, `Mythic`, `AdaptixC2`), and Windows (`ETW-Ti`/`AMSI`), macOS 26 Tahoe+ (`TCC`/`EndpointSecurity`/`eslogger`), and Linux (`eBPF`/`Tetragon`/`auditd`) detection engineering.
  - [Track B: White-Box AppSec and Source Code Auditing](specializations/track-b-whitebox-appsec-and-code-audit.md) (`Capstone MB`): Sink-to-source variant analysis with `Semgrep`, `CodeQL` (`DataFlow::ConfigSig`), `Joern`, and `.NET`/Java/Electron (`ElectroNG`) source auditing.
  - [Track C: Vulnerability Research, Binary Exploitation and Reverse Engineering](specializations/track-c-vr-binary-exploitation-and-re.md) (`Capstone MC`): `x86_64` and `ARM64` reverse engineering (`Ghidra 12.x`, `pwndbg`), `Safe-Linking`, `Intel CET`, `ARM64 PAC & MTE`, `AFL++`/`LibAFL` fuzzing, and `CVD`/`GHSA` disclosure.
  - [Track D: Cloud Control-Plane, Hybrid Identity and Agentic AI Research](specializations/track-d-cloud-hybrid-and-ai-research.md) (`Capstone MD`): Cross-tenant AWS/Entra/GCP internals, Kubernetes runtime boundaries (`runc` vs `gVisor`/`Kata`), and frontier MCP (`RFC 8707`)/`GGUF`/inference parser 0-day research.
  - [Track E: Mobile, Enterprise Wireless and Hardware/IoT Security](specializations/track-e-mobile-hardware-and-iot.md) (`Capstone ME`): `OWASP MASVS v2.1.0`/`MASWE`/`MASTG` mobile testing with `Frida`, `WPA2/WPA3-Enterprise 802.1X` (`mac80211_hwsim`), `UART`/`JTAG`/`SWD`/`SPI` hardware debugging, and `Binwalk v3`/`EMBA`/`QEMU` firmware analysis.
- **Operational Guides (`guides/`):**
  - Added [Home Lab Blueprint](guides/home-lab-blueprint.md) covering three hardware tiers: Tier 1 (8GB laptop or Apple Silicon ARM64 Mac), Tier 2 (16GB modular VLAN profiles), and Tier 3 (32-64GB+ `Proxmox VE 9.3` + `GOAD` + `Ollama`/MCP + `Wazuh 4.14+` SOC).
  - Added [Study Schedule](guides/study-schedule.md) with `12-15h`, `25h`, and `40h/week` pacing frameworks across the `~1,150h` Core Curriculum.
- **Visual Architecture Diagrams (`assets/diagrams/`):**
  - Added **99 rendered PNG diagrams** organized across 21 per-document folders covering the entire curriculum, lab topology, operational workflows, and resource matrices.
- **Release Tracking:**
  - Added this `CHANGELOG.md` documenting repository history from `1.0.0` through `2027.1`.

### Changed

- **Main Entry Point ([README.md](README.md)):** Rebuilt around the 2027 Edition with a Day-1 Start Here sequence, Elite Learning System (80/20 Execution Split, 45-Minute Struggle Timer, Blue-Team Telemetry Loop), unified curriculum tables, 2027 Certification Snapshot, and Mobile Reading Guide.
- **Free Practice Checklist ([resources/tryhackme-rooms.md](resources/tryhackme-rooms.md)):** Audited 537 legacy links down to **472 verified free TryHackMe rooms** mapped to Phases 0-6, added a ~40-room High-ROI Core Sprint and 2027 Free-Tier Gap Map, and isolated 12 confirmed subscriber-only legacy rooms into a separate appendix.
- **Offensive Tools Directory ([resources/tools-directory.md](resources/tools-directory.md)):** Rebuilt with live-verified active 2027 repositories mapped by phase and track (`NetExec`, `Legba`, `testssl.sh`, `BloodHound CE`, `Caido`, `ProjectDiscovery`, `PyRIT`, `SysReptor`, and more) plus a dedicated table for deprecated, archived, and migrated tool replacements.
- **Certification & ROI Matrix ([resources/certifications.md](resources/certifications.md)):** Updated 2026-2027 exam formats and transparent pricing (including `OSCP/OSCP+` equated `100-500` scaled scoring, `HTB CPTS`/`CWES`/`CAPE`/`CWEE`, `TryHackMe PT1`, `TCM PJPT`/`PNPT`, `PortSwigger BSCP`, `OffSec OSCE3`/`OSAI`) separating hands-on credentials from HR compliance checkboxes.
- **Community Channels & Literature ([resources/community-channels.md](resources/community-channels.md)):** Reorganized into phase-mapped technical books, MultiHAT research notebooks and blogs, Tier-1 vulnerability research feeds, podcasts, and English plus clearly tagged optional `[Arabic]` educator channels.
- **Contributor Standards & Templates ([CONTRIBUTING.md](CONTRIBUTING.md), `.github/ISSUE_TEMPLATE/`):** Standardized lowercase `kebab-case` naming, English-primary documentation policy, active-tooling requirements, `lychee` CI compliance rules, and updated all three issue templates (`resource-suggestion.md`, `broken-link-report.md`, `attribution-report.md`).
- **Citation & License Metadata ([CITATION.cff](CITATION.cff), [LICENSE](LICENSE)):** Updated `CITATION.cff` to version `2027.1` with expanded abstract, website, and domain keywords; replaced the short `LICENSE` summary with the full canonical **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** legal text.

### Security

- **Hardened Link-Check CI Workflow ([.github/workflows/link-check.yml](.github/workflows/link-check.yml)):** Restricted workflow defaults to `permissions: {}` with job-scoped `contents: read` and `issues: write`, set `persist-credentials: false` on checkout, added `concurrency` cancellation and `timeout-minutes: 20`, enabled `#anchor` fragment validation (`--include-fragments`) and private/example exclusions (`--exclude-all-private`), passed `GITHUB_TOKEN` to `lychee`, and guarded issue creation on report file existence.
- **Engagement & AI Data Governance:** Added explicit Legal/Ethical Authorization and Client NDA / AI Data Hygiene disclaimers in [README.md](README.md), [Phase 2](phases/phase-2-methodology-and-recon.md), and [Phase 6](phases/phase-6-reporting-compliance-and-portfolio.md).

### Removed

- Removed legacy fragmented roadmaps (`roadmaps/roadmap-1-foundations.md`, `roadmaps/roadmap-2-practical-labs.md`, `roadmaps/roadmap-3-goals-tasks.md`) superseded by [master-roadmap.md](master-roadmap.md) and `phases/`.
- Removed all 27 legacy `Subpages/` weekly and topic files (`Subpages/Topics *.md`, `Subpages/Week *.md`), consolidated into the unified Phases 0-6 curriculum and [guides/study-schedule.md](guides/study-schedule.md).

### Fixed

- Removed 55 duplicate or alias room links, repaired 2 malformed double-bracket links, reset 54 pre-checked personal `[x]` checkboxes to `[ ]`, corrected mislabeled titles/slugs, and fixed a mangled `(\$0)` currency string in [resources/tryhackme-rooms.md](resources/tryhackme-rooms.md).
- Fixed the diagram image reference in [CONTRIBUTING.md](CONTRIBUTING.md) to point to the rendered PNG (`assets/diagrams/CONTRIBUTING.md/Diagram_1_Contribution_Guidelines.png`).

---

## [2026.1] - 2026-11-10

### Added

- Added official Polar.sh funding configuration (`.github/FUNDING.yml`), sponsor badges, portfolio/agency links, and a dedicated **Support MultiHAT Open-Source** section in [README.md](README.md).
- Added [CITATION.cff](CITATION.cff) (`v2026.1`), an **Attribution and Content Integrity** section in [README.md](README.md), and the [Attribution Report Template](.github/ISSUE_TEMPLATE/attribution-report.md) for content and license protection.
- Added the **Support the Open-Source Ecosystem** companion showcase in [README.md](README.md) highlighting *The BlackHAT Roadmap 2027*, *Awesome Cybersecurity Paths*, *Awesome Cybersecurity Books*, and *Research Notebooks & Field Manuals*.

### Changed

- Cross-linked 35-role cybersecurity career pathways inside [resources/certifications.md](resources/certifications.md) and the legacy foundations roadmap.
- Integrated MultiHAT Research Notebooks, Field Manuals, and technical blogs into [resources/community-channels.md](resources/community-channels.md).

### Fixed

- Cleaned up UTF-8 character encoding artifacts in [resources/tryhackme-rooms.md](resources/tryhackme-rooms.md).
- Fixed a broken relative navigation path in the legacy `roadmaps/roadmap-1-foundations.md`.

---

## [2.0.0] - 2026-07-22

### Added

- Split core reference lists into dedicated `resources/` files (`certifications.md`, `community-channels.md`, `tools-directory.md`, `tryhackme-rooms.md`) and structured multi-track legacy `roadmaps/` (`roadmap-1-foundations.md`, `roadmap-2-practical-labs.md`, `roadmap-3-goals-tasks.md`).
- Added [CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE) (`CC BY-SA 4.0`), issue templates ([broken-link-report.md](.github/ISSUE_TEMPLATE/broken-link-report.md), [resource-suggestion.md](.github/ISSUE_TEMPLATE/resource-suggestion.md)), and the weekly automated `lychee` link-check workflow ([.github/workflows/link-check.yml](.github/workflows/link-check.yml)).

### Changed

- Updated repository links and internal references to the canonical `penetration-testing-roadmap` repository name.
- Refactored the monolithic `README.md` into a streamlined navigation hub pointing to modular roadmaps and resource directories.

### Removed

- Removed the Star History chart from [README.md](README.md).
- Deleted the leftover `Subpages/main.py` scratch script.

---

## [1.0.0] - 2025-12-07

### Added

- Initial public release of the Penetration Testing Roadmap in [README.md](README.md) with a structured Table of Contents, phased learning progression, and additional lab suggestions.
- Uploaded 27 weekly and topic-level `Subpages/` markdown guides covering Pre-Security, Beginner, Intermediate, and Advanced milestones (Weeks 1-60).
- Added initial InfoSec community links including Discord servers, Reddit communities, and curated learning references.
