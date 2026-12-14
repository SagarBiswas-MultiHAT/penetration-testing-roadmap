# Master Penetration Testing Roadmap and Syllabus (2027 Edition)

[Back to Main README](README.md) | [Home Lab Blueprint](guides/home-lab-blueprint.md) | [Study Schedule](guides/study-schedule.md) | [Tools Directory](resources/tools-directory.md) | [472 Free Labs](resources/tryhackme-rooms.md) | [Certifications](resources/certifications.md) | [Community Channels](resources/community-channels.md)

> **The complete Zero-to-Elite architectural syllabus:** One linear Year 1 foundation-to-commercial track (**Phases 0-6**, `~1,150h`, gated by Competency Gates **`G0`-`G6`**) followed by five Year 2+ specialization tracks (**Tracks A-E**, gated by Mastery Capstones **`MA`-`ME`**).

---

## Table of Contents

- [Architectural Philosophy and Target Operator Profile](#architectural-philosophy-and-target-operator-profile)
- [2027 Canonical Standards and Threat Frameworks Matrix](#2027-canonical-standards-and-threat-frameworks-matrix)
- [Master Progression Pipeline](#master-progression-pipeline)
- [Core Curriculum Syllabus (Year 1: Phases 0-6)](#core-curriculum-syllabus-year-1-phases-0-6)
- [Competency Gatekeeper Matrix (G0-G6 and MA-ME)](#competency-gatekeeper-matrix-g0-g6-and-ma-me)
- [Year 2+ Elite Specializations (Tracks A-E)](#year-2-elite-specializations-tracks-a-e)
- [Specialization Decision Tree and Dual-Track Pairings](#specialization-decision-tree-and-dual-track-pairings)
- [Cross-Cutting Guides and Next Step](#cross-cutting-guides-and-next-step)

---

## Architectural Philosophy and Target Operator Profile

Modern security teams do not hire tool runners who memorize flags from outdated 2021 checklists. By **Gate `G6`** (end of Year 1 core progression), a graduate of this curriculum can execute an authorized end-to-end commercial penetration test across external attack surfaces, modern web/API/identity stacks, hardened Windows Server 2025 Active Directory and Linux endpoints, multi-cloud and Kubernetes environments, and LLM/Agentic applications, then deliver a `CVSS v4.0` report ready for both executive leadership and software engineers.

By **Mastery Capstones `MA`-`ME`** (Year 2+), operators develop deep specialist authority in adversary emulation, white-box 0-day auditing, binary exploitation and fuzzing, cloud control-plane and AI vulnerability research, or mobile, enterprise wireless, and hardware/IoT security.

### Core Design Principles

1. **Zero Hidden Prerequisites:** Phase 0 teaches Day-1 workstation hygiene, networking, cryptography, and OS internals before any offensive tooling. Phase 1 teaches scripting *before* Phase 2 reconnaissance and Phase 3 web exploitation.
2. **Non-Negotiable Language Policy:** Clear, globally accessible technical English is used across all handbooks, guides, templates, and Mermaid diagrams. Curated Arabic educator channels from the original repository are preserved exclusively in a clearly labeled optional subsection inside [Community Channels](resources/community-channels.md).
3. **Hardware Accessibility Without Compromise:** Learners do not need a 64GB server rack on Day 1. The [Home Lab Blueprint](guides/home-lab-blueprint.md) defines three validated deployment tiers:
   - **Tier 1 (8GB Budget Laptop or Apple Silicon ARM64 Mac):** Lightweight Linux VM/containers, browser/cloud labs, and modular single-target snapshots (avoiding native x86_64 Windows Server bottlenecks).
   - **Tier 2 (16GB Modular Laptop):** Host-isolated VLANs running one target profile at a time (DMZ Web/API containers for Phase 3, `GOAD-Light` for Phase 4, local quantized `Ollama`/MCP lab for Phase 5).
   - **Tier 3 (32-64GB+ Proxmox VE `9.3` / Workstation Host):** Full simultaneous segmented range with `Kali`/`Exegol`, DMZ Web/CI, Server 2025 AD + AD CS, `Ollama`/RAG/MCP, and **`Wazuh 4.14+`**/`Sysmon` SOC telemetry.
4. **Dual-Perspective Verification:** Every phase pairs offensive methodology with Blue-Team telemetry and OPSEC awareness so operators understand what defenders see at every layer.

<div align="center">
<table><tr><td>

<img src="assets/diagrams/master-roadmap.md/Diagram_1_Core_Design_Principles.png" alt="Core Design Principles" width="1650"/>

</td></tr></table>
</div>

---

## 2027 Canonical Standards and Threat Frameworks Matrix

Every phase and specialization track is anchored to current 2026-2027 industry standards rather than retired 2021 checklists:

| Standard / Taxonomy | Version / Baseline | Primary Mapping | Operational Significance |
|---|---|---|---|
| **`OWASP Top 10:2025`** | 2025 Edition (`A01`-`A10`) | Phase 3 & Track B | Merges SSRF into `A01` Broken Access Control; adds `A03` Software Supply Chain Failures & `A10` Mishandling of Exceptional Conditions |
| **`OWASP API Security Top 10`** | 2023 Edition (`API1`-`API10`) | Phase 3 & Track B | Anchors REST, GraphQL, and gRPC authorization (`BOLA`/`BOPLA`/`BFLA`) and unsafe API consumption audits |
| **`OWASP WSTG`** | `v4.2` (+ `v5.0` structure) | Phase 2 & Phase 3 | Standardized manual web verification methodology and test-case traceability |
| **`OWASP LLM Top 10`** | 2025 Edition (`LLM01`-`LLM10`) | Phase 5 & Track D | Covers prompt injection, data/model poisoning, sensitive disclosure, unbounded consumption, and excessive agency |
| **`OWASP Agentic Top 10`** | 2026 Edition (`ASI01`-`ASI10`) | Phase 5 & Track D | Governs agent goal hijack, MCP tool misuse, identity/privilege abuse, memory poisoning, and inter-agent flaws |
| **`OWASP MAS`** | `MASVS v2.1.0` + `MASWE` + `MASTG` | Track E | Mobile verification controls (including `MASVS-PRIVACY`), weakness IDs, and Android/iOS testing procedures |
| **`MITRE ATT&CK`** | `v20` (`v20.1`, Oct 2026) | Phase 2, Phase 4 & Track A | Splits legacy Defense Evasion into `Stealth` (`TA0005`) and `Defense Impairment` (`TA0112`); replaces Data Sources with `Detection Strategies` & `Analytics` |
| **`MITRE ATLAS`** | `v2026.11+` (`YYYY.MM`, 16 Tactics) | Phase 5 & Track D | Maps adversarial AI, agentic context/memory poisoning, and MCP tool-use attack techniques |
| **`NIST PQC` & Hybrid TLS** | `FIPS 203`/`204`/`205` + `RFC 10024` | Phase 0 | Governs `ML-KEM`, `ML-DSA`, `SLH-DSA`, and hybrid TLS 1.3 `X25519MLKEM768` cryptographic agility audits |
| **`CVSS v4.0`** | `Base` + `Threat` + `Environmental` | Phase 6 & Track E | Commercial vulnerability scoring aligned with `SysReptor` and `RedHatProductSecurity/cvss` automation |

---

## Master Progression Pipeline

<div align="center">
<table><tr><td>

<img src="assets/diagrams/master-roadmap.md/Diagram_2_Master_Progression_Pipeline_Core_and_Specializations.png" alt="Master Progression Pipeline (Core Curriculum and Specializations)" width="1100"/>

</td></tr></table>
</div>

---

<div align="center">
<table><tr><td>

<img src="assets/diagrams/master-roadmap.md/Diagram_3_Master_Progression_Pipeline_Weekly_Cadences_and_Hours.png" alt="Master Progression Pipeline (Weekly Cadences and Hours)" width="2000"/>

</td></tr></table>
</div>

---

## Core Curriculum Syllabus (Year 1: Phases 0-6)

All time budgets below assume the **Recommended Track (`25h/week`)** in [Study Schedule](guides/study-schedule.md); `12-15h/week` and `40h/week` conversions are tabulated directly in that guide.

### Phase 0: Foundations, Networking, Crypto and OS Internals
- **Handbook:** [phases/phase-0-foundations-and-internals.md](phases/phase-0-foundations-and-internals.md) | **Gate:** `G0` | **Budget:** Weeks 1-5 (~125h)
- **Prerequisites:** None (Day-1 entry point).
- **Core Technical Domains:**
  - **Day-1 Safe Starter Workstation:** Host/guest network isolation, VM snapshots, SSH hardening, `tmux`, Git hygiene, Obsidian vault setup, and the **8GB / Apple Silicon ARM64 survival workflow** (containers + browser labs without local x86_64 Windows Server bloat).
  - **Networking and Web Transport:** OSI vs TCP/IP, subnetting, ARP/ICMP, TCP state machine, DNS resolution/DNSSEC, `HTTP/1.1` vs `HTTP/2` multiplexing vs `HTTP/3` (`QUIC`), `Wireshark`/`tcpdump` packet dissection.
  - **Applied Cryptography and Post-Quantum Readiness:** Symmetric vs asymmetric primitives, TLS 1.3 handshake, PKI/X.509 trust chains, certificate pinning, **NIST Post-Quantum Cryptography (`FIPS 203 ML-KEM`, `FIPS 204 ML-DSA`, `FIPS 205 SLH-DSA`)**, hybrid TLS 1.3 key exchange (**`X25519MLKEM768` per `RFC 10024`**), "Harvest Now, Decrypt Later" threat modeling, and cryptographic agility/downgrade auditing (`tlsx`, `testssl.sh`).
  - **Linux and Windows Internals:** ELF vs PE concepts, permissions/ACLs/capabilities, `systemd`, Windows Registry, Services, tokens/SIDs, `LSASS`/SAM/NTDS architecture, and PowerShell/WMI foundations.
- **Blue-Team / Telemetry Focus:** Packet-level network visibility (`JA4+`/TLS fingerprinting, DNS query logs), Linux `auditd` syscall logs, and Windows Security/`Sysmon` baseline process/network telemetry.

### Phase 1: Offensive Programming (3-Tier Fluency Model)
- **Handbook:** [phases/phase-1-offensive-programming.md](phases/phase-1-offensive-programming.md) | **Gate:** `G1` | **Budget:** Weeks 6-10 (~125h)
- **Prerequisites:** `Gate G0`.
- **Core Technical Domains (Explicit 3-Tier Scope to Prevent Burnout):**
  - **Tier 1 - Write Fluently (Required for `Gate G1`):** **Python 3** (sockets, `httpx`/`requests`, `asyncio`, CLI `argparse`, JSON/XML parsing, clean error handling, `uv`/`ruff` hygiene), **Bash** (pipelines, `awk`/`sed`/`jq`, `ShellCheck`, automated recon wrappers), and **PowerShell** (CIM/WMI, `.NET` reflection basics, AD cmdlets).
  - **Tier 2 - Read, Query and Modify (Required for Phase 3):** **JavaScript / TypeScript** (DOM sinks, async fetch, `postMessage`, browser prototype chains) and **SQL** (joins, metadata schemas, prepared statements vs dynamic concatenation).
  - **Tier 3 - Conceptual and Compile Bridge (Deferred Mastery to Tracks A & C):** Stack/heap memory layout and pointers in **C/C++** (enough to read basic PoCs safely) and compiling/auditing existing **Go & Rust** security tools (`go build`, `cargo build`) without requiring custom implant development in Year 1.
- **Blue-Team / Telemetry Focus:** Understanding how script signatures trigger defenses: default `User-Agent` strings (`python-requests`, `curl`), burst request-rate anomalies, PowerShell Script Block Logging (Event ID `4104`), `AMSI` inspection hooks, and process command-line auditing (Event ID `4688` / Sysmon Event ID `1`).

### Phase 2: Methodology, Threat Modeling, Recon and ASM
- **Handbook:** [phases/phase-2-methodology-and-recon.md](phases/phase-2-methodology-and-recon.md) | **Gate:** `G2` | **Budget:** Weeks 11-14 (~100h)
- **Prerequisites:** `Gate G1`.
- **Core Technical Domains:**
  - **Standards and Threat Modeling:** `PTES`, **`OWASP WSTG v4.2`** (with `v5.0` structural modernization awareness), `NIST SP 800-115`, **`MITRE ATT&CK v20`** (`Stealth` `TA0005`, `Defense Impairment` `TA0112`, `Detection Strategies & Analytics`), and **Offensive Threat Modeling** (trust boundaries, data-flow diagrams, state-machine/business-logic abuse analysis, and multi-tenant isolation mapping).
  - **Modern OSINT and Attack Surface Management (ASM):** ASN/RDAP/BGP mapping, Certificate Transparency (`crt.sh`), passive DNS, `gitleaks`/`trufflehog` secret discovery, and active `ProjectDiscovery` pipeline (`subfinder`, `alterx`, `shuffledns`, `dnsx`, `naabu`, `httpx`, `tlsx`, `katana`, `nuclei`, `Interactsh`).
  - **Safe AI-Assisted Recon and Client NDA Governance:** Strict RoE/NDA data boundaries (never feeding client domains, source code, PII, or internal schemas to consumer LLMs), selecting air-gapped local `Ollama` vs zero-data-retention enterprise APIs, automated token redaction, and sandboxing AI summarization workflows against **indirect prompt injection** embedded in scraped target pages or OpenAPI specs.
- **Blue-Team / Telemetry Focus:** External WAF/CDN rate-limit triggers, Certificate Transparency monitoring alerts, honeytoken secret detection, and noisy scanner fingerprints vs low-and-slow targeted probing.

### Phase 3: Modern Web, API, Identity and Thick-Client Exploitation
- **Handbook:** [phases/phase-3-web-and-api-exploitation.md](phases/phase-3-web-and-api-exploitation.md) | **Gate:** `G3` | **Budget:** Weeks 15-24 (~250h)
- **Prerequisites:** `Gate G2`.
- **Core Technical Domains:**
  - **2025-2027 Web and API Taxonomies:** Full manual-first coverage of **`OWASP Top 10:2025`** (`A01` Broken Access Control including merged SSRF, `A02` Security Misconfiguration, `A03` Software Supply Chain Failures, `A06` Insecure Design, `A10` Mishandling of Exceptional Conditions) and **`OWASP API Security Top 10 (2023)`** (`API1` BOLA through `API10` Unsafe Consumption of APIs), plus REST, GraphQL, and gRPC testing.
  - **Client-Side and Server-Side Exploitation:** Salvaged and expanded PortSwigger client/server classes: XSS, CSRF/`SameSite`, CORS, Clickjacking, DOM Clobbering, WebSockets, Prototype Pollution, SQLi/NoSQLi, SSTI, XXE, Deserialization, **HTTP/2 request smuggling (`H2.CL`/`H2.TE`)**, **single-packet race conditions**, and **Web Cache Poisoning / Deception**.
  - **Modern Authentication and Phishing-Resistant MFA Realities:** `JWT`, `OAuth 2.0` / `OIDC`, `SAML`, **FIDO2 / WebAuthn / Passkey downgrade, enrollment, and recovery flaws**, illicit OAuth consent grants, device-code abuse, and Device-Bound Session Credentials (DBSC) limits.
  - **Electron and Desktop Thick-Client Testing:** `ASAR` archive extraction, `contextIsolation` / `nodeIntegration` / `preload.js` IPC XSS-to-RCE chains, custom URI handlers, and `.NET` / Java thick-client decompilation (`ILSpy`, `dnSpyEx`, `jadx`) with proxy hooking.
  - **Tooling:** `Burp Suite` (Community/Pro), `Caido`, `ffuf`, `feroxbuster`, `Param Miner`, `Arjun`, `jwt_tool`, `InQL`, `graphw00f`, `grpcurl`, `ElectroNG`, `Dalfox`, `sqlmap`, `nuclei`, `Legba` (for authorized credential spraying/enum).
- **Blue-Team / Telemetry Focus:** WAF/CDN anomaly detection, OAuth anomalous consent audit logs, impossible-travel/token-replay SIEM rules, and application exception/crash monitoring.

### Phase 4: Network, Cross-OS PrivEsc and 2027 Enterprise Active Directory
- **Handbook:** [phases/phase-4-network-privesc-and-ad.md](phases/phase-4-network-privesc-and-ad.md) | **Gate:** `G4` | **Budget:** Weeks 25-34 (~250h)
- **Prerequisites:** `Gate G3`.
- **Core Technical Domains:**
  - **Network Pivoting and Cross-Platform Privilege Escalation:** Multi-hop tunneling with **`Ligolo-ng`** (TUN interfaces) and `Chisel`, Linux PrivEsc (capabilities, `SUID`, `sudo`, `cron`, kernel/cgroup context), Windows PrivEsc (service/token/scheduled task/DPAPI), **Linux AD integration (`SSSD`/Kerberos keytabs)**, and **macOS/Linux developer credential stores** (`.aws`, `.kube`, SSH agents, Keychain, browser profiles).
  - **Windows Server 2022/2025 Hardened Defaults:** Adapting tradecraft when **inbound/outbound SMB Signing is required by default**, **DC LDAP Signing is enforced by default**, **Credential Guard (VBS) + LSA `RunAsPPL` block naive LSASS dumping**, and **Windows LAPS** rotates local admin credentials.
  - **3-Phase NTLM Deprecation and Kerberos-Only Tradecraft:** Auditing `Microsoft-Windows-NTLM/Operational`, understanding **`IAKerb`** and **`Local KDC`**, and pivoting from dead SMB-to-SMB NTLM relays to Kerberos relay, WebDAV/HTTP coercion nuances, RBCD, Shadow Credentials, and unconstrained/constrained delegation.
  - **2027 AD Escalation Paths:** **`dMSA` (`BadSuccessor` / `CVE-2025-53779`)** & `gMSA`, **AD CS `ESC1`-`ESC17`** + `StrongCertificateBindingEnforcement`, ACL abuse, **SCCM/MECM (`SCCMHunter`)**, `BloodHound CE` v8.0+ OpenGraph (`SharpHound`, `RustHound-CE`, `BloodHound.py`), `NetExec` (`nxc`), `Impacket`, `bloodyAD`, `Certipy`, `Rubeus`, `Krbrelayx`, `Coercer`, and `mitm6`.
- **Blue-Team / Telemetry Focus:** Exact Windows Security & Sysmon mappings (`4624`/`4625`, `4662`, `4768`/`4769`/`4771`, `4886`/`4887`, `5136`/`5137` for `dMSA` attributes, `4688`, Sysmon `1`/`3`/`10`/`11`), Defender for Identity alerts, and `Wazuh` correlation.

### Phase 5: Cloud, Containers, CI/CD and Agentic AI Security
- **Handbook:** [phases/phase-5-cloud-containers-cicd-and-ai.md](phases/phase-5-cloud-containers-cicd-and-ai.md) | **Gate:** `G5` | **Budget:** Weeks 35-42 (~200h)
- **Prerequisites:** `Gate G4`.
- **Core Technical Domains:**
  - **Multi-Cloud and Hybrid Identity Assessments:** **AWS** (IAM policy misconfigurations, role assumption chains, `IMDSv2`, S3/Lambda/Secrets pivoting with `Pacu`/`CloudFox`), **Azure / Microsoft Entra ID** (Hybrid AD Connect sync pivoting, Managed Identities, App Registrations, Conditional Access & Primary Refresh Token [PRT] realities with `ROADtools`/`AzureHound`), and **core GCP** (IAM bindings, Service Account impersonation, Workload Identity Federation basics).
  - **Containers, Kubernetes and CI/CD Supply Chain:** Docker breakout primitives, Kubernetes RBAC/pod/service-account/secrets misconfigurations (`Trivy`, `Kubescape`), and GitHub Actions / GitLab CI Poisoned Pipeline Execution (`PPE`), `zizmor` workflow auditing, OIDC trust abuse, and artifact poisoning.
  - **LLM and Agentic AI Application Testing:** **`OWASP Top 10 for LLM Applications (2025)` (`LLM01`-`LLM10`)** and **`OWASP Top 10 for Agentic Applications (2026)` (`ASI01`-`ASI10`)**, RAG vector database poisoning, **Model Context Protocol (MCP)** server/tool poisoning and excessive agency exploitation, evaluated with `promptfoo`, `garak`, and `PyRIT`.
- **Blue-Team / Telemetry Focus:** AWS `CloudTrail` / GuardDuty, Microsoft Entra Sign-in & Audit Logs, Kubernetes API Audit Logs, CI/CD runner telemetry, and MCP tool-call/RAG retrieval audit trails.

### Phase 6: Legal Governance, Safe AI Workflows, CVSS v4.0 Reporting and Portfolio
- **Handbook:** [phases/phase-6-reporting-compliance-and-portfolio.md](phases/phase-6-reporting-compliance-and-portfolio.md) | **Gate:** `G6` | **Budget:** Weeks 43-46 (~100h)
- **Prerequisites:** `Gate G5`.
- **Core Technical Domains:**
  - **Engagement Governance:** Scoped Rules of Engagement (RoE), Statements of Work (SoW), emergency stop rules, safe VDP / bug bounty legal boundaries.
  - **Safe AI-Assisted Reporting and Client NDA Governance:** Using local `Ollama`/`vLLM` or zero-data-retention enterprise endpoints for report polishing, mandatory redaction of client secrets/PII/tokens prior to formatting, and strict human verification of every finding, PoC, and remediation patch.
  - **Commercial Severity and Reporting:** **`CVSS v4.0`** (`Base`, `Threat`, `Environmental` metrics via `cvss`), root-cause clustering, dual translation (C-suite business impact vs developer-ready patch diffs and reproducible PoCs), and automated reporting pipelines with **`SysReptor`** (`reptor`), `age` encrypted delivery, and Obsidian/Pandoc (`Eisvogel`).
  - **Proof-of-Work Career Engineering:** Sanitized public write-ups, custom open-source security tools, responsible CVE/VDP contributions, and ethical portfolio hygiene (no unverified social-profile links or client-identifying leaks).
- **Blue-Team / OPSEC Hygiene Focus:** Pre-closure artifact cleanup verification (removing test accounts, web shells, scheduled tasks, and uploaded tools), token/PII redaction in report screenshots, encrypted evidence vault handling, and client re-test validation.

---

## Competency Gatekeeper Matrix (G0-G6 and MA-ME)

| Gate ID | Phase / Track | Mandatory Deliverable | Objective Pass Criteria | Lab Hardware Tier |
|---|---|---|---|---|
| **`G0`** | Phase 0 | Annotated packet & OS triage dossier | Correctly dissect a TLS 1.3 + DNS + HTTP capture, verify PQC/cipher posture, and extract Linux/Windows process & permission artifacts | Tier 1+ (8GB / ARM64) |
| **`G1`** | Phase 1 | Custom Python/Bash/PS Recon & Enum CLI | Clean CLI handles timeouts/errors, parses structured JSON/XML, exports valid Markdown/CSV, and demonstrates Tier 2 JS/SQL reading | Tier 1+ (8GB / ARM64) |
| **`G2`** | Phase 2 | ASM Threat Model Dossier + Modular Lab | Produce a complete RoE-compliant threat model + `ProjectDiscovery` ASM inventory and verify an isolated **modular on-demand** lab VLAN | Tier 1+ (Modular on-demand profile) |
| **`G3`** | Phase 3 | Chained Web/API/Auth Exploit Script | Manually chain >= 3 modern flaws (`OWASP 2025` / `API 2023` / OAuth / Race / Electron) via script without auto-exploitation crutches | Tier 1+ (Containerized Web targets) |
| **`G4`** | Phase 4 | Multi-Subnet Enterprise AD + PrivEsc Breach | Pivot via `Ligolo-ng`, bypass/adapt to Server 2025 hardened defaults (`dMSA`/Kerberos/AD CS `ESC1`-`17`), capture Domain Admin + Event ID log map | Tier 2+ (`GOAD-Light` / Cloud lab) |
| **`G5`** | Phase 5 | Hybrid Cloud, K8s/CI-CD & MCP Agent Breach | Chain a CI/CD or Indirect Prompt Injection/MCP flaw into a Cloud IAM/K8s pivot, documenting `CloudTrail`/K8s/MCP audit detections | Tier 2+ (Modular Cloud + `Ollama` MCP) |
| **`G6`** | Phase 6 | Commercial `CVSS v4.0` Report + Public Portfolio | Deliver a `SysReptor` report (Executive + Dev PoC, `CVSS v4.0` vectors, cleanup checklist) + 2 sanitized Proof-of-Work artifacts | Tier 1+ (8GB / ARM64) |
| **`MA`** | Track A | Multi-OS Purple-Team Adversary Emulation & Telemetry Dossier | Execute `TIBER-EU`/`ATT&CK v20` (`Stealth`/`Defense Impairment`) scenario via tiered redirectors + jitter analysis; ship >= 3 tested `Wazuh`/`Sigma`/`Tetragon` rules | Tier 2+ / Cloud Range |
| **`MB`** | Track B | Large-Codebase Variant Analysis & Custom `Semgrep`/`CodeQL` Pack | Confirm >= 3 sink-to-source bugs in a >= 25k LOC web/Electron target, ship custom `Semgrep` YAML + modern `CodeQL DataFlow::ConfigSig` queries, and write invariant patches | Tier 1+ (8GB / ARM64) |
| **`MC`** | Track C | Binary RE, Fuzzing Campaign & Coordinated Advisory Dossier | Recover types in `Ghidra 12.x` + `pwndbg`, run persistent `AFL++`/`LibAFL` + `ASan`/`UBSan` harness, triage minimized crash to root cause, and draft `CVD`/`GHSA` advisory | Tier 1+ (Linux VM) |
| **`MD`** | Track D | Control-Plane / K8s Isolation & Frontier MCP/AI SDK VR Dossier | Audit `kind`/`k3s` webhooks + `runc` vs `gVisor`/`Kata` with `Tetragon`, find/patch MCP (`RFC 8707`/rug-pull) or inference parser bug, verify via `PyRIT`/`promptfoo` & `MITRE ATLAS` | Tier 2+ (Local K8s / Agent Lab) |
| **`ME`** | Track E | Mobile `MASVS v2.1.0`, Firmware RE & `802.1X` Hardening Dossier | Map `MASVS v2.1.0`/`MASWE` + `Frida` hook proof, extract/emulate firmware (`Binwalk v3`/`QEMU`/`Ghidra 12.x`), and audit isolated `mac80211_hwsim` `PEAP` vs `EAP-TLS` + `PMF` | Tier 1+ (+ Optional Lab Hardware) |

---

## Year 2+ Elite Specializations (Tracks A-E)

After clearing **`Gate G6`**, choose **1-2 specialization tracks** aligned to your target senior role:

- **Track A - Red Teaming, Identity Ops and Cross-OS Evasion ([track-a-red-teaming-and-evasion.md](specializations/track-a-red-teaming-and-evasion.md) | Capstone `MA`):** `TIBER-EU` / `MITRE ATT&CK v20` (`Stealth` `TA0005` / `Defense Impairment` `TA0112`, `Detection Strategies & Analytics`) adversary emulation (`CRTO`/`OSEP`/`CAPE` mindset), FIDO2/PRT/OAuth/device-code realities, tiered redirector architecture (`Sliver`, `Mythic`, `AdaptixC2`), custom Go/Rust/C telemetry harnesses, and kernel/user-mode sensors across **Windows (`ETW-Ti`/`AMSI`), macOS 26 Tahoe+ (`TCC`, `EndpointSecurity`, `eslogger`, MDM), and Linux (`eBPF`/`Cilium Tetragon`, `auditd`)**.
- **Track B - White-Box AppSec and Source Code Auditing ([track-b-whitebox-appsec-and-code-audit.md](specializations/track-b-whitebox-appsec-and-code-audit.md) | Capstone `MB`):** Architectural threat modeling, sink-to-source variant analysis across large multi-language codebases, custom `Semgrep` taint YAML and modern **`CodeQL` `DataFlow::ConfigSig` + `TaintTracking::Global`** queries, `Joern` CPG traversal, `.NET`/Java/Electron (`ElectroNG`) thick-client auditing, and comment-stripped air-gapped local-LLM triage anchored strictly to deterministic SAST findings.
- **Track C - Vulnerability Research, Binary Exploitation and Reverse Engineering ([track-c-vr-binary-exploitation-and-re.md](specializations/track-c-vr-binary-exploitation-and-re.md) | Capstone `MC`):** `x86_64` and `ARM64` (`AAPCS64`) reverse engineering (`Ghidra 12.x`, `pwndbg` on `GDB`/`LLDB`, `radare2`/`Rizin`), `glibc ptmalloc2` `Safe-Linking` and Windows Segment Heap internals, modern hardware/compiler mitigations (`Intel CET`, `ARM64 PAC & MTE`, `Full RELRO`, `Clang CFI`), persistent `AFL++` / `LibAFL` + `ASan`/`UBSan` fuzzing, deterministic crash deduplication, and `CVD`/`GHSA` disclosure.
- **Track D - Cloud Control-Plane, Hybrid Identity and Agentic AI Research ([track-d-cloud-hybrid-and-ai-research.md](specializations/track-d-cloud-hybrid-and-ai-research.md) | Capstone `MD`):** Cross-tenant AWS/Entra (`ESTS`/`FOCI`)/GCP federation internals, Kubernetes admission-webhook TOCTOU/CRD/`runc`/`eBPF` boundaries vs `gVisor`/`Kata Containers`, **`MITRE ATLAS` (`v2026.11+`)** adversarial ML, and frontier 0-day research in MCP (`stdio`/`Streamable HTTP`, OAuth `RFC 8707`, post-approval schema rug-pulls) and `GGUF`/Jinja inference parsers.
- **Track E - Mobile, Enterprise Wireless and Hardware/IoT Security ([track-e-mobile-hardware-and-iot.md](specializations/track-e-mobile-hardware-and-iot.md) | Capstone `ME`):** **`OWASP MASVS v2.1.0` + `MASWE` + `MASTG`** (Android/iOS), `Frida` dynamic hooking, **`WPA2/WPA3-Enterprise 802.1X`** (`PEAP` vs `EAP-TLS` MDM CA/`CN`/`SAN` pinning, `PMF`) inside isolated `mac80211_hwsim` labs, `UART`/`JTAG`/`SWD`/`SPI` hardware debugging (`flashrom`, `OpenOCD`), and embedded firmware reverse engineering (`Binwalk v3`, `EMBA`, `QEMU`, `Ghidra 12.x`).

### Strict Scope Boundary: Phase 5 vs Track D

| Dimension | Phase 5 (Core Year 1 Assessment) | Track D (Year 2+ Elite Research) |
|---|---|---|
| **Cloud & Hybrid IAM** | Auditing customer IAM misconfigurations, `IMDSv2`, Entra Hybrid pivot paths, and core GCP Service Account bindings | Researching undocumented cross-tenant cloud APIs, token-broker internals, and subtle IAM federation trust flaws |
| **Containers & K8s** | Auditing privileged pods, exposed kubelets, RBAC misconfigurations, and CI/CD pipeline OIDC flaws | Exploiting container runtime (`runc`/`containerd`), `eBPF` verifier bugs, and Kubernetes control-plane internals |
| **AI & Agentic Systems** | Testing deployed apps against `OWASP LLM 2025` & `Agentic 2026` (`promptfoo`, `garak`, `PyRIT`, RAG/MCP misconfigs) | Hunting 0-days inside MCP/agent SDKs, multi-agent trust-boundary bypasses, and adversarial ML evasion |

<div align="center">
<table><tr><td>

<img src="assets/diagrams/master-roadmap.md/Diagram_4_Year_2_Elite_Specializations_Tracks_A-E.png" alt="Year 2+ Elite Specializations (Tracks A-E)" width="1300"/>

</td></tr></table>
</div>

---

## Specialization Decision Tree and Dual-Track Pairings

<div align="center">
<table><tr><td>

<img src="assets/diagrams/master-roadmap.md/Diagram_5_Specialization_Decision_Tree_and_Dual-Track_Pairings.png" alt="Specialization Decision Tree and Dual-Track Pairings" width="1300"/>

</td></tr></table>
</div>

### High-Leverage Dual-Track Pairings

| Pairing | Target Senior Role | Combined Force Multiplier |
|---|---|---|
| **Track A + Track D** | Principal Red Teamer / Cloud Adversary Operator | Pairs cross-OS EDR/eBPF evasion and Entra PRT ops with cross-tenant cloud, K8s runtime, and agentic AI exploitation |
| **Track B + Track C** | Full-Stack 0-Day Vulnerability Researcher | Combines semantic `CodeQL`/`Semgrep` variant hunting with `Ghidra 12.x`, `AFL++`/`LibAFL` fuzzing, and native memory-corruption triage |
| **Track B + Track D** | Principal AppSec & AI Security Architect | Unites CI/CD SAST guardrails and Electron/web source auditing with MCP SDK, `RFC 8707`, and Kubernetes controller research |
| **Track C + Track E** | Embedded, Mobile & Hardware Security Researcher | Extends `x86_64`/`ARM64` binary RE and fuzzing directly into `Frida` mobile internals, `QEMU` rootfs emulation, and `UART`/`SPI`/`JTAG` silicon targets |

---

## Cross-Cutting Guides and Next Step

- **Lab Architecture:** [guides/home-lab-blueprint.md](guides/home-lab-blueprint.md) (`Tier 1 8GB/ARM64`, `Tier 2 16GB`, `Tier 3 Proxmox VE 9.3 + Wazuh 4.14+`)
- **Weekly Time Budgets:** [guides/study-schedule.md](guides/study-schedule.md) (`12-15h`, `25h`, and `40h/week` pacing across `~1,150h`)
- **2027 Active Arsenal:** [resources/tools-directory.md](resources/tools-directory.md) (live-verified active repositories and archived tool replacements)
- **2027 Certification & ROI Matrix:** [resources/certifications.md](resources/certifications.md) (hands-on operator certs vs HR checkboxes)
- **Free Practice Tracker:** [resources/tryhackme-rooms.md](resources/tryhackme-rooms.md) (deduplicated checklist of **472 Free TryHackMe Rooms**)
- **Books, Blogs & Educators:** [resources/community-channels.md](resources/community-channels.md) (books, MultiHAT notebooks & blogs, Tier-1 feeds, and educators)

**Ready to begin?** Open **[Phase 0: Foundations and Internals](phases/phase-0-foundations-and-internals.md)** and complete your Day-1 Safe Starter Workstation setup.
