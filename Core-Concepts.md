# What does an app actually learn?

A **relying party** is the website using Vouch. **Vouch SSO** is its OpenID Connect provider. In SDK configuration, `issuer` means this provider's URL. A **credential issuer** is a separate service that verifies control of a destination and signs a credential.

```mermaid
sequenceDiagram
    participant A as App
    participant S as Vouch SSO
    participant W as Browser wallet
    participant I as OTP issuer
    participant M as Midnight Preprod
    A->>S: Request phone verification
    S->>W: After passkey and consent, hand off request
    W->>I: Number and holder commitment
    I-->>W: Signed credential after correct code
    W->>S: Register expected receipt
    W->>M: Submit proof locally or via relay
    S->>M: Check finalized receipt and channel
    S-->>A: Authorization code
    A->>S: Exchange code with PKCE
    S-->>A: ID token with subject and verified claim
```

A passkey authenticates the Vouch account. The one-time code checks access to the phone or mailbox. The proof establishes that a trusted issuer signed a valid credential bound to this wallet. The chain cannot independently check that an SMS was delivered. The issuer is trusted for that fact.

A successful result establishes control at verification time. It gives no guarantee of legal identity, one account per person, or continued ownership. Pairwise subjects allow repeat sign-in within an app. See [privacy boundaries](https://github.com/CoinCeylon/Vouch/wiki/Architecture-and-Privacy).
