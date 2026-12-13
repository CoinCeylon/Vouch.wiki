# Server SDK reference

[TypeScript source](https://github.com/CoinCeylon/Vouch/blob/main/packages/sdk/src/index.ts) · [Express example](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Tutorial)

`await createVouchClient(options)` discovers the provider. Supply URL objects for `issuer`, `redirectUri` and `postLogoutRedirectUri`, strings for `clientId` and `clientSecret`, and a `transactions` store. `allowLoopbackHttp` defaults to false. Enable it only on the local HTTP demo.

| Method | Inputs | Output |
|---|---|---|
| `beginSignIn` | Required nonempty `browserBinding`, optional `forceReauth` and `verification` | Promise of authorization URL |
| `completeSignIn` | Registered callback URL object with response query and matching `browserBinding` | Promise of `SignInResult` |
| `logout` | Server-held `logoutHint` | Provider logout URL |

| Requested verification | Required signed claim | Returned verification |
|---|---|---|
| omitted | No contact claim required | absent |
| `email` | `verified_email_control` | `email` |
| `sms` | `verified_phone_control` | `sms` |
| `email_domain` | `verified_email_domain` | `email_domain` |

For a requested check, missing or false fails the callback. The SDK returns `issuer`, `subject`, `authenticatedAt` (Unix seconds), `logoutHint` (sensitive ID token) and optional `verification`. Use `forceReauth: true` for a fresh passkey assertion.

### TransactionStore

```ts
import type { LoginTransaction, TransactionStore } from '@vouch/sdk'
type Pending = LoginTransaction
// save(state, browserBinding, transaction) returns Promise<void>
// take(state, browserBinding) returns Promise<Pending | undefined>
```

Store the verifier, nonce, reauthentication flag, optional verification and `expiresAt` in **milliseconds**. The SDK sets five minutes for ordinary sign-in or fifteen minutes for verification. Implement an atomic take matching both state and binding. A mismatched binding must leave the real transaction intact. These lifetimes are separate from OTP and proof deadlines.

### Handling errors

Catch `VouchError.code`. For `access_denied`, let the user return without granting access. For `invalid_callback`, discard the attempt and start a new sign-in. For `provider_unavailable`, offer a retry. Handle startup configuration and discovery failures separately. Never grant a requested benefit on an error.
