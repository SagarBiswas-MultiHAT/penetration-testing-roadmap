# Phase 4: Network, Cross-OS PrivEsc and 2027 Enterprise Active Directory

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous: Phase 3 - Modern Web, API and Thick-Client](phase-3-web-and-api-exploitation.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md) | [Next: Phase 5 - Cloud, K8s, CI/CD and AI](phase-5-cloud-containers-cicd-and-ai.md)

> **Phase 4 Summary:** **Gate `G4`** | **Budget:** Weeks 25-34 (`~250h` at `25h/week`; see [Study Schedule](../guides/study-schedule.md)) | **Prerequisites:** `Gate G3` | **Target Hardware:** Tier 2+ (`GOAD-Light` / `MINILAB` or Cloud AD Lab)

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. OPSEC and Blue-Team Detection Awareness](#6-opsec-and-blue-team-detection-awareness)
- [7. Gatekeeper Capstone Project (Gate G4)](#7-gatekeeper-capstone-project-gate-g4)
- [8. Common Beginner Pitfalls](#8-common-beginner-pitfalls)

---

## 1. Mental Model and Why It Matters

Legacy internal network testing assumed flat Layer-2 broadcast domains where unsigned SMB-to-SMB NTLM relaying and clear-text LSASS memory reading unlocked Domain Admin within minutes. In 2027 enterprise environments running **Windows Server 2022/2025**, **Windows 11 24H2**, segmented VLANs, and hybrid Linux/macOS engineering endpoints, those shortcuts fail on contact. SMB Signing is required inbound and outbound, Domain Controllers enforce LDAP Signing, Credential Guard (VBS) with LSA `RunAsPPL` isolates LSASS secrets, Windows LAPS rotates local administrator passwords per host, and Microsoft's 3-phase NTLM deprecation pushes networks toward Kerberos-only operation.

Successful internal assessments now depend on **identity-graph reasoning and cross-OS architectural fluency**:
1. **Cross-OS Local Trust Boundaries:** Understanding how Linux capabilities, `systemd` units, `SSSD`/Kerberos caches, Windows token privileges, DPAPI master keys, and macOS/Linux developer credential stores behave under an authorized host audit.
2. **Transparent Layer-3 Routing:** Building kernel TUN tunnels with **`Ligolo-ng`** (and fallback `Chisel` / SSH forwards) across segmented internal VLANs rather than fighting brittle `proxychains` wrappers.
3. **Kerberos, Delegation, PKI, and Infrastructure:** Auditing `AS-REQ`/`TGS-REQ` exchanges, `gMSA`/`dMSA` (`CVE-2025-53779`), DACL/Shadow Credential edges in `BloodHound CE` v8.0+, Active Directory Certificate Services (`ESC1`-`ESC17`) with `StrongCertificateBindingEnforcement`, GPO/`MSSQL`/trust boundaries, and SCCM/MECM (`SCCMHunter`).

Every technique in this handbook is framed strictly for **authorized internal security assessments, laboratory validation, and defensive hardening**. Never test against systems outside written Rules of Engagement (RoE).

### Active Directory Zero-to-Elite Architecture Baseline

If you are entering Active Directory for the first time, anchor these core directory primitives before studying delegation or PKI flaws:
- **Forests, Domains, and Organizational Units (`OU`s):** A **Forest** is the ultimate Active Directory security boundary, containing one or more **Domains** organized into hierarchical **OUs** (which scope administrative delegation and Group Policy).
- **Domain Controllers (`DC`s), `NTDS.dit`, and `SYSVOL`:** DCs authenticate users (`Kerberos` KDC / `LDAP`) and store directory accounts and password keys in `NTDS.dit`, while `SYSVOL` replicates Group Policy Objects (`GPO`s) and logon scripts across all DCs.
- **Service Principal Names (`SPN`s) and Tiered Administration:** An `SPN` (`MSSQLSvc/db01.corp.local:1433`) binds a service instance to an AD account for Kerberos tickets. Sound enterprise architecture isolates **Tier-0** (DCs, AD CS CAs, PKI, SCCM/IdP sync) strictly from **Tier-1** (member servers) and **Tier-2** (workstations).

### Prerequisites and Exit Outcomes

Entering Phase 4 requires clearing **`Gate G3`** (chained web, API, authentication, and thick-client exploitation). Before unlocking Phase 5 (`Gate G4`), you will be able to:
- Perform manual-first Linux, Windows, and enterprise endpoint privilege/configuration audits without blindly dumping noisy enumeration scripts.
- Pivot cleanly across multi-VLAN internal subnets (`10.10.20.0/24` into `10.10.30.0/24` and beyond) using `Ligolo-ng` v0.7/v0.8+ TUN interfaces and double-pivoting.
- Adapt internal assessment workflows to Server 2022/2025 hardened defaults (required SMB/LDAP signing, VBS Credential Guard, `RunAsPPL`, LAPS, and `IAKerb`/`Local KDC` Kerberos-first shifts).
- Audit and remediate `Kerberos` delegation, `dMSA` (`CVE-2025-53779`), `ACL`/`RBCD`/Shadow Credentials, `AD CS` (`ESC1`-`ESC17`), GPO/Trust/`MSSQL` links, and `SCCM`/`MECM`, then map every action to Windows Event IDs, `Sysmon`, Linux `auditd`, and `Wazuh` rules.

### 2027 Enterprise Active Directory and Pivoting Workflow

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_1_2027_Enterprise_Active_Directory_and_Pivoting_Workflow.png" alt="2027 Enterprise Active Directory and Pivoting Workflow" width="1000"/>

</td></tr></table>
</div>

---

## 2. Core Internals and Theory

### 2.1 Cross-OS Local Privilege Escalation and Enterprise Endpoint Realities

Local privilege assessment evaluates whether a low-privileged shell on a workstation, DMZ server, or build node can cross an OS trust boundary into `root`, `NT AUTHORITY\SYSTEM`, or domain-cached credentials.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_2_Cross-OS_Local_Privilege_Escalation_and_Enterprise_Endpoint_Realities.png" alt="Cross-OS Local Privilege Escalation and Enterprise Endpoint Realities" width="700"/>

</td></tr></table>
</div>

#### Linux Local Privilege Assessment

Linux privilege boundaries center on file permissions, process capability bitmasks, privileged execution wrappers, and kernel isolation controls:

| Vector Class | Underlying Kernel / OS Mechanism | Authorized Audit Target | Defensive Hardening |
|---|---|---|---|
| **SUID / SGID Binaries** | `euid`/`egid` bit overrides caller UID during `execve` | Custom admin wrappers and binaries listed in `GTFOBins` (`find / -perm -4000`) | Strip unnecessary SUID bits (`chmod u-s`), enforce `nosuid` mount option |
| **POSIX Capabilities** | Fine-grained root privileges stored in extended attributes (`security.capability`) | `cap_setuid+ep`, `cap_dac_read_search+ep`, `cap_sys_admin`, `cap_net_raw` via `getcap -r /` | Replace broad file capabilities with dedicated service accounts or `systemd` `AmbientCapabilities` |
| **`sudo` Rule Flaws** | `/etc/sudoers` and `/etc/sudoers.d/*` command/env parsing | `NOPASSWD` entries on interpreters/editors, `SETENV`/`env_keep+=LD_PRELOAD`, unquoted wildcards | Enforce `NOEXEC` where supported, explicit absolute arguments, and zero `LD_PRELOAD` retention |
| **Cron & `systemd` Timers** | Root-scheduled execution reading scripts or unit files | Writable scripts, writable `/etc/systemd/system/*.service` or `ExecStart` targets, wildcard tar traps | Restrict unit/script ownership to `root:root` (`0644`/`0755`), quote variables |
| **Writable `PATH` & Shared Libs** | Dynamic linker (`ld.so`) `RPATH`/`RUNPATH`, `/etc/ld.so.conf.d`, relative binary calls | Relative commands in root scripts, writable library drop-in directories | Use full binary paths (`/usr/bin/...`), audit `ldconfig -v` directories |
| **Groups & Container Sockets** | Secondary group access to privileged daemons or block devices | Membership in `docker`, `lxd`/`incus`, `adm`, `disk`, `shadow`, or `libvirt` | Remove non-admin users from `docker`/`lxd`; use rootless Podman/Docker |
| **NFS `no_root_squash` & `polkit`** | Exported NFS shares preserving `UID 0` SUID binaries or permissive `polkit` rules | `/etc/exports` showing `no_root_squash` or legacy D-Bus/PolicyKit actions | Enforce `root_squash` + `nosuid` on exports; lock `polkit` rules to explicit admin groups |
| **Kernel & `eBPF` Boundaries** | Syscall surface, unprivileged user namespaces, BPF verifier | Outdated kernels, `kernel.unprivileged_bpf_disabled=0`, `kernel.unprivileged_userns_clone=1` | Set `kernel.unprivileged_bpf_disabled=1`, restrict user namespaces via AppArmor, patch LTS kernels |

#### Windows Local Privilege Assessment

Windows local privilege boundaries rely on access token privileges, Service Control Manager (SCM) DACLs, Registry keys, Task Scheduler definitions, and DPAPI key hierarchy:

| Vector Class | Underlying Windows Mechanism | Authorized Audit Target | Defensive Hardening |
|---|---|---|---|
| **Token Privileges** | Token `PRIVILEGES` array inspected by `whoami /priv` | `SeImpersonatePrivilege`, `SeAssignPrimaryTokenPrivilege`, `SeBackupPrivilege`, `SeRestorePrivilege`, `SeDebugPrivilege`, `SeManageVolumePrivilege` | Apply least-privilege service identities (gMSA/Virtual Accounts); strip unnecessary privileges from web/app pools |
| **Services, ACLs & DLL Paths** | SCM resolves unquoted paths with spaces left-to-right and enforces object DACLs | Unquoted service paths (`C:\Program Files\App\svc.exe`) with writable dirs, `SERVICE_CHANGE_CONFIG`, `WRITE_DAC`, or writable DLL sideload paths | Quote all `ImagePath` strings; lock `HKLM\SYSTEM\CurrentControlSet\Services` and `Program Files` ACLs |
| **Registry AutoRuns & Tasks** | Explorer/Winlogon startup keys and Task Scheduler XML actions | Writable binaries referenced in `HKLM\...\Run` or scheduled tasks running as `SYSTEM` | Audit AutoRuns and Task Scheduler binary paths via `icacls` and AppLocker/WDAC |
| **`AlwaysInstallElevated`** | Windows Installer (`msiexec`) elevates MSI packages if both policy keys equal `1` | `HKLM` and `HKCU` `Software\Policies\Microsoft\Windows\Installer\AlwaysInstallElevated` | Disable `AlwaysInstallElevated` (`0` or absent) via GPO; enforce signed MSI deployment |
| **DPAPI Architecture** | Symmetric encryption of user/machine secrets tied to Master Keys (`%APPDATA%\Microsoft\Protect` & `C:\Windows\System32\Microsoft\Protect`) | User master keys (protected by user password hash / AD DPAPI backup key) and machine master keys (`DPAPI_SYSTEM` LSA secret) protecting Credential Manager, Wi-Fi, and browser secrets | Enforce Credential Guard, restrict local administrator rights, and audit DC DPAPI backup key (`Get-ADObject` / RPC `MS-BKRP`) access |

> **Token Impersonation Reality:** Service accounts running IIS, SQL Server, or custom services often retain `SeImpersonatePrivilege` or `SeAssignPrimaryTokenPrivilege`. Any local code execution inside that service context can coerce a privileged `SYSTEM` client token over local COM, RPC, or named pipes; mitigating this requires running workloads as Windows Virtual Accounts or least-privilege `gMSA`/`dMSA` identities without impersonation privileges.
>
> **DPAPI Reality Check:** Because Windows Credential Manager, Outlook, Chrome/Edge, and VPN clients encrypt stored secrets via DPAPI, gaining local `SYSTEM` (accessing `DPAPI_SYSTEM`) or Domain Admin (extracting the domain DPAPI backup key via `MS-BKRP` to decrypt any domain user's master key offline) often yields higher-value credentials than memory inspection alone.

#### Authorized Offline Password-Strength Auditing (`hashcat` Mode Reference)

During authorized internal engagements, always correlate extracted password-audit material to exact `hashcat` modes rather than guessing hash formats:

| Artifact Type | `hashcat` Mode (`-m`) | Source / Protocol Context |
|---|---|---|
| **NT / NTLM Hash** | `1000` | Local SAM, `NTDS.dit`, or Pass-the-Hash verification |
| **NetNTLMv2** | `5600` | Legacy SMB/HTTP/MSSQL NTLM challenge-response captures |
| **Kerberoast (`RC4` `etype 23`)** | `13100` | `$krb5tgs$23$*` TGS service ticket replies |
| **Kerberoast (`AES256` `etype 18`)** | `19700` | `$krb5tgs$18$*` hardened AES-256 TGS replies |
| **AS-REP Roast (`RC4` `etype 23`)** | `18200` | `$krb5asrep$23$*` `DONT_REQ_PREAUTH` TGT replies |
| **AS-REP Roast (`AES256` `etype 18`)** | `19800` | `$krb5asrep$18$*` AES-256 AS-REP replies |

#### Enterprise Linux and macOS Endpoints

Modern corporate assessments frequently evaluate developer laptops, CI runners, or Linux application servers alongside Windows workstations:

1. **Domain-Joined Linux Hosts (`SSSD` and Kerberos Caches):**
   - Enterprise Linux servers join Active Directory using `realmd` + **`SSSD`** (`/etc/sssd/sssd.conf`).
   - Host identity relies on `/etc/krb5.keytab` (`root:root 0600`), while user Kerberos Ticket Granting Tickets (TGTs) live in `/tmp/krb5cc_<uid>_*` (`FILE:`), kernel keyrings (`KEYRING:`), or the `SSSD` Kerberos Cache Manager (`KCM:` socket). Cached offline verifier hashes sit inside `/var/lib/sss/db/` (`root`-only).
   - **Why `keytab` and `ccache` Audits Matter:** A readable host `/etc/krb5.keytab` lets an authorized auditor derive the Linux machine account's AES/RC4 keys and authenticate to Active Directory as `HOST$`, while an exposed `FILE:` credential cache inside `/tmp` allows user-context Kerberos impersonation until the TGT expires.
   - **Audit & Hardening Focus:** Verify strict `0600` permissions on `/etc/krb5.keytab`, `/var/lib/sss/db/`, and `/etc/sssd/sssd.conf`, enforce `KCM:` or `KEYRING:` over world-readable `/tmp` ccache directories, restrict AD login groups via `ad_access_filter` or `realm permit`, and disable legacy `use_fully_qualified_names` ambiguities that bypass `sudo` rules.
2. **Developer Workstation Credential Stores (Linux & macOS):**
   - **Cloud & Orchestration Configs:** `~/.aws/credentials`, `~/.aws/sso/cache`, `~/.kube/config` (static client certificates or bearer tokens), `~/.docker/config.json`, `~/.npmrc`, and `~/.git-credentials`.
   - **SSH Keys & Agent Forwarding:** Unencrypted private keys in `~/.ssh/` and forwarded **`SSH_AUTH_SOCK`** UNIX sockets inside `/tmp/ssh-*/agent.*` on shared jump hosts (any `root` or matching-UID process on that jump host can sign SSH challenges through the forwarded socket while connected).
   - **macOS Keychain & Browser Profiles:** macOS stores secrets in `~/Library/Keychains/login.keychain-db` and the System Keychain, protected by user login passwords and per-application Access Control Lists (ACLs), alongside Chrome/Chromium/Firefox SQLite profile databases encrypted via Keychain/DPAPI master keys.
   - **Defensive Hardening Standard:** Replace long-lived static `.aws`/`.kube` keys with short-lived OIDC/SSO sessions (`aws sso login`, `kubelogin`), use hardware-backed `FIDO2` SSH keys (`ed25519-sk`) or `ProxyJump` (`-J`) instead of `ForwardAgent yes`, enforce FileVault + MDM password/Keychain lock policies, configure Keychain auto-lock timeouts, and monitor unexpected reads of `~/.aws`, `~/.ssh`, and Keychain databases.

---

### 2.2 Modern Network Pivoting and Tunneling

Once an authorized test establishes a foothold on a dual-homed DMZ server (e.g., `10.10.20.10` reachable from `10.10.10.50` and attached to internal AD subnet `10.10.30.0/24`), you must route assessment tooling into the isolated subnet without deploying noisy toolkits onto target disks.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_3_Modern_Network_Pivoting_and_Tunneling.png" alt="Modern Network Pivoting and Tunneling" width="1300"/>

</td></tr></table>
</div>

#### Why `Ligolo-ng` Replaces Legacy `proxychains`-Only Workflows

Legacy `proxychains` wraps user-space `connect()` syscalls via `LD_PRELOAD` and routes TCP streams sequentially over SOCKS4/5. It fails on ICMP, raw SYN scans, UDP DNS/Kerberos, and multithreaded tools (`NetExec`, `BloodHound` collectors, `nmap -sS`), and breaks easily on GSSAPI/Kerberos hostname resolution.

**`Ligolo-ng`** solves this at the network layer:
1. On your attacker host (`10.10.10.50`), you launch `ligolo-ng` `proxy` (TLS listener on `:11601` or `:443`). Modern `Ligolo-ng v0.7/v0.8+` creates and starts TUN interfaces directly inside the proxy console (`interface_create --name ligolo` and `tunnel_start --tun ligolo`), or you can pre-create the TUN interface with `ip tuntap`.
2. On the authorized pivot host (`10.10.20.10`), you run the lightweight user-mode `ligolo-ng` `agent` (requires **zero administrative privileges** on the target pivot) connecting outbound to your proxy.
3. On your attacker host, assign the OS route (`ip route add 10.10.30.0/24 dev ligolo` or `interface_add_route`). The kernel forwards packets seamlessly into the `ligolo` TUN interface, over the TLS tunnel, and out the agent's network stack so `nmap`, `nxc`, `impacket`, and `certipy` execute natively.
4. **Loopback & Local-Only Service Access:** `Ligolo-ng` maps the special CIDR `240.0.0.1/32` to the pivot host's own loopback (`127.0.0.1`), letting you inspect internal-only admin consoles or database listeners safely over the tunnel.
5. **Double-Pivoting Across Segmented VLANs:** When a second pivot inside `10.10.30.0/24` reaches a deeper management subnet (`10.10.35.0/24`), add a **`listener_add`** rule on the first agent (listening on `0.0.0.0:11601` and forwarding to `127.0.0.1:11601` on your proxy), create a second TUN interface (`ligolo2`), route `10.10.35.0/24` through `ligolo2`, and point the second agent at the first pivot's internal IP.

Reference operator command flow (`Ligolo-ng v0.7/v0.8+`) inside your isolated lab (`VLAN 10` -> `VLAN 20` -> `VLAN 30`):

```text
# On Attacker (10.10.10.50): start TLS proxy
sudo ./proxy -selfcert -laddr 0.0.0.0:11601

# On Pivot Host (10.10.20.10): connect user-mode agent back to attacker
./agent -connect 10.10.10.50:11601 -ignore-cert

# Inside Ligolo-ng v0.7/v0.8+ proxy console:
ligolo-ng » session
[Agent: pivot@dmz] » interface_create --name ligolo
[Agent: pivot@dmz] » tunnel_start --tun ligolo
# Optional double-pivot listener:
[Agent: pivot@dmz] » listener_add --addr 0.0.0.0:11601 --to 127.0.0.1:11601 --tcp
```

#### `Chisel` and Native OpenSSH (Fallback & Port-Forwarding)

| Pivoting Tool | Transport / Layer | Pivot Host Privs Required | Best Use Case | Primary Trade-off |
|---|---|---|---|---|
| **`Ligolo-ng`** | Layer-3 TUN + TLS | **User-mode** on target (`root` only on attacker for TUN) | Primary 2027 AD/internal assessment tunnel; native `nmap`, `NetExec`, `Certipy`, double-pivots | Does not transport raw Layer-2 broadcast protocols (`mDNS`/`LLMNR`) |
| **`Chisel`** | HTTP/WebSocket SOCKS5 & TCP forward | User-mode | Egress strictly restricted through HTTP proxies or environments where TUN creation is blocked | Requires `proxychains` or SOCKS-aware clients |
| **OpenSSH (`-D`/`-L`/`-R`/`-J`)** | SSH dynamic SOCKS5 & TCP forward | Existing SSH client/daemon | Built-in Linux/macOS jump hosts (`ssh -J`), quick single-port local/remote forwards (`-L`/`-R`) | No native UDP/ICMP tunneling without `-w` root TUN flags |

#### Internal Discovery Beyond Broadcast Poisoning

On segmented enterprise VLANs where legacy `LLMNR`/`NBT-NS` poisoning is disabled via GPO, pivot directly into structured internal service and protocol audits:

- **`ADIDNS` Enumeration & Record Hygiene:** Active Directory-integrated DNS allows `Authenticated Users` to create new dynamic DNS records by default (`CreateChild` on `MicrosoftDNS` zones), creating wildcard or service-name takeover risks (`*` or missing static records like `WPAD`).
- **`SMB`, `WinRM` & `RDP` Posture:** Audit SMB share ACLs and signing across member servers, check **`WinRM` (`:5985`/`:5986`)** remote management group memberships, and verify **`RDP` (`:3389`)** uses Network Level Authentication (`NLA`) and **Restricted Admin** or **Remote Credential Guard** rather than caching plaintext/delegated credentials on untrusted jump hosts.
- **Unmanaged `IPv6` (`SLAAC` / `DHCPv6`) on `IPv4`-Only LANs:** Windows clients enable IPv6 by default and prioritize IPv6 DNS servers over IPv4. When an enterprise leaves IPv6 unmanaged on internal VLANs, rogue DHCPv6 (`mitm6`) replies can assign attacker DNS resolvers inside isolated segments unless IPv6 RA Guard / DHCPv6 snooping is enforced or unused IPv6 interfaces are properly governed.

---

### 2.3 Windows Server 2022/2025 Hardened Defaults and 3-Phase NTLM Deprecation

Modern Windows Server 2022/2025 and Windows 11 24H2 baselines close the classical AD relay and LSASS credential-dumping playbook by default:

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_4_Windows_Server_2022-2025_Hardened_Defaults_and_3-Phase_NTLM_Deprecation.png" alt="Windows Server 2022/2025 Hardened Defaults and 3-Phase NTLM Deprecation" width="1000"/>

</td></tr></table>
</div>

| Hardened Default (2022/2025 & Win11 24H2) | Technical Enforcement Mechanism | Legacy Attack Vector Neutralized | Authorized 2027 Assessment Pivot |
|---|---|---|---|
| **Inbound & Outbound SMB Signing Required** | `RequireSecuritySignature=1` enforced on SMB client and server by default | Classic SMB-to-SMB NTLM relay (`ntlmrelayx` to SMB shares/SCM) | Assess **Kerberos relay** (`krbrelayx`), HTTP/AD CS enrollment (`ESC8`/`ESC11`), or host/identity misconfigurations |
| **DC LDAP Signing Enforced by Default** | New Server 2025 DCs enforce `LDAPServerIntegrity=2` by default (alongside LDAPS Channel Binding auditing/enforcement) | Unsigned SMB/HTTP-to-LDAP NTLM relay for RBCD or Shadow Credentials | Audit LDAPS `LdapEnforceChannelBinding` (`0` vs `2`), Kerberos delegation, and explicit DACL permissions |
| **Credential Guard (VBS) + LSA `RunAsPPL`** | Virtualization-Based Security isolates NTLM hashes/Kerberos keys in `LsaIso.exe`; `RunAsPPL` blocks unsigned user-mode LSASS handles | Naive `mimikatz` / `lsassy` / `pypykatz` LSASS memory extraction | Audit DPAPI user/machine secrets, cached PRT/browser tokens, token privileges, and AD/PKI paths |
| **Windows LAPS (Native AD-Integrated)** | Rotates local Administrator password per machine into encrypted `msLAPS-EncryptedPassword` in AD | Fleet-wide Pass-the-Hash (`RID 500` local admin hash reuse across workstations) | Audit `msLAPS-EncryptedPassword` read ACLs and `LAPS` decryption group delegation |

#### HTTP/WebDAV Coercion and Modern Relay Realities

Even when SMB signing blocks SMB-to-SMB relays, internal networks still exhibit subtle coercion surfaces if hardened unevenly:
- **WebDAV (`WebClient`) Coercion:** Coercing a machine account over HTTP rather than SMB requires the `WebClient` service to be running (disabled by default on Windows Servers, often triggered or pre-started on workstations via `DAV RPC` or WebDAV shares).
- **Extended Protection for Authentication (`EPA`) & Channel Binding (`CBT`):** TLS encryption alone does *not* prevent NTLM or Kerberos relaying. Without **`LdapEnforceChannelBinding=2`** on `LDAPS (:636)` and IIS **`EPA`** on AD CS HTTP/HTTPS Web Enrollment (`/certsrv/`), relayed authentication still succeeds inside TLS connections.
- **Kerberos Relay vs NTLM Relay:** Because Kerberos service tickets bind to a target **SPN**, relaying Kerberos over HTTP/SMB succeeds only when DNS/SPN routing or CNAME/marshaled target tricks (`krbrelayx` / DNS manipulation) align with a service lacking `EPA` or Channel Binding.

#### Microsoft's 3-Phase NTLM Deprecation Roadmap

Microsoft's June 2024 formal deprecation of NTLM and transition toward **"NTLMless"** Kerberos-only enterprise networks follows three structured phases and key 2026-2027 milestones:

1. **Phase 1 - Enhanced Auditing & `NTLMv1` Removal (Active Baseline):**
   - Legacy `NTLMv1` and `NTLMv1`-derived SSO (`MS-CHAPv2` scenarios) are removed in Windows 11 24H2 and Windows Server 2025.
   - Organizations audit residual NTLM dependencies using `Microsoft-Windows-NTLM/Operational` logs (Event IDs **`8001`-`8004`**) to locate hardcoded IP connections, missing SPNs, and legacy apps before enforcement.
2. **Phase 2 - `IAKerb` and `Local KDC` Rollout (Late 2026 - May 2027 Milestones):**
   - **`IAKerb` (Initial Authentication Protocol for Kerberos):** Solves the historic blocker where remote/DMZ clients lacked direct line-of-sight (TCP/UDP `88`) to a Domain Controller and silently fell back to NTLM. With `IAKerb`, the target server safely proxies Kerberos messages between the client and DC inside `SPNEGO` negotiation.
   - **`Local KDC`:** Solves standalone/workgroup and local SAM account logins, which historically forced NTLM because no AD DC existed. Modern Windows Server 2025 and Windows 11 24H2 updates embed a local KDC so local accounts authenticate with Kerberos tickets.
   - **May 2027 NTLM Signing Milestone:** Scheduled enforcement requiring NTLM message signing by default on Windows servers, rejecting unsigned legacy NTLM clients.
3. **Phase 3 - Network NTLM Disabled by Default (Next Major Windows Server Release):**
   - Upcoming major Windows Server releases disable network NTLM out-of-the-box, permitting temporary Group Policy opt-ins only for verified legacy exceptions. Operators must treat **Kerberos-first (`-k`)** authentication, ccache ticket management (`KRB5CCNAME`), and DNS-accurate SPN targeting as baseline skills.

---

### 2.4 2027 Enterprise Active Directory Assessment Pillars

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_5_2027_Enterprise_Active_Directory_Assessment_Pillars.png" alt="2027 Enterprise Active Directory Assessment Pillars" width="650"/>

</td></tr></table>
</div>

#### Kerberos Protocol Internals and Delegation

Active Directory Kerberos operates through two cryptographically bound exchanges:
1. **`AS-REQ` / `AS-REP`:** Client proves identity to the KDC (using password-derived AES-256/RC4 key or PKINIT X.509 certificate) and receives a **Ticket Granting Ticket (TGT)** encrypted by `KRBTGT`, containing the **`PAC` (Privilege Attribute Certificate)** listing user SIDs and group memberships.
2. **`TGS-REQ` / `TGS-REP`:** Client presents the TGT plus a target Service Principal Name (`SPN`) to receive a Service Ticket (`TGS`) encrypted with the target service account's key.

Key Kerberos assessment vectors include:
- **Kerberoasting:** Any domain user can request a `TGS` for any account with a populated `servicePrincipalName` (`TGS-REQ`). Auditing identifies privileged SPN accounts using weak passwords or permitting legacy `RC4_HMAC` (`0x17`) instead of `AES256-CTS-HMAC-SHA1-96` + `gMSA`/`dMSA`.
- **AS-REP Roasting:** Accounts configured with `DONT_REQ_PREAUTH` (`0x400000`) return an `AS-REP` containing material encrypted with the user's key without pre-authentication.
- **Unconstrained Delegation (`TRUSTED_FOR_DELEGATION`):** A host caches incoming user TGTs in memory (`LSASS`) for reuse anywhere in the domain. Combining Unconstrained Delegation on a non-DC host with printer/DFS coercion forces a DC machine TGT to land in memory (mitigated by `Protected Users` group and disabling unconstrained delegation outside DCs).
- **Constrained Delegation (`S4U2Self` / `S4U2Proxy`):** Restricts delegation to explicit SPNs listed in `msDS-AllowedToDelegateTo`; if `TRUSTED_TO_AUTH_FOR_DELEGATION` (Protocol Transition) is also set, the service can obtain a `TGS` for any non-protected user without that user first authenticating via Kerberos.
- **Resource-Based Constrained Delegation (`RBCD`):** Configured on the *target* object via `msDS-AllowedToActOnBehalfOfOtherIdentity`. Any principal with `GenericWrite` / `WriteProperty` on a computer object (and control of another SPN-bearing computer account or `dMSA`/`ms-DS-MachineAccountQuota`) can authorize impersonation to that target host. Always audit **`ms-DS-MachineAccountQuota`** (defaults to `10` domain-wide; harden to `0` so standard users cannot create arbitrary computer accounts for `RBCD`).
- **Ticket Tradecraft, `Protected Users` & Double `KRBTGT` Rotation:** Operators audit **Pass-the-Ticket (`PtT`)**, **Overpass-the-Hash / Pass-the-Key** (preferring `AES-256` keys over noisy `RC4` `0x17`), and **Golden/Silver/Diamond Ticket** blast radius. Enforcing the **`Protected Users`** security group blocks NTLM auth, blocks RC4/DES Kerberos keys, disables delegation, and caps TGT lifetime at 4 hours (non-renewable). After any Tier-0 / Domain Controller compromise, defenders must execute a **double `KRBTGT` password reset spaced at least 10 hours apart** (clearing both current and previous key history).

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_6_Kerberos_Protocol_Internals_and_Delegation.png" alt="Kerberos Protocol Internals and Delegation" width="1200"/>

</td></tr></table>
</div>

#### `gMSA`, `dMSA` (Delegated Managed Service Accounts) and `BadSuccessor` (`CVE-2025-53779`)

- **`gMSA` (Group Managed Service Accounts):** Automatically rotate 120-character random passwords managed by the KDC and readable only by principals listed in `msDS-GroupMSAMembership` (`PrincipalsAllowedToRetrieveManagedPassword`). Always audit which hosts or groups can read a privileged `gMSA` password.
- **`dMSA` (Delegated Managed Service Accounts - Windows Server 2025):** Replaces legacy service accounts with machine-bound identities where authentication is strictly tied to authorized computer objects and legacy account migrations use directional link attributes: **`msDS-ManagedAccountPrecededByLink`** (on the `dMSA`) and **`msDS-ManagedAccountSucceededByLink`** (on the superseded target account).
- **`BadSuccessor` (`CVE-2025-53779`):** Disclosed in 2025 and patched in **August 2025** (Windows Server 2025 builds `10.0.26100.4851+`), `BadSuccessor` exposed a critical KDC path-validation flaw (`kdcsvc.dll`) on unpatched Server 2025 Domain Controllers. Prior to the patch, any principal holding **`CreateChild`** (or write permissions) for `msDS-DelegatedManagedServiceAccount` objects within *any* Organizational Unit could create a `dMSA` and populate only the one-sided **`msDS-ManagedAccountPrecededByLink`** attribute pointing to a Domain Admin. Because the pre-patch KDC never checked for a matching **`msDS-ManagedAccountSucceededByLink`** back-pointer on the target account, the KDC issued a `KERB-DMSA-KEY-PACKAGE` ticket inheriting the target's PAC and privileges.
- **Patch & Hardening Verification:** Microsoft's **August 2025** security update enforces strict bidirectional verification between `PrecededByLink` and `SucceededByLink` in `kdcsvc.dll`. Even on patched forests, authorized assessors must audit OU `CreateChild`, `GenericAll`, and `WriteProperty` ACLs across every OU because broad OU delegation remains a persistent risk surface.

#### ACL and Object Abuse, Shadow Credentials, and `BloodHound CE` v8.0+ (OpenGraph)

Active Directory security is ultimately an **access-control graph**:
- **High-Impact DACL Edges:** `GenericAll` (full control), `GenericWrite` / `WriteProperty` (modify SPNs, script paths, `RBCD`, or `msDS-KeyCredentialLink`), `WriteDacl` (grant `GenericAll` or `DCSync`), `WriteOwner` (take ownership then edit DACL), `ForceChangePassword` (`User-Force-Change-Password`), and `AddMember` (`WriteMembers` on privileged groups).
- **Shadow Credentials (`msDS-KeyCredentialLink`):** A principal with write permission over `msDS-KeyCredentialLink` on a user or computer object can append a self-generated public key (`KeyCredential`) and authenticate via **Kerberos PKINIT** (requires at least one DC with a domain-trusted certificate supporting PKINIT) to obtain that target's TGT and NT hash via `U2U` (`UnPAC-the-hash`) without altering its password.
- **`BloodHound CE` v8.0+ (OpenGraph):** Modern `BloodHound CE` (`v8.0+`) extends graph ingestion beyond classic AD/Entra ID using **OpenGraph**, enabling custom nodes and attack edges (such as SCCM hierarchies, CI/CD identities, and hybrid cloud assets) inside unified shortest-path queries.

#### Active Directory Certificate Services (`ESC1`-`ESC17`) and Strong Mapping

Because domain certificates authenticate directly via Kerberos PKINIT (and SChannel), a single misconfigured template or CA registry setting bypasses password rotation, LAPS, and MFA.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_7_Active_Directory_Certificate_Services_ESC1-ESC17_and_Strong_Mapping.png" alt="Active Directory Certificate Services (ESC1-ESC17) and Strong Mapping" width="1400"/>

</td></tr></table>
</div>

| Vector ID | Vulnerability Condition / Root Cause | Impact & Assessment Check (`Certipy`) | Defensive Hardening |
|---|---|---|---|
| **`ESC1`** | `EnrolleeSuppliesSubject` (`CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT`) + Client Auth EKU + low-priv enroll + no manager approval | Requester supplies arbitrary SAN (`UPN`/DNS) to impersonate any user (`certipy find`) | Disable `EnrolleeSuppliesSubject` or enforce Manager Approval + strict enrollment ACLs |
| **`ESC2`** | Template has `Any Purpose` EKU (`2.5.29.37.0`) or no EKU (`SubCA`) with low-priv enrollment | Certificate usable for Client Auth, code signing, or subordinate signing depending on flags | Restrict EKUs strictly to required purpose; disable low-priv enrollment |
| **`ESC3`** | Template grants `Certificate Request Agent` EKU (`1.3.6.1.4.1.311.20.2.1`) without strict Application Policy constraints | Two-stage Enrollment Agent chaining (`enroll-on-behalf-of`) for arbitrary users | Require manager approval and restrict Enrollment Agent scopes on the CA |
| **`ESC4`** | Low-priv principal holds `WriteOwner`, `WriteDacl`, `GenericAll`, or `WriteProperty` on a certificate template | Authorized check shows low-priv principal can alter template flags into `ESC1` | Remove non-Tier-0 write ACLs on `CN=Certificate Templates` in Configuration partition |
| **`ESC5`** | Low-priv principal holds write ACLs on PKI AD objects/servers (CA computer, `NTAuthCertificates`, `pKIEnrollmentService`, `OID`) | Direct takeover of CA host, trusted root/NTAuth stores, or issuance policies | Isolate PKI hosts as **Tier-0** assets; audit all Configuration/PKI container DACLs |
| **`ESC6`** | CA config flag `EDITF_ATTRIBUTESUBJECTALTNAME2` enabled | Allows specifying SAN attributes on *any* template (gated on weak mapping or `ESC16`/unpatched DC) | Disable `EDITF_ATTRIBUTESUBJECTALTNAME2` (`certutil -setreg policy\EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2`) |
| **`ESC7`** | Low-priv principal holds `ManageCA` or `ManageCertificates` on the CA | Can toggle `ESC6` flags, approve pending requests, or issue denied requests | Restrict `ManageCA` and `ManageCertificates` strictly to Tier-0 PKI Admins |
| **`ESC8`** | HTTP/Web Enrollment (`/certsrv/`) or CES/CEP endpoints without HTTPS + Extended Protection for Authentication (`EPA`) | NTLM/Kerberos relay to HTTP enrollment to mint machine/user certificates | Disable HTTP Web Enrollment or require HTTPS + `EPA` + disable NTLM on IIS |
| **`ESC9`** | Template sets `CT_FLAG_NO_SECURITY_EXTENSION` (`0x00080000`), omitting `szOID_NTDS_CA_SECURITY_EXT` (`1.3.6.1.4.1.311.25.2`) | Allows UPN-swap impersonation via `GenericWrite` on an account when DC strong mapping is not `2` | Remove `CT_FLAG_NO_SECURITY_EXTENSION`; enforce `StrongCertificateBindingEnforcement=2` |
| **`ESC10`** | Weak DC certificate mapping (`StrongCertificateBindingEnforcement=0` or weak `CertificateMappingMethods` UPN/Subject matching) | Allows UPN/DNS attribute manipulation to authenticate as another account without SID binding | Set `StrongCertificateBindingEnforcement=2` across all DCs; avoid weak `CertificateMappingMethods` |
| **`ESC11`** | AD CS RPC interface (`ICPR`) permits unencrypted RPC (`IF_ENFORCEENCRYPTICERTREQUEST` disabled) | Enables authentication relay over RPC (`ICertPassage`) to request certificates | Enable `IF_ENFORCEENCRYPTICERTREQUEST` (`certutil -setreg CA\InterfaceFlags +IF_ENFORCEENCRYPTICERTREQUEST`) |
| **`ESC12`** | Local/shell access on a CA host paired with misconfigured HSM access (e.g., exposed `YubiHSM 2` auth/config) | Extraction or unauthorized signing using the CA private key (`Golden Certificate`) | Treat CA servers as Tier-0, isolate HSM management credentials, enforce hardware pin/ACL separation |
| **`ESC13`** | Template Issuance Policy OID linked to a privileged AD group via `msDS-OIDToGroupLink` (Authentication Mechanism Assurance) | Enrolling user receives a certificate whose OID grants privileged group SIDs in the Kerberos PAC | Audit `msDS-OIDToGroupLink` in Configuration NC and restrict template enrollment |
| **`ESC14`** | Weak explicit certificate mapping via `altSecurityIdentities` (Subject-only or Issuer-Subject without strong SHA1/SID binding) | Account with write access or matching subject/issuer fields authenticates as target account | Replace weak `altSecurityIdentities` patterns with `X509:<SKI>`/`X509:<SHA1-PUKEY>` or `X509:<S>`+strong binding |
| **`ESC15`** | ("EKUwu", `CVE-2024-49019`) Legacy Schema Version 1 template (e.g., `WebServer`) allowing arbitrary `Application Policies` (`1.3.6.1.4.1.311`) injection | Requester injects Client Authentication policy OID into a Schema v1 template alongside SAN, overriding standard EKU checks | Patch AD CS, supersede Schema v1 templates with Schema v2+, and disable `EnrolleeSuppliesSubject` |
| **`ESC16`** | Global CA registry **`DisableExtensionList`** includes **`1.3.6.1.4.1.311.25.2`** (`szOID_NTDS_CA_SECURITY_EXT`) | Strips the SID security extension from *every* certificate issued by the CA; bypasses template protections if DCs are not at `StrongCertificateBindingEnforcement=2` | Remove `1.3.6.1.4.1.311.25.2` from `DisableExtensionList` on all CAs and enforce `2` on all DCs |
| **`ESC17`** | **`EnrolleeSuppliesSubject`** + **`Server Authentication` EKU** (`1.3.6.1.5.5.7.3.1`) + low-priv enroll + no manager approval | Low-privileged user can mint domain-trusted TLS server certificates for arbitrary internal FQDNs (e.g., `WSUS`, internal portals) enabling MitM/spoofing | Disable `EnrolleeSuppliesSubject` on Server Auth templates or enforce Manager Approval and Tier-0/server-only ACLs |

**Strong Certificate Mapping (`StrongCertificateBindingEnforcement`):**
Stored under `HKLM\SYSTEM\CurrentControlSet\Services\Kdc\StrongCertificateBindingEnforcement` on Domain Controllers:
- `0`: Disabled (legacy weak mapping; `ESC9`/`ESC10`/`ESC16` trivial).
- `1`: Compatibility mode (default during transitional periods; warns on weak certs issued before enforcement).
- **`2`: Full Enforcement (2027 Hardening Standard):** Rejects certificates lacking valid SID binding (`1.3.6.1.4.1.311.25.2`) or strong explicit `altSecurityIdentities` mapping, closing `ESC6`, `ESC9`, `ESC10`, and `ESC16` impersonation paths.

#### SCCM / MECM Auditing (`SCCMHunter`)

Microsoft Configuration Manager (`SCCM`/`MECM`) routinely controls every workstation and server in an enterprise:
- **Management Points (MP) & Distribution Points (DP):** Anonymous or low-privileged access to DP content libraries or PXE boot media (`SMB` / `HTTP`) can expose deployment scripts or encrypted Task Sequence variables.
- **Network Access Account (`NAA`):** Legacy NAA credentials stored in WMI/DPAPI on managed clients allow local administrators to extract domain service credentials if the enterprise has not migrated to **Enhanced HTTP** or PKI client certificates.
- **Client Push & Site Server Takeover:** Automatic client push authentication coercion (sending site server machine credentials to newly discovered or controlled hosts) and site database (`SQL Server`) misconfigurations enable lateral movement straight to Full Administrator inside SCCM.
- **Authorized Discovery & Hardening:** Use **`SCCMHunter`** (`sccmhunter.py find` / `smb` / `http`) to inventory site servers, MPs, DPs, and HTTP/signing status, then recommend deprecating `NAA`, enforcing HTTPS/PKI or Enhanced HTTP, disabling automatic client push, and securing site server SMB signing.

#### Group Policy (`GPO`), Multi-Domain Trusts, and `MSSQL` Infrastructure Auditing

1. **GPO and `SYSVOL` Permissions:** Non-Tier-0 principals holding `WriteProperty` or `WriteDacl` on a linked GPO (or write permissions on scripts/MSI packages inside `SYSVOL`) can push scheduled tasks or startup scripts to every computer in the linked OU. Also audit legacy Group Policy Preferences XML files in `SYSVOL` for residual `cpassword` entries.
2. **Domain and Forest Trust Boundaries:** Intra-forest `Parent-Child` transitive trusts allow `SIDHistory` / `ExtraSids` traversal up to Enterprise Admin, making all domains within one AD forest a single security boundary. Cross-forest and `External` trusts enforce **SID Filtering (`Quarantine`)** and optional **Selective Authentication** by default; audit with `nltest /domain_trusts` and `BloodHound` trust edges to verify SID filtering has not been disabled (`TREAT_AS_EXTERNAL` / `CROSS_ORGANIZATION_ENABLE_TGT_DELEGATION`).
3. **Enterprise `MSSQL` Trust Links:** Domain-joined SQL Servers frequently bridge network tiers. Audit `MSSQLSvc` SPNs for excessive `IMPERSONATE` (`EXECUTE AS LOGIN`) grants, bidirectional **Linked Servers** allowing cross-subnet query execution, and enabled `xp_cmdshell` or missing Extended Protection (`EPA`).

---

### 2.5 Defensive Architecture Checklist (Summary of 2027 Tier-0 Controls)

Before moving to hands-on workflows, review how the controls in Sections 2.1-2.4 fit together as a cohesive enterprise defense baseline:

| Control Domain | 2027 Recommended Standard | Primary Threat Neutralized |
|---|---|---|
| **Endpoint & Developer Hygiene** | `0600` keytabs, `SSSD` `KCM:`, `FIDO2` SSH (`-J` over `ForwardAgent`), short-lived cloud SSO, FileVault + MDM Keychain locks | Local credential harvesting, lateral SSH hijacking, static `.aws`/`.kube` key leakage |
| **Protocol & Credential Isolation** | Inbound/outbound SMB Signing, DC LDAP Signing + LDAPS `EPA`/Channel Binding, Credential Guard (VBS), `RunAsPPL`, Windows LAPS | SMB/LDAP NTLM relay, LSASS memory dumping, fleet-wide local admin hash reuse |
| **NTLM Deprecation & Kerberos** | Audit `8001`-`8004`, enable `IAKerb` & `Local KDC`, migrate SPN services to `gMSA`/`dMSA` (August 2025+ patch), enforce `Protected Users` | NTLMv1/v2 relay, Kerberoasting weak SPNs, `BadSuccessor` (`CVE-2025-53779`) |
| **AD CS & SCCM Tier-0 Separation** | `StrongCertificateBindingEnforcement=2`, clean `DisableExtensionList`, fix `ESC1`-`ESC17`, disable `NAA` & automatic SCCM client push | PKINIT certificate impersonation, Golden Certificates, fleet-wide MECM takeover |
| **GPO, Trust & `MSSQL` Governance** | Tier-0 GPO/`SYSVOL` ACL lock, strict SID Filtering on cross-forest trusts, `MSSQL` `EPA` + disabled `xp_cmdshell` / restricted Linked Servers | OU-wide GPO persistence, cross-forest `SIDHistory` escalation, SQL-linked lateral movement |

---

## 3. Repeatable Methodology

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_8_Repeatable_Methodology.png" alt="Repeatable Methodology" width="1300"/>

</td></tr></table>
</div>

Follow this four-stage manual-first workflow on every authorized internal network or `GOAD` assessment:

1. **Stage 1: Manual Local Host Triage (Before Automated Scripts):** Run targeted read-only OS checks (`id`, `sudo -l`, `getcap`, `ss -tulpn`, `/etc/krb5.keytab` on Linux; `whoami /all`, `sc qc`, `Get-CimInstance` services, scheduled tasks on Windows) before deciding whether `LinPEAS` or `WinPEAS` is even necessary.
2. **Stage 2: Layer-3 Pivot Establishment (`Ligolo-ng`):** Establish a TLS `ligolo-ng` TUN interface for internal subnets (`10.10.30.0/24`) and verify reachability (`nxc smb <DC-IP>`) before running multi-tool AD enumeration.
3. **Stage 3: Kerberos-First & Posture-Aware AD Enumeration:**
   - First check Server 2022/2025 hardened controls (SMB Signing, LDAP Signing, Channel Binding, LAPS, NTLM status).
   - Acquire a Kerberos TGT (`nxc` / `impacket-getTGT` -> `export KRB5CCNAME=...`) and run subsequent tools with `-k` (`--use-kcache`) rather than noisy NTLM retries.
   - Collect graph data with `BloodHound CE` collectors (`bloodhound-ce-python` / `SharpHound`), audit AD CS via `certipy find -k -no-pass`, and inventory SCCM via `sccmhunter`.

Reference Kerberos-first command sequence (inside your isolated `VLAN 10` -> `VLAN 30` lab over `Ligolo-ng`):

```text
# 1. Verify SMB signing posture and domain info without spraying
nxc smb dc01.corp.local

# 2. Acquire TGT and store in KRB5CCNAME (always use FQDN, never raw IP, for Kerberos)
impacket-getTGT corp.local/lowpriv:'LabPassword123!' -dc-ip 10.10.30.10
export KRB5CCNAME=lowpriv.ccache

# 3. Enumerate shares, BloodHound CE OpenGraph data, AD CS (ESC1-ESC17), and SCCM over Kerberos
nxc smb dc01.corp.local -k --use-kcache --shares
certipy find -k -no-pass -dc-ip 10.10.30.10 -target dc01.corp.local -vulnerable
sccmhunter.py find -u lowpriv -p 'LabPassword123!' -d corp.local -dc-ip 10.10.30.10 -k
```

4. **Stage 4: Minimal-Impact Validation & Remediation:** Validate the exact escalation chain cleanly without modifying production passwords or breaking templates (`ESC4` ACL edits should only be simulated/documented in production unless RoE explicitly authorizes controlled validation), then capture defensive logs and engineering fixes.

### 3.1 Windows Server 2022/2025 Hardened Defaults Baseline Audit (PowerShell)

Run this read-only PowerShell audit snippet on a Domain Controller or member server inside your isolated lab (`VLAN 30`) to verify SMB Signing, LDAP Signing, Credential Guard, `RunAsPPL`, LAPS, NTLM auditing, and Strong Certificate Mapping:

```powershell
# Read-only baseline posture audit for Windows Server 2022/2025 & Win11 24H2
$ErrorActionPreference = 'SilentlyContinue'

function Get-RegVal {
    param([string]$Path, [string]$Name)
    if (Test-Path $Path) {
        $props = Get-ItemProperty -Path $Path -Name $Name
        return $props.$Name
    }
    return $null
}

$lapsNative = Get-RegVal 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' 'BackupDirectory'
$lapsLegacy = Get-RegVal 'HKLM:\SOFTWARE\Policies\Microsoft Services\AdmPwd' 'AdmPwdEnabled'

$results = [ordered]@{
    Hostname                     = $env:COMPUTERNAME
    SmbServerRequireSigning      = (Get-SmbServerConfiguration).RequireSecuritySignature
    SmbClientRequireSigning      = (Get-SmbClientConfiguration).RequireSecuritySignature
    LdapServerIntegrity          = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' 'LDAPServerIntegrity'
    LdapEnforceChannelBinding    = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' 'LdapEnforceChannelBinding'
    LsaRunAsPPL                  = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' 'RunAsPPL'
    StrongCertBindingEnforcement = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Services\Kdc' 'StrongCertificateBindingEnforcement'
    WindowsLapsConfigured        = if ($null -ne $lapsNative) { "Native ($lapsNative)" } elseif ($null -ne $lapsLegacy) { "Legacy ($lapsLegacy)" } else { $null }
    WDigestUseLogonCredential    = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest' 'UseLogonCredential'
    NtlmAuditIncomingTraffic     = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' 'AuditReceivingNTLMTraffic'
    NtlmRestrictSending          = Get-RegVal 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' 'RestrictSendingNTLMTraffic'
}

if (Get-Module -ListAvailable -Name ActiveDirectory) {
    $results['MachineAccountQuota'] = (Get-ADObject -Identity (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota).'ms-DS-MachineAccountQuota'
}

$dg = Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard
if ($dg) {
    $results['CredentialGuardRunning'] = ($dg.SecurityServicesRunning -contains 1)
} else {
    $results['CredentialGuardRunning'] = 'Unavailable'
}

$results.GetEnumerator() | ForEach-Object {
    [PSCustomObject]@{ Control = $_.Key; Value = if ($null -eq $_.Value) { '<NotSet>' } else { $_.Value } }
} | Format-Table -AutoSize
```

### 3.2 `Ligolo-ng` Layer-3 TUN and Double-Pivot Routing Helper (Bash)

Use this clean helper on your Linux attacker host (`10.10.10.50`) to manage `Ligolo-ng` TUN interfaces and isolated lab subnet routes cleanly during single and double-pivot assessments (or use `interface_create` / `tunnel_start` directly inside `Ligolo-ng v0.7/v0.8+`):

```bash
#!/usr/bin/env bash
set -euo pipefail

ACTION="${1:-}"
IFACE="${2:-ligolo}"
SUBNET="${3:-10.10.30.0/24}"
USER_NAME="${SUDO_USER:-$USER}"

usage() {
    echo "Usage: sudo $0 <up|down> [iface] [cidr_subnet]" >&2
    echo "Example double-pivot:" >&2
    echo "  sudo $0 up ligolo  10.10.30.0/24" >&2
    echo "  sudo $0 up ligolo2 10.10.35.0/24" >&2
    exit 1
}

if [[ "$EUID" -ne 0 ]]; then
    echo "[!] Run with sudo to manage kernel TUN interfaces and routes." >&2
    exit 1
fi

case "$ACTION" in
    up)
        if ! ip link show "$IFACE" >/dev/null 2>&1; then
            ip tuntap add user "$USER_NAME" mode tun "$IFACE"
        fi
        ip link set "$IFACE" up
        ip route replace "$SUBNET" dev "$IFACE"
        echo "[+] Interface '$IFACE' UP and routing '$SUBNET'"
        ip route show dev "$IFACE"
        ;;
    down)
        ip route del "$SUBNET" dev "$IFACE" 2>/dev/null || true
        if ip link show "$IFACE" >/dev/null 2>&1; then
            ip link set "$IFACE" down
            ip tuntap del mode tun "$IFACE"
        fi
        echo "[-] Cleaned up interface '$IFACE' and route '$SUBNET'"
        ;;
    *)
        usage
        ;;
esac
```

### 3.3 Authorized AD Audit Triage (`dMSA`, AD CS, and NTLM Posture) (Python 3)

After collecting authorized JSON audit outputs (Server 2025 DC checks, `Certipy` JSON findings, and OU delegation exports), use this Python 3 script to produce a deterministic remediation priority summary:

```python
#!/usr/bin/env python3
"""Summarize authorized Active Directory posture findings into a prioritized triage report."""

import argparse
import json
from pathlib import Path
from typing import Any


def triage_ad_posture(data: dict[str, Any]) -> list[dict[str, str]]:
    findings: list[dict[str, str]] = []

    if data.get("strong_cert_binding_enforcement", 0) < 2:
        findings.append({
            "severity": "CRITICAL",
            "area": "AD CS Strong Mapping",
            "detail": (
                f"StrongCertificateBindingEnforcement={data.get('strong_cert_binding_enforcement', 0)} "
                "(requires 2 to block ESC9/ESC10/ESC16 impersonation)."
            ),
        })

    for ca_issue in data.get("adcs_findings", []):
        findings.append({
            "severity": "HIGH" if ca_issue.get("esc") in {"ESC1", "ESC4", "ESC8", "ESC16", "ESC17"} else "MEDIUM",
            "area": f"AD CS {ca_issue.get('esc', 'Unknown')}",
            "detail": f"Template/CA '{ca_issue.get('name', 'N/A')}': {ca_issue.get('reason', 'Review flags')}",
        })

    for ou_perm in data.get("dmsa_ou_create_child", []):
        findings.append({
            "severity": "HIGH",
            "area": "dMSA OU Delegation (CVE-2025-53779 Risk Surface)",
            "detail": (
                f"Principal '{ou_perm.get('principal')}' holds '{ou_perm.get('right')}' "
                f"on OU '{ou_perm.get('ou')}'."
            ),
        })

    if not data.get("smb_signing_required", True) or not data.get("ldap_signing_required", True):
        findings.append({
            "severity": "HIGH",
            "area": "Protocol Signing",
            "detail": "SMB or LDAP signing is not enforced across all Domain Controllers/servers.",
        })

    if "1.3.6.1.4.1.311.25.2" in data.get("esc16_disable_extension_list", []):
        findings.append({
            "severity": "CRITICAL",
            "area": "AD CS ESC16 Global CA Flag",
            "detail": "CA DisableExtensionList strips 1.3.6.1.4.1.311.25.2 SID extension from issued certs.",
        })

    maq = int(data.get("machine_account_quota", 0))
    if maq > 0:
        findings.append({
            "severity": "MEDIUM",
            "area": "MachineAccountQuota (RBCD Surface)",
            "detail": f"ms-DS-MachineAccountQuota={maq} allows domain users to add computer accounts (harden to 0).",
        })

    if data.get("ipv6_dhcp_unmanaged", False):
        findings.append({
            "severity": "MEDIUM",
            "area": "Unmanaged IPv6 / DHCPv6",
            "detail": "IPv6 enabled without RA Guard/DHCPv6 snooping (exposed to rogue DNSv6 / mitm6 takeover).",
        })

    ntlm_events = int(data.get("ntlm_operational_24h_count", 0))
    if ntlm_events > 0:
        findings.append({
            "severity": "INFO",
            "area": "NTLM Deprecation Audit",
            "detail": f"Observed {ntlm_events} NTLM events in Microsoft-Windows-NTLM/Operational (map apps for IAKerb/Kerberos migration).",
        })

    return findings


def main() -> int:
    parser = argparse.ArgumentParser(description="Triage exported AD/AD CS/dMSA posture JSON")
    parser.add_argument("--input", required=True, help="Path to exported JSON posture file")
    args = parser.parse_args()

    path = Path(args.input)
    if not path.is_file():
        raise SystemExit(f"[!] Input file not found: {path}")

    payload = json.loads(path.read_text(encoding="utf-8"))
    results = triage_ad_posture(payload)

    print(f"# AD Assessment Triage Summary ({len(results)} items)\n")
    for idx, item in enumerate(results, start=1):
        print(f"{idx}. [{item['severity']}] {item['area']}: {item['detail']}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.4 Manual-First Linux and Enterprise Endpoint Local Audit (Bash)

Run these read-only checks manually before touching automated collectors on an authorized Linux host or developer workstation:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== [1] Identity, Groups & Sudo ==="
id
sudo -l -n 2>/dev/null || echo "(sudo -l requires password or not permitted)"

echo "=== [2] Capabilities & SUID Binaries ==="
getcap -r / 2>/dev/null | head -n 30 || true
find / -xdev -perm -4000 -type f 2>/dev/null | head -n 30 || true

echo "=== [3] SSSD, Keytab & Kerberos Caches ==="
ls -la /etc/krb5.keytab /etc/sssd/sssd.conf /var/lib/sss/db 2>/dev/null || true
klist 2>/dev/null || echo "(no active Kerberos ccache)"

echo "=== [4] Developer Credential Store Permissions ==="
for target in "$HOME/.aws" "$HOME/.kube" "$HOME/.ssh" "$HOME/.docker"; do
    if [[ -e "$target" ]]; then
        ls -ld "$target"
    fi
done
env | grep -E "^(SSH_AUTH_SOCK|KRB5CCNAME|AWS_)" || true
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

Every repository, reference database, and TryHackMe room below is verified free in [tryhackme-rooms.md](../resources/tryhackme-rooms.md) without requiring a paid subscription:

| Platform / Resource | Lab / Module | Phase 4 Focus | Canonical URL |
|---|---|---|---|
| **Orange Cyberdefense `GOAD`** | `GOAD`, `GOAD-Light` (3 VMs) & `MINILAB` (2 VMs) | Multi-domain AD trusts, Kerberoasting, ACLs, delegation, AD CS (`Tier 2+` local or cloud) | https://github.com/Orange-Cyberdefense/GOAD |
| **`GTFOBins`** | Unix Binary Exploitation Reference | Auditing SUID, `sudo`, and POSIX capabilities on Linux hosts | https://gtfobins.org/ |
| **`LOLBAS`** | Living Off The Land Binaries & Scripts | Auditing signed Windows binaries used in post-exploitation and lateral checks | https://lolbas-project.github.io/ |
| **TryHackMe** | `Linux PrivEsc` & `Linux PrivEsc Arena` | Free Linux privilege escalation paths ([PrivEsc](https://tryhackme.com/room/linprivesc), [Linux PrivEsc](https://tryhackme.com/room/linuxprivesc), [Arena](https://tryhackme.com/room/linuxprivescarena)) | https://tryhackme.com/room/linuxprivescarena |
| **TryHackMe** | `Windows PrivEsc` & `Windows PrivEsc Arena` | Free Windows token, service, Registry & task PrivEsc ([Win10](https://tryhackme.com/room/windows10privesc), [Arena](https://tryhackme.com/room/windowsprivescarena)) | https://tryhackme.com/room/windowsprivescarena |
| **TryHackMe** | `Attacktive Directory` & `Enterprise` | Free AD Kerberos, AS-REP Roasting & domain enumeration ([Attacktive AD](https://tryhackme.com/room/attacktivedirectory), [Enterprise](https://tryhackme.com/room/enterprise)) | https://tryhackme.com/room/attacktivedirectory |
| **TryHackMe** | `Kenobi`, `Bounty Hacker` & `Simple CTF` | Free Linux SMB/service pivots & SUID/`sudo` PrivEsc ([Kenobi](https://tryhackme.com/room/kenobi), [Bounty Hacker](https://tryhackme.com/room/cowboyhacker), [Simple CTF](https://tryhackme.com/room/easyctf)) | https://tryhackme.com/room/kenobi |
| **TryHackMe** | `Blue`, `Ice`, `Anthem` & `Blaster` | Free Windows service & token privilege triage ([Blue](https://tryhackme.com/room/blue), [Ice](https://tryhackme.com/room/ice), [Anthem](https://tryhackme.com/room/anthem), [Blaster](https://tryhackme.com/room/blaster)) | https://tryhackme.com/room/blue |

> **Honesty Note on Free AD & Pivoting Labs:** Legacy TryHackMe subscriber-only rooms (`Active Directory Basics`, `Breaching Active Directory`, `Active Directory Hardening`, `Post-Exploitation Basics`, and multi-VM pivoting networks such as `Wreath`) require a paid plan. Deploying **`Orange-Cyberdefense/GOAD`** (`GOAD-Light` or `MINILAB`) inside your isolated [Home Lab Blueprint](../guides/home-lab-blueprint.md) VLAN provides a 100% free multi-domain AD, pivoting, and AD CS environment.

### Paid Fast-Track

When you want structured exam-grade internal AD ranges, multi-subnet pivoting, or industry-recognized practical certifications:

| Provider | Resource / Certification | Verified Pricing & Value | Canonical URL |
|---|---|---|---|
| **Hack The Box Academy** | `CPTS` & `CAPE` Paths + HTB Pro Labs | \$210 (`CPTS` standalone voucher) / \$550 Silver Annual; \$350 (`CAPE` Active Directory Expert voucher); deep pivoting, Server AD, AD CS, and SCCM labs | https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist |
| **Altered Security** | `CRTP` & `CRTE` | Dedicated enterprise multi-forest Active Directory & Kerberos/AD CS labs with realistic 24h/48h practical exams | https://www.alteredsecurity.com/adlab |
| **TCM Security** | `PJPT` & `PNPT` | \$499 bundle including 12-month training, 5-day practical internal AD exam, commercial report, live debrief, and 1 free retake | https://certifications.tcm-sec.com/pnpt/ |
| **OffSec** | `OSCP+` (`PEN-200`) | \$1,749 (Course & Cert Bundle: 90-day lab + 1 attempt) / \$2,749/year (Learn One: 365-day lab + 2 attempts); Assumed Compromise AD exam format | https://www.offsec.com/courses/pen-200/ |

For verified TryHackMe checklists and complete 2027 certification ROI comparisons, consult [TryHackMe Rooms Tracker](../resources/tryhackme-rooms.md) and [Certifications](../resources/certifications.md).

---

## 5. Modern 2027 Active Tooling

Tooling in Phase 4 should emphasize Kerberos support, Layer-3 routing, and low-noise precision. Replace archived or legacy utilities with actively maintained 2027 tools:

| Active 2027 Tool | Primary Role | Replaces Legacy / Deprecated Tool | When Manual Queries / Custom Scripts Win |
|---|---|---|---|
| **`NetExec` (`nxc`)** | Multi-protocol AD enumeration, Kerberos (`-k`), SMB/LDAP/WinRM/MSSQL checks (`https://github.com/Pennyw0rth/NetExec`) | Deprecated **`CrackMapExec`** (`CME`) | Auditing custom LDAP attributes (`msDS-ManagedAccountPrecededByLink`), OU ACLs, or Server 2025 registry hardening |
| **`Legba`** | High-speed Rust/Tokio multi-protocol authorized credential spraying & enumeration (`https://github.com/evilsocket/legba`) | Archived **`thc-hydra`** (archived Dec 2026) | Password-policy-aware Kerberos pre-auth spraying respecting exact lockout windows |
| **`BloodHound CE` v8.0+** | OpenGraph attack-path analytics unifying AD, AD CS, Entra ID, and SCCM edges (`https://github.com/SpecterOps/BloodHound`) | Legacy BloodHound 4.x Neo4j desktop | Inspecting custom application permissions or newly released `dMSA` attributes not yet mapped in default collectors |
| **`Impacket`** | Python Kerberos/SMB/RPC/WMI/DCOM protocol suite (`getTGT`, `getST`, `GetUserSPNs`, `rbcd`, `secretsdump`) (`https://github.com/fortra/impacket`) | Legacy standalone Windows RPC scripts | Tailored one-off `ldap3` or Python Kerberos checks on restricted jump hosts |
| **`Certipy` (`certipy-ad`)** | AD CS enumeration (`find`), template/CA auditing (`ESC1`-`ESC17`), PKINIT auth, and Shadow Credentials (`https://github.com/ly4k/Certipy`) | Manual `certutil` + raw OpenSSL CSR parsing | Inspecting non-standard CA `DisableExtensionList` registry values or custom explicit mappings |
| **`Rubeus`** | Windows-native Kerberos ticket interaction, `S4U`, Kerberoasting, and `asktgt` (`https://github.com/GhostPack/Rubeus`) | Legacy standalone C++/PowerShell ticket snippets | Checking `KRB5CCNAME` ccache tickets cleanly from Linux with `Impacket` / `klist` |
| **`Krbrelayx`** | Kerberos relaying, DNS record management (`dnstool.py`), and `addspn.py` (`https://github.com/dirkjanm/krbrelayx`) | Legacy NTLM-only relay workflows | Custom SPN/DNS verification in signed Server 2025 environments |
| **`BloodyAD`** | Active Directory privilege-escalation framework (`set`, `add`, `remove` ACLs, `dMSA`, `RBCD`, `ADIDNS`) (`https://github.com/CravateRouge/bloodyAD`) | Legacy PowerView PowerShell-only ACL scripts | Verifying single-attribute LDAP modifications directly over Kerberos (`-k`) |
| **`Coercer`** | Windows authentication coercion testing across MS-RPC interfaces (`https://github.com/p0dalirius/Coercer`) | Legacy standalone `PetitPotam`/`PrinterBug` scripts | Targeted HTTP/WebDAV coercion checks against non-signing-enforced targets |
| **`mitm6`** | IPv6 DHCPv6/DNS takeover auditing for IPv4-only LAN segments (`https://github.com/dirkjanm/mitm6`) | Unmanaged dual-stack blind spots | Verifying DHCPv6 snooping and RA Guard enforcement in segmented VLANs |
| **`SCCMHunter`** | Auditing SCCM/MECM site servers, MPs, DPs, PXE, NAA, and client push posture (`https://github.com/garrettfoster13/sccmhunter`) | Ad-hoc WMI/SMB shares enumeration | Manually verifying DP content library permissions and Task Sequence hardening |
| **`Ligolo-ng`** | Layer-3 TUN interface pivoting and double-pivoting over TLS (`https://github.com/nicocha30/ligolo-ng`) | Slow **`proxychains`-only** multi-hop stacks | Single-port local forwarding via native `ssh -L` when only SSH is present |
| **`Chisel`** | HTTP/WebSocket reverse SOCKS5 and TCP tunneling (`https://github.com/jpillora/chisel`) | Legacy `socat` chains over unencrypted HTTP | Strict outbound HTTP-proxy environments where TUN creation is unavailable |
| **`LinPEAS` / `WinPEAS`** | Automated local privilege surface aggregation (`https://github.com/peass-ng/PEASS-ng`) | Unmaintained legacy enum batch scripts | **Always run manual checks first** (`sudo -l`, `getcap`, `whoami /priv`, `sc qc`) to avoid noisy EDR triggers |

> **Manual-First Discipline for `LinPEAS` / `WinPEAS`:** Dropping and running `winpeas.exe` or `linpeas.sh` as your first command on an endpoint floods process-creation (`4688` / `Sysmon 1`) and `AMSI` logs while often hiding a simple `sudo -l` or `SeImpersonatePrivilege` finding inside 1,500 lines of colorized output. Run manual read-only checks first, and invoke `PEASS-ng` only when manual triage leaves gaps.

For repository URLs and cross-phase tool mapping, see the [Tools Directory](../resources/tools-directory.md).

---

## 6. OPSEC and Blue-Team Detection Awareness

Senior internal operators understand every log line generated by pivoting, Kerberos enumeration, certificate enrollment, and directory modifications. In your home lab (`VLAN 99`, `10.10.99.10`), inspect these exact events inside **`Wazuh 4.14+`** after every exercise:

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-4-network-privesc-and-ad.md/Diagram_9_OPSEC_and_Blue-Team_Detection_Awareness.png" alt="OPSEC and Blue-Team Detection Awareness" width="1000"/>

</td></tr></table>
</div>

| Offensive / Audit Activity | Windows Security / AD CS / NTLM Event ID | `Sysmon` / Linux `auditd` / Network Artifact | Blue-Team Detection & Correlation Signal |
|---|---|---|---|
| **AS-REP Roasting & PKINIT (`Certipy`/`Rubeus`)** | **`4768`** (Kerberos Authentication Ticket TGT Requested) | `Sysmon 3` (outbound `:88` from unexpected host) | `4768` with `PreAuthType = 0` (AS-REP), `TicketEncryptionType = 0x17` (RC4), or certificate-backed PKINIT from non-standard workstation |
| **Kerberoasting & `S4U` Delegation** | **`4769`** (Kerberos Service Ticket Requested) | `Sysmon 1` / `4688` if local CLI executed | High-volume `4769` with `TicketEncryptionType = 0x17` (`RC4`) for multiple SPNs, or `S4U2Proxy` transitions targeting sensitive hosts |
| **TGT Renewal & Ticket Anomaly** | **`4770`** (TGT Renewed) | N/A (KDC memory/ticket anomaly) | Ticket renewals from IP addresses differing from original `4768` client IP |
| **Kerberos Spraying (`Legba` / `NetExec`)** | **`4771`** (Kerberos Pre-Authentication Failed) | `Suricata` / KDC burst rate alert | Spike in `4771` (`Status 0x18` bad password) across many accounts from one source IP |
| **AD CS Request, Issue & Template Changes** | **`4886`** (Request Received), **`4887`** (Approved & Issued), **`4898`** (Template Loaded), **`4899`** (Template Updated) | `Sysmon 11` / Registry monitor on `DisableExtensionList` | `4887` showing requester `SAN` mismatch against caller identity, or `4899` modifying template flags (`ESC4`) |
| **`DCSync` & Directory Object Replication** | **`4662`** (Operation Performed on Object) | `Suricata` `DRSGetNCChanges` RPC traffic | `4662` with `AccessMask 0x100` (`DS-Replication-Get-Changes-All`) from a non-DC IP |
| **User, Computer, `RBCD`, Shadow Creds, `ADIDNS` & `dMSA`** | **`4738`** (User Changed), **`4741`** (Computer Created), **`4742`** (Computer Changed), **`5136`** (AD Object Modified), **`5137`** (AD Object Created) | `Sysmon 1` (`certipy` / `bloodyAD` / `rbcd`) | `4741` creating rogue workstation (`MAQ` abuse), `5136` modifying `msDS-KeyCredentialLink`, `msDS-AllowedToActOnBehalfOfOtherIdentity`, `msDS-ManagedAccountPrecededByLink`, `msDS-ManagedAccountSucceededByLink`, `dnsRecord` (`ADIDNS`), or `5137` creating unexpected `dMSA` |
| **NTLM Deprecation Auditing** | **`Microsoft-Windows-NTLM/Operational` `8001`-`8004`** | Network SMB/HTTP `NTLMSSP` negotiation | Tracks outgoing (`8001`), incoming (`8002`), domain-blocked (`8003`), and DC-audited (`8004`) NTLM fallbacks |
| **LSASS Access & Credential Dumping** | `4688` (Process Creation) | **`Sysmon Event ID 10`** (`ProcessAccess` targeting `lsass.exe`) | Non-system process opening `lsass.exe` with `GrantedAccess` (`0x1010`/`0x1410`/`0x1FFFFF`); blocked by `RunAsPPL` + VBS |
| **Pivoting Tunnels & DNS Manipulation** | N/A on Linux pivot | **`Sysmon Event ID 3`** (Network Connection), **`Sysmon Event ID 22`** (DNS Query), `auditd` `execve` | Long-lived outbound TLS/WebSocket (`:11601` / `:443`) from non-browser binaries (`Ligolo-ng`/`Chisel`); anomalous internal DNS updates (`dnstool`) |

### `Wazuh 4.14+` Correlation Patterns

Single events generate noise; **`Wazuh 4.14+`** correlation rules chain multiple low-level signals into high-confidence alerts:
1. **Shadow Credentials / `RBCD` / `dMSA` Chain:** Alert when Security **`5136`** (`msDS-KeyCredentialLink` or `msDS-ManagedAccountPrecededByLink` write) or **`5137`** (`dMSA` creation) is followed within 10 minutes by **`4768`** / **`4769`** (`S4U` or PKINIT) for the modified principal.
2. **AD CS Impersonation Chain:** Correlate AD CS **`4887`** (certificate issued on an `EnrolleeSuppliesSubject` or `ESC16`-exposed CA) with Kerberos **`4768`** PKINIT authentication from an IP that has no prior workstation logon for that target user.
3. **Linux Endpoint Credential & Tunnel Chain:** Pair Linux `auditd` rules watching `/etc/krb5.keytab`, `/var/lib/sss/db`, and `~/.aws` reads alongside unexpected outbound `socket` connections to non-corporate ports (`11601`).

---

## 7. Gatekeeper Capstone Project (Gate G4)

### Multi-Subnet `GOAD` + AD CS Authorized Breach and Defensive Remediation Dossier

**Hardware Compatibility:** Execute on **Tier 2** (`GOAD-Light` 3-VM profile or `MINILAB` + isolated pivot container) or **Tier 3** (Full `GOAD` + Windows Server 2025 DC & AD CS in `VLAN 30` with `Wazuh` in `VLAN 99`).

**Objective:** Starting from an isolated DMZ or low-privileged Linux/Windows foothold (`VLAN 20`), escalate locally, establish a clean **`Ligolo-ng`** Layer-3 TUN pivot into the internal AD subnet (`VLAN 30`), perform Kerberos-first enumeration, chain at least **3 distinct Phase 4 escalation primitives** (for example: local PrivEsc/keytab -> ACL/`RBCD`/Shadow Credentials or Kerberoasting -> AD CS `ESC1`-`ESC17` or `dMSA`/delegation/GPO) to reach Domain/Forest Admin, and document the complete Blue-Team Event ID trail plus hardening fixes.

Save your structured evidence inside your Obsidian vault (`Gate-G4-Dossier.md`) using this template:

```markdown
# Gate G4 Dossier - [Date] - [Lab Profile: GOAD-Light / Full GOAD + Server 2025]
## 1. Pivoting & Cross-OS Foothold Summary
- Local Privilege Audit Findings (Linux capabilities/sudo/SSSD or Windows tokens/services/DPAPI)
- Ligolo-ng TUN Interface & Subnet Routing Proof (`ip route show dev ligolo`)
## 2. Hardened Defaults & Kerberos-First Posture
- PowerShell Baseline Audit Output (SMB Signing, LDAP Signing, Credential Guard, RunAsPPL, LAPS, StrongCertBindingEnforcement)
- Kerberos TGT Acquisition & BloodHound CE / Certipy / SCCMHunter Inventory
## 3. Chained AD & AD CS Escalation Path
- Hop 1: [Initial Foothold -> Privilege / Credential Pivot]
- Hop 2: [Delegation / ACL / Shadow Credentials / dMSA / GPO / SCCM Pivot]
- Hop 3: [AD CS ESCx or Forest Trust -> Domain/Forest Admin Validation]
## 4. Blue-Team Telemetry & Defensive Remediation
- Exact Windows Event IDs (`4768`, `4769`, `4886`/`4887`, `5136`/`5137`, `8001`-`8004`) & Sysmon (`1`, `3`, `10`, `22`) / `auditd` Artifacts
- Concrete Hardening Plan (Registry/GPO settings, ACL removals, AD CS template & Strong Mapping fixes)
```

### Gate `G4` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **`Ligolo-ng` Pivot & Isolation** | Clean Layer-3 TUN routing across segmented lab VLANs with zero Bridged NIC exposure and verified route teardown | Using host-bridged shortcuts directly into target AD VLAN or failing to route via pivot |
| **Posture-Aware Kerberos Triage** | Accurately audits SMB/LDAP signing, VBS/PPL, LAPS, `MAQ`/`ADIDNS`, and strong certificate mapping, using `-k` Kerberos auth cleanly | Blindly firing legacy SMB NTLM relays or raw LSASS dumps without checking Server 2022/2025 controls |
| **Chained PrivEsc + AD / AD CS Breach** | Reproducibly chains `>= 3` primitives (including local PrivEsc + AD/AD CS/delegation/`dMSA`) to Domain/Forest Admin with clean evidence | Stopping after a single isolated hash dump or relying on unverified walkthrough copy-paste |
| **Blue-Team Event Map & Remediation** | Maps every step to exact Security (`4768`/`4769`/`4887`/`5136`), NTLM (`8001`-`8004`), `Sysmon`, and `Wazuh` rules + exact hardening diffs | Generic remediation ("patch Windows") with zero Event ID correlation or registry/ACL precision |

---

## 8. Common Beginner Pitfalls

1. **Attempting Legacy SMB-to-SMB NTLM Relay on Server 2022/2025 Defaults:** Firing `ntlmrelayx` against SMB servers without checking `nxc smb` signing status wastes hours against `Required` signing. Always verify SMB/LDAP signing and EPA posture first, then pivot to Kerberos relay, HTTP/AD CS (`ESC8`), or identity ACL paths.
2. **Running `LinPEAS` / `WinPEAS` Blindly Before Manual Checks:** Flooding an endpoint with automated enumeration scripts triggers `Sysmon 1`/`4688` alerts immediately and buries obvious `sudo -l`, `getcap`, `whoami /priv`, or `/etc/krb5.keytab` wins inside noisy output.
3. **Fighting `proxychains` Instead of Deploying `Ligolo-ng`:** Wrapping `Impacket`, `Certipy`, and `NetExec` inside slow SOCKS4/5 chains breaks UDP/ICMP checks and stalls multithreaded sweeps. Establish a Layer-3 `Ligolo-ng` TUN route once and run tools natively.
4. **Trying Raw LSASS Memory Dumps Against Credential Guard + `RunAsPPL`:** Naive `lsassy` or `mimikatz` `sekurlsa::logonpasswords` calls fail on modern Windows 11 24H2 / Server 2025 estates. Pivot to DPAPI user/machine secrets, Kerberos tickets, LAPS ACLs, browser profiles, or AD CS paths.
5. **Breaking Kerberos (`-k`) With Raw IP Addresses or Clock Skew:** Kerberos tickets bind to hostnames/SPNs (`dc01.corp.local`), not raw IP addresses (`10.10.30.10`), and reject tickets if attacker/DC clock skew exceeds 5 minutes (`KRB_AP_ERR_SKEW`). Configure `/etc/hosts` or lab DNS and sync time (`ntpdate`/`timedatectl`) before running `-k` tools.
6. **Stopping AD CS Audits at `ESC1` and `ESC8`:** Modern AD CS assessments routinely miss `ESC15`, `ESC16` (`DisableExtensionList` containing `1.3.6.1.4.1.311.25.2`), `ESC17` (`EnrolleeSuppliesSubject` + `Server Authentication`), weak `StrongCertificateBindingEnforcement` (`0`/`1`), OU `CreateChild` (`dMSA` / `CVE-2025-53779`), and `SCCM` (`SCCMHunter`).
7. **Ignoring GPO, `MSSQL` Links, and Cross-Domain Trust Boundaries:** Skipping `SYSVOL`/GPO write ACLs, SQL Server `IMPERSONATE`/Linked Server paths, or `SID Filtering` trust checks misses common lateral bridges across segmented AD domains.
8. **Overlooking Unmanaged IPv6 (`mitm6`), Default `ms-DS-MachineAccountQuota=10`, and Tier-0 `KRBTGT` Recovery:** Leaving `MAQ=10` or unmanaged DHCPv6 enables computer-account `RBCD` and DNS takeover chains; additionally, after any simulated or real Tier-0 breach, failing to prescribe a **double `KRBTGT` rotation spaced `>= 10` hours apart** leaves Golden Tickets valid.
9. **Skipping `Sysmon` and Security Log Review in `VLAN 99`:** Treating `GOAD` purely as a CTF box without inspecting `4741`, `4768`, `4769`, `4886`, `4887`, `5136`, and `Sysmon 3`/`10` inside `Wazuh` leaves you unable to explain detection and remediation to defenders during real commercial debriefs.

---

[Previous: Phase 3 - Modern Web, API and Thick-Client](phase-3-web-and-api-exploitation.md) | [Master Roadmap](../master-roadmap.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md) | [Next: Phase 5 - Cloud, K8s, CI/CD and AI](phase-5-cloud-containers-cicd-and-ai.md)
