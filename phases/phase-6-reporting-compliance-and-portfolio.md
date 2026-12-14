# Phase 6: Legal Governance, Safe AI Workflows, CVSS v4.0 Reporting and Portfolio

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous: Phase 5 - Cloud, K8s, CI/CD and AI](phase-5-cloud-containers-cicd-and-ai.md) | [Study Schedule](../guides/study-schedule.md) | [Next: Elite Specializations](../master-roadmap.md#year-2-elite-specializations-tracks-a-e)

> **Phase 6 Summary:** **Gate `G6`** | **Budget:** Weeks 43-46 (`~100h` at `25h/week`; see [Study Schedule](../guides/study-schedule.md)) | **Prerequisites:** `Gate G5` | **Target Hardware:** Tier 1+ (`8GB` / Apple Silicon ARM64 Workstation or higher)

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. OPSEC, Evidence Hygiene and Cleanup](#6-opsec-evidence-hygiene-and-cleanup)
- [7. Gatekeeper Capstone Project (Gate G6)](#7-gatekeeper-capstone-project-gate-g6)
- [8. Common Beginner Pitfalls](#8-common-beginner-pitfalls)

---

## 1. Mental Model and Why It Matters

An authorized penetration test generates zero organizational value until leadership funds remediation and engineers deploy verified fixes. Across commercial consulting, internal offensive security teams, and Coordinated Vulnerability Disclosure (`CVD`), technical exploitation is only half of the craft. Operators lose client trust, breach contracts, or stall their careers when they operate outside written authorization, leak client evidence into third-party AI tools, miscalculate severity under **`CVSS v4.0`**, leave temporary test artifacts in production, or deliver noisy scanner exports instead of engineering-ready patches.

Phase 6 completes the **Year 1 Core Curriculum (Phases 0-6)** by converting technical depth from Phases 0-5 into commercial execution and verifiable career proof:

1. **Authorization Before Packets:** Master Services Agreements (`MSA`), Statements of Work (`SoW`), and Rules of Engagement (`RoE`) draw the exact legal boundary between lawful security engineering and criminal computer intrusion.
2. **Compliance Alignment Without Checkbox Theater:** Frameworks such as `PCI DSS v4.0.1`, `DORA`, `NIS2`, `SOC 2`, `ISO/IEC 27001:2022`, `FedRAMP`, and `HIPAA` govern *why* organizations buy assessments and *what* evidence auditors require.
3. **NDA-Safe AI Operations:** Pasting raw client logs or code into consumer chatbots violates NDAs instantly; deterministic secret redaction paired with air-gapped local `Ollama`/`vLLM` (or contracted Zero-Data-Retention endpoints) keeps sensitive evidence inside the engagement boundary.
4. **Precision Risk Translation (`CVSS v4.0` + `EPSS v4` + `CISA SSVC`):** Separating intrinsic technical severity, 30-day wild exploitation probability, and organizational action priorities aligns executives and developers around concrete remediation roadmaps.
5. **Proof-of-Work Over Resume Padding:** Hiring managers verify skill through sanitized commercial reports, clean tested open-source tools, and responsible Coordinated Vulnerability Disclosure rather than generic buzzwords.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_1_Mental_Model_and_Why_It_Matters.png" alt="Mental Model and Why It Matters" width="2000"/>

</td></tr></table>
</div>

### Governance, Compliance, Risk Scoring and Reporting Zero-to-Elite Baseline

If you are transitioning from purely technical lab exercises into commercial assessments or Vulnerability Disclosure Programs (`VDPs`), anchor these five operational principles first:

1. **Contractual Authorization Hierarchy (`MSA` -> `SoW` -> `RoE`):** Verbal permission from a developer or an informal chat message carries zero legal protection. The **`MSA`** sets legal liability and confidentiality, the **`SoW`** defines deliverables and timelines, and the **`RoE`** grants operational permission for named IP ranges, cloud accounts, repositories, testing windows, and emergency stop rules.
2. **Compliance-Driven Mandates vs Threat-Led Assurance:** Compliance standards mandate independent testing to prove technical controls work, whereas threat-led testing chains flaws across identity, web, AD, and cloud boundaries. Top-tier operators deliver findings that simultaneously prove real breach impact *and* give auditors clean scoping, independence, and re-test evidence.
3. **Severity (`CVSS v4.0`) vs Exploitation Probability (`EPSS v4`) vs Action (`CISA SSVC`):** A `9.3 Critical` score measures worst-case technical severity, not likelihood of active attack or organizational priority. Modern risk-based vulnerability management combines `CVSS v4.0`, `EPSS v4` (30-day exploitation probability), and `CISA SSVC` decision trees (`Track`, `Track*`, `Attend`, `Act`).
4. **Forensic Chain of Custody & Deterministic Reproducibility:** Synchronize logs to `UTC`, record command outputs cleanly, hash evidence archives (`SHA-256`), and seal raw data inside `age`-encrypted vaults so engineers, legal counsel, or re-test operators can verify every claim months later.
5. **Verifiable Proof-of-Work (`PoW`) Over Credential Padding:** Certificates confirm baseline competency, while a sanitized commercial-style report, clean original security tooling, and root-cause technical write-ups demonstrate how you actually think and communicate on the job.

### Prerequisites and Exit Outcomes

Entering Phase 6 requires clearing **`Gate G5`** (multi-cloud IAM, Kubernetes, CI/CD, and agentic AI assessment). Clearing **`Gate G6`** certifies you as a Year 1 Core graduate and unlocks all five Year 2+ specialization tracks ([Year 2 Elite Specializations](../master-roadmap.md#year-2-elite-specializations-tracks-a-e)). Before completing Phase 6, you will be able to:

- Validate `MSA`/`SoW`/`RoE` authorization artifacts, regulatory testing mandates (`PCI DSS v4.0.1`, `DORA`/`TLPT`, `NIS2`, `SOC 2`, `ISO 27001:2022`, `FedRAMP`, `HIPAA`), cloud provider rules, and real-world intrusion stop protocols before sending packets.
- Run deterministic PII/secret redaction and `gitleaks` gates before touching air-gapped `Ollama` or contracted ZDR endpoints, while strictly avoiding LLM math hallucinations on `CVSS v4.0` scores.
- Compute, validate, and defend FIRST **`CVSS v4.0`** (`CVSS-B`, `CVSS-BT`, `CVSS-BE`, `CVSS-BTE`) vectors paired with `EPSS v4`, `CISA SSVC`, 30/60/90-day executive roadmaps, developer patch diffs, and 15-minute live stakeholder debriefs.
- Execute full engagement cleanup, `age` evidence sealing, re-test attestations (`LoA`), `RFC 9116` / `ISO 29147` Coordinated Vulnerability Disclosure (`CVD`), and publish high-signal Proof-of-Work artifacts.

---

## 2. Core Internals and Theory

### 2.1 Legal Authorization, Commercial Scoping and Regulatory Compliance

No technical talent shields an operator who exceeds written authorization. Every commercial engagement rests on three interlocking governance documents:

| Document / Policy | Primary Purpose | Mandatory Elements You Must Verify Before Start |
|---|---|---|
| **Master Services Agreement (`MSA`)** | Governs the overarching legal relationship | Liability caps, indemnification, confidentiality/NDA clauses, data retention/destruction obligations, governing jurisdiction. |
| **Statement of Work (`SoW`)** | Defines project deliverables and commercial terms | Assessment archetype (`Black`/`Gray`/`White-Box`), start/end dates, report delivery milestones, re-testing window, pricing and acceptance criteria. |
| **Rules of Engagement (`RoE`)** | Operational safety contract signed by technical owners | Explicit in-scope CIDRs/FQDNs/cloud accounts/repos, **explicit out-of-scope exclusions**, testing time windows, prohibited tactics (DoS, physical social engineering, destructive payloads), tester source IPs for deconfliction, and **24/7 emergency escalation contacts**. |

#### Commercial Assessment Archetypes

| Archetype | Information & Access Provided | Optimal 2027 Use Case |
|---|---|---|
| **Black-Box (External ASM)** | Zero prior architecture docs or credentials; public domains/ASNs only | Validating unauthenticated perimeter exposure, shadow assets, and realistic initial reconnaissance. |
| **Gray-Box / Assumed Breach** | Architecture diagrams, test accounts across roles (`User`, `Admin`), or initial internal/cloud foothold | **Highest commercial ROI:** maximizes time spent uncovering BOLA/IDOR, AD CS, cloud IAM, and MCP tool-boundary flaws. |
| **White-Box (Source / IaC-Assisted)** | Full source repository, Terraform/Kubernetes manifests, OpenAPI specs, and staging creds | Deep code-to-runtime verification, CI/CD OIDC audits, and eliminating blind-spot assumptions (`Track B` bridge). |
| **Purple-Team Exercise** | Shared attacker + defender live telemetry screen (`Wazuh`, `CloudTrail`, `Sysmon`, EDR) | Validating whether high-risk attack chains trigger real SOC alerts and tuning detection rules immediately. |

#### Criminal Boundaries, Third-Party Cloud Policies & Active-Intrusion Stop Protocol

- **Criminal Authorization Statutes:** Laws such as the **U.S. Computer Fraud and Abuse Act (`CFAA`)**, the **UK Computer Misuse Act (`CMA`)**, and the **EU Directive `2013/40/EU`** criminalize both unauthorized access *and* exceeding authorized access. Never pivot into an out-of-scope domain, partner network, or unapproved third-party SaaS tenant even if you uncover credentials for it.
- **Third-Party Cloud & SaaS Authorization:** Hosting workloads on AWS, Azure, or GCP does not authorize testing shared provider infrastructure. Confirm every cloud check stays strictly inside customer-owned resources:

| Cloud Provider | Generally Permitted on Customer-Owned Assets | Strictly Prohibited (Out of Bounds) |
|---|---|---|
| **AWS** | Testing customer-owned EC2, Lambda, API Gateway, S3, EKS, and IAM configurations inside authorized accounts | DNS zone walking (`Route 53`), flooding/DoS, probing shared AWS hypervisors, testing other tenants |
| **Microsoft Azure / Entra** | Authorized testing of customer subscriptions, App Services, Key Vaults, AKS, and customer Entra ID app configurations | Stress-testing shared Microsoft Graph/Entra login endpoints, phishing Microsoft staff, cross-tenant probing |
| **Google Cloud (GCP)** | Testing customer-deployed GCE, Cloud Run, GKE workloads, and IAM bindings inside authorized projects | Probing shared Google infrastructure, resource exhaustion tests, unauthorized testing against other GCP projects |

- **Active-Intrusion / Real Threat-Actor Discovery Protocol:** During real assessments, you will occasionally discover pre-existing web shells, unauthorized admin accounts, or active attacker C2 beacons. Execute this exact stop protocol immediately:
  1. **Stop Active Exploitation on That Asset:** Do not delete, overwrite, or interact with the attacker binary or modify volatile memory/logs.
  2. **Record Read-Only Triage Metadata:** Capture exact `UTC` timestamp, hostname/IP, file path, and read-only `SHA-256` hash (if safe without altering timestamps).
  3. **Escalate Out-of-Band Immediately:** Call the RoE primary emergency incident contact so the client's DFIR/SOC team takes over evidence preservation before resuming any authorized scope elsewhere.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_2_Criminal_Boundaries_Third-Party_Cloud_Policies_and_Active-Intrusion_Stop_Protocol.png" alt="Criminal Boundaries, Third-Party Cloud Policies and Active-Intrusion Stop Protocol" width="800"/>

</td></tr></table>
</div>

#### Pre-Engagement RoE Verification Checklist

Never launch active enumeration until every item below is signed and stored inside `00-governance/`:

1. **Exact Technical Scope:** Explicit IPv4/IPv6 CIDRs, FQDNs, API base paths, cloud Account/Subscription/Project IDs, and Git repository URLs.
2. **Explicit Exclusions:** Production billing databases, unapproved SaaS SSO tenants, OT/ICS safety systems, and fragile legacy hosts.
3. **Authorized Windows & Rate Caps:** Approved `UTC` testing hours, maintenance windows, and maximum scanner concurrency limits.
4. **Tester Egress & Deconfliction:** Static VPN/jump-host egress IPs and agreed HTTP `User-Agent` or custom correlation header shared with the client SOC.
5. **Emergency Escalation Contacts:** Direct phone/out-of-band reachability for primary and backup client incident owners.
6. **Regulatory / BAA Prerequisites:** Signed `BAA` if `ePHI` (`HIPAA`) is present, or `CDE` boundary confirmation (`PCI DSS v4.0.1`).

#### 2027 Regulatory and Enterprise Compliance Penetration Testing Matrix

Enterprise buyers rarely test solely out of curiosity; most commercial engagements satisfy one or more regulatory or audit mandates:

| Framework / Regulation | Penetration Testing Mandate & Cadence | Key Evidence & Deliverables Auditors Require |
|---|---|---|
| **`PCI DSS v4.0.1` (`Req. 11.4`)** | Mandatory annual internal + external pentesting (`11.4.3`/`11.4.4`) and after any significant change; **CDE Segmentation Testing** annually for merchants (`11.4.5`) and **every 6 months** for service providers (`11.4.6`) | Documented methodology (`NIST SP 800-115`/`PTES`/`OWASP`), proof of tester organizational independence, segmentation isolation proof, and verified re-test of all exploitable findings |
| **EU `DORA` & `TLPT` (`TIBER-EU`)** | Regular ICT vulnerability/penetration testing for EU financial entities; **Threat-Led Penetration Testing (`TLPT`)** at least every 3 years on live critical production systems for designated institutions | Intelligence-led threat scenarios, purple-team control validation, formal remediation tracking, and regulatory attestation |
| **EU `NIS2` & `CRA`** | Essential/important entities must validate security control effectiveness (`NIS2`); digital product vendors face **Cyber Resilience Act (`CRA`)** vulnerability testing and Coordinated Vulnerability Disclosure rules | Technical test records, vulnerability handling (`ISO 30111`) logs, and public `CVD` contact (`RFC 9116` `security.txt`) |
| **`SOC 2` (`CC4.1` / `CC7.1`)** | Not explicitly named in statute, yet universally expected annually by CPA auditors and enterprise procurement teams | Annual third-party test report + clean **Letter of Attestation (`LoA`)** proving external/app defenses and timely remediation |
| **`ISO/IEC 27001:2022` (`A.8.8` / `A.8.29`)** | Risk-driven technical vulnerability evaluation (`Annex A 8.8`) and security testing in development lifecycles (`Annex A 8.29`); annual third-party testing is standard practice | Scope aligned to ISMS Statement of Applicability, severity tracking, and verified patch closure |
| **`FedRAMP` (`3PAO`) & `HIPAA`** | Independent `3PAO` multi-vector testing required for initial authorization and annual `ConMon` (`FedRAMP`); periodic technical evaluation under `45 CFR 164.308(a)(8)` (`HIPAA`) | Strict `3PAO` independence rules (`FedRAMP`), and signed **Business Associate Agreement (`BAA`)** before touching any `ePHI` system (`HIPAA`) |

> **Full Technical Report vs Customer-Facing Letter of Attestation (`LoA`):** Never advise a client to email their full technical penetration test report (containing exact exploit payloads and internal endpoints) to prospective sales customers. Deliver two distinct artifacts: the **confidential Full Technical Report** (for engineering and internal security) and a **1-2 page signed Letter of Attestation (`LoA`)** stating engagement dates, verified in-scope targets, methodology, tester independence, and post-retest severity summary without exposing exploit details.

---

### 2.2 Safe AI-Assisted Reporting and Client NDA Governance

Large Language Models accelerate grammar editing, executive summarization, and patch formatting, yet **a single careless paste breaks client NDAs permanently**. Apply four non-negotiable operational controls on every engagement:

1. **Zero Client Data in Public or Consumer LLMs:** Never paste client PII, raw credentials, JWTs, API keys, internal hostnames, client domain names, Burp captures, screenshots, or proprietary source code into consumer chat interfaces or non-enterprise accounts that retain prompts or train models.
2. **Air-Gapped Local Inference vs Contracted Zero-Data-Retention (`ZDR`) APIs:**
   - **Strictest Default (Air-Gapped Local):** Run quantized models locally via **`Ollama`** or **`vLLM`** inside an offline workstation or isolated VLAN whenever client contracts restrict external sub-processors.
   - **Contracted Enterprise `ZDR`:** Use external enterprise APIs solely when the signed `MSA`/NDA permits sub-processors *and* the vendor contract guarantees Zero Data Retention (zero prompt logging, zero training, zero human review).
3. **Deterministic Redaction & Injection Hygiene Before Ingestion:** Run the automated Python secret/PII redactor (Section 3.1) and `gitleaks` *before* sending sanitized Markdown drafts to an AI assistant. Additionally, never ask an AI agent wired with filesystem/MCP tools to summarize raw unredacted target HTTP headers, OpenAPI descriptions, or logs directly (mitigating indirect prompt injection from target strings).
4. **Never Outsource `CVSS v4.0` Math or PoC Verification to an LLM:** LLMs routinely miscalculate `CVSS v4.0` scores because FIRST uses a 270-row `MacroVector` lookup table rather than simple weights, and LLMs fabricate non-existent CLI flags (`LLM09:2025`). Always calculate `CVSS v4.0` scores via FIRST's official calculator, `SysReptor`, or `RedHatProductSecurity/cvss`, and verify every PoC command manually.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_3_Safe_AI-Assisted_Reporting_and_Client_NDA_Governance.png" alt="Safe AI-Assisted Reporting and Client NDA Governance" width="1700"/>

</td></tr></table>
</div>

| AI Deployment Tier | Contractual NDA Requirement | Permitted Input After Redaction | Strictly Prohibited Input |
|---|---|---|---|
| **Air-Gapped Local (`Ollama` / `vLLM`)** | Allowed unless client contract explicitly bans all local ML tooling | Sanitized Markdown drafts, anonymized architecture notes, template formatting | Unredacted customer PII tables or raw credential dumps |
| **Enterprise `ZDR` API (Signed `DPA`)** | Explicit `MSA`/NDA sub-processor approval + contractual Zero Data Retention | Strictly redacted, placeholder-only prose for grammar or executive polish | Client names, internal hostnames, proprietary source code, tokens, screenshots |
| **Public / Consumer LLM Web UI** | Never authorized for commercial client engagements | Public open-source documentation or generic non-client syntax questions only | **Any** client finding, vulnerability detail, domain, code snippet, or log |

---

### 2.3 Verified CVSS v4.0, EPSS v4 and CISA SSVC Risk Translation

Published by **FIRST** (`https://www.first.org/cvss/v4.0/specification-document`), **`CVSS v4.0`** replaces legacy `CVSS v3.1` with finer technical precision, explicit separation between the vulnerable component and downstream systems, and optional threat/environmental/operational context.

#### The Four `CVSS v4.0` Metric Groups and Mandatory Nomenclature

| Metric Group | Purpose | Required vs Optional |
|---|---|---|
| **Base (`B`)** | Intrinsic technical characteristics of the vulnerability independent of time or environment | **Mandatory** |
| **Threat (`T`)** | Real-world exploitation activity via **Exploit Maturity (`E`)** | Optional (refines Base) |
| **Environmental (`E`)** | Modified Base metrics (`MAV`..`MSA`) + Security Requirements (`CR`, `IR`, `AR`) tailored to the client's environment | Optional (tailors to client) |
| **Supplemental (`S`)** | Extrinsic operational context (`S`, `AU`, `R`, `V`, `RE`, `U`); **never alters numeric score** | Optional (metadata only) |

FIRST mandates stating the exact **CVSS v4.0 Nomenclature** beside every numeric score:
- **`CVSS-B`**: Base metrics only.
- **`CVSS-BT`**: Base + Threat metrics.
- **`CVSS-BE`**: Base + Environmental metrics.
- **`CVSS-BTE`**: Base + Threat + Environmental metrics (the commercial gold standard when client asset criticality and exploit maturity are known).

| Qualitative Severity Rating | `CVSS v4.0` Score Range | Standard Commercial SLA Guidance (Customize per `SoW`) |
|---|---|---|
| **`None`** | `0.0` | Informational hardening observation; track in engineering backlog |
| **`Low`** | `0.1 - 3.9` | Remediate during scheduled quarterly maintenance |
| **`Medium`** | `4.0 - 6.9` | Remediate within 30 to 90 days |
| **`High`** | `7.0 - 8.9` | Remediate within 7 to 30 days |
| **`Critical`** | `9.0 - 10.0` | Immediate emergency mitigation / hotfix within 24 to 72 hours |

#### Key Technical Upgrades Over `CVSS v3.1` and All 11 Base Metrics

| Area | `CVSS v3.1` (Legacy) | `CVSS v4.0` (2027 Standard) | Why It Matters in Commercial Reports |
|---|---|---|---|
| **Impact Scope** | Single binary `Scope` (`U`/`C`) flag | Separate **Vulnerable System (`VC`/`VI`/`VA`)** and **Subsequent System (`SC`/`SI`/`SA`)** metrics | Accurately models pivoting (for example an SSRF or CI/CD flaw compromising downstream cloud IAM without distorting local impact). |
| **Exploitability** | `AC` merged complexity + preconditions | New **`Attack Requirements (AT)`** (`N` None / `P` Present) alongside `AC` (`L`/`H`) | Separates race-condition or deployment-dependent bugs (`AT:P`) from reliably deterministic flaws (`AT:N`). |
| **User Interaction** | Binary `UI` (`N`/`R`) | Three-state **`User Interaction (UI)`**: `N` (None), `P` (Passive), `A` (Active) | Distinguishes stored XSS firing on page load (`UI:P`) from multi-click OAuth consent coercion (`UI:A`). |
| **Threat Metrics** | `E`, `RL` (Remediation), `RC` (Confidence) | Streamlined solely to **`Exploit Maturity (E)`** (`X`, `A` Attacked, `P` POC, `U` Unreported) | Removes stale remediation/confidence guesswork and reflects real exploit availability. |
| **Supplemental Context** | Not present | Six metrics: **`Safety (S)`**, **`Automatable (AU)`**, **`Recovery (R)`**, **`Value Density (V)`**, **`Vulnerability Response Effort (RE)`**, **`Provider Urgency (U)`** | Gives engineers and executives wormability (`AU:Y`), concentration (`V:C`), and fix effort (`RE:M`) without gaming the numeric score. |

Reference summary of all **11 mandatory Base Metrics** (strictly ordered from `AV` to `SA` in every `CVSS:4.0/...` vector string):

| Metric | Category | Allowed Values | Operator Selection Rule |
|---|---|---|---|
| **`AV`** | Attack Vector | `N` (Network), `A` (Adjacent), `L` (Local), `P` (Physical) | Network-reachable APIs/web apps = `N`; same-VLAN L2/Wi-Fi = `A`; local shell = `L` |
| **`AC`** | Attack Complexity | `L` (Low), `H` (High) | Reliable exploit without target-specific evasion/brute-force = `L`; target-specific secrets/bypass needed = `H` |
| **`AT`** | Attack Requirements | `N` (None), `P` (Present) | Deterministic execution = `N`; requires winning a tight race condition or rare deployment precondition = `P` |
| **`PR`** | Privileges Required | `N` (None), `L` (Low), `H` (High) | Unauthenticated = `N`; standard user/low-priv role = `L`; admin-level prior privilege = `H` |
| **`UI`** | User Interaction | `N` (None), `P` (Passive), `A` (Active) | Zero victim action = `N`; passive view/page load = `P`; victim must click consent/submit/override warning = `A` |
| **`VC` / `VI` / `VA`** | Vulnerable System Impact | `H` (High), `L` (Low), `N` (None) | Direct Confidentiality, Integrity, and Availability impact on the vulnerable component itself |
| **`SC` / `SI` / `SA`** | Subsequent System Impact | `H` (High), `L` (Low), `N` (None) | Downstream Confidentiality, Integrity, and Availability impact on other systems (cloud IAM, users, DBs); `MSI`/`MSA` also allow `S` (`Safety`) in Environmental |

#### Under the Hood: Equivalence Groups (`EQ1`-`EQ6`), `MacroVector` Lookup and `E:X` Behavior

Unlike `CVSS v3.1`, `CVSS v4.0` does not compute scores via a closed-form algebraic formula. FIRST groups metrics into **6 Equivalence Groups (`EQ1`-`EQ6`)**:
- **`EQ1` (`AV`, `PR`, `UI`):** Overall exploitability reachability (`0`, `1`, `2`).
- **`EQ2` (`AC`, `AT`):** Complexity and deployment preconditions (`0`, `1`).
- **`EQ3` (`VC`, `VI`, `VA`):** Vulnerable system impact (`0`, `1`, `2`).
- **`EQ4` (`SC`, `SI`, `SA`):** Subsequent downstream system impact (`0`, `1`, `2`).
- **`EQ5` (`E`):** Threat / Exploit Maturity (`0` = `E:A` or `E:X`, `1` = `E:P`, `2` = `E:U`).
- **`EQ6` (`VC`/`VI`/`VA` + `CR`/`IR`/`AR`):** Security requirements weighting (`0`, `1`).

Those six levels form a 6-digit **`MacroVector`** key into FIRST's master **270-row expert-ranked lookup table**, followed by proportional severity-distance interpolation down from the highest vector in that equivalence class. **Crucial operator insight:** when Threat metric `E` is omitted or set to `E:X` (as in `CVSS-B`), FIRST assumes worst-case **`E:A` (`EQ5=0`, Actively Attacked)**. When you supply verified pentest PoC status (`E:P`) under `CVSS-BT` or `CVSS-BTE`, `EQ5` shifts to `1`, lowering the numeric score deterministically.

#### Reference-Verified `CVSS v4.0` Worked Vectors (All Validated Against FIRST `MacroVector` Engine)

| Engagement Scenario | Exact `CVSS:4.0` Vector String | Nomenclature | Verified Score & Rating |
|---|---|---|---|
| **Cross-Tenant API BOLA + Cloud Role Pivot** *(Base worst-case)* | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N` | `CVSS-B` | **`9.3` (`Critical`)** |
| **Same BOLA + Cloud Pivot** *(Active exploitation observed `E:A`)* | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:A/CR:H/IR:H/AR:M/S:N/AU:Y/R:U/V:C/RE:M/U:Red` | `CVSS-BTE` | **`9.3` (`Critical`)** |
| **Same BOLA + Cloud Pivot** *(Pentest PoC only `E:P`)* | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:P/CR:H/IR:H/AR:M/S:N/AU:Y/R:U/V:C/RE:M/U:Red` | `CVSS-BTE` | **`8.4` (`High`)** |
| **Unauthenticated SSRF to Downstream Cloud IAM** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:N` | `CVSS-B` | **`9.3` (`Critical`)** |
| **HTTP/2 Single-Packet Race Condition** *(Precondition `AT:P`)* | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N` | `CVSS-B` | **`6.0` (`Medium`)** |
| **Stored XSS on Support View** *(Passive view `UI:P`)* | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` | `CVSS-B` | **`5.3` (`Medium`)** |
| **Multi-Click OAuth Consent Phishing** *(Active click `UI:A`)* | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` | `CVSS-B` | **`5.1` (`Medium`)** |

#### Integrating `CVSS v4.0` With `EPSS v4`, `CISA SSVC` and Chained Attack Narratives

FIRST explicitly states that `CVSS v4.0` measures technical severity and should not drive remediation priority in isolation. Pair `CVSS v4.0` with **`EPSS v4`** (`https://www.first.org/epss`) and **`CISA SSVC`** (`https://www.cisa.gov/stakeholder-specific-vulnerability-categorization-ssvc`):

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_4_Integrating_CVSS_v4.0_With_EPSS_v4_CISA_SSVC_and_Chained_Attack_Narratives.png" alt="Integrating CVSS v4.0 With EPSS v4, CISA SSVC and Chained Attack Narratives" width="850"/>

</td></tr></table>
</div>

| Framework | Core Question Answered | Output Nature | Commercial Pentest Role |
|---|---|---|---|
| **`CVSS v4.0`** | How severe is the flaw technically (including downstream `SC`/`SI`/`SA` impact)? | Static (`0.0-10.0` + `CVSS-B`/`BTE`) | Scores every custom app, AD, cloud, and AI finding deterministically |
| **`EPSS v4`** | What is the probability (`0.0-1.0`) this known CVE is exploited in the wild in the next 30 days? | Dynamic daily ML prediction | Contextualizes exposed CVE findings (e.g., outdated `Ingress`/`GitLab`/VPN CVEs) |
| **`CISA SSVC`** | Given exposure, exploit status, and mission criticality, what operational action is required? | Decision category (`Track`, `Track*`, `Attend`, `Act`) | Aligns engineering SLAs objectively beyond raw numeric score thresholds |

- **Scoring Chained Attack Paths Without Inflating Individual Bugs:** Never artificially inflate a `Low` SSRF metadata check or `Medium` CI/CD tag pin into `Critical` individually if standalone impact is bounded. Instead, score each underlying root-cause ticket honestly under `CVSS v4.0`, and present an **Overarching Chained Attack Path Narrative** in the Executive Summary demonstrating how three `Medium`/`High` weaknesses combined to breach Domain Admin or production cloud storage.

#### Dual-Audience Translation, 30/60/90-Day Roadmap and Live Stakeholder Debriefs

A commercial finding must serve two completely different readers without diluting either audience:

| Audience | What They Need to Read | What Ruins Credibility |
|---|---|---|
| **Executives / CISO / Risk Owners** | Business asset at risk, realistic breach narrative, regulatory/financial exposure (`PCI`/`SOC 2`/`DORA`), systemic root causes, and a prioritized **30/60/90-day remediation roadmap**. | Dumping 15 pages of raw `nmap` XML, base64 payloads, and unexplained acronyms (`AS-REP`, `H2.TE`) in the Executive Summary. |
| **Developers / Cloud & Platform Engineers** | Exact affected endpoint/file/IAM policy, minimal deterministic reproduction steps (`curl`/Python script), architectural root cause, **minimal clean patch diff**, and an automated regression test command. | Copy-pasting generic boilerplate ("sanitize all inputs and apply least privilege") detached from the actual framework or cloud IaC stack. |

Include a concrete **30/60/90-Day Remediation Roadmap** inside the Executive Summary:

| Horizon | Target Scope | Example Actions |
|---|---|---|
| **Immediate (`0-7 Days`)** | `Critical` (`9.0-10.0`), `SSVC Act` & active exposures | Revoke leaked CI/CD or cloud keys, disable broken public endpoints, apply emergency WAF/IAM deny guardrails. |
| **Short-Term (`8-30 Days`)** | `High` (`7.0-8.9`) & systemic auth gaps | Enforce tenant-ID authorization middleware, set `IMDSv2` `HopLimit=1`, enforce AD CS `StrongCertificateBindingEnforcement=2`. |
| **Strategic (`31-90 Days`)** | `Medium` & architectural hardening | Pin all GitHub Actions by 40-char SHA, enforce Kubernetes `PSS Restricted` + `hostUsers: false`, add `promptfoo` CI gates for RAG/MCP apps. |

- **15-Minute Live Executive & Engineering Debrief Structure:** Commercial roles (and practical exams like `TCM PNPT`) evaluate live readout clarity:
  1. **Minutes `0-4` (Executive Posture & Scope Summary):** Re-state RoE scope, headline breach outcome in plain business language, and systemic control themes (not individual CVEs).
  2. **Minutes `4-11` (Chained Attack Narrative & Top Root Causes):** Walk through the primary end-to-end attack path (`External` -> `API/AD` -> `Cloud/AI`) and explain why fixing 2-3 systemic root causes breaks the entire chain.
  3. **Minutes `11-15` (Immediate Quick Wins, Re-Test Plan & Q&A):** Confirm 0-7 day fixes, review re-test scheduling, and answer developer/CISO questions without defensiveness.

---

### 2.4 Commercial Reporting Architecture, CVD and Proof-of-Work Portfolio

#### `SysReptor` vs `Obsidian` + `Pandoc` / `Eisvogel`

- **`SysReptor` (Recommended Commercial Standard):** Open-source Markdown-first pentest reporting platform (`https://github.com/Syslifters/sysreptor`) with native FIRST **`CVSS v4.0`** calculators, reusable finding templates, multi-author review locking, `reptor` CLI integration (`https://github.com/Syslifters/reptor`), and deterministic PDF rendering.
- **`Obsidian` + `Pandoc` + `Eisvogel` (Lightweight Offline Fallback):** Author findings locally inside an encrypted `Obsidian` vault and compile polished PDFs offline with `Pandoc` and the `Eisvogel` LaTeX template (`https://github.com/Wandmalfarbe/pandoc-latex-template`) on constrained or strictly air-gapped Tier 1 hardware.

Standardize every engagement workspace so governance docs, raw evidence, redactions, and final PDFs never mix:

```text
engagement-2027-clientco/
|-- 00-governance/       # Signed MSA, SoW, RoE, Tester IPs, Cleanup Log
|-- 01-notes/            # Obsidian vault (hosts, identity graph, attack paths)
|-- 02-evidence/         # Raw PCAPs, HTTP captures, unredacted screenshots (age-encrypted)
|-- 03-redacted/         # Sanitized Markdown drafts + opaque-redacted screenshots (gitleaks clean)
`-- 04-deliverables/     # Final SysReptor/Pandoc PDF report + LoA + Executive deck + Re-test log
```

```bash
# Optional SysReptor reptor CLI workflow (run against authorized self-hosted instance)
# export REPTOR_SERVER="https://sysreptor.internal.invalid"
# export REPTOR_TOKEN="<project-scoped-api-token>"
# reptor note --upload 03-redacted/evidence-notes.md
# reptor finding --from-file 03-redacted/f01-bola-cloud-pivot.toml
# reptor export --format pdf --output 04-deliverables/clientco-pentest-2027.pdf
```

#### Root-Cause Clustering & 6-Point Report Quality Self-Audit

Never file 25 separate findings for 25 endpoints sharing one missing authorization decorator; cluster them into **one architectural finding** with an affected-endpoints table. Before shipping any report PDF, pass all six QA gates:

1. Every finding states **what is broken**, **where it lives**, **how to reproduce it deterministically**, and **what business risk results**.
2. Every `CVSS v4.0` vector passes exact FIRST metric ordering (`validate_cvss4.py`), includes explicit `CVSS-B`/`BT`/`BE`/`BTE` nomenclature, and aligns with prose preconditions (`AT`, `UI`, `VC`/`SC`).
3. All screenshot redactions are solid opaque fills (`0` blur/pixelation), metadata (`EXIF`/OS usernames) is stripped, and `gitleaks` reports `0` leaks in `03-redacted/`.
4. Duplicate symptoms are clustered under systemic root causes rather than inflating finding counts.
5. Every remediation section provides a minimal working code/config diff and regression verification command.
6. The Executive Summary contains zero raw command dumps and closes with a realistic 30/60/90-day remediation roadmap.

#### Coordinated Vulnerability Disclosure (`CVD`), `RFC 9116` (`security.txt`) and `ISO/IEC 29147` / `30111`

When practicing outside employer engagements on public Vulnerability Disclosure Programs (`VDPs`) or Safe Harbor scopes:

1. **Verify `RFC 9116` `/.well-known/security.txt` and Scope Policy:** Check `https://<target>/.well-known/security.txt` (`https://www.rfc-editor.org/rfc/rfc9116`) or platform Safe Harbor rules (`HackerOne`, `Bugcrowd`, `Intigriti`) before sending a single probe. Under `RFC 9116`, only two fields are mandatory: **`Contact:`** (`mailto:` or `https://`) and **`Expires:`** (ISO-8601 UTC timestamp, recommended `<= 1 year`). Respect optional **`Policy:`**, **`Encryption:`** (PGP key URL for encrypting PoCs), **`Canonical:`**, and **`Preferred-Languages:`** directives.
2. **Understand Vendor Disclosure Standards (`ISO/IEC 29147` & `ISO/IEC 30111`):** **`ISO/IEC 29147`** governs external vulnerability intake and public advisory coordination, while **`ISO/IEC 30111`** governs internal vendor triage, root-cause analysis, and patch development (increasingly mandated alongside `RFC 9116` under the EU **Cyber Resilience Act (`CRA`)**).
3. **Strict Safe Harbor & Non-Extraction Discipline:** Prove impact with the **minimum benign proof possible** (for example reading your own test account's canary record or `whoami` output rather than downloading customer PII tables), never make public disclosure demands or conditional payment threats, and honor coordinated embargo timelines until vendor patches ship.

#### Proof-of-Work (`PoW`) Career & Technical Interview Engineering

Hiring panels evaluate candidates on three verifiable artifacts rather than generic bullet lists:

| Portfolio Artifact | Strong Hiring Signal | Weak Signal to Avoid |
|---|---|---|
| **Sanitized Commercial Sample Report** | Realistic scope, verified `CVSS v4.0` (`CVSS-BTE`), chained findings, patch diffs, SOC telemetry mapping, cleanup appendix | Copy-pasted automated `Nessus`/`Nuclei` exports with zero narrative |
| **Original Open-Source Security Tool** | Solves real assessment friction (`Gate G1` recon CLI, `CVSS v4.0` validator, CI/CD auditor), clean CLI flags, unit tests, clear README | Forks of existing tools with 2-line README edits or hard-coded credentials |
| **Deep Technical Root-Cause Writeup** | Explains protocol/code root cause, exploit constraint, and patch verification cleanly | Screenshot-heavy walkthroughs of beginner CTF rooms showing only flags |

Pair your portfolio selectively with practical report-intensive exams listed in [Certifications](../resources/certifications.md) (`HTB CPTS`, `HTB CWES`, `TCM PNPT`, `TryHackMe PT1`, `OffSec OSCP+`) and prepare to defend your sample report in technical interviews: explain *why* you chose `AT:N` vs `AT:P`, *how* you validated a patch via regression tests, and *what* log fields SOC analysts would alert on.

---

## 3. Repeatable Methodology

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_5_Repeatable_Methodology.png" alt="Repeatable Methodology" width="1700"/>

</td></tr></table>
</div>

Execute these six repeatable stages on every commercial engagement and `Gate G6` deliverable:
1. **Pre-Test Governance Gate:** Archive signed `MSA`, `SoW`, and `RoE` in `00-governance/`, confirm deconfliction IPs, and initialize an encrypted evidence vault.
2. **Structured Evidence Capture:** Save UTC-timestamped terminal logs, HTTP requests/responses, and screenshots inside per-finding folders (`02-evidence/F-01/`).
3. **Deterministic Redaction & NDA Hygiene:** Run `redact_draft.py` and `gitleaks` on draft Markdown *before* any local `Ollama` prose polish.
4. **Root-Cause Clustering & `CVSS v4.0` Scoring:** Merge duplicate symptoms into systemic root causes, validate every `CVSS:4.0/...` vector with `validate_cvss4.py`, and compute exact scores via FIRST / `SysReptor` / `RedHatProductSecurity/cvss`.
5. **Dual-Audience Authoring & Peer QA:** Export the `SysReptor` (or `Pandoc`/`Eisvogel`) report plus customer-facing `LoA`, verifying all diffs, redactions, and telemetry mappings.
6. **Client Debrief, Cleanup & Re-Test:** Deliver the 15-minute readout, confirm removal of every test artifact (Section 6.1), seal raw evidence with `age`, and issue a signed re-test verification table after fixes deploy.

### 3.1 Automated Secret and PII Redactor for Report Drafts (Python 3)

Run this stdlib-only Python 3 CLI on draft Markdown notes before feeding sanitized text into local `Ollama` or external review workflows:

```python
#!/usr/bin/env python3
"""Deterministic secret and PII redactor for penetration test report drafts."""

import argparse
import re
from pathlib import Path

REDACTION_RULES: list[tuple[str, re.Pattern[str], str]] = [
    (
        "PEM Private Key Block",
        re.compile(r"-----BEGIN [A-Z0-9 ]*PRIVATE KEY-----[\s\S]*?-----END [A-Z0-9 ]*PRIVATE KEY-----"),
        "[REDACTED_PRIVATE_KEY_BLOCK]",
    ),
    (
        "Bearer / JWT Token",
        re.compile(r"(?i)(Bearer\s+)[A-Za-z0-9\-_=]+\.[A-Za-z0-9\-_=]+\.?[A-Za-z0-9\-_.+/=]*"),
        r"\1[REDACTED_JWT]",
    ),
    (
        "AWS Access Key ID",
        re.compile(r"\b(?:AKIA|ASIA)[0-9A-Z]{16}\b"),
        "[REDACTED_AWS_KEY_ID]",
    ),
    (
        "GitHub / Slack / GCP OAuth Token",
        re.compile(r"\b(?:ghp_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{20,}|xox[baprs]-[A-Za-z0-9-]+|ya29\.[A-Za-z0-9\-_]+)\b"),
        "[REDACTED_API_TOKEN]",
    ),
    (
        "Email Address",
        re.compile(r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"),
        "[REDACTED_EMAIL]",
    ),
    (
        "RFC1918 Internal IPv4",
        re.compile(r"\b(?:10\.\d{1,3}\.\d{1,3}\.\d{1,3}|192\.168\.\d{1,3}\.\d{1,3}|172\.(?:1[6-9]|2\d|3[01])\.\d{1,3}\.\d{1,3})\b"),
        "[REDACTED_INTERNAL_IP]",
    ),
]


def redact_text(content: str) -> tuple[str, dict[str, int]]:
    """Apply deterministic regex redactions and return updated text plus match counts."""
    counts: dict[str, int] = {}
    sanitized = content
    for label, pattern, replacement in REDACTION_RULES:
        sanitized, num = pattern.subn(replacement, sanitized)
        if num > 0:
            counts[label] = num
    return sanitized, counts


def main() -> int:
    parser = argparse.ArgumentParser(description="Redact secrets and PII from Markdown report drafts")
    parser.add_argument("--input", required=True, help="Input Markdown draft path")
    parser.add_argument("--output", required=True, help="Sanitized Markdown output path")
    args = parser.parse_args()

    src = Path(args.input)
    if not src.is_file():
        raise SystemExit(f"[!] Input file not found: {src}")

    raw_text = src.read_text(encoding="utf-8")
    clean_text, summary = redact_text(raw_text)
    Path(args.output).write_text(clean_text, encoding="utf-8")

    total = sum(summary.values())
    print(f"[+] Wrote sanitized draft to {args.output} ({total} total redactions)")
    for rule_name, hit_count in summary.items():
        print(f"    - {rule_name}: {hit_count}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.2 FIRST `CVSS v4.0` Vector Syntax and Nomenclature Validator (Python 3)

Never ship a report containing typos, out-of-order metrics, or missing Base fields in `CVSS:4.0/...` vectors. Run this stdlib-only validator across your Markdown report drafts (`validate_cvss4.py`) before generating the final PDF:

```python
#!/usr/bin/env python3
"""Validate CVSS v4.0 vector syntax, metric ordering, allowed values, and FIRST nomenclature."""

import argparse
import re
from pathlib import Path

BASE_ORDER = ["AV", "AC", "AT", "PR", "UI", "VC", "VI", "VA", "SC", "SI", "SA"]
FULL_ORDER = [
    *BASE_ORDER,
    "E", "CR", "IR", "AR",
    "MAV", "MAC", "MAT", "MPR", "MUI", "MVC", "MVI", "MVA", "MSC", "MSI", "MSA",
    "S", "AU", "R", "V", "RE", "U",
]
ORDER_INDEX = {key: idx for idx, key in enumerate(FULL_ORDER)}

ALLOWED_VALUES: dict[str, set[str]] = {
    "AV": {"N", "A", "L", "P"},
    "AC": {"L", "H"},
    "AT": {"N", "P"},
    "PR": {"N", "L", "H"},
    "UI": {"N", "P", "A"},
    "VC": {"H", "L", "N"},
    "VI": {"H", "L", "N"},
    "VA": {"H", "L", "N"},
    "SC": {"H", "L", "N"},
    "SI": {"H", "L", "N"},
    "SA": {"H", "L", "N"},
    "E": {"X", "A", "P", "U"},
    "CR": {"X", "H", "M", "L"},
    "IR": {"X", "H", "M", "L"},
    "AR": {"X", "H", "M", "L"},
    "MAV": {"X", "N", "A", "L", "P"},
    "MAC": {"X", "L", "H"},
    "MAT": {"X", "N", "P"},
    "MPR": {"X", "N", "L", "H"},
    "MUI": {"X", "N", "P", "A"},
    "MVC": {"X", "H", "L", "N"},
    "MVI": {"X", "H", "L", "N"},
    "MVA": {"X", "H", "L", "N"},
    "MSC": {"X", "H", "L", "N"},
    "MSI": {"X", "S", "H", "L", "N"},
    "MSA": {"X", "S", "H", "L", "N"},
    "S": {"X", "N", "P"},
    "AU": {"X", "N", "Y"},
    "R": {"X", "A", "U", "I"},
    "V": {"X", "D", "C"},
    "RE": {"X", "L", "M", "H"},
    "U": {"X", "Clear", "Green", "Amber", "Red"},
}

ENV_METRICS = {"CR", "IR", "AR", "MAV", "MAC", "MAT", "MPR", "MUI", "MVC", "MVI", "MVA", "MSC", "MSI", "MSA"}
VECTOR_RE = re.compile(r"CVSS:4\.0/[A-Za-z0-9:/]+")


def validate_vector(vector: str) -> tuple[bool, str]:
    """Validate a single CVSS:4.0/... string and return (is_valid, nomenclature_or_error)."""
    parts = vector.split("/")
    if parts[0] != "CVSS:4.0" or len(parts) < 12:
        return False, "Missing CVSS:4.0 prefix or mandatory 11 Base metrics"

    seen: list[str] = []
    parsed: dict[str, str] = {}
    last_idx = -1

    for token in parts[1:]:
        if ":" not in token:
            return False, f"Malformed metric token '{token}'"
        metric, val = token.split(":", 1)
        if metric not in ALLOWED_VALUES:
            return False, f"Unknown metric '{metric}'"
        if metric in parsed:
            return False, f"Duplicate metric '{metric}'"
        if ORDER_INDEX[metric] <= last_idx:
            return False, f"Metric '{metric}' is out of FIRST canonical order"
        if val not in ALLOWED_VALUES[metric]:
            return False, f"Invalid value '{val}' for metric '{metric}'"
        last_idx = ORDER_INDEX[metric]
        seen.append(metric)
        parsed[metric] = val

    if seen[:11] != BASE_ORDER:
        return False, "First 11 metrics must match mandatory Base order AV..SA"

    has_threat = parsed.get("E", "X") != "X"
    has_env = any(parsed.get(m, "X") != "X" for m in ENV_METRICS)
    nomenclature = "CVSS-B" + ("T" if has_threat else "") + ("E" if has_env else "")
    return True, nomenclature


def main() -> int:
    parser = argparse.ArgumentParser(description="Validate CVSS v4.0 vectors inside Markdown report files")
    parser.add_argument("--input", required=True, help="Path to Markdown report file")
    args = parser.parse_args()

    path = Path(args.input)
    if not path.is_file():
        raise SystemExit(f"[!] File not found: {path}")

    vectors = VECTOR_RE.findall(path.read_text(encoding="utf-8"))
    if not vectors:
        print("[!] No CVSS:4.0 vectors found.")
        return 1

    failures = 0
    for idx, vec in enumerate(vectors, start=1):
        ok, info = validate_vector(vec)
        status = "PASS" if ok else "FAIL"
        print(f"{idx}. [{status}] {info} -> {vec}")
        if not ok:
            failures += 1

    return 1 if failures else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.3 Commercial `CVSS v4.0` Finding, Re-Test and Letter of Attestation Templates (Markdown)

Use these production-ready templates inside `SysReptor` or `Obsidian`/`Pandoc`:

````markdown
## F-01: Cross-Tenant BOLA and Indirect Cloud Role Pivot in Reporting API

- **Nomenclature:** `CVSS-BTE`
- **Score & Severity:** `9.3` (`Critical`) *(actively exploitable `E:A`; drops to `8.4 High` under `E:P` PoC-only maturity)*
- **Vector String:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:A/CR:H/IR:H/AR:M/S:N/AU:Y/R:U/V:C/RE:M/U:Red`
- **Affected Component:** `GET /api/v2/tenants/{tenant_id}/exports` & downstream S3 export IAM role
- **CWE / Standard Mapping:** `CWE-639` | `OWASP API1:2023` | `MITRE ATT&CK T1530`

### Executive Business Impact
Any authenticated low-privilege customer account can enumerate and download financial export bundles belonging to every other tenant on the platform, exposing regulated customer records and bypassing multi-tenant isolation.

### Technical Root Cause
The `get_tenant_export` handler trusts the URL path parameter `tenant_id` without verifying that the authenticated JWT `org_id` claim matches the requested tenant, while the backend service role holds read access across the entire multi-tenant S3 prefix.

### Deterministic Reproduction Steps
1. Authenticate as Tenant A (`org_id: 1042`) and capture a valid bearer token.
2. Replay the request substituting Tenant B's identifier (`tenant_id=1001`):
   `curl -sS -H "Authorization: Bearer [REDACTED_JWT]" "https://api.example.invalid/api/v2/tenants/1001/exports"`
3. Observe HTTP `200 OK` returning signed S3 export links for Tenant B.

### Blue-Team Telemetry & Detection Signal
API Gateway logs show `org_id=1042` requesting `/tenants/1001/exports` (`200 OK`), paired with `CloudTrail` `s3:GetObject` calls on `s3://prod-exports/1001/*`.

### Minimal Remediation Patch & Verification
```diff
- def get_tenant_export(tenant_id: str, current_user: User):
+ def get_tenant_export(tenant_id: str, current_user: User):
+     if tenant_id != current_user.org_id:
+         raise HTTPException(status_code=403, detail="Forbidden tenant scope")
      return s3_service.fetch_export(tenant_id)
```
**Verification Test:** Run `pytest tests/test_tenant_isolation.py -k test_cross_tenant_export_denied` and confirm HTTP `403` for mismatched `org_id` claims.
````

Track re-test fixes deterministically inside a **Re-Test Verification Summary** and deliver a separate customer-facing **Letter of Attestation (`LoA`)**:

````markdown
## Re-Test Verification Summary (Engagement ID: ENG-2027-042)

| Finding ID | Original CVSS v4.0 | Patch Target / PR | Verification Method | Status | Re-Test Date (UTC) |
|---|---|---|---|---|---|
| `F-01` | `9.3` (`Critical`) | `api-gateway` PR `#418` | Replayed cross-tenant `tenant_id` request (`HTTP 403`) + `pytest` pass | **Verified Remediated** | `2027-04-12` |
| `F-02` | `7.8` (`High`) | Terraform `ec2-imdsv2` | Confirmed `HttpTokens=required` & `HttpPutResponseHopLimit=1` | **Verified Remediated** | `2027-04-12` |
| `F-03` | `6.0` (`Medium`) | `race-checkout` v1.8.2 | Single-packet HTTP/2 race suite blocked via DB `SELECT ... FOR UPDATE` | **Verified Remediated** | `2027-04-12` |

---

## Letter of Attestation (Customer-Facing Summary Only)

- **Client Organization:** `[ClientCo Inc.]` | **Engagement ID:** `ENG-2027-042`
- **Assessment Dates:** `2027-03-10` to `2027-03-21 UTC` | **Re-Test Completed:** `2027-04-12 UTC`
- **Methodology & Independence:** Independent Gray-Box assessment conducted under `PTES` and `OWASP WSTG` by testers with zero prior engineering or operational ownership of the target systems.
- **In-Scope Assets:** Public web API (`api.example.invalid`), customer cloud sandbox account (`123456789012`), and containerized Kubernetes production cluster.
- **Post-Retest Residual Findings:** `0` Critical, `0` High, `0` Medium open findings remaining as of `2027-04-12 UTC`.
````

### 3.4 Pre-Delivery Leak Audit, Chain-of-Custody Hashing and `age` Vault Packaging (Bash)

Before sending any report PDF or sealing raw client evidence, run `gitleaks`, validate all `CVSS v4.0` strings, generate `SHA-256` chain-of-custody hashes, and encrypt the raw evidence vault with **`age`** (`https://github.com/FiloSottile/age`):

```bash
#!/usr/bin/env bash
set -euo pipefail

REPORT_DIR="${1:-./03-redacted}"
EVIDENCE_DIR="${2:-./02-evidence}"
ARCHIVE_OUT="04-deliverables/evidence-vault-$(date -u +%Y%m%d).tar.gz.age"

echo "=== [1] Scanning Sanitized Report Drafts for Accidental Secrets ==="
if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --source "${REPORT_DIR}" --no-git --verbose
else
    echo "[!] Install gitleaks before final commercial QA."
fi

echo "=== [2] Validating CVSS v4.0 Vector Syntax & Nomenclature ==="
if [[ -f "${REPORT_DIR}/report.md" ]] && [[ -f "./validate_cvss4.py" ]]; then
    python3 ./validate_cvss4.py --input "${REPORT_DIR}/report.md"
fi

echo "=== [3] Encrypting Raw Evidence Vault With age + SHA-256 Custody Hash ==="
if [[ -d "${EVIDENCE_DIR}" ]] && command -v age >/dev/null 2>&1; then
    mkdir -p "$(dirname "${ARCHIVE_OUT}")"
    tar -czf - "${EVIDENCE_DIR}" | age -p -o "${ARCHIVE_OUT}"
    sha256sum "${ARCHIVE_OUT}" > "${ARCHIVE_OUT}.sha256"
    echo "[+] Encrypted vault & SHA-256 manifest ready: ${ARCHIVE_OUT}"
else
    echo "[!] Missing ${EVIDENCE_DIR} or age binary; skipping vault creation."
fi

echo "=== [4] Optional Offline Pandoc + Eisvogel PDF Render ==="
if [[ -f "${REPORT_DIR}/report.md" ]] && command -v pandoc >/dev/null 2>&1; then
    pandoc "${REPORT_DIR}/report.md" -o "04-deliverables/report-draft.pdf" \
        --from markdown --template eisvogel --listings --toc --number-sections
    echo "[+] Offline PDF generated: 04-deliverables/report-draft.pdf"
fi
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

| Platform / Resource | Lab / Module | Phase 6 Focus | Canonical URL |
|---|---|---|---|
| **Syslifters `SysReptor`** | Community Self-Hosted Edition | Authoring real Markdown pentest reports with built-in `CVSS v4.0` scoring and PDF templates | https://github.com/Syslifters/sysreptor |
| **Syslifters `reptor`** | Reporting Automation CLI | Importing Markdown notes, findings, and scanner JSON cleanly into `SysReptor` projects | https://github.com/Syslifters/reptor |
| **FIRST `CVSS v4.0`** | Official Calculator & Specification | Practicing exact `CVSS-B`/`BT`/`BE`/`BTE` vector scoring (`EQ1`-`EQ6`) | https://www.first.org/cvss/calculator/4.0 |
| **FIRST `CVSS v4.0` Docs** | Specification & User Guide | Authoritative reference on `AT`, `UI` (`P`/`A`), `E`, `MacroVector` lookup, and Supplemental metrics | https://www.first.org/cvss/v4.0/specification-document |
| **FIRST `EPSS` & `CISA SSVC`** | Exploit Prediction & Decision Trees | Pairing dynamic `EPSS v4` exploitation probability with `CISA SSVC` `Act`/`Attend`/`Track` triage | https://www.first.org/epss |
| **`CISA SSVC` Portal** | Stakeholder-Specific Categorization | Official SSVC decision-tree methodology and operational remediation guidance | https://www.cisa.gov/stakeholder-specific-vulnerability-categorization-ssvc |
| **`RFC 9116` (`security.txt`)** | Official IETF Standard | Verifying mandatory `Contact`/`Expires` and `Policy`/`Encryption` fields for legal VDP disclosure | https://www.rfc-editor.org/rfc/rfc9116 |
| **`Public Pentesting Reports`** | Curated Commercial Examples | Benchmarking executive summary tone, finding structure, and layout clarity across real public reports | https://github.com/juliocesarfort/public-pentesting-reports |
| **`Obsidian` + `Pandoc` + `Eisvogel`** | Offline Markdown-to-PDF Pipeline | Lightweight Tier 1 local reporting pipeline for air-gapped or NDA-restricted assessments | https://github.com/Wandmalfarbe/pandoc-latex-template |
| **Authorized VDP Platforms** | HackerOne / Bugcrowd / Intigriti VDPs | Practicing real-world scoped triage, `CVD` etiquette, and clean reproduction reports legally (\$0 entry) | https://www.hackerone.com/ |

> **VDP Legal Safety Note:** Before probing any target on [HackerOne](https://www.hackerone.com/), [Bugcrowd](https://www.bugcrowd.com/), or [Intigriti](https://www.intigriti.com/), read the program's **In-Scope / Out-of-Scope** table and **Safe Harbor** wording line by line. Never test out-of-scope subdomains or third-party integrations, even if discovered passively.

### Paid Fast-Track

| Platform / Cert | Exam / Assessment Deliverable | Phase 6 Value & Transparent Pricing | Canonical URL |
|---|---|---|---|
| **Hack The Box `CPTS`** | 10-Day Enterprise Exam + Commercial Report | Enforces commercial-quality reporting alongside multi-stage AD and web chains (\$210 standalone voucher / \$550/year Silver Annual) | https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist |
| **TCM Security `PNPT`** | 5-Day Exam + 2-Day Report + Live 15-Minute Debrief | Evaluates executive + technical debrief communication under live Q&A (\$499 bundle incl. 1 free retake) | https://certifications.tcm-sec.com/pnpt/ |
| **OffSec `OSCP` / `OSCP+`** | 24h Exam + 24h Report Submission | Strict screenshot evidence, exact step-by-step proof, `100-500` scaled scoring (`400` pass) (\$1,749 CCB / \$2,749/yr Learn One) | https://www.offsec.com/courses/pen-200/ |
| **TryHackMe `PT1`** | 48h Web + Network + AD + Report Exam | Structured foundational assessment simulation combining breach and reporting (\$349 for 2 attempts) | https://tryhackme.com/certification/junior-penetration-tester |

---

## 5. Modern 2027 Active Tooling

Every repository and portal below is verified active in 2027. See [Tools Directory](../resources/tools-directory.md) for cross-phase mapping.

| Tool | Primary Phase 6 Role | Why It Beats Legacy Word/DOCX Copy-Paste | Canonical Repository / URL |
|---|---|---|---|
| **`SysReptor`** | Commercial Markdown pentest reporting & `CVSS v4.0` engine | Versionable findings, zero broken Word formatting, built-in `CVSS v4.0` calculator | https://github.com/Syslifters/sysreptor |
| **`reptor` CLI** | CLI automation uploading Markdown notes/findings to `SysReptor` | Eliminates manual copy-paste between terminal evidence and report templates | https://github.com/Syslifters/reptor |
| **`SysReptor` Docs** | Template customization & CI/CD report linting docs | Official reference for custom branding, `CVSS v4.0` fields, and `LoA` templates | https://docs.sysreptor.com/ |
| **`RedHatProductSecurity/cvss`** | Python CLI & library implementing FIRST `CVSS v4.0` `MacroVector` | Deterministic offline `CVSS v4.0` scoring inside Python QA pipelines | https://github.com/RedHatProductSecurity/cvss |
| **FIRST `CVSS v4.0` Calc** | Authoritative `CVSS-B`/`BT`/`BE`/`BTE` web calculator | Prevents invalid metric combinations and LLM calculation errors | https://www.first.org/cvss/calculator/4.0 |
| **`Obsidian`** | Structured local engagement note-taking vault | Fast linking across hosts, identity graphs, cleanup logs, and findings | https://obsidian.md/ |
| **`Pandoc`** | Universal Markdown-to-PDF/DOCX document compiler | Reproducible CLI PDF builds from Git-tracked Markdown | https://pandoc.org/ |
| **`Eisvogel` Template** | Professional LaTeX report template for `Pandoc` | Clean cover pages, code highlighting, and callouts without GUI bloat | https://github.com/Wandmalfarbe/pandoc-latex-template |
| **`age`** | Simple modern file encryption (`Passphrase` / SSH / X25519 keys) | Replaces error-prone GPG keyrings for encrypted client evidence vaults | https://github.com/FiloSottile/age |
| **`gitleaks`** | Automated pre-delivery secret scan across report drafts | Catches accidental tokens/keys before client PDF export or public posting | https://github.com/gitleaks/gitleaks |
| **`Ollama`** | Local air-gapped LLM prose polishing & summary drafting | Keeps NDA-covered findings 100% off third-party inference clouds | https://github.com/ollama/ollama |

---

## 6. OPSEC, Evidence Hygiene and Cleanup

Leaving offensive artifacts inside client infrastructure or leaking unredacted screenshots turns an authorized engagement into a security incident. Execute this four-part closure discipline before final delivery:

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_6_OPSEC_Evidence_Hygiene_and_Cleanup.png" alt="OPSEC, Evidence Hygiene and Cleanup" width="350"/>

</td></tr></table>
</div>

### 6.1 Engagement Artifact Cleanup Checklist

Track every state-changing action in a real-time `00-governance/cleanup-log.md` file during testing and confirm removal before closing the engagement:

- [ ] **Identity & Access Artifacts:** Delete test user accounts, temporary SSH public keys (`~/.ssh/authorized_keys`), newly added Entra App Registration secrets, and temporary AWS/GCP IAM policies or test roles.
- [ ] **Persistence & Execution Artifacts:** Remove uploaded web shells, test Lambda functions, scheduled tasks (`schtasks`), Linux `cron`/`systemd` test units, and diagnostic binaries (`Ligolo-ng` agents, `Chisel`, scripts) from `/tmp` or `C:\Users\Public`.
- [ ] **Network, Cloud & K8s Changes:** Revert temporary firewall rules, security group openings, or test Kubernetes pods/namespaces created during validation.
- [ ] **Database & App Test Records:** Delete canary records, test webhook endpoints, or seeded RAG test documents created during testing.
- [ ] **Client Verification Handoff:** Include an explicit **"Artifacts Created and Verified Removed"** appendix table in your final report:

| Timestamp (UTC) | Target Host / Account | Artifact Created During Validation | Removal & Verification Command | Status |
|---|---|---|---|---|
| `2027-03-14 14:22` | `web-dmz-01` | Diagnostic listener `/tmp/ligolo-agent` | `rm -f /tmp/ligolo-agent && ls /tmp/ligolo-agent` | **Removed** |
| `2027-03-15 09:40` | `AWS Sandbox 123456` | Temporary test role `pentest-audit-verify` | `aws iam delete-role --role-name pentest-audit-verify` | **Removed** |
| `2027-03-16 11:05` | `Entra Test Tenant` | Temporary secret on `app-sync-dev` | `az ad app credential delete --id ...` | **Removed** |

### 6.2 Opaque Screenshot, Metadata and HTTP Trace Redaction

- **Never Use Blur, Swirl, or Mosaic Pixelation:** Gaussian blur and pixelation filters are mathematically reversible on fixed-width terminal fonts, API keys, and passwords. Always cover sensitive values with **solid opaque rectangles** and crop unrelated browser tabs or bookmarks completely.
- **Strip EXIF & Local Path Metadata:** Before embedding PNGs or shipping PDFs, scrub image metadata (`exiftool -all=`) and verify local OS usernames (`/home/sagar/...` or `C:\Users\...`) are absent from terminal prompts and PDF document properties.
- **Scrub Raw HTTP Headers:** Remove `Cookie:`, `Authorization: Bearer`, `X-API-Key`, and internal client PII from Appendix HTTP traces unless truncated to prove structure (`[REDACTED_SIG]`).

### 6.3 Forensic Chain-of-Custody, Encrypted Vaults and `MSA` Retention Schedules

- Synchronize system clocks (`UTC`), log exact command execution timestamps, and compute `SHA-256` digests over raw evidence archives sealed with `age` (keeping decryption passphrases/keys separate from the vault file).
- Honor the `MSA` data-destruction schedule: securely delete raw client evidence once the contractual retention window (typically 30 to 90 days after final delivery and re-test) closes, retaining only signed delivery/destruction attestations if required.

### 6.4 NDA-Safe AI Hygiene Audit

Before any AI-assisted executive phrasing step, verify all four checks:
1. Target client name, domains, internal IPs, and employee names replaced with neutral placeholders (`ClientCo`, `api.example.invalid`, `[REDACTED_INTERNAL_IP]`).
2. `redact_draft.py` and `gitleaks` report `0` remaining tokens or PII hits.
3. Inference executes strictly on local air-gapped `Ollama` (`127.0.0.1:11434`) or a contractually approved `ZDR` enterprise endpoint.
4. Every technical claim, command flag, patch diff, and `CVSS v4.0` score is verified manually against raw evidence and FIRST's calculator.

```bash
# 1. Redact draft Markdown locally first
python3 redact_draft.py --input raw-finding.md --output clean-finding.md

# 2. Verify zero leaked secrets before local Ollama executive polish
gitleaks detect --source clean-finding.md --no-git

# 3. Polish sanitized prose strictly via local Ollama (127.0.0.1)
curl -sS http://127.0.0.1:11434/api/generate -d "$(jq -n --arg p "Rewrite this executive impact paragraph for clarity and conciseness without altering technical claims: $(cat clean-finding.md)" '{model:"qwen2.5:3b",prompt:$p,stream:false}')"
```

---

## 7. Gatekeeper Capstone Project (Gate G6)

### Deliverable: `Sanitized Commercial-Grade Pentest Report + Public Proof-of-Work Portfolio`

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-6-reporting-compliance-and-portfolio.md/Diagram_7_Gatekeeper_Capstone_Project_Gate_G6.png" alt="Gatekeeper Capstone Project (Gate G6)" width="1600"/>

</td></tr></table>
</div>

Clearing **`Gate G6`** certifies Year 1 completion and unlocks all five **Year 2+ Elite Specialization Tracks (`A`-`E`)**. Build a complete commercial-grade report against an authorized multi-layer home lab chain (combining findings from your Phase 3-5 ranges such as `GOAD-Light`, `Kubernetes Goat`, or `Ollama` RAG/MCP) plus two public Proof-of-Work artifacts:

```text
# Gate G6 Submission Package
1. Commercial Pentest Report PDF + Letter of Attestation (SysReptor or Obsidian + Pandoc/Eisvogel):
   - Executive Summary (Business risk narrative, systemic root causes, 30/60/90-day roadmap)
   - >= 4 Chained Findings across Web/API, AD/Network, and Cloud/K8s/AI
   - Valid FIRST CVSS v4.0 (CVSS-BTE) vectors + Nomenclature verified by validate_cvss4.py
   - Developer-ready minimal patch diffs + automated regression test commands
   - Artifacts Created & Cleanup Verification Table + 1-page Customer-Facing LoA
2. Automated Pre-Delivery Hygiene Proof:
   - redact_draft.py execution log + gitleaks clean scan output (0 leaks)
   - age-encrypted evidence vault archive + SHA-256 chain-of-custody digest
3. Public Proof-of-Work Portfolio (2 Artifacts):
   - Artifact A: Sanitized commercial sample report published cleanly (zero real client/sensitive leaks)
   - Artifact B: One clean open-source security tool repo (with tests + README) OR deep root-cause writeup
```

### Gate `G6` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **`CVSS v4.0` Vector & Nomenclature Precision** | Every finding passes `validate_cvss4.py`, displays valid FIRST `CVSS:4.0/...` strings (`CVSS-BTE` label), and aligns with `EPSS`/`SSVC` context | Using `CVSS v3.1` strings, letting an LLM guess `CVSS v4.0` scores, or misordered/invalid metric values |
| **Dual-Audience Clarity & Attestation** | Executive Summary drives 30/60/90-day business decisions without command dumps; technical sections provide minimal diffs + `LoA` | One wall of raw scanner output or generic one-line advice ("patch server", "validate input") |
| **NDA, Redaction & Cleanup Hygiene** | `0` unredacted secrets/PII (`gitleaks` clean), opaque solid redactions only, stripped EXIF, `age` SHA-256 vault, and complete cleanup table | Blurry/reversible screenshot redactions, leaked tokens, or client-identifying strings sent to consumer LLMs |
| **Verifiable Proof-of-Work Portfolio** | Publishes 2 clean, accurate, reproducible public artifacts (sanitized sample report + tested tool/writeup) ready for hiring review | Empty GitHub forks, padded buzzword bios, or raw CTF flag walkthroughs |

---

## 8. Common Beginner Pitfalls

1. **Starting Active Testing Without Signed `RoE`, Deconfliction IPs, or Active-Intrusion Stop Rules:** Testing off a verbal message or failing to halt and escalate out-of-band when a real threat actor's web shell appears on a target creates immediate legal and incident-response liability.
2. **Pasting Client Data Into Consumer LLMs or Trusting LLMs for `CVSS v4.0` Scores:** Consumer web chatbots breach NDAs, and LLMs routinely hallucinate `CVSS v4.0` numbers instead of evaluating FIRST's 270-row `MacroVector` lookup table. Run deterministic redaction first, default to air-gapped `Ollama`, and compute scores with FIRST / `SysReptor` / `RedHatProductSecurity/cvss`.
3. **Using Deprecated `CVSS v3.1` Strings or Misunderstanding `E:X` (`9.3`) vs `E:P` (`8.4`):** Omitting `CVSS-B`/`BT`/`BE`/`BTE` nomenclature or confusing worst-case `E:X` assumptions with PoC-only `E:P` scoring leads to disputed severity ratings during engineering triage.
4. **Filing 40 Duplicate Endpoint Tickets Instead of Root-Cause Clustering:** Reporting the same missing authorization check 25 times across 25 routes obscures systemic fixes and wastes engineering triage cycles. Cluster by root cause and attach an affected-endpoints table.
5. **Treating Compliance Mandates (`PCI DSS 11.4`, `SOC 2`, `ISO 27001`) as Scan Checkboxes or Sharing Full Reports Externally:** Automated vulnerability scans never satisfy `PCI DSS 11.4` or `DORA TLPT`, and sending raw exploit reports to B2B prospects leaks attack paths; issue a clean **Letter of Attestation (`LoA`)** instead.
6. **Using Reversible Blur/Pixelation or Leaking EXIF/OS Metadata in Screenshots:** Gaussian blur and mosaic pixelation can be inverted against monospace terminal fonts, and unstripped PNGs/PDFs expose tester machine names and internal paths. Use solid opaque boxes and strip metadata.
7. **Skipping Real-Time `cleanup-log.md` Tracking Before Engagement Closure:** Leaving test admin accounts, SSH keys, cloud IAM roles, or `/tmp/ligolo-agent` binaries behind creates post-engagement exposure for the client.
8. **Violating VDP Safe Harbor Through Out-of-Scope Probing or Excess Data Extraction:** Pulling bulk customer PII beyond a minimal benign canary proof or disclosing bugs before coordinated `ISO 29147`/`30111` embargo timelines destroys Safe Harbor protection.
9. **Treating `Gate G6` as Optional Paperwork Before Specializing:** Jumping into Year 2 specializations (`Tracks A`-`E`) without commercial reporting, `CVSS v4.0`, and Proof-of-Work rigor produces skilled technicians who struggle to drive fixes or pass senior interviews. Complete `Gate G6`, then select your specialization in **[Year 2 Elite Specializations (Tracks A-E)](../master-roadmap.md#year-2-elite-specializations-tracks-a-e)**.

---

[Previous: Phase 5 - Cloud, K8s, CI/CD and AI](phase-5-cloud-containers-cicd-and-ai.md) | [Master Roadmap](../master-roadmap.md) | [Study Schedule](../guides/study-schedule.md) | [Next: Elite Specializations](../master-roadmap.md#year-2-elite-specializations-tracks-a-e)
