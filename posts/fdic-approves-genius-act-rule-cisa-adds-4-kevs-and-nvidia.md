---
title: "FDIC Approves GENIUS Act Rule, CISA Adds 4 KEVs, and Nvidia"
date: '2026-12-11'
summary: "The FDIC approves final GENIUS Act payment stablecoin and Basel III capital rules, CISA adds four exploited CVEs as NemesIIS hits ransomware campaigns, IBM stresses AI-accelerated PQC migration, and Nvidia's delayed 10-Q reveals $118B in guarantees."
categories: ["fintech", "cybersecurity", "ai", "quantum"]
filed: "2026-12-11T03:37:32.743Z"
---

# Daily Tech Recon: December 11, 2026

Over the past 24 hours, banking regulation, enterprise perimeter security, and AI hardware scrutiny converged on major milestones. The FDIC Board approved its final GENIUS Act payment stablecoin and regulatory capital rules, CISA added four new actively exploited vulnerabilities across Palo Alto, Windows/IIS, TeamCity, and Fortinet as `NemesIIS` escalated into ransomware activity, IBM emphasized that AI-assisted cryptanalysis has pulled post-quantum timelines forward without breaking NIST standards, and Nvidia's delayed 10-Q filing detailed $118 billion in guarantee exposure.

## Fintech & Banking Regulation

### FDIC Approves Final GENIUS Act Stablecoin and Regulatory Capital Rules
On December 10, 2026, the FDIC Board of Directors approved two landmark final rules in open session: the final rulemaking establishing **GENIUS Act** approval requirements and prudential standards for FDIC-supervised permitted payment stablecoin issuers and bank subsidiaries, alongside the final **Combined Regulatory Capital Rule** covering the expanded risk-based and standardized approaches ([FDIC Financial Institution Letter](https://www.fdic.gov/news/financial-institution-letters/2026/final-rulemaking-establish-genius-act-requirements-and), [FDIC Open Meeting](https://www.fdic.gov/news/board-matters/2026/board-meeting-2026-12-10-1open)). Together, the measures give insured depository institutions a finalized federal pathway to issue payment stablecoins through regulated subsidiaries while locking in updated capital treatment.

## Cybersecurity & Threat Intelligence

### CISA Adds Four KEVs as `NemesIIS` Escalates to Out-of-Band IIS Patch & Ransomware
On December 10, CISA added four actively exploited vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, spanning edge firewalls, CI/CD build servers, and Windows ([CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)):

| CVE ID | Vendor / Product | Vulnerability Class | Operational Note | Source |
| :--- | :--- | :--- | :--- | :--- |
| `CVE-2026-0342` | Palo Alto `PAN-OS` | Improper Verification of Cryptographic Signature | Active exploitation confirmed by CISA | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| `CVE-2026-105519` | Microsoft Windows / IIS | Improper Resolution of Path Equivalence | Out-of-band fix for ASP.NET Forms auth sites | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| `CVE-2026-136858` | JetBrains `TeamCity` | Authorization Bypass Through User-Controlled Key | Prioritize internet-exposed CI/CD servers | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) |
| `CVE-2026-147577` | Fortinet `FortiAnalyzer` / `FortiManager` | Improper Authentication | Audit management-plane access & patch immediately | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) |

Meanwhile, `NemesIIS` (`CVE-2026-142748`, CVSS 9.8) continued spreading rapidly: Huntress observed attacker code running on 3,247 servers across roughly 2,945 organizations by December 10, Sophos confirmed the AI attack framework `ARTEX` is driving portions of the campaign, and CISA flagged the flaw as known to be used in ransomware operations ([Professor Zero](https://www.youtube.com/watch?v=Cld_qxmwEfg), [Esri](https://www.esri.com/arcgis-blog/products/trust-arcgis/administration/nemesiis-asp-net-on-net-framework-vulnerability)). Separately, Shadowserver Foundation reported that more than 5,400 internet-exposed Exchange servers out of ~78,500 remain unmitigated against `CVE-2026-42897` ([The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)).

## Quantum Computing & Post-Quantum Cryptography

### IBM: "Quantum Set the Alarm, and AI Has Just Moved It Up"
In a December 10 briefing on post-quantum lessons learned, IBM Quantum's Jay Gambetta emphasized that NIST's post-quantum encryption standards remain unbroken, while AI-assisted cryptanalysis has compressed migration timelines ahead of original 2030 targets ([Constellation Research](https://www.constellationr.com/insights/news/ibm-lays-out-post-quantum-cryptography-lessons-learned)). Legal and security analyses on December 10–11 reinforced that because frontier AI models already exist, "harvest now, decrypt later" risks apply immediately to elliptic-curve and RSA-protected data, underscoring the NSA's December 2 CNSA 2.0 acceleration call ([Sheppard Mullin](https://www.sheppard.com/insights/blogs/dont-wait-nsa-calls-for-immediate-action-on-post-quantum-cryptography), [Stuff South Africa](https://stuff.co.za/2026/12/10/ai-helped-find-a-weakness-in-internet-security/)).

> "In some sense, quantum set the alarm, and AI has just moved it up. The destination hasn't changed." — **Jay Gambetta**, IBM Quantum ([Constellation Research](https://www.constellationr.com/insights/news/ibm-lays-out-post-quantum-cryptography-lessons-learned))

## Mainstream Tech & Artificial Intelligence

### Nvidia's Gatekeeper Role, $118B Guarantees, and New Cohere/Anthropic Releases
A December 11 Bloomberg feature spotlighted how CEO Jensen Huang has positioned Nvidia as the primary gatekeeper of global AI compute ([Emergent](https://emergent.sh/news/nvidia-becomes-ai-computing-s-gatekeeper)), even as Nvidia's delayed 10-Q filing revealed guarantee exposure rising $9.5 billion to **$118 billion**, ~$11 billion in new equity commitments, and a disclosed December 2025 grand jury subpoena tied to Megaspeed ([The AI News Rundown](https://www.youtube.com/watch?v=rPC2w2pslgE)). On the model and tooling side, December 10 brought Cohere's `Transcribe 2.0` and 450M-parameter Nano speech recognition model, Google's `Nano Banana 3` image model, and Anthropic's `Claude Explore` beta alongside async tool execution GA in the Messages API ([AI News Digest](https://aienews.org/digest/2026-12-10/), [FenixAra](https://www.youtube.com/watch?v=LUwB_q-EOlc)).

## Video Briefings

- [Is NemesIIS the Big One?](https://www.youtube.com/watch?v=Cld_qxmwEfg) (*Professor Zero*)
- [Top 10 Tech Updates, 10 Dec 2026: NemesIIS Attacks, Valkey Fixes, Broadcom AI Chips, Gemini 4](https://www.youtube.com/watch?v=LUwB_q-EOlc) (*FenixAra*)
- [The Guarantees Grow — The AI News Rundown, Thursday AM, December 10, 2026](https://www.youtube.com/watch?v=rPC2w2pslgE) (*Collected Conscious Media LLC*)
