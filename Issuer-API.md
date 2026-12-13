# OTP issuer HTTP reference

[Route implementation](https://github.com/CoinCeylon/Vouch/blob/main/packages/issuer/src/index.js) · [Credential shape](https://github.com/CoinCeylon/Vouch/wiki/Credentials-and-Proofs)

Use JSON and the configured Host. Browser requests must come from the configured wallet origin. The local fixture wallet is `http://wallet.localhost:3003`. The Preprod demo wallet is `http://localhost:5173`. An OPTIONS preflight for either POST returns 204 for an allowed origin.

### POST /v1/challenges

Start the fixture service using [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing) before running these requests. The example commitment is synthetic and usable for the HTTP walkthrough only. Use a wallet-generated commitment for a proof.

```bash
curl --fail-with-body --resolve issuer.localhost:3004:127.0.0.1 \
  -H 'Content-Type: application/json' \
  -H 'Origin: http://wallet.localhost:3003' \
  -d '{"channel":"email","destination":"reader@example.test","holderCommitment":"0101010101010101010101010101010101010101010101010101010101010101"}' \
  http://issuer.localhost:3004/v1/challenges
```

Expect **201** with `{"id":"<opaque-id>","expiresAt":1800000000}`. The timestamp is illustrative, in Unix seconds. Use `email` or `sms`. Phone format is a plus sign followed by 8–15 digits starting with a nonzero digit. The domain issuer accepts only email.

### POST /v1/challenges/{id}/verify

Open `http://inbox.localhost:3005/message/<id>` locally. Replace the ID and sample code below. Preserve leading zeroes by sending a string.

```bash
curl --fail-with-body --resolve issuer.localhost:3004:127.0.0.1 \
  -H 'Content-Type: application/json' \
  -H 'Origin: http://wallet.localhost:3003' \
  -d '{"code":"012345"}' \
  'http://issuer.localhost:3004/v1/challenges/<id>/verify'
```

Expect **200** with a signed credential in the real issuer. The local fixture uses a stand-in signature. The code lasts five minutes with five attempts. The signed credential expires ten minutes after verification.

| Response | Meaning |
|---|---|
| 400 | Invalid host, input, expired, consumed or incorrect code. Challenge creation may return `bad_destination` or `domain_not_allowed`. |
| 403 | Foreign browser origin |
| 429 | Five deliveries per destination or 30 per source IP within 15 minutes reached |
| 503 | Service, delivery or signing failure |

Some errors are plain text. Inspect the status before parsing JSON. `GET /health` checks PostgreSQL and returns 200 or 503 with an `ok` boolean.
