# Contributing to Penetration Testing Roadmap

[Back to Main README](README.md) | [Master Roadmap](master-roadmap.md) | [Tools Directory](resources/tools-directory.md) | [472 Free Labs](resources/tryhackme-rooms.md)

First off, **thank you** for considering contributing! This roadmap is a community-driven, living 2027 curriculum, and your input makes it stronger for security learners and practitioners worldwide.

---

## Quick Ways to Contribute

### 1. Suggest a New Resource
Found a high-signal TryHackMe room, active open-source tool, research blog, or technical handbook? [Open an issue](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/issues/new?template=resource-suggestion.md) with:
- The resource name and canonical HTTPS link
- Which section (`phases/`, `specializations/`, `guides/`, or `resources/`) it belongs to
- A brief explanation of why it adds practical operator or defensive value

### 2. Report a Broken, Archived, or Paywalled Link
Lab platforms and repositories change frequently. If you spot a broken link, a broken `#anchor` fragment, an archived tool repo, or a previously free resource that moved behind a paywall, [report it here](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/issues/new?template=broken-link-report.md).

### 3. Share Your Learning Journey
Completed a Gatekeeper Capstone (`G0`-`G6`), a Year 2+ Mastery Capstone (`MA`-`ME`), or one of the pacing schedules? Share your feedback in [Discussions](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/discussions):
- Which cadence (`12-15h`, `25h`, or `40h/week`) you used and how long each Phase took
- Where concepts or labs felt unclear
- Modern defensive telemetry or tooling gaps worth adding

### 4. Fix Typos, Formatting, or Technical Clarity
Small improvements matter. Submit a Pull Request directly for:
- Technical accuracy updates (such as RFCs, `OWASP` / `MITRE ATT&CK` / `MITRE ATLAS` taxonomies, Windows Event IDs, or active CLI flags)
- Typo, grammar, and clarity improvements
- Broken relative cross-links or heading `#anchor` fixes

### 5. Add a Tool to the Tools Directory
To propose an active tool in [resources/tools-directory.md](resources/tools-directory.md), confirm recent upstream commits (not archived or deprecated) and follow the existing table format:

```markdown
| **[NetExec (`nxc`)](https://github.com/Pennyw0rth/NetExec)** | Python | `Linux / macOS / WSL2` | Successor to CrackMapExec for SMB, LDAP, WinRM, MSSQL, RDP, and AD assessment |
```

### 6. Update the Free TryHackMe Checklist
When adding or re-classifying rooms in [resources/tryhackme-rooms.md](resources/tryhackme-rooms.md):
- Check for existing slugs and alias redirects so no room appears twice
- Move newly paywalled rooms to `Legacy Rooms (Now Subscriber-Only)` instead of leaving them in the free-tier count
- Update the category row count, total free count (`472`), and the [README.md](README.md) Free Labs badge when totals change

---

## Repository Structure

All content follows a unified architecture using lowercase `kebab-case` filenames with zero spaces outside root governance files:

- `README.md`, `master-roadmap.md`, `CHANGELOG.md`, `CITATION.cff`, `CONTRIBUTING.md`, `LICENSE`: Entry point, architectural syllabus, release history, citation metadata, contributor rules, and `CC BY-SA 4.0` legal text.
- `phases/`: Linear Year 1 Core Curriculum (`phase-0-foundations-and-internals.md` through `phase-6-reporting-compliance-and-portfolio.md`).
- `guides/`: Cross-cutting operational handbooks (`home-lab-blueprint.md` and `study-schedule.md`).
- `specializations/`: Year 2+ Elite Tracks (`track-a-red-teaming-and-evasion.md` through `track-e-mobile-hardware-and-iot.md`).
- `resources/`: Curated directories (`certifications.md`, `tools-directory.md`, `tryhackme-rooms.md`, and `community-channels.md`).

---

## Contribution Guidelines

<div align="center">
<table><tr><td>

<img src="assets/diagrams/CONTRIBUTING.md/Diagram_1_Contribution_Guidelines.png" alt="Contribution Guidelines" width="400"/>

</td></tr></table>
</div>

### For Issues
- Search existing issues before opening a duplicate report.
- Use the provided issue templates: [Resource Suggestion](.github/ISSUE_TEMPLATE/resource-suggestion.md), [Broken Link Report](.github/ISSUE_TEMPLATE/broken-link-report.md), or [Attribution Report](.github/ISSUE_TEMPLATE/attribution-report.md).
- Include exact file paths (for example, `phases/phase-3-web-and-api-exploitation.md`) and reproducible URLs or error details.

### For Pull Requests
1. **Fork** the repository and create a descriptive branch (`git checkout -b fix-phase-4-links`).
2. **Respect naming and hygiene rules** listed below.
3. **Verify all relative links, `#anchor` fragments, code snippets, and external URLs** before opening the PR.
4. **Describe what changed and why** clearly in your PR summary.

#### Pre-PR Verification Checklist
- [ ] Upstream tool repositories are active (non-archived) and replaced tools are listed in `resources/tools-directory.md`
- [ ] Zero em-dashes, zero en-dashes, and literal currency symbols escaped as `\$` outside backticks
- [ ] All non-loopback lab IPs, metadata endpoints, and internal domains wrapped in backticks or code blocks for `lychee` CI compliance
- [ ] Every relative `.md` link, `#anchor` fragment, and `Mermaid` block renders cleanly on GitHub
- [ ] Room/tool counts and cross-references synced across `README.md` and `master-roadmap.md` if totals changed
- [ ] All commands, scripts, and labs remain strictly scoped to isolated lab environments or authorized engagements

### Content and Technical Standards
- **English-Primary Policy:** Clear, globally accessible technical English is required across `README.md`, `master-roadmap.md`, `phases/`, `guides/`, `specializations/`, `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/`, and all Mermaid diagrams. Optional tagged non-English community educator channels belong exclusively inside the dedicated section of `resources/community-channels.md`.
- **Active-Maintained Tooling Rule:** Tools must be actively maintained with verifiable upstream activity. Do not add archived, deprecated, or 404 repositories, legacy Python 2 scripts, or AV-signatured backdoor wrappers.
- **Free-First Transparency:** Prioritize 100% free or clearly labeled free-tier resources. Never submit affiliate links, referral query strings, or disguised paid promotions.
- **Naming and Punctuation Hygiene:** Use lowercase `kebab-case` for all Markdown filenames outside standard root files (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CITATION.cff`, `LICENSE`). Use zero em-dashes and zero en-dashes, escape literal dollar currency symbols in prose with a leading backslash (rendering cleanly as \$199 without triggering math blocks, and never wrapping escaped currency in backticks), and never embed local filesystem URIs.
- **`lychee` CI Link Compliance:** Our automated workflow checks all Markdown files on `ubuntu-latest`:
  - Never link social-network profile URLs that return HTTP `999` (such as LinkedIn) in Markdown files.
  - Always enclose non-loopback lab IPs (`10.10.x.x`), cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`), internal domains (`.local`, `.htb`), OAST callback domains, and sample exploit URLs inside inline backticks or fenced code blocks.
  - Ensure every relative path matches exact case-sensitive filenames on Linux.
- **Mermaid Diagram Rules:** Use only GitHub-native `flowchart TD`, `flowchart LR`, or `sequenceDiagram` blocks. Double-quote `flowchart` node labels containing punctuation/parentheses/slashes/colons, keep `sequenceDiagram` `participant X as Alias` aliases unquoted, use zero HTML tags, zero `<alnum` patterns, zero literal `\n` escapes, and consistent dark-theme `classDef` styling.

### Attribution and Licensing
- This repository's original content is licensed under the [CC BY-SA 4.0 License](LICENSE).
- Reuse must preserve author attribution (`Sagar Biswas` / `SagarBiswas-MultiHAT`), link back to this repository, identify modifications, and share adaptations under the same license.
- Academic, editorial, and technical references should follow the citation metadata in [CITATION.cff](CITATION.cff).
- To report unattributed copies or altered attribution, use the [Attribution Report Template](.github/ISSUE_TEMPLATE/attribution-report.md).

### What We Are Not Looking For
- Paid course advertisements, referral codes, or affiliate links
- Content encouraging unauthorized or illegal testing
- Duplicate entries already covered in `phases/`, `specializations/`, or `resources/`
- Unverified AI-generated filler without hands-on technical validation

---

## Issue Labels

| Label | Description |
|---|---|
| `good first issue` | Suitable for first-time contributors |
| `help wanted` | Community assistance requested |
| `broken link` | Dead, redirected, archived, or newly paywalled link |
| `new resource` | Suggestion for a verified active tool, room, or reference |
| `enhancement` | Technical improvement to an existing handbook or guide |
| `hacktoberfest` | Eligible for Hacktoberfest contributions |

---

## Ideas We Welcome Help With

- [ ] Adding verified, high-signal free modern labs (Active Directory, Cloud/Kubernetes, Agentic AI, Mobile `MASVS v2.1.0`) to `resources/tryhackme-rooms.md`
- [ ] Contributing Blue-Team detection mappings (`Sysmon`, `Wazuh 4.14+`, `Tetragon`, `eslogger`, `CloudTrail`, `ATT&CK v20` `Detection Strategies`) alongside offensive techniques
- [ ] Reporting newly archived repositories, `MITRE ATLAS` (`v2026.MM`) updates, or exam pricing/format changes in `resources/`
- [ ] Validating modular `Tier 1 (8GB / Apple Silicon ARM64)` lab workflows in `guides/home-lab-blueprint.md`

---

## Code of Conduct

Be respectful, inclusive, and constructive. Everyone here is building stronger defensive and offensive engineering skills. Harassment, discrimination, or bad-faith behavior will not be tolerated.

---

**Questions?** Open a [Discussion](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap/discussions) or connect with [@SagarBiswas-MultiHAT](https://github.com/SagarBiswas-MultiHAT).

Thank you for helping keep this 2027 Penetration Testing Roadmap accurate, accessible, and practical.
