# Metrics

Baselines are not measured yet. The targets are proposals to test in a pilot.

| Type | Metric | Baseline | Target and window |
|---|---|---|---|
| North Star | Invoices correctly decided with AI help per week | 0 (not launched) | Grows week on week for 4 weeks |
| Activation | New users who reach a first reviewed invoice in under 2 minutes | Not measured | 70% in first session |
| Retention | Activated users who review an invoice in week 4 | Not measured | 40% |
| Guardrail | Wrong approvals found in audit | Manual error rate, to be measured | No higher than manual, weekly |
| Guardrail | Median review time per invoice | Manual time, to be measured | No slower than manual, weekly |

## Ship or kill
Move from "Suggest only" to assisted review only if AI matches verified correct decisions at least 95% of the time over 2 weeks, with no wrong payment above $1,000. Otherwise, keep "Suggest only" and fix the causes.
