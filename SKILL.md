---
name: business-people-finder
description: Find people by company or role, look up a person’s work email or phone number, and verify business email addresses individually or in bulk. Substation offers free professional profile search and paid contact lookups.
---

# Business People Finder

Use Substation to answer questions like “Who leads partnerships at this company?” or “Can I get a work email for this person?” Search is free. No account or wallet is required to start.

## Start a free search

Read https://substation.sh/instructions.json for the current API instructions.
Create a private session by sending `POST https://substation.sh/business/sessions` with `{}` as JSON. Keep the returned session access private and reuse it for the task.

Public sessions expire at their fixed `expires_at`, 30 days after creation, unless revoked earlier. Using the service, leaving it idle, or closing a chat does not change that deadline.

Follow the returned search request. You can search by person name, job title, company name, company domain, or location. Results include up to 25 profiles per page. Use the name, role, employer, and LinkedIn profile when available to identify the right person. Email availability in a free preview is only a signal. If the free profile answers the question, you’re done.

## Look up a work email or phone number

Verification is included in the $0.03 work email lookup. A separate verification purchase is optional. Read the mailbox status, employer-domain comparison and last verification date when available. The saved verification does not guarantee future delivery or current employment.

For a direct lookup by full name and employer domain, follow `direct_email` in the instructions. Only a valid address matching the requested employer domain is charged. Missing or ambiguous matches are free.

For a business email from a free search session, send the matching person’s `enrichment_request` as an ordinary HTTP POST, without a wallet. A positive profile signal gives a conditional quote. Follow its `payment_request` only within the owner’s budget. The lookup runs after authorization. A valid work email costs $0.03 including verification. If the state is `no_result`, stop. A miss costs $0.00 even after authorization.

For a wallet-directory email lookup, use the job ID from that free quote. An empty request to the directory endpoint only quotes the registration price. A “No email found” outcome ends the lookup. “Already paid” means to GET the private `result_request` from the original quote for free. If the wallet shows a generic error, GET the original `status_request` directly and follow its outcome before retrying.

For a professional phone number, follow `phone_enrichment_request` to obtain a free quote. The current price is $0.20 USD per number returned. Mobile numbers are preferred. A landline, VoIP or other number may be returned. The charge applies even when the line type is uncertain. No number, no charge. Report the line type when available. For US and Canadian numbers, landline_or_mobile means either is possible. The last lookup date does not confirm ownership or reachability.

Public paid services require a wallet. Each lookup or verification needs authorization before the provider check starts. The live quote and its x402 payment request give the exact amount in USDC on Base. Use the agent’s authorized spending budget.

## Verify an email address or list

Use this optional service for a fresh mailbox check of an existing address, including one previously purchased from Substation. Follow `email_verification` in the instructions. Submit one address or a list of up to 100. You can submit additional lists in the same session.

- Valid means the receiving mail server confirmed the mailbox at the time of the check.
- Invalid means the mailbox was reported missing or inactive.
- Inconclusive means Substation could not establish validity, including when the domain accepts mail for all addresses.

Each valid or invalid verdict costs $0.01. Inconclusive results, malformed entries, and duplicates add no charge. A list of 100 costs at most $1.

After an invalid verdict, you can request a separate replacement lookup for the matching person. The $0.03 lookup fee applies only if Substation returns a different, valid business email.

## Retrieve a paid result

If delivery is interrupted, follow the job’s `status_request` before attempting another payment. Save the private `purchase_proof` returned with a confirmed purchase. For an older purchase, use its `result_request` while the session that bought it is active to get the proof. Retrieving a paid result is free and needs no wallet.

From a fresh active session, POST `{"purchase_proof":"<saved proof>"}` to that session’s `/quotes` URL. This retrieves the saved result and original receipt without another lookup or charge. To match a person in a fresh search, you may also include their `candidate_id` and the original `lookup_type` (`email` or `phone`). If the proof is refused or the match fails, stop without paying.

Keep the proof out of URLs, logs and shopper messages. The proof survives ordinary session expiration. Revoking the original access disables it.
