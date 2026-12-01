---
name: debt-schedule-waterfall
description: Builds amortization, interest, covenant, and cash-sweep schedules with period tie-outs and scenario switches. Use for leveraged finance and debt capacity analysis.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: finance
---

# Debt Schedule Waterfall

## Overview

A debt schedule is a waterfall because cash is allocated in a defined order: mandatory amortization, revolver repayment, cash sweep, optional prepayment, then distributions. Every tranche has its own rate, fees, amortization, covenants, and prepayment rules. The schedule is correct only when each tranche rolls forward, total debt ties to the balance sheet and cash flow statement, and interest ties to the income statement.

Build the waterfall from the credit agreement, not from memory. The document controls the order of payments, the definition of excess cash flow, and the covenant thresholds.

## When to use

- Building or auditing an LBO, project finance, or acquisition model.
- Sizing debt capacity for a refinancing or dividend recapitalization.
- Testing covenant headroom under base, upside, and downside cases.
- Modeling a cash sweep, PIK toggle, or revolver availability.
- Preparing lender case materials or a management debt summary.

Do not use for a simple fixed-rate loan with no sweep or covenant tests. Use `deterministic-financial-modeling` for the surrounding model.

## Workflow

### 1. Inventory every tranche

| Field | Example |
| --- | --- |
| Tranche | Term Loan B |
| Currency | USD |
| Commitment | 400,000 |
| Opening balance | 400,000 |
| Rate | SOFR + 3.50%, 0.50% floor |
| Day count | Actual/360 |
| Mandatory amortization | 1.0% per year, quarterly |
| Maturity | 2031-06-30 |
| Cash sweep | 50% of excess cash flow above 3.0x leverage |
| Prepayment | 101 call in year 1, par after |
| Covenants | Net leverage <= 5.0x, interest coverage >= 2.0x |
| Security | First lien on all assets |

### 2. Set the period grid and sign convention

Use one column per period, with explicit period start and end dates. Debt draws are positive cash inflows and increase the balance. Repayments are negative cash outflows and reduce the balance. Interest expense is positive on the income statement and negative in the cash flow statement.

### 3. Roll each tranche

```text
ending_balance = opening_balance + draws - mandatory_amortization
                 - cash_sweep - optional_prepayment - write_offs
```

Never let the ending balance go below zero. If a sweep exceeds the balance, cap the payment and carry the excess to the next tranche in the waterfall.

### 4. Compute interest

Use the balance and day count defined in the credit agreement. Common conventions:

| Convention | Formula | Use |
| --- | --- | --- |
| Beginning balance | `rate * opening` | Simple, conservative for amortizing debt |
| Average balance | `rate * (opening + ending) / 2` | Revolvers with intraperiod draws |
| Actual/360 | `rate * days / 360` | US loans |
| Actual/365 | `rate * days / 365` | Some term loans and bonds |
| 30/360 | `rate * 30 / 360` | Corporate bonds |

Apply the floor before the spread. Include commitment fees on undrawn revolver capacity, letter-of-credit fees, and amortized financing costs.

### 5. Build the cash sweep waterfall

```python
def sweep(excess_cash, tranches, minimum_cash):
    available = max(0.0, excess_cash - minimum_cash)
    payments = {}
    for tranche in tranches:
        if available <= 0:
            break
        if not tranche["sweep_eligible"]:
            continue
        pay = min(available, tranche["balance"] * tranche["sweep_pct"])
        payments[tranche["name"]] = pay
        tranche["balance"] -= pay
        available -= pay
    return payments
```

Order tranches exactly as the credit agreement specifies. A common order is revolver, first-lien term loan, second-lien term loan, then unsecured debt.

### 6. Test covenants

Compute covenant EBITDA from the definition in the agreement, including permitted addbacks. Then calculate:

```text
net_leverage = net_debt / covenant_ebitda
interest_coverage = covenant_ebitda / cash_interest
dscr = (cfo - maintenance_capex) / (mandatory_amortization + cash_interest)
```

Show headroom in both absolute and percentage terms. Flag any period below 15% headroom for review.

### 7. Handle circularity

Revolver interest depends on the revolver balance, which depends on cash flow, which depends on interest. Enable iterative calculation with a convergence tolerance, or solve algebraically. Cap iterations and report whether the model converged.

```python
for _ in range(50):
    interest = revolver_rate * average_revolver_balance
    new_balance = prior_balance + funding_need + interest
    if abs(new_balance - revolver_balance) < 0.01:
        break
    revolver_balance = new_balance
else:
    raise RuntimeError("revolver circularity did not converge")
```

### 8. Reconcile the schedule

- Each tranche roll-forward closes.
- Total ending debt equals the balance sheet debt line.
- Draws and repayments equal financing cash flow.
- Interest expense equals the income statement and cash flow add-back.
- Covenant ratios reproduce the lender certificate.
- Scenario switches change only the intended inputs.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Tranche roll | Opening + draws - repayments = ending for every period |
| Balance sheet tie | Total debt equals the BS debt balance within 0.01 |
| Cash flow tie | Financing cash flow equals net draws and repayments |
| Interest tie | Interest expense equals the sum of tranche interest and fees |
| Covenant tie | Ratios match the credit agreement definitions |
| Convergence | Circularity converges within 50 iterations and 0.01 tolerance |
| Floor test | No negative balances or negative amortization without a documented reason |

## Gotchas

- Interest on the average balance creates circularity. Decide the convention before building the model.
- A cash sweep can repay a tranche twice if the waterfall and the roll-forward both subtract the payment.
- Excess cash flow definitions often start with EBITDA, not net income, and include mandatory capex and taxes.
- PIK interest increases the balance and does not use cash. It still accrues for covenant and tax purposes.
- Revolver commitment fees accrue on undrawn capacity, not the drawn balance.
- Prepayment penalties and make-whole premiums can make early repayment uneconomic.
- Covenant EBITDA addbacks are negotiated. Using reported EBITDA overstates headroom.
- FX tranches need both local-currency interest and reporting-currency translation.
- A maturity wall is a liquidity event even when the leverage ratio looks healthy.
- Circularity can converge to a wrong answer if the initial guess is far off. Check the residual, not only the iteration count.
- Scenario toggles that change the sweep order invalidate prior period calculations. Recalculate the full schedule.

## Output contract

```json
{
  "as_of": "2026-12-01",
  "currency": "USD",
  "tranches": [
    {
      "name": "Term Loan B",
      "opening": 400000000,
      "draws": 0,
      "mandatory_amortization": 4000000,
      "cash_sweep": 12000000,
      "ending": 384000000,
      "interest": 29360000
    }
  ],
  "total_debt": 384000000,
  "cash_interest": 29360000,
  "covenants": {
    "net_leverage": 3.8,
    "interest_coverage": 4.1,
    "minimum_headroom_pct": 24.0
  },
  "circularity": {"converged": true, "iterations": 12, "residual": 0.004},
  "checks": {"roll_forward": "pass", "balance_sheet": "pass", "cash_flow": "pass"}
}
```

## Checklist

- [ ] Credit agreement terms extracted for every tranche.
- [ ] Period grid and day-count conventions fixed.
- [ ] Opening balances tie to the trial balance.
- [ ] Interest, fees, and PIK modeled correctly.
- [ ] Mandatory amortization and maturity dates applied.
- [ ] Cash sweep order and percentages match the agreement.
- [ ] Revolver circularity converges and is reported.
- [ ] Covenants use the contractual EBITDA definition.
- [ ] Total debt ties to the balance sheet and cash flow statement.
- [ ] Downside case tested for liquidity and covenant breach.
- [ ] Prepayment penalties and maturity wall disclosed.

## Related skills

- `three-statement-model-reconciliation` for the integrated model tie-outs.
- `covenant-breach-monitoring` for ongoing covenant surveillance.
- `liquidity-stress-testing` for downside cash and funding analysis.
- `capital-structure-optimization` for leverage and refinancing scenarios.
