---
title: "Microsoft Edge PQC Cutover, PingIDM Zero-Days, and Xeon M9i"
date: '2026-12-05'
summary: "Microsoft Edge sets a March 2027 PQC certificate cutoff, CISA orders a 3-day emergency patch for two PingIDM zero-days, Intel previews Diamond Rapids M9i on AWS, and CFTC finalizes event-contract rules."
categories: ["quantum", "cybersecurity", "hardware", "fintech"]
filed: "2026-12-05T03:13:24.607Z"
---

# Daily Tech Recon: December 5, 2026

Over the past 24 hours, browser vendors, federal cyber defenders, and silicon architects moved from long-term roadmaps to hard operational deadlines. Microsoft Edge announced it will drop trust for `ECDSA P-256` CA certificates by March 15, 2027, CISA issued a rare 72-hour emergency directive with mandatory forensics triage for two actively exploited PingIDM zero-days, Intel and AWS previewed `Diamond Rapids` EC2 `M9i` instances for CPU-based agentic inference, and fintech markets weighed CFTC event-contract rules against shifting long-term rate dynamics.

## Quantum Computing & Post-Quantum Cryptography

### Microsoft Edge Sets March 2027 Cutoff for `ECDSA P-256` CA Certificates
On December 4, 2026, Microsoft announced an accelerated post-quantum cryptography (PQC) timeline for Microsoft Edge and `WebView2`, citing the NSA's December 2 advisory ([Microsoft Edge Blog](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/)). By **March 15, 2027**, Edge will stop trusting site certificates chaining to a certification authority (CA) using `ECDSA P-256` (`secp256r1`) keys, displaying a full-page warning to visitors unless sites migrate to CNSA 1.0-compliant CAs; Microsoft also urged server operators to enable hybrid `X25519MLKEM768` key agreement immediately and confirmed Edge is targeting early-2027 support for post-quantum Merkle Tree Certificates (MTCs).

## Cybersecurity & Threat Intelligence

### CISA Issues 3-Day Emergency Order for Two `PingIDM` Zero-Days
On December 4, CISA added two actively exploited Ping Identity `PingIDM` vulnerabilities—`CVE-2026-80325` and `CVE-2026-80326`—to its Known Exploited Vulnerabilities (KEV) catalog with an unusually tight **December 7** remediation deadline and mandatory Forensics Triage under BOD 26-04 ([MLQ.ai](https://mlq.ai/news/cisa-issues-3-day-emergency-order-for-two-pingidm-zero-days/)).

| CVE ID | CWE Class | Exploitation Mechanism | Remediation & Triage | Source |
| :--- | :--- | :--- | :--- | :--- |
| `CVE-2026-80325` | `CWE-732` (Incorrect Permission Assignment) | Authenticated users abuse policy object validation to run arbitrary scripts on IDM server | Apply `PingIDM-SECADV202607` + inspect script hooks by Dec 7 | [MLQ.ai](https://mlq.ai/news/cisa-issues-3-day-emergency-order-for-two-pingidm-zero-days/) |
| `CVE-2026-80326` | `CWE-281` (Improper Preservation of Permissions) | Lower-privileged users copy managed objects to bypass field-level access controls | Apply `PingIDM-SECADV202607` + audit directory object copies by Dec 7 | [MLQ.ai](https://mlq.ai/news/cisa-issues-3-day-emergency-order-for-two-pingidm-zero-days/) |

### Agentic Offensive Frameworks & MCP Supply-Chain Attacks Hit Production
In its December 4 weekly security digest, RuntimeAI highlighted a joint CISA/FBI advisory naming five open-source Agentic Offensive Frameworks—`Artex`, `Cairn`, `CyberStrikeAI`, `HexStrike AI`, and `PentAGI`—alongside active campaigns where `Cairn` fired 48,000 requests at Perplexity in 13 minutes and breached two other firms, `CyberStrikeAI` exfiltrated ISP subscriber data within seven minutes, and fake GitHub MCP servers targeted Claude and Cursor developers with crypto-stealing malware ([RuntimeAI](https://runtimeai.io/blog/2026-12-04-ai-security-incidents.html)).

## Mainstream Tech & Cloud Silicon

### Intel & AWS Preview `Diamond Rapids` `M9i` for Agentic CPU Inference
At AWS re:Invent, Intel Cloud AI Lead Alexander White detailed ninth-generation Amazon EC2 `M9i` instances powered by next-generation Intel Xeon `Diamond Rapids` processors, now in customer preview ([StorageReview](https://www.storagereview.com/news/intel-custom-xeon-aws-diamond-rapids-ec2-m9i-agentic-ai)). Dropping Hyper-Threading so one vCPU maps to one physical core and adding `AMX 2.0` with `FP8` support plus sixth-generation AWS Nitro cards, `M9i` previews up to 47% higher compute performance, 65% faster NGINX throughput, and **67% faster CPU-based AI inference** versus `M8i`, targeting small language model (SLM) orchestration and nested-virtualization agent sandboxes.

> "What we are seeing is small models are becoming even more impactful and valuable when they are tuned in sovereign environments, including on AWS, where they are using AWS services to bring in the harness and the context and the data embeddings around it." — **Alexander White**, Cloud AI Lead at Intel for Team AWS ([StorageReview](https://www.storagereview.com/news/intel-custom-xeon-aws-diamond-rapids-ec2-m9i-agentic-ai))

## Artificial Intelligence Governance

### King Charles and Frontier AI Labs Unveil Dumfries House Principles
On December 4 at Buckingham Palace, King Charles III, UK Prime Minister Andy Burnham, and leaders from Nvidia, OpenAI, Google DeepMind, and Anthropic unveiled the 10 **Dumfries House Principles** for human-centred AI ([AsiaOne / Reuters](https://www.asiaone.com/world/king-charles-and-tech-giants-set-out-principles-human-centred-ai)). Facilitated by the Ditchley Foundation, the non-regulatory framework emphasizes human accountability for high-consequence decisions, transparency by design, and equitable sharing of AI benefits and burdens.

> "What I really value about this initiative is that it looks beyond regulation to ask the deeper, and in some ways more important, human questions about the values we want to live by, our relationship with technology, and how we work together internationally to realise AI's benefits." — **Demis Hassabis**, Co-Founder and Chairman of Google DeepMind ([AsiaOne / Reuters](https://www.asiaone.com/world/king-charles-and-tech-giants-set-out-principles-human-centred-ai))

## Fintech, Derivatives & Macro Capital Flows

### CFTC Finalizes Event-Contract Rule; Prometeia Flags AI "Saving Grab"
On December 4, the U.S. Commodity Futures Trading Commission (CFTC) approved a final rule amending `Regulation 40.11` and adding Appendix F to Part 40, establishing a formal framework to evaluate event contracts—including sports-related contracts—listed on CFTC-registered exchanges ([Gibson Dunn](https://www.gibsondunn.com/derivatives-legislative-and-regulatory-weekly-update-december-4-2026/)). Meanwhile, WealthTech firm Prometeia warned on December 4 that the two-decade era of cheap long-term money has ended as U.S. public debt nears 100% of GDP and hyperscaler AI/data-center capex reaches nearly $700 billion year-to-date (up from ~$70 billion in 2019), creating a global "saving grab" keeping 10-year yields structurally higher ([FinTech Global](https://fintech.global/2026/12/04/prometeia-warns-cheap-long-term-money-era-is-over/)).

## Video Briefings

- [OpenAI Revenue Report Hits Tech Markets · Dec 4, 2026 AM](https://www.youtube.com/watch?v=JIfgjFKg0-8) (*The Quant Brief*)
- [Cyber News 4 Dec: DoorDash AI Hack + Woolworths 14M](https://www.youtube.com/watch?v=rJQ1zAbIuac) (*THE CYBER EDIT*)
- [Nvidia Misses 10-Q, TSMC Adds $100B & MiniMax M4 | Bytefront Espresso](https://www.youtube.com/watch?v=kkohw4mBYEg) (*ByteFront Studio*)
