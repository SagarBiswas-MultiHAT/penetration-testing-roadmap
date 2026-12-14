# 472 Free TryHackMe Rooms: Master Practice Checklist (2027 Edition)

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Certifications](certifications.md) | [Tools Directory](tools-directory.md) | [Community Channels](community-channels.md)

> **Verified Free Practice Checklist:** Deduplicated catalog of **472 free-tier TryHackMe rooms** mapped to Phases 0-6 and Tracks A-E, with **12 confirmed subscriber-only legacy rooms** cleanly isolated in a separate appendix.

> [!NOTE]
> **Verification and Honesty Policy:** This checklist was audited from 537 legacy links down to **484 unique rooms** (55 duplicate or alias links removed, 2 malformed double-bracket links repaired, 54 personal `[x]` checkboxes reset to `[ ]`, 2 verified free Phase 4 rooms added from the Phase 4 handbook, mislabeled titles and slugs corrected, and 12 confirmed subscriber-only rooms moved to [Legacy Rooms (Now Subscriber-Only)](#legacy-rooms-now-subscriber-only)). Automated server-side HTTP probes against `tryhackme.com` currently encounter Vercel Security Checkpoint (`HTTP 429`), so if you notice any additional legacy room move behind a paywall in a signed-in browser, please open a [Broken Link Report](../.github/ISSUE_TEMPLATE/broken-link-report.md).

---

## Table of Contents

- [Zero-to-Elite Lab Progression and Discipline](#zero-to-elite-lab-progression-and-discipline)
- [High-ROI Core Sprint (Recommended Phase Order)](#high-roi-core-sprint-recommended-phase-order)
- [Where TryHackMe Free Tier Stops (2027 Gap Map)](#where-tryhackme-free-tier-stops-2027-gap-map)
- [Category Overview and Phase Mapping](#category-overview-and-phase-mapping)
- [Free-Tier Practice Rooms (472 Rooms)](#free-tier-practice-rooms-472-rooms)
- [Legacy Rooms (Now Subscriber-Only)](#legacy-rooms-now-subscriber-only)

---

## Zero-to-Elite Lab Progression and Discipline

Do not treat this 472-room list as a random bucket list to grind top-to-bottom. Top 0.0001% operators treat free labs as **targeted Gatekeeper drills**: match rooms strictly to your current Phase (G0-G5) and pivot to modern external/local ranges as soon as TryHackMe's free tier hits a 2027 ceiling.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/tryhackme-rooms.md/Diagram_1_Zero-to-Elite_Lab_Progression_and_Discipline_Phase_Progression.png" alt="Zero-to-Elite Lab Progression and Discipline (Phase Progression)" width="1300"/>

</td></tr></table>
</div>

---

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/tryhackme-rooms.md/Diagram_2_Zero-to-Elite_Lab_Progression_and_Discipline_Lab_Execution_Loop.png" alt="Zero-to-Elite Lab Progression and Discipline (Lab Execution Loop)" width="1100"/>

</td></tr></table>
</div>

---

## High-ROI Core Sprint (Recommended Phase Order)

If you want maximum offensive skill per hour before moving to Hack The Box, Proving Grounds, and local ranges, clear this curated **~40-room core sprint** in Phase order first:

| Roadmap Phase | High-ROI Free TryHackMe Rooms (Exact Priority Sequence) |
|---|---|
| **Phase 0 (Gate G0)** | [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1), [Linux File System Analysis](https://tryhackme.com/room/linuxfilesystemanalysis), [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx), [Windows Fundamentals 2](https://tryhackme.com/room/windowsfundamentals2x0x), [Windows Incident Surface](https://tryhackme.com/room/winincidentsurface), [Introductory Networking](https://tryhackme.com/room/introtonetworking), [HTTP in detail](https://tryhackme.com/room/httpindetail), [DNS in detail](https://tryhackme.com/room/dnsindetail), [TShark](https://tryhackme.com/room/tshark), [x86 Architecture Overview](https://tryhackme.com/room/x8664arch), [Introduction to Cryptography](https://tryhackme.com/room/cryptographyintro) |
| **Phase 1 (Gate G1)** | [Python Basics](https://tryhackme.com/room/pythonbasics), [Python Playground](https://tryhackme.com/room/pythonplayground), [Intro PoC Scripting](https://tryhackme.com/room/intropocscripting), [Bash Scripting](https://tryhackme.com/room/bashscripting), [JavaScript Basics](https://tryhackme.com/room/javascriptbasics), [Learn Rust](https://tryhackme.com/room/rust) |
| **Phase 2 (Gate G2)** | [Passive Reconnaissance](https://tryhackme.com/room/passiverecon), [Active Reconnaissance](https://tryhackme.com/room/activerecon), [Content Discovery](https://tryhackme.com/room/contentdiscovery), [Nmap Live Host Discovery](https://tryhackme.com/room/nmap01), [Nmap](https://tryhackme.com/room/furthernmap), [Shodan.io](https://tryhackme.com/room/shodan), [Google Dorking](https://tryhackme.com/room/googledorking), [Red Team Recon](https://tryhackme.com/room/redteamrecon) |
| **Phase 3 (Gate G3)** | [Burp Suite: The Basics](https://tryhackme.com/room/burpsuitebasics), [Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater), [ffuf](https://tryhackme.com/room/ffuf), [Walking An Application](https://tryhackme.com/room/walkinganapplication), [OWASP Broken Access Control](https://tryhackme.com/room/owaspbrokenaccesscontrol), [SQL Injection](https://tryhackme.com/room/sqlinjectionlm), [NoSQL Injection](https://tryhackme.com/room/nosqlinjectiontutorial), [SSTI](https://tryhackme.com/room/learnssti), [XSS](https://tryhackme.com/room/axss), [File Inclusion, Path Traversal](https://tryhackme.com/room/filepathtraversal), [Race Conditions](https://tryhackme.com/room/raceconditions) |
| **Phase 4 (Gate G4)** | [Linux Privilege Escalation](https://tryhackme.com/room/linprivesc), [Windows PrivEsc](https://tryhackme.com/room/windows10privesc), [Kenobi](https://tryhackme.com/room/kenobi), [Relevant](https://tryhackme.com/room/relevant), [Attacktive Directory](https://tryhackme.com/room/attacktivedirectory), [VulnNet: Roasted](https://tryhackme.com/room/vulnnetroasted), [Enterprise](https://tryhackme.com/room/enterprise), [RazorBlack](https://tryhackme.com/room/raz0rblack), [Internal](https://tryhackme.com/room/internal) |
| **Phase 5 (Gate G5)** | [Intro to Docker](https://tryhackme.com/room/introtodockerk8pdqk), [Intro to IaC](https://tryhackme.com/room/introtoiac), [K8s Runtime Security](https://tryhackme.com/room/k8sruntimesecurity), [K8s Best Security Practices](https://tryhackme.com/room/k8sbestsecuritypractices), [Cluster Hardening](https://tryhackme.com/room/clusterhardening) |
| **Tracks A, C & E** | [Intro to Detection Engineering](https://tryhackme.com/room/introtodetectionengineering), [Carnage](https://tryhackme.com/room/c2carnage), [CC: Ghidra](https://tryhackme.com/room/ccghidra), [Reversing ELF](https://tryhackme.com/room/reverselfiles), [Intro To Pwntools](https://tryhackme.com/room/introtopwntools), [Android Hacking 101](https://tryhackme.com/room/androidhacking101), [Wifi Hacking 101](https://tryhackme.com/room/wifihacking101), [Dumping Router Firmware](https://tryhackme.com/room/rfirmware) |

---

## Where TryHackMe Free Tier Stops (2027 Gap Map)

> [!IMPORTANT]
> **Avoid the "TryHackMe-Only" Plateau:** TryHackMe's free tier excels at Phase 0-2 fundamentals, classic Linux/Windows PrivEsc, and introductory CTF flow, but it **does not cover** the full 2027 commercial bar on its own. Pair this checklist with the exact free/local ranges below:
>
> - **Phase 3 Modern Web/API Gaps:** TryHackMe free rooms stop short of deep HTTP/2 request smuggling, OAuth/OIDC/FIDO2 passkey edge cases, GraphQL/gRPC exploitation, and web cache poisoning/deception. Complete **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** (\$0) and local **OWASP crAPI** / **DVGA** before claiming Gate G3.
> - **Phase 4 2027 AD Gaps:** Free AD rooms (Attacktive Directory, VulnNet: Roasted, Enterprise, RazorBlack) teach classic Kerberoasting and SMB/ACLs, not Windows Server 2025 hardened defaults (default SMB/LDAP signing, Credential Guard, NTLM deprecation, IAKerb, dMSA BadSuccessor, or AD CS ESC1-ESC17). Deploy **GOAD** (GOAD-Light on 16GB) as specified in the [Home Lab Blueprint](../guides/home-lab-blueprint.md).
> - **Phase 5 Cloud, CI/CD & Agentic AI Gaps:** Free rooms cover Docker/Kubernetes hardening basics, not AWS IAM/IMDSv2, Microsoft Entra ID/PRT, GitHub Actions Poisoned Pipeline Execution (PPE), or OWASP LLM 2025 / OWASP Agentic 2026 (MCP + RAG) attacks. Use **CloudGoat**, **Kubernetes Goat**, and a local **Ollama + MCP** container lab.
> - **Track C & E Gaps:** Pair the free Buffer Overflow and RE rooms with **[pwn.college](https://pwn.college/)** (modern glibc heap, ROP, sandboxing, AFL++ fuzzing) and physical/emulated firmware labs (EMBA + Frida).

---

## Category Overview and Phase Mapping

| Category | Roadmap Phase | Free Rooms | Progress |
|---|---|---:|---:|
| [Introductory Rooms](#introductory-rooms) | Phase 0 | 22 | 0 / 22 |
| [Linux Fundamentals](#linux-fundamentals) | Phase 0 | 2 | 0 / 2 |
| [Windows Fundamentals](#windows-fundamentals) | Phase 0 | 2 | 0 / 2 |
| [Basic Rooms](#basic-rooms) | Phase 0 / Phase 2 | 14 | 0 / 14 |
| [Reconnaissance](#reconnaissance) | Phase 2 | 10 | 0 / 10 |
| [Scripting](#scripting) | Phase 1 | 7 | 0 / 7 |
| [Networking](#networking) | Phase 0 | 6 | 0 / 6 |
| [Tooling](#tooling) | Phases 0-3 | 18 | 0 / 18 |
| [Container Security](#container-security) | Phase 5 | 3 | 0 / 3 |
| [Cryptography and Hashes](#cryptography-and-hashes) | Phase 0 | 7 | 0 / 7 |
| [Steganography](#steganography) | CTF Practice | 6 | 0 / 6 |
| [Web Security](#web-security) | Phase 3 | 28 | 0 / 28 |
| [Android Security](#android-security) | Track E | 1 | 0 / 1 |
| [Forensics](#forensics) | Phase 0 / DFIR | 17 | 0 / 17 |
| [Wi-Fi Hacking](#wi-fi-hacking) | Track E | 1 | 0 / 1 |
| [Reverse Engineering](#reverse-engineering) | Track C | 9 | 0 / 9 |
| [Malware Analysis](#malware-analysis) | Track A / DFIR | 8 | 0 / 8 |
| [Privilege Escalation](#privilege-escalation) | Phase 4 | 12 | 0 / 12 |
| [Windows Internals and Triage](#windows-internals-and-triage) | Phase 0 / Phase 4 | 9 | 0 / 9 |
| [Active Directory](#active-directory) | Phase 4 | 4 | 0 / 4 |
| [PCAP Analysis](#pcap-analysis) | Phase 0 / Phase 4 | 3 | 0 / 3 |
| [Buffer Overflow](#buffer-overflow) | Track C | 4 | 0 / 4 |
| [Easy CTF](#easy-ctf) | Phases 3-4 Practice | 85 | 0 / 85 |
| [Medium CTF](#medium-ctf) | Phases 3-4 Practice | 99 | 0 / 99 |
| [Hard CTF](#hard-ctf) | Gate G4+ Practice | 41 | 0 / 41 |
| [Insane CTF](#insane-ctf) | Elite Practice | 1 | 0 / 1 |
| [Miscellaneous](#miscellaneous) | Cross-Phase Practice | 41 | 0 / 41 |
| [Special Events](#special-events) | Seasonal / Cross-Phase | 12 | 0 / 12 |
| **Total Free-Tier Rooms** | **Phases 0-6 & Tracks A-E** | **472** | **0 / 472** |

*Excluded from Free-Tier total above: [12 Legacy Rooms (Now Subscriber-Only)](#legacy-rooms-now-subscriber-only).*

---
## Free-Tier Practice Rooms (472 Rooms)

### Introductory Rooms

- [ ] [Hosted Hypervisors](https://tryhackme.com/room/hostedhypervisors)
- [ ] [Enumeration & Brute Force](https://tryhackme.com/room/enumerationbruteforce)
- [ ] [Introduction to CryptOps](https://tryhackme.com/room/introductiontocryptops)
- [ ] [Linux File System Analysis](https://tryhackme.com/room/linuxfilesystemanalysis)
- [ ] [Threat Hunting: Foothold](https://tryhackme.com/room/threathuntingfoothold)
- [ ] [Threat Hunting: Introduction](https://tryhackme.com/room/introductiontothreathunting)
- [ ] [Preparation](https://tryhackme.com/room/preparation)
- [ ] [Intro to Logs](https://tryhackme.com/room/introtologs)
- [ ] [Intro to Threat Emulation](https://tryhackme.com/room/threatemulationintro)
- [ ] [Security Engineer Intro](https://tryhackme.com/room/securityengineerintro)
- [ ] [Intro to Docker](https://tryhackme.com/room/introtodockerk8pdqk)
- [ ] [SDLC](https://tryhackme.com/room/sdlc)
- [ ] [Welcome](https://tryhackme.com/room/hello)
- [ ] [How to use TryHackMe](https://tryhackme.com/room/howtousetryhackme)
- [ ] [Tutorial](https://tryhackme.com/room/tutorial)
- [ ] [OpenVPN](https://tryhackme.com/room/openvpn)
- [ ] [Learning Cyber Security](https://tryhackme.com/room/beginnerpathintro)
- [ ] [Starting Out In Cyber Sec](https://tryhackme.com/room/startingoutincybersec)
- [ ] [Introductory Researching](https://tryhackme.com/room/introtoresearch)
- [ ] [Regular expressions](https://tryhackme.com/room/catregex)
- [ ] [Careers in Cyber](https://tryhackme.com/room/careersincyber)
- [ ] [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo)

### Linux Fundamentals

- [ ] [Linux Modules](https://tryhackme.com/room/linuxmodules)
- [ ] [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)

### Windows Fundamentals

- [ ] [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx)
- [ ] [Windows Fundamentals 2](https://tryhackme.com/room/windowsfundamentals2x0x)

### Basic Rooms

- [ ] [Hypervisor Internals](https://tryhackme.com/room/hypervisorinternals)
- [ ] [Splunk: Exploring SPL](https://tryhackme.com/room/splunkexploringspl)
- [ ] [ParrotPost: Phishing Analysis](https://tryhackme.com/room/parrotpost)
- [ ] [x86 Architecture Overview](https://tryhackme.com/room/x8664arch)
- [ ] [Threat Intelligence for SOC](https://tryhackme.com/room/threatintelligenceforsoc)
- [ ] [Basic Pentesting](https://tryhackme.com/room/basicpentestingjt)
- [ ] [Pentesting Fundamentals](https://tryhackme.com/room/pentestingfundamentals)
- [ ] [Principles of Security](https://tryhackme.com/room/principlesofsecurity)
- [ ] [The Hacker Methodology](https://tryhackme.com/room/hackermethodology)
- [ ] [Physical Security Intro](https://tryhackme.com/room/physicalsecurityintro)
- [ ] [Linux Strength Training](https://tryhackme.com/room/linuxstrengthtraining)
- [ ] [OpenVAS](https://tryhackme.com/room/openvas)
- [ ] [ISO27001](https://tryhackme.com/room/iso27001)
- [ ] [UltraTech](https://tryhackme.com/room/ultratech1)

### Reconnaissance

- [ ] [Passive Reconnaissance](https://tryhackme.com/room/passiverecon)
- [ ] [Active Reconnaissance](https://tryhackme.com/room/activerecon)
- [ ] [Content Discovery](https://tryhackme.com/room/contentdiscovery)
- [ ] [OhSINT](https://tryhackme.com/room/ohsint)
- [ ] [Shodan.io](https://tryhackme.com/room/shodan)
- [ ] [Google Dorking](https://tryhackme.com/room/googledorking)
- [ ] [WebOSINT](https://tryhackme.com/room/webosint)
- [ ] [Sakura Room](https://tryhackme.com/room/sakura)
- [ ] [Red Team Recon](https://tryhackme.com/room/redteamrecon)
- [ ] [Searchlight - IMINT](https://tryhackme.com/room/searchlightosint)

### Scripting

- [ ] [Python Basics](https://tryhackme.com/room/pythonbasics)
- [ ] [Python Playground](https://tryhackme.com/room/pythonplayground)
- [ ] [Intro PoC Scripting](https://tryhackme.com/room/intropocscripting)
- [ ] [Peak Hill](https://tryhackme.com/room/peakhill)
- [ ] [JavaScript Basics](https://tryhackme.com/room/javascriptbasics)
- [ ] [Bash Scripting](https://tryhackme.com/room/bashscripting)
- [ ] [Learn Rust](https://tryhackme.com/room/rust)

### Networking

- [ ] [Introductory Networking](https://tryhackme.com/room/introtonetworking)
- [ ] [What is Networking?](https://tryhackme.com/room/whatisnetworking)
- [ ] [Networking](https://tryhackme.com/room/bpnetworking)
- [ ] [HTTP in detail](https://tryhackme.com/room/httpindetail)
- [ ] [DNS in detail](https://tryhackme.com/room/dnsindetail)
- [ ] [Dumping Router Firmware](https://tryhackme.com/room/rfirmware)

### Tooling

- [ ] [Snyk Open Source](https://tryhackme.com/room/snykopensource)
- [ ] [Snyk Code](https://tryhackme.com/room/snykcode)
- [ ] [Intro to IaC](https://tryhackme.com/room/introtoiac)
- [ ] [Metasploit: Introduction](https://tryhackme.com/room/metasploitintro)
- [ ] [tmux](https://tryhackme.com/room/rptmux)
- [ ] [REmux The Tmux](https://tryhackme.com/room/tmuxremux)
- [ ] [Hydra](https://tryhackme.com/room/hydra) *(2027 note: use this room for auth-testing fundamentals; prefer Legba in engagements since 	hc-hydra was archived Dec 2026)*
- [ ] [Toolbox: Vim](https://tryhackme.com/room/toolboxvim)
- [ ] [Introduction to OWASP ZAP](https://tryhackme.com/room/learnowaspzap)
- [ ] [Phishing: HiddenEye](https://tryhackme.com/room/phishinghiddeneye)
- [ ] [RustScan](https://tryhackme.com/room/rustscan)
- [ ] [Nessus](https://tryhackme.com/room/rpnessusredux)
- [ ] [Nmap Live Host Discovery](https://tryhackme.com/room/nmap01)
- [ ] [Nmap](https://tryhackme.com/room/furthernmap)
- [ ] [TShark](https://tryhackme.com/room/tshark)
- [ ] [ffuf](https://tryhackme.com/room/ffuf)
- [ ] [Burp Suite: The Basics](https://tryhackme.com/room/burpsuitebasics)
- [ ] [Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater)

### Container Security

- [ ] [K8s Runtime Security](https://tryhackme.com/room/k8sruntimesecurity)
- [ ] [K8s Best Security Practices](https://tryhackme.com/room/k8sbestsecuritypractices)
- [ ] [Cluster Hardening](https://tryhackme.com/room/clusterhardening)

### Cryptography and Hashes

- [ ] [Breaking RSA](https://tryhackme.com/room/breakrsa)
- [ ] [Cryptography for Dummies](https://tryhackme.com/room/cryptographyfordummies)
- [ ] [Crack the hash](https://tryhackme.com/room/crackthehash)
- [ ] [Crack The Hash Level 2](https://tryhackme.com/room/crackthehashlevel2)
- [ ] [Agent Sudo](https://tryhackme.com/room/agentsudoctf)
- [ ] [Brute It](https://tryhackme.com/room/bruteit)
- [ ] [Introduction to Cryptography](https://tryhackme.com/room/cryptographyintro)

### Steganography

- [ ] [CC: Steganography](https://tryhackme.com/room/ccstego)
- [ ] [Cicada-3301 Vol:1](https://tryhackme.com/room/cicada3301vol1)
- [ ] [Musical Stego](https://tryhackme.com/room/musicalstego)
- [ ] [Madness](https://tryhackme.com/room/madness)
- [ ] [Psycho Break](https://tryhackme.com/room/psychobreak)
- [ ] [Unstable Twin](https://tryhackme.com/room/unstabletwin)

### Web Security

- [ ] [Microservices Architectures](https://tryhackme.com/room/microservicearchitectures)
- [ ] [NoSQL Injection](https://tryhackme.com/room/nosqlinjectiontutorial)
- [ ] [XSS](https://tryhackme.com/room/axss)
- [ ] [CSRF](https://tryhackme.com/room/csrfV2)
- [ ] [File Inclusion, Path Traversal](https://tryhackme.com/room/filepathtraversal)
- [ ] [OWASP Broken Access Control](https://tryhackme.com/room/owaspbrokenaccesscontrol)
- [ ] [Web Fundamentals](https://tryhackme.com/room/webfundamentals)
- [ ] [Vulnerabilities 101](https://tryhackme.com/room/vulnerabilities101)
- [ ] [Walking An Application](https://tryhackme.com/room/walkinganapplication)
- [ ] [OWASP Top 10 - 2021](https://tryhackme.com/room/owasptop102021)
- [ ] [OWASP Top 10](https://tryhackme.com/room/owasptop10)
- [ ] [OWASP Juice Shop](https://tryhackme.com/room/owaspjuiceshop)
- [ ] [OWASP Mutillidae II](https://tryhackme.com/room/owaspmutillidae)
- [ ] [WebGOAT](https://tryhackme.com/room/webgoat)
- [ ] [Web Application Security](https://tryhackme.com/room/introwebapplicationsecurity)
- [ ] [DVWA](https://tryhackme.com/room/dvwa)
- [ ] [VulnNet](https://tryhackme.com/room/vulnnet1)
- [ ] [Juicy Details](https://tryhackme.com/room/juicydetails)
- [ ] [Vulnversity](https://tryhackme.com/room/vulnversity)
- [ ] [SQL Injection Lab](https://tryhackme.com/room/sqlilab)
- [ ] [SSTI](https://tryhackme.com/room/learnssti)
- [ ] [SQL Injection](https://tryhackme.com/room/sqlinjectionlm)
- [ ] [Ignite](https://tryhackme.com/room/ignite)
- [ ] [Overpass](https://tryhackme.com/room/overpass)
- [ ] [Year of the Rabbit](https://tryhackme.com/room/yearoftherabbit)
- [ ] [Develpy](https://tryhackme.com/room/bsidesgtdevelpy)
- [ ] [Jack-of-All-Trades](https://tryhackme.com/room/jackofalltrades)
- [ ] [Bolt](https://tryhackme.com/room/bolt)

### Android Security

- [ ] [Android Hacking 101](https://tryhackme.com/room/androidhacking101)

### Forensics

- [ ] [Linux Incident Surface](https://tryhackme.com/room/linuxincidentsurface)
- [ ] [IR Playbooks](https://tryhackme.com/room/irplaybooks)
- [ ] [Intro to Cold System Forensics](https://tryhackme.com/room/introtocoldsystemforensics)
- [ ] [Unified Kill Chain](https://tryhackme.com/room/unifiedkillchain)
- [ ] [Forensic Imaging](https://tryhackme.com/room/forensicimaging)
- [ ] [IR Philosophy and Ethics](https://tryhackme.com/room/irphilosophyethics)
- [ ] [Windows Applications Forensics](https://tryhackme.com/room/windowsapplications)
- [ ] [Legal Considerations in DFIR](https://tryhackme.com/room/dfirprocesslegalconsiderations)
- [ ] [Servidae: Log Analysis in ELK](https://tryhackme.com/room/servidae)
- [ ] [Cyber Kill Chain](https://tryhackme.com/room/cyberkillchainzmt)
- [ ] [Identification & Scoping](https://tryhackme.com/room/identificationandscoping)
- [ ] [Digital Forensics Case B4DM755](https://tryhackme.com/room/caseb4dm755)
- [ ] [Linux Server Forensics](https://tryhackme.com/room/linuxserverforensics)
- [ ] [Forensics](https://tryhackme.com/room/forensics)
- [ ] [Memory Forensics](https://tryhackme.com/room/memoryforensics)
- [ ] [Volatility](https://tryhackme.com/room/bpvolatility)
- [ ] [Disk Analysis & Autopsy](https://tryhackme.com/room/autopsy2ze0)

### Wi-Fi Hacking

- [ ] [Wifi Hacking 101](https://tryhackme.com/room/wifihacking101)

### Reverse Engineering

- [ ] [Windows x64 Assembly](https://tryhackme.com/room/win64assembly)
- [ ] [Reversing ELF](https://tryhackme.com/room/reverselfiles)
- [ ] [Windows Reversing Intro](https://tryhackme.com/room/windowsreversingintro)
- [ ] [JVM Reverse Engineering](https://tryhackme.com/room/jvmreverseengineering)
- [ ] [CC: Radare2](https://tryhackme.com/room/ccradare2)
- [ ] [CC: Ghidra](https://tryhackme.com/room/ccghidra)
- [ ] [Aster](https://tryhackme.com/room/aster)
- [ ] [Classic Passwd](https://tryhackme.com/room/classicpasswd)
- [ ] [REloaded](https://tryhackme.com/room/reloaded)

### Malware Analysis

- [ ] [Intro to Detection Engineering](https://tryhackme.com/room/introtodetectionengineering)
- [ ] [History of Malware](https://tryhackme.com/room/historyofmalware)
- [ ] [MAL: Malware Introductory](https://tryhackme.com/room/malmalintroductory)
- [ ] [Basic Malware RE](https://tryhackme.com/room/basicmalwarere)
- [ ] [MAL: Researching](https://tryhackme.com/room/malresearching)
- [ ] [Mobile Malware Analysis](https://tryhackme.com/room/mma)
- [ ] [Carnage](https://tryhackme.com/room/c2carnage)
- [ ] [Dunkle Materie](https://tryhackme.com/room/dunklematerieptxc9)

### Privilege Escalation

- [ ] [Linux Privilege Escalation](https://tryhackme.com/room/linprivesc)
- [ ] [Linux PrivEsc](https://tryhackme.com/room/linuxprivesc)
- [ ] [Linux PrivEsc Arena](https://tryhackme.com/room/linuxprivescarena)
- [ ] [Windows PrivEsc](https://tryhackme.com/room/windows10privesc)
- [ ] [Windows PrivEsc Arena](https://tryhackme.com/room/windowsprivescarena)
- [ ] [Linux Agency](https://tryhackme.com/room/linuxagency)
- [ ] [Sudo Security Bypass](https://tryhackme.com/room/sudovulnsbypass)
- [ ] [Sudo Buffer Overflow](https://tryhackme.com/room/sudovulnsbof)
- [ ] [Blaster](https://tryhackme.com/room/blaster)
- [ ] [Kenobi](https://tryhackme.com/room/kenobi)
- [ ] [c4ptur3-th3-fl4g](https://tryhackme.com/room/c4ptur3th3fl4g)
- [ ] [Pickle Rick](https://tryhackme.com/room/picklerick)

### Windows Internals and Triage

- [ ] [Windows Incident Surface](https://tryhackme.com/room/winincidentsurface)
- [ ] [Registry Persistence Detection](https://tryhackme.com/room/registrypersistencedetection)
- [ ] [Investigating Windows](https://tryhackme.com/room/investigatingwindows)
- [ ] [Investigating Windows 2.0](https://tryhackme.com/room/investigatingwindows2)
- [ ] [Investigating Windows 3.x](https://tryhackme.com/room/investigatingwindows3)
- [ ] [Blueprint](https://tryhackme.com/room/blueprint)
- [ ] [VulnNet: Active](https://tryhackme.com/room/vulnnetactive)
- [ ] [Anthem](https://tryhackme.com/room/anthem)
- [ ] [Blue](https://tryhackme.com/room/blue)

### Active Directory

- [ ] [Attacktive Directory](https://tryhackme.com/room/attacktivedirectory)
- [ ] [USTOUN](https://tryhackme.com/room/ustoun)
- [ ] [Enterprise](https://tryhackme.com/room/enterprise)
- [ ] [RazorBlack](https://tryhackme.com/room/raz0rblack)

### PCAP Analysis

- [ ] [h4cked](https://tryhackme.com/room/h4cked)
- [ ] [CCT2019](https://tryhackme.com/room/cct2019)
- [ ] [Overpass 2 - Hacked](https://tryhackme.com/room/overpass2hacked)

### Buffer Overflow

- [ ] [Buffer Overflow Prep](https://tryhackme.com/room/bufferoverflowprep)
- [ ] [Gatekeeper](https://tryhackme.com/room/gatekeeper)
- [ ] [Chronicle](https://tryhackme.com/room/chronicle)
- [ ] [Intro To Pwntools](https://tryhackme.com/room/introtopwntools)

### Easy CTF

- [ ] [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro)
- [ ] [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro)
- [ ] [Pyrat](https://tryhackme.com/room/pyrat)
- [ ] [Cheese CTF](https://tryhackme.com/room/cheesectfv10)
- [ ] [U.A. High School](https://tryhackme.com/room/yueiua)
- [ ] [Joomify](https://tryhackme.com/room/joomify)
- [ ] [Critical](https://tryhackme.com/room/critical)
- [ ] [Publisher](https://tryhackme.com/room/publisher)
- [ ] [Eviction](https://tryhackme.com/room/eviction)
- [ ] [Become a Hacker](https://tryhackme.com/room/becomeahackeroa)
- [ ] [W1seGuy](https://tryhackme.com/room/w1seguy)
- [ ] [mKingdom](https://tryhackme.com/room/mkingdom)
- [ ] [How Websites Work](https://tryhackme.com/room/howwebsiteswork)
- [ ] [Linux Process Analysis](https://tryhackme.com/room/linuxprocessanalysis)
- [ ] [CyberLens](https://tryhackme.com/room/cyberlensp6)
- [ ] [Security Principles](https://tryhackme.com/room/securityprinciples)
- [ ] [TryHack3M: Bricks Heist](https://tryhackme.com/room/tryhack3mbricksheist)
- [ ] [Creative](https://tryhackme.com/room/creative)
- [ ] [Putting it all together](https://tryhackme.com/room/puttingitalltogether)
- [ ] [Probe](https://tryhackme.com/room/probe)
- [ ] [Dreaming](https://tryhackme.com/room/dreaming)
- [ ] [Pyramid Of Pain](https://tryhackme.com/room/pyramidofpainax)
- [ ] [The Witch's Cauldron](https://tryhackme.com/room/cauldron)
- [ ] [Bulletproof Penguin](https://tryhackme.com/room/bppenguin)
- [ ] [Hijack](https://tryhackme.com/room/hijack)
- [ ] [Compiled](https://tryhackme.com/room/compiled)
- [ ] [Super Secret Tip](https://tryhackme.com/room/supersecrettip)
- [ ] [Lesson Learned?](https://tryhackme.com/room/lessonlearned)
- [ ] [Grep](https://tryhackme.com/room/greprtp)
- [ ] [Red](https://tryhackme.com/room/redisl33t)
- [ ] [Snapped "Phish"-ing Line](https://tryhackme.com/room/snappedphishingline)
- [ ] [Cat Pictures 2](https://tryhackme.com/room/catpictures2)
- [ ] [Flip](https://tryhackme.com/room/flip)
- [ ] [Valley!](https://tryhackme.com/room/valleype)
- [ ] [Capture!](https://tryhackme.com/room/capture)
- [ ] [Opacity](https://tryhackme.com/room/opacity)
- [ ] [LookBack](https://tryhackme.com/room/lookback)
- [ ] [Bugged](https://tryhackme.com/room/bugged)
- [ ] [GamingServer](https://tryhackme.com/room/gamingserver)
- [ ] [Confidential](https://tryhackme.com/room/confidential)
- [ ] [OverlayFS - CVE-2021-3493](https://tryhackme.com/room/overlayfs)
- [ ] [Bounty Hacker](https://tryhackme.com/room/cowboyhacker)
- [ ] [Fowsniff CTF](https://tryhackme.com/room/ctf)
- [ ] [RootMe](https://tryhackme.com/room/rrootme)
- [ ] [AttackerKB](https://tryhackme.com/room/attackerkb)
- [ ] [Library](https://tryhackme.com/room/bsidesgtlibrary)
- [ ] [Thompson](https://tryhackme.com/room/bsidesgtthompson)
- [ ] [Simple CTF](https://tryhackme.com/room/easyctf)
- [ ] [LazyAdmin](https://tryhackme.com/room/lazyadmin)
- [ ] [Anonforce](https://tryhackme.com/room/bsidesgtanonforce)
- [ ] [Wgel CTF](https://tryhackme.com/room/wgelctf)
- [ ] [Dav](https://tryhackme.com/room/bsidesgtdav)
- [ ] [Ninja Skills](https://tryhackme.com/room/ninjaskills)
- [ ] [Ice](https://tryhackme.com/room/ice)
- [ ] [Lian_Yu](https://tryhackme.com/room/lianyu)
- [ ] [The Cod Caper](https://tryhackme.com/room/thecodcaper)
- [ ] [Encryption - Crypto 101](https://tryhackme.com/room/encryptioncrypto101)
- [ ] [Brooklyn Nine Nine](https://tryhackme.com/room/brooklynninenine)
- [ ] [KoTH Food CTF](https://tryhackme.com/room/kothfoodctf)
- [ ] [Easy Peasy](https://tryhackme.com/room/easypeasyctf)
- [ ] [Tony the Tiger](https://tryhackme.com/room/tonythetiger)
- [ ] [CTF collection Vol.1](https://tryhackme.com/room/ctfcollectionvol1)
- [ ] [Smag Grotto](https://tryhackme.com/room/smaggrotto)
- [ ] [Couch](https://tryhackme.com/room/couch)
- [ ] [Source](https://tryhackme.com/room/source)
- [ ] [Gotta Catch'em All!](https://tryhackme.com/room/pokemon)
- [ ] [kiba](https://tryhackme.com/room/kiba)
- [ ] [Poster](https://tryhackme.com/room/poster)
- [ ] [Chocolate Factory](https://tryhackme.com/room/chocolatefactory)
- [ ] [Startup](https://tryhackme.com/room/startup)
- [ ] [Chill Hack](https://tryhackme.com/room/chillhack)
- [ ] [ColddBox: Easy](https://tryhackme.com/room/colddboxeasy)
- [ ] [GLITCH](https://tryhackme.com/room/glitch)
- [ ] [All in One](https://tryhackme.com/room/allinonemj)
- [ ] [Archangel](https://tryhackme.com/room/archangel)
- [ ] [Cyborg](https://tryhackme.com/room/cyborgt8)
- [ ] [Lunizz CTF](https://tryhackme.com/room/lunizzctfnd)
- [ ] [Badbyte](https://tryhackme.com/room/badbyte)
- [ ] [Team](https://tryhackme.com/room/teamcw)
- [ ] [VulnNet: Node](https://tryhackme.com/room/vulnnetnode)
- [ ] [VulnNet: Internal](https://tryhackme.com/room/vulnnetinternal)
- [ ] [Atlas](https://tryhackme.com/room/atlas)
- [ ] [VulnNet: Roasted](https://tryhackme.com/room/vulnnetroasted)
- [ ] [Cat Pictures](https://tryhackme.com/room/catpictures)
- [ ] [Mustacchio](https://tryhackme.com/room/mustacchio)

### Medium CTF

- [ ] [Backtrack](https://tryhackme.com/room/backtrack)
- [ ] [Extracted](https://tryhackme.com/room/extractedroom)
- [ ] [The London Bridge](https://tryhackme.com/room/thelondonbridge)
- [ ] [Breakme](https://tryhackme.com/room/breakmenu)
- [ ] [Block](https://tryhackme.com/room/blockroom)
- [ ] [APIWizards Breach](https://tryhackme.com/room/apiwizardsbreach)
- [ ] [New York Flankees](https://tryhackme.com/room/thenewyorkflankees)
- [ ] [Airplane](https://tryhackme.com/room/airplane)
- [ ] [Profiles](https://tryhackme.com/room/profilesroom)
- [ ] [Clocky](https://tryhackme.com/room/clocky)
- [ ] [Hack Smarter Security](https://tryhackme.com/room/hacksmartersecurity)
- [ ] [Kitty](https://tryhackme.com/room/kitty)
- [ ] [Umbrella](https://tryhackme.com/room/umbrella)
- [ ] [AVenger](https://tryhackme.com/room/avenger)
- [ ] [WhyHackMe](https://tryhackme.com/room/whyhackme)
- [ ] [Stealth](https://tryhackme.com/room/stealth)
- [ ] [Hunt Me I: Payment Collectors](https://tryhackme.com/room/paymentcollectors)
- [ ] [Hunt Me II: Typo Squatters](https://tryhackme.com/room/typosquatters)
- [ ] [Athena](https://tryhackme.com/room/4th3n4)
- [ ] [Crylo](https://tryhackme.com/room/crylo4a)
- [ ] [Forgotten Implant](https://tryhackme.com/room/forgottenimplant)
- [ ] [Race Conditions](https://tryhackme.com/room/raceconditions)
- [ ] [Weasel](https://tryhackme.com/room/weasel)
- [ ] [Prioritise](https://tryhackme.com/room/prioritise)
- [ ] [Boogeyman 1](https://tryhackme.com/room/boogeyman1)
- [ ] [Mr Robot CTF](https://tryhackme.com/room/mrrobot)
- [ ] [Unattended](https://tryhackme.com/room/unattended)
- [ ] [GoldenEye](https://tryhackme.com/room/goldeneye)
- [ ] [StuxCTF](https://tryhackme.com/room/stuxctf)
- [ ] [Boiler CTF](https://tryhackme.com/room/boilerctf2)
- [ ] [HA Joker CTF](https://tryhackme.com/room/jokerctf)
- [ ] [Biohazard](https://tryhackme.com/room/biohazard)
- [ ] [Break it](https://tryhackme.com/room/breakit)
- [ ] [Willow](https://tryhackme.com/room/willow)
- [ ] [The Marketplace](https://tryhackme.com/room/marketplace)
- [ ] [Nax](https://tryhackme.com/room/nax)
- [ ] [Mindgames](https://tryhackme.com/room/mindgames)
- [ ] [Anonymous](https://tryhackme.com/room/anonymous)
- [ ] [Blog](https://tryhackme.com/room/blog)
- [ ] [Wonderland](https://tryhackme.com/room/wonderland)
- [ ] [0day](https://tryhackme.com/room/0day)
- [ ] [CTF collection Vol.2](https://tryhackme.com/room/ctfcollectionvol2)
- [ ] [CMesS](https://tryhackme.com/room/cmess)
- [ ] [Deja Vu](https://tryhackme.com/room/dejavu)
- [ ] [hackerNote](https://tryhackme.com/room/hackernote)
- [ ] [dogcat](https://tryhackme.com/room/dogcat)
- [ ] [ConvertMyVideo](https://tryhackme.com/room/convertmyvideo)
- [ ] [KoTH Hackers](https://tryhackme.com/room/kothhackers)
- [ ] [Revenge](https://tryhackme.com/room/revenge)
- [ ] [harder](https://tryhackme.com/room/harder)
- [ ] [HaskHell](https://tryhackme.com/room/haskhell)
- [ ] [Undiscovered](https://tryhackme.com/room/undiscoveredup)
- [ ] [Break Out The Cage](https://tryhackme.com/room/breakoutthecage1)
- [ ] [The Impossible Challenge](https://tryhackme.com/room/theimpossiblechallenge)
- [ ] [Looking Glass](https://tryhackme.com/room/lookingglass)
- [ ] [Recovery](https://tryhackme.com/room/recovery)
- [ ] [Relevant](https://tryhackme.com/room/relevant)
- [ ] [Ghizer](https://tryhackme.com/room/ghizerctf)
- [ ] [Mnemonic](https://tryhackme.com/room/mnemonic)
- [ ] [WWBuddy](https://tryhackme.com/room/wwbuddy)
- [ ] [The Blob Blog](https://tryhackme.com/room/theblobblog)
- [ ] [Cooctus Stories](https://tryhackme.com/room/cooctusadventures)
- [ ] [One Piece](https://tryhackme.com/room/ctfonepiece65)
- [ ] [toc2](https://tryhackme.com/room/toc2)
- [ ] [NerdHerd](https://tryhackme.com/room/nerdherd)
- [ ] [Kubernetes Chall TDI 2020](https://tryhackme.com/room/kuberneteschalltdi2020)
- [ ] [The Server From Hell](https://tryhackme.com/room/theserverfromhell)
- [ ] [Jacob the Boss](https://tryhackme.com/room/jacobtheboss)
- [ ] [Unbaked Pie](https://tryhackme.com/room/unbakedpie)
- [ ] [Bookstore](https://tryhackme.com/room/bookstoreoc)
- [ ] [Overpass 3 - Hosting](https://tryhackme.com/room/overpass3hosting)
- [ ] [battery](https://tryhackme.com/room/battery)
- [ ] [Madeye's Castle](https://tryhackme.com/room/madeyescastle)
- [ ] [En-pass](https://tryhackme.com/room/enpass)
- [ ] [Sustah](https://tryhackme.com/room/sustah)
- [ ] [KaffeeSec - SoMeSINT](https://tryhackme.com/room/somesint)
- [ ] [Tokyo Ghoul](https://tryhackme.com/room/tokyoghoul666)
- [ ] [Watcher](https://tryhackme.com/room/watcher)
- [ ] [broker](https://tryhackme.com/room/broker)
- [ ] [Inferno](https://tryhackme.com/room/inferno)
- [ ] [VulnNet: dotpy](https://tryhackme.com/room/vulnnetdotpy)
- [ ] [Wekor](https://tryhackme.com/room/wekorra)
- [ ] [pyLon](https://tryhackme.com/room/pylonzf)
- [ ] [The Great Escape](https://tryhackme.com/room/thegreatescape)
- [ ] [SafeZone](https://tryhackme.com/room/safezone)
- [ ] [NahamStore](https://tryhackme.com/room/nahamstore)
- [ ] [Sweettooth Inc.](https://tryhackme.com/room/sweettoothinc)
- [ ] [Red Team OPSEC](https://tryhackme.com/room/opsec)
- [ ] [CMSpit](https://tryhackme.com/room/cmspit)
- [ ] [Super-Spam](https://tryhackme.com/room/superspamr)
- [ ] [That's The Ticket](https://tryhackme.com/room/thatstheticket)
- [ ] [Debug](https://tryhackme.com/room/debug)
- [ ] [Red Stone One Carat](https://tryhackme.com/room/redstoneonecarat)
- [ ] [Cold VVars](https://tryhackme.com/room/coldvvars)
- [ ] [Metamorphosis](https://tryhackme.com/room/metamorphosis)
- [ ] [SQHell](https://tryhackme.com/room/sqhell)
- [ ] [Fortress](https://tryhackme.com/room/fortress)
- [ ] [CyberCrafted](https://tryhackme.com/room/cybercrafted)
- [ ] [Road](https://tryhackme.com/room/road)

### Hard CTF

- [ ] [CERTain Doom](https://tryhackme.com/room/certaindoom)
- [ ] [Capture Returns](https://tryhackme.com/room/capturereturns)
- [ ] [Chrome](https://tryhackme.com/room/chrome)
- [ ] [Reset](https://tryhackme.com/room/resetui)
- [ ] [Motunui](https://tryhackme.com/room/motunui)
- [ ] [Spring](https://tryhackme.com/room/spring)
- [ ] [Brainpan 1](https://tryhackme.com/room/brainpan)
- [ ] [Borderlands](https://tryhackme.com/room/borderlands)
- [ ] [hc0n Christmas CTF](https://tryhackme.com/room/hc0nchristmasctf)
- [ ] [Daily Bugle](https://tryhackme.com/room/dailybugle)
- [ ] [Retro](https://tryhackme.com/room/retro)
- [ ] [Jeff](https://tryhackme.com/room/jeff)
- [ ] [Racetrack Bank](https://tryhackme.com/room/racetrackbank)
- [ ] [Dave's Blog](https://tryhackme.com/room/davesblog)
- [ ] [CherryBlossom](https://tryhackme.com/room/cherryblossom)
- [ ] [Iron Corp](https://tryhackme.com/room/ironcorp)
- [ ] [Carpe Diem 1](https://tryhackme.com/room/carpediem1)
- [ ] [Ra](https://tryhackme.com/room/ra)
- [ ] [Year of the Fox](https://tryhackme.com/room/yotf)
- [ ] [For Business Reasons](https://tryhackme.com/room/forbusinessreasons)
- [ ] [Anonymous Playground](https://tryhackme.com/room/anonymousplayground)
- [ ] [Misguided Ghosts](https://tryhackme.com/room/misguidedghosts)
- [ ] [Theseus](https://tryhackme.com/room/theseus)
- [ ] [Internal](https://tryhackme.com/room/internal)
- [ ] [Year of the Dog](https://tryhackme.com/room/yearofthedog)
- [ ] [You're in a cave](https://tryhackme.com/room/inacave)
- [ ] [Year of the Owl](https://tryhackme.com/room/yearoftheowl)
- [ ] [Year of the Pig](https://tryhackme.com/room/yearofthepig)
- [ ] [envizon](https://tryhackme.com/room/envizon)
- [ ] [GameBuzz](https://tryhackme.com/room/gamebuzz)
- [ ] [Fusion Corp](https://tryhackme.com/room/fusioncorp)
- [ ] [Crocc Crew](https://tryhackme.com/room/crocccrew)
- [ ] [Uranium CTF](https://tryhackme.com/room/uranium)
- [ ] [Year of the Jellyfish](https://tryhackme.com/room/yearofthejellyfish)
- [ ] [Rocket](https://tryhackme.com/room/rocket)
- [ ] [Squid Game](https://tryhackme.com/room/squidgameroom)
- [ ] [EnterPrize](https://tryhackme.com/room/enterprize)
- [ ] [Different CTF](https://tryhackme.com/room/adana)
- [ ] [VulnNet: dotjar](https://tryhackme.com/room/vulnnetdotjar)
- [ ] [M4tr1x: Exit Denied](https://tryhackme.com/room/m4tr1xexitdenied)
- [ ] [Shaker](https://tryhackme.com/room/shaker)

### Insane CTF

- [ ] [Frosteau Busy with Vim](https://tryhackme.com/room/busyvimfrosteau)

### Miscellaneous

- [ ] [PaperCut: CVE-2023-27350](https://tryhackme.com/room/papercut)
- [ ] [Moniker Link (CVE-2024-21413)](https://tryhackme.com/room/monikerlink)
- [ ] [Confluence CVE-2023-22515](https://tryhackme.com/room/confluence202322515)
- [ ] [GitLab CVE-2023-7028](https://tryhackme.com/room/gitlabcve20237028)
- [ ] [Cactus](https://tryhackme.com/room/cactus)
- [ ] [Looney Tunables](https://tryhackme.com/room/looneytunes)
- [ ] [Threat Intel & Containment](https://tryhackme.com/room/intelcreationandcontainment)
- [ ] [CVE-2023-38408](https://tryhackme.com/room/cve202338408)
- [ ] [Introduction to Django](https://tryhackme.com/room/django)
- [ ] [Git Happens](https://tryhackme.com/room/githappens)
- [ ] [Meltdown Explained](https://tryhackme.com/room/meltdownexplained)
- [ ] [Splunk](https://tryhackme.com/room/bpsplunk)
- [ ] [Linux Backdoors](https://tryhackme.com/room/linuxbackdoors)
- [ ] [Jupyter 101](https://tryhackme.com/room/jupyter101)
- [ ] [Geolocating Images](https://tryhackme.com/room/geolocatingimages)
- [ ] [Tor](https://tryhackme.com/room/torforbeginners)
- [ ] [tomghost](https://tryhackme.com/room/tomghost)
- [ ] [DLL HIJACKING](https://tryhackme.com/room/dllhijacking)
- [ ] [Intro to IoT Pentesting](https://tryhackme.com/room/iotintro)
- [ ] [Attacking ICS Plant #1](https://tryhackme.com/room/attackingics1)
- [ ] [Attacking ICS Plant #2](https://tryhackme.com/room/attackingics2)
- [ ] [Printer Hacking 101](https://tryhackme.com/room/printerhacking101)
- [ ] [DNS Manipulation](https://tryhackme.com/room/dnsmanipulation)
- [ ] [Introduction to Flask](https://tryhackme.com/room/flask)
- [ ] [MITRE](https://tryhackme.com/room/mitre)
- [ ] [magician](https://tryhackme.com/room/magician)
- [ ] [JPGChat](https://tryhackme.com/room/jpgchat)
- [ ] [Baron Samedit](https://tryhackme.com/room/sudovulnssamedit)
- [ ] [CVE-2021-41773/42013](https://tryhackme.com/room/cve202141773)
- [ ] [Binary Heaven](https://tryhackme.com/room/binaryheaven)
- [ ] [Git and Crumpets](https://tryhackme.com/room/gitandcrumpets)
- [ ] [Polkit: CVE-2021-3560](https://tryhackme.com/room/polkit)
- [ ] [Hip Flask](https://tryhackme.com/room/hipflask)
- [ ] [Bypass Disable Functions](https://tryhackme.com/room/bypassdisablefunctions)
- [ ] [Wordpress: CVE-2021-29447](https://tryhackme.com/room/wordpresscve202129447)
- [ ] [Linux Function Hooking](https://tryhackme.com/room/linuxfunctionhooking)
- [ ] [REvil Corp](https://tryhackme.com/room/revilcorp)
- [ ] [Solar, exploiting log4j](https://tryhackme.com/room/solar)
- [ ] [Conti](https://tryhackme.com/room/contiransomwarehgh)
- [ ] [Dirty Pipe: CVE-2022-0847](https://tryhackme.com/room/dirtypipe)
- [ ] [The find command](https://tryhackme.com/room/thefindcommand)

### Special Events

- [ ] [25 Days of Cyber Security](https://tryhackme.com/room/learncyberin25days)
- [ ] [Advent of Cyber 1 (2019)](https://tryhackme.com/room/25daysofchristmas)
- [ ] [Advent of Cyber 2 (2020)](https://tryhackme.com/room/adventofcyber2)
- [ ] [Advent of Cyber 3 (2021)](https://tryhackme.com/room/adventofcyber3)
- [ ] [Advent of Cyber 2022](https://tryhackme.com/room/adventofcyber4)
- [ ] [Advent of Cyber 2023](https://tryhackme.com/room/adventofcyber2023)
- [ ] [Advent of Cyber 2024](https://tryhackme.com/room/adventofcyber2024)
- [ ] [Advent of Cyber '23 Side Quest](https://tryhackme.com/room/adventofcyber23sidequest)
- [ ] [Cyber Scotland 2021](https://tryhackme.com/room/cyberweek2021)
- [ ] [Hacker of the Hill #1](https://tryhackme.com/room/hackerofthehill)
- [ ] [Learn and win prizes](https://tryhackme.com/room/tickets1)
- [ ] [Learn and win prizes #2](https://tryhackme.com/room/tickets2)

---

## Legacy Rooms (Now Subscriber-Only)

These **12 legacy rooms** appeared in earlier editions of this checklist but now require a TryHackMe Premium/Max subscription to access interactive machines or complete tasks. They are **excluded** from the **472 Free-Tier** count above.

- [ ] [Linux Fundamentals Part 2](https://tryhackme.com/room/linuxfundamentalspart2) *(Original category: Linux Fundamentals - Subscriber-Only)*
- [ ] [Linux Fundamentals Part 3](https://tryhackme.com/room/linuxfundamentalspart3) *(Original category: Linux Fundamentals - Subscriber-Only)*
- [ ] [Windows Fundamentals 3](https://tryhackme.com/room/windowsfundamentals3xzx) *(Original category: Windows Fundamentals - Subscriber-Only)*
- [ ] [Intro to LAN](https://tryhackme.com/room/introtolan) *(Original category: Networking - Subscriber-Only)*
- [ ] [Advanced SQL Injection](https://tryhackme.com/room/advancedsqlinjection) *(Original category: Web Security - Subscriber-Only)*
- [ ] [HTTP Request Smuggling](https://tryhackme.com/room/httprequestsmuggling) *(Original category: Web Security - Subscriber-Only)*
- [ ] [HTTP/2 Request Smuggling](https://tryhackme.com/room/http2requestsmuggling) *(Original category: Web Security - Subscriber-Only)*
- [ ] [SSRF](https://tryhackme.com/room/ssrfhr) *(Original category: Web Security - Subscriber-Only)*
- [ ] [Active Directory Hardening](https://tryhackme.com/room/activedirectoryhardening) *(Original category: Active Directory - Subscriber-Only)*
- [ ] [Active Directory Basics](https://tryhackme.com/room/winadbasics) *(Original category: Active Directory - Subscriber-Only)*
- [ ] [Breaching Active Directory](https://tryhackme.com/room/breachingad) *(Original category: Active Directory - Subscriber-Only)*
- [ ] [Post-Exploitation Basics](https://tryhackme.com/room/postexploit) *(Original category: Active Directory - Subscriber-Only)*

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Certifications](certifications.md) | [Tools Directory](tools-directory.md) | [Community Channels](community-channels.md)
