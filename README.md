# Invoice Trust Copilot

An AI copilot prototype that helps a finance manager review vendor invoices and verify before paying.

**Live prototype:** https://invoice-trust-compass.lovable.app

## Documents
- [Competitive teardown](02_competitive_teardown.md)
- [PRD](03_prd.md)
- [Metrics](05_metrics.md)

## Known issues
- All data is mocked and resets on reload.
- Brightline's explanation mentions the $1,500 surcharge but omits that freight is $135 below the PO, so it doesn't fully explain the $1,365 gap.
- The confirmation before approving an invoice above $1,000 does not repeat the vendor and amount.
- Overriding the $8,940 invoice needs only a typed reason, with no second check.
