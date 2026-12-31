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
A survey of 18 people ([user research](01_user_research.md)) found several who want sources or verification before trusting AI. See also the [competitive teardown](02_competitive_teardown.md). The finance-manager segment is still a hypothesis, since no respondent identified as one.

## AI failure matrix
This is the intended design. Not all of it is in the prototype yet.

| Situation | UX pattern | Microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| Invoice half unreadable | Warning at top, approval blocked | "We can't read the total. Check the original and enter the amount." | Manual entry | Corrected value |
| Two policy versions conflict | Both shown side by side | "These policies disagree. Choose which one applies." | Hold for policy owner | Version chosen |
| User overrides the AI | Reason box before confirming | "You're overriding the recommendation. Why?" | Keep both decisions in audit log | Override rate and reason |
| Paying above $1,000 | Second confirmation | "Pay [amount] to [vendor]? This can't be undone." | Cancel and keep on hold | Cancellations and later errors |
