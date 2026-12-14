# 2027 Offensive Penetration Testing Tools Directory

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Certifications](certifications.md) | [TryHackMe Rooms](tryhackme-rooms.md) | [Community Channels](community-channels.md)

> **Verified Active 2027 Arsenal:** Every active GitHub repository linked below was live-checked for maintenance and non-archived status, mapped cleanly across **Phases 0-6** and **Tracks A-E**. Retired, archived, and migrated repositories are isolated in a dedicated replacement table so learners never waste time on broken dependencies.

---

## Table of Contents

- [Operator Tooling Discipline and OPSEC](#operator-tooling-discipline-and-opsec)
- [Essential Day-1 Core Checklist](#essential-day-1-core-checklist)
- [Phases 0 and 1: Workstation, Packet, TLS/PQC, Scripting and Wordlists](#phases-0-and-1-workstation-packet-tlspqc-scripting-and-wordlists)
- [Phase 2: OSINT, Secret Scanning and ASM](#phase-2-osint-secret-scanning-and-asm)
- [Phase 3: Modern Web, API, Auth, Electron and Credential Testing](#phase-3-modern-web-api-auth-electron-and-credential-testing)
- [Phase 4: Network Pivoting, PrivEsc, Cracking and 2027 Active Directory](#phase-4-network-pivoting-privesc-cracking-and-2027-active-directory)
- [Phase 5 and Track D: Multi-Cloud, Containers, Kubernetes, CI/CD and Agentic AI](#phase-5-and-track-d-multi-cloud-containers-kubernetes-cicd-and-agentic-ai)
- [Phase 6: Commercial Reporting, Severity and Evidence Pipelines](#phase-6-commercial-reporting-severity-and-evidence-pipelines)
- [Track A: Red Teaming, Active C2 and Adversary Emulation](#track-a-red-teaming-active-c2-and-adversary-emulation)
- [Track B: White-Box AppSec and Source Code Auditing](#track-b-white-box-appsec-and-source-code-auditing)
- [Track C: Binary Exploitation, Reverse Engineering and Fuzzing](#track-c-binary-exploitation-reverse-engineering-and-fuzzing)
- [Track E: Mobile, Enterprise Wireless and Hardware/IoT](#track-e-mobile-enterprise-wireless-and-hardwareiot)
- [Deprecated, Archived and Migrated Tool Replacements](#deprecated-archived-and-migrated-tool-replacements)
- [Verified Practice Platforms and Self-Hosted Vulnerable Targets](#verified-practice-platforms-and-self-hosted-vulnerable-targets)

---

## Operator Tooling Discipline and OPSEC

Top 0.0001% operators do not collect hundreds of redundant wrappers. Master the protocol underneath first, standardize on one primary instrument per job, and treat your offensive workstation like production infrastructure:

- **One Primary Instrument Per Job:** Master one canonical tool per workflow (for example `NetExec` for multi-protocol AD execution, `ffuf` for targeted HTTP fuzzing, `Ligolo-ng` for TUN pivoting) before adopting niche wrappers.
- **Supply-Chain Verification:** Compile Go and Rust binaries from tagged upstream releases or run pinned `Exegol` containers. Never execute unverified `curl | bash` installers on engagement hosts or copy-paste arbitrary unreviewed PoCs.
- **Blue-Team Telemetry Loop:** Every offensive tool emits measurable telemetry (`JA4` TLS fingerprints, default `User-Agent` headers, PowerShell Event ID `4104`, Windows `4688` / Sysmon `1`/`3`, CloudTrail API bursts, and eBPF syscall traces). Validate every new tool in your isolated lab (`Wazuh` / `Sysmon` / `Falco`) before deploying it under scoped Rules of Engagement.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/tools-directory.md/Diagram_1_Operator_Tooling_Discipline_and_OPSEC_Tool_Progression.png" alt="Operator Tooling Discipline and OPSEC (Phase and Track Tool Progression)" width="400"/>

</td></tr></table>
</div>

---

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/tools-directory.md/Diagram_2_Operator_Tooling_Discipline_and_OPSEC_Tool_Adoption_Workflow.png" alt="Operator Tooling Discipline and OPSEC (Tool Adoption and Validation Workflow)" width="1400"/>

</td></tr></table>
</div>

---

## Essential Day-1 Core Checklist

Master these core instruments across Phases 0-6 before chasing niche wrappers:

- [ ] **Nmap** - Host discovery, service fingerprinting, and scoped NSE auditing
- [ ] **Wireshark / tshark** - Packet capture dissection and TLS/DNS analysis
- [ ] **Burp Suite / Caido** - Manual HTTP/2, WebSocket, and API interception proxies
- [ ] **ProjectDiscovery Stack** - `subfinder`, `dnsx`, `naabu`, `httpx`, `tlsx`, `katana`, `nuclei`, `Interactsh`
- [ ] **ffuf / feroxbuster** - Fast HTTP parameter, virtual-host, and endpoint fuzzing
- [ ] **NetExec (`nxc`)** - Modern SMB/WinRM/LDAP/WMI/MSSQL network and AD execution
- [ ] **BloodHound CE (v8.0+)** - OpenGraph Active Directory and hybrid identity attack-path analysis
- [ ] **Impacket, `bloodyAD` & Certipy** - Protocol-level Kerberos/NTLM/MS-RPC tooling, `dMSA`/ACL manipulation, and AD CS `ESC1`-`ESC17` auditing
- [ ] **Ligolo-ng** - Userland TUN-based multi-subnet pivoting
- [ ] **hashcat** - GPU-accelerated offline credential auditing
- [ ] **SysReptor** - Reproducible Markdown-to-PDF commercial `CVSS v4.0` reporting

### Phase 1 Programming Priority

1. **Tier 1 (Write Fluently):** Python 3, Bash, PowerShell
2. **Tier 2 (Read and Query):** JavaScript/TypeScript, SQL
3. **Tier 3 (Conceptual and Compile Bridge):** C/C++ memory model + compiling Go and Rust tools

For full packaged Kali tool listings, refer to the official **[Kali Linux Tools Portal](https://www.kali.org/tools/)**.

---

## Phases 0 and 1: Workstation, Packet, TLS/PQC, Scripting and Wordlists

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Nmap](https://github.com/nmap/nmap)** | C / C++ / Lua | `Linux / Windows / macOS` | Port scanning, service version detection, and NSE scripts |
| **[Wireshark](https://www.wireshark.org/)** | C / C++ | `Linux / Windows / macOS` | Deep packet dissection (`HTTP/1-3`, TLS 1.3, DNS, SMB, Kerberos) |
| **[testssl.sh](https://github.com/testssl/testssl.sh)** | Bash | `Linux / macOS / WSL2` | TLS 1.2/1.3 cipher suite, PQC hybrid (`X25519MLKEM768`), and downgrade auditing |
| **[JA4+](https://github.com/FoxIO-LLC/ja4)** | Python / C / Wireshark | `Linux / Windows / macOS` | TLS, HTTP, SSH, and QUIC fingerprinting for Blue-Team telemetry and client OPSEC checks |
| **[Exegol](https://github.com/ThePorgs/Exegol)** | Python / Docker | `Linux / macOS / Windows` | Reproducible containerized offensive workspace with pre-wired toolchains |
| **[uv](https://github.com/astral-sh/uv)** | Rust | `Linux / Windows / macOS` | Fast isolated Python virtual environment and dependency management without polluting system Python |
| **[ruff](https://github.com/astral-sh/ruff)** | Rust | `Linux / Windows / macOS` | High-speed Python linter and formatter for reliable Phase 1 offensive scripts |
| **[jq](https://github.com/jqlang/jq)** | C | `Linux / Windows / macOS` | Lightweight JSON stream processor for chaining `httpx`, `nuclei`, and cloud CLI pipelines |
| **[ShellCheck](https://github.com/koalaman/shellcheck)** | Haskell | `Linux / Windows / macOS` | Static analyzer preventing quoting, expansion, and exit-code bugs in Bash automation |
| **[SecLists](https://github.com/danielmiessler/SecLists)** | Wordlists | `Cross-Platform` | Canonical discovery, fuzzing, username, and password dictionaries |

---

## Phase 2: OSINT, Secret Scanning and ASM

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[subfinder](https://github.com/projectdiscovery/subfinder)** | Go | `Linux / Windows / macOS` | Fast passive subdomain enumeration across public sources |
| **[alterx](https://github.com/projectdiscovery/alterx)** | Go | `Linux / Windows / macOS` | Pattern-driven subdomain permutation generator feeding active DNS resolution |
| **[shuffledns](https://github.com/projectdiscovery/shuffledns)** | Go | `Linux / macOS` | Wildcard-aware high-speed active DNS resolution wrapper around `massdns` |
| **[dnsx](https://github.com/projectdiscovery/dnsx)** | Go | `Linux / Windows / macOS` | High-speed multi-record DNS resolver and wildcard filter |
| **[naabu](https://github.com/projectdiscovery/naabu)** | Go | `Linux / Windows / macOS` | Fast SYN/CONNECT port discovery feeding `httpx` or `nmap` |
| **[httpx](https://github.com/projectdiscovery/httpx)** | Go | `Linux / Windows / macOS` | Multi-protocol HTTP probing, tech stack detection, and TLS inspection |
| **[tlsx](https://github.com/projectdiscovery/tlsx)** | Go | `Linux / Windows / macOS` | Fast TLS handshake, SAN extraction, and certificate transparency probing |
| **[katana](https://github.com/projectdiscovery/katana)** | Go | `Linux / Windows / macOS` | Next-generation standard and headless browser web crawling |
| **[nuclei](https://github.com/projectdiscovery/nuclei)** | Go | `Linux / Windows / macOS` | Template-based YAML vulnerability and misconfiguration validation |
| **[Interactsh](https://github.com/projectdiscovery/interactsh)** | Go | `Linux / Windows / macOS` | Out-of-band (OOB) DNS/HTTP/SMTP interaction verification server |
| **[theHarvester](https://github.com/laramies/theHarvester)** | Python | `Linux / Windows / macOS` | OSINT gathering for emails, subdomains, hosts, and public metadata |
| **[gitleaks](https://github.com/gitleaks/gitleaks)** | Go | `Linux / Windows / macOS` | Git commit history and repository secret scanning |
| **[trufflehog](https://github.com/trufflesecurity/trufflehog)** | Go | `Linux / Windows / macOS` | Deep secret discovery and live credential verification across repos/buckets |
| **[RustScan](https://github.com/bee-san/RustScan)** | Rust | `Linux / macOS / Docker` | Rapid initial port sweep handing off to `Nmap` service scripts |
| **[PhoneInfoga](https://github.com/sundowndev/phoneinfoga)** | Go | `Linux / macOS` | OSINT reconnaissance framework for phone number metadata |

---

## Phase 3: Modern Web, API, Auth, Electron and Credential Testing

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Burp Suite](https://portswigger.net/burp)** | Java | `Linux / Windows / macOS` | Industry-standard HTTP/2, WebSocket, and API interception suite (Community free; Pro commercial) |
| **[Caido](https://github.com/caido/caido)** | Rust / TypeScript | `Linux / Windows / macOS` | Lightweight modern web security proxy and replay workbench ([caido.io](https://www.caido.io/)) |
| **[ffuf](https://github.com/ffuf/ffuf)** | Go | `Linux / Windows / macOS` | High-speed web fuzzer for routes, virtual hosts, headers, and API parameters |
| **[feroxbuster](https://github.com/epi052/feroxbuster)** | Rust | `Linux / Windows / macOS` | Recursive content discovery with smart wildcard filtering |
| **[Param Miner](https://github.com/PortSwigger/param-miner)** | Java / Burp Ext | `Linux / Windows / macOS` | Hidden unkeyed header and parameter discovery for Web Cache Poisoning |
| **[Arjun](https://github.com/s0md3v/Arjun)** | Python | `Linux / Windows / macOS` | Automated HTTP query, form, and JSON parameter discovery |
| **[jwt_tool](https://github.com/ticarpi/jwt_tool)** | Python | `Linux / Windows / macOS` | Manual JWT signature, `kid`, JWKS injection, and claim auditing |
| **[InQL](https://github.com/doyensec/inql)** | Python / Burp Ext | `Linux / Windows / macOS` | GraphQL introspection, schema mapping, and query fuzzing |
| **[graphw00f](https://github.com/dolevf/graphw00f)** | Python | `Linux / Windows / macOS` | GraphQL engine fingerprinting for server-specific hardening and bypass checks |
| **[grpcurl](https://github.com/fullstorydev/grpcurl)** | Go | `Linux / Windows / macOS` | CLI client for gRPC server reflection, protobuf inspection, and endpoint invocation |
| **[ElectroNG](https://github.com/doyensec/ElectroNG)** | TypeScript | `Linux / Windows / macOS` | Electron desktop app security auditing (`ASAR`, `contextIsolation`, `nodeIntegration`, IPC) |
| **[Dalfox](https://github.com/hahwul/dalfox)** | Go | `Linux / Windows / macOS` | High-speed parameter analysis and DOM/reflected XSS verification engine |
| **[sqlmap](https://github.com/sqlmapproject/sqlmap)** | Python | `Linux / Windows / macOS` | Automated SQL injection verification and database enumeration |
| **[OWASP ZAP](https://github.com/zaproxy/zaproxy)** | Java | `Linux / Windows / macOS` | Open-source web interception proxy and automated DAST scanner |
| **[mitmproxy](https://github.com/mitmproxy/mitmproxy)** | Python | `Linux / Windows / macOS` | Scriptable CLI and web HTTP/HTTPS/TLS proxy for API and thick-client testing |
| **[Legba](https://github.com/evilsocket/legba)** | Rust | `Linux / Windows / macOS` | High-performance Tokio-based multi-protocol credential sprayer and enumerator |
| **[XSStrike](https://github.com/s0md3v/XSStrike)** | Python | `Linux / Windows / macOS` | Context-aware XSS payload analysis and fuzzing helper |
| **[commix](https://github.com/commixproject/commix)** | Python | `Linux / Windows / macOS` | Automated OS command injection testing and validation |
| **[WPScan](https://github.com/wpscanteam/wpscan)** | Ruby | `Linux / Windows / macOS` | WordPress core, plugin, and theme vulnerability enumeration |
| **[JoomScan](https://github.com/OWASP/joomscan)** | Perl | `Linux / Windows / macOS` | OWASP Joomla component and configuration scanner |
| **[Droopescan](https://github.com/SamJoan/droopescan)** | Python | `Linux / Windows / macOS` | Drupal and SilverStripe plugin/version enumeration scanner |
| **[Nikto](https://github.com/sullo/nikto)** | Perl | `Linux / Windows / macOS` | Classic noisy web server header, file, and misconfiguration scanner |
| **[Gobuster](https://github.com/OJ/gobuster)** | Go | `Linux / Windows / macOS` | Directory, DNS, and virtual-host brute-forcing CLI |

---

## Phase 4: Network Pivoting, PrivEsc, Cracking and 2027 Active Directory

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[NetExec (`nxc`)](https://github.com/Pennyw0rth/NetExec)** | Python | `Linux / macOS / WSL2` | Successor to CrackMapExec for SMB, LDAP, WinRM, MSSQL, RDP, and AD assessment |
| **[BloodHound CE](https://github.com/SpecterOps/BloodHound)** | Go / TypeScript | `Linux / Windows / macOS` | v8.0+ OpenGraph attack-path graph analysis across Active Directory and Entra ID |
| **[SharpHound](https://github.com/SpecterOps/SharpHound)** | C# | `Windows` | Official Windows Active Directory ingestor for `BloodHound CE` |
| **[RustHound-CE](https://github.com/g0h4n/RustHound-CE)** | Rust | `Linux / Windows / macOS` | Fast cross-platform LDAP(S)/ADWS collector targeting `BloodHound CE` |
| **[BloodHound.py](https://github.com/dirkjanm/BloodHound.py)** | Python | `Linux / macOS` | Cross-platform Impacket-based AD ingestor for remote BloodHound collection |
| **[Impacket](https://github.com/fortra/impacket)** | Python | `Linux / Windows / macOS` | Low-level SMB, Kerberos, MSRPC, and WMI protocol libraries and offensive scripts |
| **[bloodyAD](https://github.com/CravateRouge/bloodyAD)** | Python | `Linux / macOS` | Precision AD ACL, RBCD, Shadow Credentials, and `dMSA` (`BadSuccessor`) manipulation over LDAP/Kerberos |
| **[Certipy](https://github.com/ly4k/Certipy)** | Python | `Linux / macOS` | Active Directory Certificate Services (AD CS) enumeration and `ESC1`-`ESC17` auditing |
| **[Rubeus](https://github.com/GhostPack/Rubeus)** | C# | `Windows` | Kerberos ticket manipulation, S4U delegation, and PKINIT/certificate authentication |
| **[Krbrelayx](https://github.com/dirkjanm/krbrelayx)** | Python | `Linux / macOS` | Kerberos unconstrained delegation capture, RBCD, and DNS record tooling |
| **[Coercer](https://github.com/p0dalirius/Coercer)** | Python | `Linux / macOS` | Automated MS-RPC authentication coercion discovery and auditing |
| **[mitm6](https://github.com/dirkjanm/mitm6)** | Python | `Linux / macOS` | IPv6 DHCPv6/DNS takeover paired with LDAPS and AD CS relay workflows |
| **[SCCMHunter](https://github.com/garrettfoster13/sccmhunter)** | Python | `Linux / macOS` | Microsoft Configuration Manager (SCCM/MECM) site server and PXE/NAA auditing |
| **[Ligolo-ng](https://github.com/nicocha30/ligolo-ng)** | Go | `Linux / Windows / macOS` | Fast TUN interface network pivoting without slow `proxychains` overhead |
| **[Chisel](https://github.com/jpillora/chisel)** | Go | `Linux / Windows / macOS` | Single-binary TCP/UDP tunneling over HTTP/WebSockets with SOCKS5 |
| **[Responder](https://github.com/lgandx/Responder)** | Python | `Linux / macOS` | LLMNR, NBT-NS, and mDNS poisoning and rogue authentication listener |
| **[PEASS-ng](https://github.com/peass-ng/PEASS-ng)** | Shell / C# / Python | `Linux / Windows / macOS` | `linPEAS` and `winPEAS` local privilege escalation path enumeration |
| **[Metasploit Framework](https://github.com/rapid7/metasploit-framework)** | Ruby | `Linux / Windows / macOS` | Modular exploitation, listener, and post-exploitation framework |
| **[hashcat](https://github.com/hashcat/hashcat)** | C / OpenCL / CUDA | `Linux / Windows / macOS` | World-leading GPU-accelerated password and key recovery engine |
| **[John the Ripper](https://github.com/openwall/john)** | C | `Linux / Windows / macOS` | Multi-format CPU password cracker and archive hash extractor (`*2john`) |
| **[GOAD](https://github.com/Orange-Cyberdefense/GOAD)** | Ansible / Terraform | `Linux / Proxmox / Cloud` | Game of Active Directory vulnerable multi-forest lab automation |

### Canonical Living-Off-the-Land References

- **[GTFOBins](https://gtfobins.org/)** - Curated Unix binaries for `sudo`, `SUID`, and capability privilege escalation verification
- **[LOLBAS](https://lolbas-project.github.io/)** - Living Off the Land Binaries, Scripts, and Libraries on Windows
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** - Community-maintained methodology and payload reference across Web, AD, PrivEsc, and Cloud

---

## Phase 5 and Track D: Multi-Cloud, Containers, Kubernetes, CI/CD and Agentic AI

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Pacu](https://github.com/RhinoSecurityLabs/pacu)** | Python | `Linux / Windows / macOS` | Modular AWS post-exploitation and IAM privilege escalation framework |
| **[CloudFox](https://github.com/BishopFox/cloudfox)** | Go | `Linux / Windows / macOS` | Cloud situational awareness and exploitable AWS attack-path discovery |
| **[Prowler](https://github.com/prowler-cloud/prowler)** | Python | `Linux / Windows / macOS` | Multi-cloud AWS, Azure, GCP, and Kubernetes security posture auditing |
| **[ScoutSuite](https://github.com/nccgroup/ScoutSuite)** | Python | `Linux / Windows / macOS` | Multi-cloud read-only configuration audit across AWS, Azure, and GCP |
| **[ROADtools](https://github.com/dirkjanm/ROADtools)** | Python | `Linux / Windows / macOS` | Microsoft Entra ID exploration, graph dumping, and token/PRT tooling |
| **[AzureHound](https://github.com/SpecterOps/AzureHound)** | Go | `Linux / Windows / macOS` | Official Microsoft Entra ID and Azure data collector for `BloodHound CE` |
| **[Trivy](https://github.com/aquasecurity/trivy)** | Go | `Linux / Windows / macOS` | Container image, IaC, filesystem, SBOM, and Kubernetes vulnerability scanner |
| **[Kubescape](https://github.com/kubescape/kubescape)** | Go | `Linux / Windows / macOS` | Kubernetes RBAC, pod security, and control-plane risk analysis |
| **[zizmor](https://github.com/zizmorcore/zizmor)** | Rust | `Linux / Windows / macOS` | Static security analyzer for GitHub Actions Poisoned Pipeline Execution (`PPE`) and OIDC trust flaws |
| **[Stratus Red Team](https://github.com/DataDog/stratus-red-team)** | Go | `Linux / Windows / macOS` | Detonation engine for validating adversary techniques and detection logs across AWS, Azure, GCP, and Kubernetes |
| **[Falco](https://github.com/falcosecurity/falco)** | C++ / eBPF | `Linux / Kubernetes` | Runtime syscall and container-escape telemetry for Blue-Team verification |
| **[Tetragon](https://github.com/cilium/tetragon)** | Go / eBPF | `Linux / Kubernetes` | Kernel-level eBPF security observability and runtime enforcement in Kubernetes |
| **[Ollama](https://github.com/ollama/ollama)** | Go / C++ | `Linux / Windows / macOS` | Air-gapped local LLM runtime for safe RAG/MCP labs and NDA-compliant workflows |
| **[vLLM](https://github.com/vllm-project/vllm)** | Python / C++ | `Linux` (GPU/CPU) | High-throughput self-hosted local inference engine for NDA-safe Track B/D auditing |
| **[promptfoo](https://github.com/promptfoo/promptfoo)** | TypeScript | `Linux / Windows / macOS` | Automated red-teaming and regression harness for `LLM01`-`10` and `ASI01`-`10` |
| **[garak](https://github.com/NVIDIA/garak)** | Python | `Linux / Windows / macOS` | LLM vulnerability scanner for jailbreaks, prompt injection, and data leakage |
| **[PyRIT](https://github.com/microsoft/PyRIT)** | Python | `Linux / Windows / macOS` | Microsoft's open-source framework for multi-turn generative and agentic AI red teaming |

---

## Phase 6: Commercial Reporting, Severity and Evidence Pipelines

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[SysReptor](https://github.com/Syslifters/sysreptor)** | Python / Vue / Docker | `Linux / Windows / macOS` | Automated Markdown-to-PDF pentest reporting with `CVSS v4.0`, finding libraries, and client portals |
| **[reptor](https://github.com/Syslifters/reptor)** | Python | `Linux / Windows / macOS` | Official CLI automation streaming tool outputs, notes, and structured findings into `SysReptor` |
| **[cvss](https://github.com/RedHatProductSecurity/cvss)** | Python | `Linux / Windows / macOS` | Scriptable `CVSS v4.0` vector validation and score calculation library/CLI |
| **[age](https://github.com/FiloSottile/age)** | Go | `Linux / Windows / macOS` | Modern audited file encryption for client report and evidence package delivery |
| **[Eisvogel Pandoc Template](https://github.com/Wandmalfarbe/pandoc-latex-template)** | LaTeX / Pandoc | `Linux / Windows / macOS` | Offline Markdown-to-PDF commercial report rendering without cloud dependencies |

---

## Track A: Red Teaming, Active C2 and Adversary Emulation

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Sliver](https://github.com/BishopFox/sliver)** | Go | `Linux / Windows / macOS` | Open-source cross-platform adversary emulation and mTLS/WireGuard/DNS C2 |
| **[Mythic](https://github.com/its-a-feature/Mythic)** | Go / Python / Docker | `Linux / macOS` | Modular multiplayer C2 platform supporting polyglot agent architectures |
| **[AdaptixC2](https://github.com/Adaptix-Framework/AdaptixC2)** | Go / C++ / Qt | `Linux / Windows / macOS` | Extensible modern C2 framework for Track A adversary emulation labs |
| **[Apache CALDERA](https://github.com/apache/caldera)** | Python / Go | `Linux / macOS` | Automated MITRE ATT&CK adversary emulation and purple-team validation platform |
| **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** | YAML / PowerShell / Bash | `Linux / Windows / macOS` | Portable MITRE ATT&CK atomic tests for verifying EDR and SIEM coverage |
| **[Elastic Detection Rules](https://github.com/elastic/detection-rules)** | TOML / KQL | `Cross-Platform` | Open SIEM/EDR rule repository for testing implant OPSEC against real detections |

---

## Track B: White-Box AppSec and Source Code Auditing

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Semgrep](https://github.com/semgrep/semgrep)** | OCaml / Python | `Linux / macOS / WSL2` | Fast custom AST pattern rules for multi-language variant analysis |
| **[CodeQL](https://github.com/github/codeql)** | QL / Java | `Linux / Windows / macOS` | Semantic data-flow taint analysis across large multi-module repositories |
| **[Joern](https://github.com/joernio/joern)** | Scala / C++ | `Linux / Windows / macOS` | Code Property Graph (`CPG`) engine for cross-function taint and sink-to-source hunting |
| **[GitHub Security Lab](https://github.com/github/securitylab)** | QL / Markdown | `Cross-Platform` | Production CodeQL variant-analysis queries and real CVE research templates |
| **[ILSpy](https://github.com/icsharpcode/ILSpy)** | C# | `Linux / Windows / macOS` | Open-source `.NET` assembly decompiler for thick-client and backend audits |
| **[dnSpyEx](https://github.com/dnSpyEx/dnSpy)** | C# | `Windows` | Interactive `.NET` debugger and assembly editor for Windows thick-client testing |

---

## Track C: Binary Exploitation, Reverse Engineering and Fuzzing

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** | Java / C++ | `Linux / Windows / macOS` | Multi-architecture disassembler and decompiler for x64, ARM64, and firmware |
| **[pwndbg](https://github.com/pwndbg/pwndbg)** | Python / GDB | `Linux` | Exploit-oriented GDB/LLDB plugin for heap, stack, and ROP inspection |
| **[pwntools](https://github.com/Gallopsled/pwntools)** | Python | `Linux / macOS` | CTF and vulnerability research exploit-development library |
| **[AFL++](https://github.com/AFLplusplus/AFLplusplus)** | C / C++ | `Linux / macOS / BSD` | Coverage-guided binary and persistent-mode harness fuzzer |
| **[LibAFL](https://github.com/AFLplusplus/LibAFL)** | Rust | `Linux / Windows / macOS` | Modular Rust fuzzing framework for custom targets and harnesses |
| **[OSS-Fuzz](https://github.com/google/oss-fuzz)** | Python / C++ | `Linux` | Production continuous-fuzzing harness templates paired with ASan/UBSan/MSan |
| **[radare2](https://github.com/radareorg/radare2)** | C | `Linux / Windows / macOS` | Scriptable CLI binary reverse engineering and patching framework |
| **[Rizin](https://github.com/rizinorg/rizin)** | C | `Linux / Windows / macOS` | Actively developed UNIX-like reverse engineering and binary analysis framework |
| **[how2heap](https://github.com/shellphish/how2heap)** | C | `Linux` | Canonical glibc heap exploitation primitives mapped across libc versions |

---

## Track E: Mobile, Enterprise Wireless and Hardware/IoT

| Tool | Language | Platform Support | 2027 Operational Purpose |
|---|---|---|---|
| **[jadx](https://github.com/skylot/jadx)** | Java | `Linux / Windows / macOS` | Dex-to-Java decompiler for Android APK static analysis (`MASVS v2.1.0`) |
| **[Frida](https://github.com/frida/frida)** | C / JS / Python | `Linux / Windows / macOS` | Dynamic instrumentation toolkit for Android, iOS, Electron, and native apps |
| **[objection](https://github.com/sensepost/objection)** | Python | `Linux / Windows / macOS` | Runtime mobile exploration built on `Frida` (SSL pinning and keystore checks) |
| **[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)** | Python | `Linux / Windows / macOS` | Automated mobile static/dynamic analyzer (`Android`/`iOS`) |
| **[Apktool](https://github.com/iBotPeaches/Apktool)** | Java | `Linux / Windows / macOS` | Android APK resource decoding, smali patching, and rebuilding |
| **[Binwalk v3](https://github.com/ReFirmLabs/binwalk)** | Rust | `Linux / macOS` | High-speed firmware extraction and embedded filesystem analysis |
| **[EMBA](https://github.com/e-m-b-a/emba)** | Bash / Docker | `Linux` | Automated embedded firmware extractor, QEMU user-mode emulator, and CVE analyzer |
| **[FACT](https://github.com/fkie-cad/FACT_core)** | Python | `Linux` | Firmware Analysis and Comparison Tool for embedded IoT binary auditing |
| **[OpenOCD](https://github.com/openocd-org/openocd)** | C | `Linux / Windows / macOS` | On-chip `JTAG` and `SWD` hardware debugging and flash memory readout |
| **[flashrom](https://github.com/flashrom/flashrom)** | C | `Linux / BSD / macOS` | SPI, NOR, and NAND flash memory chip extraction and verification |
| **[aircrack-ng](https://github.com/aircrack-ng/aircrack-ng)** | C | `Linux` (primary monitor/injection) / Windows / macOS | Wi-Fi packet capture, injection, and key auditing suite |
| **[hcxdumptool](https://github.com/ZerBea/hcxdumptool)** | C | `Linux` | Modern PMKID/EAPOL capture feeding `hashcat` (`-m 22000`) |
| **[hcxtools](https://github.com/ZerBea/hcxtools)** | C | `Linux` | Companion capture converters (`hcxpcapngtool`) preparing dumps for `hashcat` (`-m 22000`) |
| **[hostapd-mana](https://github.com/sensepost/hostapd-mana)** | C | `Linux` | Rogue EAP and `WPA2/WPA3-Enterprise 802.1X` assessment toolkit |
| **[bettercap](https://github.com/bettercap/bettercap)** | Go | `Linux / Windows / macOS` | Network, BLE, and Wi-Fi reconnaissance and MITM framework |
| **[Wifiphisher](https://github.com/wifiphisher/wifiphisher)** | Python | `Linux` | Rogue access point and `802.1X`/captive-portal auditing tool |
| **[Airgeddon](https://github.com/v1s1t0r1sh3r3/airgeddon)** | Bash | `Linux` | Multi-use wireless auditing script requiring Linux monitor-mode drivers |

---

## Deprecated, Archived and Migrated Tool Replacements

Never install unmaintained or archived offensive repositories into your production assessment workstation. Use their verified active 2027 replacements:

| Retired / Archived / Migrated Repository | Status | Verified 2027 Replacement |
|---|---|---|
| `m4ll0k/Infoga` | Removed (`HTTP 404`) | **[theHarvester](https://github.com/laramies/theHarvester)** |
| `vanhauser-thc/thc-hydra` | Archived (December 1, 2026) | **[Legba](https://github.com/evilsocket/legba)** |
| `HavocFramework/Havoc` | Archived (February 20, 2026) | **[Sliver](https://github.com/BishopFox/sliver)** / **[Mythic](https://github.com/its-a-feature/Mythic)** / **[AdaptixC2](https://github.com/Adaptix-Framework/AdaptixC2)** |
| `Azure/PyRIT` | Archived (March 25, 2026; migrated) | **[microsoft/PyRIT](https://github.com/microsoft/PyRIT)** |
| `byt3bl33d3r/CrackMapExec` | Deprecated / unmaintained | **[NetExec (`nxc`)](https://github.com/Pennyw0rth/NetExec)** |
| `BloodHoundAD/BloodHound` | Legacy Neo4j v4 (superseded) | **[BloodHound CE](https://github.com/SpecterOps/BloodHound)** |
| `mitre/caldera` | Migrated organization | **[Apache CALDERA](https://github.com/apache/caldera)** |
| `drwetter/testssl.sh` | Migrated organization | **[testssl.sh](https://github.com/testssl/testssl.sh)** |
| `hahwul/a2sv` | Archived (2020) | **[testssl.sh](https://github.com/testssl/testssl.sh)** / **[tlsx](https://github.com/projectdiscovery/tlsx)** |
| `P0cL4bs/WiFi-Pumpkin` | Deprecated / archived (2020) | **[bettercap](https://github.com/bettercap/bettercap)** / **[Wifiphisher](https://github.com/wifiphisher/wifiphisher)** |
| `agusmakmun/Python-Wordlist-Generator` | Abandoned (2019) | **[SecLists](https://github.com/danielmiessler/SecLists)** / `hashcat` rules |
| `immunIT/drupwn` | Abandoned (2020) | **[Droopescan](https://github.com/SamJoan/droopescan)** / **[nuclei](https://github.com/projectdiscovery/nuclei)** |
| `4w4k3/KnockMail` | Abandoned (2021) | **[theHarvester](https://github.com/laramies/theHarvester)** |
| `hatRiot/zarp` | Abandoned (2023) | **[bettercap](https://github.com/bettercap/bettercap)** / **[Responder](https://github.com/lgandx/Responder)** |
| `ncsa/ssh-auditor` | Abandoned (2023) | **[Legba](https://github.com/evilsocket/legba)** / **[Nmap](https://github.com/nmap/nmap)** NSE |
| `Screetsec/TheFatRat` | Unmaintained / heavily signatured | **[Sliver](https://github.com/BishopFox/sliver)** / **[Mythic](https://github.com/its-a-feature/Mythic)** / custom Phase 1 & Track A loaders |
| `Tuhinshubhra/RED_HAWK` | Abandoned (2018) | **[httpx](https://github.com/projectdiscovery/httpx)** / **[katana](https://github.com/projectdiscovery/katana)** / **[nuclei](https://github.com/projectdiscovery/nuclei)** |
| `cSploit/android` | Abandoned Android 4.x toolkit | **[Frida](https://github.com/frida/frida)** / **[objection](https://github.com/sensepost/objection)** / **[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)** |

---

## Verified Practice Platforms and Self-Hosted Vulnerable Targets

### Beginner-Friendly

- **[TryHackMe](https://tryhackme.com/)** - Guided learning paths and our **[Free TryHackMe Practice Checklist](tryhackme-rooms.md)**
- **[OverTheWire](https://overthewire.org/)** - Linux, networking, and binary war games (`Bandit`, `Natas`, `Leviathan`)
- **[HackThisSite](https://www.hackthissite.org/)** - Classic web, logic, and CTF challenges
- **[Defend the Web](https://defendtheweb.net/)** - Interactive security puzzles
- **[picoCTF](https://picoctf.org/)** - Free beginner-to-intermediate CTF challenges

### Intermediate

- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** - Free world-class web, API, auth, and HTTP/2 training labs
- **[Hack The Box](https://www.hackthebox.com/)** - Realistic offensive machines, Pro Labs, and HTB Academy paths
- **[pwn.college](https://pwn.college/)** - Structured free Linux, assembly, binary exploitation, and systems security dojos
- **[VulnHub](https://www.vulnhub.com/)** - Downloadable offline vulnerable virtual machines
- **[Root-Me](https://www.root-me.org/)** - Multi-category web, RE, forensic, and network challenges

### Advanced

- **[OffSec Proving Grounds](https://www.offsec.com/products/proving-grounds/)** - Realistic OSCP-aligned targets (`PG Play` and `PG Practice`)
- **[SANS Cyber Ranges](https://www.sans.org/cyber-ranges)** - Competitive scenario-based cyber range exercises
- **[Cybrary](https://www.cybrary.it/)** - Guided security role courses and lab paths
- **[CTFtime](https://ctftime.org/)** - Global CTF calendar, team rankings, and challenge write-up archive

### Self-Hosted Vulnerable Lab Targets (Local Containers and Ranges)

- **[OWASP Juice Shop](https://github.com/juice-shop/juice-shop)** - Modern single-page web application for Phase 3 manual testing
- **[OWASP crAPI](https://github.com/OWASP/crAPI)** - Completely Ridiculous API targeting `OWASP API Security Top 10 (2023)`
- **[DVGA](https://github.com/dolevf/Damn-Vulnerable-GraphQL-Application)** - Damn Vulnerable GraphQL Application for `InQL` and GraphQL exploitation
- **[DVWA](https://github.com/digininja/DVWA)** - Local containerized web fundamentals practice target
- **[GOAD](https://github.com/Orange-Cyberdefense/GOAD)** - Game of Active Directory multi-forest lab (`GOAD-Light` / full range)
- **[CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat)** - Rhino Security Labs vulnerable-by-design AWS deployment scenarios
- **[IAM Vulnerable](https://github.com/BishopFox/iam-vulnerable)** - Terraform AWS IAM privilege-escalation testbed
- **[Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat)** - Interactive vulnerable Kubernetes cluster security playground

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Certifications](certifications.md) | [TryHackMe Rooms](tryhackme-rooms.md) | [Community Channels](community-channels.md)
