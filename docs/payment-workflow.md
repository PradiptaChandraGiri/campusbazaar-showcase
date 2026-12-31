# Direct seller payment workflow

CampusBazaar's direct seller payment experience is designed around clear instructions, reliable evidence and a distinct confirmation step.

```mermaid
flowchart TD
    A[Seller enters UPI ID or uploads reusable QR] --> B[Review detected payment details]
    B --> C[Buyer reviews order and recipient]
    C --> D[Pay using an eligible external UPI app]
    D --> E[Submit receipt or bank reference]
    E --> F[Seller checks actual bank credit]
    F --> G{Payment confirmed?}
    G -->|Yes| H[Coordinate campus pickup]
    G -->|No or uncertain| I[Review or resolve discrepancy]
    H --> J[Buyer confirms receipt after inspection]
```

## QR and receipt assistance

A seller may enter a UPI ID or upload a clear payment QR screenshot. QR recognition assists with extracting the payment address and isolating the code. Checkout provides relevant recipient details and a manual fallback when app compatibility differs. Screenshot-assisted reference extraction reduces repeated typing but is not proof of a bank transfer.

## Important limitations

- Merchant eligibility is determined by the payment provider and account, not by QR generation.
- A payment app may reject a particular account or QR.
- CampusBazaar does not hold funds or provide escrow for direct seller payments.
- The seller must confirm actual bank credit; screenshots and references can be incorrect or fabricated.
- Real payments are not executed during automated tests.

This document is a user-level overview. Full payment implementation and operational controls are private.
