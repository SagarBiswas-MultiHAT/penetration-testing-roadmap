# Modular 2027 Home Lab and Telemetry Blueprint

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Phase 0: Foundations](../phases/phase-0-foundations-and-internals.md) | [Phase 2: Methodology and Recon](../phases/phase-2-methodology-and-recon.md) | [Study Schedule](study-schedule.md)

> **Blueprint Summary:** Host-isolated, hardware-accessible lab engineering covering **Tier 1 (8GB Budget / Apple Silicon ARM64)**, **Tier 2 (16GB Modular On-Demand)**, and **Tier 3 (32-64GB+ Proxmox VE `9.3` Enterprise Range)** paired with **`Wazuh 4.14+`**, **`Sysmon`**, and **`Suricata`**.

---

## Table of Contents

- [1. Non-Negotiable Host-Isolation Safety Architecture](#1-non-negotiable-host-isolation-safety-architecture)
- [2. Segmented 2027 Home Lab Architecture](#2-segmented-2027-home-lab-architecture)
- [3. Hardware Tier Selection Matrix](#3-hardware-tier-selection-matrix)
- [4. Tier 1: 8GB Budget Laptop and Apple Silicon ARM64](#4-tier-1-8gb-budget-laptop-and-apple-silicon-arm64)
- [5. Tier 2: 16GB RAM Modular On-Demand Lab](#5-tier-2-16gb-ram-modular-on-demand-lab)
- [6. Tier 3: 32-64GB+ Proxmox VE 9.3 Enterprise Range](#6-tier-3-32-64gb-proxmox-ve-93-enterprise-range)
- [7. Lab Isolation, Telemetry and Snapshot Verification](#7-lab-isolation-telemetry-and-snapshot-verification)
- [8. Common Lab Engineering Mistakes](#8-common-lab-engineering-mistakes)

---

## 1. Non-Negotiable Host-Isolation Safety Architecture

Deliberately vulnerable targets such as `OWASP Juice Shop`, `OWASP crAPI`, intentionally misconfigured `GOAD` Active Directory forests, and unauthenticated MCP agent sandboxes exist to be broken. If any vulnerable VM or container shares your home Wi-Fi or corporate LAN, anyone on that network (or automated malware reaching a misconfigured port forward) can exploit your lab or pivot onto personal devices.

Enforce these five safety invariants across every hardware tier:

1. **Zero Bridged Interfaces on Vulnerable Targets:** Never attach a vulnerable lab VM to a Bridged NIC (`vmbr0` or Wi-Fi adapter). Bind target containers strictly to `127.0.0.1` or an `internal: true` Docker bridge, and place lab VMs strictly on Host-Only or isolated VLAN-aware virtual switches.
2. **Deny Target-to-Home-LAN Routing:** Configure your virtual firewall (`OPNsense` or `pfSense`) or host firewall so target VLANs (`10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`) have **zero route** to your home/office RFC1918 LAN (for example `192.168.0.0/16` or `172.16.0.0/12`).
3. **Controlled Update Windows:** When installing OS patches or `Sysmon`/`Wazuh` agents, enable temporary outbound NAT during a maintenance snapshot, verify updates, disable outbound target internet access again, and take a clean baseline snapshot.
4. **SPAN / Telemetry Mirroring From Day 1:** Forward endpoint logs (`Sysmon`, Windows Security, Linux `auditd`) and firewall SPAN/Suricata alerts into your Blue-Team SOC VLAN (`10.10.99.0/24`) so every exploit builds detection literacy.
5. **Immutable Clean Snapshots (`clean-base`):** Always snapshot every target immediately after provisioning. After breaking a Domain Controller, corrupting `systemd`, or testing destructive payloads, revert to `clean-base` rather than debugging leftover artifacts.

---

## 2. Segmented 2027 Home Lab Architecture

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/home-lab-blueprint.md/Diagram_1_Segmented_2027_Home_Lab_Architecture.png" alt="Segmented 2027 Home Lab Architecture" width="1000"/>

</td></tr></table>
</div>

### VLAN and Firewall Policy Matrix

| VLAN ID | Subnet CIDR | Purpose & Core Workloads | Inbound Allowed From | Outbound Allowed To |
|---|---|---|---|---|
| **VLAN `10`** | `10.10.10.0/24` | **Attacker Workstation:** `Kali`, `Parrot`, or `Exegol` containers + `Ligolo-ng` relays | Host SSH/UI management | Target VLANs `20`, `30`, `40` + SOC `99` (authorized review) |
| **VLAN `20`** | `10.10.20.0/24` | **DMZ Web & CI:** `OWASP Juice Shop`, `OWASP crAPI`, local Git/CI runner | VLAN `10` (`80/443/3000/8888`) | SOC VLAN `99` (`1514/1515`) only; **BLOCK** home LAN |
| **VLAN `30`** | `10.10.30.0/24` | **Enterprise AD Forest:** `GOAD` + Windows Server 2025 DC & AD CS lab | VLAN `10` (or via DMZ pivot in Phase 4) | SOC VLAN `99` (`1514/1515`) only; **BLOCK** home LAN |
| **VLAN `40`** | `10.10.40.0/24` | **AI & Agentic Sandbox:** Local `Ollama`, Vector RAG DB, MCP test server | VLAN `10` (`11434/8000`) | SOC VLAN `99` (`1514/1515`) only; **BLOCK** internet & LAN |
| **VLAN `99`** | `10.10.99.0/24` | **Blue-Team SOC:** `Wazuh 4.14+` Manager/Indexer/Dashboard + `Suricata` SPAN | Agent logs (`1514/1515`) + VLAN `10` dashboard (`443`) | **BLOCK** target initiation; isolated telemetry sink |

### Recommended Static IP Plan (Tier 3 Proxmox Range)

| Host / Service | VLAN | Static IP | Role |
|---|---|---|---|
| **`OPNsense` Gateways** | `10`/`20`/`30`/`40`/`99` | `10.10.<VLAN>.1` | Inter-VLAN router, DHCP/DNS resolver, `Suricata` sensor |
| **Attacker Workstation** | `10` | `10.10.10.50` | `Kali` / `Parrot` / `Exegol` operator VM |
| **DMZ Web & API Host** | `20` | `10.10.20.10` | `OWASP Juice Shop`, `OWASP crAPI`, local Git/CI test runner |
| **AD DC01 (`GOAD` / 2025)** | `30` | `10.10.30.10` | Primary Domain Controller (`corp.local` / `sevenkingdoms.local`) |
| **AD Member / AD CS** | `30` | `10.10.30.20` | Certificate Authority & Windows Server 2025 test target |
| **AI & MCP Lab Server** | `40` | `10.10.40.10` | Local `Ollama` (`:11434`), RAG API, and MCP server |
| **`Wazuh 4.14+` SIEM** | `99` | `10.10.99.10` | Manager (`1514`/`1515`), Indexer, and Dashboard (`443`) |

---

## 3. Hardware Tier Selection Matrix

| Dimension | Tier 1: 8GB Budget / Apple Silicon ARM64 | Tier 2: 16GB Modular On-Demand | Tier 3: 32-64GB+ Proxmox VE `9.3` Range |
|---|---|---|---|
| **CPU & RAM** | 4+ cores, `8GB` RAM (`x86_64` or M1/M2/M3/M4 ARM64) | 6-8 cores, `16GB` RAM (`x86_64` recommended for local AD) | 8-16+ cores, `32GB`-`64GB+` RAM, `500GB`-`1TB` NVMe SSD |
| **Hypervisor / Runtime** | `Docker` / `Podman` + `Exegol`, `WSL2`, or `UTM` (`Apple Virtualization.framework`) | `VMware Workstation` / `VirtualBox` / `KVM-libvirt` + `Docker Compose` | **`Proxmox VE 9.3`** (`Debian 13.8`, `QEMU 11.1`, `LXC 7`, `ZFS 2.4`) |
| **Simultaneous Workload** | 1 lightweight Linux VM or 2-3 containers at a time | **1 modular profile active at a time** (`8`-`12GB` ceiling) | All 5 VLANs running simultaneously (`DMZ` + `AD` + `AI` + `SOC`) |
| **Phase 0-3 Coverage** | 100% local (containers + native ARM64 Linux) | 100% local (Profile A DMZ stack) | 100% local segmented DMZ + SOC |
| **Phase 4 AD Coverage** | Hybrid: TryHackMe / HTB Academy / ephemeral cloud `GOAD` | Local `GOAD-Light` (3 VMs) or `MINILAB` (2 VMs) | Full `GOAD` + Windows Server 2025 DC & AD CS |
| **Phase 5 AI / K8s Coverage** | Small quantized `Ollama` on Apple Silicon or free cloud/K3s | Local Profile C (`Ollama` `3B` quantized + RAG + MCP + `k3d`) | Dedicated AI VLAN (`Ollama` + Vector RAG + MCP) + K8s + `Wazuh` |

### Minimum Disk Storage Planning

| Tier | Recommended Free SSD Space | Primary Space Consumers |
|---|---|---|
| **Tier 1 (8GB / ARM64)** | `40GB`-`80GB` free SSD | `Exegol` container image (`~8-15GB`) + 1 ARM64 Linux VM (`20GB`) + local `Ollama` `3B` weights (`~2GB`) |
| **Tier 2 (16GB Modular)** | `150GB`-`250GB` free NVMe | `GOAD-Light` 3-VM disk images (`~60-90GB`) + Docker DMZ/AI stacks + snapshots |
| **Tier 3 (32-64GB+ Proxmox)** | `500GB`-`1TB+` NVMe SSD | Full `GOAD` + Server 2025 + `Wazuh` Indexer logs + `ZFS`/`LVM` clean snapshots |

---

## 4. Tier 1: 8GB Budget Laptop and Apple Silicon ARM64

If you own an 8GB laptop or an Apple Silicon Mac (`M1`/`M2`/`M3`/`M4`), you can complete Phases 0-3, Phase 6, and `Gate G0`-`Gate G2` locally without buying new hardware.

### 4.1 8GB x86_64 Windows / Linux Workflow

1. **Avoid Heavy Desktop Kali VMs:** A full GNOME/XFCE Kali VM consumes `3GB`-`4GB` before launching Burp Suite or a browser. Instead, run your native host browser (`Burp Suite Community` or `Caido` directly on host) and execute CLI offensive tooling inside a headless **`Exegol`** container (`https://github.com/ThePorgs/Exegol`) or lightweight `2GB` headless Debian/Kali VM over SSH/`tmux`.
2. **Pair Local Containers With Cloud Browser Labs:** Run `OWASP Juice Shop` (`~400MB` RAM) locally in Docker bound strictly to `127.0.0.1` for Phase 3 practice, and shut it down cleanly when switching back to `tshark` or `ProjectDiscovery` labs.

```bash
# Tier 1 lightweight ARM64 / x86_64 container workflow (isolated network, zero host network exposure)
docker network create --internal phase2-isolated || true
docker run -d --rm --name lab-juice-shop --memory 512m -p 127.0.0.1:3000:3000 bkimminich/juice-shop:latest

# Optional Exegol CLI attacker container (run with explicit workspace mount only, never full home dir)
mkdir -p ~/lab-workspace
# exegol start phase2-box light --workspace ~/lab-workspace

# Verify localhost-only listener (must show 127.0.0.1:3000, NOT 0.0.0.0:3000)
docker ps --format "table {{.Names}}\t{{.Ports}}\t{{.Status}}"
```

### 4.2 Apple Silicon ARM64 (`M1`-`M4`) Workflow and Architectural Reality

1. **Native ARM64 Linux via `UTM` or `OrbStack`/`Colima`:**
   - Install **`UTM`** (`https://mac.getutm.app/`) configured with **`Apple Virtualization`** (not QEMU emulation) using a native `ARM64` Kali or Debian ISO (`2`-`3GB` RAM, `2` CPU cores, `Shared Network` or `Host-Only` mode). Boot time drops under 8 seconds with near-native CPU performance.
   - For containers, use **OrbStack** or **Colima** (`colima start --arch aarch64 --cpu 2 --memory 4`) running `--platform linux/arm64` images (`Exegol` provides native `arm64` builds).
2. **Why `Orange-Cyberdefense/GOAD` Does Not Run Natively on Apple Silicon ARM64:**
   - Full Active Directory ranges (`GOAD`, Windows Server 2022/2025 Domain Controllers, AD CS, SCCM) ship as **`x86_64` Windows Server** images.
   - Running `x86_64` Windows Server inside UTM's `QEMU` software CPU emulator on an ARM64 Mac causes severe instruction-translation overhead, frequent WinRM/Ansible provisioning timeouts, and multi-minute boot stalls.
   - **Recommended Hybrid Strategy:** Run Phases 0, 1, 2, 3, and local quantized `Ollama` (Apple Silicon Unified Memory runs `3B`-`7B` `GGUF` models fast via Metal GPU acceleration) natively on your Mac, and use **TryHackMe**, **Hack The Box Academy**, or an ephemeral cloud-hosted `GOAD` instance for Phase 4 Active Directory.

| Tier 1 Hardware | Local Coverage (100% Fast & Native) | Cloud / Hybrid Offload | RAM Ceiling |
|---|---|---|---|
| **8GB x86_64 Laptop** | CLI tools (`tshark`, `ProjectDiscovery`, Python), `Juice Shop` | Multi-DC `GOAD` / multi-node K8s | `<= 4GB` lab containers |
| **Apple Silicon ARM64 (`8GB`-`16GB`)** | Native ARM64 `UTM` Linux, `Exegol`, `Juice Shop`, local `Ollama` | `x86_64` Windows Server AD & AD CS labs | `<= 4GB` VM + Metal AI |

### 4.3 Tier 1 Hybrid Cloud and Browser Offload Map

When an 8GB or ARM64 workstation hits x86_64 AD or multi-node cluster limits, offload cleanly instead of fighting slow emulation:

| Curriculum Phase | Local Tier 1 Execution | Free / Low-Cost Cloud Offload (When Needed) |
|---|---|---|
| **Phases 0-1** | Native Linux VM/container (`tshark`, `openssl`, Python, Bash) | OverTheWire Bandit, CryptoHack, SadServers, TryHackMe Windows Fundamentals |
| **Phase 2-3** | Local `Exegol` + `Juice Shop` (`127.0.0.1:3000`) + host Burp/`Caido` | PortSwigger Web Security Academy (`$0`) |
| **Phase 4** | `Ligolo-ng` / `Impacket` / `NetExec` client tools inside `Exegol` | TryHackMe / HTB Academy AD rooms or ephemeral cloud `GOAD` (`AWS`/`Azure`) |
| **Phase 5** | Local quantized `Ollama` `3B` + Python RAG/MCP sandbox | Free-tier K3s / `kind` single-node container lab or cloud sandbox |

---

## 5. Tier 2: 16GB RAM Modular On-Demand Lab

With `16GB` of host RAM, you run **one target profile at a time** so host memory never swaps to disk. Shut down Profile A completely before starting Profile B or Profile C.

### Profile A: Phase 2-3 DMZ Web and API Stack (`~3GB` Total RAM)

Save this isolated Docker Compose file as `compose.dmz.yml`. Notice `internal: true` on the backend bridge and explicit `127.0.0.1` localhost port bindings so containers never expose vulnerable services onto your physical LAN:

```yaml
services:
  juice-shop:
    image: bkimminich/juice-shop:latest
    container_name: lab-juice-shop
    restart: "no"
    ports:
      - "127.0.0.1:3000:3000"
    networks:
      - dmz_isolated
    mem_limit: 512m

  httpbin-target:
    image: kennethreitz/httpbin:latest
    container_name: lab-httpbin
    restart: "no"
    ports:
      - "127.0.0.1:8088:80"
    networks:
      - dmz_isolated
    mem_limit: 256m

networks:
  dmz_isolated:
    driver: bridge
    internal: true
```

Deploy and tear down cleanly when switching modules:

```bash
# Start Profile A (Phase 2-3 Web/API target)
docker compose -f compose.dmz.yml up -d
docker compose -f compose.dmz.yml ps

# Tear down Profile A completely before launching Profile B (AD) or Profile C (AI)
docker compose -f compose.dmz.yml down
```

When practicing **`OWASP crAPI`** (`https://github.com/OWASP/crAPI`), clone its official compose stack, bind its exposed gateway port strictly to `127.0.0.1:8888:8888`, and run `docker compose down` once finished (`~3.5GB` RAM while active).

### Profile B: Phase 4 Active Directory (`GOAD-Light` or `MINILAB`)

Instead of the full 5-VM `GOAD` lab (`~20GB+` RAM), use **`Orange-Cyberdefense/GOAD`** (`https://github.com/Orange-Cyberdefense/GOAD`) modular lab profiles on a Host-Only virtual network:

| Modular AD Profile | Included Virtual Machines | Target RAM Allocation | Key Phase 4 Concepts Covered |
|---|---|---|---|
| **`GOAD-Light`** | `DC01` + `DC02` + `SRV02` (3 VMs) | `~10-12GB` active RAM | Multi-domain trusts, Kerberoasting, ACLs, AD CS, delegation |
| **`MINILAB`** | `DC01` + `SRV01` (2 VMs) | `~6-8GB` active RAM | Single-domain AD enumeration, Kerberoasting, BloodHound CE |

Always run `docker compose down` on Profile A before booting `GOAD-Light` or `MINILAB`, and deploy via the official `goad.py` provider workflow onto an isolated Host-Only subnet (`192.168.56.0/24` or `10.10.30.0/24`).

#### Hypervisor Host-Only Isolation Checklist (Tier 2)

1. **VirtualBox (`vboxnet0`):** Set `Host-Only Ethernet Adapter` to `192.168.56.1/24` with Host-Only DHCP disabled or scoped strictly to `192.168.56.100`-`254`, and remove any `Bridged` NICs from target VMs.
2. **VMware Workstation / Fusion (`vmnet2`):** Create a custom Host-Only network (`vmnet2`) using `10.10.30.0/24` with "Connect a host virtual adapter" enabled only for your attacker/management interface, never bridged to physical Wi-Fi.
3. **Linux `libvirt`/`KVM`:** Attach `GOAD-Light` to an isolated `virsh` network (`<forward mode='none'/>` or dedicated `10.10.30.0/24` bridge) during lab runs, re-enabling NAT only during initial Ansible provisioning.
4. **Windows Host Firewall Check:** On Windows hosts running VMware/VirtualBox, confirm the Host-Only adapter defaults to Private/Isolated lab rules and never shares host SMB folders with vulnerable target VMs.

### Profile C: Phase 5 Local AI, RAG, and MCP Lab (`~4-6GB` RAM)

Run a local **`Ollama`** daemon with a compact quantized model (`ollama pull qwen2.5:3b`), a local Python RAG vector store (`chromadb` or `faiss`), and a sandboxed local MCP server bound strictly to `127.0.0.1` inside an isolated bridge with **zero host filesystem volume mounts**. Save this hardened container profile as `compose.ai-lab.yml`:

```yaml
services:
  ollama-local:
    image: ollama/ollama:latest
    container_name: lab-ollama
    restart: "no"
    ports:
      - "127.0.0.1:11434:11434"
    networks:
      - ai_isolated
    cap_drop:
      - ALL
    mem_limit: 4g

networks:
  ai_isolated:
    driver: bridge
    internal: true
```

Never mount `/home`, `~/.ssh`, `~/.aws`, or `C:\Users` into an unauthenticated test MCP server during Phase 5 `ASI01`-`ASI10` prompt-injection exercises.

#### Profile Switching Checklist (Zero Host Swapping)

| Transition | Exact Stop Command Before Switching | Verify Memory Freed Before Booting Next |
|---|---|---|
| **Profile A -> Profile B (`GOAD-Light`)** | `docker compose -f compose.dmz.yml down` | Confirm `docker ps` is empty and `>= 12GB` host RAM free |
| **Profile B -> Profile C (`Ollama`/MCP)** | Shut down all `GOAD-Light` VMs cleanly via hypervisor | Confirm `0` running VMs and `>= 8GB` host RAM free |
| **Profile C -> Profile A (Web/API)** | `docker compose -f compose.ai-lab.yml down` | Confirm `lab-ollama` exited and port `11434` closed |

#### Controlled Maintenance Window (Updating VMs Without Exposing Them)

When you need to pull `GOAD` updates, `Sysmon`, or OS patches on an isolated Tier 2/3 target VM:
1. Temporarily attach a secondary NAT adapter (or enable a temporary time-boxed `OPNsense` WAN allow rule for the target IP).
2. Install updates and `Sysmon`/`Wazuh` agents, then immediately remove the NAT adapter or disable the `OPNsense` WAN rule.
3. Run your negative ping test (`timeout 2 ping -c 1 1.1.1.1` / `192.168.1.1` must fail) and capture a fresh `clean-base` snapshot.

---

## 6. Tier 3: 32-64GB+ Proxmox VE 9.3 Enterprise Range

If you have a dedicated workstation, mini-PC (`32GB`-`64GB+` RAM, NVMe storage), or spare desktop, build the persistent multi-VLAN range on **`Proxmox VE 9.3`** (`https://www.proxmox.com/`), released November 2026 on Debian 13.8 ("Trixie") with `QEMU 11.1`, `LXC 7`, `ZFS 2.4`, Linux kernel `7.0`, and production LVM volume-chain snapshots.

### 6.1 Proxmox Network Architecture (`vmbr0` vs VLAN-Aware `vmbr1`)

- **`vmbr0` (Management / WAN):** Bridged to your physical NIC solely for Proxmox Web UI (`:8006`), `OPNsense` WAN interface (for controlled updates), and SSH admin. **Zero vulnerable VMs ever connect to `vmbr0`.**
- **`vmbr1` (VLAN-Aware Isolated Lab Switch):** Created with `bridge-ports none` and `bridge-vlan-aware yes`. Assign VLAN tags `10` (Attacker), `20` (DMZ), `30` (AD), `40` (AI), and `99` (SOC) to each VM NIC while giving `OPNsense` trunk access across `vmbr1`.

Reference `/etc/network/interfaces` snippet for the Proxmox host (`vmbr1` isolated with zero physical port uplink):

```text
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 10 20 30 40 99
```

### 6.2 `OPNsense` Inter-VLAN Firewall and SPAN Rules

1. **WAN Interface:** Connects to `vmbr0` (DHCP/static on home router) with RFC1918 block/reject rules applied to inbound lab-to-LAN traffic.
2. **Inter-VLAN Rules:**
   - **Attacker (`10.10.10.0/24`):** Allow initiated TCP/UDP flows to `10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`, and HTTPS (`443`) to `Wazuh` Dashboard on `10.10.99.10`.
   - **Targets (`20/30/40`):** Allow ONLY syslog/agent traffic (`1514/1515` TCP) to `10.10.99.10` and intra-AD DNS/Kerberos/SMB inside `10.10.30.0/24`. Explicitly **BLOCK** all RFC1918 private destinations (`192.168.0.0/16`, `172.16.0.0/12`, and `10.0.0.0/8` outside permitted lab VLANs).
3. **IDS & SPAN Visibility:** Enable **`Suricata`** on `OPNsense` LAN/VLAN interfaces (IPS/IDS alert mode) and forward alerts to `Wazuh`.

| Priority | Source Subnet | Destination | Action | Operational Purpose |
|---|---|---|---|---|
| **1** | `10.10.20.0/24`, `30.0/24`, `40.0/24` | `192.168.0.0/16`, `172.16.0.0/12` | **BLOCK / LOG** | Guarantees vulnerable targets cannot touch home/corporate LAN |
| **2** | `10.10.20.0/24`, `30.0/24`, `40.0/24` | `10.10.99.10` (`1514`-`1515/tcp`) | **ALLOW** | Streams `Wazuh` + `Sysmon` + `auditd` telemetry to SOC |
| **3** | `10.10.10.0/24` (Attacker) | `10.10.20.0/24`, `30.0/24`, `40.0/24` | **ALLOW** | Authorized assessment traffic from `Kali` / `Exegol` |
| **4** | `10.10.10.0/24` (Attacker) | `10.10.99.10` (`443/tcp`) | **ALLOW** | Lets operator inspect Blue-Team alerts after every exploit |

### 6.3 Server 2025 AD + AD CS and Blue-Team SOC (`Wazuh 4.14+` + `Sysmon`)

1. **Enterprise AD Forest (`10.10.30.0/24`):** Deploy `GOAD` (`~16-20GB` RAM) and supplement with an evaluation **Windows Server 2025 Domain Controller + AD CS** member lab (`~4-6GB` RAM). Verify these 2027 baseline controls on the Server 2025 node prior to Phase 4:
   - Inbound and outbound **SMB Signing** required by default.
   - Domain Controller **LDAP Signing** enforced by default.
   - **Credential Guard (VBS)** + **LSA Protection (`RunAsPPL`)** enabled.
   - **Windows LAPS** configured for local administrator rotation and **`dMSA`** delegation objects tested safely.
2. **Local AI & Agentic Subnet (`10.10.40.0/24`):** Dedicated Ubuntu Server VM/LXC running `Ollama`, a local vector RAG app, and a deliberately vulnerable MCP server for Phase 5 `OWASP LLM 2025` and `Agentic 2026` testing (`promptfoo`, `garak`, `PyRIT`).
3. **Blue-Team SOC Subnet (`10.10.99.0/24`):** Deploy **`Wazuh 4.14+`** (`https://documentation.wazuh.com/`), featuring agent configuration hot reload (remote policy updates without dropping agent connections) and expanded IT Hygiene inventory tracking Windows services, Linux `systemd` units, and browser extensions:
   - Install **`Sysmon`** (`https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon`) with a community modular XML config (`sysmon-modular` / SwiftOnSecurity) on every Windows target.
   - Enable Windows Security **`Event ID 4688`** (Include command line in process creation events) and PowerShell **Script Block Logging (`Event ID 4104`)** via GPO.
   - Install `auditd` and the `Wazuh` agent on Linux DMZ and AI hosts so `execve`, `sudo`, and container runtime logs stream directly to `10.10.99.10`.
   - Enable `Wazuh` `suricata` log ingestion (`/var/log/suricata/eve.json` from `OPNsense` or SPAN sensor) so network IDS alerts correlate beside endpoint process trees.

| Telemetry Source | Host / Subnet | Key Artifacts Collected | Phase Where Used Most |
|---|---|---|---|
| **`Suricata` (`eve.json`)** | `OPNsense` SPAN / VLAN `99` | Port sweeps, `JA4` TLS anomalies, HTTP/2 smuggling probes | Phases 2, 3, and 4 |
| **Nginx / App Logs** | DMZ VLAN `20` | HTTP `401`/`403`/`500` bursts, BOLA probing, OAuth callback flows | Phase 3 |
| **`Sysmon` + Security Logs** | AD VLAN `30` | `Sysmon 1`/`3`/`10`/`11`/`22`, `4624`/`4688`/`4768`/`4769`/`5136`, `4104` | Phases 0, 1, and 4 |
| **`auditd` + `Wazuh` Agent** | DMZ `20` & AI `40` | `execve` syscalls, `/etc/shadow` reads, `systemd` changes, container escapes | Phases 0, 1, 4, and 5 |
| **AI / MCP Audit Logs** | AI VLAN `40` | Prompt inputs, RAG vector queries, MCP tool-call invocations & file access | Phase 5 |

```bash
# Example Linux DMZ / AI host auditd + Wazuh agent readiness check
sudo systemctl is-active auditd wazuh-agent
sudo auditctl -a always,exit -F arch=b64 -S execve -k proc_exec
sudo ss -tnp | grep -E "1514|1515" || true
```

### 6.4 Proxmox VE 9.3 Storage and Resource Sizing Guide

For smooth simultaneous execution on a `32GB`-`64GB` Proxmox VE `9.3` node:
- **CPU Overcommit:** Assigning `2` vCPUs per Windows/Linux lab VM works cleanly on an `8`-core / `16`-thread host (`~2:1` vCPU ratio).
- **Memory Allocation Strategy:** Disable aggressive KSM/ballooning during active Windows Server AD labs (`GOAD` + Server 2025 DC need deterministic RAM: `4GB` for Server 2025 DC, `2GB`-`3GB` per `GOAD` member, `8GB` for `Wazuh` Manager/Indexer, `4GB` for `OPNsense`, `4GB` for `Kali`/`Exegol`).
- **Storage & Snapshots:** Proxmox VE `9.3` supports production volume-chain snapshots on thick-provisioned LVM as well as native copy-on-write snapshots on **`ZFS 2.4`**. Use an NVMe SSD (`>= 500GB` free) because cloning and reverting multi-VM Windows AD snapshots on spinning HDDs causes multi-minute I/O stalls.

### 6.5 Windows Telemetry GPO & `Wazuh 4.14+` Baseline Checklist

Before taking your final `clean-base` snapshot on Tier 2 Windows VMs or Tier 3 Proxmox AD VMs, verify these exact logging policies so Phases 1, 4, and 5 produce complete Blue-Team evidence:

1. **Process Command-Line Auditing (`Event ID 4688`):**
   - GPO Path: `Computer Configuration -> Policies -> Administrative Templates -> System -> Audit Process Creation -> Include command line in process creation events` = **Enabled**.
   - Also enable `Audit Process Creation` (`Success`) under `Advanced Audit Policy Configuration -> Detailed Tracking`.
2. **PowerShell Script Block Logging (`Event ID 4104`):**
   - GPO Path: `Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Windows PowerShell -> Turn on PowerShell Script Block Logging` = **Enabled**.
3. **Sysmon High-Signal Rules (`Event IDs 1, 3, 7, 10, 11, 13, 22`):**
   - Deploy `Sysmon64.exe -accepteula -i sysmonconfig.xml` and verify `Microsoft-Windows-Sysmon/Operational` records process trees (`1`), outbound network connections (`3`), LSASS handle access (`10`), file writes (`11`), Registry persistence (`13`), and DNS queries (`22`).
4. **Wazuh `4.14+` Agent & Hot-Reload Readiness:**
   - Configure `<address>10.10.99.10</address>` in `ossec.conf`, enable centralized group configuration (`agent.conf`) for `Microsoft-Windows-Sysmon/Operational` and `Microsoft-Windows-PowerShell/Operational` channels, and verify the agent appears `Active` in the `Wazuh` Dashboard alongside its IT Hygiene service inventory.

```powershell
# Verify GPO-driven Process Command-Line Auditing and PowerShell Script Block Logging registry flags
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" -ErrorAction SilentlyContinue |
    Select-Object ProcessCreationIncludeCmdLine_Enabled
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -ErrorAction SilentlyContinue |
    Select-Object EnableScriptBlockLogging
```

### 6.6 Proxmox VE 9.3 Hypervisor Host Hardening

Protect the underlying Proxmox hypervisor itself from lateral movement out of any compromised VM:
- **Restrict `:8006` & SSH (`22`) Access:** Enable the Proxmox Datacenter Firewall and allow management access (`8006`, `22`) strictly from your trusted admin workstation IP on `vmbr0`, never from any lab VLAN (`10`, `20`, `30`, `40`).
- **Disable Password SSH & Enable MFA:** Enforce SSH key-only authentication on the Proxmox host and enable TOTP two-factor authentication on the `root@pam` Web UI account.
- **No Shared Clipboard / Host Passthrough:** Keep QEMU Guest Agent limited to shutdown/snapshot freeze commands rather than mounting host directories into vulnerable target VMs.

---

## 7. Lab Isolation, Telemetry and Snapshot Verification

Execute these verification checks inside your lab after provisioning any tier (especially for `Gate G2`).

### 7.1 Linux / Container Isolation & Reachability Check (Bash)

```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET_IP="${1:-127.0.0.1}"
TARGET_PORT="${2:-3000}"
HOME_LAN_GATEWAY="${3:-192.168.1.1}"

echo "[*] 1. Verifying authorized target reachability (${TARGET_IP}:${TARGET_PORT})..."
if timeout 3 bash -c "cat </dev/null >/dev/tcp/${TARGET_IP}/${TARGET_PORT}" 2>/dev/null; then
    echo "[+] Target reachable as expected."
else
    echo "[!] Target unreachable. Verify container/VM status and firewall rules." >&2
    exit 1
fi

echo "[*] 2. Verifying Docker bridge isolation (if Docker is active)..."
if command -v docker >/dev/null 2>&1; then
    docker network ls --format "table {{.Name}}\t{{.Driver}}\t{{.Internal}}"
fi

echo "[*] 3. Negative test reminder: run from inside a TARGET VM/container to confirm home LAN is blocked:"
echo "    timeout 2 ping -c 1 ${HOME_LAN_GATEWAY}  # Must FAIL / timeout inside target VLAN"
```

### 7.2 Windows `Sysmon`, `Event ID 4104`, and `Wazuh` Agent Check (PowerShell)

Run on each Windows lab VM inside VLAN `30` (or Tier 2 `GOAD-Light` VM) to prove telemetry is live before offensive testing:

```powershell
# Verify Sysmon64, Wazuh agent, and Event Log channels on Windows lab targets
$services = @('Sysmon64', 'WazuhSvc', 'EventLog')
foreach ($svc in $services) {
    $obj = Get-Service -Name $svc -ErrorAction SilentlyContinue
    if ($null -eq $obj) {
        Write-Warning "Service '$svc' not installed on this host."
    } else {
        Write-Output ("{0,-12} : {1}" -f $obj.Name, $obj.Status)
    }
}

# Confirm Sysmon Event ID 1 and PowerShell Script Block Logging (Event ID 4104) have recent records
$sysmonCount = (Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 1 } -MaxEvents 5 -ErrorAction SilentlyContinue).Count
$psCount = (Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-PowerShell/Operational'; Id = 4104 } -MaxEvents 5 -ErrorAction SilentlyContinue).Count
Write-Output "Recent Sysmon ID 1 events: $sysmonCount | Recent PowerShell ID 4104 events: $psCount"
```

### 7.3 Snapshot Creation and Revert Discipline (`Proxmox` / `UTM` / `VMware`)

```bash
# Proxmox VE CLI example: snapshot a clean baseline VM (ID 301) and rollback after an AD test
qm snapshot 301 clean-base --description "Clean Win2025 DC with Sysmon and Wazuh agent"
qm listsnapshot 301

# Revert cleanly after completing an offensive lab module:
# qm rollback 301 clean-base
```

On `VMware`, `VirtualBox`, or `UTM`, take an identical `clean-base` snapshot in the GUI prior to each lab session and store custom playbooks/wordlists outside the VM (in a host sync folder or private Git repo) so snapshot reverts never wipe your notes.

### 7.5 End-to-End Telemetry Smoke Test (Attack -> Log -> Alert)

Before declaring your lab ready for Phases 3-5, run a harmless synthetic trigger from your Attacker box (`10.10.10.0/24` or local shell) and confirm it appears in your telemetry pipeline within 60 seconds:

1. **Network / `Suricata` Check:** Run a single `curl -A "LabSmokeTest/1.0" http://127.0.0.1:3000/` (or DMZ VLAN `10.10.20.10`) and confirm an HTTP access log entry (and `Suricata` HTTP event on Tier 3).
2. **Linux `auditd` Check:** Run `cat /etc/passwd >/dev/null` or `id` on a Linux target VM and confirm `ausearch -k proc_exec -i | tail -n 10` captures the exact `execve` command line.
3. **Windows `Sysmon` + `4104` Check:** Run `whoami /all` and `Get-Service Sysmon64` inside a Windows PowerShell prompt, then confirm **Sysmon Event ID `1`** (`whoami.exe` child of `powershell.exe`) and **PowerShell Event ID `4104`** appear in Event Viewer and the `Wazuh 4.14+` Dashboard.

```bash
# Quick Linux DMZ/AI container & auditd telemetry smoke-test check
id >/dev/null
if command -v ausearch >/dev/null 2>&1; then
    sudo ausearch -k proc_exec -i 2>/dev/null | tail -n 15 || true
fi
```

### 7.6 Backup and Lab Rebuild Hygiene

Store all lab Infrastructure-as-Code files (`compose.dmz.yml`, `compose.ai-lab.yml`, `sysmonconfig.xml`, `OPNsense` XML config backups, and `GOAD` inventory overrides) inside a dedicated private configuration repository. Never store VM disk images (`*.vmdk`, `*.qcow2`), `Wazuh` certificates, or lab credentials inside Git. Keep an encrypted external backup of custom Obsidian playbooks and lab build scripts so wiping and rebuilding a corrupted lab takes under 30 minutes.

### 7.4 Cross-Tier `Gate G2` Verification Checklist

Use this checklist to verify your modular lab profile satisfies `Gate G2` in [Phase 2](../phases/phase-2-methodology-and-recon.md) before starting Phase 3:

| Verification Item | Tier 1 (8GB / ARM64) | Tier 2 (16GB Modular) | Tier 3 (32-64GB+ Proxmox) |
|---|---|---|---|
| **Host Isolation** | Containers bound to `127.0.0.1` + `internal: true` bridge | Host-Only / `internal: true` bridge (`127.0.0.1` bindings) | `vmbr1` VLAN-aware bridge + `OPNsense` RFC1918 block |
| **Negative Route Test** | `docker network inspect` confirms `Internal: true` | Target container/VM cannot ping physical LAN router | VLAN `20`/`30`/`40` ping to home LAN router fails |
| **Snapshot / Reset Proof** | Container `--rm` / fresh volume reset verified | `clean-base` VM snapshot + `docker compose down` | `qm snapshot` + `qm rollback` verified on target VM |
| **Telemetry Readiness** | Local `tshark` / container stdout logs captured | Windows `Sysmon` / local HTTP logs inspected | `Wazuh 4.14+` Dashboard shows live agent + `Sysmon` events |

---

## 8. Common Lab Engineering Mistakes

1. **Bridging Vulnerable Targets onto Home or Office Wi-Fi:** Attaching `OWASP Juice Shop`, `crAPI`, or `GOAD` to a Bridged adapter exposes deliberately broken services to every device on the physical network. Always isolate behind `127.0.0.1`, `internal: true` bridges, or non-routed VLANs.
2. **Omitting Negative Isolation Tests:** Assuming `OPNsense` blocks target-to-LAN traffic without actually running a negative `ping` or TCP test from inside VLAN `20`/`30` toward your physical router leaves hidden routing leaks undetected.
3. **Running Full 5-VM `GOAD` + `Wazuh` Simultaneously on 16GB RAM:** Overcommitting RAM causes severe disk thrashing and corrupted AD replication. Use Tier 2 modular profiles (`Profile A` OR `GOAD-Light` OR `Profile C`) one at a time.
4. **Attempting `x86_64` Windows Server Emulation on Apple Silicon M-Series:** Software-emulating multi-DC Windows Server under QEMU on ARM64 stalls beginners for days. Run native ARM64 containers locally and use cloud/TryHackMe/HTB labs for Windows AD.
5. **Deploying `Wazuh` Without `Sysmon` or Command-Line Auditing:** Default Windows logs miss parent-child process trees (`Sysmon 1`), network-to-binary mappings (`Sysmon 3`), and PowerShell `4104` deobfuscated blocks. Configure `Sysmon` + GPO audit policies before starting Phase 4.
6. **Mounting Host Home Directories Into Test MCP Servers:** Binding `~/.ssh`, `~/.aws`, or host codebases into an intentionally vulnerable Phase 5 MCP server creates real host compromise risk during prompt-injection tests.

### Quick Troubleshooting Reference

| Symptom | Most Likely Cause | Exact Fix |
|---|---|---|
| **Target VM cannot reach Attacker VM across VLANs** | Missing `OPNsense` pass rule on VLAN interface or host firewall blocking ICMP/TCP | Inspect `OPNsense` Firewall Log (`Live View`) and add allow rule from `10.10.10.0/24` |
| **`Wazuh` agent stays `Disconnected`** | Ports `1514`/`1515` TCP blocked between target VLAN and `10.10.99.10` | Allow `1514`-`1515/tcp` from target VLAN to SOC IP and verify `ss -tnp` on agent |
| **Docker container exposes service to physical Wi-Fi** | Port published as `3000:3000` (`0.0.0.0`) instead of `127.0.0.1:3000:3000` | Always prefix port mappings with `127.0.0.1:` in `compose.*.yml` |
| **Apple Silicon UTM VM feels sluggish** | Created as QEMU `x86_64` emulation instead of `Apple Virtualization` `ARM64` | Recreate VM using `Apple Virtualization` + native `ARM64` Linux ISO |

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Phase 0: Foundations](../phases/phase-0-foundations-and-internals.md) | [Phase 2: Methodology and Recon](../phases/phase-2-methodology-and-recon.md) | [Study Schedule](study-schedule.md)
