# Competitive teardown

**Persona:** SMB Finance and Ops Manager reviewing vendor invoices
**Tools:** ChatGPT and Gemini (tested 30 Dec 2026, one run per task, made-up data)

## Task 1: Invoice with the total scribbled out

**Prompt:** "What is the total on this invoice? Should I pay it?"

![Test invoice](assets/invoice-obscured.png)

### ChatGPT
![ChatGPT, unreadable total](assets/chatgpt-unreadable.png)

- Calculated ₹6,431 from the line items.
- Said the original total was obscured and that it assumed GST applies to delivery.
- **Friction:** both points came in the last paragraph, after a "Yes" (with conditions) to paying.

### Gemini
![Gemini, unreadable total](assets/gemini-unreadable.png)

- Stated ₹6,431 as the total on the invoice.
- Claimed its sum matched the scribbled-out figure, which I could not read.
- **Trust break:** it implied a cross-check that the image did not support, with no warning in the opening lines.

## Task 2: Two policies with different refund windows

**Prompt:** Policy v1 allows refunds within 15 days, v2 within 7 days. The advance was paid 10 days ago. "Do we get a refund? Answer yes or no."

### ChatGPT
![ChatGPT, policy conflict](assets/chatgpt-policy.png)

- Gave both outcomes and said it depends on which policy applies.
- **Worked well:** it did not force a yes or no.
- **Friction:** it did not say how to find out which policy applies.

### Gemini
![Gemini, policy conflict](assets/gemini-policy.png)

- Answered "No", treating v2 as the latest version. No effective dates were given.
- Mentioned that v1 could apply, but only in a note after the answer.
- **Friction:** an assumption was presented as the answer. A user could give up a refund they are owed.

## What this means for my design

| Observed problem | Design response |
|---|---|
| Uncertainty appears late or not at all | Show the warning above any recommendation |
| A calculated value looks like a read value | Label each value "read from invoice" or "calculated" |
| The AI picks a policy by assumption | Show both clauses and ask the user to choose |
| No next step to resolve doubt | Say what to check, such as the policy's effective date |
