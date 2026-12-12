<p align="center"><img src="assets/banner.png" width="100%" alt="Autonomous Agentic AI I.O banner"></p>

<p align="center"><img src="assets/logo.png" width="140" alt="I.O logo"></p>

# Autonomous Agentic AI I.O: Income vs Outcome Skill by RichKeyRick

<p align="center"><b>Every rupiah out must earn its way back in.</b></p>

<p align="center"><a href="https://github.com/richkeyricks/autonomous-agentic-ai-io-income-outcome-skill">Star</a> | <a href="https://github.com/richkeyricks">Follow</a> | <a href="https://richkeyrick.com">Website</a> | <a href="https://www.youtube.com/@richkeyrick">YouTube</a><br><a href="https://github.com/richkeyricks/autonomous-agentic-ai-io-income-outcome-skill/releases">New Release</a> | <a href="https://github.com/richkeyricks/autonomous-agentic-ai-io-income-outcome-skill/discussions">Join Discussions</a> | <a href="docs/quick-start.md">Quick Start</a></p>

<p align="center">agent-skills | income | cashflow | autonomous-agent | design-system | audit</p>

<p align="center"><img src="https://img.shields.io/github/stars/richkeyricks/autonomous-agentic-ai-io-income-outcome-skill" alt="stars"> <img src="https://img.shields.io/github/forks/richkeyricks/autonomous-agentic-ai-io-income-outcome-skill" alt="forks"> <img src="https://img.shields.io/badge/license-teaser-gold" alt="license"></p>

<p align="center"><img src="assets/star-first.png" width="100%" alt="Star this logic"></p>

## 2. The Vision

Sellers earn in five places and spend in ten. This skill gives an agent one honest score: income versus outcome.

## 3. Mathematical Foundation

I.O Ratio = Verified Income / Total Outcome. Net Cashflow = Verified Income - Business Outcome - Personal Draw - Refunds - Fees. Example: income 10,000,000, outcome 7,000,000, I.O = 1.43. Break even ROAS = 1 / gross margin rate.

## 4. Ecosystem

BCA, ShopeePay, OVO, GoPay, Shopee, Lynk, Mayar, Gumroad, Agensi, and cash, each labeled connected or not connected.

## 5. Core Engineering Pillars

1. Verified ledger. 2. Transfer reconciliation. 3. Leak Hunter. 4. Earn Back Engine. 5. Free vs Paid lanes. 6. Guardrails and audit.

## 6. Performance and Feature Matrix

| Logic | Spreadsheet | Generic finance app | I.O Skill |
|---|---|---|---|
| Personal vs business split | Manual | Rare | Required |
| Earn Back actions | No | No | Yes, approved |
| Honest not connected labels | No | No | Yes |

## 7. System Architecture

<img src="assets/flow.png" width="100%" alt="Earn Back flow">

```mermaid
flowchart LR
A[Income sources] --> B[Verified ledger]
B --> C[I.O ratio]
C --> D{Below 1.00?}
D -->|Yes| E[Earn Back Engine]
D -->|No| F[Scale winner]
```

```mermaid
sequenceDiagram
Agent->>Ledger: read verified rows
Ledger-->>Agent: I.O ratio and leaks
Agent->>Owner: approved action plan
```

```mermaid
stateDiagram-v2
Healthy --> Watch
Watch --> EarnBack
EarnBack --> Healthy
```

## 8. Decision Table and Experiment Contract

| Signal | Decision |
|---|---|
| I.O above 1.20 | Scale proven winner |
| I.O 1.00 to 1.20 | Watch outcome |
| I.O below 1.00 | Earn Back mode |

Experiment: one variable, real sample size, stop rule written before launch.

## 9. Technology Matrix

Markdown skill, CSV templates, Python audit script, agent references, dashboard logic.

## 10. Evidence

<img src="assets/dashboard.png" width="100%" alt="I.O dashboard">

<img src="assets/matrix.png" width="100%" alt="Free vs paid matrix">

Example evidence: income Rp10,000,000, outcome Rp7,000,000, I.O 1.43, top leak named, action approved.

## 11. Repository Layout

assets, checklists, community, data, docs, examples, i18n, references, scripts, templates. English file names: assets/matrix.png, assets/star-first.png, assets/star-closing.png, data/audit-matrix.csv, examples/example-ledger.csv, examples/example-state.json, scripts/check-audit.py, templates/DESIGN-example.md, templates/PRODUCT-example.md.

## 12. Quick Start

Copy the example ledger, label every account connected or not connected, run scripts/check-audit.py, read the score.

## 13. Free vs Paid

Free teaser: logic, examples, audit checklist. Paid skill: full workflow, prompts, templates, support. This repository is the free teaser.

## 14. How It Works

Ingest, verify, classify, reconcile transfers, score, hunt leaks, propose Earn Back actions, wait for approval, measure again.

## 15. Configuration

Currency, period, accounts, personal split, approval threshold, connected sources.

## 16. Security and Privacy

No credentials in the ledger. Local first. Owner approval before money moves.

## 17. Troubleshooting

Ratio wrong: check transfers counted twice. Missing income: label the source not connected.

## 18. Source of Truth

The verified ledger is the single source of truth. Every income and outcome row carries source, date, account, and connected or not connected label. Transfers between own accounts are reconciled, never counted twice.

## 19. Roadmap

Teaser v1.0.0, paid skill, dashboard export, multi-currency.

## 20. Community

Star this repository, open Discussions, share your I.O score without private numbers.

<p align="center"><img src="assets/star-closing.png" width="100%" alt="Star closing"></p>

## 21. Copyright

Copyright (c) 2026 RichKeyRick. All rights reserved. Free teaser for evaluation; full skill is a paid product.
