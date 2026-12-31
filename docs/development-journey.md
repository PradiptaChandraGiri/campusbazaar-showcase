# Development journey

## From messages to a structured marketplace

The first version grew from a familiar campus habit: students exchange product details and prices in WhatsApp groups. A listing-based website made items easier to browse, but buyers still had to coordinate through external conversations. The next iterations focused on reducing that friction without losing the convenience of direct communication.

| Iteration | Focus |
| --- | --- |
| Initial marketplace | Structured listings and seller contact |
| Experience redesign | Clear navigation, responsive layout and seller management |
| Checkout | Direct UPI instructions, QR handling and payment evidence |
| Marketplace workflows | Messaging, offers, pickup coordination and account notifications |
| Assistance | Contextual help, tutorial recommendations and optional voice features |
| Reliability | Automated browser checks, staging, retention safeguards and release verification |

## Engineering lessons

- An order reference and a QR are not payment confirmation.
- A reusable seller payment address must be handled distinctly from an order's historical payment details.
- Automated OCR can reduce friction but requires human confirmation for financial evidence.
- Marketplace support benefits from predictable local answers and carefully scoped automation.
- Development and production environments should be separated, especially for payment-related tests.

## Next areas for improvement

Real-device voice compatibility checks, accessibility testing, wider UPI-app compatibility evaluation, and continued privacy and security review. These are future improvements, not completed milestones.
