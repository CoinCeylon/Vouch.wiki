# Register a relying party

For a first run, [use the preconfigured Docker app](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started). For your own server, arrange registration with the SSO operator. The following example assumes you run the [Preprod stack](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started) locally.

### Operator steps

From the root, after stack initialization, register the sample app once.

```bash
npm run stack:register-client -- --id reading-club --name "Reading club" \
  --redirect http://localhost:3010/callback \
  --logout http://localhost:3010/signed-out
npm run stack:up
```

The [registration script](https://github.com/CoinCeylon/Vouch/blob/main/scripts/stack/register-client.mjs) stores the client and generates a secret outside the repository. By default the secret is in `$HOME/.config/vouch/p6/reading-club-client-secret`. With `VOUCH_P6_DIR` use that directory instead. Provide only the client's own secret to its server. Ensure the SSO process restarts and reads the updated configuration.

### App developer checklist

- Use `http://sso.localhost:3000` for this stack. The fixture provider uses `http://localhost:3000` and separate clients. Confirm that the Node host resolves `sso.localhost` to the stack on loopback. If necessary configure a local host mapping to `127.0.0.1` without changing the issuer URL.
- Match the two registered URLs exactly, including host and port. Use HTTPS outside local development. Omit query strings and fragments.
- Keep client secrets, transaction records and tokens on the server. Store local accounts by the pair `(issuer, subject)`.
- Choose one verification per request. Use `email_domain` only when the operator has configured the independent issuer.

Run `npm ci` and `npm run build` from the workspace root. Continue with the [Express example](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Tutorial).
