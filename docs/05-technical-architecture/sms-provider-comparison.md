# SMS provider comparison for login codes (OPEN-14)

**Status:** draft for the founder, 9 December 2026. **Decision needed before R1-06** (OTP login). Does not block R1-01 to R1-05.

**Honest limit of this note:** a web search found provider descriptions and third-party blogs, but **no current official price list from any shortlisted provider**. Treat every price below as unverified. The real prices and delivery rates come from the two quotes and the live test in "What to do next".

## What ADOS needs from an SMS provider
- Reliable delivery of a 6-digit code within seconds to MTN, Airtel, Glo and 9mobile numbers, including in Northern states (R1-06 needs this for login; later releases send order links, D-25).
- A **transactional (OTP) route** that is not stopped by the Do Not Disturb (DND) registry. Promotional routes skip DND-registered numbers, so a login code could silently fail.
- A registered **sender ID** (the name that shows on the phone), because unregistered sender IDs are blocked or replaced by operators.
- A simple HTTP API, delivery reports, a prepaid wallet in naira or a small dollar top-up, and no long contract.
- Replaceable: R1-06 puts the provider behind an adapter, so a wrong choice costs days, not a rewrite.

## Shortlist

| Provider | What we found | Strengths | Concerns |
|---|---|---|---|
| **Termii** (Nigerian) | Official docs show a send API with a `channel` option including `dnd` for DND-registered numbers. Prepaid wallet, pay as you go. Sender ID is approved by Termii (11 characters, letters and numbers). | Built for Nigeria; DND route is explicit; local support and naira billing likely. | No public naira rates found. Sender ID approval time not stated by Termii. |
| **Africa's Talking** (pan-African) | Described by a third party as having strong Nigerian routes. No Nigeria rate card found. | Good developer tools; also offers voice and USSD for later. | Nigeria price and sender ID rules unconfirmed. |
| **Infobip** | A competitor blog quotes about $0.30 to $0.40 per SMS (unverified). | Enterprise reliability and delivery reports. | Likely the most expensive and aimed at large companies. Probably overkill. |
| **Twilio** | Official page shows about $0.39 per message segment to Nigeria, with discounts on request. | Best documentation, very reliable platform. | Far above local rates. A third-party guide puts local Nigerian SMS at about ₦6 each (February 2025), so Twilio may cost many times more at ADOS's volume. |
| Plivo, Vonage, others | Global providers with Nigeria coverage. | Familiar APIs. | Same cost and local-route concerns as Twilio; no advantage found. |

## Recommendation
**Shortlist Termii and Africa's Talking.** Ask each for a Nigeria quote, and run the same live test on both (below). Pick the one that delivers more codes within 30 seconds at a sensible price. Start with Termii as the default if the test is close, because it is Nigerian-built with an explicit DND route. Rule out Twilio and Infobip on cost unless both shortlisted providers fail the test.

## The schedule risk that matters more than price: the sender ID
Nigerian operators block messages without an approved sender ID. A BulkGate guide says a transactional sender ID needs NCC approval, a **CAC company registration certificate**, and letters from the four operators; third-party sources give **10 days to 3 weeks**, renewed yearly. This is the likely slowest step before real users can log in.

**Confirmed by the founder (9 Dec 2026): AgroSphere Tech is registered with the CAC**, so company registration does not block the application. **Sender ID name: ADOS** (4 characters, within the 11-character limit). **Authorised signatory: the founder, who is CEO of AgroSphere Tech.** The provider submits the application once chosen. Until the sender ID is approved, use the provider's shared transactional route for development and the pilot's first tests, and confirm with each provider that this works for real numbers.

## What to do next (about half a day, no cost beyond a small top-up)
1. Ask Termii and Africa's Talking for: price per SMS on the OTP and DND routes, sender ID steps and time, and whether a shared route is allowed before approval.
2. Create test accounts. Send 20 codes each to real phones: 5 each on MTN, Airtel, Glo and 9mobile, including two numbers registered on DND, and two phones in Kano if possible. Record delivery time per message.
3. Choose with this rule: at least 95% delivered within 30 seconds, including the DND numbers. Record the result here and close OPEN-14 as a new decision.

## Sources
- [Termii](https://www.termii.com/) and [Termii pricing profile (third party)](https://apis.io/plans/termii/termii-plans-pricing/)
- [Twilio Nigeria SMS pricing](https://www.twilio.com/en-us/sms/pricing/ng) and [Twilio Nigeria guidelines](https://www.twilio.com/en-us/guidelines/ng/sms)
- [BulkGate: sender ID registration for Nigeria](https://help.bulkgate.com/docs/en/text-sender-registration-nigeria.html)
- [Telerivet: Nigeria sender ID and DND](https://www.telerivet.com/blog/nigeria-sms-sender-id-dnd-compliance)
- [Plivo Nigeria coverage](https://www.plivo.com/sms/coverage/ng/)
- [Sent.dm Nigeria SMS pricing guide](https://www.sent.dm/resources/sms-pricing/nigeria-sms-pricing)
- [Message Central: SMS providers in Nigeria](https://www.messagecentral.com/en-in/blog/sms-providers-in-nigeria)
