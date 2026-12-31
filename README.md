# CampusBazaar

**A student marketplace built for campus life.**

[Explore the live application](https://vssut-campusbazar.vercel.app/) · [Architecture](docs/architecture.md) · [Payment workflow](docs/payment-workflow.md) · [Development journey](docs/development-journey.md)

> **Portfolio repository — not the application source.** This is the public engineering showcase of CampusBazaar, maintained by Pradipta Chandra Giri, B.Tech Computer Science and Engineering student at VSSUT, Burla. It contains curated technical documentation and verified project highlights. The complete production application is maintained in a separate private repository. This repository is not a runnable distribution, deployment template, or source-code mirror.

## The problem

Campus buying and selling often starts in messaging groups. Listings can be buried in conversations, prices and availability are hard to compare, and arranging payment and pickup requires repeated communication. CampusBazaar builds on that familiar experience by providing a structured marketplace for students, rather than replacing the social aspects of campus trading.

## What the application offers

| Area | Capabilities |
| --- | --- |
| Marketplace | Browse, search, filter and save student listings |
| Seller Studio | Create and edit listings, manage inventory and view sales |
| Communication | Buyer–seller messaging, offers and pickup coordination |
| Payments | Direct seller UPI, QR-based checkout and manual payment fallback |
| Seller onboarding | Enter a UPI ID or upload a reusable payment QR; QR recognition and cropping |
| Payment evidence | Reference submission and screenshot-assisted extraction, with seller confirmation of actual bank credit |
| Assistance | Context-sensitive guides, product discovery, budget follow-ups, multilingual text and optional browser voice |
| Operations | Administrative workflows, configurable commission policy and controlled data retention |

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| Backend | Node.js, Express, TypeScript |
| Data | PostgreSQL, Prisma |
| QR and OCR | jsQR, QR rendering, Tesseract.js |
| Testing | Node test runner, Playwright-based browser checks, GitHub Actions |
| Hosting | Vercel, Render and Neon |

## Engineering highlights

- Payment instructions are separate from confirmation: a screenshot, submitted reference or successful QR scan alone does not establish payment.
- The assistant combines curated knowledge, local catalog matching and authorized read-only workflows; it is not a custom-trained foundation model.
- Voice is optional, browser-dependent and requires user control over audio processing.
- Staging uses isolated synthetic data before production releases.
- Order and payment history is protected when listing information changes.

## Documentation

- [System architecture](docs/architecture.md)
- [Direct seller payment workflow](docs/payment-workflow.md)
- [Development journey and lessons](docs/development-journey.md)
- [Release verification](docs/verification.md)
- [Public changelog and update policy](CHANGELOG.md)
- [Publication scope and copyright](COPYRIGHT.md)
- [Security reporting](SECURITY.md)

## About the developer

Pradipta Chandra Giri · B.Tech CSE, Veer Surendra Sai University of Technology (VSSUT), Burla, Odisha.

Explore the [live CampusBazaar website](https://vssut-campusbazar.vercel.app/) or visit my [GitHub profile](https://github.com/PradiptaChandraGiri). Feedback on usability, architecture and engineering trade-offs is welcome.

This independent student project is a learning and portfolio initiative; it does not imply university endorsement.
