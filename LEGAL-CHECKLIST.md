# Legal protection checklist — Foundwell site

Prepared December 1, 2026 as analysis for review by a licensed New York attorney. **This is not legal advice.** Jurisdiction assumed: operator based in New York, selling to U.S. customers.

## Already done in this repo

| Risk | What changed |
|---|---|
| Unauthorized practice of law (NY Judiciary Law § 478) and unlicensed tax advice | $299 tier rewritten: the customer makes every decision and submits filings in their own name; no "we prepare your filings" or "tax-strategy plan"; strong not-a-law-firm/CPA disclaimers on the page, the quiz result and in the Terms |
| FTC truth-in-advertising | Removed the unsubstantiated "Most popular" badge and "27-step" claim; hero sample marked "Example result"; quiz result reworded to "Suggested starting point"; "results not guaranteed" |
| NY GBL § 218-a refund-policy posting (now covers online retailers) | Refund policy posted next to the prices, in the Terms, and linked in the footer, with the note that a written copy is available on request |
| CAN-SPAM / consent | Consent wording on both forms, optional unchecked marketing box at checkout, Privacy Policy links, unsubscribe promise |
| CalOPPA (any site collecting data from California residents) | Privacy Policy posted and linked from every page, including Do-Not-Track disclosure |
| NY SHIELD Act | Policy says SSNs are typed by the customer straight into the IRS site and never collected |
| False "check your email" messages | Forms now show success only when the email provider confirms receipt |

## Before launch (blocking)

- [ ] Fill every `[BRACKETED]` item in `terms.html` and `privacy.html` (legal name, address, emails, county, providers, refund days).
- [ ] Have a NY attorney review `terms.html`, `privacy.html` and the $299 service description.
- [ ] Put a valid physical postal address (or a registered PO box) in every marketing email (CAN-SPAM).
- [ ] Do not let anyone give individualized legal advice or select legal forms for customers unless they are a licensed attorney.
- [ ] If anyone helping with sessions gives tax advice for pay, confirm whether they need a credential or PTIN.

## Protect yourself as the owner

- [ ] Run Foundwell through your own LLC (or other entity) so the business, not you personally, signs with customers.
- [ ] Get professional liability (errors & omissions) insurance that covers educational/consulting services.
- [ ] Search the USPTO trademark database and state records before using "Foundwell"; file a trademark if it's clear.
- [ ] Sign the data processing terms of your email provider and Stripe.
- [ ] Turn on two-factor authentication for GitHub, Stripe, the email provider and your domain registrar.

## Recommended next

- [ ] Self-host the fonts and compile Tailwind at build time to stop sending visitor IPs to Google and the Tailwind CDN (then update Privacy Policy section 2).
- [ ] Run a WCAG 2.1 AA accessibility check (New York sees many website-accessibility lawsuits).
- [ ] Add an analytics consent banner only if you add analytics or ad pixels.
