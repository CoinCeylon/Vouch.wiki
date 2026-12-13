# Integration recipes

Run JavaScript as ES modules from the built workspace. The [complete relying party](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Tutorial) shows the HTTP routes. These fragments use its client and server-generated browser binding.

### Request one check

```js
export function start(client, browserBinding, check) {
  const options = { browserBinding }
  switch (check) {
    case 'login': break
    case 'fresh-login': options.forceReauth = true; break
    case 'mailbox': options.verification = 'email'; break
    case 'phone': options.verification = 'sms'; break
    case 'eligible': options.verification = 'email_domain'; break
    default: throw new Error('Unsupported check')
  }
  return client.beginSignIn(options)
}
```

Return the resulting URL as a redirect. Use the expected check for the protected action on the server. Changing the request from phone to email also requires changing the callback and access checks in the tutorial.

```js
export async function eligible(client, callbackUrl, browserBinding) {
  const result = await client.completeSignIn({ callbackUrl, browserBinding })
  if (result.verification !== 'email_domain') throw new Error('Eligibility required')
  return { provider: result.issuer, account: result.subject }
}
```

The app learns eligibility under the configured policy. It does not receive the email address.

### Verify a credential against the deployment key

```js
import { decodeCredential, verifyCredential } from '@vouch/credential'

export function checkSignature(json, pinnedKey, channel) {
  const credential = decodeCredential(json)
  if (credential.channel !== channel || !verifyCredential(credential, pinnedKey))
    throw new Error('Unexpected credential')
  return credential
}
```

Obtain `pinnedKey` from trusted deployment configuration. Signature validation alone does not check wallet ownership, expiry or prior use. Those checks belong to the proof flow.

### Connect an issuer

Use the [delivery adapter example](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Tutorial) to inject your own transport. The [HTTP examples](https://github.com/CoinCeylon/Vouch/wiki/Issuer-API) exercise both endpoints. The [domain policy implementation](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/src/domain-issuer.js) shows the separate email-only route.
