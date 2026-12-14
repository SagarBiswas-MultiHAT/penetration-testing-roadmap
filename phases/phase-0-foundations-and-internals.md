# Phase 0: Foundations, Networking, Crypto and OS Internals

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md) | [Next: Phase 1 - Offensive Programming](phase-1-offensive-programming.md)

> **Phase 0 Summary:** **Gate `G0`** | **Budget:** Weeks 1-5 (`~125h` at `25h/week`; see [Study Schedule](../guides/study-schedule.md)) | **Prerequisites:** None (Day-1 entry point) | **Target Hardware:** Tier 1+ (`8GB` Budget / Apple Silicon ARM64 or higher)

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. OPSEC and Blue-Team Detection Awareness](#6-opsec-and-blue-team-detection-awareness)
- [7. Gatekeeper Capstone Project (Gate G0)](#7-gatekeeper-capstone-project-gate-g0)
- [8. Common Beginner Pitfalls](#8-common-beginner-pitfalls)

---

## 1. Mental Model and Why It Matters

Beginners who jump straight into vulnerability scanners or exploit frameworks hit a wall the moment a target behaves unexpectedly. Every real vulnerability is a violated assumption in one of three foundational layers: how packets traverse networks and parsers, how cryptographic primitives bind trust and confidentiality, or how an operating system kernel loads binaries and enforces identity, memory, and access control.

Phase 0 builds the exact mental model that lets you read raw wire bytes, audit modern post-quantum cryptographic posture, and dissect Linux and Windows kernel boundaries without guessing.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_1_Mental_Model_and_Why_It_Matters.png" alt="Mental Model and Why It Matters" width="800"/>

</td></tr></table>
</div>

### Exit Outcomes Before Phase 1

By the end of Phase 0, you should be able to:
- Stand up an isolated Day-1 workstation and prove with negative route tests that lab traffic cannot reach your home or corporate LAN.
- Read hexadecimal, bitmasks, Little-Endian vs Big-Endian byte order, transport encodings, and CLI streams (`stdin`/`stdout`/`stderr`, exit codes) fluently.
- Dissect IPv4/IPv6 dual-stack traffic, NAT/stateful firewall behavior, TCP/UDP, DNS (`SVCB`/`HTTPS` and `DNSSEC`), HTTP/1.1-3, and TLS 1.3 (`RFC 9846` / `RFC 9849` / `RFC 10024`) in `tshark` and Wireshark.
- Verify X.509v3 certificate chains, TLS 1.3 forward secrecy, and NIST Post-Quantum Cryptography (`FIPS 203`/`204`/`205`) hybrid handshakes (`X25519MLKEM768` per `RFC 10024`), and test endpoints for classical downgrade behavior.
- Inspect `ELF` and `PE32+` binary metadata, Linux permissions, SUID/SGID, capabilities, LSMs (`SELinux`/`AppArmor`), `systemd`, `/proc`, and namespaces alongside Windows tokens, `MIC`, NTFS `DACL`/`SACL`, Registry, Services, `DPAPI`/`SAM`/`NTDS.dit`/`LSASS`, and `auditd`/`eBPF`/`Sysmon` telemetry.

### Day-1 Safe Starter Workstation Setup

Before running any security tool or capturing packets, establish operational hygiene on your host and lab environment:

1. **Host/Guest Network Isolation:** Configure virtual machines on an **Isolated Host-Only** or **NAT Network** dedicated to lab work, and bind lab containers strictly to `127.0.0.1` inside `--internal` Docker bridges. Never attach a deliberately vulnerable lab target in **Bridged** mode onto home, campus, or corporate Wi-Fi.
2. **Negative Isolation Verification:** After provisioning a lab subnet or container bridge, verify from inside the target environment that pings or TCP probes toward your physical LAN gateway fail (`timeout 2 ping -c 1` times out).
3. **Snapshot Discipline:** Take a clean baseline VM snapshot (`clean-base`) immediately after OS installation and updates. Always revert to a known-good snapshot after noisy or destructive experiments.
4. **SSH Hardening (`OpenSSH 10+`):** Use Ed25519 keys (`ssh-keygen -t ed25519`) rather than passwords on lab jump boxes, enforce strict permissions (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`), and confirm modern hybrid key exchange (`mlkem768x25519-sha256`).
5. **Terminal Persistence (`tmux`), Git Hygiene, and Obsidian Vaults:** Run multi-step terminal work inside `tmux`, keep a strict `.gitignore` excluding `*.pcap`, `*.pcapng`, `*.key`, `*.pem`, `.env`, and loot directories, and organize an Obsidian vault into `01-Networking`, `02-Crypto-PQC`, `03-Linux-Internals`, `04-Windows-Internals`, and `05-Captures`.

### 8GB Budget and Apple Silicon ARM64 Survival Path

You do not need a 64GB workstation to pass Phase 0 or Year 1 labs. If you are starting on constrained hardware, use this validated survival path prior to scaling up in the [Home Lab Blueprint](../guides/home-lab-blueprint.md):

| Hardware Profile | Recommended Day-1 Runtime | Avoid on This Hardware | How to Run Phase 0 Cleanly |
|---|---|---|---|
| **8GB x86_64 Laptop (Windows/Linux)** | Headless Debian/Ubuntu or `Exegol` CLI container (`Docker`/`Podman`), or a single `2GB`-`3GB` RAM headless Linux VM | Heavy Kali GNOME/XFCE desktop VMs alongside a browser with 30 tabs; local Windows Server AD VMs | Run `tshark`, `openssl`, `ip`/`ss`, `readelf`, and `python3` in a minimal CLI container or WSL2/headless VM; use browser-based platforms (OverTheWire, CryptoHack, SadServers, TryHackMe) for target OS drills. |
| **Apple Silicon ARM64 Mac (M1/M2/M3/M4)** | Native ARM64 Debian/Ubuntu/Kali VMs via **UTM** (`Apple Virtualization.framework`) or **OrbStack** / **Colima** (`--platform linux/arm64`) | Emulating `x86_64` Windows Server ISOs via slow QEMU software translation; heavy Rosetta `x86_64` containers | Native ARM64 Linux boots fast at near-bare-metal speed with `2GB`-`4GB` RAM. Use native macOS `Wireshark` for GUI PCAP inspection and defer `x86_64` Windows AD labs to cloud/TryHackMe rooms or Tier 2 hardware in [Home Lab Blueprint](../guides/home-lab-blueprint.md). |

---

## 2. Core Internals and Theory

### 2.1 Data Representation, Byte Order and CLI Streams (Day-1 Zero Baseline)

Every packet capture, permission mask, and memory dump reduces to binary numbers, byte ordering, and text encodings. Mastering these primitives once eliminates confusion across every phase that follows.

1. **Bits, Bytes, Hexadecimal, and Octal:**
   - One byte equals `8` bits (`0`-`255` unsigned) and is written cleanly as two hexadecimal digits (`0x00`-`0xFF`, where each hex nibble represents `4` bits).
   - Octal (`0`-`7`) represents `3`-bit groups, which maps directly to Linux `rwx` permission triplets (`r=4`, `w=2`, `x=1`, so `04755` means SUID bit `4` plus `rwxr-xr-x`).
2. **Bitwise Operations (`AND`, `OR`, `XOR`):**
   - **`AND` (`&`):** Extracts bits or applies IPv4/IPv6 subnet masks (`10.10.20.45 & 255.255.255.0 = 10.10.20.0`).
   - **`OR` (`|`):** Combines permission or capability flags into a single bitmask.
   - **`XOR` (`^`):** Flips bits and is self-inverse (`A ^ K ^ K = A`). Because stream ciphers and AEAD modes (`AES-GCM`, `ChaCha20`) XOR plaintext against a keystream derived from `(key, nonce)`, reusing a nonce lets an attacker XOR two ciphertexts (`C1 ^ C2 = P1 ^ P2`) to cancel the keystream completely.
3. **Byte Order (Endianness):**
   - **Big-Endian (Network Byte Order):** Places the **most significant byte first** at the lowest address/offset. Multi-byte integers in IPv4, IPv6, TCP, UDP, DNS, and TLS wire headers are Big-Endian (for example, TCP port `443` = `0x01BB` appears on the wire as `01 bb`).
   - **Little-Endian (Host Byte Order on `x86_64` and `ARM64`):** Places the **least significant byte first** in memory. A `32`-bit value `0x12345678` sits in process memory as `78 56 34 12`, which is essential when inspecting `/proc` memory, `ELF`/`PE` headers, or stack frames in Phase 1 and Track C.
4. **Transport Encodings vs Cryptography:**

| Representation | Alphabet / Structure | Purpose | Confidentiality Provided |
|---|---|---|---|
| **`ASCII` / `UTF-8`** | `7`-bit / variable `1`-`4` byte Unicode codepoints | Human-readable text across protocols and JSON/HTTP | **None** (plaintext encoding) |
| **Hexadecimal (`Base16`)** | `0`-`9`, `a`-`f` (`2` chars per byte) | Displaying raw hashes, wire bytes, and shellcode | **None** |
| **URL Percent-Encoding** | `%XX` hex escape for reserved URI bytes (`/` -> `%2F`) | Safe transport inside URLs and query strings | **None** (often bypasses naive regex filters if decoded twice) |
| **`Base64` / `Base64URL`** | `6`-bit chunks mapped to `64` ASCII chars (+ `=` padding) | Packing binary blobs into JSON, JWTs, or HTTP headers | **None** (100% reversible without any key) |

5. **CLI Standard Streams and Exit Statuses:** Every Linux and Windows CLI process opens three standard streams: **`stdin` (`0`)**, **`stdout` (`1`)** for normal output, and **`stderr` (`2`)** for errors/diagnostics. Redirecting `2>/dev/null` silences permission-denied noise without hiding valid `stdout` findings, while exit status **`0`** denotes success and **`1`-`255`** denotes failure (checked via `$?` in Bash or `$LASTEXITCODE` / `$?` in PowerShell).

---

### 2.2 Core Networking, Dual-Stack IPv6 and Modern Web Transport

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_2_Core_Networking_Dual-Stack_IPv6_and_Modern_Web_Transport.png" alt="Core Networking, Dual-Stack IPv6 and Modern Web Transport" width="600"/>

</td></tr></table>
</div>

#### Encapsulation, IPv4 CIDR, Routing, ARP, and ICMP
Data moves down the TCP/IP stack via encapsulation: Application payload -> Transport segment/datagram (`TCP`/`UDP` ports) -> Internet packet (`IPv4`/`IPv6` addresses) -> Link frame (Ethernet `MAC` addresses).
- **IPv4 CIDR and Subnetting:** An IPv4 address is 32 bits split into a network prefix and a host suffix by a subnet mask:
  - `/24` (`255.255.255.0`): `8` host bits (`256` total, `254` usable hosts; e.g., `10.10.20.0/24` has network `10.10.20.0`, usable `10.10.20.1`-`10.10.20.254`, broadcast `10.10.20.255`).
  - `/25` (`255.255.255.128`): `7` host bits (`128` total, `126` usable).
  - `/26` (`255.255.255.192`): `6` host bits (`64` total, `62` usable).
  - `/28` (`255.255.255.240`): `4` host bits (`16` total, `14` usable; common for DMZ or segmented lab subnets).
  - `/30` (`255.255.255.252`): `2` host bits (`4` total, `2` usable; point-to-point router links).
- **Longest-Prefix Match Routing:** Routers select the most specific matching route (`/28` beats `/24` beats `0.0.0.0/0` default gateway). At every router hop, **Layer 2 source/destination MAC addresses are rewritten**, whereas **Layer 3 source/destination IP addresses remain constant** (unless translated by NAT) and `TTL` / `Hop Limit` decrements by `1` to prevent routing loops.
- **ARP (Address Resolution Protocol):** Maps an IPv4 address on a local Layer 2 broadcast domain to a hardware MAC address (`Who has 10.10.10.1? Tell 10.10.10.50`). Because ARP has no built-in authentication, local network spoofing works whenever Dynamic ARP Inspection (DAI) is absent.
- **ICMP:** Carries control diagnostics (`Echo Request`/`Reply` Type `8`/`0`, `Destination Unreachable` Type `3`, `Time Exceeded` Type `11`), driving `ping`, `traceroute`, and Path MTU Discovery (`DF` bit + Type `3` Code `4` Fragmentation Needed).

#### Stateful Firewalls, `conntrack`, and NAT (`SNAT` / `DNAT`)
- **5-Tuple Connection Tracking:** Stateful firewalls track flows using `(protocol, src_ip, src_port, dst_ip, dst_port)` in a state table (`conntrack` on Linux). Return packets matching an `ESTABLISHED` outbound flow are automatically allowed back in.
- **`SNAT` vs `DNAT`:** Outbound **Source NAT (`SNAT` / Masquerade)** rewrites private RFC1918 source IPs (`10.x`, `172.16.x`, `192.168.x`) to a public gateway IP and maps ephemeral ports. Inbound **Destination NAT (`DNAT` / Port Forwarding)** exposes a specific internal port externally. This asymmetry explains why outbound **reverse connections** traverse NAT firewalls cleanly while inbound **bind listeners** fail unless `DNAT` is explicitly configured.
- **`DROP` vs `REJECT`:** A `DROP` rule discards packets silently, forcing the sender's TCP stack to retransmit `SYN`s until timeout; a `REJECT` rule actively replies with `TCP RST` or `ICMP Type 3 Code 13` (Administratively Prohibited), making firewall presence immediately distinguishable in `tshark`.

#### IPv6 Dual-Stack and Neighbor Discovery (`NDP`) Reality
Modern Linux, Windows, macOS, and cloud stacks run **dual-stack IPv4 + IPv6** by default:
- **128-Bit Address Ranges:** Written as eight `16`-bit hex groups with `::` zero compression (`::1` loopback, `fe80::/10` non-routable link-local present on every IPv6-enabled NIC, `fc00::/7` Unique Local Addresses, and `2000::/3` Global Unicast).
- **NDP Replaces ARP:** IPv6 drops broadcast ARP in favor of multicast **Neighbor Discovery Protocol (`NDP`)** inside `ICMPv6` (Router Solicitation/Advertisement Types `133`/`134`, Neighbor Solicitation/Advertisement Types `135`/`136`), alongside Stateless Address Autoconfiguration (`SLAAC`).
- **Dual-Stack Security Blind Spot:** Administrators frequently lock down IPv4 firewall rules or bind services carefully on IPv4 while leaving dual-stack `[::]:port` sockets or IPv6 `nftables`/`ip6tables` rules wide open.

#### TCP State Machine, MTU/MSS, and Stateless UDP
TCP guarantees ordered, reliable byte streams using a three-way handshake (`SYN` -> `SYN-ACK` -> `ACK`) and four-way teardown (`FIN`/`ACK` or abrupt `RST`).
- **Critical TCP Header Flags:** `SYN` (synchronize initial sequence numbers), `ACK` (acknowledge received byte offset), `FIN` (graceful half-close), `RST` (immediate abort; closed port response to `SYN`), `PSH` (flush buffer to application immediately), `URG` (urgent pointer).

| TCP State | Meaning on Endpoint | Why It Matters During Assessment |
|---|---|---|
| **`SYN_SENT`** | Client sent `SYN`, waiting for `SYN-ACK` | Prolonged `SYN_SENT` with retries indicates packet filtering/firewall drop rather than a closed port (`RST`). |
| **`SYN_RECV`** | Server received `SYN`, sent `SYN-ACK`, awaiting `ACK` | Half-open backlog queue (`net.ipv4.tcp_max_syn_backlog`); targeted by SYN floods. |
| **`ESTABLISHED`** | Three-way handshake complete; data flows | Active socket visible in `ss -tnp`; check remote peer IP/port for unexpected reverse shells or tunnels. |
| **`FIN_WAIT_1` / `FIN_WAIT_2`** | Local endpoint initiated graceful close | Waiting for peer `FIN`; incomplete HTTP/TLS closures linger here briefly. |
| **`TIME_WAIT`** | Local side sent final `ACK`; waiting `2 * MSL` (~60s) | High `TIME_WAIT` count occurs during high-rate port/web scanning; prevents stale packet collision. |
| **`CLOSE_WAIT`** | Peer closed socket (`FIN`), local process has not called `close()` | Indicates socket leaks in buggy custom services or long-lived proxy pools. |

- **MTU vs MSS:** Default Ethernet `MTU` is `1500` bytes. Subtracting `20` bytes IPv4 + `20` bytes TCP yields `1460` bytes `MSS` (or `1440` bytes over `40`-byte IPv6 headers). WireGuard/VPN encapsulation drops path MTU (`1380`-`1420`), causing Path MTU black holes that stall multi-packet TLS `ClientHello` handshakes if `ICMP` Fragmentation Needed packets are filtered.
- **Stateless UDP Framing:** UDP uses a minimal `8`-byte header with zero handshake or delivery guarantees (driving DNS, DHCP, SNMP, WireGuard, and `QUIC`). A closed UDP port returns `ICMP Type 3 Code 3` (`Port Unreachable`), whereas an open *or* firewall-dropped UDP port emits nothing unless the upper-layer protocol responds, explaining why UDP scanning is slower and why unauthenticated UDP services risk source-spoofed amplification.

#### DNS Architecture, `SVCB`/`HTTPS`, and Split-Horizon
DNS translates human names into records via recursive resolvers walking Root -> TLD -> Authoritative nameservers:
- **Core Record Types:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `PTR` (reverse IP-to-name lookup), `MX` (mail exchanger), `TXT` (SPF, DKIM, domain verification tokens), `NS` (authoritative nameservers), `SOA` (zone serial and admin metadata), `SRV` (service discovery such as `_ldap._tcp` and `_kerberos._tcp` in Active Directory), `CAA` (restricts authorized CAs), and **`SVCB`/`HTTPS` (Types `64`/`65` per `RFC 9460` and `RFC 9848`)** advertising `alpn="h3,h2"` and `ech` public keys before the first TCP/QUIC packet leaves the client.
- **DNSSEC and Split-Horizon:** `DNSSEC` uses `DNSKEY`, `RRSIG`, and `DS` records to prove zone authenticity and integrity (it does *not* encrypt queries). **Split-Horizon DNS** serves internal RFC1918 records (`10.x`) only to internal resolvers while returning public edge IPs externally.
- **Encrypted DNS Transports:** `DoT` (`853/tcp`), `DoH` (`443/tcp`), and `DoQ` (`853/udp`) encrypt client-to-resolver lookups, shifting visibility away from passive LAN sniffers to endpoint and resolver logs.

#### HTTP/1.1 vs HTTP/2 vs HTTP/3 (`QUIC`) and Stateful Web Mechanics
| Protocol | Transport | Multiplexing & Framing | Security Implications for Pentesters |
|---|---|---|---|
| **`HTTP/1.1`** | TCP (plaintext or TLS) | Text headers; one active request per TCP connection unless pipelined (head-of-line blocking) | Ambiguities between `Content-Length` and `Transfer-Encoding: chunked` enable request smuggling across proxies. |
| **`HTTP/2`** | TCP + TLS (`ALPN: h2`) | Binary frames (`HEADERS`, `DATA`, `SETTINGS`), HPACK compression, multiplexed streams over one connection | Downgrading `HTTP/2` frontend connections to `HTTP/1.1` backends enables `H2.CL` / `H2.TE` smuggling and single-packet race attacks (Phase 3). |
| **`HTTP/3`** | **`QUIC` over UDP/443** | Built-in TLS 1.3 handshake inside QUIC, independent stream recovery, connection IDs survive IP changes | TCP-only proxies or `tcpdump` filters watching `tcp port 443` miss `HTTP/3` completely unless `udp port 443` or `Alt-Svc`/`HTTPS` DNS records are checked. |

- **HTTP Request/Response Anatomy & State:** Every HTTP exchange pairs a method (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`), target path, headers (`Host` in HTTP/1.1 or `:authority` in HTTP/2-3 for virtual-host routing; hop-by-hop headers like `Connection` vs end-to-end headers), and a status code (`2xx` success, `3xx` redirect, `4xx` client/auth error, `5xx` server fault). Because HTTP itself is stateless, applications persist sessions via `Authorization: Bearer ...` headers or `Set-Cookie` attributes (`HttpOnly` blocks JS `document.cookie` reads, `Secure` requires HTTPS, and `SameSite=Lax/Strict/None` governs cross-site cookie attachment), while browsers enforce isolation across the **`(scheme, host, port)` Same-Origin Policy** tuple.

#### TLS 1.3 (`RFC 9846`), `ECH` (`RFC 9849`), `mTLS`, and `0-RTT`
In July 2026, **`RFC 9846`** updated and obsoleted `RFC 8446` as the core specification for TLS 1.3 (`https://www.rfc-editor.org/rfc/rfc9846`), formally prohibiting implementations from negotiating legacy TLS 1.0 and TLS 1.1:
1. **`ClientHello` and `ECH` (`RFC 9849`):** Sends `supported_versions` (`0x0304`), AEAD cipher suites, `ALPN` (`h2`, `http/1.1`), `supported_groups`, and `key_share` upfront for `1-RTT` setup. Historically, `SNI` traveled in cleartext; **`RFC 9849` (Encrypted Client Hello)** pairs with DNS `HTTPS` (`RFC 9848`) keys to wrap the real `ClientHelloInner` inside an encrypted extension while exposing only a public CDN/shared `ClientHelloOuter` on the wire.
2. **`ServerHello` + Encrypted Extensions:** Server selects cipher and key exchange group, returns its `key_share`, derives handshake keys immediately via `HKDF`, and encrypts `EncryptedExtensions`, `Certificate`, `CertificateVerify`, and `Finished`.
3. **Mandatory Forward Secrecy & `mTLS`:** Static RSA key exchange and weak CBC/RC4/SHA-1 ciphers are gone; every connection uses ephemeral key agreement plus AEAD (`TLS_AES_256_GCM_SHA384`, `TLS_AES_128_GCM_SHA256`, `TLS_CHACHA20_POLY1305_SHA256`). In **Mutual TLS (`mTLS`)**, the server sends `CertificateRequest` so the client must also present an X.509 certificate (`clientAuth` EKU) and sign a `CertificateVerify` proof.
4. **`0-RTT` (`early_data`) Replay Caveat:** Session resumption with `early_data` sends application bytes inside the first flight *before* server handshake verification completes, creating **replay vulnerability** if enabled on non-idempotent API endpoints (e.g., payments or password resets).

---

### 2.3 Practical Cryptography, PKI/X.509 and Post-Quantum Cryptography (PQC)

#### Cryptographic Primitive and Failure-Mode Matrix
| Primitive Family | Standard 2027 Algorithms | Primary Security Function | Classic Implementation Failure Mode |
|---|---|---|---|
| **Cryptographic Hash** | `SHA-256`, `SHA-3`, `BLAKE3` | Fixed-size integrity digest (one-way, collision-resistant) | Using raw unsalted digests for passwords or naive `H(key \|\| msg)` length extension |
| **MAC** | `HMAC-SHA256`, `Poly1305` | Keyed message integrity and authenticity | Non-constant-time tag comparison leaking bytes via timing side channels |
| **Password KDF / Protocol KDF** | `Argon2id`, `scrypt`, `bcrypt` / `HKDF` | Salted, memory-hard password hashing / key expansion | Weak iteration counts, missing per-user salts, or fast `SHA-256` directly on passwords |
| **Symmetric AEAD** | `AES-256-GCM`, `ChaCha20-Poly1305` | Authenticated confidentiality + integrity with one key | **Nonce/IV reuse** with the same key (leaks plaintext XOR and breaks tag integrity); ECB or unauthenticated CBC padding oracles |
| **Key Agreement / KEM** | `X25519`, `ML-KEM-768`, `X25519MLKEM768` | Establishing shared ephemeral session secrets | Static RSA/DH keys lacking Forward Secrecy or silent downgrade to classical-only suites |
| **Digital Signatures** | `Ed25519`, `ECDSA`, `RSA-PSS`, `ML-DSA`, `SLH-DSA` | Proving identity and code/certificate authenticity | Reusing or biasing an `ECDSA` signing nonce `k` (directly exposes the private signing key) |
| **`CSPRNG`** | `/dev/urandom`, `getrandom()`, `BCryptGenRandom` | Generating unpredictable keys, nonces, and session tokens | Using non-cryptographic `PRNG`s (`rand()`, `Math.random()`, timestamp seeds) |

#### PKI and X.509v3 Trust Chains
An X.509v3 certificate binds a public key to identities inside the **Subject Alternative Name (`SAN`)** extension (modern clients ignore Common Name `CN` when `SAN` is missing):
- **Validation Rules:** Clients walk cryptographic signatures up to a trusted Root CA store (`Root CA -> Intermediate CA -> Leaf`), verify validity timestamps (`Not Before` / `Not After`), check `Basic Constraints` (`CA:TRUE` permitted only on CAs), verify `Key Usage` and `Extended Key Usage` (`serverAuth` vs `clientAuth`), and check revocation via `CRL` or `OCSP Stapling`.
- **Certificate Transparency (CT):** Public CAs log issued certificates to append-only CT logs, enabling defenders and Phase 2 recon operators to enumerate subdomains passively.
- **Certificate Pinning:** Hardcodes a leaf or intermediate SPKI SHA-256 hash inside desktop/mobile clients to reject intercepting proxies during testing (revisited with `Frida` in Track E).

#### NIST Post-Quantum Cryptography and Hybrid Standards (`2026-2027`)
Classical asymmetric math (`RSA`, `ECDSA`, `ECDH`, `X25519`) falls to a cryptographically relevant quantum computer running Shor's algorithm. Even before such hardware exists, adversaries perform **Harvest-Now-Decrypt-Later (HNDL)** collection: recording encrypted TLS and VPN sessions today to decrypt years later. Under **`NIST IR 8547`**, classical public-key algorithms are scheduled for federal deprecation after `2030` and disallowance by `2035`.

To defeat HNDL now, NIST published its core PQC standards (`https://csrc.nist.gov/projects/post-quantum-cryptography`) alongside mathematical-diversity backups (`FIPS 206 FN-DSA` Falcon draft and code-based `HQC` KEM selection):

| Standard | Algorithm Family | Security Function | Practical Wire / Size Impact |
|---|---|---|---|
| **`FIPS 203`** | **`ML-KEM`** (Module-Lattice KEM; `512` / `768` / `1024`) | Key establishment / encapsulation (from CRYSTALS-Kyber) | `ML-KEM-768` public key is `1,184` bytes and ciphertext is `1,088` bytes (vs `32` bytes for `X25519`). |
| **`FIPS 204`** | **`ML-DSA`** (Module-Lattice Digital Signatures; `44` / `65` / `87`) | Authentication & code/certificate signing (from CRYSTALS-Dilithium) | Larger signatures (`2,420`-`4,627` bytes) and public keys (`1,312`-`2,592` bytes) expand X.509 chains. |
| **`FIPS 205`** | **`SLH-DSA`** (Stateless Hash-Based Signatures) | Conservative hash-only signature fallback (from SPHINCS+) | Minimal math assumptions (hash preimage/collision resistance only), larger signatures (`~8 KB`-`49 KB`). |

**Why Hybrid Key Agreement (`RFC 10024` and `OpenSSH 10+`) Defeats HNDL Today:**
Pairing classical `X25519` with post-quantum `ML-KEM-768` inside `HKDF` guarantees the session secret remains safe as long as *either* primitive holds. Even while X.509 leaf certificates continue using classical `ECDSA`/`RSA` signatures during the multi-year PKI migration, hybrid key exchange blocks passive HNDL decryption immediately (a future quantum computer cannot retroactively forge past live handshake authentication):
- **TLS 1.3 (`RFC 10024`, August 2026):** Formally standardizes hybrid PQ/Traditional key agreement (`https://www.rfc-editor.org/rfc/rfc10024`). **`X25519MLKEM768`** (IANA codepoint `0x11EC` / `4588`, IANA Recommended: **`Y`**) is the production default across major browsers and CDNs, superseding obsolete pre-standard Kyber drafts. `SecP256r1MLKEM768` (`0x11EB`) and `SecP384r1MLKEM1024` (`0x11ED`) carry IANA Recommended `N` for general web use and serve regulatory NIST-curve compliance profiles.
- **`OpenSSL 3.5 LTS / 4.x` and `OpenSSH 10+`:** Native `ML-KEM` and `ML-DSA` support landed in `OpenSSL 3.5 LTS` and continues through `OpenSSL 4.x`; `OpenSSH 10+` defaults to **`mlkem768x25519-sha256`** and warns operators when legacy servers force classical-only fallback.
- **Middlebox Truncation and Downgrade Auditing:** Because `X25519MLKEM768` adds `1,216` bytes (`32` bytes X25519 + `1,184` bytes ML-KEM-768) to the `ClientHello`, legacy middleboxes or strict path-MTU firewalls sometimes drop multi-segment `ClientHello` packets or force fallback to classical `X25519` or TLS 1.2.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_3_NIST_Post-Quantum_Cryptography_and_Hybrid_Standards.png" alt="NIST Post-Quantum Cryptography and Hybrid Standards" width="300"/>

</td></tr></table>
</div>

---

### 2.4 CPU Privilege Rings, Virtual Memory and `ELF` vs `PE` Binaries

Understanding how hardware privilege boundaries, virtual memory, and executable loaders work bridges Phase 0 directly into Phase 1 (`C` memory layout), Phase 4 (library hijacking), Track A (EDR hooks), and Track C (binary reversing).

1. **CPU Privilege Rings and Hypervisor Isolation:**
   - **User Mode (`Ring 3` on `x86_64` / `EL0` on `ARM64`):** Standard applications run here with isolated virtual address spaces and zero direct hardware or cross-process access. Crossing into the OS requires a controlled **`syscall`** (`x86_64`) or **`svc`** (`ARM64`) trap.
   - **Kernel Mode (`Ring 0` / `EL1`):** Runs the OS kernel (`vmlinuz` / `ntoskrnl.exe`) and device drivers with full hardware and memory control.
   - **Hypervisor (`Ring -1` / `EL2`):** Backs `KVM`, `Apple Virtualization`, and Windows **Virtualization-Based Security (`VBS` / Credential Guard / HVCI)**, isolating security secrets (`VTL1`) even from a compromised Windows `Ring 0` (`VTL0`) kernel.
2. **Process Virtual Address Space and Hardware Mitigations:**
   - The CPU's Memory Management Unit (`MMU`) maps per-process virtual pages (`R`/`W`/`X` permissions) to physical RAM: `.text` (read/execute instructions), `.rodata`/`.rdata` (read-only constants), `.data`/`.bss` (writable globals), an upward-growing **Heap** (`malloc`), dynamically loaded shared libraries, and a downward-growing per-thread **Stack** (local buffers and return addresses).
   - **`W^X` (`NX` / `DEP`):** Prevents memory pages from being simultaneously writable and executable, stopping naive shellcode execution on the stack or heap.
   - **`ASLR` (`PIE`):** Randomizes code, stack, heap, and library base addresses per process launch so hardcoded jumps fail.
3. **`ELF` (Linux) vs `PE32+` (Windows) Executable Formats and Dynamic Linking:**
   - **Linux `ELF`:** Identified by magic bytes `7f 45 4c 46` (`\x7fELF`). Splits runtime **Segments / Program Headers** (`PT_LOAD` memory mappings, `PT_INTERP` pointing to `/lib64/ld-linux-x86-64.so.2`, `GNU_STACK`, `GNU_RELRO`) from link-time **Sections** (`.text`, `.plt`, `.got`, `.dynsym`). The dynamic linker resolves shared `.so` dependencies in order: `DT_RPATH` -> `LD_LIBRARY_PATH` -> `DT_RUNPATH` -> `/etc/ld.so.cache` -> `/lib` & `/usr/lib`. On `SUID` or capability-elevated binaries, the kernel sets `AT_SECURE`, forcing `ld-linux.so` to strip `LD_PRELOAD` and `LD_LIBRARY_PATH` (unless explicitly misconfigured via `sudo env_keep` or writable `RPATH`).
   - **Windows `PE32+`:** Starts with the `MZ` DOS Header (`e_lfanew` offset) pointing to `PE\0\0` NT Headers (`FileHeader`, `OptionalHeader` ASLR/DEP flags) and Sections (`.text`, `.rdata`, `.data`, `.pdata`, `.rsrc`, `.reloc`). Imported functions reside in the **Import Address Table (`IAT`)**, while exported DLL functions reside in the **Export Address Table (`EAT`)**. When resolving a DLL without an explicit path, Windows searches in order (bounded by `KnownDLLs` and `SafeDllSearchMode`): application directory -> `System32` -> `System` -> `Windows` -> current working directory -> `PATH`, explaining why writable application folders enable DLL sideloading/hijacking.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_4_CPU_Privilege_Rings_Virtual_Memory_and_ELF_vs_PE_Binaries.png" alt="CPU Privilege Rings, Virtual Memory and ELF vs PE Binaries" width="630"/>

</td></tr></table>
</div>

---

### 2.5 Deep Linux Internals

Linux enforces isolation through kernel objects, user/group IDs, capabilities, Mandatory Access Control, and service control planes:

1. **Identity and POSIX Permissions:** User metadata lives in `/etc/passwd` (world-readable: UID, GID, home, shell), while salted password hashes (`$y$` yescrypt or `$6$` SHA-512) live in `/etc/shadow` (readable only by `root` or `shadow` group). Standard `rwx` bits govern files, while directories require execute (`x`) to traverse into them.
2. **Special Permission Bits (`SUID`, `SGID`, `Sticky`):**
   - `SUID` (`4xxx`, e.g., `/usr/bin/passwd`): Executes with the **effective UID (`euid`)** of the file owner (often `0` / `root`), creating privilege escalation risk when custom binaries spawn subshells or load relative paths.
   - `SGID` (`2xxx`): Executes with file group privileges or propagates group ownership inside directories.
   - `Sticky Bit` (`1xxx`, e.g., `/tmp`): Restricts file deletion/renaming to the file owner, directory owner, or `root`.
3. **Linux Capabilities:** Split monolithic `root` power into granular privileges assigned per executable (`getcap`/`setcap`), separating Permitted, Inheritable, Effective (`+ep`), and Ambient sets. High-impact capabilities include `cap_net_raw` (raw packet sockets for `tcpdump`), `cap_net_bind_service` (ports `< 1024`), `cap_dac_read_search` (bypass file read checks), `cap_dac_override` (bypass file DAC checks), and `cap_setuid` (arbitrary UID switching).
4. **`systemd` Architecture:** PID 1 manages daemons via unit files in `/etc/systemd/system/`, `/lib/systemd/system/`, and user units (`~/.config/systemd/user/`). Inspecting `ExecStart=`, `User=`, `WorkingDirectory=`, `AmbientCapabilities=`, and `ProtectSystem=`/`NoNewPrivileges=` reveals both misconfigured persistence paths and service hardening posture.
5. **The `/proc` Virtual Filesystem (`procfs`):** Exposes live kernel and process memory state without external binaries:
   - `/proc/<PID>/cmdline`: Command-line arguments (null-delimited).
   - `/proc/<PID>/environ`: Inherited environment variables (frequently leaking container tokens or DB secrets).
   - `/proc/<PID>/exe`: Symlink to the executed binary (still readable even if deleted from disk).
   - `/proc/<PID>/fd`: Open file descriptors (`0`, `1`, `2`, sockets, opened log or key files).
   - `/proc/<PID>/maps`: Virtual memory regions, shared `.so` libraries, heap, and stack ASLR base addresses.
   - `/proc/<PID>/status`: Effective UID/GID (`Uid:` / `Gid:`), `CapEff` hex bitmask, and parent PID (`PPid:`).
   - `/proc/net/tcp`, `/proc/net/tcp6`, and `/proc/net/udp`: Hex-encoded socket tables readable even when `ss` is absent.
6. **Namespaces and `cgroups` v2:** Linux containers are ordinary kernel processes isolated by **Namespaces** (`pid`, `net`, `mnt`, `user`, `uts`, `ipc`, `cgroup`, `time`) and metered by **`cgroups` v2** (`/sys/fs/cgroup/`). Misconfigured `user` namespaces, mounted `/var/run/docker.sock`, or shared `pid`/`net` namespaces weaken container isolation (expanded in Phases 4 and 5).
7. **Delegation (`sudo` / `Polkit`) and Unix Domain Sockets (`AF_UNIX`):** `/etc/sudoers` (`/etc/sudoers.d/`) grants scoped root command execution (`sudo -l`), while `Polkit` governs desktop/D-Bus privilege prompts. Local services also communicate over filesystem-backed `AF_UNIX` sockets (such as `/var/run/docker.sock` or `SSH_AUTH_SOCK`) governed by standard POSIX file permissions rather than TCP firewall rules.
8. **Mandatory Access Control (`SELinux` / `AppArmor`) and `seccomp-bpf`:** Linux Security Modules (`LSM`) enforce confinement *after* DAC checks, blocking even `UID 0` processes (`SELinux` labels `user:role:type:level` via `getenforce` / `ls -Z` on RHEL/Fedora; `AppArmor` path profiles via `aa-status` on Debian/Ubuntu). Containers and `systemd` sandboxes further apply `seccomp-bpf` filters to block dangerous kernel syscalls (`ptrace`, `kexec_load`, `unshare`).
9. **Host Packet Filtering (`nftables`) and `eBPF` Kernel Observability:** Modern distributions use **`nftables`** (`nft`) hooks replacing legacy `iptables`/`ip6tables` across unified `inet` tables (covering IPv4 + IPv6 together). Defenders increasingly deploy in-kernel **`eBPF`** sensors (`Tetragon`, `Falco`, `Tracee`) to trace syscalls, socket opens, and namespace escapes directly in kernel space alongside `auditd`.

---

### 2.6 Deep Windows Internals

Windows security relies on object-based access control, token privileges, Registry configuration, IPC primitives, and kernel-protected credential stores:

1. **SIDs, Access Tokens, UAC, and Logon Sessions:** Every principal has a Security Identifier (`SID`) ending in a Relative ID (`RID`, such as `500` built-in Administrator, `501` Guest, `512` Domain Admins). Upon logon, `LSASS` constructs an **Access Token** holding the user SID, group SIDs, **Integrity Level (`MIC`)** (`Untrusted`, `Low`, `Medium`, `High`, `System`), and **Token Privileges**. Under UAC, local administrators get a split token (`Medium` Integrity filtered token by default, elevating to `High` on consent). Authentication creates distinct **Logon Sessions** backed locally by `SAM` (NTLM) or in domains by Active Directory `KDC` (Kerberos), tagged by **Logon Type** (`2` Interactive console, `3` Network SMB/WinRM, `5` Service, `9` NewCredentials/`runas /netonly`, `10` RemoteInteractive/RDP).

| Token Privilege / Integrity Concept | Kernel / OS Meaning | Security Relevance (Expanded in Phase 4) |
|---|---|---|
| **`SeImpersonatePrivilege`** | Allows process to impersonate a client token after authentication | Held by `IIS`, `SQL Server`, and service accounts; abused in Named Pipe/COM token impersonation chains. |
| **`SeAssignPrimaryTokenPrivilege`** | Allows replacing the primary token of a spawned child process | Paired with service accounts to spawn high-privilege child processes. |
| **`SeDebugPrivilege`** | Allows opening any process handle regardless of DACL | Enables inspecting protected process memory (subject to `RunAsPPL` and VBS boundaries). |
| **`SeBackupPrivilege` / `SeRestorePrivilege`** | Bypasses NTFS read/write DACLs during backup/restore operations | Can read locked registry hives (`SAM`, `SYSTEM`) if held in an elevated token. |
| **Integrity Levels (`MIC`)** | Mandatory Integrity Control enforced *before* DACL evaluation | Blocks `Low` integrity browser renderers from modifying `Medium` user files. |

2. **NTFS Access Control Lists (ACLs):** Every securable object (file, folder, Registry key, service, Named Pipe) carries a Security Descriptor with an Owner SID, a **DACL** (Discretionary ACL), and a **SACL** (System ACL for audit logging). Windows enforces `MIC` first, then evaluates DACL Access Control Entries (`ACE`s) in strict order: **`Explicit Deny` -> `Explicit Allow` -> `Inherited Deny` -> `Inherited Allow` -> implicit Deny**. Note the classic contrast: an **empty DACL** (0 ACEs) denies everyone, whereas a **NULL DACL** (missing DACL pointer) grants `Everyone` Full Control.
3. **Windows Registry Architecture:** Hierarchical database split across root hives where configuration and persistence live:
   - `HKLM\SYSTEM`: Boot configuration, kernel drivers, and `CurrentControlSet\Services`.
   - `HKLM\SOFTWARE`: Installed software and machine-wide `Run` keys (`Microsoft\Windows\CurrentVersion\Run`).
   - `HKLM\SAM` and `HKLM\SECURITY`: Local account hashes and LSA secrets (kernel-locked to `SYSTEM` while running).
   - `HKCU`: Per-user settings, environment variables, and user `Run` persistence keys.
4. **WinAPI, Native API, and Kernel Layering:** User-mode programs call documented Win32 APIs (`kernel32.dll`, `advapi32.dll`), which call Native API stubs in `ntdll.dll` (`NtCreateFile`, `NtOpenProcess`, `NtAllocateVirtualMemory`) that execute a `syscall` transition into kernel mode (`ntoskrnl.exe`). This layering explains why EDRs place user-mode hooks in `ntdll.dll` and register kernel callbacks via `ObRegisterCallbacks` (Track A).
5. **Windows Services, Named Pipes, and `CIM`/`WMI`:** The Service Control Manager (`services.exe`) reads `HKLM\SYSTEM\CurrentControlSet\Services\<Name>` (`ImagePath`, `ObjectName`, `Start` type) and launches services as `LocalSystem` (`SYSTEM`), `LocalService`, or `NetworkService`. Weak file ACLs on `ImagePath`, unquoted paths containing spaces (`C:\Program Files\Custom App\svc.exe`), or weak Registry ACLs yield `SYSTEM` execution. Local and SMB-exposed **Named Pipes (`\\.\pipe\<name>`)** provide Windows IPC and let server processes impersonate connecting client tokens, while **`CIM`** (over `WinRM` WS-Man) supersedes legacy **`WMI`** (`DCOM`) for structured PowerShell host management.
6. **Credential Store Architecture (`SAM`, `NTDS.dit`, `LSASS`, and `DPAPI`):**
   - **`SAM` (`%SystemRoot%\System32\config\SAM`):** Stores local user NTLM hashes encrypted with the `BootKey` from `SYSTEM` (locked while Windows runs).
   - **`NTDS.dit`:** Active Directory Extensible Storage Engine database on Domain Controllers storing domain accounts, password hashes, and Kerberos keys.
   - **`LSASS` (`lsass.exe`):** Local Security Authority Subsystem Service enforcing logon policy and caching session credentials. Modern Windows 11 and Server 2022/2025 enable **Credential Guard (VBS)** and **LSA Protection (`RunAsPPL`)** by default, blocking direct user-mode memory reads.
   - **`DPAPI` (Data Protection API):** Encrypts user/machine secrets (saved browser passwords, Outlook/Wi-Fi keys, certificates, scheduled-task credentials) using master keys stored under `%APPDATA%\Microsoft\Protect\<SID>\`.
7. **Event Logs, `ETW`, and Native Built-in `Sysmon`:** Windows logs events via **`ETW` (Event Tracing for Windows)** into channels (`Security`, `System`, `Application`, `Microsoft-Windows-PowerShell/Operational`). Both **Windows 11 and Windows Server 2025** integrate **native built-in `Sysmon`** as an optional OS feature (`Enable-WindowsOptionalFeature -Online -FeatureName Sysmon`) delivering Microsoft-supported updates alongside feature parity with standalone Sysinternals **`Sysmon`** (`https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon`). Both log to `Microsoft-Windows-Sysmon/Operational`, and built-in `Sysmon` cannot coexist simultaneously with the standalone binary.

---

### 2.7 Cross-OS Internals Comparison and Access-Control Evaluation

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_5_Cross-OS_Internals_Comparison_and_Access-Control_Evaluation.png" alt="Cross-OS Internals Comparison and Access-Control Evaluation" width="850"/>

</td></tr></table>
</div>

| Concept | Linux Equivalent | Windows Equivalent |
|---|---|---|
| **Highest Built-In Identity** | `root` (`UID 0`) | `NT AUTHORITY\SYSTEM` (`S-1-5-18`) |
| **Granular Privilege Model** | POSIX Capabilities (`cap_setuid`, `cap_net_raw`) | Token Privileges (`SeImpersonatePrivilege`, `SeDebugPrivilege`) |
| **Binary & Dynamic Loader** | `ELF` (`ld-linux.so`, `.plt`/`.got`, `RPATH`) | `PE32+` (`IAT`/`EAT`, DLL Search Order, `KnownDLLs`) |
| **Mandatory Access Control** | `SELinux`, `AppArmor`, `seccomp-bpf` | `MIC` Integrity Levels, `WDAC`/`AppLocker`, `VBS` |
| **Local IPC Plane** | Unix Domain Sockets (`AF_UNIX`), `D-Bus` | Named Pipes (`\\.\pipe\`), `ALPC`, `COM`/`DCOM` |
| **Service Control Plane** | `systemd` unit files (`/etc/systemd/system/*.service`) | Service Control Manager (`HKLM\SYSTEM\CurrentControlSet\Services`) |
| **Local Credential Stores** | `/etc/shadow`, SSH keys, keyrings | `SAM` hive, `LSASS`, `DPAPI` master keys |
| **Host Packet Firewall** | `nftables` (`nft` unified `inet` hooks) | Windows Defender Firewall with Advanced Security |
| **Primary Process & Kernel Telemetry** | `auditd` (`EXECVE`/`SYSCALL`), `journald`, `eBPF` | `Sysmon` (Event ID `1`, `3`, `7`), `ETW`, Security `4688` |

---

## 3. Repeatable Methodology

Execute all commands below strictly inside isolated lab environments you own or control.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-0-foundations-and-internals.md/Diagram_6_Repeatable_Methodology.png" alt="Repeatable Methodology" width="1000"/>

</td></tr></table>
</div>

### 3.1 Modern Linux Network, Dual-Stack and Isolation Triage (`ip`, `ss`, `nft`, `dig`)

Replace deprecated `net-tools` (`ifconfig`, `netstat`, `route`, `arp`) with `iproute2`, `nftables`, and `dig`:

```bash
# 1. Inspect IPv4/IPv6 interfaces, link-local IPv6, routing table, and ARP/NDP neighbors
ip -br addr
ip -6 addr show scope link
ip route show
ip neigh show

# 2. Inspect listening TCP/UDP sockets with owning processes (-t tcp, -u udp, -l listening, -p process, -n numeric)
ss -tulpn

# 3. Inspect active host nftables firewall ruleset (if permitted)
sudo nft list ruleset 2>/dev/null || true

# 4. Query DNS A/AAAA, HTTPS SVCB (ALPN/ECH), DNSSEC, and CAA records explicitly
dig +noall +answer +dnssec example.org A
dig +noall +answer example.org HTTPS
dig +short example.org CAA

# 5. Negative isolation check inside an isolated target VM/container (must FAIL / timeout)
timeout 2 ping -c 1 192.168.1.1 || echo "[+] Isolated from home LAN gateway as expected."
```

### 3.2 Packet Capture, Native `JA4` and Local `SSLKEYLOGFILE` Dissection (`tcpdump` and `tshark`)

Capture traffic scoped to a single lab interface (`eth0`, `lo`, or `tun0`) and dissect with targeted Wireshark `4.4+`/`4.6+` display filters:

```bash
# Capture 200 packets on lab interface eth0 to a timestamped PCAP (run with sudo or cap_net_raw)
mkdir -p ~/lab-captures
sudo tcpdump -i eth0 -nn -c 200 -w ~/lab-captures/phase0-lab.pcap "tcp or udp port 53 or udp port 443"

# Dissect TCP SYN handshakes with MSS option, DNS queries, and TLS 1.3 ClientHello + native JA4
tshark -r ~/lab-captures/phase0-lab.pcap -Y "tcp.flags.syn == 1" \
  -T fields -e frame.number -e ip.src -e ip.dst -e tcp.dstport -e tcp.flags.str -e tcp.options.mss_val

tshark -r ~/lab-captures/phase0-lab.pcap -Y "dns.flags.response == 0" \
  -T fields -e frame.time_relative -e dns.qry.name -e dns.qry.type

tshark -r ~/lab-captures/phase0-lab.pcap -Y "tls.handshake.type == 1" \
  -T fields -e ip.src -e ip.dst -e tls.handshake.extensions_server_name \
  -e tls.handshake.extensions_alpn_str -e tls.handshake.extensions_supported_group \
  -e tls.handshake.extensions_key_share_group -e tls.handshake.ja4
```

Look for `0x11ec` (`4588`) inside `tls.handshake.extensions_supported_group` or `tls.handshake.extensions_key_share_group` to confirm `X25519MLKEM768` hybrid PQC offering in TLS 1.3 `ClientHello` packets.

**Optional Authorized Loopback TLS 1.3 Decryption (`SSLKEYLOGFILE`):** To inspect encrypted `HTTP/2` frames inside your own local lab capture (never leave `SSLKEYLOGFILE` exported globally):

```bash
# Run against your local Section 3.3 OpenSSL loopback listener on 127.0.0.1:8443 while tcpdump captures on lo
SSLKEYLOGFILE=~/lab-captures/tlskeys.log curl --http2 -k https://127.0.0.1:8443/ >/dev/null 2>&1 || true
tshark -r ~/lab-captures/loopback.pcap -o "tls.keylog_file:$HOME/lab-captures/tlskeys.log" -Y "http2 or http"
```

### 3.3 TLS 1.3 and PQC Agility / Downgrade Auditing

Test hybrid PQC key exchange (`X25519MLKEM768` per `RFC 10024`), classical fallback, and `OpenSSH 10+` KEX locally on loopback (`127.0.0.1:8443`) so every learner can reproduce it cleanly without external dependencies:

```bash
# Terminal 1: generate a throwaway self-signed cert and start a local OpenSSL 3.5 LTS / 4.x TLS 1.3 listener
openssl req -x509 -newkey rsa:2048 -nodes -keyout /tmp/lab.key -out /tmp/lab.crt -days 1 -subj "/CN=target.lab"
openssl s_server -accept 127.0.0.1:8443 -cert /tmp/lab.crt -key /tmp/lab.key -tls1_3 -groups X25519MLKEM768:X25519 -HTTP
```

In a second terminal, probe the local loopback listener (or substitute your isolated lab host `target.lab:443`) to verify hybrid negotiation and downgrade posture:

```bash
# Verify OpenSSL version (3.5+ / 4.x includes native ML-KEM / ML-DSA / X25519MLKEM768)
openssl version

TARGET="127.0.0.1:8443"

# Probe TLS 1.3 hybrid X25519MLKEM768 negotiation (RFC 10024)
openssl s_client -connect "$TARGET" -servername target.lab -tls1_3 -groups X25519MLKEM768 -brief </dev/null

# Verify classical downgrade behavior explicitly (does the listener reject TLS 1.2?)
openssl s_client -connect "$TARGET" -servername target.lab -tls1_2 -brief </dev/null

# Automated TLS/PQC posture check with ProjectDiscovery tlsx and testssl.sh against an authorized lab target
echo "$TARGET" | tlsx -tls-version -cipher -jarm -json -silent
testssl.sh --protocols --cipher-per-proto --server-defaults "$TARGET"

# Inspect local OpenSSH client supported KEX algorithms (OpenSSH 10+ defaults to mlkem768x25519-sha256)
ssh -Q kex | grep -E "mlkem|sntrup|curve25519"
```

### 3.4 Linux OS and `ELF` Baseline Dissection

```bash
# 1. Identity, groups, sudo permissions, and OS release
id
cat /etc/os-release

# 2. Discover SUID/SGID binaries and POSIX capabilities
find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -ls 2>/dev/null
getcap -r / 2>/dev/null

# 3. Inspect active systemd services, MAC status (SELinux / AppArmor), and active namespaces
systemctl list-units --type=service --state=running --no-pager
command -v getenforce >/dev/null && getenforce || true
command -v aa-status >/dev/null && sudo aa-status --summary 2>/dev/null || true
lsns -o NS,TYPE,NPROCS,PID,USER,COMMAND

# 4. Inspect a process via /proc without external tools (example uses current shell PID $$)
ls -l /proc/$$/exe
tr '\0' ' ' < /proc/$$/cmdline
printf '\n'

# 5. Safe static ELF binary inspection (NEVER run ldd on untrusted binaries; use readelf statically)
file /usr/bin/id
readelf -h -l -d /usr/bin/id | grep -E "Type:|Machine:|INTERP|NEEDED|RPATH|RUNPATH|BIND_NOW"
```

### 3.5 Windows OS and `PE` Baseline Dissection (PowerShell)

Run inside an isolated Windows lab VM or workstation to inspect tokens, NTFS permissions, services, Named Pipes, `PE` signatures, and `Sysmon`:

```powershell
# 1. Inspect current user SID, groups, integrity level, and privileges
whoami /all

# 2. Inspect NTFS ACLs on Program Files and a target service directory
icacls "C:\Program Files"

# 3. Enumerate running services and verify ImagePath / StartName
Get-CimInstance -ClassName Win32_Service |
    Where-Object { $_.State -eq 'Running' } |
    Select-Object Name, StartName, StartMode, PathName |
    Format-Table -AutoSize

# 4. Inspect Registry Run keys and listening TCP sockets mapped to processes
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
Get-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess,
        @{ Name = 'Process'; Expression = { (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName } } |
    Sort-Object LocalPort |
    Format-Table -AutoSize

# 5. Enumerate local Named Pipes, verify PE Authenticode signature, and check Sysmon status
Get-ChildItem -Path '\\.\pipe\' -ErrorAction SilentlyContinue | Select-Object -First 20 Name
Get-AuthenticodeSignature -FilePath "C:\Windows\System32\notepad.exe" | Format-List Status, SignerCertificate
Get-Service -Name Sysmon, Sysmon64 -ErrorAction SilentlyContinue
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

All platforms and rooms listed below are verified free in [tryhackme-rooms.md](../resources/tryhackme-rooms.md) without requiring a paid subscription (note: legacy TryHackMe rooms such as `Linux Fundamentals Part 2/3`, `Windows Fundamentals 3`, and `Intro to LAN` moved behind paywalls and are intentionally excluded from this free list).

| Platform / Resource | Lab / Module | Phase 0 Focus | URL |
|---|---|---|---|
| **OverTheWire** | `Bandit` (Levels 0-34) | Linux CLI, file permissions, SUID, SSH keys, basic networking | https://overthewire.org/wargames/bandit/ |
| **TryHackMe** | `Linux Fundamentals Part 1` | Linux filesystem, users, permissions | https://tryhackme.com/room/linuxfundamentalspart1 |
| **TryHackMe** | `Linux File System Analysis` | Linux directories, `/proc`, permissions, system layout | https://tryhackme.com/room/linuxfilesystemanalysis |
| **TryHackMe** | `Windows Fundamentals 1 & 2` | NTFS, Registry, Services, UAC, Event Viewer ([Part 1](https://tryhackme.com/room/windowsfundamentals1xbx), [Part 2](https://tryhackme.com/room/windowsfundamentals2x0x)) | https://tryhackme.com/room/windowsfundamentals1xbx |
| **TryHackMe** | `Windows Incident Surface` & `Investigating Windows` | Windows logon sessions, services, Registry, Event Log triage ([Surface](https://tryhackme.com/room/winincidentsurface), [Investigating](https://tryhackme.com/room/investigatingwindows)) | https://tryhackme.com/room/winincidentsurface |
| **TryHackMe** | `x86 Architecture Overview` | Registers, virtual memory, stack/heap, endianness basics | https://tryhackme.com/room/x8664arch |
| **TryHackMe** | `What is Networking?` & `Introductory Networking` | OSI vs TCP/IP, encapsulation, subnetting, ICMP ([What is Net](https://tryhackme.com/room/whatisnetworking), [Intro Net](https://tryhackme.com/room/introtonetworking)) | https://tryhackme.com/room/introtonetworking |
| **TryHackMe** | `HTTP in detail` & `DNS in detail` | HTTP verbs/headers/status codes, DNS record types ([HTTP](https://tryhackme.com/room/httpindetail), [DNS](https://tryhackme.com/room/dnsindetail)) | https://tryhackme.com/room/httpindetail |
| **TryHackMe** | `TShark` | CLI packet filtering, HTTP/DNS/TLS PCAP dissection | https://tryhackme.com/room/tshark |
| **TryHackMe** | `Introduction to Cryptography` | Symmetric, asymmetric, hashing, PKI concepts | https://tryhackme.com/room/cryptographyintro |
| **TryHackMe** | `Intro to Logs` | OS and network log correlation basics | https://tryhackme.com/room/introtologs |
| **TryHackMe** | `tmux` | Terminal multiplexing for multi-pane lab workflows | https://tryhackme.com/room/rptmux |
| **Wireshark Wiki** | `SampleCaptures` | Real-world TCP, DNS, HTTP/2, TLS PCAP dissection | https://wiki.wireshark.org/SampleCaptures |
| **CryptoHack** | Introduction & Symmetric/RSA Starter | Practical cryptography math, XOR, nonce reuse, padding, RSA | https://cryptohack.org/ |
| **SadServers** | Linux Troubleshooting Scenarios | Real `systemd`, permissions, `/proc`, and port debugging | https://sadservers.com/ |

### Paid Fast-Track

Optional structured subscriptions if you want guided browser labs with step-by-step assessments:

| Platform | Track / Module | What You Get | URL |
|---|---|---|---|
| **Hack The Box Academy** | `Linux Fundamentals`, `Windows Fundamentals`, `Introduction to Networking` | Interactive skill checks and cloud-hosted target VMs (saves 8GB/ARM64 RAM) | https://academy.hackthebox.com/ |
| **TryHackMe Premium** | `Pre Security` & `SOC Level 1` Paths | Unlocks subscriber-only `Linux Parts 2-3`, `Windows Fundamentals 3`, `Intro to LAN`, and guided SIEM labs | https://tryhackme.com/paths |
| **LetsDefend** | `SOC Analyst` Packet & Endpoint Triage | Guided SIEM, `Sysmon`, and PCAP alert investigations | https://letsdefend.io/ |

---

## 5. Modern 2027 Active Tooling

| Active 2027 Tool | Phase 0 Role | Replaces Deprecated / Legacy Tool | Repository / Official Source |
|---|---|---|---|
| **`ip` / `ss`** (`iproute2`) | Linux interface, routing, ARP/NDP, and socket triage | `ifconfig`, `netstat`, `route`, `arp` (`net-tools`) | Built into modern Linux distributions |
| **`nft`** (`nftables`) | Unified IPv4/IPv6 firewall inspection and isolation checks | Legacy `iptables` / `ip6tables` split chains | https://www.netfilter.org/projects/nftables/ |
| **`dig` / `resolvectl`** | DNS record (`HTTPS`/`SVCB`) & DNSSEC troubleshooting | `nslookup` (limited DNSSEC/SVCB control) | Built into `dnsutils` / `systemd-resolved` |
| **`Wireshark` / `tshark`** | Deep packet, TLS 1.3 (`RFC 9846`), `QUIC`, `PQC`, & native `JA4` dissection | Legacy unencrypted sniffers (`dsniff`) | https://www.wireshark.org/ |
| **`OpenSSL 3.5 LTS / 4.x`** | TLS 1.3 (`RFC 9846`), X.509 validation, `ML-KEM`/`X25519MLKEM768` (`RFC 10024`) probing | OpenSSL 1.x / 3.0-only stacks lacking native PQC | https://www.openssl.org/ |
| **`tlsx`** | Fast JSON-native TLS/certificate/cipher/JARM auditing across hosts | Archived `a2sv` (`hahwul/a2sv`, archived 2020) | https://github.com/projectdiscovery/tlsx |
| **`testssl.sh`** | Comprehensive TLS cipher, protocol, and downgrade auditing | Archived `a2sv` & single-purpose legacy SSL scripts | https://github.com/testssl/testssl.sh |
| **`OpenSSH 10+`** | Secure lab access with default `mlkem768x25519-sha256` KEX | Legacy SSHv1 / classical-only SSH setups | https://www.openssh.com/ |
| **`readelf` / `objdump`** (`binutils`) | Safe static `ELF` header, segment, and `NEEDED`/`RPATH` inspection | Running `ldd` directly on untrusted `ELF` files | Built into GNU `binutils` |
| **`Sysmon`** (Built-in / Sysinternals) | High-fidelity Windows process, network, DLL load, Registry, and DNS telemetry | Basic Security logs without command-line/hash context | https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon |

### When Custom Scripts Win (Bridge to Phase 1)

Manual CLI tools excel when inspecting a single socket or one PCAP. They break down when you need to parse 500 TLS handshake outputs from `tlsx` for endpoints lacking `X25519MLKEM768`, diff Windows service ACLs across two snapshots, or correlate `tshark` connection timestamps against Linux `auditd` logs. Phase 1 teaches you Python 3, Bash, and PowerShell specifically to automate those comparisons cleanly.

---

## 6. OPSEC and Blue-Team Detection Awareness

Even during passive or baseline Phase 0 operations, your tools leave distinct network and host telemetry. Learning to read defender telemetry early prevents blind mistakes in Phases 3-5.

### 6.1 Network and TLS Fingerprinting (`JA4` / `JA4S` and `ECH` Realities)

Legacy `JA3` hashed TLS `ClientHello` fields in fixed order, causing frequent false positives once browsers introduced TLS 1.3 GREASE values and extension randomization. Modern defenders deploy **`JA4+` (`https://github.com/FoxIO-LLC/ja4`)**, built natively into Wireshark `4.2+`/`4.6+` (`tls.handshake.ja4`), which sorts extensions and separates TLS version, SNI presence, cipher count, extension count, and ALPN into a readable fingerprint (`t13d1516h2_8daaf6152771_e5627efa2ab1`).
- Running `curl`, `python3`, or default `openssl s_client` against a monitored target produces a non-browser `JA4` signature immediately visible to Zeek, Suricata, and enterprise CDNs.
- Hybrid PQC (`X25519MLKEM768`) pushes `ClientHello` size past a single `1460`-byte TCP segment when combined with other extensions, making PQC vs classical client mismatch easy to spot in flow telemetry.
- Even when **`ECH` (`RFC 9849`)** encrypts the true target `SNI` inside `ClientHelloInner`, defenders still observe the destination IP, DNS/DoH bootstrap timing, `ClientHelloOuter` SNI, and the client's `JA4` fingerprint.

### 6.2 Linux Telemetry (`auditd`, `journald`, and `eBPF`)

On monitored Linux endpoints, **`auditd`** and modern **`eBPF`** runtime sensors (`Tetragon`, `Falco`, `Tracee`) capture kernel syscall activity (`execve`, file reads, socket creation, permission changes) before a user can clear shell history:

```bash
# Example lab auditd rule: watch /etc/shadow reads and sudoers edits (requires root in lab VM)
sudo auditctl -w /etc/shadow -p rwa -k shadow_access
sudo auditctl -w /etc/sudoers -p wa -k sudoers_mod

# Query recorded audit events generated by your own enumeration commands
sudo ausearch -k shadow_access -i | tail -n 25
```

Inspecting `ausearch` right after running `find` or `cat /etc/passwd` proves that `HISTFILE=/dev/null` does nothing to hide `execve` telemetry from the kernel.

### 6.3 Windows Telemetry (`Sysmon`, `ETW`, and Security Event Logs)

| Log Source | Event ID | Telemetry Captured | Phase 0 Action That Triggers It |
|---|---|---|---|
| **Sysmon** | **`1`** | Process Creation (`Image`, `ParentImage`, `CommandLine`, `Hashes`, `User`) | Launching `whoami.exe`, `icacls.exe`, or `powershell.exe` |
| **Sysmon** | **`3`** | Network Connection (`SourceIp`, `DestinationIp`, `DestinationPort`, `Image`) | Outbound TCP/UDP probes from a workstation binary |
| **Sysmon** | **`7`** | Image Loaded (`Image`, `ImageLoaded`, `Signed`, `SignatureStatus`) | Loading DLLs via `PE` `IAT` or sideloading paths |
| **Sysmon** | **`11`** | FileCreate (`TargetFilename`, `Image`) | Dropping PCAPs, tools, or scripts into `C:\Users\...\Downloads` or `C:\Temp` |
| **Sysmon** | **`13`** | RegistryEvent (Value Set) (`TargetObject`, `Details`) | Modifying `Run` keys or service parameters |
| **Sysmon** | **`22`** | DNSEvent (`QueryName`, `QueryResults`, `Image`) | Resolving external domains from `dig`, browser, or script |
| **Security** | **`4624` / `4625`** | Successful / Failed Logon (`LogonType`, `IpAddress`) | Local (`2`), network (`3`), or RDP (`10`) authentication |
| **Security** | **`4688`** | A new process has been created (with `CommandLine` if enabled via GPO) | Every child binary spawned from CMD or PowerShell |
| **System** | **`7045`** | A service was installed in the system (`ServiceName`, `ImagePath`, `AccountName`) | Registering a new persistent Windows Service |

Query your own lab VM events directly in PowerShell:

```powershell
# Inspect the 10 most recent Sysmon Process Creation (ID 1) or Security Process (ID 4688) events
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 1 } -MaxEvents 10 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Message |
    Format-List

Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4688 } -MaxEvents 10 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Message |
    Format-List
```

---

## 7. Gatekeeper Capstone Project (Gate G0)

**Deliverable Name:** `Annotated Packet and OS Triage Dossier` (`Gate G0`)
**Hardware Requirement:** Tier 1+ (`8GB` Budget / Apple Silicon ARM64 or higher)

Do not move to Phase 1 until you produce a complete Markdown dossier in your Obsidian vault or private lab repo covering all four tasks below inside an isolated lab environment:

1. **Part A - Network, Isolation & Packet Dissection:**
   - Verify Host-Only / Isolated NAT / `--internal` container isolation with a documented negative route check (`ping` to home LAN gateway fails).
   - Capture or analyze a lab PCAP containing DNS, HTTP, and TLS 1.3 traffic using `tshark` and Wireshark.
   - Annotate exact packet numbers showing: (1) TCP 3-way handshake and MSS option, (2) DNS query and response record type (`A`/`AAAA`/`HTTPS`), (3) HTTP request/response headers, and (4) TLS 1.3 `ClientHello` (`SNI`, `ALPN`, `supported_versions`, `supported_groups`/`key_share_group`, and `JA4`).
2. **Part B - TLS 1.3 and Post-Quantum Cryptography Audit:**
   - Run `OpenSSL 3.5 LTS / 4.x`, `tlsx`, or `testssl.sh` against your local `openssl s_server` loopback listener (`127.0.0.1:8443`) or an authorized public endpoint supporting `RFC 9846` and `RFC 10024`.
   - Document the negotiated TLS version, AEAD cipher suite, full X.509 certificate chain (`SAN`, `Issuer`, `EKU`), whether `X25519MLKEM768` (`0x11EC`) succeeded, and whether classical downgrade to TLS 1.2 is rejected or allowed.
3. **Part C - Linux Internals & `ELF` Baseline Triage:**
   - On your isolated Linux VM or container, collect and annotate: `ip -br addr`, `ss -tulpn`, `nft` rules (if present), SUID binaries, POSIX capabilities (`getcap`), MAC status (`SELinux`/`AppArmor`), running `systemd` services, one `/proc/<PID>/` entry (`exe`, `cmdline`, `maps`), active namespaces (`lsns`), one static `readelf -h -l -d` `ELF` summary, and one `auditd` (or `journald`) log record triggered by your own triage command.
4. **Part D - Windows Internals & `PE` Baseline Triage:**
   - On a local Windows VM/host or TryHackMe Windows Fundamentals instance, collect and annotate: `whoami /all` (SID, Integrity Level, privileges), `icacls` output for a service binary directory, one `HKLM\SYSTEM\CurrentControlSet\Services` entry via `Get-CimInstance`/`Get-ItemProperty`, one Named Pipe listing or `Get-AuthenticodeSignature` `PE` verification, and one `Sysmon` (Event ID `1`, `3`, or `7`) or Security (`4688`/`4624`) log entry triggered by your own command.

#### Recommended Gate `G0` Dossier Structure (`gate-g0-dossier.md`)

```markdown
# Gate G0 Dossier - [Date] - [Lab Profile: 8GB / ARM64 / Desktop]
## 1. Workstation & Isolation Verification
- Hypervisor / Container Runtime & Network Mode (Host-Only / Isolated NAT)
- Negative Route Test Result + Snapshot Baseline + OpenSSH KEX Check
## 2. PCAP & Protocol Dissection Evidence
- Frame # TCP Handshake + MSS | Frame # DNS Query/Response | Frame # TLS 1.3 ClientHello
- Observed SNI, ALPN, Supported Groups (0x11EC check), and JA4 Fingerprint
## 3. TLS 1.3 & PQC Audit Summary
- Negotiated Protocol & AEAD Cipher | X.509 SAN & Issuer Chain | Downgrade Test Result
## 4. Linux & Windows OS Baseline + ELF/PE & Telemetry Correlation
- Linux: SUID/Capabilities, MAC status, systemd unit, /proc/<PID>, readelf summary, and auditd/journald entry
- Windows: Token privileges, NTFS ACLs, Service Registry key, Named Pipes/PE check, and Sysmon/4688 event
```

### Gate `G0` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **Workstation Isolation** | Lab VMs/containers run on Host-Only or Isolated NAT with clean snapshots, `.gitignore` hygiene, and passing negative route test | Lab target bridged onto untrusted LAN or secrets/PCAPs committed to public Git |
| **Packet & TLS 1.3 Accuracy** | Correctly identifies TCP flags/MSS, DNS records, HTTP framing, TLS 1.3 `SNI`/`ALPN`, `JA4`, and `X25519MLKEM768` (`0x11EC`) in `tshark` | Confuses TCP ports with protocols or relies solely on browser padlock icon without packet evidence |
| **PQC & PKI Verification** | Verifies X.509 chain + SAN + TLS 1.3 + `ML-KEM` hybrid negotiation and explains HNDL risk accurately | Claims TLS 1.3 uses static RSA or misstates `FIPS 203`/`204`/`205` roles |
| **OS, `ELF`/`PE` & Telemetry Dissection** | Accurately explains `ELF` vs `PE`, `SUID` vs capabilities, `/proc`, LSMs, Windows tokens/`MIC`/NTFS ACLs, `SAM`/`DPAPI`/`LSASS`, and correlates `auditd`/`Sysmon` logs | Copies raw command dumps without explaining what each permission/privilege allows or includes zero defender log evidence |

---

## 8. Common Beginner Pitfalls

1. **Running Bridged VMs on Untrusted Networks:** Bridging a deliberately vulnerable VM onto shared Wi-Fi exposes it to everyone on that network. Always default to Host-Only, Isolated NAT, or `127.0.0.1` `--internal` container bridges.
2. **Fighting 64GB Hardware Assumptions on Day 1:** Trying to boot four `x86_64` Windows Server VMs on an 8GB laptop or an Apple Silicon Mac stalls momentum in Week 1. Use the Tier 1 container + browser lab survival path until Phase 4.
3. **Memorizing Deprecated `net-tools` (`ifconfig` / `netstat`):** Modern minimal Linux containers and servers ship `iproute2` (`ip`, `ss`) without `net-tools`. Build muscle memory on `ip -br addr`, `ip route`, `ss -tulpn`, and `nft` from Day 1.
4. **Ignoring IPv6 on Dual-Stack Hosts:** Auditing only IPv4 listening ports or firewall rules misses dual-stack `[::]:port` services and link-local `fe80::/10` exposure completely.
5. **Confusing Encoding, Hashing, and Encryption:** Base64, URL percent-encoding, and Hex are reversible encodings with zero secrecy; SHA-256 is a one-way integrity digest; AES-GCM and ChaCha20-Poly1305 are authenticated ciphers. Never call Base64 "encrypted".
6. **Treating TLS and PQC as "Solved by the Green Padlock":** A valid leaf certificate does not prevent TLS 1.2 downgrade, weak cipher acceptance, middlebox `ClientHello` truncation breaking `X25519MLKEM768`, or Harvest-Now-Decrypt-Later exposure on classical-only VPNs.
7. **Running `ldd` or Untrusted Binaries Directly on Your Host:** Executing `ldd` on an untrusted `ELF` file can invoke its embedded dynamic linker or constructors directly. Always inspect unknown `ELF` and `PE` files statically (`file`, `readelf`, `objdump`) inside an isolated snapshot.
8. **Ignoring Blue-Team Logs Until Phase 4:** Learners who never inspect `Sysmon`, `4688`, or `auditd` in Phase 0 develop loud habits that trigger instant alerts in later enterprise labs and real engagements.

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Next: Phase 1 - Offensive Programming](phase-1-offensive-programming.md)
