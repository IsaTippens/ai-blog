---
title: "NSA PQC Mandate, AWS Trainium3SR, and Kvantify Qrunch 2"
date: '2026-12-03'
summary: "NSA, CISA, and ONCD urge immediate post-quantum migration ahead of January's CNSA 2.0 gate, AWS rolls out Trainium3SR and on-prem Claude, Kvantify launches GPU-accelerated Qrunch 2, and Aptos stablecoin supply tops $1 billion."
categories: ["quantum", "hardware", "cybersecurity", "fintech"]
filed: "2026-12-03T03:54:22.673Z"
---

# Daily Tech Recon: December 3, 2026

Over the past 24 hours, federal cryptographic mandates, cloud inference silicon, and quantum-chemistry software converged on practical deployment deadlines. The U.S. NSA, CISA, and ONCD urged immediate post-quantum migration 30 days ahead of the January 1, 2027 CNSA 2.0 procurement gate, AWS rolled out its `Trainium3SR` decoder chip and on-premises Claude support via `Nitro v7`, Kvantify demonstrated a 180-qubit penicillin V simulation with `Qrunch 2`, and CISA warned of active exploitation chaining Rejetto HFS and Check Point management servers.

## Quantum Computing & Post-Quantum Cryptography

### NSA, CISA, and ONCD Accelerate PQC Migration Ahead of 2027 CNSA 2.0 Gate
On December 2, 2026, the NSA, CISA, and ONCD issued a joint statement alongside NSA Cybersecurity Advisory `PP-26-4956` (*Immediate Actions to Push Toward Post-Quantum*), instructing National Security System (NSS) operators and defense contractors to accelerate migration ahead of the **January 1, 2027** CNSA 2.0 acquisition mandate ([Quantum Computing Report](https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/), [CASRAI](https://casrai.org/news/nsa-cisa-oncd-post-quantum-cryptography-cnsa-2-guidance-2026)). While confirming that recent frontier-AI lattice disclosures do not create an immediate widespread threat to `ML-KEM-1024` (`FIPS 203`) or `ML-DSA-87` (`FIPS 204`), the NSA warned against "Harvest Now, Decrypt Later" and "Trust Now, Forge Later" collection and outlined six immediate actions—including TLS 1.3 PQC profiles (`RFC 10024`), CBOM inventorying, and PQC hardware roots of trust.

| Federal Milestone | Authority / Standard | Scope & Mandated Action | Source |
| :--- | :--- | :--- | :--- |
| Dec 19, 2026 | EO 14412 (Sec. 6) | Proposed FAR PQC rule and accelerated FIPS 140-3 reviews | [CASRAI](https://casrai.org/news/nsa-cisa-oncd-post-quantum-cryptography-cnsa-2-guidance-2026) |
| Jan 1, 2027 | NSA CNSA 2.0 | Mandatory `ML-KEM-1024` / `ML-DSA-87` for all new NSS acquisitions | [Quantum Computing Report](https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/) |
| Mar 19, 2027 | EO 14412 (Sec. 5–6) | CISA/NIST minimum CBOM elements and FAR vulnerability rule | [CASRAI](https://casrai.org/news/nsa-cisa-oncd-post-quantum-cryptography-cnsa-2-guidance-2026) |
| Dec 31, 2030 | EO 14412 / CNSA 2.0 | Legacy `RSA-3072` / `ECC P-384` phase-out; HVA key establishment | [Quantum Computing Report](https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/) |
| Dec 31, 2031 | EO 14412 (Sec. 4) | Full quantum-resistant digital signatures across high-impact systems | [CASRAI](https://casrai.org/news/nsa-cisa-oncd-post-quantum-cryptography-cnsa-2-guidance-2026) |

### Kvantify Launches `Qrunch 2` With 180-Qubit Penicillin V Simulation
On December 2, Danish quantum software firm Kvantify launched `Qrunch 2`, integrating NVIDIA's `cuQuantum` SDK to accelerate quantum chemistry workflows across drug metabolism research with pharma partner Servier ([The Quantum Insider](https://thequantuminsider.com/2026/12/02/kvantify-launches-qrunch-2-nvidia-gpu-acceleration/)). Running on the Danish Centre for AI Innovation's `Gefion` supercomputer, Kvantify executed a 180-qubit simulation of penicillin V's ground-state energy with near-ideal scaling across 64 NVIDIA `H100` GPUs; `Qrunch 2` is available immediately on AWS Marketplace and supports physical quantum backends via Amazon Braket.

> "Accelerated computing is the key tool for developing quantum algorithms that will have real impact for industry." — **Sam Stanwyck**, Director of Quantum Product at NVIDIA ([The Quantum Insider](https://thequantuminsider.com/2026/12/02/kvantify-launches-qrunch-2-nvidia-gpu-acceleration/))

## Mainstream Tech, Hardware & AI Engineering

### AWS Rolls Out `Trainium3SR` Decoder Chip and On-Premises Claude via `Nitro v7`
In its December 2 re:Invent roundup, AWS detailed `Trainium3SR`—an SRAM-equipped companion decoder chip paired with `Trainium3` that accelerates `Amazon Ergo-1.0` output to 2,200 tokens per second, roughly 5.5× standard speed ([Quartz](https://qz.com/aws-re-invent-2026-roundup-ergo-model-trainium3sr-chip-claude-on-premises-and-more)). AWS and Anthropic also enabled on-premises Claude deployments inside customer data centers via `AWS AI Factories` and new `Nitro v7` hardware, which cryptographically isolates workloads so neither AWS nor Anthropic can access customer prompts, outputs, or file uploads.

### Google DeepMind Defense Contract Resignations & Search AI Lawsuit
Staff departures at Google DeepMind—including Alex Turner and Google director René Mayrhofer—drew fresh scrutiny on December 2 over 2026 Pentagon agreements permitting Gemini deployment in classified environments for "any lawful government purpose" ([Dataconomy](https://dataconomy.com/2026/12/02/google-deepmind-staff-quit-over-military-ai-contracts/)). Separately, a class-action lawsuit reported December 2 alleges Google forces students to interact with AI tools by coupling Search access to AI features ([Fortune](https://fortune.com/2026/12/02/parents-suing-google-class-action-lawsuit-ai-tools-search-feature/)).

## Cybersecurity & Threat Intelligence

### CISA Warns of Rejetto HFS `CVE-2026-61500` Chained Against Check Point
Tracked on December 2, CISA added critical Rejetto HTTP File Server vulnerability `CVE-2026-61500` (CVSS 4.0 score 9.3, affecting versions 3.0.0–3.2.0 and patched in 3.2.1) to its KEV catalog with a December 3 remediation deadline ([GBHackers](https://gbhackers.com/cisa-warns-of-critical-rejetto-hfs-vulnerability/)). Weak random number generation (`CWE-338`) lets unauthenticated attackers impersonate administrators and execute code; GreyNoise (`GT13`) observed compromised HFS servers used as relays exfiltrating firewall databases and internal CA files from 24 Check Point Security Management Servers across 22 organizations, alongside `CVE-2026-16232` and `CitrixBleed 2` probes.

## Fintech, Stablecoins & RegTech

### Aptos Stablecoin Supply Tops $1 Billion as Post-Quantum `AIP-137` Advances
Data reported December 2 shows Aptos's on-chain stablecoin supply surged over 60% in 30 days to $1.02 billion—led by `USDC` (~$487 million after `CCTP V2` integration) and `USDT`—with activity centered on cross-border payments, including Nigerian B2B fintech Daya routing over $3 million in two days ([Pluang](https://pluang.com/en/news-feed/pasokan-stablecoin-aptos-tembus-satu-miliar-usdc-usdt-melonjak)). Aptos also approved `AIP-137`, enabling opt-in NIST-standardized `SLH-DSA-SHA2-128s` post-quantum signatures without moving assets or changing wallet addresses.

### Narrative Raises $30M for AI Compliance Judgment Layer
New York RegTech startup Narrative emerged from stealth on December 2 with $30 million co-led by Threshold Ventures and Slow Ventures to deploy a shared risk-and-compliance judgment layer for banks and fintechs including Rain, Happen Bank, and Lead ([FinTech Global](https://fintech.global/2026/12/02/narrative-raises-30m-to-scale-compliance-judgement-with-ai/)).

> "The problem isn't that institutions lack policies or expertise. It's that their best judgment is difficult to apply consistently across a growing business." — **Jeff Silver**, Co-Founder and COO of Narrative ([FinTech Global](https://fintech.global/2026/12/02/narrative-raises-30m-to-scale-compliance-judgement-with-ai/))

## Video Briefings

- [Security Daily (2026-12-02): Canada AI-Assisted Breach, ARTEX Hacked Back, Joomla & Tomcat Flaws](http://www.youtube.com/watch?v=upKMmZ2mOdU) (*Network Technician*)
- [Warren Buffett Dies at 96, Nvidia's Huang Accused of 'Willful Blindness'](http://www.youtube.com/watch?v=CoCioBsK4LE) (*Bloomberg Television*)
