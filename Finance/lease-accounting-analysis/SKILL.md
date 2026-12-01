---
name: lease-accounting-analysis
description: Evaluates lease classification, right-of-use assets, liabilities, and remeasurement under ASC 842 and IFRS 16. Use for lease intake, journal entries, and disclosure support.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: finance
---

# Lease Accounting Analysis

## Overview

Lease accounting turns a contract into a right-of-use asset and a lease liability. The hard part is not the present-value formula. It is reading the contract, identifying the lease term and payments, choosing the discount rate, classifying the lease, and knowing when a change requires remeasurement.

ASC 842 and IFRS 16 are related but not identical. ASC 842 retains a finance versus operating lease distinction for the income statement. IFRS 16 uses a single lessee model with limited exemptions. Document the framework, functional currency, and policy elections before calculating.

## When to use

- Reviewing a new lease or amendment for accounting treatment.
- Building a lease schedule for month-end close or year-end audit.
- Calculating the initial ROU asset and lease liability.
- Testing remeasurement triggers such as term changes or purchase options.
- Preparing lease disclosures and maturity tables.
- Assessing sale-leaseback or sublease accounting.

Do not use as a substitute for a memo from a qualified accountant on a complex sale-leaseback or tax-driven structure.

## Workflow

### 1. Extract the contract terms

| Field | What to capture |
| --- | --- |
| Parties | Lessee, lessor, guarantors, related parties |
| Asset | Location, class, serial number, useful life |
| Commencement | Date the asset is available for use |
| Term | Non-cancellable term plus renewal and termination options |
| Payments | Fixed, variable, escalations, CPI, percentage rent |
| Discount rate | Rate implicit in the lease or incremental borrowing rate |
| Incentives | Tenant improvement allowance, rent-free period |
| Initial costs | Legal, commissions, restoration obligation |
| Options | Purchase, renewal, termination, residual guarantees |
| Services | Maintenance, utilities, taxes, insurance |

Separate lease components from non-lease services when the framework requires it. A single monthly payment may contain rent, maintenance, and property tax.

### 2. Determine the lease term

The term includes periods covered by an option to extend if exercise is reasonably certain, and periods covered by an option to terminate if the lessee is reasonably certain not to exercise it. Document the economic factors: leasehold improvements, relocation cost, asset importance, market rents, and penalties.

### 3. Choose the discount rate

Use the rate implicit in the lease when readily determinable. Otherwise use the lessee's incremental borrowing rate for a collateralized borrowing over a similar term in the same currency and jurisdiction.

```python
def incremental_borrowing_rate(base_rate, collateral_spread, term_premium, entity_spread):
    return base_rate + collateral_spread + term_premium + entity_spread
```

Document the inputs and the date of the rate. A rate chosen once and reused for every new lease is an audit finding waiting to happen.

### 4. Classify under ASC 842

A lease is a finance lease if any of these are true:

| Test | Threshold |
| --- | --- |
| Ownership transfer | Transfers by end of term |
| Purchase option | Reasonably certain to exercise |
| Term | >= 75% of remaining economic life |
| Present value | >= 90% of fair value |
| Specialized asset | No alternative use to the lessor |

Otherwise it is an operating lease. IFRS 16 does not use these bright lines for lessees; it recognizes a single lease liability and ROU asset, with exemptions for short-term and low-value leases.

### 5. Measure the liability and ROU asset

```text
lease_liability = PV(lease_payments, discount_rate)
rou_asset = lease_liability
            + initial_direct_costs
            + prepaid_rent
            - lease_incentives
            + restoration_obligation
```

Use the payment timing convention in the contract. Payments at the beginning of the period are an annuity due; payments at the end are an ordinary annuity.

```python
from decimal import Decimal

def present_value(payments, rate):
    total = Decimal("0")
    for period, payment in enumerate(payments, start=1):
        total += Decimal(payment) / (Decimal("1") + Decimal(rate)) ** period
    return total.quantize(Decimal("0.01"))
```

### 6. Build the amortization schedule

For each period:

```text
interest = opening_liability * periodic_rate
principal = cash_payment - interest
ending_liability = opening_liability - principal
rou_depreciation = (initial_rou_asset - residual) / useful_life
ending_rou = opening_rou - rou_depreciation
```

For a finance lease under ASC 842, interest and amortization are separate. For an operating lease, the single lease cost is typically straight-line rent, with the liability accreted using the effective rate.

### 7. Record journal entries

```text
Initial recognition:
Dr Right-of-use asset        X
Cr Lease liability               X

Periodic payment (finance lease):
Dr Interest expense          I
Dr Lease liability           P
Cr Cash                          I + P

Periodic depreciation:
Dr Amortization expense      D
Cr Accumulated ROU amortization  D
```

### 8. Test remeasurement triggers

Remeasure when there is a change in lease term, a change in the assessment of a purchase option, a change in residual value guarantee, a change in the index or rate, or a lease modification that is not a separate contract. Update the liability using the revised payments and a revised discount rate where required.

### 9. Prepare disclosures

Produce the maturity analysis of undiscounted lease payments, the weighted-average discount rate, the weighted-average remaining term, and the split between finance and operating leases. Reconcile the liability roll-forward to the financial statements.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Liability roll | Opening + interest - payments = ending |
| ROU roll | Opening + additions - depreciation - impairment = ending |
| Cash tie | Total lease payments equal the cash flow statement |
| Expense tie | Interest and amortization tie to the income statement |
| Maturity table | Undiscounted payments reconcile to the liability plus interest |
| Discount rate | Documented source, date, currency, and term |
| Classification | Tests applied and evidence retained |

## Gotchas

- The commencement date is when the asset is available for use, not the signature date.
- Rent-free periods and escalations change the payment stream, not just the first month.
- CPI-linked payments are remeasured when the index changes, but fixed escalations are part of the original liability.
- Short-term and low-value exemptions are policy elections. Apply them consistently and disclose them.
- A renewal option that is not reasonably certain still affects the useful life and impairment analysis.
- Restoration obligations can be a lease component or a separate provision. Do not double count.
- Sale-leaseback accounting has separate sale and leaseback steps and is easy to get wrong.
- Sublease income and head lease expense are presented separately; do not net them without checking the framework.
- Deferred tax effects differ between ASC 842 and IFRS 16.
- A lease modification can create a new separate contract. Test that before remeasuring the old one.
- FX-denominated leases need translation of the liability and ROU asset under the applicable framework.
- Journal entries can balance while the disclosure note is wrong. Reconcile both.

## Output contract

```json
{
  "lease_id": "LSE-2026-014",
  "framework": "ASC 842",
  "classification": "operating",
  "commencement_date": "2026-01-01",
  "term_months": 60,
  "discount_rate": 0.0575,
  "initial_liability": 512340.22,
  "initial_rou_asset": 527340.22,
  "schedule": [
    {"period": "2026-01", "payment": 9800.00, "interest": 2454.72, "principal": 7345.28, "ending_liability": 504994.94}
  ],
  "disclosures": {
    "weighted_average_term_months": 60,
    "weighted_average_discount_rate": 0.0575,
    "undiscounted_payments": 588000.00
  },
  "checks": {"liability_roll": "pass", "rou_roll": "pass", "cash_tie": "pass"}
}
```

## Checklist

- [ ] Contract and amendments collected.
- [ ] Lease and non-lease components separated.
- [ ] Lease term assessed, including options.
- [ ] Discount rate sourced and documented.
- [ ] Classification tests applied and evidenced.
- [ ] Initial liability and ROU asset calculated.
- [ ] Amortization schedule ties to the ledger.
- [ ] Journal entries recorded.
- [ ] Remeasurement triggers monitored.
- [ ] Disclosures and maturity table reconciled.
- [ ] Policy elections applied consistently.

## Related skills

- `automated-ledger-reconciliation` for tying lease entries to the GL.
- `three-statement-model-reconciliation` for balance sheet and cash flow articulation.
- `deterministic-financial-modeling` for lease-inclusive projections.
- `contract-clause-extraction` for pulling terms from lease documents.
