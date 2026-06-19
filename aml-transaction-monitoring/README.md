# AML Transaction Monitoring System (SQL)

A SQL Server portfolio project simulating the detection logic behind a bank's Anti-Money Laundering (AML) transaction monitoring program — from raw transaction data to risk-scored alerts and SAR (Suspicious Activity Report) recommendations.

Built as part of a transition from financial crimes investigation into AML/Fraud analytics, this project translates real investigative pattern recognition into SQL detection logic.

## What this project does

Given a schema of customers, accounts, and transactions, the SQL identifies three core AML typologies and scores customer risk:

| Typology | Description | Detection Method |
|---|---|---|
| **Structuring** | Breaking large cash amounts into deposits under the $10,000 CTR threshold | Rolling 3-day window functions, multi-branch same-day checks |
| **Rapid Movement / Layering** | Funds received and moved out within 24–48 hours to obscure origin | Inbound/outbound matching with % of funds moved, jurisdiction cross-reference |
| **High-Risk Jurisdiction Exposure** | Wire activity involving FATF grey/black-listed or bank-secrecy countries | Reference table joins, cumulative volume tracking, PEP cross-reference |

It then rolls these signals into a **composite customer risk score** (0–100, weighted across PEP status, KYC status, account age, jurisdiction exposure, cash intensity, and rapid movement behavior) and a final **SAR candidate report** that mirrors how a BSA/AML compliance team would prioritize its case queue.

## Schema

```
HighRiskCountries   — FATF greylist/blacklist + secrecy jurisdiction reference table
Customers           — KYC profile, PEP status, business type, onboarding risk tier
Accounts            — account-level detail, expected monthly volume (KYC baseline)
Transactions         — full transaction ledger (deposits, wires, ATM activity)
Alerts               — generated alerts with risk score, tier, and case status
AlertRiskFactors     — individual risk factors driving each alert's score
```

## File structure

```
aml-transaction-monitoring/
├── aml_transaction_monitoring.sql   # Full schema, seed data, and 9 analytical sections
└── README.md
```

## SQL techniques demonstrated

- Common Table Expressions (CTEs), including multi-step chained CTEs
- Window functions: `SUM() OVER`, `COUNT() OVER`, rolling date ranges
- Self-joins and correlated subqueries for behavioral pattern matching
- `CASE` logic for tiered risk classification and SLA monitoring
- `STRING_AGG` for evidence aggregation
- Composite scoring logic across multiple weighted risk factors

## How to run

1. Open the `.sql` file in SQL Server Management Studio (SSMS) connected to any SQL Server instance.
2. Run Sections 1–2 first to build the schema and load seed data.
3. Run Sections 3–9 in order, or independently — each is self-contained and commented.

```sql
-- Example: run just the structuring detection logic
-- (Section 3 in the file)
```

## Sample output

The risk scoring engine (Section 6) and SAR candidate query (Section 9) produce output like:

| AlertCode | Customer | RiskScore | RiskTier | SARRecommendation |
|---|---|---|---|---|
| AML-2024-0091 | Meridian Trade LLC | 94 | Critical | RECOMMEND SAR – High Score |
| AML-2024-0087 | Darius Okafor | 78 | High | RECOMMEND SAR – Jurisdiction + Volume |
| AML-2024-0079 | Helena Vasquez | 41 | Medium | Continue Investigation |

## Companion dashboard

This SQL layer powers a React-based investigator dashboard (case queue, risk gauge, transaction drill-down, AI-assisted SAR narrative drafting) — available as a separate artifact / repo.

## Disclaimer

All customer names, account numbers, and transaction data in this project are synthetic and created for portfolio demonstration purposes only. No real financial or personal data is used.

## Author

Built by Emmanuel — Financial Crimes Investigator transitioning into AML Analytics / Fraud Analyst roles, applying domain expertise in SAR filing, BSA compliance, and transaction pattern analysis to SQL-based detection engineering.
