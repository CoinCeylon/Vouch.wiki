# Become a credential issuer

The issuer checks the destination and signs a short-lived credential. It does not receive the SSO account or the relying party's client secret. For a local example without deployment keys, use [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing).

### Agree on trust before sending codes

1. Decide whether you handle ordinary email and SMS, or email eligibility under a domain policy. The prototype has two configured routes, `contact-otp` and `domain-policy`. Arbitrary third-party registration is not self-service.
2. Prepare an issuer-only PostgreSQL database, service origin, wallet origin, OTP secret and delivery adapter. Arrange key provisioning with the deployment operator. See the [contract tooling](https://github.com/CoinCeylon/Vouch/blob/main/contracts/README.md) for deployment. Keep private scalars in protected files outside the checkout. Share only public coordinates.
3. The operator must pin the correct public key for each channel at deployment. A new private key cannot sign for a contract pinned to another key. Coordinate replacement deployments and update all consumers together. Never use fixture keys for a trusted deployment.

### Run the existing Preprod stack

Follow [Getting Started](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started) for prerequisites, contract compilation, issuer key configuration, Docker startup and verification. Confirm the standard email and phone routes work before adding another issuer.

### Add the independent domain issuer

Follow the [second issuer walkthrough](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/README.md#two-independent-issuers-on-preprod). Mount its own key, OTP secret and database password. Set `ISSUER_ALLOWED_EMAIL_DOMAINS` to the exact domains, including any allowed subdomains. Use `npm run lace:domain` from `contracts` before starting the stack because both use port 5173. Verify the deployed key. Configure `VOUCH_DOMAIN_ISSUER_PROFILE` with the issuer and inbox origins, contract address and public key, then restart the stack.

Test both an allowed and a disallowed domain. An ordinary email verification cannot satisfy the domain policy. Next, [wire the issuer service](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Tutorial).
