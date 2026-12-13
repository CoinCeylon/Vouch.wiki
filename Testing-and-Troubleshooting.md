# Verify your integration

**Windows setup** · [Windows 11 with WSL2](https://github.com/CoinCeylon/Vouch/wiki/Windows-WSL2)

Run from the root after `npm ci`. For database-backed checks set `DATABASE_URL` and `ISSUER_DATABASE_URL` to two distinct **disposable** PostgreSQL databases as in [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing). Use fresh databases between suites to avoid prior OTPs and rate limits.

```bash
npm run build
npm run test:p6
npm run test:contact
```

The P6 suite tests credentials, wallet, relay, issuer and SSO behavior. Some tests skip when database URLs are missing. The contact suite includes overlapping tests. Check both failures and skipped counts.

For the [browser test](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/test/browser.mjs) stop the local demo, keep its configuration and database variables, then run `npm run test:contact:browser`. Set `CHROMIUM_PATH` to the browser executable if needed. Expect email and SMS success, fresh consent, ordinary login without a contact grant and rejection of a token missing its requested claim. This test uses fixture proofs.

| Symptom | First check |
|---|---|
| Discovery fails or app never starts | Check ports 3000–3005. Stop the other demo before changing launchers. Check the provider origin against discovery metadata. |
| Callback fails | Compare registered and actual URL, cookie binding, state, expiry and whether the callback already ran. Start again rather than replaying it. |
| User declines | Keep the protected feature locked and offer a new attempt. |
| Issuer returns 403 | Check the configured wallet origin including port. |
| Code rejected | Use six digits and the newest challenge ID. Check expiry and attempts. |
| Domain denied | Check the exact allowlist including subdomains. Verify the domain issuer profile. |
| Rate limited | Wait for the 15-minute window. |
| Receipt stays pending | Check Preprod network, contract, channel, reader access and finality. Never manually set the verified flag. |
| Contract assets missing | Compile the claim contract and rerun stack preflight. |

### Preprod smoke check

Run `npm run stack:preflight` before startup and `npm run stack:check` after startup. Complete one test verification in the browser. Check for a finalized receipt and the matching verification in the relying app. Confirm the app receives no contact destination. See [privacy boundaries](https://github.com/CoinCeylon/Vouch/wiki/Architecture-and-Privacy).
