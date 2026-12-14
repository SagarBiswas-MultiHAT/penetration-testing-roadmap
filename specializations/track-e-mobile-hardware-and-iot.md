# Track E: Mobile, Enterprise Wireless and Hardware/IoT Security

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous Track: Track D - Cloud and AI VR](track-d-cloud-hybrid-and-ai-research.md) | [Study Schedule](../guides/study-schedule.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md)

> **Track E Summary:** **Mastery Capstone `ME`** | **Level:** Year 2+ Elite Specialization | **Prerequisites:** `Gate G6` (Phases 0-6, building directly on [Phase 0](../phases/phase-0-foundations-and-internals.md), [Phase 1](../phases/phase-1-offensive-programming.md), and [Phase 3](../phases/phase-3-web-and-api-exploitation.md)) | **Target Hardware:** Tier 1+ (`8GB`/`ARM64` or `16GB` workstation with Android Studio AVD / `QEMU` plus optional lab wireless adapter or `UART`/`SPI`/logic-analyzer hardware; see [Home Lab Blueprint](../guides/home-lab-blueprint.md))

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. Blue-Team Detection, Telemetry and Hardening](#6-blue-team-detection-telemetry-and-hardening)
- [7. Mastery Capstone Project (Capstone ME)](#7-mastery-capstone-project-capstone-me)
- [8. Common Mobile, Wireless and Hardware Pitfalls](#8-common-mobile-wireless-and-hardware-pitfalls)

---

## 1. Mental Model and Why It Matters

Perimeter web assessments and internal Active Directory tests cover only part of a modern enterprise attack surface. Organizations routinely distribute compiled client code onto employee and customer mobile devices, bridge corporate identity into physical offices over `802.1X` enterprise Wi-Fi, and deploy embedded Linux, RTOS, and IoT appliances into factories, healthcare networks, and branch offices. Each of these three domains introduces a distinct trust boundary where **the assessor or adversary can inspect, instrument, or physically interface with the client endpoint or hardware directly**.

The unifying principle across Track E is **zero trust in client-side or physical-edge enforcement**:

- **Mobile Applications (Android and iOS):** Once an APK, AAB, or IPA ships to a device, any hardcoded API key, client-only biometric gate, local SQLite cache, or unpinned TLS stack runs inside an environment an authorized tester can decompile and hook at runtime. Security must hold on the backend API and inside hardware-backed OS trust stores (Android StrongBox/TEE and iOS Secure Enclave).
- **Enterprise Wireless (`802.1X` / `WPA3`):** Corporate Wi-Fi extends the internal LAN into uncontrolled physical airwaves. If employee supplicants accept untrusted RADIUS server certificates without strict CA and hostname validation, an evil-twin Access Point can harvest domain credentials or relay authentication without ever breaching the wired perimeter.
- **Embedded and IoT Hardware:** Manufacturers frequently assume physical enclosures or obfuscated firmware blobs protect proprietary protocols and root shells. In practice, unpopulated `UART` headers, unlocked `JTAG`/`SWD` debug ports, readable `SPI` NOR flash, and unencrypted update images routinely yield hardcoded root credentials, private TLS keys, and memory-corruption surfaces inside network daemons.

### Strict Authorization, RF Safety and Hardware Governance

All Track E techniques require explicit written scope and specialized operational boundaries beyond standard web or network testing:

1. **Mobile Assessments:** Test only client applications and backend APIs owned by the client or explicitly listed in the Rules of Engagement (RoE). Use dedicated test devices and non-production accounts so runtime hooks never corrupt live customer sessions or trigger fraud alerts on production telemetry.
2. **Wireless and RF Compliance:** Perform all wireless frame capture, `PMKID` testing, and `802.1X` supplicant audits strictly inside owned lab SSIDs, RF-shielded enclosures, or Linux `mac80211_hwsim` virtual radios. Never transmit deauthentication frames, probe responses, or rogue beacons against third-party SSIDs or unapproved airspace, which violates telecommunications laws (such as FCC rules in the United States and Ofcom rules in the United Kingdom).
3. **Physical Hardware Assessments:** Obtain written hardware-destruction waivers before desoldering flash chips, probing live traces, or glitching voltage rails. Always measure board logic voltage (`1.8V` vs `3.3V` vs `5V`) before attaching adapters, and document every test point photographically prior to soldering wires.

### Three-Pillar Scope Matrix

| Pillar | Primary Trust Boundary | Core Standards and Targets | Senior Assessment Outcome |
|---|---|---|---|
| **Mobile Apps** | Client binary vs OS sandbox vs Backend API | `OWASP MASVS v2.1.0`, `MASWE`, `MASTG`, Android Keystore, iOS Keychain | Verify cryptographic, storage, IPC, and attestation controls under dynamic `Frida` hooking |
| **Enterprise Wireless** | RF edge vs Supplicant vs `RADIUS` / AD Identity | `WPA2`/`WPA3-Enterprise`, `802.11w` (`PMF`), `802.1X`, `EAP-TLS`, `PEAP` | Validate supplicant CA pinning, rogue-AP resistance, `PMF` enforcement, and `PMKID` posture |
| **Embedded / IoT** | Physical bus vs Bootloader vs Rootfs Daemon | `UART`, `JTAG`, `SWD`, `SPI`, `I2C`, `Binwalk v3`, `QEMU`, `Ghidra 12.x` | Extract firmware cleanly, triage hardcoded secrets/OTA flaws, and emulate reachable binaries |

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_1_Three-Pillar_Scope_Matrix.png" alt="Three-Pillar Scope Matrix" width="900"/>

</td></tr></table>
</div>

---

## 2. Core Internals and Theory

### 2.1 Mobile Application Security (Android and iOS) and OWASP MAS

Track E anchors every mobile assessment in the modern **OWASP Mobile Application Security (MAS)** tripartite architecture ([OWASP MAS](https://mas.owasp.org/)):

- **[OWASP MASVS v2.1.0](https://mas.owasp.org/MASVS/):** The **Mobile Application Security Verification Standard**, defining baseline security requirements across 8 architectural control groups.
- **[OWASP MASWE](https://mas.owasp.org/MASWE/):** The **Mobile Application Security Weakness Enumeration**, mapping concrete, platform-specific weaknesses (such as insecure `WebView` bridges, unprotected exported Activities, or weak Keychain accessibility flags) directly to `MASVS` controls.
- **[OWASP MASTG](https://mas.owasp.org/MASTG/):** The **Mobile Application Security Testing Guide**, providing step-by-step static and dynamic verification procedures for Android and iOS.

#### OWASP MASVS v2.1.0 Control Groups and `MASWE` Mapping

| Group ID | Focus Area | Representative `MASWE` Weakness Themes | Key Assessment Questions |
|---|---|---|---|
| **`MASVS-STORAGE`** | Data at rest, logs, backups, keyboards | Sensitive data in `SharedPreferences`/SQLite/logs, cloud backup exposure, keyboard cache | Are tokens excluded from plaintext local storage, system logs (`logcat`), and unencrypted backups? |
| **`MASVS-CRYPTO`** | Key management, algorithms, randomness | Hardcoded symmetric keys, broken ciphers/ECB, static IVs, predictable PRNGs | Are keys bound to Android Keystore/StrongBox or iOS Keychain/Secure Enclave without hardcoded secrets? |
| **`MASVS-AUTH`** | Local and session authentication | Bypassable local biometric checks, weak session invalidation, missing step-up auth | Does biometric auth enforce a cryptographic `CryptoObject` / `SecAccessControl` unlock rather than a hookable boolean? |
| **`MASVS-NETWORK`** | TLS, pinning, cleartext traffic | Cleartext HTTP allowed, disabled hostname/cert verification, missing or brittle pinning | Is TLS 1.2/1.3 enforced via `Network Security Config` / `ATS`, and are certificates pinned with backup pins? |
| **`MASVS-PLATFORM`** | IPC, WebViews, Deep Links, permissions | Exported components without permissions, hijackable Deep Links, unsafe `WebView` JS bridges | Are exported components, Deep Links/Universal Links, `WebView` JS bridges, and UI overlays locked down? |
| **`MASVS-CODE`** | Build hygiene, debug flags, dependencies | `android:debuggable="true"`, outdated native libs, unsafe deserialization, missing compiler mitigations | Are debug flags disabled, third-party SDKs current, and memory/IPC inputs strictly validated? |
| **`MASVS-RESILIENCE`** | Defense-in-depth anti-tamper controls | Missing integrity/attestation signals, trivial debugger or hook attachment | How does the app respond to root/jailbreak, `Frida` instrumentation, or binary repackaging paired with backend attestation? |
| **`MASVS-PRIVACY`** | Data minimization, consent, tracking | Excessive permissions, unconsented telemetry collection, hardware ID fingerprinting | Does the app minimize PII/device identifiers, honor user consent, and avoid leaking sensitive data to analytics SDKs? |

#### Android Architecture Internals

Android compiles Java/Kotlin source into Dalvik bytecode (`classes.dex`, `classes2.dex` inside a ZIP-structured `.apk` or split `.aab`), packaged alongside native JNI shared libraries (`lib/arm64-v8a/*.so`), compiled resources (`resources.arsc`), `res/xml/network_security_config.xml`, and binary-encoded `AndroidManifest.xml`. Every installed app runs under a dedicated Linux UID (`u0_a*`) enforced by discretionary filesystem permissions and strict SELinux domains (`untrusted_app`).

Key Android assessment surfaces include:

- **Application Components and IPC:**
  - **Activities:** UI screens launched via `Intent`. When `android:exported="true"` (explicitly or implicitly via an `<intent-filter>` prior to Android 12 enforcement, which now requires explicit `android:exported`), external apps can launch internal screens and pass crafted extras, bypassing local authentication screens.
  - **Broadcast Receivers:** Event listeners reacting to system or custom intents (`sendBroadcast()`). Unprotected receivers allow untrusted apps to alter application state or intercept implicit broadcasts containing sensitive tokens.
  - **Content Providers:** Structured data interfaces (`content://` URIs). Misconfigured `android:exported="true"`, overly broad `android:grantUriPermissions="true"`, or unparameterized `query()` / `openFile()` implementations expose SQL injection and arbitrary file read (`../` path traversal).
  - **Services:** Background execution components (`startService()` / `bindService()`) that leak privileged operations if exported without `signature`-level custom permissions.
- **Deep Links vs Verified App Links:** Standard custom URI schemes (`myapp://reset`) or unverified `http`/`https` intent filters allow malicious co-installed apps to intercept OAuth authorization codes or password-reset links via OS disambiguation hijacking. **Android App Links** mitigate hijacking by setting `android:autoVerify="true"` and verifying an HTTPS-served `/.well-known/assetlinks.json` file signed by the app's release certificate SHA-256 fingerprint.
- **WebViews:** Enabling `setJavaScriptEnabled(true)` combined with `addJavascriptInterface()`, `setAllowFileAccess(true)`, or `setAllowUniversalAccessFromFileURLs(true)` turns an open-redirect or Deep Link URL parameter into arbitrary local file read or Java-bridge method execution. Modern apps should prefer `WebViewAssetLoader` over `file://` URLs and restrict `shouldOverrideUrlLoading()` to exact allowlisted origins.
- **`Network Security Config` (`network_security_config.xml`):** Controls cleartext HTTP (`cleartextTrafficPermitted`), custom `<trust-anchors>`, and `<pin-set>` SPKI SHA-256 hashes. Leaving `<certificates src="user" />` inside `<base-config>` allows any user-installed CA certificate to intercept production TLS traffic without bypassing pinning.
- **Android Keystore and `EncryptedSharedPreferences`:** Hardware-backed **TEE / StrongBox** protects private key material against extraction even on rooted devices, whereas legacy hardcoded AES keys or unencrypted `SharedPreferences` are trivially dumped from `/data/data/<pkg>/shared_prefs/`. Note that biometric prompts implemented purely with `BiometricPrompt` success callbacks without binding a `CryptoObject` key can be bypassed in runtime memory using `Frida`.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_2_Android_Architecture_Internals.png" alt="Android Architecture Internals" width="500"/>

</td></tr></table>
</div>

#### Mobile Storage, Cryptography and Transport Security Matrix

| Surface | Vulnerable Pattern (`MASWE` Risk) | Hardened 2027 Architecture |
|---|---|---|
| **Android Local Storage** | Plaintext `SharedPreferences`, unencrypted SQLite, `adb backup` enabled (`allowBackup="true"`) | `EncryptedSharedPreferences` / SQLCipher backed by `AndroidKeyStore` + `allowBackup="false"` |
| **iOS Local Storage** | Secrets in `NSUserDefaults`, plist caches, or `kSecAttrAccessibleAlways` Keychain items | Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` + Secure Enclave keys |
| **Android TLS Policy** | `usesCleartextTraffic="true"` or `<certificates src="user" />` in release builds | `cleartextTrafficPermitted="false"`, system CAs only, plus SPKI `<pin-set>` with backup pin |
| **iOS TLS Policy (`ATS`)** | `NSAllowsArbitraryLoads = YES` or broad `NSExceptionDomains` disabling PFS | Strict default `ATS` (`TLS 1.2+` / `TLS 1.3` with forward secrecy) + SPKI pinning |
| **Biometric Auth** | Boolean `onAuthenticationSucceeded()` or `evaluatePolicy()` flag check only | `BiometricPrompt.CryptoObject` / `SecAccessControl.biometryCurrentSet` cryptographic unlock |

#### Example Hardened Android `network_security_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
    <domain-config>
        <domain includeSubdomains="true">api.example-lab.internal</domain>
        <pin-set expiration="2027-12-31">
            <pin digest="SHA-256">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=</pin>
            <pin digest="SHA-256">BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

#### iOS Architecture Internals

An iOS `.ipa` archive contains the `Payload/<App>.app` directory holding the compiled ARM64 **Mach-O** binary, `Info.plist`, embedded `.framework` bundles, `embedded.mobileprovision`, and code-signing **Entitlements** (defining Keychain access groups, App Groups, iCloud containers, and Associated Domains). iOS enforces strict sandbox isolation (`Seatbelt`), mandatory code signing, and hardware-backed Data Protection classes.

Key iOS assessment surfaces include:

- **Mach-O Binary Protections:** Inspect compiled binaries with `otool -hv` / `otool -l` / `rabin2 -I` for `PIE` (Position Independent Executable / ASLR), stack canaries (`___stack_chk_fail`), Automatic Reference Counting (`_objc_release`), and stripped debug symbols.
- **iOS Keychain and Data Protection:** Credentials belong in the **Keychain** (backed by the Secure Enclave where supported), never in `NSUserDefaults` or plaintext `.plist`/SQLite files inside `/var/mobile/Containers/Data/Application/<UUID>/`. Assessors inspect `kSecAttrAccessible` flags: attributes like `kSecAttrAccessibleAlways` or non-`ThisDeviceOnly` classes risk offline migration or backup exposure, while `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (or `BiometryCurrentSet` for high-value keys) tightens protection.
- **Custom URL Schemes vs Universal Links:** Custom schemes (`appname://auth`) suffer from first-registered-wins hijacking across apps. **Universal Links** require `applinks:<domain>` in Entitlements paired with a valid HTTPS `/.well-known/apple-app-site-association` JSON manifest matching the Apple Team ID and Bundle ID.
- **App Transport Security (ATS):** Defined in `Info.plist` under `NSAppTransportSecurity`. Setting `NSAllowsArbitraryLoads = YES` disables TLS enforcement globally; attackers check for overly broad `NSExceptionDomains` entries or `NSAllowsArbitraryLoadsInWebContent` exceptions permitting weak TLS versions.
- **Biometric Bypass Nuances:** Checking `LAContext.evaluatePolicy()` solely for a boolean `true` callback is vulnerable to `Frida` Objective-C/Swift return-value tampering. Secure implementations tie Keychain item retrieval directly to `SecAccessControl` flags (`biometryCurrentSet`) evaluated by the Secure Enclave before releasing the decryption key.

---

### 2.2 Enterprise Wireless Security (`802.1X` / `WPA3`)

Enterprise wireless assessments examine both **Layer 2 cryptographic framing** and **enterprise identity integration (`802.1X` / `EAP` / `RADIUS`)**.

#### WPA2-Enterprise vs WPA3-Enterprise vs Personal Modes

| Standard | Key Exchange / Auth | Management Frame Protection | Primary Assessment Focus |
|---|---|---|---|
| **`WPA2-PSK` (Personal)** | 4-Way Handshake / `PMKID` | `802.11w` (`PMF`) optional | Offline dictionary recovery of weak passphrases via `PMKID` or EAPOL 4-way handshake |
| **`WPA3-Personal` (`SAE`)** | Simultaneous Authentication of Equals (Dragonfly ECC) | `802.11w` (`PMF`) mandatory | Resists offline dictionary guessing; audit downgrade/transition-mode configs (`WPA2/WPA3` mixed) |
| **`WPA2-Enterprise`** | `802.1X` / `EAP` (`PEAP`, `TTLS`, `EAP-TLS`) | `802.11w` (`PMF`) optional | Evil-twin `PEAP-MSCHAPv2` credential capture/relay if supplicant fails to pin RADIUS CA and `CN`/`SAN` |
| **`WPA3-Enterprise`** | `802.1X` / `EAP` (plus optional **192-bit mode**) | `802.11w` (`PMF`) mandatory | **192-bit suite** mandates `GCMP-256`, `BIP-GMAC-256`, `HMAC-SHA384`, and `ECDSA P-384` / `RSA-3072`; audit legacy `PEAP` fallback |

#### `802.1X` / `EAP` Authentication Flows and Certificate Misconfigurations

In `802.1X`, three roles interact before the switch or Access Point opens a network port beyond uncontrolled EAPOL frames:
1. **Supplicant** (laptop, mobile device, or IoT endpoint requesting access).
2. **Authenticator** (wireless AP or controller forwarding EAP messages encapsulated inside `RADIUS` packets).
3. **Authentication Server** (`RADIUS`, Windows Network Policy Server [NPS], Cisco ISE, or `FreeRADIUS` validating identity against Active Directory or enterprise PKI).

Two dominant enterprise EAP patterns carry radically different risk profiles:

- **`PEAP-MSCHAPv2` / `EAP-TTLS` (Server-Certificate Tunnel + Password):** The RADIUS server presents an X.509 certificate to establish an outer TLS tunnel, inside which the client sends an `MSCHAPv2` challenge-response (derived from the user's NT hash) or PAP password. **Critical flaw:** When endpoints are configured manually or via incomplete MDM profiles that omit strict **Trusted Root CA pinning** and **RADIUS server `CN`/`SAN` validation** (or permit "Trust on First Use" user prompts), an authorized assessor broadcasting an evil-twin SSID (`hostapd-mana`) intercepts the outer TLS handshake with a self-signed certificate and captures the `MSCHAPv2` NetNTLMv1-equivalent challenge-response for offline cracking or authorized relay evaluation.
- **`EAP-TLS` (Mutual Certificate Authentication):** Both the RADIUS server and every managed endpoint authenticate using X.509 client/server certificates provisioned by enterprise PKI / MDM. Even if a user connects to a rogue AP, no password hash leaves the device, and the client aborts if the RADIUS server certificate fails validation. Assessments focus on stolen or exportable client private keys, missing certificate revocation (`CRL`/`OCSP`), or legacy fallback SSIDs still allowing `PEAP`.
- **Management Frame Protection (`802.11w` / `PMF`):** Without `PMF` enabled (`Required`), unauthenticated deauthentication and disassociation frames allow attackers to force client reconnects and capture handshakes or steer clients toward stronger evil-twin RSSI. `WPA3` mandates `PMF`, stopping unauthenticated management-frame spoofing at Layer 2.

#### `802.1X` `PEAP-MSCHAPv2` vs `EAP-TLS` Exchange Flow

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_3_802.1X_PEAP-MSCHAPv2_vs_EAP-TLS_Exchange_Flow.png" alt="802.1X PEAP-MSCHAPv2 vs EAP-TLS Exchange Flow" width="1000"/>

</td></tr></table>
</div>

#### Enterprise `802.1X` Supplicant Configuration Audit Matrix

| Endpoint OS / Profile | Common Misconfiguration Audited | Hardened Enterprise Baseline |
|---|---|---|
| **Windows (`GPO` / `Intune`)** | Unchecked `Verify the server's identity by validating the certificate` or `Notify user` enabled | Enforce `EAP-TLS` + pinned internal Root CA + explicit `RADIUS` FQDN + `Do not prompt user` |
| **macOS / iOS (`.mobileconfig`)** | Missing `PayloadCertificateAnchorUUID` or wildcard `TLSTrustedServerNames` | Pin enterprise CA UUID + exact `RADIUS` server `SAN` inside signed MDM profile |
| **Android (`Enterprise Wi-Fi`)** | `Do not validate` CA option (legacy devices) or missing `Domain` suffix match | Enforce system/MDM CA certificate + exact `Domain` match (`radius.corp-lab.internal`) |
| **Linux (`NetworkManager` / `wpa_supplicant`)** | Missing `ca_cert=` and `domain_suffix_match=` directives in profile | Configure `eap=TLS`, `ca_cert=`, `altsubject_match=`, and client key encrypted in TPM/keyring |

> **Tooling Hygiene Note (2027):** Legacy `P0cL4bs/WiFi-Pumpkin` was deprecated and archived in 2020 and is **explicitly excluded** from this roadmap. Track E relies strictly on actively maintained wireless tools (`aircrack-ng`, `hcxdumptool`, `hcxtools`, `hashcat`, and `hostapd-mana`).

---

### 2.3 Hardware, Embedded and IoT Firmware Reverse Engineering

Physical and firmware audits require understanding both low-level hardware buses and embedded operating system layouts.

#### Common Hardware Debug and Flash Interfaces

| Interface | Key Pins / Signals | Typical Voltage | Primary Assessment Use |
|---|---|---|---|
| **`UART`** | `TX`, `RX`, `GND` (3 wires; never connect `VCC` to target) | `3.3V` or `1.8V` | Interactive bootloader (`U-Boot`) and Linux root serial console access, boot log capture (`115200 8N1` typical) |
| **`JTAG`** | `TCK`, `TMS`, `TDI`, `TDO`, `TRST`, `GND` | `3.3V` or `1.8V` | Boundary scan, CPU halt/step debugging, SRAM/flash memory dumping via `OpenOCD` |
| **`SWD`** | `SWDIO`, `SWCLK`, `GND` (2-pin ARM debug) | `3.3V` or `1.8V` | Debugging and extracting flash from ARM Cortex-M microcontrollers when full `JTAG` pins are absent |
| **`SPI`** | `MOSI`, `MISO`, `CLK`, `CS`, `GND` | `3.3V` or `1.8V` | High-speed reading/writing of external SOIC-8 / WSON-8 NOR flash chips via `flashrom` |
| **`I2C`** | `SDA`, `SCL`, `GND` (pull-up resistors) | `3.3V` or `1.8V` | Reading small configuration EEPROMs, sensor buses, and crypto-companion chip traffic via logic analyzer |

#### Flash Extraction, Unpacking and Emulation Internals

1. **Non-Invasive vs Invasive Acquisition:** Begin by inspecting official vendor firmware updates (`.bin`, `.img`, `.pkg`) or capturing OTA download URLs during device setup. When firmware images are encrypted or unavailable, identify the board's `UART` console (via multimeter continuity/voltage transitions and logic analyzer baud-rate measurement with `sigrok` / `PulseView`) or extract the external `SPI` NOR flash chip using `flashrom` with an SOIC-8 clip (holding the main SoC in reset if needed, or desoldering with hot air when bus contention corrupts reads).
2. **Bootloader (`U-Boot`) Manipulation:** On devices with an interactive `UART` prompt, interrupting boot (`Hit any key to stop autoboot`) often exposes `U-Boot` commands (`printenv`, `md`, `setenv`, `bootm`). Setting kernel `bootargs` temporarily (`init=/bin/sh` or `single`) in RAM without writing persistent flash grants clean root inspection on unlocked bootloaders.
3. **Firmware Unpacking (`Binwalk v3`):** Written in Rust (`ReFirmLabs/binwalk`), `Binwalk v3` parses container headers (`uImage`, `TRX`, `FIT`), compression streams (`LZMA`, `gzip`, `xz`, `zstd`), and embedded filesystems (`squashfs`, `ubifs`, `jffs2`, `cramfs`) cleanly and quickly without Python dependency friction. Always inspect entropy plots first: flat near-`1.0` entropy across the entire file signals encryption or raw compression rather than an unencrypted filesystem.
4. **Filesystem Triage and Update Verification:** Inside extracted root filesystems, examine `/etc/passwd`, `/etc/shadow`, `/etc/init.d/*`, `systemd` units, web-server configurations (`lighttpd`, `nginx`, `uhttpd`), hardcoded private keys/certificates, and OTA update scripts (`opkg`, `swupdate`, custom `curl` + `dd` updaters) for missing signature verification, replay/downgrade vulnerabilities, or command injection in update metadata.
5. **Emulation and Binary Analysis (`QEMU` + `Ghidra 12.x`):** Cross-compiled MIPS, ARM, and RISC-V ELF binaries cannot execute natively on an x86_64 host. **`QEMU` user-mode** (`qemu-mipsel-static`, `qemu-arm-static` inside `chroot`) lets you run individual IoT CGI/HTTP binaries quickly (`chroot ./rootfs /usr/bin/qemu-arm-static ./usr/sbin/httpd`), while **full-system `QEMU` emulation** (or automated firmware frameworks like `EMBA`) boots kernel + rootfs to expose network daemons for dynamic fuzzing and web testing. Load high-value proprietary binaries, custom crypto routines, and `U-Boot` stages into **`Ghidra 12.x`** to map NVRAM getters (`nvram_get`), `system()`/`popen()`/`strcpy()` sinks, and hardcoded backdoor credentials.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_4_Flash_Extraction_Unpacking_and_Emulation_Internals.png" alt="Flash Extraction, Unpacking and Emulation Internals" width="400"/>

</td></tr></table>
</div>

#### `QEMU` & `Ghidra 12.x` Embedded Binary Triage Checklist

| Step | Technique / Command | Purpose |
|---|---|---|
| **1. Architecture & Endianness** | `readelf -h <binary>` / `file <binary>` | Confirm ARM/MIPS/RISC-V, 32-bit vs 64-bit, little (`LSB`) vs big (`MSB`) endian, and dynamic linker path |
| **2. User-Mode `QEMU` `chroot`** | `cp $(which qemu-mipsel-static) ./rootfs/usr/bin/` | Emulate standalone daemons quickly; bind `/proc` and `/dev` or shim missing `nvram_get()` via `LD_PRELOAD` |
| **3. Bare-Metal `Ghidra 12.x` Base** | Inspect reset vector / vector table & string offsets | Set correct ROM base address (for example `0x08000000` on STM32) and import vendor SVD files for MMIO registers |
| **4. Sink-to-Source Audit** | Trace `recv`/`getenv`/`nvram_get` into `system`/`sprintf` | Identify pre-auth command injection, stack buffer overflows, and hardcoded diagnostic accounts |

#### Recommended Track E Hardware Bench Starter Kit (Optional Physical Lab)

| Equipment | Purpose in Track E | Safety / Buying Note |
|---|---|---|
| **Digital Multimeter (Continuity + DC Volts)** | Identify `GND` planes, verify `1.8V`/`3.3V`/`5V` rails, and probe inactive pads | Always verify board voltage *before* attaching any USB adapter |
| **`FT232H` / `CP2102` USB-to-Serial + `1.8V` Shifter** | Interface with `UART`, `SPI`, and `JTAG`/`SWD` headers via `screen`/`minicom`/`OpenOCD` | Never connect the adapter `VCC` pin to a separately powered PCB |
| **8-Channel Logic Analyzer (`sigrok`/`PulseView`)** | Measure exact `UART` baud rates and decode `SPI`/`I2C` transactions visually | Confirm ground clip is attached to board `GND` prior to sampling |
| **SOIC-8 Test Clip + `flashrom`** | Non-destructive in-circuit reading of external 8-pin `SPI` NOR flash packages | Verify two identical SHA-256 reads; hold SoC in reset if bus contention occurs |

---

## 3. Repeatable Methodology

### Phase A: Mobile Application Assessment Workflow

1. **Static Unpacking and Manifest Audit:**
   - Unpack Android APKs with `Apktool` (preserving decoded `AndroidManifest.xml` and Smali) and decompile to Java/Kotlin with `jadx`. On iOS, extract the `.ipa` (`unzip`), dump entitlements (`codesign -d --entitlements :-` or `ldid -e`), and inspect `Info.plist` + Mach-O imports.
   - Run automated manifest/component checks (such as the Python auditor below) and verify all `MASVS-STORAGE`, `MASVS-NETWORK`, and `MASVS-PLATFORM` controls manually rather than trusting automated scanner scores.
2. **Dynamic Instrumentation (`Frida` + `objection`) and Traffic Interception:**
   - Route device traffic through `mitmproxy`, `Burp Suite`, or `Caido` with the proxy CA installed on a rooted Android emulator/test device or jailbroken iOS device.
   - Where certificate pinning or root detection blocks observation during an authorized assessment, attach `Frida` (`frida -U -f com.example.labapp -l hook.js`) or `objection` (`objection -g com.example.labapp explore`) to inspect trust-manager validation, trace cryptographic inputs before encryption, and verify whether backend APIs enforce authorization independently of client controls.
3. **IPC and Backend Chaining:**
   - Trigger exported Activities, Deep Links (`adb shell am start -W -a android.intent.action.VIEW -d "labapp://callback?next=https://10.10.20.50"`), and Content Providers (`adb shell content query --uri content://com.example.labapp.provider/users`) from an unprivileged test context to prove cross-app data leak or intent-redirection impact.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_5_Phase_A_Mobile_Application_Assessment_Workflow.png" alt="Phase A: Mobile Application Assessment Workflow" width="300"/>

</td></tr></table>
</div>

#### Rapid Mobile Runtime Inspection Commands (`Frida` / `objection` / `adb`)

```text
# List running mobile processes and attach objection for authorized MASTG runtime checks
frida-ps -Uai
objection -g com.example.labapp explore

# Inside objection: inspect keystore/keychain, disable common pinning wrappers, and watch classes
android keystore list
android sslpinning disable
ios keychain dump
ios sslpinning disable

# Invoke an exported Android Activity or Content Provider from adb to verify IPC isolation
adb shell am start -n com.example.labapp/.ui.AdminDebugActivity
adb shell content query --uri content://com.example.labapp.provider/tokens

# Inspect iOS Mach-O protections, Info.plist ATS, and Entitlements on macOS/Linux
otool -hv Payload/LabApp.app/LabApp
codesign -d --entitlements :- Payload/LabApp.app
plutil -p Payload/LabApp.app/Info.plist
```

#### Code Pattern 1: Authorized `Frida` JavaScript Hook Template (TLS & Runtime Method Tracer)

Use this template on an authorized test device to observe Android TLS trust checks and trace specific runtime method arguments without modifying the APK on disk:

```javascript
/* Authorized Track E lab script: trace Android TrustManagerImpl and a target method */
Java.perform(function () {
    console.log("[*] Track E Frida instrumentation attached");

    try {
        var TrustManagerImpl = Java.use("com.android.org.conscrypt.TrustManagerImpl");
        TrustManagerImpl.verifyChain.implementation = function (
            untrustedChain,
            trustAnchorChain,
            host,
            clientAuth,
            ocspData,
            tlsSctData
        ) {
            console.log("[TLS] verifyChain observed for host: " + host);
            /* For authorized lab testing against an owned intercepting proxy only */
            return untrustedChain;
        };
        console.log("[+] Hooked TrustManagerImpl.verifyChain");
    } catch (err) {
        console.log("[-] TrustManagerImpl hook skipped: " + err.message);
    }

    try {
        var TargetCrypto = Java.use("com.example.labapp.security.TokenSigner");
        TargetCrypto.signPayload.implementation = function (payload) {
            console.log("[TRACE] signPayload input: " + payload);
            var result = this.signPayload(payload);
            console.log("[TRACE] signPayload output: " + result);
            return result;
        };
        console.log("[+] Hooked TokenSigner.signPayload");
    } catch (err) {
        console.log("[-] Target class not loaded in this app: " + err.message);
    }
});
```

#### Code Pattern 2: Python `AndroidManifest.xml` Exported-Component & Config Auditor

Run this stdlib Python 3 script against an `Apktool`-decoded manifest (`apktool d target.apk -o decoded_app`) to surface exported IPC components without `android:permission`, cleartext/backup flags, and browsable Deep Links:

```python
#!/usr/bin/env python3
"""Audit decoded AndroidManifest.xml files for MASVS-PLATFORM and MASVS-STORAGE risks."""

import argparse
from pathlib import Path
import xml.etree.ElementTree as ET

ANDROID_NS = "{http://schemas.android.com/apk/res/android}"
COMPONENT_TAGS = ("activity", "activity-alias", "service", "receiver", "provider")


def attr(elem: ET.Element, name: str, default: str = "") -> str:
    return elem.attrib.get(f"{ANDROID_NS}{name}", default)


def has_intent_filter(elem: ET.Element) -> bool:
    return elem.find("intent-filter") is not None


def extract_browsable_schemes(elem: ET.Element) -> list[str]:
    schemes: list[str] = []
    for intent_filter in elem.findall("intent-filter"):
        categories = {attr(c, "name") for c in intent_filter.findall("category")}
        if "android.intent.category.BROWSABLE" not in categories:
            continue
        for data in intent_filter.findall("data"):
            scheme = attr(data, "scheme")
            host = attr(data, "host")
            if scheme:
                schemes.append(f"{scheme}://{host}" if host else f"{scheme}://")
    return schemes


def audit_manifest(manifest_path: Path) -> None:
    tree = ET.parse(manifest_path)
    root = tree.getroot()
    package = root.attrib.get("package", "unknown")
    app = root.find("application")
    if app is None:
        raise ValueError("Missing <application> element in manifest")

    print(f"Package: {package}")
    for flag in ("debuggable", "allowBackup", "usesCleartextTraffic"):
        val = attr(app, flag, "unset")
        print(f"  [APP] android:{flag} = {val}")

    net_cfg = attr(app, "networkSecurityConfig", "unset")
    print(f"  [APP] android:networkSecurityConfig = {net_cfg}")

    print("\nExported / IPC Component Findings:")
    for tag in COMPONENT_TAGS:
        for comp in app.findall(tag):
            name = attr(comp, "name", "unnamed")
            exported = attr(comp, "exported")
            perm = attr(comp, "permission")
            implicit_export = exported == "" and has_intent_filter(comp)
            if exported.lower() == "true" or implicit_export:
                status = "UNPROTECTED" if not perm else f"permission={perm}"
                print(f"  [{tag.upper()}] {name} -> exported ({status})")
                for uri in extract_browsable_schemes(comp):
                    print(f"      [DEEPLINK] Browsable URI pattern: {uri}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Audit decoded AndroidManifest.xml")
    parser.add_argument("manifest", type=Path, help="Path to decoded AndroidManifest.xml")
    args = parser.parse_args()
    audit_manifest(args.manifest)


if __name__ == "__main__":
    main()
```

### Phase B: Enterprise Wireless Assessment Workflow (Authorized Lab / Client Scope)

1. **Passive Survey and Cryptographic Posture Check:**
   - Capture beacon and probe frames on your authorized test SSID channel (`hcxdumptool` or `airodump-ng`) to verify cipher suites (`CCMP`/`GCMP-256`), `AKM` types (`SAE`, `802.1X`, `FT-802.1X`), and whether **`802.11w` (`PMF`)** is enforced (`Required` vs `Optional`/`Disabled`).
2. **Supplicant Certificate-Validation Audit (`EAP-TLS` vs `PEAP`):**
   - Inside an authorized test zone with a dedicated test device, evaluate `hostapd-mana` on the target corporate SSID (`lab-corp-wifi`) to test whether managed supplicants reject an untrusted CA and mismatched `CN`/`SAN`. Record the exact OS/MDM profile behavior (Windows GPO, macOS `.mobileconfig`, Android/iOS MDM).
3. **`PMKID` / Transition-Mode Verification:**
   - For guest or branch `PSK` SSIDs, verify whether `PMKID` or 4-way handshakes can be captured (`hcxdumptool` -> `hcxpcapngtool` -> `hashcat` mode `22000`) and confirm `WPA3-SAE` does not silently downgrade weak passphrases via `WPA2/WPA3` transition mode.

```text
# Representative authorized lab PMKID -> hashcat conversion workflow (never target unowned SSIDs)
hcxdumptool -i wlan0mon -w lab_capture.pcapng --rds=1
hcxpcapngtool -o lab_hashes.hc22000 lab_capture.pcapng
hashcat -m 22000 lab_hashes.hc22000 /usr/share/wordlists/rockyou.txt
```

### Phase C: Hardware and Firmware Extraction Workflow

1. **Board Reconnaissance:** Photograph top and bottom PCB layers, read SoC and flash chip markings, verify voltage rails with a multimeter, and probe candidate 3-pin/4-pin `UART` headers or `SWD`/`JTAG` pads (`10k` pull-up/GND checks before connecting adapters).
2. **Firmware Acquisition and Extraction:** Dump `SPI` flash via `flashrom` (`flashrom -p ch341a_spi -r dump1.bin` and compare SHA-256 against `dump2.bin` to confirm zero bit-flip corruption) or inspect vendor update images with `Binwalk v3`.
3. **Filesystem Triage, Emulation and Binary Auditing:** Run an automated secret and service audit across the extracted rootfs (see Bash pipeline below), identify exposed network daemons (`httpd`, `upnpd`, `cwmp`), emulate target binaries in `QEMU`, and reverse-engineer command handlers in `Ghidra 12.x`.

#### Code Pattern 3: Bash `Binwalk v3` Extraction & Filesystem Secret-Audit Pipeline

Run this Bash script on an authorized firmware image to unpack filesystems with `Binwalk v3` and surface high-signal secrets, startup services, and target ELF architectures:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 1 || $# -gt 2 ]]; then
    echo "Usage: $0 <firmware.bin> [output_dir]" >&2
    exit 1
fi

FIRMWARE="$1"
OUT_DIR="${2:-./fw_extracted}"

if [[ ! -f "$FIRMWARE" ]]; then
    echo "Error: Firmware file not found: $FIRMWARE" >&2
    exit 1
fi

mkdir -p "$OUT_DIR"
echo "[*] Step 1: Running Binwalk v3 signature and extraction scan..."
binwalk -e -C "$OUT_DIR" "$FIRMWARE"

echo "[*] Step 2: Checking for shadow hashes, SSH/TLS private keys, and shell configs..."
find "$OUT_DIR" -type f \( -name "shadow*" -o -name "passwd*" -o -name "*.key" -o -name "*.pem" -o -name "*.p12" \) 2>/dev/null | head -n 40

echo "[*] Step 3: Checking startup scripts for telnetd, dropbear, or debug flags..."
grep -RInE "(telnetd|dropbear|sshd|uart|debug|nvram_get)" "$OUT_DIR" 2>/dev/null | head -n 40 || true

echo "[*] Step 4: Detecting embedded secret patterns (API keys, passwords, private blocks)..."
grep -RInE "(BEGIN (RSA|EC|OPENSSH) PRIVATE KEY|password=|passwd=|api_key=|secret=)" "$OUT_DIR" 2>/dev/null | head -n 40 || true

echo "[*] Step 5: Sampling ELF binary architectures for QEMU / Ghidra setup..."
find "$OUT_DIR" -type f -executable -exec file {} + 2>/dev/null | grep -i "ELF" | head -n 20 || true
echo "[+] Firmware triage complete under: $OUT_DIR"
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

| Resource | Domain Focus | Practice Scope | Link |
|---|---|---|---|
| **OWASP MAS Crackmes** | Android & iOS | Official anti-tamper, root/jailbreak, and obfuscation crackmes mapped to `MASTG` | [OWASP MAS Crackmes](https://mas.owasp.org/crackmes/) |
| **OWASP MASTG Demos** | Android & iOS | Official `MASWE`-mapped Kotlin and Swift vulnerable demo apps covering storage, crypto, auth, IPC, and pinning | [OWASP MASTG](https://github.com/OWASP/mastg) |
| **Allsafe Android** | Android | Modern Kotlin vulnerable lab covering Deep Links, Content Providers, Firebase misconfigs, WebViews, TLS pinning, and native `.so` analysis | [Allsafe Android](https://github.com/t0thkr1s/allsafe-android) |
| **DIVA Android** | Android | Classic foundational labs for `SharedPreferences`, SQLite storage, input validation, and access control | [DIVA Android](https://github.com/payatu/diva-android) |
| **Android Studio AVD & Corellium Docs** | Android & iOS | Local rooted/unrooted AVD emulation (`x86_64`/`ARM64`) plus Corellium mobile virtualization research guides | [Android Studio](https://developer.android.com/studio) / [Corellium](https://www.corellium.com/) |
| **Local `QEMU` + `Binwalk v3` + `EMBA` Firmware Lab** | Embedded / IoT | Extract and emulate open-source Linux router firmware locally inside `QEMU` without external hardware | [QEMU](https://www.qemu.org/) / [EMBA](https://github.com/e-m-b-a/emba) |
| **Local `mac80211_hwsim` + `FreeRADIUS` Lab** | Enterprise Wireless | Zero-RF virtual Wi-Fi radios in Linux testing `WPA3`, `PMF`, `EAP-TLS`, and `PEAP` cert validation safely | [hostapd-mana](https://github.com/sensepost/hostapd-mana) |
| **TryHackMe Checklist** | Cross-Domain | Check curated mobile, wireless, and IoT rooms tracked in our verified repo list | [Free TryHackMe Checklist](../resources/tryhackme-rooms.md) |

### Paid Fast-Track

| Platform / Credential | Focus | Why It Accelerates Mastery | Link |
|---|---|---|---|
| **Hack The Box Academy** | Mobile & Wireless | Structured Android/iOS pentesting modules with browser-hosted environments and guided `Frida` labs | [HTB Academy](https://academy.hackthebox.com/) |
| **Mobile Hacking Lab** | Android & iOS | Dedicated cloud mobile labs covering modern `MASVS` vulnerabilities, RCEs, Deep Link chains, and iOS binaries | [Mobile Hacking Lab](https://www.mobilehackinglab.com/) |
| **OffSec `PEN-210` (`OSWP`)** | Wireless | Hands-on wireless assessment methodology, `802.11` protocol attacks, and `aircrack-ng` exam workflow | [OffSec PEN-210](https://www.offsec.com/courses/pen-210/) |
| **Attify IoT Exploitation** | Embedded / IoT | Hardware-focused training and physical IoT lab kits (`UART`, `JTAG`, `SPI`, Zigbee/BLE, firmware RE) | [Attify](https://www.attify.com/) |

---

## 5. Modern 2027 Active Tooling

Every tool below is actively maintained and replaces legacy/archived scripts across mobile, wireless, and hardware engagements:

| Tool | Domain | Purpose & 2027 Status | Source |
|---|---|---|---|
| **`Frida`** | Mobile / Native | Dynamic binary instrumentation for Android, iOS, and embedded Linux hooking | [frida/frida](https://github.com/frida/frida) |
| **`objection`** | Mobile | Runtime mobile exploration toolkit powered by `Frida` for rapid `MASTG` verification | [sensepost/objection](https://github.com/sensepost/objection) |
| **`MobSF`** | Mobile | Automated static/dynamic triage framework for APK, AAB, and IPA binaries | [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| **`jadx`** | Android | Dex-to-Java decompiler with cross-reference search and resource inspection | [skylot/jadx](https://github.com/skylot/jadx) |
| **`Apktool`** | Android | Lossless APK unpacking, `AndroidManifest.xml` decoding, and Smali patching | [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) |
| **`mitmproxy` / `Burp Suite` / `Caido`** | Mobile / API | Intercepting TLS proxies for REST, GraphQL, gRPC, and WebSocket inspection | [mitmproxy](https://github.com/mitmproxy/mitmproxy) / [Burp](https://portswigger.net/burp) / [Caido](https://caido.io/) |
| **`Binwalk v3`** | Firmware | Fast Rust-based firmware signature scanner and recursive filesystem extractor (replaces legacy Python v2) | [ReFirmLabs/binwalk](https://github.com/ReFirmLabs/binwalk) |
| **`EMBA`** | Firmware | Automated embedded Linux firmware analyzer combining `Binwalk`, `QEMU`, and CVE/binary checks | [e-m-b-a/emba](https://github.com/e-m-b-a/emba) |
| **`FACT_core`** | Firmware | Modular Firmware Analysis and Comparison Tool for large-scale IoT binary and certificate triage | [fkie-cad/FACT_core](https://github.com/fkie-cad/FACT_core) |
| **`Ghidra 12.x`** | Binary / Firmware | Disassembly, decompilation, and SVD peripheral-map analysis for ARM, MIPS, and RISC-V | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) |
| **`flashrom`** | Hardware | Open-source programmer utility for reading and verifying `SPI`/`LPC`/`FWH` flash chips | [flashrom/flashrom](https://github.com/flashrom/flashrom) |
| **`OpenOCD` / `sigrok PulseView`** | Hardware | On-chip `JTAG`/`SWD` debugging and multi-channel logic analyzer protocol decoding | [openocd-org/openocd](https://github.com/openocd-org/openocd) / [sigrok](https://sigrok.org/) |
| **`aircrack-ng`** | Wireless | Core `802.11` frame capture, `airmon-ng` monitor management, and packet injection suite | [aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) |
| **`hcxdumptool` & `hcxtools`** | Wireless | Modern low-noise `PMKID`/EAPOL capture and `22000` hash conversion utilities | [hcxdumptool](https://github.com/ZerBea/hcxdumptool) / [hcxtools](https://github.com/ZerBea/hcxtools) |
| **`hashcat`** | Wireless | GPU-accelerated `WPA`/`PMKID` (`-m 22000`) and `NetNTLMv1`/`MSCHAPv2` auditing | [hashcat/hashcat](https://github.com/hashcat/hashcat) |
| **`hostapd-mana`** | Wireless | Maintained rogue-AP / `802.1X` supplicant testing framework (replaces archived `P0cL4bs/WiFi-Pumpkin`) | [sensepost/hostapd-mana](https://github.com/sensepost/hostapd-mana) |
| **`bettercap`** | Wireless / BLE | Modular Wi-Fi, BLE, and local network reconnaissance and MITM framework | [bettercap/bettercap](https://github.com/bettercap/bettercap) |

---

## 6. Blue-Team Detection, Telemetry and Hardening

Elite Track E operators deliver concrete defensive telemetry and architectural fixes alongside offensive PoCs.

### Mobile Hardening & MDM/MAM Telemetry

- **Cryptographic Pinning and Attestation:** Pin leaf or intermediate **Subject Public Key Info (SPKI)** hashes with at least one backup pin rotated before expiry, and back sensitive API endpoints with server-verified **Google Play Integrity API** verdicts and **Apple App Attest** assertions rather than trusting client-side root/jailbreak booleans alone.
- **Hardware-Backed Keys & IPC Lockdown:** Bind authentication keys to StrongBox/TEE (`AndroidKeyStore`) or iOS Secure Enclave (`SecAccessControl.biometryCurrentSet`), set `android:exported="false"` by default, validate Universal Links (`apple-app-site-association`) and App Links (`assetlinks.json`) manifests, and strip JavaScript bridges from untrusted `WebView` origins.
- **Enterprise MDM/MAM Visibility:** Monitor Microsoft Intune, Jamf, and Mobile Threat Defense (MTD) telemetry for user-installed root CA certificates, developer-mode/USB debugging activation, rooted/jailbroken integrity failures, and suspicious sideloaded package hashes.

### Enterprise Wireless Detection & RADIUS/NPS Hardening

- **Migrate to `EAP-TLS` + `WPA3-Enterprise`:** Replace password-based `PEAP-MSCHAPv2` with mutual-certificate `EAP-TLS` provisioned via MDM (SCEP/PKCS), enforce **`802.11w` (`PMF`) Required**, and push explicit trusted Root CA and exact `RADIUS` server `CN`/`SAN` validation rules so endpoints reject unknown certificates silently with zero user prompt.
- **RADIUS / NPS Telemetry:** Forward `RADIUS` logs and Windows Network Policy Server (NPS) Event IDs (`6272` access granted, `6273` access denied, `6278` full access) into SIEM correlation rules to catch brute-force spraying, expired certificate spikes, and anomalous roaming locations.
- **WIDS / WIPS Visibility:** Alert on unauthorized BSSIDs broadcasting corporate SSIDs (evil-twin beacons), sudden `802.11` deauthentication bursts (when `PMF` is absent), and anomalous EAP identity probing (`anonymous@domain` loops).

### Embedded and IoT Firmware Hardening

- **Boot & Debug Lockdown:** Enable Secure Boot (verified signature chain from immutable BootROM through bootloader and `dm-verity` rootfs) and permanently burn `eFuses`/OTP bits on production silicon to disable `JTAG`/`SWD` and interactive `UART` shells.
- **Cryptographically Signed OTA Updates:** Sign firmware packages asymmetrically (e.g., `Ed25519` or `ECDSA`) with keys stored in hardware HSMs (never on the device), validate signatures *before* unpacking or writing flash, and enforce monotonic anti-rollback version counters.
- **Network Telemetry & Micro-Segmentation:** Isolate IoT devices onto dedicated VLANs with strict egress allowlists and monitor `Suricata`/`Zeek` telemetry for unexpected outbound DNS/TLS connections, cleartext Telnet/HTTP callbacks, or anomalous lateral SMB/SSH scanning from embedded MAC addresses.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-e-mobile-hardware-and-iot.md/Diagram_6_Blue-Team_Detection_Telemetry_and_Hardening.png" alt="Blue-Team Detection, Telemetry and Hardening" width="1000"/>

</td></tr></table>
</div>

| Domain | Key Defensive Control | High-Signal Telemetry Source |
|---|---|---|
| **Mobile Apps** | Play Integrity / App Attest + SPKI pinning + Keystore/Enclave binding | Backend attestation verdict logs + MDM/MTD tamper & user-CA alerts |
| **Enterprise Wi-Fi** | `WPA3-Enterprise` + `EAP-TLS` + MDM CA/`CN`/`SAN` pinning + `PMF` | Windows NPS Event IDs (`6272`/`6273`/`6278`), Cisco ISE & WIDS rogue-AP alerts |
| **Embedded / IoT** | Secure Boot + burned `JTAG`/`SWD` fuses + signed OTA + VLAN egress rules | `Suricata`/`Zeek` anomalous egress DNS/TLS & lateral scan alerts on IoT VLAN |

---

## 7. Mastery Capstone Project (Capstone ME)

**Project Name:** **Mobile MASVS Audit, Firmware Extraction & Enterprise Wireless Hardening Dossier**

Complete all four weekly milestones inside your local isolated lab (`Android Studio AVD` / `Allsafe Android` or `OWASP MAS Crackme`, `Binwalk v3` + `QEMU` + `Ghidra 12.x` on an open-source router firmware image, and a virtual `mac80211_hwsim` + `FreeRADIUS` + `hostapd-mana` `802.1X` testbed):

| Week | Milestone | Concrete Deliverable |
|---|---|---|
| **Week 1** | Mobile Static & Manifest Audit | Full `OWASP MASVS v2.1.0` + `MASWE` mapping of a target APK/IPA, `jadx`/`Apktool` findings, and Python `AndroidManifest.xml` audit output |
| **Week 2** | `Frida` Dynamic Instrumentation & API Chain | Working `Frida` script demonstrating runtime observation of TLS pinning/biometrics/IPC and chaining a client-side flaw to a backend API test |
| **Week 3** | Firmware Extraction, Emulation & RE | `Binwalk v3` rootfs extraction, `QEMU` emulation of a target daemon, and `Ghidra 12.x` root-cause write-up of a hardcoded secret or command-handling bug |
| **Week 4** | Enterprise `802.1X` Audit & Hardening Dossier | Virtual `802.1X` (`PEAP` vs `EAP-TLS` + `PMF`) validation log, `RADIUS` Event ID mapping, and an executive/engineering remediation dossier (`CVSS v4.0`) |

### Capstone `ME` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **Mobile `MASVS v2.1.0` & `Frida` Rigor** | Maps findings accurately to `MASVS v2.1.0` + `MASWE` IDs and delivers a reproducible `Frida` script + IPC/API proof | Relies solely on automated `MobSF` summary scores without manual `jadx`/`Frida` verification |
| **Firmware & Binary Reachability** | Extracts filesystem cleanly (`Binwalk v3`), verifies emulation or `Ghidra 12.x` decompilation, and proves reachable exploit/secret impact | Lists generic `strings` output without verifying execution context or file permissions |
| **Enterprise `802.1X` / `WPA3` Accuracy** | Demonstrates exact supplicant certificate-pinning behavior (`EAP-TLS` vs `PEAP`) and `PMF` posture inside an isolated testbed | Confuses `WPA2-PSK` dictionary cracking with `802.1X` enterprise identity auditing or tests unauthorized RF |
| **Defensive Telemetry & Hardening** | Specifies concrete Play Integrity/App Attest, `EAP-TLS` MDM pinning, `RADIUS` Event IDs, and Secure Boot / signed-OTA fixes | Provides vague remediation ("enable encryption" or "hide SSID") |
| **Authorization & Safety Hygiene** | Enforces 100% lab-scoped RF isolation (`mac80211_hwsim` / shielded testbed) and clean non-production test data | Transmits active wireless attack frames into public airspace or tests out-of-scope production APIs |

---

## 8. Common Mobile, Wireless and Hardware Pitfalls

1. **Treating Client-Side Root/Jailbreak Detection or Pinning as a Security Boundary:** Anti-tamper checks raise attacker cost but never stop a determined operator holding the physical device. Always enforce authorization, rate limits, and attestation (`Play Integrity` / `App Attest`) on the backend server.
2. **Trusting `MobSF` Automated Scores Without Dynamic Verification:** Static scanners miss dynamic `WebView` JS bridges, runtime-loaded DEX/native `.so` logic, and multi-step business logic flaws, while flagging benign boilerplate strings. Always verify statically flagged paths in `jadx` and dynamically with `Frida`.
3. **Overlooking Mobile IPC Surfaces (Deep Links, Content Providers, WebViews):** Focusing only on REST API endpoints ignores exported `AndroidManifest.xml` components and custom URL schemes that allow malicious co-installed apps to steal OAuth codes or local files.
4. **Testing Wireless Techniques Against Live Corporate or Neighboring Airspace:** Running rogue APs or deauthentication tools outside an isolated lab or explicit RF-scoped RoE risks disrupting business-critical wireless devices and violating RF regulations. Default to `mac80211_hwsim` virtual radios for practice.
5. **Deploying `PEAP-MSCHAPv2` Without Strict MDM CA & `CN`/`SAN` Pinning:** Rolling out `802.1X` with "Do not validate server certificate" or user-click-through trust lets any nearby rogue AP harvest Active Directory credential exchanges. Enforce `EAP-TLS` with MDM-pinned certificates.
6. **Connecting `3.3V` or `5V` USB Adapters to `1.8V` Embedded Targets:** Many modern SoCs and SPI flash packages operate at `1.8V` logic levels; driving `3.3V` or `5V` onto `UART`/`SPI` pins can permanently fry the target board. Always measure pin voltages with a multimeter and use a level-shifting adapter (`FT232H` + level shifter) when below `3.3V`.
7. **Assuming Encrypted Firmware Means Hardware Security Without Checking `UART`/`SPI`:** Vendors often encrypt downloadable `.bin` files while leaving unencrypted `SPI` flash readable on the PCB or an interactive root shell open on `UART`. Combine physical bus triage with firmware unpacking and `QEMU`/`Ghidra 12.x` reachability analysis.

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous Track: Track D - Cloud and AI VR](track-d-cloud-hybrid-and-ai-research.md) | [Study Schedule](../guides/study-schedule.md) | [Home Lab Blueprint](../guides/home-lab-blueprint.md)
