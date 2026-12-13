# Become a credential issuer

The issuer checks the destination and signs a short-lived credential. It does not receive the SSO account or the relying party's client secret. To try the protocol without deploying a contract, start with [Getting started](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started).

### Agree on trust before sending codes

1. Decide whether you handle ordinary email and SMS, or email eligibility under a domain policy. The prototype has two configured routes, `contact-otp` and `domain-policy`. Arbitrary third-party registration is not self-service.
2. Prepare an issuer-only PostgreSQL database, service origin, wallet origin, OTP secret and delivery adapter. Arrange key provisioning with the deployment operator. See the [contract tooling](https://github.com/CoinCeylon/Vouch/blob/main/contracts/README.md) for deployment. Keep private scalars in protected files outside the checkout. Share only public coordinates.
3. The operator must pin the correct public key for each channel at deployment. A new private key cannot sign for a contract pinned to another key. Coordinate replacement deployments and update all consumers together. Never use fixture keys for a trusted deployment.

### Run the existing Preprod stack

Use Node 22.12+, Docker Compose 2.23+, at least 20 GB free, and Compact 0.37.0. From the repository root, install dependencies and build the proof assets.

```bash
npm ci
(cd contracts && npm ci && npm run compile:s7a)
npm run stack:init
```

Use the P6 section of [the environment template](https://github.com/CoinCeylon/Vouch/blob/main/.env.example) to prepare a private local configuration. The operator supplies `BLOCKFROST_PROJECT_ID` for Preprod and matching `VOUCH_ISSUER_SK_EMAIL` and `VOUCH_ISSUER_SK_SMS`. Hosted proving also requires `VOUCH_SPONSOR_SEED`, `VOUCH_SPONSOR_STATE_PASSWORD` and a funded test wallet. Initialization alone cannot supply those credentials. For local proving use Lace on Preprod with test DUST and a local proof server.

```bash
npm run stack:preflight
npm run stack:up
npm run stack:check
```

For the Lace path append `-- --no-relay` to the preflight and startup commands. Open `http://localhost:3001`. Expect the requested verification only after finalization. The stack simulates message delivery.

### Add the independent domain issuer

Follow the [second issuer walkthrough](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/README.md#two-independent-issuers-on-preprod). Mount its own key, OTP secret and database password. Set `ISSUER_ALLOWED_EMAIL_DOMAINS` to the exact domains, including any allowed subdomains. Use `npm run lace:domain` from `contracts` before starting the stack because both use port 5173. Verify the deployed key. Configure `VOUCH_DOMAIN_ISSUER_PROFILE` with the issuer and inbox origins, contract address and public key, then restart the stack.

Test both an allowed and a disallowed domain. An ordinary email verification cannot satisfy the domain policy. Next, [wire the issuer service](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Tutorial).
