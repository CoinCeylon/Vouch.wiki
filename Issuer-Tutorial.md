# Deliver a code and issue a credential

The [working issuer](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/src/issuer.js) uses a local inbox. For a partner integration keep challenge handling and replace delivery. The factory below is an **adapter example**. Supply your configured mail and SMS clients with asynchronous `send` methods. The [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing) is the runnable alternative without those clients.

```js
import { createIssuer, openIssuerDatabase, startIssuerCleanup } from '@vouch/issuer'
import { issuerKeyFromDecimal, signCredential } from '@vouch/credential'

export async function buildIssuer({ env, mail, sms }) {
  const keys = {
    email: issuerKeyFromDecimal(env.VOUCH_ISSUER_SK_EMAIL),
    sms: issuerKeyFromDecimal(env.VOUCH_ISSUER_SK_SMS)
  }
  if (!/^[0-9a-f]{64}$/i.test(env.ISSUER_OTP_SECRET ?? '')) throw Error('Invalid OTP secret')
  const pool = await openIssuerDatabase(env.ISSUER_DATABASE_URL)
  const cleanup = startIssuerCleanup(pool)
  const app = createIssuer({
    pool,
    origin: env.ISSUER_ORIGIN,
    walletOrigin: env.VOUCH_WALLET_ORIGIN,
    otpSecret: Buffer.from(env.ISSUER_OTP_SECRET, 'hex'),
    async deliver({ channel, destination, code }) {
      const adapter = channel === 'email' ? mail : sms
      await adapter.send({ to: destination, text: 'Your verification code is ' + code })
    },
    signCredential: fields => signCredential(fields, keys[fields.channel])
  })
  return { app, async close() { clearInterval(cleanup); await pool.end() } }
}
```

Supply absolute origins without trailing slashes. `ISSUER_ORIGIN` is an input to this example. The provided Docker launcher defines its own origin. Mount the returned Express app behind the configured host. Stop accepting requests before calling `close()`. Use provider sandbox accounts and synthetic recipients for tests.

### What to implement

- Reject the delivery promise if the provider fails. The issuer removes that challenge and returns 503. Keep the code, destination and request body out of logs.
- The issuer consumes the code atomically. Only then does the callback sign the channel, holder commitment and expiry. The credential contains no destination.
- Use separate signing keys per channel. For the domain route use the [domain launcher](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/src/domain-issuer.js) with a separate database and policy key.

### Acceptance test

Use [the HTTP requests](https://github.com/CoinCeylon/Vouch/wiki/Issuer-API) with a test destination. Check that one correct verification succeeds, replay fails and the credential verifies with your configured public key. A signing failure after consumption requires a new challenge. Confirm the end-to-end claim through the wallet before relying on it.
