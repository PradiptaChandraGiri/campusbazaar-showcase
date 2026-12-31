# System architecture

This simplified diagram explains the major system boundaries. It intentionally omits private deployment settings, database tables, service endpoints and application internals.

```mermaid
flowchart TD
    U[Student browser] --> F[Marketplace frontend]
    F --> B[Authenticated application API]
    B --> D[(Marketplace database)]
    B --> N[Notification delivery]
    F --> A[Contextual help and catalog search]
    A --> B
    F --> P[External UPI app]
    P --> S[Seller bank account]
    B --> V[Order and payment evidence records]
    S -. Seller checks actual credit .-> V
```

## Design decisions

- A responsive frontend supports catalog browsing, seller tools and checkout.
- Server-side authorization protects account, order and administration workflows.
- A relational data store models listings, users and order state.
- Payment occurs in an eligible UPI app; CampusBazaar records evidence and seller confirmation for the direct-payment workflow.
- The support assistant starts with local guidance, adds contextual catalog search and offers optional browser speech features.
- Automated checks and isolated staging precede production rollout.

## Scope

This is a high-level architectural illustration rather than a deployment blueprint. It does not disclose API contracts, authentication configuration, cryptographic details, production credentials or database schemas.
