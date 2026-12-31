# Invoice Trust Copilot

An AI copilot prototype that helps a finance manager review vendor invoices and verify before paying.

**Live prototype:** https://invoice-trust-compass.lovable.app

## Documents
- [User research](01_user_research.md)
- [Competitive teardown](02_competitive_teardown.md)
- [PRD and strategy](03_prd_and_strategy.md)
- [Metrics and experiment](05_metrics_and_experiment.md)

## Known issues
- All data is mocked and resets on reload.
- Brightline's explanation mentions the $1,500 surcharge but omits that freight is $135 below the PO, so it doesn't fully explain the $1,365 gap.
- The confirmation before approving an invoice above $1,000 does not repeat the vendor and amount.
- Overriding the $8,940 invoice needs only a typed reason, with no second check.
- ₹ values use a fixed demo rate of ₹93.75 per $1.
