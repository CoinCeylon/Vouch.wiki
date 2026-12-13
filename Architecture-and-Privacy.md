# Privacy boundaries

Vouch separates the contact check from app sign-in. The following describes the intended flow with cooperating software and services that keep their records separate.

| Component | Information it handles |
|---|---|
| Relying party | Its own pairwise subject, sign-in metadata and requested verification result |
| Vouch SSO | Passkey account, client, requested check and expected receipt |
| OTP issuer | Destination, code challenge, holder commitment and signed credential |
| Browser wallet | User input, handoff, one-time secret and credential |
| Hosted relay | One claim's secret, credential and receipt while proving |
| Midnight | Public receipt, channel and used mark, plus public transaction metadata |

### Two ways to prove

**Hosted relay.** The relay sponsors the transaction and builds the proof. The user needs no wallet extension. If SSO, relay and issuer pool their observations they could correlate an account with its phone number through the receipt and credential. Operators may run more than one component.

**Local Lace.** With Lace and a proof server on the user's machine the secret stays local. This removes the relay's view of proof inputs. It still requires trust in the browser, issuer and sign-in provider. Timing, network metadata or compromised clients may reveal additional information.

The app receives an ID specific to its client. Different IDs reduce direct matching across apps. They do not guarantee anonymity. Avoid collecting contact details independently or logging codes, tokens, callback queries and secrets.

### Verify the deployment

Use `npm run stack:check` on a running Preprod demo stack to check the configured network and secret separation. See [deployment boundaries](https://github.com/CoinCeylon/Vouch/blob/main/docs/separation.md) and [the hosted submission code](https://github.com/CoinCeylon/Vouch/blob/main/packages/wallet/src/chain-hosted.js). These checks cannot establish that independent operators will never share information.
