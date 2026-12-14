# Track A: Red Teaming, Identity Ops and Cross-OS Evasion

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Core Prerequisite: Phase 6](../phases/phase-6-reporting-compliance-and-portfolio.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md) | [Next Track: Track B - White-Box AppSec](track-b-whitebox-appsec-and-code-audit.md)

> **Track A Summary:** **Mastery Capstone `MA`** | **Level:** Year 2+ Elite Specialization | **Prerequisites:** `Gate G6` (Phases 0-6, including Phase 1 Tier-3 bridge, Phase 4 Server 2025 AD, and Phase 5 Hybrid Identity) | **Target Hardware:** Tier 2+ Local Purple-Team Range (Proxmox / Wazuh / Sysmon) or Cloud Lab (see [Home Lab Blueprint](../guides/home-lab-blueprint.md))

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. Purple-Team Detection Engineering and OPSEC Mapping](#6-purple-team-detection-engineering-and-opsec-mapping)
- [7. Mastery Capstone Project (Capstone MA)](#7-mastery-capstone-project-capstone-ma)
- [8. Common Operator Pitfalls](#8-common-operator-pitfalls)

---

## 1. Mental Model and Why It Matters

Year 1 penetration testing focuses on broad coverage: enumerating misconfigurations, chaining web or Active Directory flaws, and verifying patch status across a defined scope. Year 2+ **Adversary Emulation and Red Teaming** shifts to a fundamentally different objective: measuring whether an organization's people, identity controls, endpoint sensors, and response playbooks can detect, contain, and recover from a realistic threat actor operating under strict Rules of Engagement (RoE).

This track builds directly on, without repeating, [Phase 4: Network, Cross-OS PrivEsc and 2027 Enterprise Active Directory](../phases/phase-4-network-privesc-and-ad.md) (Windows Server 2025 defaults, `dMSA`, Kerberos-only networks, AD CS `ESC1`-`ESC17`) and [Phase 5: Cloud, Containers, CI/CD and Agentic AI Security](../phases/phase-5-cloud-containers-cicd-and-ai.md) (AWS/Entra/GCP misconfigurations). Rather than re-explaining baseline domain or cloud escalation, Track A examines the architectural gap between **compliance on paper** and **resilience under telemetry inspection**.

### Shifting From Vulnerability Enumeration to Threat-Led Validation

In a commercial penetration test, finding five misconfigured permissions or one missing patch counts as success. In a red-team or purple-team operation, discovering a vulnerability is secondary to answering three executive questions:

1. **Detection Latency:** How long does it take from initial identity anomaly or endpoint execution until a human analyst sees a correlated, actionable alert?
2. **Telemetry Fidelity:** Did the endpoint and identity sensors capture the underlying mechanism (for example, kernel memory allocation, `EndpointSecurity` `AUTH` denial, `eBPF` probe, or Conditional Access token failure), or did logging stop at surface-level filenames?
3. **Containment Readiness:** When a simulated operator moves cautiously across identity boundaries or cross-OS endpoints, do automated isolation playbooks and SOC escalation paths work as designed?

### The Authorized Purple-Team Hypothesis Loop

Every authorized red-team or purple-team exercise in this handbook operates as a controlled scientific loop:

1. **Threat-Intelligence Hypothesis:** Select a realistic threat profile and define a measurable business objective (for example, verifying whether an attacker who compromises a developer workstation can access a sensitive build artifact without triggering high-severity alerts).
2. **Controlled Emulation:** Execute deterministic, RoE-approved actions inside an isolated range or authorized engagement window with explicit White-Cell coordination.
3. **Telemetry Observation:** Inspect what actually reaches the SIEM/EDR console across Windows, macOS, and Linux endpoints, identity logs, and network sensors.
4. **Detection Engineering:** Identify blind spots (missing kernel telemetry, unmonitored identity flows, noisy threshold rules) and write targeted, low-false-positive rules.
5. **Regression Replay:** Re-run the exact behavioral test after tuning to confirm reliable detection and alert fidelity.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_1_The_Authorized_Purple-Team_Hypothesis_Loop.png" alt="The Authorized Purple-Team Hypothesis Loop" width="1400"/>

</td></tr></table>
</div>

---

## 2. Core Internals and Theory

### 2.1 Adversary Emulation and Threat-Led Operations

Modern enterprise red teaming follows intelligence-led assurance frameworks rather than ad-hoc exploitation:

- **`MITRE ATT&CK v20` (`v20.1`, October 2026):** Provides the shared behavioral taxonomy linking threat intelligence reports to adversary emulation plans and detection coverage matrices. `ATT&CK v19`/`v20` retired legacy `Defense Evasion` and split it into **`Stealth` (`TA0005`)** (blending in while leaving sensors intact) and **`Defense Impairment` (`TA0112`)** (actively disabling or degrading controls and logs), replaced legacy Data Sources (`v18+`) with standardized **`Detection Strategies` and `Analytics`**, and added AI-enabled Enterprise techniques. Operators map planned actions to these tactics so blue teams evaluate behavioral coverage rather than brittle tool signatures.
- **`TIBER-EU` and `CBEST` Concepts:** Threat Intelligence-Based Ethical Red Teaming (`TIBER-EU` by the European Central Bank and `CBEST` in the UK financial sector) separate operations into three structured phases:
  1. **Preparation and Scoping:** Identifying Critical Functions (CFs) and crown-jewel assets with the White Cell.
  2. **Threat Intelligence and Testing:** A dedicated Threat Intelligence (TI) provider models threat scenarios targeting those CFs, and the Red Team executes scenarios covertly within agreed safety guardrails.
  3. **Closure and Purple Replay:** Joint Red/Blue replay sessions translate operational timelines into actionable detection, architecture, and SOC workflow improvements.

| Framework Phase | Primary Lead | Core Output |
|---|---|---|
| **1. Preparation & Scoping** | White Cell + Risk Lead | Critical Functions map, RoE, deconfliction channel, kill-date |
| **2. TI & Scenario Design** | Threat Intelligence Team | Adversary profile grounded in current `ATT&CK v20` behaviors |
| **3. Authorized Execution** | Red Team (Scoped Window) | Objective-driven emulation with append-only UTC action ledger |
| **4. Closure & Purple Replay** | Red + Blue + White Cell | Telemetry replay, detection rules, and architecture remediation plan |

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_2_Adversary_Emulation_and_Threat-Led_Operations.png" alt="Adversary Emulation and Threat-Led Operations" width="800"/>

</td></tr></table>
</div>
- **Translating Threat Intelligence Into Emulation Plans:** Raw threat reports often emphasize sensational malware names. Elite emulation teams strip away malware branding and extract **invariant behaviors**: initial trust assumptions (OAuth vs device enrollment), host-execution requirements (signed binary vs interpreter), lateral protocols (Kerberos vs SSH/API), and data-staging patterns. Each step is paired beforehand with an expected sensor outcome (`Detect`, `Prevent`, or `Blind Spot Hypothesis`).
- **White-Cell Deconfliction and Operational Safety:** Authorized adversary emulation requires real-time safety engineering:
  - Maintain an append-only **Operator Action Log** recording UTC timestamp, source egress IP, target hostname, executed action description, SHA-256 hash of any authorized test binary, and mapped ATT&CK tactic.
  - Enforce technical guardrails in every emulation profile: hard **kill-dates**, working-hours execution windows, scope-IP allowlists, and an immediate emergency-halt procedure shared with the White Cell.
  - Separate **Blast-Radius Tiers**: run high-risk or kernel-level telemetry experiments strictly inside the local lab range before touching live client staging or production assets.

| Governance Control | Operational Purpose | Required Artifact |
|---|---|---|
| **White-Cell Charter** | Separates trusted conflict resolution from Blue-Team defenders | Signed RoE, emergency contacts, escalation tree |
| **Action Deconfliction Log** | Distinguishes authorized emulation from genuine intrusion | UTC timestamped ledger (`source`, `target`, `hash`, `tactic`) |
| **Kill-Date and Scope Fence** | Prevents stale test artifacts from persisting post-engagement | Hard expiration timestamp + cleanup verification checklist |
| **Blast-Radius Classification** | Prevents unstable operations from impacting production availability | Pre-approved risk tier per action (`Low` read-only vs `Controlled` state test) |
| **Purple Replay Brief** | Converts findings into measurable SOC telemetry gains | Detection gap matrix + validated SIEM/EDR rule diffs |

### 2.2 Phishing-Resistant MFA, Post-Auth Identity and Initial Access Realities

When organizations deploy phishing-resistant MFA properly, classic Adversary-in-the-Middle (AitM) reverse proxies fail at the cryptographic layer. Understanding *why* they fail, and where authorized assessments uncover residual architectural weaknesses, is essential for Year 2+ identity operations.

#### Why Classic AitM Fails Against FIDO2 / WebAuthn and WHfB

- **FIDO2 / WebAuthn Passkeys:** During authentication, the browser constructs `clientDataJSON` containing the exact origin (`https://login.example.com`) and the Relying Party ID (`rpId`). The authenticator signs a challenge concatenated with `SHA-256(rpIdHash)` using a hardware-bound or platform-synced private key. If an AitM reverse proxy sits on `https://auth-portal.example.net`, the browser binds the signature to the proxy's origin, which the real Identity Provider (IdP) rejects immediately.
- **Windows Hello for Business (WHfB) and Certificate-Based Auth (CBA):** Keys are protected by the workstation TPM (`KSP`) or smartcard/CBA trust chains tied to Conditional Access device-compliance policies. Phishing a password alone yields zero usable access against enforced FIDO2/WHfB policies.

#### Where Modern Identity Architectures Still Break

Authorized assessments evaluate four high-signal identity gaps that bypass or sidestep front-door FIDO2 checks:

1. **OAuth 2.0 Illicit Consent Grants:** Rather than intercepting credentials, an attacker tricks a user into approving a malicious or over-privileged third-party OAuth application (`Mail.Read`, `Files.Read.All`, `offline_access`). Because the authorization happens directly on the legitimate IdP domain (`login.microsoftonline.com` or `accounts.google.com`), FIDO2 origin binding succeeds normally and the IdP issues refreshable OAuth tokens to the attacker-registered redirect URI without touching the user's password or FIDO2 token again. Defense relies on restricting user app consent, requiring admin consent workflows, and auditing app permissions.
2. **Device-Code Authentication Flows (`RFC 8628`):** Designed for input-constrained devices (smart TVs, headless CLIs), the client requests a short `user_code` and instructs the user to enter it at the legitimate IdP verification URL. Because the user authenticates in their own legitimate browser on a trusted endpoint, FIDO2 and device compliance checks pass on the user's machine while the resulting bearer/refresh tokens are delivered to the remote polling client. Hardened environments block `Authentication Flows: Device code flow` via Conditional Access unless explicitly required for dedicated hardware.
3. **Enrollment, Recovery and Helpdesk Downgrade Logic:** Strong authentication is only as resilient as its weakest recovery path. Common architectural failures include leaving legacy SMS, voice, or TOTP methods enabled for self-service fallback, issuing long-lived **Temporary Access Passes (TAP)** without strict helpdesk identity verification, or allowing a user with one active legacy factor to enroll a new FIDO2 key from an unmanaged device.
4. **Post-Auth Primary Refresh Token (PRT) and Compliant-Device Session Architecture:**
   - On Entra-joined or hybrid-joined Windows endpoints, `CloudAP` (`Cloud Authentication Provider`) interacts with the hardware **TPM** to store a **Primary Refresh Token (PRT)** alongside a hardware-bound **Session Key** (`Proof-of-Possession` key).
   - Understanding how the PRT handshake unfolds clarifies both post-authentication risk and defensive containment:
     1. A user unlocks Windows via WHfB, password, or smartcard; `LSASS` / `CloudAP` retrieves the encrypted PRT and asks the TPM to decrypt or unwrap the session key inside hardware.
     2. When a browser or native app requests an access token for an IdP-protected SaaS resource, the Web Account Manager (`WAM`) or browser extension contacts `CloudAP`.
     3. The IdP returns a fresh server nonce (`srv_nonce`), preventing static replay of old assertions.
     4. `CloudAP` constructs an `x-ms-RefreshTokenCredential` JWT signed by the TPM-protected session key containing the PRT, device ID, and fresh nonce.
     5. The IdP verifies the signature against the device's registered public key and evaluates Conditional Access policies (**Require compliant device**, **Phishing-resistant MFA**, **Token Protection**).
     6. If an authorized assessment achieves code execution inside the user's active session on a compliant, Entra-joined host, requesting PRT assertions through legitimate OS broker APIs (rather than exporting raw TPM keys) can satisfy **Require compliant device** checks.
   - Modern mitigations include **Token Protection** (binding refresh and access tokens cryptographically to the device's proof-of-possession key so stolen bearer tokens fail outside the bound host) and browser **Device-Bound Session Credentials (DBSC)** to prevent off-host session cookie replay.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_3_Where_Modern_Identity_Architectures_Still_Break.png" alt="Where Modern Identity Architectures Still Break" width="1200"/>

</td></tr></table>
</div>

| **Identity Attack Surface** | Why Front-Door FIDO2 Does Not Stop It | Primary Architectural Defense |
|---|---|---|
| **OAuth Illicit Consent** | User authenticates cleanly on the real IdP origin and grants API scopes | Disable unapproved user app consent; require admin review & verified publishers |
| **Device-Code Flow (`RFC 8628`)** | User completes FIDO2 on trusted device while token returns to polling client | Conditional Access policy explicitly blocking Device Code authentication flow |
| **Recovery / Helpdesk Downgrade** | Weak fallback method or unverified TAP enrollment bypasses hardware key policy | Enforce phishing-resistant MFA for self-service recovery and strict helpdesk checks |
| **Post-Auth PRT / Session Replay** | Code execution inside active user context leverages OS broker or stolen cookies | Enforce Conditional Access Token Protection, DBSC, and endpoint EDR containment |

#### Authorized Identity Assessment Verification Steps

When evaluating an enterprise IdP tenant under an authorized RoE, validate these four architectural controls systematically:

1. **Conditional Access Authentication Strengths:** Confirm that privileged roles, VPN gateways, and cloud admin portals require **Phishing-Resistant MFA** (`FIDO2`, `WHfB`, or `CBA`), not generic MFA rules that permit legacy push notifications or SMS fallback.
2. **Enterprise App Consent Governance:** Verify that end-user consent is disabled or restricted strictly to low-risk scopes from verified publishers, and inspect existing service principals for dormant `offline_access` or mailbox/file permissions.
3. **Authentication Flow Restrictions:** Confirm that `Device code flow` and legacy authentication protocols (`IMAP`, `POP3`, `SMTP AUTH`) are explicitly blocked across general user populations, with tightly scoped exclusions for dedicated conference/IoT hardware.
4. **Session & Token Binding Controls:** Evaluate whether **Token Protection** is enabled for supported desktop clients and whether Conditional Access sign-in frequency and **Require compliant device** policies prevent off-host session replay.

### 2.3 C2 Architecture, Infrastructure OPSEC and Custom Operator Tooling

Enterprise defenders hunt Command-and-Control (C2) infrastructure by correlating TLS fingerprints (`JA4`/`JA4+`), domain age and categorization, ASN reputation, DNS patterns, and periodic HTTP timing beacons. Resilient authorized infrastructure mirrors production web architecture so blue teams test behavioral and network telemetry accurately.

#### Tiered Redirector and Transport Design

- **Edge Layer (CDN / Cloud Reverse Proxy):** Front-facing HTTPS endpoints (`nginx` or `Caddy`) enforce strict request validation (expected URI paths, cryptographic header tokens, or mutual TLS `mTLS` client certificates). Any unauthenticated scanner, sandbox crawler, or mismatched `User-Agent` receives a benign HTTP `200`/`404` decoy response or redirect, protecting the backend from active internet enumeration.
- **Redirector Gating Ruleset Principles:**
  1. Never allow direct internet access to the Team Server management or listener ports (`50050`, `31337`, `7443`); restrict backend firewall ingress solely to the edge redirector's private WireGuard or VPC IP.
  2. Match TLS certificate Subject Alternative Names (SANs), HTTP response headers (`Server`, `Cache-Control`, `Content-Type`), and URI structure to the decoy site served on unauthorized requests.
  3. Separate **interactive/long-haul listeners** (high sleep, low bandwidth) from **short-lived staging/transfer channels** so an alerted edge domain does not sever your entire authorized access path.
- **DNS-over-HTTPS (DoH) and Egress Channels:** Selecting transports that match target egress policies (HTTPS over legitimate CDN fronting, DoH, or internal peer-to-peer SMB/TCP relays over segmented links) while isolating external redirector VMs from the core Team Server via WireGuard or SSH allowlisted management tunnels.
- **Malleable Traffic Profiles and Sleep/Jitter Math:** Fixed callback intervals (for example, exactly every 60 seconds) produce sharp spectral spikes in Zeek, NetFlow, and RITA periodicity analyzers. Adding bounded random jitter introduces variance, though high-frequency polling still generates cumulative byte-count and session-count anomalies over 24-hour windows.
- **Immutable Provisioning and Domain Lifecycle:** Mature red teams provision redirectors via Infrastructure-as-Code (`Terraform` + `Ansible`) so burned edge nodes can be torn down and rotated cleanly in minutes. Never reuse operational domains across clients, verify clean DNS/WHOIS/TLS histories before engagement start, strip development build paths (`-trimpath`) from test artifacts, and decommission all cloud nodes during engagement closure.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_4_Tiered_Redirector_and_Transport_Design.png" alt="Tiered Redirector and Transport Design" width="2000"/>

</td></tr></table>
</div>

#### Redirector and Operational OPSEC Hygiene Matrix

| OPSEC Domain | Common Weak Signal (Detected Quickly) | Hardened Authorized Practice |
|---|---|---|
| **Edge Proxy & Decoy** | Direct Team Server IP exposed; default self-signed cert; raw `404` on root | `nginx`/`Caddy` reverse proxy enforcing path/header/mTLS checks + realistic decoy response |
| **Domain & TLS Posture** | Newly registered domain (< 7 days); mismatched `CN`/`SAN`; shared engagement IP | Dedicated per-engagement domain with valid CA cert, clean reputation, and isolated egress |
| **Build & Binary Hygiene** | Embedded developer home paths (`/Users/...`); unstripped debug symbols; static strings | Reproducible builds with `-trimpath`/stripped symbols, unique build IDs, and SHA-256 ledger |
| **Traffic & Timing Profile** | Zero-jitter periodic heartbeats; static `User-Agent`; oversized polling payloads | Bounded jitter variance, protocol-consistent headers, and minimal keep-alive footprints |

#### Active 2027 C2 Frameworks and Custom Tooling Tradeoffs

| Framework / Language | Architecture & License | Primary Role in Authorized Emulation | Key Architectural Strength |
|---|---|---|---|
| **`Sliver`** | Go (`BishopFox/sliver`, GPLv3) | Cross-platform adversary emulation (Windows/macOS/Linux) | Strong mTLS/WireGuard/HTTP/DNS transports, multiplayer, Armory extensions |
| **`Mythic`** | Go/Docker/Python (`its-a-feature/Mythic`, BSD-3) | Collaborative multi-agent purple/red-team orchestration | Decoupled container agents, rich web UI, ATT&CK reporting & logging |
| **`AdaptixC2`** | Go Team Server + C++/Qt GUI (`Adaptix-Framework/AdaptixC2`, GPLv3) | Modular multi-operator C2 and post-exploitation | Extensible listener/agent plugin model, BOF support, AxScript automation |
| **`Cobalt Strike`** | Commercial Java/C (`cobaltstrike.com`) | Industry-standard commercial red-team C2 | Mature malleable C2, Beacon Object Files (BOF), wide blue-team benchmark baseline |
| **Custom Go / Rust / C** | Operator-authored harnesses | Fulfilling Phase 1 Tier-3 bridge for telemetry validation | Zero unnecessary framework bloat; exact control over syscalls, memory, and artifacts |

> **2027 Status Note:** **`HavocFramework/Havoc` was archived on February 20, 2026** and is intentionally excluded from active tooling recommendations. Operators evaluating C2 architectures in 2027 should build around actively maintained frameworks such as `Sliver`, `Mythic`, and `AdaptixC2`.

#### Fulfilling the Phase 1 Tier-3 Bridge: Go vs Rust vs C Tooling Design

In Year 1 ([Phase 1](../phases/phase-1-offensive-programming.md)), you compiled existing Go and Rust security utilities. At Year 2+, choosing the right systems language for custom authorized emulation harnesses and defensive verification tools depends on architectural tradeoffs:

| Dimension | Go | Rust | C / COFF (BOF) |
|---|---|---|---|
| **Binary Footprint** | Large (~5-15 MB static runtime & symbols) | Small-to-medium (tunable via `opt-level` & `strip`) | Minimal (kilobytes; object files run in-process) |
| **Cross-Compilation** | Trivial (`GOOS`/`GOARCH` single command) | Good (`cargo` + target toolchains) | Requires platform toolchains (`mingw-w64`, `clang`) |
| **Memory Safety** | Garbage-collected; safe by default | Compile-time ownership/borrowing guarantees | Manual pointer management; high crash risk if careless |
| **OS API / FFI Ergonomics** | Good (`golang.org/x/sys/windows`, `cgo` caveats) | Strong (`windows-rs`, `libc`) with `unsafe` blocks | Native ABI match for OS headers and Win32/POSIX APIs |
| **Best Authorized Use Case** | Fast network/redirectors, cross-OS audit CLIs | Reliable cross-OS telemetry harnesses & parsers | Compact in-agent BOF modules avoiding child-process spawns |

### 2.4 Cross-OS EDR and Telemetry Internals (Windows, macOS and Linux)

Bypassing or validating an Endpoint Detection and Response (EDR) agent requires understanding the exact kernel and user-mode sensors collecting telemetry on each operating system.

#### Windows Telemetry Architecture

1. **User-Mode API Hooking (`ntdll.dll`):** EDR sensors inject a monitoring DLL into newly created processes to inspect or redirect native API stubs (`NtAllocateVirtualMemory`, `NtWriteVirtualMemory`, `NtCreateThreadEx`) before the `syscall` instruction transitions to kernel space. User-mode hooks give rich argument context at low kernel cost, though they live inside the process address space the user controls.
2. **Kernel-Mode Callbacks:** Registered by signed minifilter/ELAM drivers in Ring 0, which user-mode code cannot patch:
   - `PsSetCreateProcessNotifyRoutine` / `PsSetCreateProcessNotifyRoutineEx`: Process creation and termination with full command line and parent/child lineage.
   - `PsSetLoadImageNotifyRoutine`: Every PE/DLL image mapped into user or kernel memory.
   - `ObRegisterCallbacks`: Intercepts handle open/duplicate requests (`PROCESS_VM_READ`, `PROCESS_VM_WRITE`) targeting protected processes such as `lsass.exe`.
3. **`ETW` vs `ETW-Ti` and `AMSI`:**
   - Standard **Event Tracing for Windows (`ETW`)** providers (such as `Microsoft-Windows-DotNETRuntime` and `Microsoft-Windows-PowerShell`) expose assembly loads and script execution from user mode. Attempts to tamper with user-mode `ETW` registration or provider state are themselves heavily monitored signals.
   - **`ETW-Ti` (`Microsoft-Windows-Threat-Intelligence`)** is a kernel-only provider accessible exclusively to **Protected Process Light (`PPL`)** anti-malware services. It emits high-fidelity alerts on cross-process memory writes, virtual memory protection flips, and APC/thread context modifications regardless of user-mode hooks.
   - **`AMSI` (Antimalware Scan Interface)** inspects dynamic script buffers (PowerShell, JScript, VBScript, .NET `Assembly.Load`) in clear text right before execution.
4. **Memory-Scanner Behavioral Heuristics and Call-Stack Inspection:** Modern EDRs correlate `Sysmon` events with periodic memory scans checking for **unbacked executable memory** (private `PAGE_EXECUTE_READWRITE` or `PAGE_EXECUTE_READ` allocations not backed by a signed DLL on disk), anomalous call-stack return addresses during sleep states, and threads whose start address does not resolve to a legitimate module. Call-stack unwinding verifies whether an API call legitimately originated from a trusted Windows subsystem DLL rather than unbacked heap memory.

#### macOS Telemetry Architecture

Enterprise Apple fleets (monitored via Jamf Pro, Microsoft Intune, and macOS EDR sensors) enforce strict kernel-less security boundaries:

1. **Gatekeeper, XProtect and Apple Notarization:** Downloaded binaries carry the `com.apple.quarantine` extended attribute (`xattr`). Gatekeeper verifies Developer ID signatures, Apple notarization tickets, and **Hardened Runtime** entitlements before execution. Hardened Runtime blocks dynamic library injection (`DYLD_INSERT_LIBRARIES`) and unsigned JIT memory unless the developer explicitly signs dangerous entitlements (`com.apple.security.cs.allow-dyld-environment-variables`). XProtect scans known signatures and remediates behavioral artifacts.
2. **`TCC` (Transparency, Consent, and Control):** Guards sensitive user resources (Screen Recording, Full Disk Access, Microphone, Camera, Desktop/Documents) via user-level and System Integrity Protection (`SIP`)-protected system SQLite databases (`TCC.db`). Authorized macOS assessments verify whether developer scripts or helper apps hold overly broad `Full Disk Access` permissions granted via MDM Privacy Preferences Policy Control (`PPPC`) profiles.
3. **`EndpointSecurity` (`ES`) Framework:** Replaced legacy third-party kernel extensions (`KEXT`s) with a user-space system extension API backed by Apple's kernel. Security tools subscribe to **`NOTIFY`** events (post-action telemetry for process `exec`, `fork`, `mmap`, `xattr`, file `open`/`write`) and synchronous **`AUTH`** events (allowing the EDR to block execution, `task_for_pid` inspection, or `TCC` access in real time before the kernel completes the call). Operators can also stream `ES` event feeds directly during macOS lab validation using Apple's native **`eslogger`** CLI.
4. **`OpenBSM` / Unified Logging and MDM:** Unified Logging (`log show`) records `TCC` denials, `authd` elevation events, and Gatekeeper evaluations (superseding legacy `OpenBSM` auditing in modern macOS 26 Tahoe+ fleets), while Jamf/Intune MDM profiles govern configuration enforcement and compliance state.

#### Linux Telemetry Architecture

Production Linux servers and Kubernetes nodes rely on kernel-native instrumentation rather than user-space DLL hooks:

1. **`eBPF` Runtime Security Sensors (`Tetragon` and `Falco`):** Extended Berkeley Packet Filter (`eBPF`) programs attach safely inside the Linux kernel via **tracepoints**, **kprobes**, and **BPF LSM hooks** verified at load time using kernel BTF (`/sys/kernel/btf/vmlinux`) for Compile Once, Run Everywhere (`CO-RE`) portability. Tools like **`Cilium Tetragon`** observe `execve`, `ptrace`, socket connections, `memfd_create` fileless execution, privilege changes (`commit_creds`), and container namespace transitions (`nsenter`, `setns`) with minimal CPU overhead, and can enforce synchronous kernel-level `SIGKILL` termination on policy violation.
2. **`auditd`:** The traditional Linux Audit daemon records `SYSCALL`, `EXECVE`, and `PROCTITLE` records. Hardened servers lock rules until reboot using `-e 2` (immutable mode) so root compromises cannot silently disable logging.
3. **Linux Security Modules (`LSM`):** Mandatory access control frameworks stacked in `/sys/kernel/security/lsm`, including **SELinux**, **AppArmor**, **Landlock** (unprivileged sandboxing), and **Yama** (`kernel.yama.ptrace_scope`, restricting process memory inspection across non-child processes).

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_5_Cross-OS_EDR_and_Telemetry_Internals_Windows_macOS_and_Linux.png" alt="Cross-OS EDR and Telemetry Internals (Windows, macOS and Linux)" width="1300"/>

</td></tr></table>
</div>

| Telemetry Layer | Windows (Server 2025 / Win 11) | macOS (26 Tahoe+ / Enterprise MDM) | Linux (Modern 6.x Kernel) |
|---|---|---|---|
| **Kernel Process / Image Hook** | `PsSetCreateProcessNotifyRoutineEx`, `PsSetLoadImageNotifyRoutine` | `EndpointSecurity` (`ES_EVENT_TYPE_NOTIFY_EXEC` / `AUTH_EXEC`) | `eBPF` `sched_process_exec` / `bprm_check_security` + `auditd` `EXECVE` |
| **Memory & Handle Protection** | `ObRegisterCallbacks` + `ETW-Ti` (`PPL` required) + `RunAsPPL` | `SIP` task-port restrictions + `ES` `AUTH_GET_TASK` | `Yama` `ptrace_scope` + `eBPF` `ptrace` / `memfd_create` probes |
| **Script / Runtime Inspection** | `AMSI` + PowerShell Script Block Logging + `.NET` `ETW` | Unified Logging (`log show`) + XProtect behavioral rules | `eBPF` interpreter / file-open probes + shell/auditd `PROCTITLE` |
| **Privilege & Policy Boundary** | `Credential Guard` (VBS), `UAC`, `CLM`, WDAC/AppLocker | `TCC` (`PPPC` via Jamf/Intune), Gatekeeper, Hardened Runtime | `LSM` (`SELinux`/`AppArmor`/`Landlock`), Linux Capabilities, `cgroups` |

---

## 3. Repeatable Methodology

Follow this 5-stage operational workflow during authorized purple-team validations and lab exercises:

1. **Stage 1: Threat Scenario and Hypothesis Definition:** Map 1-2 business objectives to `MITRE ATT&CK v20` parent tactics (`Initial Access`, `Execution`, `Credential Access`, `Stealth`, `Defense Impairment`). Define exact expected telemetry before touching the keyboard.
2. **Stage 2: Infrastructure and Identity Readiness Verification:** Stand up isolated CDN/reverse-proxy redirectors with benign fallback responses, verify TLS chains and DNS records, and audit Entra/Okta Conditional Access rules (device compliance, FIDO2, device-code restrictions) within RoE scope.
3. **Stage 3: Baseline Telemetry Audit (Blue-Side Pre-Check):** Confirm that target endpoints inside your isolated lab or authorized validation host are actively shipping `Sysmon`/`ETW-Ti`, `EndpointSecurity`/Unified Logs, or `Tetragon`/`auditd` events to `Wazuh` or your SIEM.
4. **Stage 4: Controlled Emulation and Jitter/Signature Analysis:** Execute single-variable tests (for example, testing sleep-jitter periodicity or running an `Atomic Red Team` test) and capture network plus host artifacts with UTC timestamps.
5. **Stage 5: Detection Tuning and Regression Verification:** Correlate hits and misses in the SIEM, engineer or tighten the detection rule, and replay the test to verify consistent alerting.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-a-red-teaming-and-evasion.md/Diagram_6_Repeatable_Methodology.png" alt="Repeatable Methodology" width="400"/>

</td></tr></table>
</div>

#### Authorized Telemetry Validation Decision Matrix

| Validation Question | Recommended Verification Tool | Primary Telemetry Layer Inspected |
|---|---|---|
| **Are beacon timings distinguishable from normal HTTPS traffic?** | Python Beacon Periodicity Analyzer + Zeek/Suricata | Network inter-arrival CV, byte symmetry, `JA4` |
| **Do Windows endpoints capture memory and script execution?** | PowerShell Posture Script + `Sysmon` + `Wazuh` | `ETW-Ti` (`PPL`), `AMSI`, `RunAsPPL`, `Sysmon` |
| **Do Linux servers/containers enforce kernel runtime visibility?** | Bash Kernel Sensor Script + `Tetragon` `TracingPolicy` | Kernel `BTF`, `eBPF` `kprobes`/`LSM`, `auditd -e 2` |
| **Do macOS fleets log privacy and execution policy decisions?** | macOS Posture Script + `EndpointSecurity` + MDM | `SIP`, Gatekeeper, `ES` `NOTIFY`/`AUTH`, `TCC` Unified Logs |

### Practical Audit and Verification Snippets

#### 1. C2 Beacon Interval and Jitter Telemetry Analyzer (`Python 3`)

Defenders detect C2 channels by measuring inter-arrival timing distributions. Operators use this read-only Python analyzer against simulated or captured lab HTTP callback timestamps to verify whether a configured sleep/jitter profile remains distinguishable from normal user web bursts:

```python
import json
import statistics
import sys


def analyze_beacon_intervals(intervals_sec: list[float]) -> dict:
    """Evaluate inter-arrival timing statistics for periodicity risk."""
    if len(intervals_sec) < 3:
        raise ValueError("Provide at least 3 callback intervals in seconds.")

    mean_val = statistics.mean(intervals_sec)
    stdev_val = statistics.stdev(intervals_sec)
    cv = stdev_val / mean_val if mean_val > 0 else 0.0

    # Narrow coefficient of variation (< 0.15) flags periodic beacons in NetFlow/Zeek.
    if cv < 0.05:
        risk = "HIGH_PERIODICITY (near-constant heartbeat)"
    elif cv < 0.18:
        risk = "MEDIUM_PERIODICITY (low jitter variance)"
    else:
        risk = "LOW_PERIODICITY (high variance, inspect byte-volume & JA4)"

    return {
        "sample_count": len(intervals_sec),
        "min_sec": round(min(intervals_sec), 3),
        "max_sec": round(max(intervals_sec), 3),
        "mean_sec": round(mean_val, 3),
        "stdev_sec": round(stdev_val, 3),
        "coefficient_of_variation": round(cv, 4),
        "telemetry_assessment": risk,
    }


def main() -> int:
    # Simulated lab callback intervals (seconds) for an authorized 60s + 25% jitter test
    sample_intervals = [48.2, 71.5, 53.9, 66.1, 45.8, 74.0, 59.3, 62.4]
    if len(sys.argv) > 1:
        sample_intervals = [float(x) for x in sys.argv[1:]]

    report = analyze_beacon_intervals(sample_intervals)
    print(json.dumps(report, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

#### 2. Windows EDR, LSA Protection, ETW and AMSI Posture Audit (`PowerShell`)

Run this read-only verification script on a Windows lab VM before executing purple-team tests to confirm whether `Sysmon`, `Credential Guard`, `RunAsPPL`, PowerShell Script Block Logging, and Defender/AMSI sensors are active:

```powershell
# Read-only Windows telemetry and hardening posture check for lab validation
Set-StrictMode -Version Latest
$ErrorActionPreference = 'SilentlyContinue'

$results = [ordered]@{}

# 1. Sysmon driver / service presence
$sysmonSvc = Get-Service -Name 'Sysmon64', 'Sysmon' | Select-Object -First 1
$results['SysmonStatus'] = if ($sysmonSvc) { "$($sysmonSvc.Name): $($sysmonSvc.Status)" } else { 'NotInstalled' }

# 2. LSA RunAsPPL & Credential Guard registry flags
$lsaPath = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
$lsaProps = Get-ItemProperty -Path $lsaPath
$results['RunAsPPL'] = if ($null -ne $lsaProps.RunAsPPL) { $lsaProps.RunAsPPL } else { 'Unset' }
$results['LsaCfgFlags'] = if ($null -ne $lsaProps.LsaCfgFlags) { $lsaProps.LsaCfgFlags } else { 'Unset' }

# 3. Device Guard / VBS runtime status
$dg = Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard
$results['VbsStatus'] = if ($dg) { $dg.VirtualizationBasedSecurityStatus } else { 'Unavailable' }

# 4. PowerShell Script Block Logging
$sbPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
$sbProps = Get-ItemProperty -Path $sbPath
$results['ScriptBlockLogging'] = if ($null -ne $sbProps.EnableScriptBlockLogging) { $sbProps.EnableScriptBlockLogging } else { 'Unset' }

# 5. Defender & AMSI real-time monitoring posture
$mp = Get-MpComputerStatus
$results['RealTimeProtection'] = if ($mp) { $mp.RealTimeProtectionEnabled } else { 'Unavailable' }
$results['BehaviorMonitor'] = if ($mp) { $mp.BehaviorMonitorEnabled } else { 'Unavailable' }

$results | Format-Table -AutoSize
```

#### 3. Linux eBPF, auditd and LSM Sensor Verification (`Bash`)

Run this read-only Bash script on Linux lab hosts or Kubernetes worker nodes to verify kernel `BTF`, active `LSM` modules, `Yama` `ptrace_scope`, `auditd` immutability, and `Tetragon`/`Falco` eBPF sensors:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== Linux Host Telemetry & Kernel Sensor Posture ==="
printf "Kernel: %s\n" "$(uname -r)"

if [[ -f /sys/kernel/btf/vmlinux ]]; then
  echo "[PASS] Kernel BTF (/sys/kernel/btf/vmlinux) present for CO-RE eBPF"
else
  echo "[WARN] Kernel BTF missing; eBPF sensors may require kernel headers"
fi

if [[ -r /sys/kernel/security/lsm ]]; then
  printf "Active LSMs: %s\n" "$(cat /sys/kernel/security/lsm)"
else
  echo "[INFO] /sys/kernel/security/lsm not readable"
fi

if [[ -r /proc/sys/kernel/yama/ptrace_scope ]]; then
  printf "Yama ptrace_scope: %s\n" "$(cat /proc/sys/kernel/yama/ptrace_scope)"
fi

if command -v auditctl >/dev/null 2>&1; then
  echo "--- auditd status ---"
  auditctl -s 2>/dev/null || echo "[INFO] auditctl requires elevated privileges"
else
  echo "[WARN] auditctl not installed"
fi

echo "--- Active eBPF Security Sensors ---"
for sensor in tetragon falco wazuh-agentd; do
  if pgrep -x "$sensor" >/dev/null 2>&1; then
    echo "[ACTIVE] $sensor"
  else
    echo "[INACTIVE] $sensor"
  fi
done
```

#### 4. macOS Security Boundary and Telemetry Posture Audit (`Bash`)

On macOS evaluation hosts, run this read-only inspection script to confirm SIP state, Gatekeeper enforcement, installed system extensions (`EndpointSecurity`), and recent `TCC` policy events in Unified Logging:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ "$(uname -s)" != "Darwin" ]]; then
  echo "[INFO] Run this check on a macOS host."
  exit 0
fi

echo "=== macOS Security & Telemetry Posture ==="
csrutil status || true
spctl --status || true

echo "--- Active System Extensions (EndpointSecurity / Network) ---"
systemextensionsctl list 2>/dev/null || echo "[INFO] systemextensionsctl unavailable"

echo "--- Recent TCC Evaluations (Last 10 Minutes) ---"
log show --predicate 'subsystem == "com.apple.TCC"' --last 10m --style compact 2>/dev/null | head -n 20 || true
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

| Resource | Cost | Focus Areas | Why It Builds Year 2+ Mastery |
|---|---|---|---|
| **Local Proxmox / `Wazuh` / `Sysmon` / `Sliver` Range** ([Home Lab Blueprint](../guides/home-lab-blueprint.md)) | Free | Multi-OS C2, `ETW`/`Sysmon`, `Tetragon`, `Wazuh` | Full control over both attacker emulation and Blue-Team SIEM console with zero external risk |
| **[Red Canary Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** | Free | Modular `MITRE ATT&CK` unit tests (Win/macOS/Linux) | Deterministic micro-tests to validate single telemetry signals before full kill-chain ops |
| **[Apache Caldera](https://github.com/apache/caldera)** | Free | Automated adversary emulation & adversary profiles | Teaches structured planner/ability authoring and repeatable purple-team replay |
| **[Elastic Detection Rules](https://github.com/elastic/detection-rules)** | Free | Production EQL/KQL rules across Windows/macOS/Linux | Reverse-engineering real vendor detections reveals exactly which fields/heuristics fire |
| **[Cilium Tetragon](https://github.com/cilium/tetragon)** | Free | Kernel-level Linux `eBPF` observability & enforcement | Hands-on mastery of `eBPF` process, socket, and capability telemetry on Linux hosts |
| **[Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) + [Wazuh](https://wazuh.com/)** | Free | Endpoint event generation + centralized SIEM triage | Essential local SOC feedback loop for measuring OPSEC noise |

### Paid Fast-Track

| Certification / Training | Cost / Format (Verified 2027) | Focus Areas | Why It Matters |
|---|---|---|---|
| **[Zero-Point Security `CRTO`](https://www.zeropointsecurity.co.uk/course/red-team-ops)** | Paid; **24h active pausable timer over 7 days**; **85/100** passing rubric | Cobalt Strike C2, AD, OPSEC & detection avoidance | Graded explicitly on OPSEC and Defender evasion discipline alongside technical objectives |
| **[Zero-Point Security `Red Team Ops II`](https://www.zeropointsecurity.co.uk/)** | Paid practical course & exam | Advanced Windows internals, custom loaders, EDR/kernel telemetry | Bridges commercial C2 usage into custom OPSEC engineering |
| **[OffSec `OSEP` (`PEN-300`)](https://www.offsec.com/courses/pen-300/)** | Paid (\$1,749 CCB / \$2,749/yr Learn One; toward **`OSCE3`**) | Evasion, custom tooling, lateral movement, AD bypasses | Rigorous 48-hour hands-on exam testing custom tool adaptation under hardened defenses |
| **[HTB `CAPE` (Active Directory Pentesting Expert)](https://academy.hackthebox.com/preview/certifications/htb-certified-active-directory-pentesting-expert)** | Paid (\$350 standalone voucher / Gold Annual) | Hardened enterprise AD, AD CS, evasion & lateral movement | Hands-on practical exam testing advanced enterprise AD exploitation and OPSEC discipline |
| **[Altered Security `CRTE`](https://www.alteredsecurity.com/redteamlab)** | Paid practical course & exam | Cross-forest enterprise AD & hardened defense operations | Complements red-team C2 work with multi-forest enterprise AD resilience |

---

## 5. Modern 2027 Active Tooling

| Tool | Category | Repository / Official Source | Primary Use in Track A |
|---|---|---|---|
| **`Sliver`** | Open-Source C2 | https://github.com/BishopFox/sliver | Cross-OS authorized emulation over mTLS, WireGuard, HTTP/S, and DNS |
| **`Mythic`** | Collaborative C2 | https://github.com/its-a-feature/Mythic | Multi-operator purple/red-team orchestration with ATT&CK telemetry logging |
| **`AdaptixC2`** | Modular C2 | https://github.com/Adaptix-Framework/AdaptixC2 | Extensible Go/Qt C2 supporting DoH, mTLS, BOF execution, and AxScript |
| **`Cobalt Strike`** | Commercial C2 | https://www.cobaltstrike.com/ | Industry benchmark for malleable C2 profiles and `CRTO`-aligned workflows |
| **`Atomic Red Team`** | Emulation Library | https://github.com/redcanaryco/atomic-red-team | Cross-OS atomic test execution for detection validation |
| **`Apache Caldera`** | Automated Emulation | https://github.com/apache/caldera | Adversary profile planning and repeatable purple-team regression runs |
| **`Wazuh`** | SIEM / XDR | https://wazuh.com/ | Central alert ingestion across Windows, macOS, and Linux lab endpoints |
| **`Sysmon`** | Windows Sensor | https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon | Process, network, image-load, and cross-process access telemetry |
| **`Tetragon`** | Linux `eBPF` Sensor | https://github.com/cilium/tetragon | Kernel-level Linux process, capability, and syscall enforcement/telemetry |
| **`Falco`** | Cloud/Linux Runtime | https://github.com/falcosecurity/falco | `eBPF` behavioral anomaly alerting across Linux hosts and containers |

*Note:* `HavocFramework/Havoc` was archived on February 20, 2026 and is not listed as an active 2027 framework.

### When Custom Tooling Beats Off-the-Shelf Frameworks

1. **Deterministic Single-Behavior Validation:** When validating whether a specific `ETW-Ti` alert or `Tetragon` `TracingPolicy` fires, a 100-line custom Go/Rust harness eliminates unrelated framework noise that confuses blue-team triage.
2. **Restricted Cross-OS Environments:** Lightweight statically compiled Go or Rust verification agents run cleanly across ARM64 macOS developer hosts and minimal Linux containers without Python or Docker dependencies.
3. **In-Process Telemetry Hygiene:** Writing minimal COFF/BOF extensions or native API test harnesses reinforces your Phase 1 Tier-3 systems bridge by forcing you to inspect exact OS handle permissions, memory protections, and thread context requirements.

---

## 6. Purple-Team Detection Engineering and OPSEC Mapping

High-value red teamers engineer detections alongside every emulation test. The table below aligns three high-level `MITRE ATT&CK v20` parent tactics across all three operating systems so operators can validate sensor coverage systematically in `Wazuh` or an enterprise SIEM.

| ATT&CK v20 Parent Tactic | Windows Sensor Signal | macOS Sensor Signal | Linux Sensor Signal | Purple-Team Validation Hypothesis |
|---|---|---|---|---|
| **`Initial Access` (`TA0001`)** | IdP audit logs (anomalous OAuth consent grants, device-code token issuance, non-compliant device fallback) | Gatekeeper / XProtect `quarantine` evaluation + Unified Log `TCC` prompt events + MDM enrollment alerts | SSH/IdP auth anomalies + unauthorized ingress connections (`auditd` / `Suricata` JA4) | Verify that device-code and unapproved OAuth consent flows trigger high-priority identity alerts within 5 minutes |
| **`Execution`, `Stealth` & `Defense Impairment` (`TA0002` / `TA0005` / `TA0112`)** | `Sysmon` process lineage + `AMSI` clear-text script buffer + `ETW-Ti` cross-process memory allocation / protection alerts | `EndpointSecurity` (`ES`) `NOTIFY_EXEC` / `AUTH_EXEC` + `AUTH_GET_TASK` + `TCC.db` integrity checks | `Tetragon` `eBPF` `execve` + `memfd_create` / `ptrace` probes + `auditd` immutable `PROCTITLE` logs | Confirm unbacked executable memory, parent-child anomalies, or fileless `memfd` execution generate correlated EDR telemetry |
| **Credential Access & C2** (`TA0006` / `TA0011`) | `ObRegisterCallbacks` handle-access blocks + `Credential Guard` VBS isolation + `Sysmon` outbound TLS/`JA4` & DNS beacons | Keychain access anomalies (`Unified Logging`) + `ES` socket/egress telemetry + MDM token audit | `Tetragon` credential-file reads (`/etc/shadow`, `.aws`, SSH agent sockets) + `Suricata`/`Zeek` beacon periodicity | Validate that sensitive handle requests fail under `RunAsPPL` and periodic C2 callbacks surface in NetFlow/Zeek analytics |

#### Understanding Cross-OS Telemetry Blind Spots

1. **Windows User-Mode Blindness:** If a security tool relies heavily on user-mode `ntdll.dll` hooks without `ETW-Ti` (`PPL`) and kernel callbacks, kernel-level visibility degrades rapidly when processes alter their own user-mode address space. Confirm `ETW-Ti` and `Sysmon` correlation in your range.
2. **macOS Helper & MDM Over-Privilege:** Even with strict `EndpointSecurity` `AUTH` policies, overly permissive MDM `PPPC` profiles (such as granting `Full Disk Access` broadly to developer terminals or Python runtimes) create wide `TCC` blind spots across developer fleets.
3. **Linux Short-Lived Processes & Containers:** Polling tools (`ps`, `/proc` scanners) miss sub-second commands and container `nsenter` transitions completely. Only kernel-event-driven sensors (`eBPF` `Tetragon`/`Falco` and immutable `auditd`) capture short-lived process trees reliably.

### Designing High-Signal Rules Without Alert Fatigue

- **Anchor on Invariants, Not Filenames:** Attackers rename binaries in seconds. Anchor rules on behavioral invariants such as unsigned processes requesting `PROCESS_VM_READ` against protected handles, unbacked executable allocations, `memfd_create` execution paths, or non-browser binaries initiating anomalous OAuth device-code polls.
- **Pair Prevention With Telemetry:** If `EndpointSecurity` `AUTH` or `Tetragon` `Sigkill` blocks an action cleanly, verify that the block event still ships to `Wazuh` with parent-process lineage so analysts investigate the upstream initial-access vector.
- **Measure False-Positive Budgets:** Test every new detection rule against 24 hours of normal developer/admin activity (compilers, package managers, backup agents) inside your lab before promoting it to production alerting.
- **Map Telemetry Retention & Cost:** High-volume events (`Sysmon` image loads, `eBPF` file opens) fill SIEM storage quickly; tune exclusion filters cleanly around signed system paths while preserving unsigned and user-writable execution directories.

#### Defensive Linux eBPF `Tetragon` `TracingPolicy` Example (`YAML`)

This defensive `Cilium Tetragon` `TracingPolicy` monitors kernel-level `sys_memfd_create` calls on Linux lab hosts so purple teams can validate fileless-staging telemetry in real time without relying on fragile filename rules:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: monitor-memfd-create
spec:
  kprobes:
    - call: "sys_memfd_create"
      syscall: true
      args:
        - index: 0
          type: "string"
        - index: 1
          type: "uint32"
      selectors:
        - matchActions:
            - action: Post
```

### Pre-Operation and Post-Operation OPSEC Checklists

#### Pre-Operation Readiness Gate

1. **Signed RoE & White-Cell Contacts:** Confirm exact scope IPs, allowed identity tenants, working hours, and emergency halt contacts.
2. **Redirector Decoy Verification:** Probe every external HTTPS redirector from an external test IP without auth headers and verify it returns benign decoy content with zero C2 header leakage.
3. **Artifact Metadata Hygiene:** Confirm all test harnesses carry hard kill-dates, stripped local build paths, and recorded SHA-256 hashes in the deconfliction ledger.
4. **Blue-Team Baseline Check:** Verify in your isolated range that `Wazuh`, `Sysmon`, `Tetragon`, or `EndpointSecurity` logs are actively flowing before running emulation tests.
5. **Emergency Halt Dry-Run:** Confirm the White Cell and lead operator share an out-of-band communication channel and know the exact process to terminate listeners within 5 minutes if unplanned impact occurs.

#### Post-Operation Cleanup and Closure Gate

1. **Endpoint Artifact Removal:** Verify removal of every test binary, service, scheduled task, `TCC` exception, or temporary user account introduced during authorized testing.
2. **Identity & OAuth Cleanup:** Revoke any temporary OAuth app registrations, test device registrations, or TAP tokens created during the exercise.
3. **Egress Infrastructure Decommissioning:** Tear down ephemeral redirector VMs, CDN distributions, and DNS records so stale domains cannot be hijacked later.
4. **Evidence Vault Archival:** Seal UTC logs, packet captures, and telemetry screenshots inside an encrypted engagement archive per Phase 6 NDA rules.

---

## 7. Mastery Capstone Project (Capstone MA)

### Project: `Multi-OS Purple-Team Adversary Emulation & Telemetry Validation Dossier`

Design and execute a complete, strictly authorized adversary emulation campaign inside your isolated Tier 2+ Purple-Team Range ([Home Lab Blueprint](../guides/home-lab-blueprint.md)) or an authorized commercial range, covering at least **two distinct OS families** (for example, hardened Windows Server 2025/Windows 11 + Linux `eBPF`/`Tetragon` or macOS `EndpointSecurity`) plus simulated modern identity controls.

#### Required Deliverables

1. **Threat-Led Emulation Plan (`TIBER-EU` / `ATT&CK v20` Style):** Intelligence scenario, scope/kill-date boundaries, White-Cell deconfliction log template, and testable behavioral hypotheses.
2. **Identity & Tiered C2 Architecture Spec:** Documented redirector/decoy architecture (`Sliver`, `Mythic`, or `AdaptixC2`), TLS/`JA4` and sleep-jitter analysis (verified with the Python periodicity analyzer), plus Conditional Access / OAuth / device-code resilience assessment.
3. **Cross-OS Execution & Telemetry Logbook:** UTC-synchronized action log matched side by side against `Sysmon`/`ETW-Ti`, `Tetragon`/`auditd`, or macOS `ES`/Unified Log telemetry captured in `Wazuh`.
4. **Custom Tooling & Detection Rule Pack:** One custom Go, Rust, or Python telemetry/audit utility compiled cleanly with unit tests, plus **at least 3 custom detection rules** (`Wazuh`, `Sigma`, or `Tetragon` TracingPolicy) addressing blind spots discovered during the run.
5. **Executive & Purple-Team Replay Report:** Quantified detection coverage before vs after tuning, remediation architecture for any identity/endpoint gaps, and clean teardown verification.

#### Recommended 4-Week Capstone Execution Sequence

| Week | Sprint Focus | Key Milestone |
|---|---|---|
| **Week 1** | Threat Intel & Range Telemetry Baseline | Stand up isolated Tier 2+ range (`Wazuh`, `Sysmon`, `Tetragon`), write `TIBER-EU`-style plan, and run baseline posture scripts |
| **Week 2** | Identity & Tiered C2 Infrastructure | Deploy gated `nginx`/`Caddy` redirector + `Sliver`/`Mythic`/`AdaptixC2`, verify jitter variance via Python analyzer, audit OAuth/device-code policies |
| **Week 3** | Cross-OS Emulation & Blind-Spot Capture | Execute controlled hypothesis tests across Windows and Linux/macOS, logging UTC timestamps and SHA-256 hashes |
| **Week 4** | Detection Rules, Replay & Final Dossier | Author >= 3 behavioral rules, replay scenarios to prove detection lift, complete cleanup verification, and finalize report |

### Capstone `MA` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **Infrastructure & C2 OPSEC** | Tiered redirector serves benign decoy on unauthorized probes; jitter profile shows controlled variance; isolated team server | Team server exposed directly to scanners; constant zero-jitter callbacks; unverified scope hygiene |
| **Modern Identity Analysis** | Accurately evaluates FIDO2/WHfB origin binding vs OAuth consent, device-code, recovery, or PRT session trust boundaries | Assumes legacy password/SMS phishing or claims FIDO2 can be bypassed via naive reverse proxy |
| **Cross-OS EDR Telemetry Depth** | Correctly maps observed actions to kernel/sensor internals (`ETW-Ti`/`Sysmon`, `ES`/`TCC`, `eBPF`/`Tetragon`/`auditd`) | Treats EDR as a black box without distinguishing user-mode hooks from kernel telemetry |
| **Detection Engineering & Replay** | Ships >= 3 tested detection rules with low-false-positive logic and proves detection on replay | No detection output delivered, or rules trigger only on static tool names/hashes |
| **Deconfliction & Cleanup** | Complete UTC White-Cell ledger with artifact SHA-256 hashes and verified post-exercise cleanup | Unlogged test executions, missing hashes, or leftover persistent artifacts in the range |

---

## 8. Common Operator Pitfalls

1. **Treating Year 2 Red Teaming Like Loud Pentesting:** Running automated scanners or default C2 profiles straight out of the box teaches zero OPSEC and wastes engagement time. Start from a threat hypothesis, test single variables in your local `Wazuh` range first, and understand what every binary and network packet emits.
2. **Assuming FIDO2 Means "Identity Is Solved" (or That AitM Still Works):** Neither extreme is accurate. Classic AitM fails against WebAuthn origin binding, so focus authorized assessments on OAuth illicit consent grants, device-code flows, recovery downgrade logic, and post-auth PRT/device-session boundaries.
3. **Building C2 Infrastructure Without Edge Decoys or Isolation:** Exposing your Team Server directly to internet scanners allows defenders and threat-intel feeds to fingerprint your C2 within hours. Always front operational listeners with hardened `nginx`/`Caddy`/CDN redirectors that return benign decoy responses to unauthorized probes.
4. **Relying on Deprecated or Archived Frameworks:** Continuing to build new operational pipelines around **`HavocFramework/Havoc`** (archived February 20, 2026) accumulates unpatched bugs and dead dependencies. Standardize on actively maintained stacks (`Sliver`, `Mythic`, `AdaptixC2`) and custom Go/Rust/C tooling.
5. **Ignoring User-Mode vs Kernel Telemetry Boundaries:** Assuming an endpoint is blind because a user-mode check was quiet overlooks kernel callbacks, `ETW-Ti` (`PPL`), macOS `EndpointSecurity` `AUTH` events, and Linux `eBPF` (`Tetragon`) probes. Validate detections at the kernel telemetry layer.
6. **Skipping White-Cell Deconfliction Logging:** Failing to record exact UTC timestamps, source egress IPs, and artifact hashes creates panic during live exercises when the SOC cannot separate authorized red-team activity from an actual incident. Log every action deterministically.
7. **Delivering a Breach Narrative Without Detection Rules:** A red-team report that proves "we won" without equipping the Blue Team to detect the path leaves the client exposed to real adversaries. Pair every path with concrete telemetry mappings and replay-tested rules.

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Core Prerequisite: Phase 6](../phases/phase-6-reporting-compliance-and-portfolio.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md) | [Next Track: Track B - White-Box AppSec](track-b-whitebox-appsec-and-code-audit.md)
