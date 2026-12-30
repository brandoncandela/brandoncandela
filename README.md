# Brandon Candela

### I build AI and risk tools for financial crime teams

**AI-assisted investigations · Blockchain intelligence · Fintech risk infrastructure**

I build the systems financial crime teams depend on: monitoring rules, entity resolution, blockchain tracing and investigation workflows. I bring 6+ years across banking, AML and software delivery, including TD Bank, KPMG, IBM Promontory and Deutsche Bank, so I know the problem from the inside. I own the architecture, implementation, testing and tradeoffs, and every project documents where it stops.

Anti-Money Laundering Consultant · TD Bank (contract) · CAMS · PMP · CRISC · English and Spanish

**[Portfolio](https://brandoncandela.github.io/)** · **[Technical case studies](https://brandoncandela.github.io/case-studies/)** · [LinkedIn](https://www.linkedin.com/in/brandon-candela/) · [Email](mailto:Brandon.d.candela@gmail.com)

**Open to Senior Solutions Engineer, Implementation Lead and Fraud Strategy roles** · Remote, Miami, Orlando or New York

## Flagship builds

| Build | Problem it solves | Result | Links |
| --- | --- | --- | --- |
| **[AI SAR Narrative Lab](https://github.com/brandoncandela/ai-sar-narrative-lab)** | An AI-drafted Suspicious Activity Report can hide an invented amount or date | The rule-based checker caught all 184 errors planted in synthetic cases; 22 of 24 AI drafts passed every hard check | [Demo](https://brandoncandela.github.io/ai-sar-narrative-lab/) · [Case study](https://brandoncandela.github.io/case-studies/ai-sar-narrative-lab.html) |
| **[ModelGuard](https://github.com/brandoncandela/modelguard)** | Model risk teams must prove every model is inventoried, validated and within its limits | On a synthetic bank, simulated drift shows up as graded breaches within seconds; 77 automated tests | [Tour](https://brandoncandela.github.io/case-studies/modelguard.html#tour) · [Case study](https://brandoncandela.github.io/case-studies/modelguard.html) |
| **[Crypto Exchange Monitoring Lab](https://github.com/brandoncandela/crypto-exchange-monitoring-lab)** | Which exchange transfers to stop for sanctions exposure and laundering patterns | Six SQL rules using real OFAC wallets and Tron USDT data; every risky pattern caught across 30 fictional customers with a known answer key | [Demo](https://brandoncandela.github.io/crypto-exchange-monitoring-lab/) · [Case study](https://brandoncandela.github.io/case-studies/crypto-exchange-monitoring-lab.html) |

## More builds

| Build | What it does | Links |
| --- | --- | --- |
| **[AML Backlog Command Center](https://github.com/brandoncandela/aml-backlog-command-center)** | Turns 5,343 synthetic alerts from three systems into ranked cases and a staffing plan; all 4,923 automatic matches correct, and the plan needs 6 analysts instead of 9 | [Demo](https://brandoncandela.github.io/aml-backlog-command-center/) · [Case study](https://brandoncandela.github.io/case-studies/aml-backlog-command-center.html) |
| **[Fraud Intelligence & Control Lab](https://github.com/brandoncandela/fraud-intelligence-control-lab)** | Tunes a fraud control to fit 8 daily reviews; 87.5% precision and 100% recall on synthetic data | [Demo](https://brandoncandela.github.io/fraud-intelligence-control-lab/) · [Case study](https://brandoncandela.github.io/case-studies/fraud-intelligence-control-lab.html) |
| **[Trace Desk](https://github.com/brandoncandela/trace-desk-aml-workspace)** ([v1](https://github.com/brandoncandela/usdt-investigator)) | Ethereum USDT investigations from raw node data to a checksummed case file and QC | [Demo](https://brandoncandela.github.io/trace-desk-aml-workspace/) · [Case study](https://brandoncandela.github.io/case-studies/trace-desk.html) |
| **[Sanctions Review Desk](https://github.com/brandoncandela/sanctions-review-desk)** | OFAC name matches to a QC-ready decision, with the list refreshed hourly by GitHub Actions | [Demo](https://brandoncandela.github.io/sanctions-review-desk/) · [Case study](https://brandoncandela.github.io/case-studies/sanctions-review-desk.html) |
| **[Adverse Media Review Desk](https://github.com/brandoncandela/adverse-media-review-desk)** | Is this news story about your customer? Same triage rules in TypeScript and SQL | [Demo](https://brandoncandela.github.io/adverse-media-review-desk/) · [Case study](https://brandoncandela.github.io/case-studies/adverse-media-review-desk.html) |
| **[SQL Financial Crime Lab](https://github.com/brandoncandela/sql-fincrime-lab)** | Real SQLite in the browser showing what threshold changes cost in missed cases | [Demo](https://brandoncandela.github.io/sql-fincrime-lab/) · [Case study](https://brandoncandela.github.io/case-studies/sql-fincrime-lab.html) |
| **[Payments Strategy Lab](https://github.com/brandoncandela/payments-strategy-lab)** | A tested unit-economics model weighing approvals, fraud loss and review capacity | [Demo](https://brandoncandela.github.io/payments-strategy-lab/) · [Case study](https://brandoncandela.github.io/case-studies/payments-strategy-lab.html) |

## How I build

- **A wrong answer is worse than no answer.** Unsure matches go to a person; stale sanctions data refuses to run; an empty query is never a clean wallet.
- **Every number is traceable.** Amounts stay exact, evidence keeps its source, and scores break down into named parts.
- **Tested at the edges.** Boundary tests, answer keys and deterministic builds, run with one command and no network.
- **Limits are written down.** Each case study ends with what the system does not do and what I would build next.

## Stack

Python · FastAPI · SQL (PostgreSQL, SQLite, CTEs, window functions) · TypeScript · React · JavaScript · Ethereum JSON-RPC · GitHub Actions · NICE Actimize · LexisNexis · Moody's RDC · CLEAR
