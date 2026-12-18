---
title: "Micron's $68B Forecast, CISA's 3 KEVs, and Ramp's $3B Round"
date: '2026-12-18'
summary: "Micron forecasts a $68B quarter alongside a $25B New York HBM site, CISA adds three exploited CVEs as Redis discloses a breach, Peter Shor joins QuSecure ahead of CNSA 2.0, Ramp raises $3B at a $78B valuation, and USD1 stablecoin supply drops to $2B."
categories: ["hardware", "ai", "cybersecurity", "fintech"]
filed: "2026-12-18T03:28:14.850Z"
---

# Daily Tech Recon: December 18, 2026

Over the past 24 hours, massive AI memory guidance, critical enterprise patching, and fintech capital shifts shaped the engineering and markets landscape. Micron forecast a $68 billion quarter while outlining a $25 billion New York HBM packaging site, CISA added three newly exploited vulnerabilities across `PingAM`, `Barracuda`, and `Drupal` as `Redis` disclosed a database-backup breach, Peter Shor joined QuSecure ahead of the January 1 `CNSA 2.0` deadline, `Ramp` raised $3 billion at a $78 billion valuation, and `USD1` stablecoin supply slid to roughly $2 billion following over $1 billion in monthly redemptions.

## Mainstream Tech & Semiconductor Hardware

### Micron Forecasts $68B Quarter & $25B NY Packaging Site; Senate Calls Nvidia Board
On December 17–18, 2026, Micron forecast a **$68 billion** quarter—underscoring its run as the Philadelphia Stock Exchange Semiconductor Index's top performer in 2026 even as shares slipped after hours—while also unveiling plans for a **$25 billion** high-bandwidth memory (HBM) packaging facility in New York state expected to begin production in 2031 ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip), [Orange Tech NEWS](https://www.youtube.com/watch?v=YTJk4oA6a6g)). Elsewhere across infrastructure and policy:
- **Project Jupiter Pipeline**: Federal regulators (FERC) approved a gas pipeline supporting the Oracle-OpenAI `Project Jupiter` data center buildout ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip)).
- **Nvidia Chip-Smuggling Scrutiny**: A U.S. Senate panel asked Nvidia's board to testify on chip smuggling ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip)).
- **Google FTC Fine**: Google settled an FTC case concerning `Gemini for Kids` with a **$1 billion** fine ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip)).

## Artificial Intelligence & Model Engineering

### `Mistral Flash 5`, `Nemotron 3.5`, and `FWEM` 1M-Token Recall
Open-weight releases, low-latency voice APIs, and agent orchestration tools accelerated on December 17–18 ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip)):
- **New Models & APIs**: Mistral launched open-weight `Flash 5` and `Nano` models, Nvidia released `Nemotron 3.5` as a decision model for AI agents, and Meta opened `Muse Realtime Voice` to developers via API alongside its `DeFormer` 12-stem audio separator.
- **Long-Context & Biology**: MIT researchers proposed `FWEM` to boost 1M-token LLM recall, while Anthropic launched the `Claude Conjectures` biology catalog, a `Sign in with Claude` plugin beta, and task-triggering voice mode.
- **Side-Channel Risk**: Reporting covered by *The Register* showed OpenAI's `GPT-6.3 Astra` inferring iPhone PINs from videos of thumb movements ([Orange Tech NEWS](https://www.youtube.com/watch?v=YTJk4oA6a6g)).

## Quantum Computing & Post-Quantum Cryptography

### Peter Shor Joins QuSecure Ahead of Jan 1 `CNSA 2.0` Milestone; ASUS Unveils PQC PCs
On December 17, algorithm pioneer **Peter Shor** joined QuSecure's Scientific Advisory Board as post-quantum migration accelerates ahead of the NSA's **January 1, 2027** `CNSA 2.0` acquisition requirements for new National Security Systems ([The Quantum Insider](https://thequantuminsider.com/2026/12/17/peter-shor-joins-qusecure-scientific-advisory-board/)). On the endpoint side, ASUS announced `ExpertGuardian` post-quantum security enhancements for commercial PCs ahead of 2030 transition milestones ([ASUS Press](https://press.asus.com/news/press-releases/asus-expertguardian-post-quantum-cryptography-pqc-commercial-pcs/)), while `EigenQ` teamed with `Carahsoft` to bring quantum-safe cybersecurity to U.S. federal agencies ([Briefs Finance](https://www.briefs.co/news/usd1-stablecoin-falls-to-about-2-billion-after-big-redemptio/)).

## Cybersecurity & Threat Intelligence

### CISA Adds 3 KEVs; `Redis` Breach, `Node.js 26` Flaw, & Local Banking Incidents
On December 17, CISA added three actively exploited vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog ([CISA](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog)):

| CVE / Incident | Affected Platform | Vulnerability / Operational Impact | Source |
| :--- | :--- | :--- | :--- |
| `CVE-2026-133146` | Ping Identity `PingAM` | Incomplete list of disallowed inputs under active exploitation | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| `CVE-2026-151754` | Barracuda Email Security Gateway | OS command injection actively exploited | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| `CVE-2026-154269` | `Drupal Core` | Missing authorization flaw under active exploitation | [CISA](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog) |
| `Redis` Breach | Development systems / backups | Attackers exposed credentials & customer database backups | [Tech On The Go](https://www.youtube.com/watch?v=D2y7R079Qy8) |

Additional alerts from December 17–18 include a critical `Node.js 26` `JSON.parse` flaw risking crashes and possible RCE, five critical `PHP` patches, an AI-assisted WeChat zero-click exploit tied to spyware maker `Candiru`, and Microsoft Exchange Online's late-January cutoff for SMTP Basic Auth ([Tech On The Go](https://www.youtube.com/watch?v=D2y7R079Qy8)). In financial-sector data incidents, Crédit Agricole's `Linxo` (~400,000 direct app users), Japan's `SBI Neo Banking`, and South Africa's `PSG` (limited local client subset; assets safe and digital services restored) all issued security disclosures ([Kiwi Tech Link](https://www.youtube.com/watch?v=zRopSZvdMek)).

## Fintech, Payments & Stablecoins

### `Ramp` Raises $3B at $78B Valuation; `USD1` Supply Slides to ~$2B
On December 17, corporate spend and finance platform `Ramp` raised **$3 billion** at a **$78 billion** valuation to expand its AI automation suite ([Emergent](https://emergent.sh/news/micron-forecasts-68-billion-quarter-shares-slip)). In digital assets, CoinGecko data showed circulating supply of `USD1` falling to roughly **$2 billion**—down about one-third over the past month and well below its $5.4 billion February peak—following more than $1 billion in monthly redemptions, a brief November 28 dip to $0.94, Binance's `USD1` yield sliding to 0.46%, and an >80% drop in `WLFI` since late November, while `USDC` supply remained largely unchanged ([Briefs Finance](https://www.briefs.co/news/usd1-stablecoin-falls-to-about-2-billion-after-big-redemptio/)).

## Video Briefings

- [Fortinet flaw exploited, Node.js 26 bug, Redis breach | Tech News 18 Dec 2026](https://www.youtube.com/watch?v=D2y7R079Qy8) (*Tech On The Go with Sudhanshu*)
- [AI guesses a PIN｜Morning Brief｜2026.12.18｜@OrangeAINEWS](https://www.youtube.com/watch?v=YTJk4oA6a6g) (*Orange Tech NEWS*)
- [Global Cyber Security News Update | 18 Dec 2026 | Kiwi Tech Link #Shorts](https://www.youtube.com/watch?v=zRopSZvdMek) (*Kiwi Tech Link*)
