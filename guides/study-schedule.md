# Penetration Testing Study Schedule and Pacing Guide (2027 Edition)

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Home Lab Blueprint](home-lab-blueprint.md) | [Phase 0: Foundations](../phases/phase-0-foundations-and-internals.md)

> **Schedule Summary:** Concrete, milestone-driven weekly execution tracks (**`12-15 hrs/week`**, **`25 hrs/week` Recommended**, and **`40 hrs/week` Immersion**) mapped 1:1 to **Phases 0-6 (`G0`-`G6`)** and **Year 2+ Elite Specializations (`Tracks A-E`, `MA`-`ME`)**, engineered around the **80/20 Execution Split**, **45-Minute Struggle Timer**, and built-in **Capstone Buffer Weeks**.

---

## Table of Contents

- [1. The Elite 80/20 Learning and Struggle System](#1-the-elite-8020-learning-and-struggle-system)
- [2. Weekly Pacing Track Overview](#2-weekly-pacing-track-overview)
- [3. Track 1: 12-15 Hours per Week (Working Professional and Student)](#3-track-1-12-15-hours-per-week-working-professional-and-student)
- [4. Track 2: 25 Hours per Week (Dedicated Transitioner)](#4-track-2-25-hours-per-week-dedicated-transitioner)
- [5. Track 3: 40 Hours per Week (Full-Time Immersion)](#5-track-3-40-hours-per-week-full-time-immersion)
- [6. Year 2+ Specialization Pacing (Tracks A-E and Capstones MA-ME)](#6-year-2-specialization-pacing-tracks-a-e-and-capstones-ma-me)
- [7. Obsidian Playbook and Spaced-Repetition System](#7-obsidian-playbook-and-spaced-repetition-system)
- [8. Anti-Burnout Guardrails and Gate Remediation](#8-anti-burnout-guardrails-and-gate-remediation)

---

## 1. The Elite 80/20 Learning and Struggle System

Most self-taught learners stall not from lack of motivation, but from an inverted study ratio: spending 80% of their week passively watching video playlists and only 20% debugging real packets, broken scripts, and failed exploits. This curriculum flips that ratio permanently.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/study-schedule.md/Diagram_1_The_Elite_80-20_Learning_and_Struggle_System.png" alt="The Elite 80/20 Learning and Struggle System" width="1600"/>

</td></tr></table>
</div>

### How Every Study Session Operates

1. **20% Internals and Specifications First:** Read the protocol RFC, `OWASP` control, Windows Event ID reference, or Phase handbook section for 20-30 minutes before launching any tool. Know *what* packet, HTTP header, or syscall you expect to see before sending it.
2. **80% Hands-On Lab Execution:** Spend the remaining 80% of the session inside your isolated lab ([Home Lab Blueprint](home-lab-blueprint.md)), writing scripts, inspecting `Wireshark` captures, testing payloads manually, and verifying outputs.
3. **45-Minute Struggle Timer (Zero Premature Walkthroughs):** When stuck on a target or script error, start a strict 45-minute timer. Inspect HTTP responses, server logs, `stderr`, source behavior, and official documentation. If still blocked at minute 45, check **one single hint** (never the full write-up), immediately return to the terminal, and retry.
4. **Blue-Team Log and Playbook Capture:** Never close a lab immediately after capturing a flag. Spend the final 15 minutes checking `Sysmon`, `Wazuh`, `auditd`, WAF, or `CloudTrail` telemetry and updating your personal Obsidian runbook with the exact root cause and detection artifact.

### Pre-Session Setup Checklist (3 Minutes Before Starting)

- Confirm your target lab profile matches your hardware tier in [Home Lab Blueprint](home-lab-blueprint.md) (especially **Tier 1 8GB/ARM64** vs **Tier 2 16GB modular** vs **Tier 3 32-64GB+**).
- Take or verify a clean `clean-base` VM/container snapshot before destructive testing.
- Write down **one concrete objective** for the session (for example, *"Reproduce OAuth state CSRF in Juice Shop and verify proxy history"* rather than *"Study web hacking"*).

### 45-Minute Struggle Timer Decision Protocol

| Elapsed Time | Required Operator Action | What Not to Do |
|---|---|---|
| **`0-15 min`** | Enumerate inputs, headers, error codes, and log outputs directly | Do not open any walkthrough or ask an AI for the answer |
| **`15-30 min`** | Formulate one testable hypothesis and check official protocol/tool docs | Do not spray blind wordlists or random flags |
| **`30-45 min`** | Inspect `Wireshark`/`Burp` raw wire bytes or local debugger/service logs | Do not abandon the lab out of frustration |
| **`45+ min` (Blocked)** | Read **one single hint** (not the full write-up), then close the hint and test again | Do not copy-paste full exploit scripts without understanding every line |

### Weekly Effort Allocation Model (Applies to All Three Cadences)

| Time Allocation | Share of Weekly Hours | Concrete Activities |
|---|---|---|
| **Internals, RFCs & Specs** | `20%` | Phase handbooks, `OWASP` standards, Windows Event IDs, protocol RFCs |
| **Hands-On Lab Execution** | `60%` | Target enumeration, manual exploit scripting, `Wireshark` analysis, Gate deliverables |
| **Blue-Team Telemetry Review** | `10%` | Inspecting `Sysmon`, `Wazuh`, `auditd`, WAF, and `CloudTrail` logs generated by your lab actions |
| **Playbook & Spaced Review** | `10%` | Refactoring CLI scripts and updating Obsidian `1-3-7-21` notes |

---

## 2. Weekly Pacing Track Overview

All three core pacing tracks cover the exact same **`~1,150-hour` Year 1 Core Curriculum (Phases 0-6)** defined in [Master Roadmap](../master-roadmap.md), including dedicated **Capstone and Review Buffer Weeks** so learners never rush past a Competency Gate (`G0`-`G6`).

| Pacing Track | Weekly Hours | Active Study Weeks | Review & Gate Buffers | Total Year 1 Timeline | Best Suited For |
|---|---|---|---|---|---|
| **Track 1: Steady Part-Time** | `12-15 hrs/week` | `86 weeks` | `6 buffer weeks` | **`92 weeks` (~21 months)** | Full-time software/IT engineers, university students, and working parents |
| **Track 2: Recommended** | `25 hrs/week` | `46 weeks` | `6 buffer weeks` | **`52 weeks` (12 months)** | Dedicated career transitioners balancing part-time commitments |
| **Track 3: Full-Time Immersion** | `40 hrs/week` | `29 weeks` | `5 buffer weeks` | **`34 weeks` (~8 months)** | Full-time learners on sabbatical or dedicated training cohorts |

### Gate-to-Hour Budget Reference (`~1,150h` Total)

| Phase | Handbook Link | Gate | Budget | Share of Core Year 1 | Hardware Tier Minimum |
|---|---|---|---|---|---|
| **Phase 0** | [Foundations, Networking, Crypto and OS Internals](../phases/phase-0-foundations-and-internals.md) | `G0` | `~125h` | `10.9%` | Tier 1+ (`8GB` / `ARM64`) |
| **Phase 1** | [Offensive Programming (3-Tier Fluency Model)](../phases/phase-1-offensive-programming.md) | `G1` | `~125h` | `10.9%` | Tier 1+ (`8GB` / `ARM64`) |
| **Phase 2** | [Methodology, Threat Modeling, Recon and ASM](../phases/phase-2-methodology-and-recon.md) | `G2` | `~100h` | `8.7%` | Tier 1+ (Modular profile) |
| **Phase 3** | [Modern Web, API, Identity and Thick-Client Exploitation](../phases/phase-3-web-and-api-exploitation.md) | `G3` | `~250h` | `21.7%` | Tier 1+ (Containerized targets) |
| **Phase 4** | [Network, Cross-OS PrivEsc and 2027 Enterprise AD](../phases/phase-4-network-privesc-and-ad.md) | `G4` | `~250h` | `21.7%` | Tier 2+ (`GOAD-Light` / Cloud) |
| **Phase 5** | [Cloud, Containers, CI/CD and Agentic AI Security](../phases/phase-5-cloud-containers-cicd-and-ai.md) | `G5` | `~200h` | `17.4%` | Tier 2+ (Cloud + `Ollama` MCP) |
| **Phase 6** | [Legal Governance, Safe AI, CVSS v4.0 and Portfolio](../phases/phase-6-reporting-compliance-and-portfolio.md) | `G6` | `~100h` | `8.7%` | Tier 1+ (`8GB` / `ARM64`) |

### Hardware Tier Pacing Adjustments (`Tier 1` vs `Tier 2` vs `Tier 3`)

| Hardware Tier (See [Home Lab Blueprint](home-lab-blueprint.md)) | Phases 0-3 Execution | Phase 4 (`AD`) Execution | Phase 5 (`Cloud` & `AI`) Execution |
|---|---|---|---|
| **Tier 1 (`8GB` / `ARM64` Mac)** | Native Linux VM/containers (`Juice Shop`, `crAPI`); zero slowdown | Cloud-hosted AD labs (HTB/TryHackMe/Azure free lab) instead of local x86_64 Windows Server | Cloud sandboxes + small quantized `Ollama` (`1.5B-3B`) models or remote sandboxes |
| **Tier 2 (`16GB` Modular)** | Run Profile A web containers independently (`<= 6GB` RAM) | Swap to `GOAD-Light` (`Profile B`) one target profile at a time | Run `k3d`/`kind` + local `Ollama` (`7B` quantized) MCP lab (`Profile C`) |
| **Tier 3 (`32-64GB+` Proxmox VE)** | Simultaneous DMZ + `Suricata`/`Wazuh` SOC telemetry | Full `GOAD` Server 2025 + AD CS + live `Sysmon` correlation | Simultaneous `k3s` + `Ollama` RAG/MCP + `Wazuh` SIEM telemetry |

> **Golden Rule Across All Tracks:** Never advance to the next phase purely because the calendar week ended. Every phase ends only when your deliverable passes every objective Pass/Fail criterion for its Gate (`G0`-`G6`). Buffer weeks exist specifically to absorb Gate remediation, hardware troubleshooting, and spaced review.

---

## 3. Track 1: 12-15 Hours per Week (Working Professional and Student)

Designed around realistic **1.5-hour weekday blocks** paired with **two 3-hour weekend lab blocks** (~13.5 hours/week average). Protecting 90 uninterrupted minutes on weekdays prevents context-switching fatigue and beats 10-hour Sunday-only cramming.

### Phase-by-Phase Progression (`~13.5 hrs/week`)

| Phase & Handbook | Gate | Effort Budget | Active Weeks | Buffer / Gate Week | Cumulative Timeline | Key Deliverable Focus |
|---|---|---|---|---|---|---|
| **[Phase 0: Foundations and Internals](../phases/phase-0-foundations-and-internals.md)** | `G0` | `~125h` | Weeks 1-9 | Week 10 | `Weeks 1-10` | Safe workstation, TCP/IP, TLS 1.3 + NIST PQC, Linux/Win internals |
| **[Phase 1: Offensive Programming](../phases/phase-1-offensive-programming.md)** | `G1` | `~125h` | Weeks 11-19 | Week 20 | `Weeks 11-20` | Tier-1 Python/Bash/PS CLI + Tier-2 JS/SQL + Tier-3 C/Go/Rust bridge |
| **[Phase 2: Methodology and Recon](../phases/phase-2-methodology-and-recon.md)** | `G2` | `~100h` | Weeks 21-27 | Week 28 | `Weeks 21-28` | Threat model dossier, Safe AI NDA rules, `ProjectDiscovery` ASM + modular lab |
| **[Phase 3: Modern Web and API](../phases/phase-3-web-and-api-exploitation.md)** | `G3` | `~250h` | Weeks 29-47 | Week 48 | `Weeks 29-48` | `OWASP 2025`, `API 2023`, OAuth/Passkeys, HTTP/2, Electron, custom exploit chain |
| **[Phase 4: Network, PrivEsc and AD](../phases/phase-4-network-privesc-and-ad.md)** | `G4` | `~250h` | Weeks 49-67 | Week 68 | `Weeks 49-68` | `Ligolo-ng`, Server 2025 hardened defaults, `dMSA`, AD CS `ESC1`-`17`, Event IDs |
| **[Phase 5: Cloud, K8s, CI/CD and AI](../phases/phase-5-cloud-containers-cicd-and-ai.md)** | `G5` | `~200h` | Weeks 69-83 | Week 84 | `Weeks 69-84` | AWS/Entra/GCP, Docker/K8s, CI/CD OIDC, `LLM01`-`10`, `ASI01`-`10`, MCP |
| **[Phase 6: Reporting and Portfolio](../phases/phase-6-reporting-compliance-and-portfolio.md)** | `G6` | `~100h` | Weeks 85-91 | Week 92 | `Weeks 85-92` | RoE/SoW, `CVSS v4.0`, `SysReptor` report, cleanup + 2 public PoW artifacts |

### Sample Weekly Time-Block Template (`13.5 hrs/week`)

| Day | Hours | 80/20 Activity Split |
|---|---|---|
| **Monday** | `1.5h` | 20m Internals/RFC reading + 70m focused CLI or single-concept lab |
| **Tuesday** | `1.5h` | 90m hands-on lab continuation + 45-min struggle timer discipline |
| **Wednesday** | `1.5h` | 30m script/playbook refactoring + 60m target exploitation or `Wireshark` review |
| **Thursday** | `1.5h` | 75m lab execution + 15m Blue-Team telemetry check (`Sysmon`/`Wazuh`/`auditd`) |
| **Friday** | `1.5h` | Spaced-repetition Obsidian review (`1-3-7-21`) + cleanup of week's open notes |
| **Saturday** | `3.0h` | Deep uninterrupted multi-step lab / Gatekeeper capstone build block |
| **Sunday** | `3.0h` | Deep lab block (2.5h) + weekly retrospective and next-week objective setup (0.5h) |

### Milestone Checkpoints for `12-15 hrs/week` Learners

- **Month 5 (`Week 20`):** `Gate G0` + `Gate G1` cleared; custom Python/Bash/PowerShell CLI working with zero reliance on black-box auto-wrappers.
- **Month 11 (`Week 48`):** `Gate G3` cleared; multi-step Web/API/OAuth chain scripted and documented.
- **Month 16 (`Week 68`):** `Gate G4` cleared; Server 2025 AD + `Ligolo-ng` + Event ID telemetry verified.
- **Month 21 (`Week 92`):** `Gate G6` cleared; commercial `SysReptor` report + 2 sanitized Proof-of-Work artifacts published.

> **Hardware Tip for Part-Time Learners:** Run containerized web/API targets (`Profile A`) during Phases 2-3, switch to `GOAD-Light` or cloud AD labs during Phase 4 (`Weeks 49-68`), and never leave heavy VMs idling across workweeks when snapshots preserve your exact state.

---

## 4. Track 2: 25 Hours per Week (Dedicated Transitioner)

This is the **canonical baseline track** referenced inside [Master Roadmap](../master-roadmap.md) and all Phase handbooks (`Phases 0-6`). Active study spans **46 weeks**, plus **6 dedicated buffer/review weeks** to total a clean **52-week (1-year)** path to commercial readiness.

### Phase-by-Phase Progression (`25 hrs/week`)

| Phase & Handbook | Gate | Effort Budget | Active Study Weeks | Buffer / Gate Week | Calendar Span (52w) | Core Execution Focus |
|---|---|---|---|---|---|---|
| **[Phase 0: Foundations and Internals](../phases/phase-0-foundations-and-internals.md)** | `G0` | `~125h` | `5 weeks` (Master Weeks 1-5) | Week 6 | `Weeks 1-6` | Workstation isolation, TCP/IP, HTTP/1-3, TLS 1.3/PQC, OS internals |
| **[Phase 1: Offensive Programming](../phases/phase-1-offensive-programming.md)** | `G1` | `~125h` | `5 weeks` (Master Weeks 6-10) | Week 12 | `Weeks 7-12` | Python 3, Bash, PowerShell recon/enum CLI + JS/SQL reading + C/Go/Rust |
| **[Phase 2: Methodology and Recon](../phases/phase-2-methodology-and-recon.md)** | `G2` | `~100h` | `4 weeks` (Master Weeks 11-14) | Week 17 | `Weeks 13-17` | Threat modeling, WSTG v4.2/v5.0, Safe AI NDA workflows, `ProjectDiscovery` ASM |
| **[Phase 3: Modern Web and API](../phases/phase-3-web-and-api-exploitation.md)** | `G3` | `~250h` | `10 weeks` (Master Weeks 15-24) | Week 28 | `Weeks 18-28` | PortSwigger academies, `OWASP 2025`, `API 2023`, OAuth/Passkeys, Electron |
| **[Phase 4: Network, PrivEsc and AD](../phases/phase-4-network-privesc-and-ad.md)** | `G4` | `~250h` | `10 weeks` (Master Weeks 25-34) | Week 39 | `Weeks 29-39` | Multi-hop `Ligolo-ng`, `GOAD` Server 2025 AD, `dMSA`, AD CS `ESC1`-`17` |
| **[Phase 5: Cloud, K8s, CI/CD and AI](../phases/phase-5-cloud-containers-cicd-and-ai.md)** | `G5` | `~200h` | `8 weeks` (Master Weeks 35-42) | Week 48 | `Weeks 40-48` | AWS/Entra/GCP, Docker/K8s, CI/CD PPE/OIDC, `LLM01`-`10` + `ASI01`-`10` MCP |
| **[Phase 6: Reporting and Portfolio](../phases/phase-6-reporting-compliance-and-portfolio.md)** | `G6` | `~100h` | `4 weeks` (Master Weeks 43-46) | (Included in W49-52) | `Weeks 49-52` | RoE/SoW, `CVSS v4.0`, `SysReptor`, NDA/secret redaction, 2 PoW artifacts |

### Sample Weekly Time-Block Template (`25 hrs/week`)

| Day | Hours | Focus Structure |
|---|---|---|
| **Monday** | `3.5h` | 45m Internals/Standards study + 2.75h guided lab implementation |
| **Tuesday** | `3.5h` | 3h hands-on lab/scripting + 30m Blue-Team log inspection |
| **Wednesday** | `3.5h` | 3h target exploitation (45-min struggle timer enforced) + 30m Obsidian notes |
| **Thursday** | `3.5h` | 3h custom script/tooling build + 30m `Wazuh`/`Sysmon` verification |
| **Friday** | `3.0h` | Spaced-repetition review + weekly mock mini-challenge without walkthroughs |
| **Saturday** | `5.0h` | Long-form lab chain or Gatekeeper capstone integration |
| **Sunday** | `3.0h` | Light consolidation (2h) + planning + **mandatory afternoon/evening off** |

### Quarter-by-Quarter Readiness Targets (`25 hrs/week`)

- **End of Q1 (`Week 13`):** `G0` and `G1` passed; isolated lab network verified with negative route test and custom Phase 1 CLI toolset complete.
- **End of Q2 (`Week 28`):** `G2` and `G3` passed; ASM pipeline automated and full modern web/API/OAuth/Electron exploit chain scripted.
- **End of Q3 (`Week 39`):** `G4` passed; multi-subnet Windows Server 2025 AD forest compromised with Event ID detection mapping.
- **End of Q4 (`Week 52`):** `G5` and `G6` passed; ready for junior-to-mid penetration testing roles, bug bounty triage, or Year 2+ Tracks `A`-`E`.

---

## 5. Track 3: 40 Hours per Week (Full-Time Immersion)

Structured like a disciplined engineering workweek (**5 x 8-hour days, with 2 full rest days**). Attempting 60-70 hour weeks produces steep retention collapse by Phase 3 and is explicitly discouraged.

### Phase-by-Phase Progression (`40 hrs/week`)

| Phase & Handbook | Gate | Effort Budget | Active Weeks | Buffer / Gate Week | Cumulative Timeline | Primary Milestone |
|---|---|---|---|---|---|---|
| **[Phase 0: Foundations and Internals](../phases/phase-0-foundations-and-internals.md)** | `G0` | `~125h` | Weeks 1-3 | Week 4 (half buffer) | `Weeks 1-3.5` | Annotated PCAP + OS & PQC dissection |
| **[Phase 1: Offensive Programming](../phases/phase-1-offensive-programming.md)** | `G1` | `~125h` | Weeks 4-6 | Week 7 (half buffer) | `Weeks 3.5-7` | Custom multi-protocol Python/Bash/PS CLI |
| **[Phase 2: Methodology and Recon](../phases/phase-2-methodology-and-recon.md)** | `G2` | `~100h` | Weeks 8-9.5 | Week 10 | `Weeks 7-10` | Threat model + ASM pipeline + verified lab |
| **[Phase 3: Modern Web and API](../phases/phase-3-web-and-api-exploitation.md)** | `G3` | `~250h` | Weeks 11-16 | Week 17 | `Weeks 11-17` | Scripted >= 3-bug modern web/API/OAuth chain |
| **[Phase 4: Network, PrivEsc and AD](../phases/phase-4-network-privesc-and-ad.md)** | `G4` | `~250h` | Weeks 18-23 | Week 24 | `Weeks 18-24` | Server 2025 `GOAD` compromise + Event ID map |
| **[Phase 5: Cloud, K8s, CI/CD and AI](../phases/phase-5-cloud-containers-cicd-and-ai.md)** | `G5` | `~200h` | Weeks 25-29 | Week 30 | `Weeks 25-30` | Cloud/K8s/CI-CD + MCP agent breach + audit logs |
| **[Phase 6: Reporting and Portfolio](../phases/phase-6-reporting-compliance-and-portfolio.md)** | `G6` | `~100h` | Weeks 31-33 | Week 34 | `Weeks 31-34` | `SysReptor` `CVSS v4.0` dossier + PoW portfolio |

### Sample Daily Immersion Rhythm (Monday-Friday, `8 hrs/day`)

| Time Block | Duration | Activity |
|---|---|---|
| **Block 1 (Morning Deep Theory)** | `1.5h` | Read Phase internals, RFCs, or `OWASP` specs; summarize core invariants in Obsidian |
| **Block 2 (Morning Hands-On Lab)** | `2.5h` | Execute target mechanics, decompile/debug code, or build Phase 1/3 scripts |
| **Midday Break** | `1.0h` | Step away from all screens (walk, lunch, zero security feeds) |
| **Block 3 (Afternoon Exploitation & Struggle)** | `2.5h` | Unassisted lab targets under 45-min struggle timer; inspect live protocol traffic |
| **Block 4 (Telemetry & Synthesis)** | `1.5h` | Verify `Sysmon`/`Wazuh`/`CloudTrail` logs, write daily Obsidian note, commit clean lab scripts |
| **Saturday & Sunday** | `0h` | **Mandatory cognitive recovery** (light optional reading only if energized) |

### Immersion Fatigue Prevention Rules (`40 hrs/week`)

1. **Hard Stop at Hour 8:** Never push full-time study past 40-42 hours/week; sleep consolidates complex exploit chains and kernel/AD mental models far better than late-night grinding.
2. **Rotate Theory vs Terminal Blocks:** Alternate passive reading (`Block 1`) with active terminal debugging (`Block 2` and `Block 3`) so attention remains sharp.
3. **Weekly Friday Buffer Audit:** Use the final 90 minutes of Friday solely to verify your `clean-base` snapshots, organize scripts, and confirm which Gate criterion comes next.

---

## 6. Year 2+ Specialization Pacing (Tracks A-E and Capstones MA-ME)

Only begin a Year 2+ track **after passing `Gate G6`**. Use the Specialization Decision Tree in [Master Roadmap](../master-roadmap.md#specialization-decision-tree) to select **1 primary track** (or 2 complementary tracks sequentially, such as Track A + Track D or Track B + Track C) and budget **`~200-250 hours`** per track, culminating in a structured **4-week Mastery Capstone Sprint**.

| Track & Handbook | Capstone | Effort Budget | `12-15h/wk` Timeline | `25h/wk` Timeline | `40h/wk` Timeline | Mastery Deliverable Focus |
|---|---|---|---|---|---|---|
| **[Track A: Red Teaming and Evasion](../specializations/track-a-red-teaming-and-evasion.md)** | `MA` | `~250h` | `18-20 weeks` | `10-11 weeks` | `6-7 weeks` | OPSEC-clean adversary emulation across Windows, macOS (`TCC`/`EndpointSecurity`), and Linux (`eBPF`) |
| **[Track B: White-Box AppSec and Code Audit](../specializations/track-b-whitebox-appsec-and-code-audit.md)** | `MB` | `~220h` | `16-18 weeks` | `9-10 weeks` | `5.5-6 weeks` | Multi-module source audit, >= 3 chained sink-to-source bugs, custom `Semgrep` + `CodeQL` rule pack |
| **[Track C: Binary Exploitation and RE](../specializations/track-c-vr-binary-exploitation-and-re.md)** | `MC` | `~250h` | `18-20 weeks` | `10-11 weeks` | `6-7 weeks` | `Ghidra`/`pwndbg` root-cause triage, `AFL++` fuzzing harness, mitigation-aware PoC |
| **[Track D: Cloud and AI Research](../specializations/track-d-cloud-hybrid-and-ai-research.md)** | `MD` | `~220h` | `16-18 weeks` | `9-10 weeks` | `5.5-6 weeks` | Control-plane / `runc` / `eBPF` / MCP SDK 0-day research + deterministic `PyRIT`/`promptfoo` evals |
| **[Track E: Mobile, Wireless and IoT](../specializations/track-e-mobile-hardware-and-iot.md)** | `ME` | `~220h` | `16-18 weeks` | `9-10 weeks` | `5.5-6 weeks` | `OWASP MASVS v2.1.0` + `Frida` audit, `Binwalk v3`/`QEMU`/`Ghidra` firmware RE, `802.1X` dossier |

### Standard 4-Week Capstone Sprint (`MA`-`ME` Final Month)

1. **Sprint Week 1 (Scope, Threat Model & Environment Lock):** Pin exact target versions, build isolated lab snapshots, and define measurable research or audit hypotheses.
2. **Sprint Week 2 (Deep Execution & Instrumentation):** Execute primary offensive/audit workflows (`Frida`, `Semgrep`/`CodeQL`, `AFL++`, `eBPF`/`PyRIT`, or C2 implant testing) and capture raw defensive telemetry.
3. **Sprint Week 3 (Chaining, Root-Cause & Patch Verification):** Reproduce full end-to-end chains from clean snapshot, verify Blue-Team detections, and write/test concrete patches or hardening controls.
4. **Sprint Week 4 (Dossier, Sanitization & Portfolio Publication):** Compile the final `SysReptor`/Markdown advisory (`CVSS v4.0`), strip all sensitive identifiers, and publish sanitized Proof-of-Work artifacts.

### Recommended 2-Track Sequencing Pairings (Year 2-3)

- **Enterprise Offensive / Purple Lead:** `Track A` (`MA`) -> `Track D` (`MD`) for end-to-end hybrid identity, endpoint EDR, and cloud/agentic operations.
- **Application & Product Security Specialist:** `Track B` (`MB`) -> `Track E` (`ME`) for full-stack source review across web, Electron, and Android/iOS mobile ecosystems.
- **Deep Vulnerability Researcher:** `Track C` (`MC`) -> `Track D` (`MD`) or `Track E` (`ME`) to pair binary/fuzzing internals with kernel/runtime escapes or embedded firmware 0-days.

---

## 7. Obsidian Playbook and Spaced-Repetition System

Relying on raw terminal scrollback or scattered text files wastes hours re-learning the same syntax in Phase 4 and Phase 5. Build a single modular **Obsidian** (or plain Git-backed Markdown) knowledge base on Day 1 of Phase 0.

### Recommended Vault Directory Structure

```text
sec-vault/
├── 00-inbox/                  # Quick session scratchpads (triaged every Friday)
├── 01-internals/              # Protocol notes (TLS 1.3, Kerberos, OAuth, eBPF, MASVS)
├── 02-playbooks/              # Actionable runbooks (Web Auth, AD CS, K8s Pivot, Frida)
├── 03-telemetry-detections/   # Exact Event IDs, Sysmon, Wazuh rules & CloudTrail signals
├── 04-snippets-and-tools/     # Personal Python/Bash/PS scripts & verified one-liners
└── 05-gates-and-capstones/    # Completed G0-G6 and MA-ME deliverables
```

### The `1-3-7-21` Spaced-Repetition Habit

| Review Interval | Duration | Action Required |
|---|---|---|
| **Day 1 (End of Session)** | `10 min` | Convert raw command output into one clean concept or playbook note in your own words |
| **Day 3** | `10 min` | Re-run the core manual check or explain the protocol flow from memory without peeking |
| **Day 7 (Friday Consolidation)** | `30 min` | Merge `00-inbox/` scraps into `02-playbooks/` and link related Blue-Team telemetry notes |
| **Day 21 (Phase Check)** | `30 min` | Execute a timed unassisted target or write a clean one-page mental-model summary before the Gate |

### Weekly Friday Consolidation Checklist (30 Minutes)

1. Move verified commands and protocol notes out of `00-inbox/` into structured `01-internals/` or `02-playbooks/` pages.
2. Attach at least one Blue-Team telemetry log (`Sysmon`, `Wazuh`, `auditd`, or `CloudTrail`) to every new offensive technique learned that week.
3. Verify your lab `clean-base` snapshots and confirm zero leftover test credentials or unredacted outputs remain outside encrypted folders.

### High-Signal Playbook Note Template

Every playbook entry in `02-playbooks/` should stay under 40 lines and answer five questions:
1. **Preconditions:** What protocol, service, permission, or version triggers this technique?
2. **Manual Verification Command:** How do you confirm the weakness manually before running automation?
3. **Exploit / Chain Path:** Exact sequence of steps and expected output.
4. **Blue-Team Detection Artifact:** Exact Event ID, `Sysmon` event, `CloudTrail` API call, or `Suricata` signature generated.
5. **Root-Cause Remediation:** The architectural or configuration fix engineers actually ship.

```markdown
# Playbook: Kerberoasting vs gMSA/dMSA Triage (Lab Reference)
- **Preconditions:** Domain user creds; SPN set on user account (non-gMSA/dMSA, weak RC4/AES key)
- **Manual Check:** `nxc ldap <dc-ip> -u <user> -p <pass> --kerberoasting out.txt`
- **Telemetry Seen:** Event ID `4769` (Ticket Encryption Type `0x17` RC4 or anomalous `0x12` bursts)
- **Hardening:** Migrate service accounts to `gMSA`/`dMSA`, enforce AES256-only + 25+ char rotation
```

> **Client NDA Separation Rule:** Keep your personal learning vault (`sec-vault/`) **100% separate** from any commercial client engagement or VDP evidence directory. Never paste client hostnames, customer PII, proprietary code, or live tokens into personal synced notes or consumer cloud AI tools (see [Phase 2](../phases/phase-2-methodology-and-recon.md) and [Phase 6](../phases/phase-6-reporting-compliance-and-portfolio.md)).

---

## 8. Anti-Burnout Guardrails and Gate Remediation

Long-horizon mastery is an endurance engineering problem. Protect your velocity with four non-negotiable guardrails:

1. **Zero-Guilt Missed Days (Resume Without Doubling):** If illness, work deadlines, or exams interrupt study for 3 days, do **not** attempt a 12-hour catch-up marathon. Simply resume at your normal daily block size and let the phase's built-in **Buffer Week** absorb the variance.
2. **One-Tab Focus Rule:** Never study Phase 4 Active Directory videos while halfway through Phase 3 `OWASP 2025` labs, and never chase Year 2+ specialization tools before clearing `Gate G6`. Finish the active Gate first.
3. **Structured 1-Week Gate Remediation Loop:** If you fail one criterion in a Gate (`G0`-`G6`) or Capstone (`MA`-`ME`) rubric:
   - Identify the exact failing row (for example, *unverified `Ligolo-ng` pivot* or *missing `RADIUS` Event ID mapping*).
   - Spend 5 focused days drilling **only** that root skill and its underlying internals.
   - Re-test the full deliverable from a fresh `clean-base` VM snapshot before advancing.
4. **Dynamic Cadence Switching:** Life circumstances change. You can switch cleanly between `40h/wk`, `25h/wk`, and `12-15h/wk` at **any Phase boundary (`G0`-`G6`)** simply by taking your remaining Phase hour budget and dividing by your new weekly hours.

### Weekly Burnout Early-Warning Signals

| Warning Signal | Root Cause | Immediate Correction |
|---|---|---|
| **Opening 6+ tutorials without finishing 1 lab** | Passive dopamine chasing / fear of failing | Close browser tabs, start one single lab target, and enforce the 45-min struggle timer |
| **Skipping Blue-Team log checks for 2+ weeks** | Rushing flags instead of understanding internals | Dedicate your next full session to reviewing `Sysmon`/`Wazuh`/`CloudTrail` logs on solved labs |
| **Dreading your scheduled study block 4 days straight** | Over-scheduling or ignoring sleep/rest days | Take 48 hours completely off screens, then resume at the next lower weekly cadence |

### Pre-Gate Self-Audit Protocol (Before Advancing Any Phase)

Before checking off `G0`-`G6` or `MA`-`ME`, verify these three non-negotiable criteria:
1. **Cold-Start Reproducibility:** Can you reproduce your Gate/Capstone deliverable from a fresh `clean-base` snapshot without copy-pasting old terminal history?
2. **Mechanism Explanation:** Can you explain *why* the vulnerability or misconfiguration worked in 3 sentences using exact protocol, OS, or API terms?
3. **Blue-Team Verification:** Have you recorded at least one concrete detection log, Event ID, or hardening diff alongside your offensive PoC?

| Gate / Capstone | Primary Self-Audit Proof Before Marking Complete |
|---|---|
| **`G0`-`G2`** | Annotated PCAP + working Phase 1 CLI (`--help` + clean JSON/MD output) + verified isolated lab negative route test |
| **`G3`-`G4`** | Scripted multi-step Web/API exploit chain + full Server 2025 `GOAD` AD breach mapped to Windows Security/Sysmon IDs |
| **`G5`-`G6`** | Cloud/K8s/MCP exploit chain with audit logs + commercial `SysReptor` `CVSS v4.0` report + 2 sanitized PoW artifacts |
| **`MA`-`ME`** | Complete 4-week Mastery Capstone dossier passing every row of its specialization Pass/Fail rubric |

### Companion Resource Integration Cadence

Keep practice aligned with the active repository directories without getting distracted by random external links:

- **Lab Selection ([Free TryHackMe Checklist](../resources/tryhackme-rooms.md)):** Pick 2-3 rooms mapped to your current Phase during each active week rather than jumping ahead to Phase 4 or 5 rooms prematurely.
- **Tooling Discipline ([2027 Tools Directory](../resources/tools-directory.md)):** Adopt only the Phase-specific active tools required for your current Gate; save advanced C2, fuzzing, and `Frida` suites for Year 2+ Tracks `A`-`E`.
- **Credential Timing ([2027 Certification Matrix](../resources/certifications.md)):** Schedule paid hands-on exams (`HTB CPTS`, `HTB CWES`, `TCM PNPT`, `OffSec OSCP+`, or `TryHackMe PT1`) **after** clearing `Gate G4` or `Gate G6` rather than attempting exam prep in Phase 1.

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Home Lab Blueprint](home-lab-blueprint.md) | [Phase 0: Foundations](../phases/phase-0-foundations-and-internals.md)
