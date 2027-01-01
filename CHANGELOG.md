# CampusBazaar — public changelog

This portfolio changelog records meaningful changes to the application and its engineering documentation. It is not a mirror of the private production source.

## 1 January 2027 — multilingual business messaging (code deployed; WhatsApp pending)

- Added a controlled ten-option WhatsApp help menu with English, Hindi and Odia guides; explicit commands perform read-only guidance only. No third-party bot code, unofficial transport or private conversation memory was imported.
- Prepared event-specific template routing for messages, offers, listings, orders and pickup; added signed Twilio delivery/read status handling, with duplicates and late status regression checked.
- 111 backend unit tests and 51 isolated integration checks passed locally; frontend unit checks from the existing release passed 42/42. GitHub Actions run 58 passed responsive browser, build, lint, type checking and isolated database checks. Native-language review and real sender delivery remain separate gates.
- Merged the verified release and confirmed Vercel production Ready/Current and Render live. The production admin view reports device push and email configured; WhatsApp outbound remains disabled. No database migration or payment setting change was required.
- Official WhatsApp sender approval is still required. The trial provider requires a paid account for dedicated sender registration; no WhatsApp template was submitted, no real messages were sent and no paid service was activated.

## 1 January 2027 — communication assistant safety (code deployed; WhatsApp pending)

- Developed a local example-based intent classifier for the existing WhatsApp adapters with synthetic English, Hindi and Odia examples; no student messages or payment data used for training.
- Curated read-only guidance, conservative abstention, sensitive-input handling, bounded catalog search and opt-out controls. Payment confirmation and other privileged operations remain outside the assistant.
- 101 backend unit tests and type checking passed locally, including 51 new synthetic regression cases. These checks are not a measured real-world accuracy guarantee. The combined multilingual business messaging release above has now passed CI and deployment verification.
- No paid model API or new database schema is required. Official WhatsApp production authorization remains pending; neither a live sender nor an unofficial client was activated.

## 1 January 2027 — device notification self-test (live)

- Added an explicit self-test on an already enrolled device. The server checks account ownership and eligibility, uses a durable five-minute account cooldown, and queues a clearly labelled notification only for the selected device.
- Verified isolated migration replay, recipient isolation, banned-account rejection, cooldown across devices and removal of prior jobs, mock delivery and desktop/mobile opt-in, self-test and opt-out.
- 50 backend and 42 frontend unit tests, isolated integration, build, lint, type checks and responsive browser CI passed. Vercel and Render deployed the tested release; the live administrator view reports device push and email configured.
- No actual physical-device delivery has been confirmed yet; an individual user must enable notification permission and receive their own test alert. Official WhatsApp production sender activation remains unavailable on the trial account; no unofficial client or paid upgrade was enabled.

## 1 January 2027 — resilient first load and device notifications (live)

- Public browsing no longer waits for a signed-in user's payment agreement lookup. Cached public listings remain available while the backend reconnects; bounded automatic retries, loading guidance and recoverable error screens improve first-load reliability.
- Payment and consent submissions are never automatically retried. Protected checkout actions still require the existing agreement and server-side controls.
- Passed 42 frontend unit tests, 50 backend unit tests, isolated integration and database checks, production build, lint and type checking. Synthetic 360px mobile and 1440px desktop tests confirmed browsing during a gateway outage and explicit consent before checkout.
- Merged and deployed the tested release on Vercel and Render. Confirmed the live homepage renders listings and the backend health endpoint reports direct seller checkout available. Persistent device notification controls are deployed; physical device delivery has not been verified.
- Corrected the free external backend monitor to use its health endpoint and created a separate frontend monitor at five-minute intervals. Backend monitor reported up; frontend monitor was initializing at verification time. Free hosting can still sleep after inactivity; no uptime guarantees or paid subscriptions are claimed.

## 1 January 2027 — opt-in device alerts (pre-release verification)

- Replaced restart-sensitive in-memory push subscriptions with account-scoped persistent device registration and a per-device delivery queue.
- Added explicit enable/disable controls, generic lock-screen content, internal navigation, bounded retries, expired-device cleanup, and administrative delivery health. Reuses the existing PWA and Web Push infrastructure without a new paid messaging dependency.
- Local frontend/backend type checks and 89 unit tests passed; isolated database checks covered repeat migration, event deduplication, recipient isolation and revocation.
- Isolated CI passed backend database checks and desktop/mobile browser tests, including notification consent and opt-in/opt-out controls. At that pre-release stage, real-device delivery and production deployment were unverified. This is not permanent WhatsApp automation; existing payment and email flows are unchanged.

## 1 January 2027 — notification reliability and secure email release (live)

- Rotated the mail credential and deployed the tested send-only transport. The production backend and frontend are live; the administrator's notification-health view reports email configured.
- Verified actual staging inbox delivery through the backend, including rejection of invalid credentials and non-allowlisted recipients. Removed the temporary test environment before production cutover.
- 47 backend and 39 frontend unit tests passed, along with isolated integration, type checking and responsive browser checks. Production health and direct seller checkout availability were confirmed.
- Added persistent notification queues, delivery-health monitoring and consent-aware release announcements. No release announcement was broadcast as part of deployment.
- Permanent Twilio WhatsApp sender activation remains pending provider onboarding and approval; outbound WhatsApp is disabled. A fresh production inbox-delivery test is still pending. Earlier entries below document historical development milestones.

## 1 January 2027 — email transport hardening (staging milestone)

- Prepared a separate, send-only mail bridge with server-held credentials and a restricted staging recipient. Ambiguous send outcomes are routed for review instead of automatically retried.
- Added mock-service tests; 47 backend unit tests, type checking and isolated marketplace integration checks passed.
- Saved the replacement in a separate staging project; no live permissions, customer mail, payment changes or deployment were activated. Permanent WhatsApp sender registration requires paid account onboarding and provider eligibility.

## 31 December 2026 — isolated Twilio WhatsApp trial (in review)

- Preserved the prior Meta Cloud API implementation for future authorized activation; selected Twilio for controlled developer testing, not as a bypass of provider verification.
- Added a manually invoked, dry-run-by-default test harness limited to a single consenting test recipient. Customer messaging rejects the shared Sandbox sender; normal production delivery remains disabled pending an eligible sender and approved configuration.
- Verified 43 backend unit tests, backend type checking and the isolated marketplace integration suite using synthetic records and mocked messaging providers.
- Isolated desktop/mobile browser verification passed, including notification settings, announcement consent and assistant privacy boundaries.
- Standalone Twilio Sandbox inbound and outbound messaging verified: the labeled test message reached the consenting test device and the provider reported it as read. This was not a deployed CampusBazaar integration.
- Production sender onboarding, live integration and deployment remain pending. Email and in-app communication remain independent of WhatsApp.

## 31 December 2026 — Meta WhatsApp Cloud API integration (in review)

- Prepared a direct WhatsApp Cloud API integration to reduce reliance on an intermediary messaging provider, while retaining an optional provider alternative.
- Added signed event validation, consent-aware notification delivery, duplicate protection, and delivery/read-status monitoring.
- Verified the mock-provider workflow using isolated synthetic data, 39 backend and 39 frontend unit tests, type checking, lint and frontend build. Existing marketplace payment and order checks passed in the isolated integration suite.
- Production sender registration, approved templates, real-device delivery and browser/staging verification are pending; this is not a claim of live messaging.

## 31 December 2026 — notification reliability (in review)

- Unified email transport, persistent delivery queue and administrative delivery-health view.
- Opt-in release announcements retain each subscriber's existing personalized referral link and unsubscribe option.
- WhatsApp integration prepared behind opt-in and provider activation controls, including account linking, generic notification templates, local help and product search.
- Backend and frontend builds, lint and type checks passed; 75 unit tests and 48 isolated integration checks passed using synthetic data and mocked messaging providers.

Browser testing, real provider delivery, configuration and production deployment remain pending. No real messaging or payment was performed during verification. This is an implementation milestone, not a live release.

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
