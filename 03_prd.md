# PRD: Invoice Trust Copilot

## Target user (assumption, not yet validated)
A finance and ops manager at a small business who checks vendor invoices.

## Job to be done
When an invoice arrives, help me decide whether to pay it, and show me what I still need to verify.

## Features
1. **Recommendation with evidence:** approve, hold or reject, with a confidence score and checks.
2. **Override and audit log:** overriding needs a reason, and every decision is recorded.
3. **Uncertainty warnings (planned):** show unreadable or conflicting data at the top and block approval until resolved.

## Cuts
- **Auto-payment:** a wrong payment is hard to reverse.
- **ERP integration:** not needed to test whether users trust the review.
- **Custom model training:** too costly for a first version.
- **Chat assistant:** does not directly help verify an invoice.

## Evidence
See the [competitive teardown](02_competitive_teardown.md).
