# Credential and proof reference

[Wire types](https://github.com/CoinCeylon/Vouch/blob/main/packages/credential/src/index.d.ts) · [Contract](https://github.com/CoinCeylon/Vouch/blob/main/contracts/src/vouch-claim.compact) · [Handoff API](https://github.com/CoinCeylon/Vouch/blob/main/SHARED.md)

### CredentialV1

| Field | Encoding and purpose |
|---|---|
| `version` | Numeric 1 |
| `channel` | `email` or `sms`, encoded as 0 or 1 in Compact |
| `serial` | Fresh random Hex32 for this issuance |
| `holderCommitment` | Hex32 derived from a fresh wallet secret |
| `expiresAt` | Integer Unix seconds, valid through the request deadline |
| `issuerPublicKey` | Jubjub point with decimal string coordinates `x` and `y` |
| `signature` | Schnorr signature with point `R` and decimal string scalar `s` |

Hex32 means 64 lowercase hexadecimal characters without a prefix. The credential carries no destination, SSO account or client identifier. Domain eligibility uses the email channel and a distinct pinned issuer and contract.

### From request to receipt

1. SSO creates a time-limited handoff with a nonce. The wallet checks the SSO origin against its allowlist and generates a fresh 32-byte secret.
2. `holderCommitmentOf(secret)` gives the issuer a binding for the OTP request. After verification the issuer signs the version, channel, serial, binding and expiry using the shared credential codec.
3. The wallet registers `receiptOf(secret, nonce)` with SSO before submission. Registration consumes the handoff. The proof checks the credential against the channel's contract-pinned key, wallet binding, channel and deadline.
4. The contract rejects a repeated `nullifierOf(serial, secret)`. On success it records that used mark and the receipt with its channel. The nullifier prevents credential replay. It does not enforce one action per human.
5. SSO waits for the matching finalized receipt on the selected Preprod contract. An unavailable reader or pending receipt cannot release the claim.

Use the package helpers for these domain-separated hashes. A JSON hash of the same fields will not reproduce the circuit. See [code samples](https://github.com/CoinCeylon/Vouch/wiki/Code-Samples).
