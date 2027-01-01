# Nagarajulu (Naga) Aerakoni

**Senior Software & Distributed Systems Engineer** · **Independent Security Researcher**  
*Seattle, WA · Claude Certified Architect Foundations · Distributed Systems, Runtime Information-Flow Control (IFC) & Model Context Protocol (MCP) Security*

[![GitHub — mcp-cage](https://img.shields.io/badge/Featured%20Project-mcp--cage%20v0.5.0-1f6feb?style=flat-square&logo=github)](https://github.com/nagarajulu/mcp-cage)
[![PyPI — mcp-cage](https://img.shields.io/pypi/v/mcp-cage.svg?style=flat-square)](https://pypi.org/project/mcp-cage/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24642291.svg)](https://doi.org/10.5281/zenodo.24642291)
[![SSRN Paper](https://img.shields.io/badge/SSRN-Abstract%207766138-0f766e?style=flat-square)](https://papers.ssrn.com/abstract=7766138)
[![Published GHSAs](https://img.shields.io/badge/Published%20GHSAs-32%20Credited-dc2626?style=flat-square&logo=github)](https://github.com/nagarajulu#published-security-advisories)
[![Assigned CVEs](https://img.shields.io/badge/Assigned%20CVEs-8%20Published-b91c1c?style=flat-square)](https://github.com/nagarajulu#published-security-advisories)
[![Live Interactive Sandbox](https://img.shields.io/badge/🌐%20Interactive%20Web%20Sandbox-nagarajulu.github.io%2Fmcp--cage-06b6d4?style=flat-square)](https://nagarajulu.github.io/mcp-cage/)
[![CI Status](https://github.com/nagarajulu/mcp-cage/actions/workflows/ci.yml/badge.svg)](https://github.com/nagarajulu/mcp-cage/actions/workflows/ci.yml)
[![AI Security Primer](https://img.shields.io/badge/📖%20AI%20Security%20Primer-160%20Pages%20%C2%B7%2025%20Labs-0969da?style=flat-square)](https://nagarajulu.github.io/ai-security-primer/)
[![Researcher Homepage](https://img.shields.io/badge/🌐%20Homepage-aerakoni.org-0f4c81?style=flat-square)](https://aerakoni.org/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Nagarajulu%20Aerakoni-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=cLR5uyIAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--4269--0169-a6ce39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-4269-0169)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nagarajulu-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nagarajulu/)
[![KineticBloom](https://img.shields.io/badge/🌱%20KineticBloom-kineticbloom.org-10b981?style=flat-square)](https://github.com/nagarajulu/kinetic-bloom)

---

### About Me

I design and build high-assurance distributed systems, deterministic runtime security architectures for autonomous AI agents, and evidence-based assistive applications. My security research and engineering focus on **OS-process-isolated reference monitors**, **decentralized Information-Flow Control (DIFC)**, and **protocol-level security** for the **Model Context Protocol (MCP)** and modern coding agents (**Claude Code**, **Cursor**, **OpenAI Codex CLI**, **Google Gemini CLI**, and **Google Antigravity `agy`**).

---

### Featured Open-Source Projects & Applications

#### 1. 🛡️ [`mcp-cage`](https://github.com/nagarajulu/mcp-cage) (`v0.5.0`) — Zero-Code Wire & Native-Hook Security Firewall for AI Coding Agents & MCP
> *"Gitleaks + Little Snitch for AI Coding Agents"* — **100% Python 3.11+ Standard Library · Zero External Dependencies**  
> 📄 **WIRE-DIFC Paper:** [**`DOI: 10.5281/zenodo.24642291`**](https://doi.org/10.5281/zenodo.24642291) · [**`SSRN: 7766138`**](https://papers.ssrn.com/abstract=7766138) · 🌐 **Live Sandbox & Docs:** [**`nagarajulu.github.io/mcp-cage`**](https://nagarajulu.github.io/mcp-cage/) · 📦 **PyPI:** [**`pip install mcp-cage`**](https://pypi.org/project/mcp-cage/) · 💻 **GitHub:** [**`nagarajulu/mcp-cage`**](https://github.com/nagarajulu/mcp-cage)

Modern AI coding agents regularly encounter the **Lethal Trifecta** (private credential access + untrusted external content ingestion + external network/shell actuation). **`mcp-cage`** enforces deterministic, non-bypassable security boundaries outside the LLM context window across both **Plane A (`stdio` MCP JSON-RPC 2.0 Wire Proxy)** and **Plane B (Native Agent Lifecycle Hooks)**:

- **Cross-Process Bidirectional Secret Vault & Leaf-Level JSON Scrubbing (`SQLite WAL`):** Scrubs 18+ secret classes across `tools/call`, `resources/read`, `prompts/get`, and nested JSON leaves into `<MCP_REDACTED_...>` / destination-bound FPE tokens before they enter the LLM context window, blocking untrusted rehydration, raw secret egress, and confused-deputy secret oracles.
- **Dual-Lattice Wire-DIFC, Multi-Tab Session Isolation & Atomic Hash-Chained Audit Ledger:** Tracks monotonic `(Integrity, Confidentiality)` state via `BEGIN IMMEDIATE` WAL transactions (`0o700`/`0o600` POSIX perms) with strict multi-tab Plane A↔B isolation, SHA-256 hash-chained `audit.jsonl`, line-span WAL provenance (`CLAUDE.md`/`.cursorrules`/`MEMORY.md`), reverse-channel `sampling`/`roots`/`elicitation` routing, `OverServe` ($93.88\times$) loop arrest (`CausalStateProgressGovernor`), and 5-minute workspace edit leases.
- **34-Mechanism Empirical CWE Parameter Firewall:** Zero-config wire guards blocking runtime endpoint repointing (`GHSA-rvjm-7hvp-f868` / `CVE-2026-160650`), embedded POSIX command substitution (`CWE-78`), REST path/delimiter smuggling (`CWE-22`), CLI flag & `git::ext::` transport injection (`CWE-88`), comment-split SQLi/Cypher/NoSQLi (`CWE-89`/`CWE-943`), Python AST sandbox escapes & SSTI (`CWE-94`/`CWE-1336`), XXE (`CWE-611`), pickle/YAML deserialization (`CWE-502`), and octal/hex/CGNAT/NAT64/IPv6 cloud metadata SSRF (`CWE-918`).
- **21-Vector Polyglot `audit-server` Cross-File Parity Engine, 7-Vector `audit-skills`, 14-IDE `protect` & Kernel Sandbox Compiler:** Hunts 0-day MCP server sinks across 8 languages (SARIF v2.1.0 + `--auto-patch`), scans `SKILL.md`/`CLAUDE.md`/`scripts/*.py` AST for Unicode smuggling (`CVE-2021-42574`) and capability drift, auto-wraps 14+ IDE/CLI configs (`mcp-cage protect --discover-host --profile local-dev`), compiles hardened macOS Seatbelt SBPL / Linux `bwrap`/Landlock profiles, and runs live OWASP MCP/Agentic Top 10 posture audits (`mcp-cage compliance-report`), verified across 15 regression suites.

---

#### 2. 📖 [`ai-security-primer`](https://github.com/nagarajulu/ai-security-primer) (`v1.0`) — The AI Security Primer: Security Fundamentals, AI & Agentic Breaches, and Defenses
> *A free, vendor-neutral, diagram-first study guide & lab suite (`CC BY 4.0` content · `MIT` code)*  
> 🌐 **Interactive Web Reader + Vector PDF Export:** [**`https://nagarajulu.github.io/ai-security-primer/`**](https://nagarajulu.github.io/ai-security-primer/) · 💻 **GitHub:** [**`https://github.com/nagarajulu/ai-security-primer`**](https://github.com/nagarajulu/ai-security-primer)

A complete 9-part engineering reference (**160 reviewed pages · 25 hands-on Break-and-Fix labs**) mapping modern LLM, RAG, and MCP/agentic vulnerabilities directly back to foundational systems security principles (*code/data collapse, confused deputies, least privilege, unchecked egress, and supply-chain trust*):

- **End-to-End 9-Part Curriculum:** Covers security fundamentals (CIA, threat modeling, IFC, sandboxing), LLM & MCP internals, why AI breaks classical boundaries (*Lethal Trifecta* & Rule of Two), real-world breach post-mortems with attack-sequence diagrams, defense architectures, and production checklists.
- **25 Offline Break-and-Fix Labs (`labs/`):** Hands-on, reproducible exercises where engineers first exploit an insecure AI/MCP workflow and then implement and verify the deterministic fix.
- **Standards Crosswalk & Interactive Reader:** Maps every attack and defense across **OWASP Top 10 for LLM & Agentic Applications**, **MITRE ATLAS**, and **NIST AI RMF**, published as a searchable static web reader with light/dark mode and single-page or whole-Part vector PDF export.

---

#### 3. 🌱 [`kinetic-bloom`](https://github.com/nagarajulu/kinetic-bloom) — 10-Minute Home Movement & Primitive Reflex Co-Regulation Companion
> 🌐 **Live Web Application:** [**`https://kineticbloom.org`**](https://kineticbloom.org) · 💻 **GitHub:** [**`https://github.com/nagarajulu/kinetic-bloom`**](https://github.com/nagarajulu/kinetic-bloom)

A privacy-first, offline-capable progressive web application (React 19, TypeScript, TailwindCSS, WCAG 2.2 AA) built for parents, caregivers, and pediatric occupational therapists to support neurodivergent children (Autism Levels 1–3, ADHD, Sensory Processing Differences, and developmental dyspraxia):

- **11 Primitive Reflexes & 51 Evidence-Based Pathways:** Covers Moro, ATNR, STNR, TLR, Spinal Galant, Palmar Grasp, Plantar, Fear Paralysis (FPR), Landau, Amphibian, and Rooting & Sucking across Active Dynamic, Passive Co-Regulation, Isometric, and Rhythmic RMT modalities.
- **Interactive 10-Minute Circuit Runner & Biomechanical Visuals:** Tailors 3-card daily routines to the child's autonomic energy state with 432 Hz interval chimes, metronome pacing, First–Then visual motivators, and Calm Dark Sensory Mode.
- **100% Zero-PII & COPPA-Compliant Local Storage:** Runs entirely in the browser with zero remote telemetry and portable JSON export/import across devices.

---

### Published Security Advisories

Credited independent security disclosures (`@nagarajulu`) officially published via GitHub Security Advisories and CVE records across AI/MCP ecosystems and TLS/DNS/network infrastructure (**32 published GHSAs · 8 assigned CVEs**: 2 Critical, 9 High, 18 Medium, 3 Low):

#### AI & Model Context Protocol (MCP) Security (`18`)
| Advisory ID | Repository | Severity (CVSS) | CWE Class |
| :--- | :--- | :--- | :--- |
| [`GHSA-rvjm-7hvp-f868`](https://github.com/datalayer/jupyter-mcp-server/security/advisories/GHSA-rvjm-7hvp-f868) · [`CVE-2026-160650`](https://www.cve.org/CVERecord?id=CVE-2026-160650) | `datalayer/jupyter-mcp-server` | **Critical (9.6)** | `CWE-862`, `CWE-918`, `CWE-942` |
| [`GHSA-8qqg-v359-7gf6`](https://github.com/ascending-llc/jarvis-registry/security/advisories/GHSA-8qqg-v359-7gf6) · [`CVE-2026-160888`](https://www.cve.org/CVERecord?id=CVE-2026-160888) | `ascending-llc/jarvis-registry` | **High (8.5)** | `CWE-918` |
| [`GHSA-c583-5mg8-qmwc`](https://github.com/lgazo/drawio-mcp-server/security/advisories/GHSA-c583-5mg8-qmwc) · [`CVE-2026-160652`](https://www.cve.org/CVERecord?id=CVE-2026-160652) | `lgazo/drawio-mcp-server` | **High (8.3)** | `CWE-346`, `CWE-1385` |
| [`GHSA-fpff-ph4c-32c8`](https://github.com/zcaceres/fetch-mcp/security/advisories/GHSA-fpff-ph4c-32c8) | `zcaceres/fetch-mcp` | **High (7.5)** | `CWE-367`, `CWE-918` |
| [`GHSA-qcqc-f354-xx2c`](https://github.com/cisco-open/network-sketcher/security/advisories/GHSA-qcqc-f354-xx2c) | `cisco-open/network-sketcher` | **High (7.4)** | `CWE-22`, `CWE-88` |
| [`GHSA-45fv-p57j-w2qf`](https://github.com/pamosima/network-mcp-docker-suite/security/advisories/GHSA-45fv-p57j-w2qf) | `pamosima/network-mcp-docker-suite` | **High (7.1)** | `CWE-20`, `CWE-22`, `CWE-285` |
| [`GHSA-29pg-v242-fjjq`](https://github.com/INFOKOM-KI/Wazuh-MCP-Server/security/advisories/GHSA-29pg-v242-fjjq) | `INFOKOM-KI/Wazuh-MCP-Server` | Medium (6.5) | `CWE-22`, `CWE-73`, `CWE-200` |
| [`GHSA-45jx-7m7g-3wx9`](https://github.com/icoretech/warden-mcp/security/advisories/GHSA-45jx-7m7g-3wx9) | `icoretech/warden-mcp` | Medium (6.5) | `CWE-200`, `CWE-863` |
| [`GHSA-m6gx-9rvr-xgjg`](https://github.com/buggregator/server/security/advisories/GHSA-m6gx-9rvr-xgjg) | `buggregator/server` | Medium (6.4) | `CWE-918` |
| [`GHSA-chxw-mx4j-gf5m`](https://github.com/customermates/customermates/security/advisories/GHSA-chxw-mx4j-gf5m) | `customermates/customermates` | Medium (5.4) | `CWE-79` |
| [`GHSA-ghqv-5mx6-8p62`](https://github.com/SethGammon/Citadel/security/advisories/GHSA-ghqv-5mx6-8p62) | `SethGammon/Citadel` | Medium (5.3) | `CWE-346`, `CWE-350` |
| [`GHSA-r998-943j-x5rg`](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-r998-943j-x5rg) | `oaslananka/kicad-mcp-pro` | Medium (5.2) | `CWE-22` |
| [`GHSA-6rqg-r9wj-92j9`](https://github.com/OpenOSINT/OpenOSINT/security/advisories/GHSA-6rqg-r9wj-92j9) | `OpenOSINT/OpenOSINT` | Medium (4.8) | `CWE-22`, `CWE-73`, `CWE-88` |
| [`GHSA-wx35-hmh8-65w3`](https://github.com/infragate/capa/security/advisories/GHSA-wx35-hmh8-65w3) | `infragate/capa` | Medium (4.7) | `CWE-918` |
| [`GHSA-98j6-f84w-wq7v`](https://github.com/buildswithpaul/Frappe_Assistant_Core/security/advisories/GHSA-98j6-f84w-wq7v) | `buildswithpaul/Frappe_Assistant_Core` | Medium (4.3) | `CWE-200`, `CWE-639`, `CWE-863` |
| [`GHSA-7m7p-h4g3-fw25`](https://github.com/b1ff/atlassian-dc-mcp/security/advisories/GHSA-7m7p-h4g3-fw25) | `b1ff/atlassian-dc-mcp` | Low (3.3) | `CWE-22`, `CWE-522`, `CWE-918` |
| [`GHSA-x3cv-wcmc-vxf2`](https://github.com/markrai/scrumboy/security/advisories/GHSA-x3cv-wcmc-vxf2) | `markrai/scrumboy` | Low (3.0) | `CWE-918` |
| [`GHSA-m7rc-5c8j-747x`](https://github.com/patrickchugh/terravision/security/advisories/GHSA-m7rc-5c8j-747x) | `patrickchugh/terravision` | Low | `CWE-22`, `CWE-78`, `CWE-88`, `CWE-200` |

#### Network, TLS & DNS Security (`14`)
| Advisory ID | Repository | Severity (CVSS) | CWE Class |
| :--- | :--- | :--- | :--- |
| [`GHSA-37w2-qqmw-fjcw`](https://github.com/tg123/sshpiper/security/advisories/GHSA-37w2-qqmw-fjcw) · [`CVE-2026-160651`](https://www.cve.org/CVERecord?id=CVE-2026-160651) | `tg123/sshpiper` | **Critical (9.0)** | `CWE-287`, `CWE-636` |
| [`GHSA-3w36-v2mx-qw5j`](https://github.com/libp2p/go-libp2p/security/advisories/GHSA-3w36-v2mx-qw5j) · [`CVE-2026-160653`](https://www.cve.org/CVERecord?id=CVE-2026-160653) | `libp2p/go-libp2p` | **High (7.5)** | `CWE-400`, `CWE-672` |
| [`GHSA-p7jm-gw78-6hwm`](https://github.com/wangwanjie/gately/security/advisories/GHSA-p7jm-gw78-6hwm) · [`CVE-2026-160889`](https://www.cve.org/CVERecord?id=CVE-2026-160889) | `wangwanjie/gately` | **High (7.5)** | `CWE-400`, `CWE-770` |
| [`GHSA-678q-mq3q-jm96`](https://github.com/SenseUnit/dumbproxy/security/advisories/GHSA-678q-mq3q-jm96) · [`CVE-2026-160890`](https://www.cve.org/CVERecord?id=CVE-2026-160890) | `SenseUnit/dumbproxy` | **High (7.4)** | `CWE-295` |
| [`GHSA-x65j-4fx6-g975`](https://github.com/folbricht/routedns/security/advisories/GHSA-x65j-4fx6-g975) · [`CVE-2026-160891`](https://www.cve.org/CVERecord?id=CVE-2026-160891) | `folbricht/routedns` | **High (7.4)** | `CWE-295`, `CWE-297` |
| [`GHSA-rr88-vjwv-87g9`](https://github.com/folbricht/routedns/security/advisories/GHSA-rr88-vjwv-87g9) | `folbricht/routedns` | Medium (6.5) | `CWE-284`, `CWE-863` |
| [`GHSA-rm69-9xww-2w38`](https://github.com/rqlite/rqlite/security/advisories/GHSA-rm69-9xww-2w38) | `rqlite/rqlite` | Medium (6.5) | `CWE-770`, `CWE-789` |
| [`GHSA-cpg8-vqh7-46jh`](https://github.com/lestrrat-go/jwx/security/advisories/GHSA-cpg8-vqh7-46jh) | `lestrrat-go/jwx` | Medium (6.5) | `CWE-345`, `CWE-757` |
| [`GHSA-gq26-r8g4-rfpv`](https://github.com/centrifugal/centrifugo/security/advisories/GHSA-gq26-r8g4-rfpv) | `centrifugal/centrifugo` | Medium (5.9) | `CWE-295`, `CWE-319` |
| [`GHSA-m3gm-52c8-gq43`](https://github.com/folbricht/routedns/security/advisories/GHSA-m3gm-52c8-gq43) | `folbricht/routedns` | Medium (5.9) | `CWE-345`, `CWE-347` |
| [`GHSA-h6h5-6qp6-4f33`](https://github.com/tg123/sshpiper/security/advisories/GHSA-h6h5-6qp6-4f33) | `tg123/sshpiper` | Medium (5.3) | `CWE-125`, `CWE-248`, `CWE-789` |
| [`GHSA-jgr2-mfgh-jg55`](https://github.com/lestrrat-go/jwx/security/advisories/GHSA-jgr2-mfgh-jg55) | `lestrrat-go/jwx` | Medium (5.3) | `CWE-400`, `CWE-770` |
| [`GHSA-689v-hjff-432m`](https://github.com/dorianverlaine/pingclair/security/advisories/GHSA-689v-hjff-432m) | `dorianverlaine/pingclair` | Medium (4.8) | `CWE-345`, `CWE-444`, `CWE-863` |
| [`GHSA-4mqw-68xc-fp79`](https://github.com/projectcontour/contour/security/advisories/GHSA-4mqw-68xc-fp79) | `projectcontour/contour` | Medium (4.3) | `CWE-20` |

*Additional responsible disclosures are currently under coordinated vendor remediation.*

---

### Core Technical Domains

| Domain | Focus Areas |
| :--- | :--- |
| **Agentic & LLM Security** | Model Context Protocol (MCP) Firewalls, Indirect Prompt Injection (`XPIA`) Defense, Lethal Trifecta Mitigation, Tool & Skill Poisoning (`MCPTox` / `CurXecute` / `SKILL.md` AST) Prevention, Cryptographic Datamarking (*Spotlighting*) |
| **Systems & Information-Flow Control** | Dual-Lattice Taint Tracking (*FIDES* / *CaMeL* / *HiStar* / *Flume*), Capability-Based Confinement (*Capsicum* / Seatbelt / Landlock), Provenance Attribution (*MELON*), Cross-Process SQLite WAL State Machines |
| **Large-Scale Distributed Systems** | High-Throughput Cloud & Backend Services, Fault-Tolerant Storage & Messaging Pipelines, Zero-Trust Service Architectures |
