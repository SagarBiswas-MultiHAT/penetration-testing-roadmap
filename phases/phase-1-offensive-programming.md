# Phase 1: Offensive Programming (3-Tier Fluency Model)

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous: Phase 0 - Foundations and Internals](phase-0-foundations-and-internals.md) | [Next: Phase 2 - Methodology, Threat Modeling and ASM](phase-2-methodology-and-recon.md)

> **Phase 1 Summary:** **Gate `G1`** | **Budget:** Weeks 6-10 (`~125h` at `25h/week`; see [Study Schedule](../guides/study-schedule.md)) | **Prerequisites:** `Gate G0` | **Target Hardware:** Tier 1+ (`8GB` Budget / Apple Silicon ARM64 or higher)

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. OPSEC and Blue-Team Detection Awareness](#6-opsec-and-blue-team-detection-awareness)
- [7. Gatekeeper Capstone Project (Gate G1)](#7-gatekeeper-capstone-project-gate-g1)
- [8. Common Beginner Pitfalls](#8-common-beginner-pitfalls)

---

## 1. Mental Model and Why It Matters

Traditional cybersecurity roadmaps often make one of two fatal mistakes: either they push learners straight into automated web and network scanners before they can automate a basic HTTP request, or they demand mastery of five programming languages simultaneously until burnout sets in.

In real penetration testing, programming is a force multiplier for **protocol comprehension, custom exploitation, and data hygiene**. You write scripts before Phase 2 reconnaissance and Phase 3 web exploitation so you can:
- Chain multi-step authentication, dynamic CSRF/HMAC challenges, and pagination loops that off-the-shelf scanners miss.
- Enforce strict engagement rate limits, custom identification headers, and scope boundaries in code rather than trusting black-box defaults.
- Audit third-party exploit PoCs and build manifests before compiling or running them so you never detonate a trojanized or destructive payload on your own workstation.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_1_Mental_Model_and_Why_It_Matters.png" alt="Mental Model and Why It Matters" width="900"/>

</td></tr></table>
</div>

### Exit Outcomes Before Phase 2

By the end of Phase 1, you should be able to:
- Handle `bytes` vs `str`, Big/Little-Endian packing, `O(1)` hash-set deduplication, explicit network timeouts, `shell=False` subprocess safety, and real data parsers cleanly.
- Build bounded, rate-limited `asyncio` Python `3.14`/`3.15` CLIs (`uv`, `httpx`, `ruff`) capable of TLS/certificate inspection, stateful HTTP sessions, proxy routing through Burp/Caido, and deterministic JSON/CSV/Markdown export.
- Write `ShellCheck`-clean Bash `jq` pipelines and cross-version PowerShell (`7.6 LTS` and target `Windows PowerShell 5.1`) service, NTFS ACL, and socket triage scripts.
- Read JavaScript/TypeScript/Electron code for DOM, `postMessage`, prototype, and IPC sinks, and read/write 4-dialect SQL (`PostgreSQL`, `MySQL`, `MSSQL`, `SQLite`) queries distinguishing dynamic concatenation from bound parameters and identifier allowlists.
- Recognize spatial, temporal, integer, and format-string bug classes in C with `ASan`/`UBSan` and audit `Go 1.26+` / `Rust (2024 Edition)` manifests (`build.rs`, `init()`, `go.mod`) before compiling tools statically.

### The Locked 3-Tier Fluency Split (Anti-Burnout Architecture)

To master offensive programming in five weeks without stalling, Phase 1 divides languages into three strict operational tiers:

| Fluency Tier | Languages | Target Skill Level in Phase 1 | Where Mastery Continues Later |
|---|---|---|---|
| **Tier 1: Write Fluently** | **Python 3**, **Bash**, **PowerShell** | Write clean, rate-limited CLI tools, shell pipelines, and Windows/Linux triage scripts from scratch (`Gate G1`) | Applied continuously across Phases 2-6 |
| **Tier 2: Read, Query & Modify** | **JavaScript / TypeScript**, **SQL** | Read bundled frontend/Electron auth and DOM flows, inspect 4-dialect SQL schemas, write `JOIN`s, and audit parameterization | Exploited manually in [Phase 3: Web and API](phase-3-web-and-api-exploitation.md) and [Track B](../specializations/track-b-whitebox-appsec-and-code-audit.md) |
| **Tier 3: Conceptual & Compile Bridge** | **C/C++**, **Go**, **Rust** | Spot C spatial/temporal/integer bugs safely and audit/compile Go & Rust security tools from source | Implant OPSEC in [Track A](../specializations/track-a-red-teaming-and-evasion.md); exploit dev in [Track C](../specializations/track-c-vr-binary-exploitation-and-re.md) |

---

## 2. Core Internals and Theory

### 2.1 Day-1 Programming Primitives for Security Operators (Zero Baseline)

Building directly on Phase 0's binary, endianness, and stream foundations, internalize four core software habits before writing security automation:

1. **`bytes` vs `str` and Endian Packing:** Network sockets, TLS certificates, and binary payloads operate on immutable raw `bytes` (`b"\x48\x54\x54\x50"`), whereas JSON and HTTP text parsers operate on Unicode `str`. Convert explicitly with `.encode("utf-8")` and `.decode("utf-8", errors="replace")` so non-ASCII server banners never raise `UnicodeDecodeError`. When packing protocol headers or memory offsets, use `struct.pack(">H", 443)` for **Network Big-Endian** and `struct.pack("<Q", addr)` for **Host Little-Endian** (`x86_64` / `ARM64`).
2. **Data Structures and Algorithmic Scale (`O(1)` vs `O(n^2)`):** Store ordered sequences in a `list`, structured records in a `dict`, and membership/deduplication pools in a **`set` (hash table, `O(1)` lookup)**. Checking `if host in seen_list` inside a 100,000-host recon loop degrades to `O(n^2)` and freezes your terminal; using a `set` finishes in milliseconds.
3. **Explicit Timeouts and Scoped Exception Handling:** A firewall `DROP` rule hangs an infinite socket read forever. Attach explicit `--timeout` values to every `connect`, `read`, `httpx` request, and `subprocess` call. Catch specific error classes (`TimeoutError`, `OSError`, `ValueError`) rather than bare `except:` clauses that silently swallow `KeyboardInterrupt` (`Ctrl+C`) or mask coding bugs.
4. **Safe Subprocess Execution (`shell=False`) and Parser Discipline:** Never interpolate untrusted target strings (banners, hostnames, filenames) into `os.system()` or `subprocess.run(..., shell=True)` because shell metacharacters (`;`, `$(...)`, backticks) execute commands on your own workstation. Always pass an argument list (`subprocess.run(["nmap", "-sV", target], shell=False, timeout=30)`). Likewise, parse JSON/XML with `json` or `jq` rather than regexes, and bound regex quantifiers (`[^"'\s]{1,128}`) to prevent catastrophic backtracking (`ReDoS`).

---

### 2.2 Tier 1: Write Fluently (`Python 3`, `Bash`, `PowerShell`)

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_2_Tier_1_Write_Fluently_Python_3_Bash_PowerShell.png" alt="Tier 1: Write Fluently (Python 3, Bash, PowerShell)" width="300"/>

</td></tr></table>
</div>

#### Python 3 (`3.14` / `3.15`) Internals for Security Tooling
Python 3 bridges raw sockets, TLS, HTTP/2, structured parsing, and concurrency cleanly:
- **Isolated Environments (`uv` and `venv`):** Never install packages globally with `sudo pip install`. Use **`uv`** (`uv venv`, `uv add`, `uv run` with pinned `pyproject.toml` / `uv.lock`) or stdlib `python3 -m venv .venv` so offensive dependencies stay strictly isolated per project.
- **Sockets, TLS, and the `CERT_NONE` `getpeercert()` Nuance (`socket`, `ssl`):** Wrap TCP sockets with `ssl.create_default_context()` to inspect negotiated TLS 1.3 versions (`ssl_obj.version()`) and AEAD ciphers (`ssl_obj.cipher()`). Note a critical stdlib detail: when `ssl_ctx.verify_mode = ssl.CERT_NONE` is set for self-signed lab certs, `ssl_obj.getpeercert()` returns an empty dict `{}`, whereas `ssl_obj.getpeercert(binary_form=True)` still returns raw DER certificate bytes so you can compute the SHA-256 leaf thumbprint reliably.
- **Stateful HTTP, `HTTP/2`, and Local Proxy Routing (`httpx` vs `urllib`):** Standard-library `urllib.request` and `asyncio.open_connection` require zero third-party packages, while **`httpx`** adds `HTTP/2`, persistent session cookies across multi-step auth/CSRF loops, and clean traffic proxying (`proxy="http://127.0.0.1:8080"`) straight through **Burp Suite** or **Caido** for inspection.
- **Encoding & Cryptographic Helpers (`base64`, `hashlib`, `hmac`, `secrets`):** Generate unpredictable tokens with `secrets.token_urlsafe()`, verify tags in constant time with `hmac.compare_digest()`, and restore stripped Base64URL `=` padding when decoding JWT headers/claims (`seg + "=" * (-len(seg) % 4)`).
- **Bounded Concurrency (`asyncio.Semaphore` / `ThreadPoolExecutor`) & CLI Ergonomics (`argparse`):** Cap concurrent coroutines with `asyncio.Semaphore`, add per-worker jittered delays, and expose predictable flags (`-t`, `-f`, `--concurrency`, `--delay`, `--timeout`, `--authorized`, `--output-json`, `--output-csv`, `--output-md`).

#### Bash Internals for Linux Automation
Bash glues Unix CLI tools together when writing a full Python utility would be unnecessary overhead:
- **Strict Execution Mode:** Begin scripts with `set -euo pipefail` (`-e` exit on error, `-u` fail on unset variables, `-o pipefail` propagate pipe failures) and `IFS=$'\n\t'`. Because `grep` exits `1` when zero lines match, guard expected empty matches inside `pipefail` pipelines (`{ grep -Ev '^\s*(#|$)' "$TARGETS_RAW" || true; }`) and strip Windows CRLF line endings (`tr -d '\r'`).
- **Streams, Process Substitution, and Cleanup Traps:** Master `0`/`1`/`2` streams, process substitution (`<(cmd)`), and `trap 'rm -rf "$WORK_DIR"' EXIT` so temporary captures or target lists clean up reliably even on `SIGINT`.
- **Structured Text Pipelines & Quoting:** Pair `ripgrep` (`rg`), `awk`, `sed`, `sort -u`, `xargs -P`, and **`jq`** (never scrape JSON with `grep`/`sed` regexes), double-quote every expansion (`"$target"`), and validate with `ShellCheck`.

#### PowerShell Internals (`PowerShell 7.6 LTS` vs Target `Windows PowerShell 5.1`)
PowerShell passes **live `.NET` objects** down the pipeline rather than flat text, giving Windows operators immediate property filtering and serialization:
- **Dual-Version Operator Reality:** Modern workstations run cross-platform **`PowerShell 7.6 LTS`** (`pwsh` on `.NET 10 LTS`), while enterprise Windows targets ship **`Windows PowerShell 5.1`** (`powershell.exe` on `.NET Framework 4.8`) by default. Keep target-side triage scripts `5.1`-compatible (avoid `7+`-only ternary `?:` or `-SkipCertificateCheck` flags when running on unknown Windows hosts).
- **Object Pipeline, `CIM`, and .NET Interop:** Use `Where-Object`, `Select-Object`, `ConvertTo-Json`, and `Export-Csv -NoTypeInformation`. Use `Get-CimInstance` instead of removed `Get-WmiObject`, `Invoke-RestMethod` (`-UseBasicParsing` on `5.1`), `Get-Acl` for NTFS/Registry descriptor inspection, and `[System.Net.Sockets.TcpClient]` `ConnectAsync` for timeout-safe TCP checks.
- **ExecutionPolicy vs Constrained Language Mode (`CLM`):** `Set-ExecutionPolicy Bypass` only bypasses an accidental-click prompt and is **not** a security boundary. By contrast, `WDAC`/`AppLocker`-enforced **`ConstrainedLanguage` mode** (`$ExecutionContext.SessionState.LanguageMode`) blocks arbitrary `.NET` reflection, `Add-Type` P/Invoke, and COM instantiation natively inside the runtime.

---

### 2.3 Tier 2: Read, Query and Modify (`JavaScript / TypeScript` and `SQL`)

In Phase 1, you do not need to architect React applications or administer database clusters. You need to **read application source and queries fluently** so broken trust boundaries jump off the screen in Phase 3 and Track B.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_3_Tier_2_Read_Query_and_Modify_JavaScript_TypeScript_and_SQL.png" alt="Tier 2: Read, Query and Modify (JavaScript / TypeScript and SQL)" width="700"/>

</td></tr></table>
</div>

#### JavaScript / TypeScript Reading Fluency (Browser, Node.js, and Electron)
- **Bundled SPAs, Source Maps (`.js.map`), and Client-Side Guards:** Trace Webpack/Vite bundles in browser DevTools (`Sources` / `Network`) to extract undocumented `/api/` routes, GraphQL mutations, and role flags. Never mistake client-side `if (user.isAdmin)` UI hiding for server-side authorization.
- **Async `fetch` and Token Storage:** Follow how `fetch()` or `axios` attaches `Authorization: Bearer ...`, refreshes tokens on `401`, and stores secrets in `localStorage` / `sessionStorage` (accessible to any XSS payload) versus `HttpOnly; Secure; SameSite` cookies.
- **Browser DOM, `postMessage`, and Prototype Sinks:** Spot untrusted data (`location.search`, `location.hash`, API JSON) flowing into `element.innerHTML`, `outerHTML`, `document.write()`, `eval()`, `Function()`, React `dangerouslySetInnerHTML`, or `location.assign()` (`javascript:` / open redirect). Inspect `window.addEventListener("message", ...)` for missing strict `event.origin === "https://trusted.example"` checks, and recognize `Object.prototype` (`__proto__`, `constructor.prototype`) merges behind Prototype Pollution.
- **Node.js and Electron Preload Sinks:** When reading Electron `preload.js` or Node backends, flag `child_process.exec()` string interpolation (prefer `execFile`/`spawn` with `shell: false`) and `contextBridge.exposeInMainWorld` helpers exposing raw `ipcRenderer.send`/`invoke` channels to untrusted renderers.

#### SQL Query, Dialect Fingerprinting, and Parameterization Fluency
SQL injection and broken multi-tenant queries occur inside query syntax and database metadata catalogs:
- **Core Clauses and Joins:** Read `SELECT`, `FROM`, `WHERE`, `INNER JOIN` / `LEFT JOIN`, `UNION SELECT` (requiring matching column counts and compatible types), `GROUP BY`, `ORDER BY`, and `LIMIT`/`OFFSET`.
- **4-Dialect Recognition Matrix (Essential for Phase 3 SQLi & Source Review):**

| SQL Dialect | String Concatenation | Single-Line Comment | Version Function | Schema Metadata Catalog |
|---|---|---|---|---|
| **PostgreSQL** | `'a' \|\| 'b'` | `-- ` | `version()` | `information_schema.columns` / `pg_catalog` |
| **MySQL / MariaDB** | `CONCAT('a', 'b')` | `-- ` (space required) or `#` | `@@version` / `version()` | `information_schema.columns` |
| **SQL Server (`MSSQL`)** | `'a' + 'b'` | `-- ` | `@@version` | `information_schema.columns` / `sys.tables` |
| **SQLite** | `'a' \|\| 'b'` | `-- ` | `sqlite_version()` | `sqlite_schema` (legacy `sqlite_master`) |

- **Parameterization and Identifier Allowlists:** Understand *why* `"SELECT * FROM users WHERE email = '" + email + "'"` mixes code and data inside the SQL parser, whereas `cursor.execute("SELECT * FROM users WHERE email = ?", (email,))` binds `email` strictly as a literal data value. Crucially, SQL drivers cannot parameterize **table names, column names, or `ORDER BY` directions**; those structural identifiers must pass a strict server-side allowlist even inside modern ORMs.

---

### 2.4 Tier 3: Conceptual Memory and Safe Compile Bridge (`C`, `Go`, `Rust`)

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_4_Tier_3_Conceptual_Memory_and_Safe_Compile_Bridge_C_Go_Rust.png" alt="Tier 3: Conceptual Memory and Safe Compile Bridge (C, Go, Rust)" width="950"/>

</td></tr></table>
</div>

#### C Memory Model and Core Bug Classes (Reading Advisories Without Guessing)
Building on Phase 0 Section `2.4` virtual memory and `ELF`/`PE` layouts, understand how C exposes raw memory before touching Track C:
- **Stack vs Heap:** The **Stack** grows automatically per function call (holding fixed local buffers adjacent to the saved frame pointer `RBP`/`x29` and saved return address or spilled `x30 LR`), whereas the **Heap** manages dynamic chunks (`malloc`/`calloc`/`realloc`/`free`). C strings rely on a trailing `0x00` null byte with zero automatic bounds tracking.
- **Four Core C Bug Primitives to Spot in Advisories and PoCs:**
  1. **Spatial Out-of-Bounds:** Unbounded writes (`strcpy`, `gets`, `sprintf`) or off-by-one loops (`<=`) corrupting adjacent stack frames or heap chunk metadata.
  2. **Temporal Violations:** Dereferencing freed heap pointers (`Use-After-Free`) or calling `free()` twice on the same pointer (`Double Free`).
  3. **Integer Overflow & Signedness Bugs:** `count * elem_size` wrapping around a `32`-bit integer into a tiny `malloc()`, followed by a huge `memcpy`, or a negative signed `int` length passing a `< max` check before converting to a massive unsigned `size_t`.
  4. **Format String Flaws:** Passing untrusted text directly as the format string (`printf(user_input)` instead of `printf("%s", user_input)`), leaking stack/register pointers (`%p`) or writing arbitrary memory (`%n`).
- **Compiler Sanitizers (`ASan` + `UBSan`):** Compile test C snippets in lab VMs with `-Wall -Wextra -fsanitize=address,undefined -g` so AddressSanitizer and UndefinedBehaviorSanitizer trap spatial, temporal, and integer overflows immediately.

#### `Go 1.26+` and `Rust (2024 Edition)` Compile Bridge and Trojanized-PoC Defense
Modern offensive CLIs (`ProjectDiscovery`, `Ligolo-ng`, `ffuf`, `Legba`, `feroxbuster`) ship in **Go** or **Rust**. Before running any external security PoC or tool, audit its **compile-time and import-time execution hooks** inside an isolated container:

| Ecosystem | Hidden Code-Execution Hook (Fires Before Runtime) | Mandatory Pre-Build Audit Check |
|---|---|---|
| **Python** | `setup.py` install hooks, malicious `.pth` startup files, `pickle.loads`, obfuscated `base64`/`exec` | Read `pyproject.toml`/`setup.py`, search for `subprocess`/`socket`/`eval`/`pickle`, install inside an isolated `venv` |
| **Go (`1.26+`)** | Package `init()` functions run automatically on import; `//go:generate`; `import "C"` (`CGO`); `go.mod` `replace` overrides | Inspect `go.mod` + `init()` functions, run `govulncheck ./...`, build statically with `CGO_ENABLED=0 go build -trimpath` |
| **Rust (`2024 Edition`)** | **`build.rs`** scripts and **`proc-macro`** crates execute arbitrary code *during `cargo build` or `cargo check`* | Run `find . -name "build.rs"`, audit `Cargo.toml` `[build-dependencies]` and git/path dependencies, build with `cargo build --release --locked` |

---

## 3. Repeatable Methodology

All code blocks below are syntax-verified, self-contained examples designed strictly for authorized isolated lab targets.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_5_Repeatable_Methodology.png" alt="Repeatable Methodology" width="1000"/>

</td></tr></table>
</div>

### 3.1 Tier 1 Python 3: Rate-Limited Async TCP/TLS/HTTP Recon CLI (`lab_probe.py`)

Save this stdlib-only starter skeleton as `lab_probe.py` and test it strictly against an isolated local lab server (for example, `python3 -m http.server 8080` or Section 3.3's loopback `openssl s_server` listener from Phase 0):

```python
#!/usr/bin/env python3
"""Authorized, rate-limited TCP/TLS/HTTP metadata probe for Phase 1 labs."""

import argparse
import asyncio
import csv
import hashlib
import json
import re
import ssl
import time
from dataclasses import asdict, dataclass
from pathlib import Path
from typing import Iterable, Optional
from urllib.parse import urlparse


TITLE_RE = re.compile(r"<title[^>]{0,128}>(.*?)</title>", re.IGNORECASE | re.DOTALL)


@dataclass
class ProbeResult:
    target: str
    host: str
    port: int
    scheme: str
    reachable: bool
    status_code: Optional[int]
    server_header: str
    title: str
    tls_version: str
    tls_cipher: str
    cert_sha256: str
    latency_ms: float
    error: str


def normalize_target(raw: str) -> tuple[str, str, int]:
    cleaned = raw.strip()
    if "://" not in cleaned:
        cleaned = f"http://{cleaned}"
    parsed = urlparse(cleaned)
    scheme = parsed.scheme.lower()
    host = parsed.hostname or ""
    default_port = 443 if scheme == "https" else 80
    port = parsed.port or default_port
    return scheme, host, port


def format_host_header(scheme: str, host: str, port: int) -> str:
    host_part = f"[{host}]" if ":" in host else host
    default_port = 443 if scheme == "https" else 80
    return f"{host_part}:{port}" if port != default_port else host_part


async def read_http_head_sample(
    reader: asyncio.StreamReader, timeout: float, max_bytes: int = 65536
) -> bytes:
    """Read response chunks until EOF or max_bytes so split header/body packets work."""
    buf = bytearray()
    while len(buf) < max_bytes:
        chunk = await asyncio.wait_for(
            reader.read(min(8192, max_bytes - len(buf))), timeout=timeout
        )
        if not chunk:
            break
        buf.extend(chunk)
    return bytes(buf)


async def probe_one(
    raw_target: str,
    semaphore: asyncio.Semaphore,
    timeout: float,
    delay: float,
    user_agent: str,
    insecure_tls: bool,
) -> ProbeResult:
    scheme, host, port = normalize_target(raw_target)
    if not host or scheme not in {"http", "https"}:
        return ProbeResult(
            raw_target.strip(), "", port, scheme, False, None, "", "", "", "", "", 0.0, "invalid target"
        )

    async with semaphore:
        start = time.monotonic()
        writer = None
        try:
            ssl_ctx = None
            if scheme == "https":
                ssl_ctx = ssl.create_default_context()
                if insecure_tls:
                    ssl_ctx.check_hostname = False
                    ssl_ctx.verify_mode = ssl.CERT_NONE

            reader, writer = await asyncio.wait_for(
                asyncio.open_connection(
                    host, port, ssl=ssl_ctx, server_hostname=host if ssl_ctx else None
                ),
                timeout=timeout,
            )

            tls_version = ""
            tls_cipher = ""
            cert_sha256 = ""
            if ssl_ctx:
                ssl_obj = writer.get_extra_info("ssl_object")
                if ssl_obj is not None:
                    tls_version = ssl_obj.version() or ""
                    cipher_info = ssl_obj.cipher()
                    tls_cipher = cipher_info[0] if cipher_info else ""
                    der_cert = ssl_obj.getpeercert(binary_form=True)
                    if der_cert:
                        cert_sha256 = hashlib.sha256(der_cert).hexdigest()[:16]

            host_header = format_host_header(scheme, host, port)
            request = (
                f"GET / HTTP/1.1\r\n"
                f"Host: {host_header}\r\n"
                f"User-Agent: {user_agent}\r\n"
                f"Accept: text/html,application/json;q=0.9,*/*;q=0.8\r\n"
                f"Connection: close\r\n\r\n"
            ).encode("ascii", errors="ignore")

            writer.write(request)
            await asyncio.wait_for(writer.drain(), timeout=timeout)
            raw_resp = await read_http_head_sample(reader, timeout=timeout)

            text = raw_resp.decode("utf-8", errors="replace")
            head, _, body = text.partition("\r\n\r\n")
            lines = head.splitlines()
            status_code = None
            if lines:
                parts = lines[0].split()
                if len(parts) >= 2 and parts[1].isdigit():
                    status_code = int(parts[1])

            server_header = ""
            for line in lines[1:]:
                if line.lower().startswith("server:"):
                    server_header = line.split(":", 1)[1].strip()
                    break

            title_match = TITLE_RE.search(body)
            title = " ".join(title_match.group(1).split())[:80] if title_match else ""
            elapsed = round((time.monotonic() - start) * 1000, 2)
            return ProbeResult(
                raw_target.strip(), host, port, scheme, True,
                status_code, server_header, title, tls_version, tls_cipher, cert_sha256, elapsed, ""
            )
        except Exception as exc:
            elapsed = round((time.monotonic() - start) * 1000, 2)
            return ProbeResult(
                raw_target.strip(), host, port, scheme, False,
                None, "", "", "", "", "", elapsed, f"{type(exc).__name__}: {exc}"
            )
        finally:
            if writer is not None:
                writer.close()
                try:
                    await writer.wait_closed()
                except Exception:
                    pass
            if delay > 0:
                await asyncio.sleep(delay)


def load_targets(inline_targets: Iterable[str], targets_file: Optional[Path]) -> list[str]:
    items: list[str] = [t.strip() for t in inline_targets if t.strip()]
    if targets_file is not None:
        for line in targets_file.read_text(encoding="utf-8").splitlines():
            stripped = line.strip()
            if stripped and not stripped.startswith("#"):
                items.append(stripped)
    return list(dict.fromkeys(items))


def write_outputs(
    results: list[ProbeResult],
    json_path: Optional[Path],
    csv_path: Optional[Path],
    md_path: Optional[Path],
) -> None:
    if json_path is not None:
        json_path.write_text(json.dumps([asdict(r) for r in results], indent=2), encoding="utf-8")
    if csv_path is not None:
        fieldnames = list(ProbeResult.__dataclass_fields__.keys())
        with csv_path.open("w", newline="", encoding="utf-8") as handle:
            writer = csv.DictWriter(handle, fieldnames=fieldnames)
            writer.writeheader()
            for item in results:
                writer.writerow(asdict(item))
    if md_path is not None:
        rows = [
            "| Target | Status | Server | TLS | Cert SHA256 (16) | Title | Latency (ms) |",
            "|---|---|---|---|---|---|---:|",
        ]
        for r in results:
            status = f"HTTP {r.status_code}" if r.reachable else f"ERR: {r.error[:40]}"
            safe_title = r.title.replace("|", "/")
            rows.append(
                f"| `{r.target}` | {status} | `{r.server_header or '-'}` | "
                f"`{r.tls_version or 'plaintext'}` | `{r.cert_sha256 or '-'}` | "
                f"{safe_title or '-'} | {r.latency_ms} |"
            )
        md_path.write_text("\n".join(rows) + "\n", encoding="utf-8")


async def async_main(args: argparse.Namespace) -> int:
    targets = load_targets(args.target, Path(args.targets_file) if args.targets_file else None)
    if not targets:
        print("[!] No valid targets provided.")
        return 1

    semaphore = asyncio.Semaphore(max(1, args.concurrency))
    tasks = [
        probe_one(t, semaphore, args.timeout, args.delay, args.user_agent, args.insecure)
        for t in targets
    ]
    results = await asyncio.gather(*tasks)
    write_outputs(
        results,
        Path(args.output_json) if args.output_json else None,
        Path(args.output_csv) if args.output_csv else None,
        Path(args.output_md) if args.output_md else None,
    )
    for res in results:
        state = f"HTTP {res.status_code}" if res.reachable else f"ERR ({res.error})"
        print(f"{res.target:35s} | {state:24s} | {res.tls_version or 'plaintext':8s} | {res.latency_ms} ms")
    return 0


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Authorized HTTP/TLS lab probe (Phase 1 Gate G1 baseline)")
    parser.add_argument("-t", "--target", action="append", default=[], help="Target URL or host:port")
    parser.add_argument("-f", "--targets-file", help="Path to newline-delimited authorized targets")
    parser.add_argument("-c", "--concurrency", type=int, default=4, help="Max concurrent probes (default: 4)")
    parser.add_argument("-d", "--delay", type=float, default=0.25, help="Per-worker delay in seconds (default: 0.25)")
    parser.add_argument("--timeout", type=float, default=4.0, help="Socket/read timeout in seconds")
    parser.add_argument("--user-agent", default="LabAuditProbe/1.0", help="Custom authorized User-Agent")
    parser.add_argument("--insecure", action="store_true", help="Skip TLS cert check for self-signed lab certs")
    parser.add_argument("--output-json", help="Write results to JSON file")
    parser.add_argument("--output-csv", help="Write results to CSV file")
    parser.add_argument("--output-md", help="Write results to Markdown table")
    parser.add_argument("--authorized", action="store_true", required=True, help="Confirm explicit lab/RoE scope")
    return parser


if __name__ == "__main__":
    raise SystemExit(asyncio.run(async_main(build_parser().parse_args())))
```

#### Stateful `httpx` Pattern (Cookies, CSRF Extraction, and Proxy Replay)
When testing authenticated web flows inside an isolated lab (installed inside `uv`/`venv` via `uv pip install httpx`), route traffic through your local proxy (`http://127.0.0.1:8080`) and persist cookies automatically:

```python
import asyncio
import re
import httpx


async def fetch_authenticated_profile(base_url: str, username: str, password: str) -> dict:
    # Route through local Burp Suite or Caido listener when debugging stateful auth chains
    async with httpx.AsyncClient(
        base_url=base_url,
        http2=True,
        timeout=5.0,
        proxy="http://127.0.0.1:8080",
        verify=False,  # Self-signed proxy/lab TLS only; never disable verification in production tools
        headers={"User-Agent": "LabAuditProbe/1.0"},
    ) as client:
        login_page = await client.get("/login")
        csrf_match = re.search(r'name="csrf_token"\s+value="([^"]{8,128})"', login_page.text)
        csrf_token = csrf_match.group(1) if csrf_match else ""
        resp = await client.post(
            "/login",
            data={"username": username, "password": password, "csrf_token": csrf_token},
            follow_redirects=True,
        )
        resp.raise_for_status()
        profile = await client.get("/api/v1/profile")
        profile.raise_for_status()
        return profile.json()
```

### 3.2 Tier 1 Bash: CRLF-Safe and `pipefail`-Safe Pipeline Wrapper

This wrapper validates dependencies, strips comments/blank lines and Windows CRLF characters safely under `set -euo pipefail`, executes `lab_probe.py`, and formats JSON output with `jq`:

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <authorized_targets.txt>" >&2
    exit 1
fi

TARGETS_RAW="$1"
WORK_DIR="$(mktemp -d)"
trap 'rm -rf "$WORK_DIR"' EXIT

for bin in python3 jq sort tr; do
    if ! command -v "$bin" >/dev/null 2>&1; then
        echo "[!] Missing required dependency: $bin" >&2
        exit 1
    fi
done

# Strip comments, blank lines, and Windows CRLF safely under set -o pipefail
{ grep -Ev '^\s*(#|$)' "$TARGETS_RAW" || true; } | tr -d '\r' | sort -u > "$WORK_DIR/clean_targets.txt"
TARGET_COUNT="$(wc -l < "$WORK_DIR/clean_targets.txt")"
if [[ "$TARGET_COUNT" -eq 0 ]]; then
    echo "[!] No valid targets found in $TARGETS_RAW" >&2
    exit 1
fi
echo "[*] Loaded $TARGET_COUNT unique authorized targets."

python3 ./lab_probe.py \
    --authorized \
    --targets-file "$WORK_DIR/clean_targets.txt" \
    --concurrency 4 \
    --delay 0.25 \
    --insecure \
    --output-json "$WORK_DIR/results.json" \
    --output-md "./phase1-probe-summary.md"

# Summarize only reachable endpoints using jq instead of fragile grep/awk hacks
echo "[*] Reachable endpoints:"
jq -r '.[] | select(.reachable == true) | [.target, (.status_code|tostring), .server_header, .cert_sha256, .title] | @tsv' "$WORK_DIR/results.json"
```

### 3.3 Tier 1 PowerShell: Cross-Version Windows Service, ACL and Socket Triage

Compatible with both **`PowerShell 7.6 LTS`** (`pwsh`) and built-in **`Windows PowerShell 5.1`** (`powershell.exe`):

```powershell
[CmdletBinding()]
param(
    [string]$ServicesCsv = ".\win-triage-services.csv",
    [string]$SocketsCsv = ".\win-triage-sockets.csv"
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

$riskyIdentities = @("Users", "Authenticated Users", "Everyone")

$serviceFindings = Get-CimInstance -ClassName Win32_Service |
    Where-Object { $_.State -eq 'Running' -and $_.PathName -and $_.PathName -notmatch '^[A-Za-z]:\\Windows\\system32\\' } |
    ForEach-Object {
        $rawPath = $_.PathName.Trim()
        $isQuoted = $rawPath.StartsWith('"')
        $exePath = if ($isQuoted) {
            ($rawPath -split '"')[1]
        } elseif ($rawPath -match '^(.*?\.exe)\b') {
            $Matches[1]
        } else {
            ($rawPath -split '\s+')[0]
        }

        $unquotedWithSpaces = (-not $isQuoted) -and ($exePath -match '\s')
        $writableDir = $false
        $parentDir = Split-Path -Path $exePath -Parent -ErrorAction SilentlyContinue
        if ($parentDir -and (Test-Path -LiteralPath $parentDir)) {
            $acl = Get-Acl -LiteralPath $parentDir -ErrorAction SilentlyContinue
            if ($null -ne $acl) {
                foreach ($ace in $acl.Access) {
                    if ($ace.AccessControlType -eq 'Allow' -and ($ace.FileSystemRights.ToString() -match 'Write|Modify|FullControl')) {
                        foreach ($id in $riskyIdentities) {
                            if ($ace.IdentityReference.Value -match [regex]::Escape($id)) {
                                $writableDir = $true
                            }
                        }
                    }
                }
            }
        }

        [PSCustomObject]@{
            Name               = $_.Name
            StartName          = $_.StartName
            StartMode          = $_.StartMode
            ExePath            = $exePath
            UnquotedWithSpaces = $unquotedWithSpaces
            RiskyDirWriteAcl   = $writableDir
        }
    }

$serviceFindings | Export-Csv -Path $ServicesCsv -NoTypeInformation -Encoding UTF8

$sockets = Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess,
        @{ Name = 'Process'; Expression = { (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName } } |
    Sort-Object LocalPort

$sockets | Export-Csv -Path $SocketsCsv -NoTypeInformation -Encoding UTF8
Write-Output "[*] Exported $($serviceFindings.Count) services to $ServicesCsv and $($sockets.Count) listeners to $SocketsCsv"
```

### 3.4 Tier 2 Reading Drills: JavaScript DOM/IPC Sinks and 4-Dialect SQL Parameterization

Practice spotting broken trust boundaries directly in frontend, Electron preload, and database code before Phase 3:

```javascript
// 1. BROWSER postMessage + DOM XSS SINK (VULNERABLE):
// Missing event.origin verification + unsafe innerHTML assignment.
window.addEventListener("message", (event) => {
    const payload = JSON.parse(event.data);
    document.getElementById("banner").innerHTML = payload.announcement;
});

// SAFE BROWSER PATTERN:
window.addEventListener("message", (event) => {
    if (event.origin !== "https://app.example.internal") {
        return;
    }
    const payload = JSON.parse(event.data);
    document.getElementById("banner").textContent = String(payload.announcement || "");
});

// 2. ELECTRON PRELOAD BRIDGE (VULNERABLE vs SAFE):
// VULNERABLE: exposing raw ipcRenderer.invoke lets XSS call any privileged main-process IPC handler.
// contextBridge.exposeInMainWorld("api", { invoke: (ch, data) => ipcRenderer.invoke(ch, data) });
// SAFE: expose strictly allowlisted, single-purpose actions.
// contextBridge.exposeInMainWorld("api", { getAppVersion: () => ipcRenderer.invoke("app:version") });
```

```sql
-- Tier 2 Metadata Introspection (PostgreSQL / MySQL / MSSQL)
SELECT table_schema, table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema NOT IN ('information_schema', 'pg_catalog')
ORDER BY table_name, ordinal_position;

-- Tier 2 Join Fluency (correlating accounts with active API tokens)
SELECT u.id, u.email, t.scope, t.expires_at
FROM users AS u
INNER JOIN api_tokens AS t ON u.id = t.user_id
WHERE u.is_active = TRUE;

-- Vulnerable dynamic concatenation (DO NOT WRITE IN APPS):
-- "SELECT * FROM users WHERE email = '" + user_input + "'"
-- Safe parameterized query (bound literal prevents SQL syntax breakout):
SELECT id, email, role FROM users WHERE email = ?;
-- Note: ORDER BY columns cannot be bound as literals; enforce a strict server-side allowlist!
```

### 3.5 Tier 3 Conceptual & Compile Bridge (`C` Sanitizer Check + Safe `Go`/`Rust` Source Build)

Read this minimal C snippet to visualize stack vs heap allocations and compile it with AddressSanitizer (`ASan`) + UndefinedBehaviorSanitizer (`UBSan`) inside your lab VM:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char stack_buf[16];          // Fixed 16-byte stack allocation
    char *heap_buf = malloc(16); // Dynamic 16-byte heap allocation
    if (!heap_buf) {
        return 1;
    }
    snprintf(stack_buf, sizeof(stack_buf), "%s", "phase1-safe");
    snprintf(heap_buf, 16, "%s", "heap-safe");
    printf("stack=%p heap=%p\n", (void *)stack_buf, (void *)heap_buf);
    free(heap_buf);
    heap_buf = NULL; // Prevents dangling pointer reuse (Use-After-Free)
    return 0;
}
```

```bash
# Compile C snippet with AddressSanitizer + UndefinedBehaviorSanitizer in lab VM
gcc -Wall -Wextra -fsanitize=address,undefined -g mem_demo.c -o mem_demo && ./mem_demo

# Audit and build a Go CLI statically (verify go.mod, init(), and CGO first)
git clone https://github.com/ffuf/ffuf.git && cd ffuf
cat go.mod
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o ./ffuf-local .
sha256sum ./ffuf-local

# Audit a Rust repo for compile-time build.rs hooks before running cargo build
# find . -maxdepth 4 -name "build.rs" && cat Cargo.toml && cargo build --release --locked
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

All TryHackMe rooms below are verified free in [tryhackme-rooms.md](../resources/tryhackme-rooms.md):

| Platform / Resource | Lab / Module | Phase 1 Tier Focus | URL |
|---|---|---|---|
| **TryHackMe** | `Python Basics` & `Python Playground` | Tier 1: Python syntax, loops, files, scripting ([Basics](https://tryhackme.com/room/pythonbasics), [Playground](https://tryhackme.com/room/pythonplayground)) | https://tryhackme.com/room/pythonbasics |
| **TryHackMe** | `Bash Scripting` | Tier 1: Variables, conditionals, loops, arrays | https://tryhackme.com/room/bashscripting |
| **TryHackMe** | `Intro PoC Scripting` | Tier 1: Turning manual HTTP requests into Python scripts | https://tryhackme.com/room/intropocscripting |
| **TryHackMe** | `Regular expressions` | Tier 1: Bounded pattern extraction in Python and Bash | https://tryhackme.com/room/catregex |
| **TryHackMe** | `JavaScript Basics` | Tier 2: JS variables, functions, DOM & async fundamentals | https://tryhackme.com/room/javascriptbasics |
| **TryHackMe** | `Learn Rust` | Tier 3: Cargo builds and reading Rust toolbases | https://tryhackme.com/room/rust |
| **SQLBolt** | Interactive SQL Lessons (1-18) | Tier 2: `SELECT`, `JOIN`, aggregation, schema fluency | https://sqlbolt.com/ |
| **Exercism** | Python, Bash, JS, Go, Rust, C Tracks | Mentored coding drills across Tiers 1-3 | https://exercism.org/ |
| **OverTheWire** | `Bandit` (Automation Drills) | Tier 1: Automating multi-step SSH/file parsing in Bash/Python | https://overthewire.org/wargames/bandit/ |
| **PortSwigger Academy** | Apprentice SQLi & DOM XSS Labs | Tier 2: Reading SQL errors & JS DOM sinks in action | https://portswigger.net/web-security |
| **Microsoft Learn** | PowerShell Documentation & Modules | Tier 1: Cmdlets, object pipelines, `Get-CimInstance` | https://learn.microsoft.com/en-us/powershell/ |

### Paid Fast-Track

| Platform | Track / Module | What You Get | URL |
|---|---|---|---|
| **Hack The Box Academy** | `Introduction to Python 3`, `Introduction to Bash Scripting`, `JavaScript Deobfuscation` | Security-specific scripting assessments and deobfuscation exercises | https://academy.hackthebox.com/ |
| **TCM Security Academy** | `Python 101 & 201 for Hackers` | Guided security automation, socket/HTTP tools, and `pwntools` intro | https://academy.tcm-sec.com/ |
| **TryHackMe Premium** | `Jr Penetration Tester` & `Web Fundamentals` | Guided scripting challenges integrated with live target VMs | https://tryhackme.com/paths |

---

## 5. Modern 2027 Active Tooling

| Active 2027 Tool | Phase 1 Role | Replaces Deprecated / Legacy Workflow | Repository / Official Source |
|---|---|---|---|
| **`Python 3.14 / 3.15` + `uv`** | Fast isolated Python environments & dependency locking | Global `sudo pip install` & unmaintained Python 2.7 scripts | https://github.com/astral-sh/uv |
| **`ruff`** | Fast Python linting and formatting for clean operator scripts | Slow multi-tool `flake8` + `isort` + `black` setups | https://github.com/astral-sh/ruff |
| **`httpx` (Python library)** | Stateful sync/async Python `HTTP/1.1` & `HTTP/2` client | Blocking legacy `urllib2` / Python 2 scripts | https://github.com/encode/httpx |
| **`jq` + `ripgrep` (`rg`)** | Reliable JSON slicing and fast codebase/log searching | Fragile regex-on-JSON `grep` / `sed` hacks | https://github.com/jqlang/jq |
| **`ShellCheck`** | Static analyzer catching Bash quoting, subshell, and word-splitting bugs | Undetected shell script bugs failing silently on spaces | https://github.com/koalaman/shellcheck |
| **`PowerShell 7.6 LTS` (`pwsh`)** | Cross-platform object automation & `Get-CimInstance` | Deprecated `Get-WmiObject` & PowerShell 2.0 scripts | https://github.com/PowerShell/PowerShell |
| **`Go 1.26+` & `Rust (2024)`** | Auditing and compiling modern offensive security binaries from source | Blindly executing untrusted precompiled binaries | https://go.dev/ |
| **`GCC` / `Clang` (`ASan`/`UBSan`)** | Catching C stack, heap, and integer bugs deterministically | Guessing why C PoCs segfault silently | https://clang.llvm.org/ |

### When Custom Scripts Beat Off-the-Shelf Tools

Off-the-shelf scanners (`nuclei`, `ffuf`, `naabu`) dominate generic discovery, whereas custom Phase 1 scripts win whenever you face:
- **Stateful Multi-Step Auth:** Logging in, solving a dynamic CSRF or HMAC challenge, refreshing a short-lived JWT, and testing 200 object IDs sequentially.
- **Bespoke APIs & Custom Binary Protocols:** Probing undocumented GraphQL/gRPC/WebSocket endpoints or proprietary TCP daemons.
- **Strict Scope & Rate Guarantees:** Enforcing an exact requests-per-second ceiling, custom identification header (`X-Authorized-Test`), and deterministic JSON/Markdown report formatting.

---

## 6. OPSEC and Blue-Team Detection Awareness

Every script you execute generates distinct network, interpreter, and process-creation artifacts. Understanding these signals in Phase 1 prevents blind detection noise later.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/phase-1-offensive-programming.md/Diagram_6_OPSEC_and_Blue-Team_Detection_Awareness.png" alt="OPSEC and Blue-Team Detection Awareness" width="1400"/>

</td></tr></table>
</div>

### 6.1 Script Network Signatures (`User-Agent`, Rate, TLS `JA4`)

- **Default Library `User-Agent` Strings:** Unmodified scripts advertise themselves immediately in HTTP access logs and WAF rules: `python-requests/2.x`, `python-httpx/0.x`, `Python-urllib/3.x`, `curl/8.x`, `Go-http-client/1.1`. Always configure explicit headers matching engagement rules (authorized identification headers during pentests, or realistic browser profiles during authorized red-team simulations).
- **Request Timing & Rate Anomalies:** Firing 500 concurrent async coroutines creates an unmistakable vertical spike in firewall, CDN, and Nginx logs. Bounded semaphores plus jittered delays protect fragile targets and avoid instant IP bans.
- **TLS `JA4` Mismatch:** Even if you spoof a Chrome `User-Agent` inside Python `httpx` or `requests`, OpenSSL's TLS `ClientHello` extension ordering and cipher list produce a Python/OpenSSL `JA4` hash rather than a Chrome `JA4` hash.

### 6.2 PowerShell Script Block Logging (`Event ID 4104`), `AMSI` and `CLM`

On modern Windows endpoints, obfuscating PowerShell on the command line does not hide what executes:
- **`Event ID 4104` (Script Block Logging):** Located in `Microsoft-Windows-PowerShell/Operational`. Windows logs the **final deobfuscated script block** right before compilation/execution, even if launched via `-EncodedCommand` or `Invoke-Expression` (`IEX`).
- **`Event ID 4103` (Module Logging):** Captures pipeline execution details and parameter bindings for loaded cmdlets.
- **`AMSI` (Antimalware Scan Interface):** Hooks directly inside the PowerShell, `.NET`, and scripting engines to pass in-memory buffers to Defender/EDR before execution completes.
- **Constrained Language Mode (`CLM`):** Enforced by `WDAC`/`AppLocker` to restrict untrusted PowerShell sessions away from arbitrary `.NET` types and Win32 APIs (verify locally with `$ExecutionContext.SessionState.LanguageMode`).

### 6.3 Process, Network, and Kernel Syscall Logging (`4688`, `Sysmon 1/3`, `auditd`/`eBPF`)

| Telemetry Source | Event ID / Key | What Defenders See From Your Scripts |
|---|---|---|
| **Windows Security** | **`4688`** | Full `New Process Name` and `Process Command Line` (e.g., `python.exe recon.py`, `powershell.exe -ep bypass`) |
| **Sysmon** | **`1`** | `ParentImage` -> `Image` tree (`cmd.exe` spawning `powershell.exe` / `python.exe`), `CommandLine`, `Hashes`, `CurrentDirectory` |
| **Sysmon** | **`3`** | Outbound TCP/UDP socket connections attributed directly to `python.exe` or `powershell.exe` |
| **Linux `auditd` / `eBPF`** | **`SYSCALL` + `EXECVE`** | Exact `argv[]` array passed to `bash -c`, `python3 -c`, or `curl`, independent of `.bash_history` |

Inspect your own PowerShell Script Block and language-mode state inside a Windows lab VM:

```powershell
# Inspect current PowerShell language mode and recent Script Block Logging events (Event ID 4104)
Write-Output ("LanguageMode: {0}" -f $ExecutionContext.SessionState.LanguageMode)

Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id      = 4104
} -MaxEvents 5 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id,
        @{ Name = 'Preview'; Expression = { $_.Message.Substring(0, [Math]::Min(180, $_.Message.Length)) } } |
    Format-List
```

---

## 7. Gatekeeper Capstone Project (Gate G1)

**Deliverable Name:** `Custom Authorized Recon and Enumeration CLI Tool` (`Gate G1`)
**Hardware Requirement:** Tier 1+ (`8GB` Budget / Apple Silicon ARM64 or higher)

To unlock Phase 2, build and verify all four components below inside your isolated lab environment (never against unauthorized external targets):

1. **Part A - Custom Python 3 Recon & Enumeration CLI (Built From Scratch):**
   - Write a clean CLI tool (`>= 120` lines inside `uv` or `venv`, passing `ruff check` cleanly) supporting:
     - Single target (`-t`) and targets file (`-f`) input with comment/blank-line/CRLF normalization and `O(1)` deduplication.
     - Bounded concurrency (`--concurrency`), explicit rate-limit delay (`--delay`), and socket timeout (`--timeout`).
     - Required explicit scope guard (`--authorized`), custom `--user-agent`, and structured error handling so DNS failures, refused ports, or TLS mismatches never crash the batch.
     - Probing TCP reachability, TLS version + cipher + DER SHA-256 certificate thumbprint (when HTTPS), HTTP status code, `Server` header, and `<title>` extraction.
     - Exporting valid **JSON**, **CSV**, and **Markdown** summary reports, verified against at least two local lab endpoints (e.g., a local Python HTTP server and an `openssl s_server` or Nginx container).
2. **Part B - Tier 1 Bash & PowerShell Companions:**
   - Write one `set -euo pipefail` Bash pipeline wrapper that deduplicates CRLF-safe scope, executes your Python CLI, and formats reachable endpoints via `jq` (passing `bash -n` and `shellcheck` cleanly).
   - Write one cross-version PowerShell triage script (`5.1` + `7.6` compatible) using `Get-CimInstance`, `Get-Acl`, and `Get-NetTCPConnection` that flags unquoted/writable service paths and exports services and listeners to CSV cleanly.
3. **Part C - Tier 2 Reading Verification (JavaScript/Electron & 4-Dialect SQL):**
   - Document a short annotated walkthrough of: (1) one frontend JavaScript or Electron `preload.js` snippet (identifying token storage, API/IPC route, and any DOM sink or missing `event.origin` validation), and (2) one multi-table SQL `JOIN` query plus a clear explanation rewriting an unsafe concatenated query into a parameterized query (noting `ORDER BY` allowlisting).
4. **Part D - Tier 3 Compile Bridge & Supply-Chain Audit (`Go` or `Rust`):**
   - Clone one active open-source security CLI (such as `ffuf` or `tlsx`), inspect `go.mod`/`Cargo.toml`, `init()` / `build.rs` hooks, and main entrypoints before building, compile it cleanly from source, and record the resulting binary path and SHA-256 checksum.

#### Recommended Gate `G1` Project Layout (`gate-g1-toolkit/`)

```text
gate-g1-toolkit/
|-- pyproject.toml          # uv / venv dependency metadata + ruff config
|-- lab_probe.py            # Async bounded TCP/TLS/HTTP recon CLI
|-- run_lab_probe.sh        # CRLF-safe Bash + jq pipeline wrapper
|-- win_triage.ps1          # Cross-version PS 5.1/7.6 service/ACL/socket script
|-- tier2-audit-notes.md    # JS/Electron sink + 4-dialect SQL parameterization walkthrough
`-- tier3-build-log.md      # Go/Rust pre-build hook audit + SHA-256 verification
```

### Gate `G1` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **Python CLI Reliability** | Runs cleanly inside `uv`/`venv`, passes `ruff`, handles timeouts/DNS errors/connection resets without stack-trace crashes, and enforces bounded concurrency + delay | Crashes on unreachable host, ignores timeouts, uses `shell=True`, or launches unbounded parallel connections |
| **Structured Output** | Produces valid parseable JSON (`jq .` succeeds), CSV, and clean Markdown summary with cert thumbprint/status metadata | Outputs unstructured terminal text only or broken JSON |
| **Bash & PowerShell Hygiene** | Bash wrapper uses `set -euo pipefail`, `tr -d '\r'`, proper quoting, and `jq` (`shellcheck` clean); PowerShell uses `Get-CimInstance` + `Get-Acl` + `Export-Csv` (`5.1`-compatible) | Bash fails on empty targets/CRLF/spaces or parses JSON with `grep`; PowerShell uses `Get-WmiObject` |
| **Tier 2 Fluency** | Correctly traces JS async/DOM/IPC/origin issues and writes valid SQL `JOIN`, parameterized fix, and `ORDER BY` allowlist note | Cannot explain why parameterized queries prevent SQLi or misses DOM/IPC sinks |
| **Tier 3 Compile Bridge** | Audits `go.mod`/`Cargo.toml` and `init()`/`build.rs` hooks before compiling an active Go/Rust CLI from source with recorded SHA-256 | Downloads unverified precompiled binary or runs `cargo build` without inspecting `build.rs` |

---

## 8. Common Beginner Pitfalls

1. **Trying to Master Five Languages Before Phase 2:** Spending four months on C++ templates and Rust lifetimes before learning web/network methodology causes premature burnout. Stick strictly to the 3-Tier Split and defer implant/exploit dev to Tracks A and C.
2. **Writing Unbounded Concurrency Loops:** Launching `asyncio.gather` over 5,000 URLs with no `asyncio.Semaphore` and no timeout exhausts local sockets, trips rate limiters, and knocks over fragile lab services.
3. **Passing Untrusted Target Strings Into `shell=True` / `os.system()`:** Interpolating target banners, URLs, or filenames into shell commands allows a malicious lab or engagement target to execute commands directly on your workstation.
4. **Blindly Compiling or Running Unreviewed GitHub PoCs:** Executing unreviewed scripts or running `cargo build` / `pip install` on uninspected repositories can detonate credential stealers via `build.rs`, `setup.py`, or Go `init()`. Always audit build hooks and network/exec calls inside an isolated container first.
5. **Parsing JSON and XML With `grep`/`awk`/`sed`:** Regex-scraping multi-line JSON breaks the moment field order or whitespace changes. Use `jq` in Bash and `json`/`xml.etree.ElementTree` in Python.
6. **Writing `PowerShell 7+`-Only Syntax for Native Targets (or Ignoring CRLF in Bash):** Native Windows hosts ship `Windows PowerShell 5.1`, and Windows-created target files carry `\r\n` line endings that break Bash pipelines unless stripped with `tr -d '\r'`.
7. **Polluting System Python (`sudo pip install`):** Installing offensive libraries directly into OS Python breaks Linux package managers (`apt`/`pacman`) and causes dependency conflicts. Always use `uv` or `python3 -m venv`.
8. **Assuming Encoding (`-EncodedCommand` / Base64) Hides PowerShell Activity:** PowerShell Script Block Logging (`Event ID 4104`) and `AMSI` inspect the decoded payload in memory regardless of Base64 or string concatenation tricks.

---

[Previous: Phase 0 - Foundations and Internals](phase-0-foundations-and-internals.md) | [Master Roadmap](../master-roadmap.md) | [Next: Phase 2 - Methodology, Threat Modeling and ASM](phase-2-methodology-and-recon.md)
