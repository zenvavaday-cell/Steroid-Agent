---
name: treasury-cash-positioning
description: Consolidates bank balances, sweeps, and short-term investments into a daily cash position with available and restricted cash. Use for treasury operations and liquidity reporting.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: finance
---

# Treasury Cash Positioning

## Overview

Cash positioning answers one question every morning: how much cash do we have, where is it, how much is actually available, and what do we need to move today? The answer must reconcile bank data, the general ledger, pending transactions, and sweeping arrangements.

A position is not a list of bank balances. It is a reconciled, currency-translated, entity-level view with available and restricted cash separated, pending items identified, and cut-off times respected.

## When to use

- Producing a daily or weekly group cash position.
- Reconciling bank balances to the general ledger.
- Managing sweeps, concentration accounts, and short-term investments.
- Forecasting the next 13 weeks of liquidity.
- Preparing covenant or board liquidity reporting.
- Investigating an unexpected overdraft or idle cash balance.

Do not use for month-end bank reconciliation only. Use `automated-ledger-reconciliation` for the full matching workflow.

## Workflow

### 1. Define the reporting perimeter

List every bank, account, entity, currency, and account type. Mark each as operating, payroll, tax, escrow, collateral, or investment. Record the bank's cut-off time and value-date rules.

```sql
CREATE TABLE treasury_account (
  account_id        text PRIMARY KEY,
  entity_id         text NOT NULL,
  bank_name         text NOT NULL,
  currency          char(3) NOT NULL,
  account_type      text NOT NULL,
  available_flag    boolean NOT NULL,
  cut_off_time      time NOT NULL,
  timezone          text NOT NULL
);
```

### 2. Ingest balances with timestamps

Pull bank statements, API balances, or host-to-host files. Capture the as-of timestamp, value date, and source. Do not overwrite a prior position; store snapshots.

```python
def normalize_balance(raw):
    return {
        "account_id": raw["account"],
        "as_of": raw["as_of_utc"],
        "value_date": raw["value_date"],
        "amount": Decimal(raw["amount"]),
        "currency": raw["currency"].upper(),
        "pending": Decimal(raw.get("pending", "0")),
        "source": raw["source"],
    }
```

### 3. Reconcile to the general ledger

Match each bank account to its GL cash account. Investigate:

- Deposits in transit.
- Outstanding checks and payments.
- Bank fees and interest not yet booked.
- Sweeps recorded on one side only.
- FX remeasurement differences.
- Restricted balances classified as unrestricted.

A bank balance that differs from the GL by a known timing item is acceptable. A difference with no explanation is not.

### 4. Classify available versus restricted

Restricted cash includes escrow, collateral, customer deposits, payroll tax reserves, and amounts subject to regulatory or contractual restrictions. Available cash is the amount the treasury team can deploy today without breaching a covenant or policy.

```text
available_cash = bank_balance - pending_outflows - restricted_balance - minimum_operating_buffer
```

### 5. Translate and consolidate

Use one rate source and timestamp. Translate local balances to the reporting currency, then eliminate intercompany balances and internal transfers so the group total does not double count.

```python
def consolidate(accounts, fx_rates, reporting_currency):
    total = Decimal("0")
    for account in accounts:
        rate = fx_rates[account["currency"]][reporting_currency]
        total += account["available"] * Decimal(rate)
    return total.quantize(Decimal("0.01"))
```

### 6. Forecast the near-term position

Build a 13-week direct cash forecast from receivables, payables, payroll, taxes, debt service, and capex. Separate confirmed from probable items. Show the minimum, median, and downside cash balance.

### 7. Optimize movements within policy

Compare idle balances against target buffers. Propose transfers, sweeps, or short-term investments only when they respect:

- Same-day cut-off times.
- Minimum operating balances.
- Counterparty and concentration limits.
- Investment policy eligibility and maturity limits.
- FX and withholding costs.
- Intercompany loan and transfer-pricing requirements.

### 8. Publish and validate

Produce a position by entity, bank, currency, and availability. Reconcile the total to the GL and to the prior day's position. Explain every movement above a materiality threshold.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Account completeness | Every active bank account is included or explicitly excluded |
| Snapshot freshness | As-of time is within the policy window |
| GL tie | Total cash equals the GL cash balance within tolerance |
| Intercompany elimination | No internal transfer is counted twice |
| FX consistency | One rate source and timestamp per reporting run |
| Availability | Restricted cash is separated and documented |
| Forecast | Opening cash plus net flows equals closing cash |
| Controls | Dual approval for transfers above the threshold |

## Gotchas

- Bank balances include pending items that the GL does not. Reconcile both, not just the ending number.
- Value dating can make cash available before or after the ledger date.
- Sweeps can double count if the source and destination accounts are both included.
- Restricted cash is often buried in the same bank account as operating cash. Get the restriction evidence.
- Month-end FX rates are wrong for an intraday position. Use a timestamped rate source.
- A positive group balance can hide an entity-level overdraft that breaches a local requirement.
- Cut-off times are local to the bank, not the head office.
- Investment redemptions may settle T+1 or T+2. Do not count them as same-day available cash.
- Minimum operating buffers differ by entity and currency.
- Bank fees and interest can accumulate for weeks before they hit the GL.
- Fraud controls matter more than speed. Verify callbacks and dual approvals for outbound transfers.
- A cash forecast that only includes confirmed items is not a forecast. Show the probable pipeline separately.

## Output contract

```json
{
  "as_of": "2026-12-01T07:00:00Z",
  "reporting_currency": "USD",
  "entities": [
    {
      "entity": "US-OPCO",
      "bank": "Example Bank",
      "currency": "USD",
      "bank_balance": 4250000.00,
      "pending_outflows": 380000.00,
      "restricted": 250000.00,
      "available": 3620000.00
    }
  ],
  "total_bank_balance": 8120000.00,
  "total_available": 7010000.00,
  "total_restricted": 1110000.00,
  "fx_source": "ECB 2026-12-01 07:00 UTC",
  "gl_tie": {"gl_cash": 8120000.00, "difference": 0.00},
  "forecast_13w": {"minimum": 5400000.00, "downside": 3100000.00},
  "proposed_moves": [
    {"from": "US-OPCO", "to": "US-OPCO-MMF", "amount": 1500000.00, "reason": "excess buffer"}
  ],
  "checks": {"completeness": "pass", "gl_tie": "pass", "intercompany": "pass"}
}
```

## Checklist

- [ ] Reporting perimeter and cut-off times documented.
- [ ] Bank balances captured with timestamps and value dates.
- [ ] GL cash reconciled and breaks explained.
- [ ] Restricted cash identified with evidence.
- [ ] FX rates sourced and timestamped.
- [ ] Intercompany transfers eliminated.
- [ ] Available cash calculated after buffers.
- [ ] 13-week forecast built and stress-tested.
- [ ] Proposed movements respect policy and limits.
- [ ] Dual approval and audit trail recorded.

## Related skills

- `automated-ledger-reconciliation` for bank-to-GL matching.
- `liquidity-stress-testing` for downside survival analysis.
- `working-capital-forecasting` for receivables, payables, and inventory drivers.
- `debt-schedule-waterfall` for debt service and revolver movements.
