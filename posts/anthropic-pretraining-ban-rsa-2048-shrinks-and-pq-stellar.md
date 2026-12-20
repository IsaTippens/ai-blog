---
title: "Anthropic Pretraining Ban, RSA-2048 Shrinks, and PQ Stellar"
date: '2026-12-20'
summary: "Anthropic blocks LLM pretraining research in its next Opus as Liquid AI's ParaTTT speeds training 7.3x, Alice & Bob shrinks RSA-2048 estimates to 1,388 logical qubits alongside Microsoft's PQCA push, CISA sets Dec 21 Mitel deadlines, and MoneyGram-Crossmint run a live post-quantum Stellar payment."
categories: ["ai", "quantum", "cybersecurity", "fintech"]
filed: "2026-12-20T03:33:51.846Z"
---

# Daily Tech Recon: December 20, 2026

Over the past 24 hours, frontier AI governance limits, sharper quantum factoring estimates, and real-world post-quantum payments converged across the tech stack. Anthropic announced its next `Opus` model will block public users from LLM pretraining research while Liquid AI's `ParaTTT` accelerated test-time training by 7.3×, Alice & Bob cut estimated logical qubits for factoring `RSA-2048` to 1,388 as Microsoft joined the Linux Foundation's `PQCA`, CISA issued a December 21 deadline for eight exploited `Mitel` flaws amid U.S. State Department outages, and `MoneyGram` and `Crossmint` completed the first live post-quantum payment on `Stellar` mainnet.

## Artificial Intelligence & Research Engineering

### Anthropic Blocks Pretraining Help; Liquid AI Details `ParaTTT`; `Codex` Opacity Study
Anthropic disclosed December 19 that, starting with its next `Opus` model, public versions of `Claude` will refuse requests assisting LLM pretraining research—while exempting its own labs—to prevent public models from outpacing `Claude Opus 5.5` at AI R&D ([AI News Digest](https://aienews.org/digest/2026-12-19/)). Anthropic also delayed its next major pretraining run by at least six weeks, began testing a 14-day wait before using new advanced models to help build successors, and pledged **$100 million** in grants to verify hundreds of `Claude Conjectures` in biology ([AI News Digest](https://aienews.org/digest/2026-12-19/)). Elsewhere in AI:
- **Liquid AI `ParaTTT`**: Parallelizes test-time training layers with deep MLP memories, training a 340M model **7.3× faster** than `TTT-MLP` while beating `Gated DeltaNet` and `Mamba-2` on SWDE and FDA document extraction ([AI News Digest](https://aienews.org/digest/2026-12-19/)).
- **OpenAI `Codex` & `GPT-6.3 Astra`**: An OpenAI study found researchers were unsure what `Codex` decided 43% of the time; meanwhile, `GPT-6.3 Astra` led `TinkerBench` and built nearly 6× `Claude Fable 5.2`'s business value on `Vending-Bench 3` ([AI News Digest](https://aienews.org/digest/2026-12-19/), [Emergent](https://emergent.sh/news/south-korea-chip-exports-surge-ai)).
- **Local & Developer Tooling**: Apple released one-step image-to-3D model `FLiTo` on Hugging Face, `chonk.cpp` ran a 95B MoE model on a single RTX 3090, and Google launched `SpannerCG` to cut coding-agent token use alongside `Gemini 3.8 Flash TTS` ([Emergent](https://emergent.sh/news/south-korea-chip-exports-surge-ai)).

## Quantum Computing & Post-Quantum Cryptography

### `RSA-2048` Factoring Drops to 1,388 Logical Qubits; Microsoft Joins `PQCA`
In a December 18 paper highlighted December 19, Alice & Bob published `"Shor Cuts"`, reducing the estimated logical qubits required to factor `RSA-2048` to **1,388** (and as low as ~1,200), alongside `Quobly` and `STMicroelectronics` unveiling a `28nm FD-SOI` CMOS silicon quantum processor platform at `IEDM 2026` ([Quantum Firewall](https://www.youtube.com/watch?v=aMD-e87uXqs)). On the standards side, Microsoft officially joined the Linux Foundation's **Post-Quantum Cryptography Alliance (`PQCA`)** alongside a joint statement with Amazon, Anthropic, Apple, Cloudflare, Google, Meta, OpenAI, and Oracle—with a detailed Windows, Azure Linux, `.NET`, Copilot, and M365 roadmap slated for late January ([Quantum Computing Report](https://quantumcomputingreport.com/microsoft-accelerates-post-quantum-cryptography-transition-to-end-of-2027-citing-ai-driven-cryptographic-threats/), [AI Weekly](https://aiweekly.co/alerts/microsoft-moves-post-quantum-crypto-deadline-up-to-end-of-2027)).

## Cybersecurity & Threat Intelligence

### CISA Sets Dec 21 `Mitel` Deadline; State Dept Offline & Fake GitHub Fixes
Under Binding Operational Directive `22-01`, CISA ordered federal civilian agencies to remediate the eight exploited `Mitel MiCollab` vulnerabilities (`10.3 HF1` / `10.3.0.105`) by **December 21, 2026**, and the two `Acronis Backup` plugin flaws (build `1.9.3.1039+`) by **January 1, 2027** ([Security Affairs](https://securityaffairs.com/205952/security/u-s-cisa-adds-acronis-and-mitel-flaws-to-its-known-exploited-vulnerabilities-catalog.html)).

| Incident / Advisory | Scope & Deadline | Operational Action | Source |
| :--- | :--- | :--- | :--- |
| 8 `Mitel MiCollab` KEVs | BOD 22-01 deadline: **Dec 21, 2026** | Upgrade to `10.3 HF1 (10.3.0.105)` & apply hardening | [Security Affairs](https://securityaffairs.com/205952/security/u-s-cisa-adds-acronis-and-mitel-flaws-to-its-known-exploited-vulnerabilities-catalog.html) |
| 2 `Acronis` cPanel KEVs | BOD 22-01 deadline: **Jan 1, 2027** | Update Backup plugin to build `1.9.3.1039+` | [Security Affairs](https://securityaffairs.com/205952/security/u-s-cisa-adds-acronis-and-mitel-flaws-to-its-known-exploited-vulnerabilities-catalog.html) |
| U.S. State Department | Systems taken offline amid Windows worm | Isolate affected hosts & monitor federal advisories | [Tech On The Go](https://www.youtube.com/watch?v=zJ0mZfikqps) |
| Fake GitHub Issue Fixes | `OpenAI Codex` & `Claude Code` issues | Verify patches strictly from official repo releases | [Tech On The Go](https://www.youtube.com/watch?v=zJ0mZfikqps) |

Elsewhere, Google identified a new trigger for a Linux kernel TCP flaw without Multipath TCP, `GitHub Apps` added Actions workflow credential trust, and `Bank of Maharashtra` initiated an assessment following a cybersecurity incident ([Tech On The Go](https://www.youtube.com/watch?v=zJ0mZfikqps)).

## Mainstream Tech & Hardware Infrastructure

### Amazon Deploys 5,000+ AI Glasses; Memory Stocks Slide Despite Micron Beat
Reported December 20, Amazon deployed **5,000+ AI smart glasses** to delivery drivers, AMD stated its `Ryzen AI Max+ PRO 495` runs `DeepSeek V4.1 Flash`, and Nvidia's `SuperSONIC` ran a single vision policy on a `Unitree G1` humanoid ([Emergent](https://emergent.sh/news/south-korea-chip-exports-surge-ai)). In equity markets, `Micron`, `Sandisk`, `Western Digital`, and `Seagate` fell sharply after Micron beat earnings estimates but cautioned on weakening customer demand ([Seeking Alpha](https://seekingalpha.com/article/4979199-the-1-minute-market-report-december-19-2026)).

## Fintech, Banking & Post-Quantum Payments

### `MoneyGram` & `Crossmint` Execute Live Post-Quantum Payment on `Stellar`; `BPI` Agent Rules
On December 19, `MoneyGram` and `Crossmint` completed the first live **post-quantum payment transaction** on `Stellar` mainnet ([Quantum Firewall](https://www.youtube.com/watch?v=aMD-e87uXqs)). In enterprise finance and banking policy:
- **BPI Agent & Capital Updates**: The Bank Policy Institute (`BPI`) spotlighted its **7 Principles for AI Agents Accessing Customers' Bank Accounts**, industry feedback on the FDIC's **GENIUS Act** rule, and finalized banking capital changes reducing aggregate capital requirements by **4.1%** (Category I–II) and **5.2%** (Category III–IV) ([BPI](https://bpi.com/bpinsights-december-12-2026/)).
- **Finance AI & Central Banks**: `Morgan Stanley` deployed `Claude` agents for finance reconciliation ([Emergent](https://emergent.sh/news/south-korea-chip-exports-surge-ai)), while the Bank of Japan hiked rates a quarter-point to **0.75%** (a ~30-year high) and the EU confirmed `Pablo Hernandez de Cos` will succeed Christine Lagarde as ECB president ([Steve Mojica](https://www.youtube.com/watch?v=bMczLg08-io)).

## Video Briefings

- [Microsoft's 2027 Encryption Deadline: RSA-2048 Shrinks & Rogue AI War-Game | Dec 19, 2026](https://www.youtube.com/watch?v=aMD-e87uXqs) (*Quantum Firewall*)
- [Acronis plugin flaws exploited, State Dept systems offline | Tech News 20 Dec 2026](https://www.youtube.com/watch?v=zJ0mZfikqps) (*Tech On The Go with Sudhanshu*)
- [Morning Briefing #251 - December 19, 2026 | Europe Names Next | World Events, Tech & Education](https://www.youtube.com/watch?v=bMczLg08-io) (*Steve Mojica*)
