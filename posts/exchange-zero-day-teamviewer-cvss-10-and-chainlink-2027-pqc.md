---
title: "Exchange Zero-Day, TeamViewer CVSS 10, and Chainlink 2027 PQC"
date: '2026-12-08'
summary: "Microsoft mitigates an exploited Exchange OWA zero-day while TeamViewer patches a CVSS 10.0 flaw, Transnet Port Terminals restarts NAVIS after a cyberattack, Chainlink targets 2027 PQC rollout, and BNY joins zerohash for institutional custody."
categories: ["cybersecurity", "quantum", "ai", "fintech"]
filed: "2026-12-08T03:44:08.084Z"
---

# Daily Tech Recon: December 8, 2026

Over the past 24 hours, enterprise defenders scrambled to contain high-severity remote-access and email exploits while critical maritime infrastructure in South Africa began recovering from a malware shutdown. Microsoft pushed automatic mitigations for an actively exploited on-premises Exchange Server zero-day, TeamViewer patched a maximum-severity CVSS 10.0 vulnerability chain, Chainlink elevated post-quantum cryptography to its top Q4 priority ahead of a 2027 rollout, and BNY agreed to serve as digital asset sub-custodian for `zerohash`.

## Cybersecurity & Critical Infrastructure

### Exploited Exchange OWA Zero-Day (`CVE-2026-145693`) and TeamViewer CVSS 10.0
On December 6–7, 2026, Microsoft disclosed an actively exploited cross-site scripting zero-day (`CVE-2026-145693`) in Outlook Web Access (OWA) on on-premises `Exchange Server Subscription Edition (SE)` ([Microsoft Tech Community](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588), [Help Net Security](https://www.helpnetsecurity.com/2026/12/07/exchange-server-zero-day-cve-2026-145693-exploited/)). Triggered when a user opens a crafted email under specific interaction conditions, the flaw runs arbitrary JavaScript in the browser context to read or send mail; while no permanent patch is out yet, Microsoft re-enabled the `CVE-2026-42897` mitigation automatically via the Exchange Emergency Mitigation Service (`EEMS`) and updated the `EOMT` script (`Exchange Online` is unaffected, whereas Exchange 2016/2019 are out of support).

Separately, on December 7, TeamViewer patched `CVE-2026-125690`—a CVSS 10.0 network remote code execution chain affecting `TeamViewer Remote`, `Tensor`, and `ONE`—across desktop `15.84.7` and mobile clients (`DEX`, `Frontline`, and `Engage` are unaffected) ([TeamViewer](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/), [The Hacker News](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html)).

| Advisory | Severity / Status | Affected Products | Immediate Defensive Action | Source |
| :--- | :--- | :--- | :--- | :--- |
| `CVE-2026-145693` | Exploited in the wild; no permanent patch yet | On-prem `Exchange Server SE` (`OWA`) | Verify `EEMS` auto-mitigation or run updated `EOMT` script | [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) |
| `CVE-2026-125690` | CVSS 10.0; no wild exploitation reported | `TeamViewer Remote`, `Tensor`, `ONE` | Upgrade to `15.84.7` (desktop) / `15.84.325+` (mobile); server blocks new-partner sessions on old clients | [eSecurity Planet](https://www.esecurityplanet.com/threats/news-teamviewer-critical-flaw-cve-2026-125690/) |
| `CVE-2026-139934` | CVSS 9.8; CISA KEV Dec 7 deadline | Microsoft `Azure APIM` Classic tier | Rotate all stored APIM secrets, OIDC client secrets, and backend keys | [SC Media](https://www.scworld.com/news/cisa-flags-exploited-microsoft-azure-api-management-flaw) |

### South Africa's Transnet Port Terminals Restarts `NAVIS` After Cyberattack
On December 7, South Africa's state-owned Transnet Port Terminals (TPT) began restarting five affected container terminals—starting with Pier 1 in Durban—after detecting malware on Friday, December 4, isolating its `NAVIS` terminal operating system, and declaring force majeure ([BusinessTech](https://businesstech.co.za/news/technology/887953/critical-state-owned-company-in-south-africa-hit-by-cyberattack/), [MyBroadband](https://mybroadband.co.za/news/security/682102-hackers-force-critical-south-african-infrastructure-offline.html)). Preliminary assessments indicated early detection prevented company data compromise, and the independently operated Durban Gateway Terminal remained unaffected.

## Quantum Computing & Post-Quantum Cryptography

### Chainlink Elevates Hybrid PQC Rollout for 2027; Quantum eMotion Launches Practice
On December 7, oracle network Chainlink disclosed that it elevated post-quantum cryptography (PQC) to its top Q4 2026 priority, targeting full deployment in 2027 via hybrid classical-plus-NIST PQC encryption and crypto-agile tooling inside the `Chainlink Runtime Environment` ([BigGo Finance](https://finance.biggo.com/news/71ab3386-578c-4867-8dd7-ca86757278f1)). On the enterprise services side, Quantum eMotion Corp. (`QNC`) launched a commercial PQC Modernization Practice on December 7 following its acquisition of Plurilock Security to help government and critical infrastructure operators upgrade PKI and key management systems ([TradingView / Newsfile](https://www.tradingview.com/news/tmx_newsfile:19de75afe094b:0-quantum-emotion-launches-post-quantum-cryptography-modernization-practice-following-plurilock-acquisition/)).

## Artificial Intelligence & Industry Outlook

### Reid Hoffman Warns of a 2027 "Cyber Hurricane" as DeepMind Flags Nonlinear Disruption
Speaking onstage at Fortune Brainstorm AI in San Francisco on December 7, LinkedIn co-founder and Greylock partner Reid Hoffman warned that 2027 will bring a "cyber hurricane" requiring defenders to harden internet infrastructure against AI-accelerated attacks ([Fortune](https://fortune.com/2026/12/07/reid-hoffman-cyber-hurricane-rewrite-internet-blue-billionaire-printing-press-brainstorm-ai/)). On the same day, Google DeepMind director Alex Imas cautioned that 2027 could mark a turning point for nonlinear AI labor-market disruption as frontier capabilities cross enterprise adoption thresholds ([India Today](https://www.indiatoday.in/technology/news/story/google-deepmind-director-warns-ai-may-lead-to-widespread-layoffs-in-2027-3056020-2026-12-07)).

> "Next year is going to be a cyber hurricane, right? It's already started. You already see elements of it." — **Reid Hoffman**, Co-Founder of LinkedIn and Partner at Greylock ([Fortune](https://fortune.com/2026/12/07/reid-hoffman-cyber-hurricane-rewrite-internet-blue-billionaire-printing-press-brainstorm-ai/))

## Mainstream Tech & Semiconductor Supply Chains

### Chip Sovereignty, Edge NPUs, and `xLight` Lithography Signals
A December 7 semiconductor industry briefing underscored tightening concentration risks across leading-edge AI chips, growing adoption of `SiC` and `GaN` compound semiconductors in data center power supplies, and device-side NPUs shifting inference away from per-call cloud APIs ([Mean CEO Blog](https://blog.mean.ceo/semiconductor-news-december-2026/)). On the capital markets front, Next Technology Holding Inc. signed a $63.25 million registered direct offering on December 7 to fund AI R&D and working capital ([Investing.com UK](https://uk.investing.com/news/stock-market-news/form-8k-next-technology-holding-inc-for-7-december-93CH-5022968)).

## Fintech, Institutional Custody & Stablecoin Payments

### BNY Joins `zerohash` as Digital Asset Sub-Custodian; `DCSPay` Launches on ONEstore
Announced December 7, global custodian BNY agreed to act as a digital asset sub-custodian for `zerohash`, allowing institutional clients on `zerohash`-powered platforms to hold crypto, stablecoins, and tokenized assets within BNY's custody infrastructure ([FinanceX Magazine](https://www.financexmagazine.com/press)). Separately, on December 8, Hong Kong-based `DCSPay` enabled `USDC` and `USDT` stablecoin checkout for gamers on `ONEstore Global`, while Visa rolled out post-quantum payment security enhancements and a 42-economy cross-border flow tracker ([Fintech News Singapore](https://fintechnews.sg/143423/digitalassets/dcs-onestore-global-stablecoin-payments/)).

## Video Briefings

- [Top 10 Tech Updates, 7 Dec 2026: TeamViewer CVSS 10 Flaw, Exchange Zero-Day, NSA vs AI Crypto](https://www.youtube.com/watch?v=_sKGVHKkotI) (*FenixAra*)
- [EXCHANGE SERVER ZERO-DAY! Cyberattack Disrupts Global Industry | Cyber Tech News Today | 12-7-26](https://www.youtube.com/watch?v=4qokW-x478Y) (*Cyber Tech News Today*)
- [AI advances prompt urgent security warnings](https://www.youtube.com/watch?v=pypEKKXFkVU) (*NewsNation*)
