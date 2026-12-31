# CampusBazaar — public changelog

This portfolio changelog records meaningful changes to the application and its engineering documentation. It is not a mirror of the private production source.

## In development — notification and communication reliability

- Consolidation of email delivery paths and notification reliability improvements.
- Exploration of opt-in WhatsApp assistance and delivery monitoring.
- Existing personalized referral links and user communication preferences remain part of the design.

These items are work in progress. Production availability, provider activation and end-to-end delivery are not claimed until verified.

## 31 December 2026 — Assistant and portfolio showcase

- Context-aware marketplace assistance, product discovery, budget follow-ups, multilingual text and optional browser voice.
- Responsive interface and simulated voice checks documented in the [release verification summary](docs/verification.md).
- Public engineering showcase established separately from the private production application.

## Earlier iterations

- Campus marketplace with searchable listings, seller management and buyer–seller communication.
- Direct UPI checkout, reusable seller QR onboarding and screenshot-assisted payment evidence.
- Offers, pickup coordination and protected order history.

See the [development journey](docs/development-journey.md) for the broader project history.

## Publication policy

For each meaningful application change, update the public showcase alongside the private development work:

1. Record the user-facing improvement, its engineering purpose, and its status (in development, verified, or live).
2. Update relevant architecture, workflow or verification documentation, with factual test results and limitations.
3. Publish a focused documentation commit on the public repository. Mark a feature live only after production verification.
4. Keep production code, environment variables, credentials, personal data, private payment records and internal security details out of this repository. Do not copy private commits or automated deployment artifacts here.
5. Avoid empty commits, cosmetic churn and fabricated activity. Each public commit should document real work.

The live application remains the authoritative demonstration: https://vssut-campusbazar.vercel.app/
