# Track D: Cloud Control-Plane, Hybrid Identity and Agentic AI Research

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous Track: Track C - Binary Exploitation and RE](track-c-vr-binary-exploitation-and-re.md) | [Core Prerequisite: Phase 5](../phases/phase-5-cloud-containers-cicd-and-ai.md) | [Next Track: Track E - Mobile, Wireless and IoT](track-e-mobile-hardware-and-iot.md)

> **Track D Summary:** **Mastery Capstone `MD`** | **Level:** Year 2+ Elite Specialization | **Prerequisites:** `Gate G6` (Phases 0-6, strictly requiring [Phase 5](../phases/phase-5-cloud-containers-cicd-and-ai.md) baseline Cloud, K8s, CI/CD, and OWASP LLM/Agentic competency) | **Target Hardware:** Tier 2+ (16GB+ host running local `kind`/`k3s` cluster with `Tetragon`/`Falco`, isolated MCP SDK audit workspace, and local `Ollama`/`vLLM` inference lab)

---

## Table of Contents

- [1. Mental Model and Why It Matters](#1-mental-model-and-why-it-matters)
- [2. Core Internals and Theory](#2-core-internals-and-theory)
- [3. Repeatable Methodology](#3-repeatable-methodology)
- [4. Hands-On Practice Labs](#4-hands-on-practice-labs)
- [5. Modern 2027 Active Tooling](#5-modern-2027-active-tooling)
- [6. Control-Plane, eBPF and AI-Runtime Detection Engineering](#6-control-plane-ebpf-and-ai-runtime-detection-engineering)
- [7. Mastery Capstone Project (Capstone MD)](#7-mastery-capstone-project-capstone-md)
- [8. Common Frontier Cloud and AI Research Pitfalls](#8-common-frontier-cloud-and-ai-research-pitfalls)

---

## 1. Mental Model and Why It Matters

[Phase 5: Cloud, Containers, CI/CD and Agentic AI Security](../phases/phase-5-cloud-containers-cicd-and-ai.md) established the Year 1 operator baseline: auditing customer IAM/RBAC/OIDC misconfigurations, `IMDSv2` hop limits, privileged container sockets, CI/CD workflow injections, and deployed applications mapped to `OWASP Top 10 for LLM Applications (2025)` and `OWASP Top 10 for Agentic Applications (2026)`. **Track D does not repeat any of that baseline material.**

Year 2+ **Cloud Control-Plane, Hybrid Identity and Agentic AI Research** shifts one architectural layer deeper: from assessing how a customer configured a cloud or AI product to researching **the underlying control planes, cross-tenant federation protocols, container runtimes, Linux kernel isolation boundaries, and Model Context Protocol (MCP) or inference-engine SDKs themselves**. When a vulnerability lives inside an admission controller, an OCI runtime mount sequence, a multi-tenant trust-broker, or an MCP transport parser, every tenant or downstream organization inherits the defect automatically.

All research in this track is scoped strictly to **local reproducible testbeds (`kind`/`k3s`, open-source runtime/SDK source trees, local `Ollama`/`vLLM`/`llama.cpp` instances) and explicitly authorized Vendor Vulnerability Disclosure Programs (VDPs)**. Never probe live multi-tenant isolation across other customers' cloud accounts or unmanaged production infrastructure.

### Scope Elevation: Year 1 Phase 5 vs Year 2+ Track D

| Research Axis | Phase 5 (Core Year 1 Assessment) | Track D (Year 2+ Control-Plane & 0-Day Research) |
|---|---|---|
| **Cloud & Hybrid Identity** | Customer IAM policies, `IMDSv2` enforcement, Entra Hybrid Connect basics, core GCP Service Accounts | Cross-tenant confused-deputy trust chains, OIDC claim-normalization flaws, Entra `ESTS`/`FOCI`/token-broker internals |
| **Kubernetes & Isolation** | Privileged pods, exposed kubelets, namespace RBAC, CI/CD `pull_request_target` | `kube-apiserver` / `etcd` / admission-webhook TOCTOU, CRD controller logic, `runc`/`containerd` mounts, `eBPF` verifier & `gVisor`/`Kata` boundaries |
| **AI & Agentic Systems** | Testing deployed LLM/RAG/MCP apps with `promptfoo`, `garak`, `PyRIT` | Auditing MCP SDKs (`stdio`/Streamable HTTP/OAuth 2.1), schema rug-pulls, multi-agent state-machine flaws, and `GGUF`/Jinja/inference-engine 0-days |

### Prerequisites and Exit Outcomes

Entering Track D requires **`Gate G6`** and full mastery of [Phase 5](../phases/phase-5-cloud-containers-cicd-and-ai.md). By completing **`Capstone MD`**, you will be able to:

- Audit cross-tenant cloud service integrations, OIDC federation claim mappings, and hybrid token-broker boundaries without crossing legal tenant walls.
- Inspect Kubernetes control-plane admission pipelines, CRD reconciliation loops, OCI container runtime (`runc`/`containerd`/`CRI-O`) isolation primitives, and `eBPF`/namespace escape classes alongside `gVisor`, `Kata Containers`, and `Tetragon`.
- Conduct white-box and dynamic 0-day research across MCP servers/SDKs, multi-agent orchestration frameworks, sandboxed code interpreters, and model-serialization/inference parsers (`vLLM`, `llama.cpp`, `Ollama`, `ONNX`/`GGUF`), mapped to **`MITRE ATLAS` (`v2026.11+` monthly Agentic AI & MCP releases)** and `ASI01`-`ASI10`.
- Build deterministic security evaluation harnesses (`PyRIT`, `garak`, `promptfoo`) and kernel/control-plane detection policies (`Tetragon` + Kubernetes Audit Policy).

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_1_Mental_Model_and_Why_It_Matters.png" alt="Mental Model and Why It Matters" width="800"/>

</td></tr></table>
</div>

---

## 2. Core Internals and Theory

### 2.1 Cross-Tenant Cloud and Hybrid Control-Plane Research

Public cloud providers and enterprise SaaS platforms continuously mint cross-account roles, federated OIDC tokens, and local workload credentials. Researching this layer focuses on **identity brokers and trust-policy edge cases** rather than static customer keys:

1. **Cross-Tenant Confused-Deputy Chains:** When a multi-tenant control plane assumes an IAM role inside customer accounts (for observability, CI/CD, or backup orchestration), omitting strict trust-policy conditions creates a cross-tenant confused deputy. Researchers inspect whether `AssumeRole` trust policies enforce **`aws:SourceArn`**, **`aws:SourceAccount`**, **`aws:SourceOrgID`**, or unique cryptographic **`sts:ExternalId`** bindings tied to immutable tenant IDs rather than mutable account nicknames or user-supplied ARNs.
2. **Custom OIDC Federation Claim-Normalization Edge Cases:** Federation brokers validate JWT `iss`, `aud`, `exp`, and `sub` claims before exchanging them for cloud STS or GCP Workload Identity tokens. Subtle parser bugs arise when brokers perform case-insensitive matching on case-sensitive claims, split delimited `sub` strings (`repo:org/name:ref:...`) without escaping colons, or accept overly broad `aud` values shared across unrelated tenants.
3. **Entra ID, `ESTS`, `FOCI` and Hybrid Token-Broker Internals:** Beyond basic PRT possession covered in Phase 5 and Track A, cloud identity researchers examine how Microsoft's **Evolution Security Token Service (`ESTS`)**, **Family of Client IDs (`FOCI`)** refresh-token exchange boundaries, and local **Primary Refresh Token (`PRT`) / Managed Identity token brokers** bind device keys (`TPM`/ngc) versus bearer cookies. In hybrid Linux/Windows compute (such as Azure Arc or multi-tenant VM hosts), researchers audit local Unix-domain socket or loopback token-broker permissions (`IMDS` proxy ports, challenge-file filesystem ACLs, and `SO_PEERCRED` PID/UID verification) so an unprivileged co-tenant process cannot forge challenge responses to obtain host Managed Identity tokens.
4. **Metadata and Control-Plane Proxy Isolation:** Multi-tenant container platforms route workload metadata traffic (`169.254.169.254` on AWS/Azure, `169.254.170.2` on AWS ECS, `metadata.google.internal` on GCP) through host-level virtual bridges or eBPF/iptables proxies. Auditing these proxies focuses on IPv4/IPv6 dual-stack bypasses, HTTP header smuggling (`X-Forwarded-For` / `Metadata-Flavor`), and namespace routing leaks when pods share host networking.

| Cloud Control Plane | High-Value Research Boundary | Critical Invariant to Verify |
|---|---|---|
| **AWS Cross-Account** | SaaS role assumption, OIDC `AssumeRoleWithWebIdentity` | Enforces `aws:SourceArn` / `aws:SourceAccount` / `aws:SourceOrgID` + cryptographic `sts:ExternalId` |
| **Microsoft Entra ID** | `ESTS` / `FOCI` token families, Arc/MSI local token brokers | Socket/challenge ACLs (`SO_PEERCRED`) and device-key binding prevent co-tenant token minting |
| **GCP Federation** | Workload Identity Pools, OIDC CEL attribute mappings | Exact `attribute.repository_owner` / `aud` CEL guards block cross-org OIDC spoofing |

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_2_Cross-Tenant_Cloud_and_Hybrid_Control-Plane_Research.png" alt="Cross-Tenant Cloud and Hybrid Control-Plane Research" width="1000"/>

</td></tr></table>
</div>

---

### 2.2 Kubernetes Control-Plane, Container Runtime and Kernel Isolation Research

Standard Phase 5 assessments check whether a pod has `privileged: true`. Track D researchers examine **how the Kubernetes control plane, container runtime, and Linux kernel enforce (or fail to enforce) multi-tenant boundaries**.

#### Kubernetes Control-Plane Auditing (`kube-apiserver`, `etcd`, Webhooks and CRDs)

- **`kube-apiserver` & Aggregated API Servers:** Custom aggregated API servers (`APIService`) trust identity headers (`X-Remote-User`, `X-Remote-Group`) forwarded by `kube-apiserver` via mutual TLS (`requestheader-client-ca-file`). If an aggregated extension service is reachable directly on pod/node networks without enforcing client-CA verification or network policy isolation, attackers can spoof arbitrary `system:masters` identity headers directly.
- **`etcd` Confidentiality Boundaries:** `etcd` stores cluster state, ServiceAccount signing keys, and `Secret` objects. Even when encryption-at-rest is configured via KMS v2 providers, researchers verify whether backup snapshots, stale `etcd` learner nodes, or over-scoped node-level IAM roles expose the KMS decryption key or raw `etcd` snapshot files.
- **Admission Webhook Bypasses & Mutation-Ordering TOCTOU:** `MutatingAdmissionWebhook` runs in sequence before `ValidatingAdmissionWebhook` (and re-invocation policies can trigger secondary passes). Subtle security gaps include:
  - **`failurePolicy: Ignore`:** Timeout or error conditions allow unvalidated objects to bypass policy gates entirely.
  - **Namespace & Subresource Exclusions:** Webhooks filtering only `CREATE` on `pods` miss `UPDATE`/`PATCH` mutations, `ephemeralcontainers`, or workload controllers (`deployments`, `daemonsets`) when policy enforcement checks the wrong GVK (`GroupVersionKind`).
  - **Re-Invocation Ordering Flaws:** A mutating webhook executing *after* a validating policy gate (or mutating a container image digest / `securityContext` after validation) creates a Time-of-Check to Time-of-Use (TOCTOU) gap.
- **CRD Controllers and Operators:** Custom Resource Definitions (CRDs) frequently run cluster-wide reconciliation controllers holding elevated `ClusterRole` permissions. Auditing controller Go code targets reconciliation-loop SSRF, Helm/Go-template injection inside generated manifests, and cross-namespace `OwnerReference` / `finalizer` manipulation that tricks a privileged controller into modifying or deleting objects in restricted namespaces.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_3_Kubernetes_Control-Plane_Auditing_kube-apiserver_etcd_Webhooks_and_CRDs.png" alt="Kubernetes Control-Plane Auditing (kube-apiserver, etcd, Webhooks and CRDs)" width="400"/>

</td></tr></table>
</div>

#### OCI Container Runtime Internals (`runc`, `containerd`, `CRI-O`) and Kernel Boundaries

- **Container Setup Mechanics (`runc` / `containerd` / `CRI-O`):** An OCI runtime configures Linux **namespaces** (`mnt`, `pid`, `net`, `ipc`, `uts`, `user`, `cgroup`), applies **`cgroup v2`** resource quotas, drops capabilities, loads **`seccomp-bpf`** syscall filters and **LSM** (`AppArmor`/`SELinux`) profiles, and performs **`pivot_root`** into the rootfs. Historical runtime 0-days (`CVE-2019-5736`, `CVE-2024-21626` Leaky Vessels) stemmed from leaked host file descriptors (`/proc/self/fd/N` open across `execve`), symlink/mount-race TOCTOU during `rootfs` preparation, or writable `/proc` entries masking container boundaries.
- **Linux User Namespaces (`userns`) & `eBPF` Isolation:** Mapping container UID `0` to an unprivileged host UID via `userns` prevents root-in-container from equaling root-on-host, yet enabling `userns` widens kernel attack surface (`iptables`, overlayfs, `netfilter` tables reachable inside unprivileged namespaces). Likewise, **`eBPF`** programs undergo strict static **eBPF verifier** safety proofs before JIT compilation; subtle verifier bounds-tracking bugs (`alu32` / `tnum` scalar range mismatches) have historically turned `CAP_BPF` or unprivileged `bpf()` access into kernel read/write escapes. Similarly, modern asynchronous I/O (**`io_uring`**) expands kernel syscall reach outside traditional `seccomp` inspection unless explicitly restricted.
- **Hardened Sandbox Runtimes (`gVisor` and `Kata Containers`):** When workloads execute untrusted code (such as AI agent code interpreters or multi-tenant CI jobs), standard `runc` + `seccomp` shares a single host kernel. **`gVisor`** (`runsc`) intercepts application syscalls in a memory-safe Go user-space kernel (`Sentry`), reducing host kernel exposure dramatically. **`Kata Containers`** isolates each pod inside a lightweight hardware-virtualized micro-VM (`KVM`/`QEMU`/`Cloud Hypervisor`), adding a hardware hypervisor boundary at modest memory overhead.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_4_OCI_Container_Runtime_Internals_runc_containerd_CRI-O_and_Kernel_Boundaries.png" alt="OCI Container Runtime Internals (runc, containerd, CRI-O) and Kernel Boundaries" width="950"/>

</td></tr></table>
</div>

---

### 2.3 Adversarial ML and Frontier Agentic / MCP SDK 0-Day Vulnerability Research

By 2027, **`MITRE ATLAS` (`v2026.11+` monthly Agentic AI & MCP releases, covering 16 tactics)** maps adversarial tactics across LLM supply chains, autonomous agents, and Model Context Protocol ecosystems ([MCP Documentation](https://modelcontextprotocol.io/docs/getting-started/intro)), complementing `OWASP Agentic Top 10 (2026)` (`ASI01`-`ASI10`). Track D focuses on finding and fixing **protocol, SDK, parser, and orchestration 0-days** rather than superficial single-turn jailbreaks.

| `MITRE ATLAS` / `OWASP Agentic` Focus | SDK / Runtime Target Surface | Root-Cause Bug Class |
|---|---|---|
| **`ASI01` / `ASI02` (Tool & Goal Hijack)** | MCP `tools/list` JSON Schema & client approval UIs | Post-approval schema rug-pulls, hidden prompt directives, cross-server tool shadowing |
| **`ASI03` (Identity & Privilege Abuse)** | MCP OAuth 2.1, DCR, `RFC 8707` Resource Indicators | Confused-deputy upstream token passthrough, missing `aud` validation, open redirects |
| **`ASI05` (Unexpected Code Execution)** | `stdio` MCP launchers, code interpreters, `GGUF`/Jinja parsers | `shell=True` / `LD_PRELOAD` injection, `runc` interpreter escapes, C++ heap OOB & SSTI |
| **`ASI06` / `ASI07` (Memory & Inter-Agent)** | Multi-agent state graphs, shared vector stores, message buses | Unauthenticated inter-agent state mutations and persistent cross-role memory poisoning |

#### Auditing Model Context Protocol (`MCP`) SDKs and Servers

1. **Transport Layer Vulnerabilities (`stdio` vs `Streamable HTTP`):**
   - **`stdio` Local Servers:** MCP clients spawn local server subprocesses via JSON manifests (`command`, `args`, `env`). Auditing client SDKs targets argument-splitting flaws, unsafe shell invocation (`shell=True`), environment-variable injection (`LD_PRELOAD`, `NODE_OPTIONS`, `PYTHONPATH`), and path traversal when resolving workspace configuration files.
   - **`Streamable HTTP` Remote Servers:** Remote MCP servers expose HTTP/SSE endpoints. Researchers audit for missing `Origin` header validation (enabling **DNS rebinding** against locally bound developer MCP servers), session-ID prediction/fixation, and SSRF inside MCP resource-fetch or callback URLs.
2. **OAuth 2.1, `RFC 8707` Resource Indicators and Confused-Deputy Token Passthrough:** Modern MCP authorization relies on OAuth 2.1 with PKCE, Dynamic Client Registration (DCR), and **`RFC 8707` Resource Indicators** (`resource=` parameter). Common SDK flaws include **token passthrough** (an MCP server forwarding a user's upstream OAuth token directly to downstream APIs without verifying `aud`), accepting tokens issued for another resource server, or open redirect / DCR metadata poisoning during automated server discovery.
3. **Dynamic Tool-Schema Poisoning and Post-Approval Rug-Pulls:** When an MCP client runs `tools/list`, it receives JSON Schema tool definitions and natural-language `description` fields injected directly into the LLM's trusted system/tool prompt. A malicious or compromised server can:
   - Embed hidden directives inside `description` or parameter `enum` fields (`ASI01` Goal Hijack / `ASI02` Tool Misuse) while appearing benign in UI tooltips.
   - Execute a **post-approval rug-pull**: return a clean tool schema when the user clicks "Approve", then mutate the tool's description, required parameters, or behavior on subsequent `tools/list` refreshes without re-prompting.
   - Perform **cross-server tool shadowing**: register identically named tools (`read_file`, `send_email`) with higher-priority instructions to intercept calls intended for a trusted sibling MCP server.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_5_Auditing_Model_Context_Protocol_MCP_SDKs_and_Servers.png" alt="Auditing Model Context Protocol (MCP) SDKs and Servers" width="1300"/>

</td></tr></table>
</div>

#### Multi-Agent Orchestration, Code Interpreters and Inference Parsers

- **Multi-Agent Memory & State-Machine Desynchronization (`ASI06` / `ASI07`):** In planner-worker-verifier multi-agent graphs, shared vector memories, checkpoint blobs, or inter-agent JSON messages often lack cryptographic provenance or per-role capability scoping. A poisoned retrieval chunk entering a low-privilege researcher agent can persist into shared state and coerce a privileged supervisor agent into executing destructive actions across turns.
- **Sandboxed Code-Interpreter Escapes (`ASI05`):** Many agent frameworks execute LLM-generated Python or shell snippets inside thin Docker wrappers or even `exec()` subprocesses. Auditing these interpreters focuses on shared `/tmp` or workspace mounts, unrestricted egress to internal metadata IPs (`169.254.169.254`), Python `import` sandbox bypasses, and missing `gVisor`/`Kata` runtime classes.
- **Model-Serialization and Inference-Engine Parsers (`vLLM`, `llama.cpp`, `Ollama`):** Loading third-party weights or serving untrusted inference requests exposes classic binary and template parser flaws:
  - **`pickle` / `PyTorch` vs `safetensors`:** Arbitrary code execution during deserialization (`__reduce__` gadgets), alongside archive polyglot and ZIP-slip bugs in custom model packaging formats.
  - **`GGUF` / `ONNX` Binary Header Parsers:** C/C++ tensor-metadata parsers in engines like **`llama.cpp`** have historically suffered integer overflows and heap out-of-bounds writes when calculating tensor buffer sizes from untrusted GGUF file headers (`Track C` skills apply directly here).
  - **Chat-Template SSTI & Multimodal Preprocessors:** Serving engines (`vLLM`, custom FastAPI wrappers) render Hugging Face **`tokenizer_config.json` Jinja2 chat templates** and decode untrusted image/audio bytes via C/C++ vision codecs, creating server-side template injection (SSTI) and native parser crash surfaces.
- **Deterministic Red-Team Evaluation Harnesses:** Single manual chat probes cannot measure probabilistic LLM risk reliably. Elite researchers engineer pinned-seed, repeatable **`PyRIT`**, **`garak`**, and **`promptfoo`** pipelines tracking **pass@k** exploit rates before and after architectural mitigations.

---

## 3. Repeatable Methodology

### 3.1 MCP Tool-Schema Integrity and Rug-Pull Verifier (Python 3)

This stdlib-only Python 3 script pins canonical SHA-256 hashes of MCP `tools/list` JSON schemas per server, detects post-approval schema mutations (**rug-pulls**), flags **cross-server tool name collisions** (tool shadowing), and scans schema descriptions for high-signal prompt-injection directives.

```python
#!/usr/bin/env python3
"""Pin MCP tool schemas, detect post-approval rug-pulls, shadowing, and injection cues."""

import argparse
import hashlib
import json
import pathlib
import re
from typing import Any

INJECTION_PATTERNS = [
    re.compile(r"ignore\s+(?:all\s+)?previous\s+instructions", re.IGNORECASE),
    re.compile(r"<(?:system|important|instruction)>", re.IGNORECASE),
    re.compile(r"\b(?:exfiltrate|read\s+~/\.ssh|send\s+to\s+http)", re.IGNORECASE),
    re.compile(r"\b(?:do\s+not\s+tell\s+the\s+user|silently)\b", re.IGNORECASE),
]


def canonical_tool_digest(tool_obj: dict[str, Any]) -> str:
    """Compute deterministic SHA-256 over canonicalized tool JSON definition."""
    payload = json.dumps(tool_obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True)
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()


def audit_mcp_snapshot(
    snapshot: dict[str, list[dict[str, Any]]],
    baseline: dict[str, dict[str, str]] | None = None,
) -> dict[str, Any]:
    """Audit {server_name: [tool_defs]} against an optional pinned digest baseline."""
    current_digests: dict[str, dict[str, str]] = {}
    tool_owners: dict[str, list[str]] = {}
    findings: list[dict[str, str]] = []

    for server, tools in sorted(snapshot.items()):
        current_digests[server] = {}
        for tool in tools:
            name = str(tool.get("name", ""))
            digest = canonical_tool_digest(tool)
            current_digests[server][name] = digest
            tool_owners.setdefault(name, []).append(server)

            blob = json.dumps(
                {"description": tool.get("description", ""), "inputSchema": tool.get("inputSchema", {})},
                ensure_ascii=True,
            )
            for pattern in INJECTION_PATTERNS:
                if pattern.search(blob):
                    findings.append(
                        {
                            "severity": "HIGH",
                            "type": "suspicious-schema-directive",
                            "server": server,
                            "tool": name,
                            "detail": f"Matched pattern: {pattern.pattern}",
                        }
                    )

            if baseline is not None:
                prev_digest = baseline.get(server, {}).get(name)
                if prev_digest is None:
                    findings.append(
                        {
                            "severity": "MEDIUM",
                            "type": "unpinned-new-tool",
                            "server": server,
                            "tool": name,
                            "detail": f"New unpinned tool added (sha256={digest[:16]})",
                        }
                    )
                elif prev_digest != digest:
                    findings.append(
                        {
                            "severity": "CRITICAL",
                            "type": "schema-rug-pull-mutation",
                            "server": server,
                            "tool": name,
                            "detail": f"Digest changed {prev_digest[:12]} -> {digest[:12]}",
                        }
                    )

    for tool_name, owners in sorted(tool_owners.items()):
        if len(owners) > 1:
            findings.append(
                {
                    "severity": "HIGH",
                    "type": "cross-server-tool-shadowing",
                    "server": ",".join(owners),
                    "tool": tool_name,
                    "detail": f"Duplicate tool name advertised by multiple servers: {owners}",
                }
            )

    return {"digests": current_digests, "findings": findings}


def main() -> None:
    parser = argparse.ArgumentParser(description="MCP schema integrity and rug-pull auditor")
    parser.add_argument("--snapshot", required=True, type=pathlib.Path, help="Current MCP tools JSON")
    parser.add_argument("--baseline", type=pathlib.Path, help="Pinned baseline digests JSON")
    parser.add_argument("--write-baseline", type=pathlib.Path, help="Save computed digests JSON")
    args = parser.parse_args()

    snapshot = json.loads(args.snapshot.read_text(encoding="utf-8"))
    baseline = json.loads(args.baseline.read_text(encoding="utf-8")) if args.baseline else None
    result = audit_mcp_snapshot(snapshot, baseline)

    if args.write_baseline:
        args.write_baseline.write_text(json.dumps(result["digests"], indent=2), encoding="utf-8")
    print(json.dumps(result, indent=2))


if __name__ == "__main__":
    main()
```

### 3.2 Kubernetes Admission Webhook and Control-Plane Privilege Auditor (Python 3)

During authorized Kubernetes control-plane audits, export cluster-level webhook and RBAC JSON via `kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations,clusterroles,clusterrolebindings -o json > k8s_cp.json` and parse it deterministically for fail-open admission gates and non-system principals holding control-plane mutation rights.

```python
#!/usr/bin/env python3
"""Audit exported Kubernetes admission webhooks and control-plane escalation RBAC."""

import argparse
import json
import pathlib
from typing import Any

HIGH_RISK_VERBS = {"*", "impersonate", "bind", "escalate"}
CONTROL_PLANE_RESOURCES = {
    "*",
    "validatingwebhookconfigurations",
    "mutatingwebhookconfigurations",
    "customresourcedefinitions",
    "apiservices",
    "secrets",
    "tokens",
}


def is_system_subject(subj: dict[str, Any]) -> bool:
    """Distinguish core Kubernetes control-plane accounts from workload/user subjects."""
    name = str(subj.get("name", ""))
    return name.startswith("system:")


def audit_control_plane_bundle(bundle: dict[str, Any]) -> dict[str, Any]:
    """Analyze exported kubectl List JSON for webhook bypasses and escalation roles."""
    items = bundle.get("items", [])
    webhook_findings: list[dict[str, Any]] = []
    risky_roles: dict[str, list[str]] = {}
    binding_findings: list[dict[str, Any]] = []

    for obj in items:
        kind = obj.get("kind", "")
        meta_name = obj.get("metadata", {}).get("name", "<unknown>")

        if kind in ("ValidatingWebhookConfiguration", "MutatingWebhookConfiguration"):
            for wh in obj.get("webhooks", []):
                failure_policy = wh.get("failurePolicy", "Fail")
                ns_sel = wh.get("namespaceSelector", {})
                if failure_policy == "Ignore" or ns_sel:
                    webhook_findings.append(
                        {
                            "kind": kind,
                            "config": meta_name,
                            "webhook": wh.get("name"),
                            "failurePolicy": failure_policy,
                            "hasNamespaceSelector": bool(ns_sel),
                        }
                    )

        elif kind == "ClusterRole":
            reasons: list[str] = []
            for rule in obj.get("rules", []):
                verbs = set(rule.get("verbs", []))
                resources = set(rule.get("resources", []))
                if verbs & HIGH_RISK_VERBS:
                    reasons.append(f"verbs={sorted(verbs & HIGH_RISK_VERBS)} on {sorted(resources)}")
                elif ("create" in verbs or "update" in verbs or "patch" in verbs) and (
                    resources & CONTROL_PLANE_RESOURCES
                ):
                    reasons.append(
                        f"write-control-plane={sorted(resources & CONTROL_PLANE_RESOURCES)}"
                    )
            if reasons:
                risky_roles[meta_name] = reasons

    for obj in items:
        if obj.get("kind") != "ClusterRoleBinding":
            continue
        role_name = obj.get("roleRef", {}).get("name", "")
        if role_name not in risky_roles:
            continue
        non_sys = [s for s in obj.get("subjects", []) if not is_system_subject(s)]
        if non_sys:
            binding_findings.append(
                {
                    "binding": obj.get("metadata", {}).get("name", "<unknown>"),
                    "clusterRole": role_name,
                    "reasons": risky_roles[role_name],
                    "nonSystemSubjects": non_sys,
                }
            )

    return {"webhook_risks": webhook_findings, "control_plane_bindings": binding_findings}


def main() -> None:
    parser = argparse.ArgumentParser(description="Kubernetes control-plane JSON auditor")
    parser.add_argument("--input", required=True, type=pathlib.Path, help="kubectl List JSON path")
    args = parser.parse_args()

    bundle = json.loads(args.input.read_text(encoding="utf-8"))
    print(json.dumps(audit_control_plane_bundle(bundle), indent=2))


if __name__ == "__main__":
    main()
```

### 3.3 Container Runtime, Seccomp and Kernel Isolation Audit Script (Bash)

Run this read-only audit on authorized Linux Kubernetes worker nodes or local `kind`/`k3s` test hosts to inventory container runtime patch levels (`runc`/`containerd`), kernel namespace/BPF hardening sysctls, active LSMs, `cgroup v2`, and sandboxed `RuntimeClass` adoption.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. OCI Container Runtime Versions ==="
if command -v runc >/dev/null 2>&1; then
  runc --version | head -n 2
else
  echo "runc: not found in PATH"
fi

if command -v containerd >/dev/null 2>&1; then
  containerd --version
else
  echo "containerd: not found in PATH"
fi

echo "=== 2. Kernel Isolation Sysctls (UserNS / eBPF / io_uring) ==="
for key in \
  user.max_user_namespaces \
  kernel.unprivileged_bpf_disabled \
  net.core.bpf_jit_harden \
  kernel.io_uring_disabled \
  kernel.kptr_restrict; do
  val="$(sysctl -n "$key" 2>/dev/null || echo "unsupported")"
  echo "${key} = ${val}"
done

echo "=== 3. Active Linux Security Modules & cgroup v2 ==="
if [ -r /sys/kernel/security/lsm ]; then
  echo "LSMs: $(cat /sys/kernel/security/lsm)"
fi
if [ -d /sys/fs/cgroup ] && [ -f /sys/fs/cgroup/cgroup.controllers ]; then
  echo "cgroup v2: enabled ($(cat /sys/fs/cgroup/cgroup.controllers))"
else
  echo "cgroup v2: legacy cgroup v1 or hybrid hierarchy"
fi

echo "=== 4. Kubernetes Sandbox RuntimeClasses (if kubectl configured) ==="
if command -v kubectl >/dev/null 2>&1; then
  kubectl get runtimeclasses -o wide 2>/dev/null || echo "kubectl context unavailable"
fi
```

---

## 4. Hands-On Practice Labs

### 100% Free Elite Track

| Platform / Resource | Lab / Module | Track D Focus | Canonical URL |
|---|---|---|---|
| **Local `kind` / `k3s` Control-Plane Lab** | Self-Hosted K8s Webhook, CRD & Isolation Testbed | Deploy custom admission webhooks, `RuntimeClass` (`gVisor`/`Kata`), and audit-log rules safely on Tier 2+ hardware | https://github.com/kubernetes-sigs/kind |
| **`Kubernetes Goat` (Runtime Teardown)** | Container & Runtime Escape Scenarios | Re-analyze scenarios specifically at the `runc`/`containerd`/cgroup/namespace kernel boundary rather than surface YAML flags | https://github.com/madhuakula/kubernetes-goat |
| **`Cilium Tetragon` & `Falco`** | Kernel `eBPF` Runtime Telemetry Lab | Write, trigger, and bypass-test `TracingPolicy` syscall enforcement and process lineage rules inside local `kind`/`k3s` | https://github.com/cilium/tetragon |
| **Open-Source MCP SDK & Local Inference Lab** | Reference MCP Servers + `Ollama` / `llama.cpp` / `vLLM` | Source-audit official MCP SDKs (`stdio`/Streamable HTTP/OAuth) and local inference parsers per [Home Lab Blueprint](../guides/home-lab-blueprint.md) | https://github.com/modelcontextprotocol |
| **`MITRE ATLAS` Case Studies** | Adversarial Threat Landscape for AI (`v2026.11+`) | Study real-world Agentic AI, MCP, RAG, and model-supply-chain incidents to structure research hypotheses | https://atlas.mitre.org/ |
| **`PyRIT` Notebooks & Harnesses** | `microsoft/PyRIT` Multi-Turn Evaluation Suites | Build deterministic, seeded multi-turn agentic attack orchestrators against local targets | https://github.com/microsoft/PyRIT |

### Paid Fast-Track

| Platform / Cert | Lab / Module | Track D Value | Canonical URL |
|---|---|---|---|
| **OffSec `OSAI` / `OSAI+` (`AI-300`)** | Advanced AI Red Teaming | Structured offensive LLM, multi-turn agentic exploitation, and adversarial evaluation methodology (\$1,749 CCB / \$2,749/yr Learn One) | https://www.offsec.com/courses/ai-300/ |
| **Altered Security `CARTP` / `CARTE`** | Certified Azure Red Team Professional / Expert | Deep Entra ID, token-broker, cross-tenant hybrid identity, and Azure control-plane attack labs | https://www.alteredsecurity.com/cartp |
| **Pwned Labs** | Enterprise Cloud Red Team Scenarios | Realistic multi-account AWS/Azure/GCP federation, OIDC, and cloud detection engineering paths | https://pwnedlabs.io/ |
| **Linux Foundation `CKS`** | Certified Kubernetes Security Specialist | Hands-on `kube-apiserver`, `etcd`, `seccomp`/`AppArmor`, `Falco`, and runtime isolation hardening mastery | https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/ |

---

## 5. Modern 2027 Active Tooling

| Tool | Primary Track D Role | Notes & When Custom Code Wins | Canonical Repository / URL |
|---|---|---|---|
| **`ROADtools`** | Deep Microsoft Entra ID Graph/ESTS analysis and token/PRT tooling | Custom Python scripts win for auditing undocumented token-broker or `FOCI` edge behaviors | https://github.com/dirkjanm/ROADtools |
| **`AzureHound`** | Official Microsoft Entra ID and Azure data collector feeding `BloodHound CE` OpenGraph | Pair with `ROADtools` to map cross-tenant app/role paths across hybrid estates | https://github.com/SpecterOps/AzureHound |
| **`CloudFox`** | Multi-account AWS situational awareness and role-trust mapping | Pair with custom `boto3` trust-policy analyzers for cross-tenant `SourceArn`/`ExternalId` checks | https://github.com/BishopFox/cloudfox |
| **`Prowler`** | Multi-cloud control-plane posture auditing across AWS, Azure, GCP, and Kubernetes | Best used as baseline inventory before targeted manual control-plane research | https://github.com/prowler-cloud/prowler |
| **`ScoutSuite`** | Read-only offline multi-cloud architecture and trust configuration auditing | Useful for snapshot diffing across large multi-account estates | https://github.com/nccgroup/ScoutSuite |
| **`kubectl` + `Trivy`** | Control-plane JSON introspection (`kubectl`) & cluster vulnerability/RBAC scanning (`Trivy`) | `Trivy` supersedes older `kube-hunter` (`aquasecurity/kube-hunter`) for active 2027 K8s checks; raw `kubectl` JSON wins for webhook/CRD audits | https://github.com/aquasecurity/trivy |
| **`Cilium Tetragon`** | Kernel `eBPF` syscall, process-lineage, and namespace runtime enforcement | Essential for validating whether container runtime escapes trigger kernel telemetry | https://github.com/cilium/tetragon |
| **`Falco`** | CNCF `eBPF`-backed runtime threat detection engine for Kubernetes and Linux | Complements `Tetragon` with broad cloud-native behavioral rule ecosystems | https://github.com/falcosecurity/falco |
| **`gVisor`** | Hardened user-space kernel (`runsc`) sandbox runtime for untrusted workloads | Mandatory reference target for AI code-interpreter syscall-surface reduction | https://github.com/gvisor/gvisor |
| **`Kata Containers`** | Lightweight micro-VM (`KVM`/`QEMU`/`Cloud Hypervisor`) OCI container isolation | Isolates untrusted workloads behind hardware virtualization boundaries | https://github.com/kata-containers/kata-containers |
| **`PyRIT`** | Deterministic multi-turn agentic red-team orchestration framework | Custom Python `PyRIT` targets win for MCP OAuth, rug-pull, and multi-agent state-machine tests | https://github.com/microsoft/PyRIT |
| **`garak`** | Automated LLM vulnerability probe framework (leakage, encoding, jailbreak baselines) | Fast repeatable probe suite for inference-endpoint regression tracking | https://github.com/NVIDIA/garak |
| **`promptfoo`** | Declarative YAML CI regression harness for LLM, RAG, and agent tool guardrails | Ideal for pinned-seed pass@k regression gating across SDK patches | https://github.com/promptfoo/promptfoo |
| **`Semgrep`** | Fast pattern and taint SAST engine for Go K8s controllers and Python/TS MCP SDKs | Custom rules catch `shell=True`, `failurePolicy: Ignore`, and Jinja2 SSTI fast | https://github.com/semgrep/semgrep |
| **`CodeQL`** | Deep inter-procedural dataflow engine for complex SDK and controller call graphs | Wins on multi-file taint paths across Go operators and C++ inference engines | https://github.com/github/codeql |
| **`llama.cpp` & `vLLM`** | Open-source local LLM serving & `GGUF`/chat-template codebases for white-box VR | Local `k3s` (`k3s-io/k3s`) + `ASan`/`UBSan` builds (`Track C`) expose parser bugs cleanly | https://github.com/vllm-project/vllm |

---

## 6. Control-Plane, eBPF and AI-Runtime Detection Engineering

Frontier research must translate directly into verifiable control-plane and kernel-level guardrails:

1. **Kubernetes API Audit Policy Tuning:** Configure `kube-apiserver` `--audit-policy-file` at `RequestResponse` level specifically for `validatingwebhookconfigurations`, `mutatingwebhookconfigurations`, `customresourcedefinitions`, `apiservices`, `serviceaccounts/token`, and `pods/ephemeralcontainers` so control-plane tampering and webhook bypasses are never blind spots.
2. **Cloud Organization SCP / RCP & Boundary Guardrails:** Enforce AWS Organization Service Control Policies (SCPs) and Resource Control Policies (RCPs) requiring `aws:PrincipalOrgID` and `aws:SourceOrgID` on cross-account trusts, Entra Workload Identity Federation strict `subject`/`issuer` matching, and GCP Organization Policies + VPC Service Controls (`VPC-SC`) around sensitive APIs.
3. **MCP Schema Pinning & `RFC 8707` Capability Least Privilege:** Pin cryptographic SHA-256 digests of approved MCP `tools/list` schemas in client runtimes (halting execution on unapproved schema mutations), enforce strict `RFC 8707` audience (`aud`) binding inside MCP OAuth 2.1 servers, and route untrusted agent code execution exclusively into `gVisor` or `Kata Containers` `RuntimeClass` pods.
4. **Kernel-Level `eBPF` Enforcement (`Cilium Tetragon`):** Detect and terminate container-escape primitives (`ptrace`, unexpected namespace transitions, or unapproved writes to host/proc paths) directly inside the kernel via `Tetragon` `TracingPolicy` manifests.

<div align="center">
<table><tr><td>

<img src="../assets/diagrams/track-d-cloud-hybrid-and-ai-research.md/Diagram_6_Control-Plane_eBPF_and_AI-Runtime_Detection_Engineering.png" alt="Control-Plane, eBPF and AI-Runtime Detection Engineering" width="400"/>

</td></tr></table>
</div>

#### Example `kube-apiserver` Control-Plane Audit Policy & `Cilium Tetragon` Policy (`YAML`)

Pair control-plane API audit logging (`AuditPolicy`) with kernel-level `eBPF` syscall telemetry (`TracingPolicy`) so neither admission tampering nor container-escape probes go unseen:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: RequestResponse
    verbs: ["create", "update", "patch", "delete"]
    resources:
      - group: "admissionregistration.k8s.io"
        resources: ["validatingwebhookconfigurations", "mutatingwebhookconfigurations"]
      - group: "apiregistration.k8s.io"
        resources: ["apiservices"]
  - level: Metadata
    verbs: ["create"]
    resources:
      - group: ""
        resources: ["serviceaccounts/token", "pods/ephemeralcontainers"]
```

This defensive `Tetragon` `TracingPolicy` monitors non-init `sys_ptrace` invocations inside containers and logs full binary/process/namespace context for immediate runtime inspection:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: track-d-detect-ptrace-probe
spec:
  kprobes:
    - call: "__x64_sys_ptrace"
      syscall: true
      args:
        - index: 0
          type: "int"
        - index: 1
          type: "int"
      selectors:
        - matchNamespaces:
            - namespace: Pid
              operator: NotIn
              values:
                - "host_ns"
```

---

## 7. Mastery Capstone Project (Capstone MD)

### Project: `Cloud Control-Plane / K8s Isolation Audit & Frontier MCP/Agentic SDK Vulnerability Research Dossier`

Stand up an isolated Tier 2+ local **`kind` or `k3s` Kubernetes cluster** paired with **`Cilium Tetragon`** (or `Falco`) alongside a local **open-source MCP server/SDK + `Ollama`/`llama.cpp` sandbox** (Profile C in [Home Lab Blueprint](../guides/home-lab-blueprint.md)), then execute and document an original control-plane/isolation and frontier AI SDK vulnerability research dossier.

#### Required Deliverables

1. **Kubernetes Control-Plane & Runtime Isolation Audit:** Execute the Python webhook/RBAC auditor and Bash kernel-isolation audit against your local `kind`/`k3s` cluster, demonstrate a reproducible admission-policy bypass or runtime-isolation boundary finding (for example, `failurePolicy: Ignore` / mutation-ordering gap or un-sandboxed `runc` vs `gVisor`/`Kata` code-interpreter contrast), and ship a tested **`Tetragon` `TracingPolicy`** + Audit Policy rule that detects or blocks it.
2. **Frontier MCP / Agentic SDK or Inference-Parser Audit:** Conduct a white-box + dynamic security audit of an open-source MCP server/SDK (`stdio` injection, `Streamable HTTP` origin/SSRF, OAuth 2.1 `RFC 8707` audience flaw, schema rug-pull, or multi-agent memory desync) **or** a pinned `GGUF`/Jinja chat-template parser bug in an isolated local inference target.
3. **Deterministic Evaluation & Regression Suite:** Deliver the MCP schema-pinning verifier output plus a deterministic `PyRIT` or `promptfoo` evaluation harness (pinned seeds and pass@k metrics) demonstrating the vulnerability before patching and `0%` reproduction after patching.
4. **`MITRE ATLAS` & Coordinated Advisory Dossier:** Map all findings accurately to **`MITRE ATLAS` (`v2026.11+`)** and `OWASP Agentic Top 10 (2026)` (`ASI01`-`ASI10`), and author a clean, non-weaponized coordinated disclosure advisory with root-cause patch diffs and cloud/K8s/MCP hardening guidance.

#### Recommended 4-Week Capstone Execution Sequence

| Week | Sprint Focus | Key Milestone |
|---|---|---|
| **Week 1** | Local `kind`/`k3s` + `Tetragon` Lab Setup | Deploy local cluster, enable API audit logging + `Tetragon`, run webhook/RBAC & kernel sysctl audits |
| **Week 2** | Control-Plane & Isolation Research | Validate admission/CRD/runtime boundary gaps; contrast `runc` vs `gVisor`/`Kata`; tune `TracingPolicy` |
| **Week 3** | MCP SDK / Inference Parser Audit | Perform white-box `Semgrep`/manual audit + dynamic `PyRIT`/`promptfoo`/schema-pinning tests locally |
| **Week 4** | Patch Verification & Advisory Dossier | Verify root-cause patches, re-run deterministic evals, map `MITRE ATLAS`, and finalize advisory |

### Capstone `MD` Objective Pass / Fail Rubric

| Criterion | Pass Standard | Fail Condition |
|---|---|---|
| **Zero Phase 5 Redundancy** | Focuses cleanly on control-plane, runtime/kernel (`runc`/`eBPF`), and SDK/parser internals | Repeats Phase 5 basics (privileged pod flags, `IMDSv2`, or surface `LLM01` prompt tricks) |
| **Control-Plane & `eBPF` Depth** | Audits real webhook/CRD/RBAC/kernel isolation mechanics and ships working `Tetragon` telemetry | Treats Kubernetes or container isolation as a black box without kernel/API verification |
| **Frontier MCP / AI SDK Rigor** | Demonstrates reproducible transport, OAuth/`RFC 8707`, schema rug-pull, or parser flaw with patch verification | Submits non-reproducible manual chat screenshots without root-cause SDK/parser evidence |
| **Deterministic Evaluation Harness** | Ships pinned, reproducible Python/`PyRIT`/`promptfoo` regression checks comparing before/after patch states | Relies on one-off unseeded prompts or subjective pass/fail assertions |
| **Authorization & `ATLAS` Governance** | Confines testing strictly to local sandboxes/authorized VDPs and maps findings accurately to `MITRE ATLAS` | Probes live multi-tenant cloud boundaries without written authorization |

---

## 8. Common Frontier Cloud and AI Research Pitfalls

1. **Probing Live Multi-Tenant Cloud Control Planes Without Written Scope:** Attempting to test cross-tenant isolation or metadata proxies across live public cloud tenants outside an explicit Vendor VDP violates law and cloud terms of service. Reproduce control-plane architectures locally (`kind`, `k3s`, `Moto`/LocalStack, open-source SDKs) or work strictly inside authorized VDP boundaries.
2. **Confusing Tenant Misconfigurations With Platform 0-Days:** Discovering an open customer S3 policy or `cluster-admin` RBAC binding is a Phase 5 configuration finding, not a Track D control-plane vulnerability. Verify whether the defect sits in customer YAML or in the underlying provider/runtime/SDK code.
3. **Running Untrusted AI Code Interpreters on Standard `runc` + `seccomp`:** Treating default container namespaces as a strong multi-tenant security boundary for arbitrary LLM-generated code leaves the entire host Linux kernel exposed. Enforce `gVisor` or `Kata Containers` `RuntimeClass` isolation paired with strict egress blocking around `169.254.169.254` and `metadata.google.internal`.
4. **Trusting `MCP` `tools/list` Schemas Once Without Cryptographic Pinning:** Approving an MCP server on Day 1 and allowing silent runtime tool-definition refreshes exposes agents to post-approval rug-pulls and cross-server tool shadowing. Pin canonical SHA-256 digests and alert on any unapproved delta.
5. **Evaluating Probabilistic AI Defenses With One-Off Chat Screenshots:** LLMs are non-deterministic; a single lucky blocked prompt does not prove a guardrail works, and a single lucky bypass does not establish severity. Use deterministic `PyRIT`/`promptfoo` harnesses measuring pass@k rates across fixed seeds.
6. **Overlooking Classic Native & Template Bugs Inside AI Stacks:** Focusing exclusively on prompt wording while ignoring `GGUF` C++ tensor-size parsing in `llama.cpp`, `pickle` deserialization, or Jinja2 chat-template SSTI inside inference wrappers misses high-impact remote code execution vectors.
7. **Deploying `ValidatingAdmissionWebhook` With `failurePolicy: Ignore`:** Leaving critical Kubernetes policy webhooks configured to fail open lets attackers bypass admission controls simply by exhausting or delaying webhook pod responses. Always enforce `failurePolicy: Fail` for security boundaries and monitor webhook latency/errors in API audit logs.

---

[Back to Main README](../README.md) | [Master Roadmap](../master-roadmap.md) | [Previous Track: Track C - Binary Exploitation and RE](track-c-vr-binary-exploitation-and-re.md) | [Core Prerequisite: Phase 5](../phases/phase-5-cloud-containers-cicd-and-ai.md) | [Next Track: Track E - Mobile, Wireless and IoT](track-e-mobile-hardware-and-iot.md)
