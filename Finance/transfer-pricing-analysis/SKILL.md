---
name: transfer-pricing-analysis
description: Builds and documents intercompany transfer-pricing policies with functional analysis, benchmarking, and margin checks. Use for tax compliance and audit defense.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: finance
---

# Transfer Pricing Analysis

## Overview

Transfer pricing sets the price of goods, services, IP, and financing between related entities. Tax authorities expect the price to be arm's length: what unrelated parties would agree to under comparable circumstances. The defensible artifact is not a single margin. It is a functional analysis, a method selection, a benchmark, and a documented policy that ties to the contracts and the ledger.

This skill structures the analysis and the evidence. It is not legal or tax advice; local rules and treaty positions require a qualified advisor.

## When to use

- Designing or revising an intercompany pricing policy.
- Preparing local files, a master file, or country-by-country reporting support.
- Testing whether an entity's margin falls within the benchmark range.
- Reviewing intercompany service charges, royalties, or financing.
- Preparing for a tax audit or an advance pricing arrangement.
- Integrating an acquisition with existing intercompany flows.

Do not use to file a tax return or to set prices without local counsel.

## Workflow

### 1. Map the intercompany transactions

| Flow | From | To | Type | Annual amount | Contract |
| --- | --- | --- | --- | --- | --- |
| Finished goods | Manufacturing Co | Distribution Co | Goods | 42,000,000 | Supply agreement |
| Shared services | HQ | Regional entities | Services | 6,500,000 | Services agreement |
| Software license | IP Holdco | OpCos | Royalty | 9,200,000 | License agreement |
| Intercompany loan | Treasury Co | OpCos | Financing | 25,000,000 | Loan agreement |

Separate goods, services, intangibles, and financing. Each category has different methods, benchmarks, and documentation.

### 2. Perform a functional analysis

For each entity, document:

- Functions performed: manufacturing, distribution, sales, R&D, procurement, treasury.
- Assets used: plant, inventory, intangibles, working capital.
- Risks assumed: inventory, credit, warranty, FX, market, product liability.
- Decision-making authority and control.
- Economic substance and people functions.

The entity with the most functions, assets, and risks should generally earn the residual profit. A principal with no people or control is a red flag.

### 3. Select the most appropriate method

| Method | Best fit | Profit level indicator |
| --- | --- | --- |
| Comparable uncontrolled price | Commodities, routine services | Price |
| Resale price | Distribution | Gross margin |
| Cost plus | Contract manufacturing, routine services | Markup on cost |
| Transactional net margin | Routine distributors or manufacturers | Operating margin |
| Profit split | Integrated value chain, unique intangibles | Combined profit split |

Document why the chosen method is the most appropriate and why alternatives were rejected.

### 4. Benchmark comparables

Screen a commercial database for independent companies with similar functions, assets, risks, geography, and size. Apply quantitative filters and document every exclusion.

```python
def interquartile_range(values):
    values = sorted(values)
    n = len(values)
    q1 = values[int(0.25 * (n - 1))]
    q3 = values[int(0.75 * (n - 1))]
    return q1, q3

def is_within_range(margin, low, high, tolerance=0.005):
    return (low - tolerance) <= margin <= (high + tolerance)
```

Use a multi-year average where the local rules allow it. Test the tested party's margin against the interquartile range, not a single point.

### 5. Test and adjust

```text
tested_margin = operating_profit / revenue
adjustment = target_margin * revenue - actual_operating_profit
```

If the margin is outside the range, determine whether the difference is due to comparability, accounting, or pricing. Adjust the price or record a year-end true-up, and document the reason.

### 6. Align contracts, invoices, and ledger

The contract, the invoice, and the accounting entries must tell the same story. Check:

- The price in the contract matches the invoice.
- The invoice matches the revenue and cost accounts.
- Withholding tax and VAT are applied correctly.
- Intercompany balances eliminate on consolidation.
- The functional currency and FX terms are documented.

### 7. Document the file

Prepare a local file with the legal entity, business description, industry, controlled transactions, functional analysis, method selection, comparables, financial data, and conclusion. The master file covers the group. Keep source data and screen shots with dates.

### 8. Monitor and govern

Review the policy annually or when the business changes. Track margin drift, loss-making entities, and new flows. Maintain a calendar for local filing deadlines and a log of audits and rulings.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Completeness | Every material intercompany flow is mapped |
| Functional analysis | Functions, assets, risks, and control documented |
| Method | Selection rationale and rejected alternatives recorded |
| Benchmark | Search strategy, filters, and comparables reproducible |
| Margin | Tested party within the interquartile range or explained |
| Contracts | Terms match invoices and ledger |
| Elimination | Intercompany balances eliminate on consolidation |
| Local rules | Filing and documentation requirements confirmed by jurisdiction |

## Gotchas

- A benchmark with the wrong functional profile is worse than no benchmark. Document the comparability adjustments.
- The tested party should be the less complex entity, not the one with the most profit.
- Using consolidated group margins can hide a loss-making entity that local rules challenge.
- Intercompany services need a benefit test and evidence that the service was actually provided.
- Royalties require ownership or development of the intangible, not just a license signature.
- Intercompany loans need a credit analysis and an arm's-length interest rate.
- Year-end true-ups can create new taxable income or deductions. Check local treatment.
- Currency mismatch between the benchmark and the tested party can distort margins.
- Losses in a routine entity may be acceptable in a downturn, but a persistent loss invites scrutiny.
- Treaties and withholding rates change. Verify the current position.
- Documentation prepared after an audit starts is less persuasive. Keep contemporaneous files.
- A policy that is never tested against the ledger is not a policy.

## Output contract

```json
{
  "group": "Example Group",
  "tested_entity": "Example Distribution GmbH",
  "tested_party": "limited risk distributor",
  "transactions": [
    {"type": "goods", "method": "TNMM", "pli": "operating margin", "margin": 0.041, "range": [0.025, 0.055]}
  ],
  "benchmark": {"source": "commercial database", "year": 2025, "comparables": 14, "interquartile_range": [0.025, 0.055]},
  "conclusion": "within range",
  "adjustment": 0.00,
  "documentation": {"local_file": "TP-DE-2025.pdf", "master_file": "TP-Group-2025.pdf"},
  "risks": ["loss-making entity in 2024", "new IP license not benchmarked"],
  "checks": {"contracts": "pass", "ledger": "pass", "elimination": "pass"}
}
```

## Checklist

- [ ] Intercompany flows mapped and materiality assessed.
- [ ] Functional analysis completed for each entity.
- [ ] Most appropriate method selected and justified.
- [ ] Comparables screened and documented.
- [ ] Interquartile range calculated and tested.
- [ ] Adjustments or true-ups calculated.
- [ ] Contracts, invoices, and ledger aligned.
- [ ] Local documentation and filing deadlines confirmed.
- [ ] Intercompany balances eliminate on consolidation.
- [ ] Policy reviewed annually and after business changes.

## Related skills

- `automated-ledger-reconciliation` for intercompany balance matching.
- `three-statement-model-reconciliation` for consolidation and elimination checks.
- `contract-clause-extraction` for pulling intercompany terms from agreements.
- `thematic-regulatory-compliance-diffing` for tracking local rule changes.
