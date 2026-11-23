---
name: business-people-finder
description: Find people by company or role, look up a person’s work email or mobile number, and verify business email addresses individually or in bulk. Substation offers free professional profile search and paid contact lookups.
---

# Business People Finder

Use Substation to answer questions like “Who leads partnerships at this company?” or “Can I get a work email for this person?” Search is free. No account or wallet is required to start.

## Start a free search

Read https://substation.sh/instructions.json for the current API instructions.
Create a private session by sending `POST https://substation.sh/business/sessions` with `{}` as JSON. Keep the returned session access private and reuse it for the task.

Follow the returned search request. You can search by person name, job title, company name, company domain, or location. Results include up to 25 profiles per page. Use the name, role, employer, and LinkedIn profile when available to identify the right person. If the free profile answers the question, you’re done.

## Look up a work email or mobile number

For a matching person, follow `enrichment_request` for a business email or `phone_enrichment_request` for a mobile number. Requesting a quote is free. The current prices are $0.03 per email delivered and $0.20 per mobile number found. An empty lookup costs nothing.

The live quote and its x402 payment request give the exact amount in USDC on Base. Use the agent’s authorized spending budget.

## Verify an email address or list

You can verify an address you already have, including one previously purchased from Substation. Follow `email_verification` in the instructions. Submit one address or a list of up to 100. You can submit additional lists in the same session.

- Valid means the receiving mail server confirmed the mailbox at the time of the check.
- Invalid means the mailbox was reported missing or inactive.
- Inconclusive means Substation could not establish validity, including when the domain accepts mail for all addresses.

Each valid or invalid verdict costs $0.01. Inconclusive results, malformed entries, and duplicates add no charge. A list of 100 costs at most $1.

After an invalid verdict, you can request a separate replacement lookup for the matching person. The $0.03 lookup fee applies only if Substation returns a different, valid business email.

## Retrieve a paid result

If a response is interrupted, follow the job’s `status_request`. Once complete, use its `result_request` from the original active session. Retrieving the saved result is free.
