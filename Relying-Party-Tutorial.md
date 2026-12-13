# Add verified RSVPs to an Express app

Complete [client registration](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Onboarding) for `reading-club`. Start the stack and build the workspace. Save the following as `reading-club.mjs` at the repository root. It uses the workspace's Express 5 and built SDK. Run `node reading-club.mjs` and open `http://localhost:3010`.

This loopback example runs one process. A restart forgets sessions. A new login replaces the browser's pending login. For multiple workers use shared storage with an atomic conditional delete and expiry.

```js
import express from 'express'
import { randomBytes } from 'node:crypto'
import { readFile } from 'node:fs/promises'
import { homedir } from 'node:os'
import { join } from 'node:path'
import { createVouchClient, VouchError } from '@vouch/sdk'

const dir = process.env.VOUCH_P6_DIR || join(homedir(), '.config/vouch/p6')
const origin = 'http://localhost:3010'
const callback = new URL('/callback', origin)
const pending = new Map()
const sessions = new Map()
const opaque = () => randomBytes(32).toString('base64url')
const cookies = { httpOnly: true, sameSite: 'lax', path: '/' }
const sessionId = req => req.headers.cookie?.match(/(?:^|; *)club_id=([\w-]{43})(?:;|$)/)?.[1]
setInterval(() => {
  for (const store of [pending, sessions])
    for (const [key, row] of store)
      if (row.expiresAt <= Date.now()) store.delete(key)
}, 60000).unref()

const client = await createVouchClient({
  issuer: new URL('http://sso.localhost:3000'),
  clientId: 'reading-club',
  clientSecret: (await readFile(join(dir, 'reading-club-client-secret'), 'utf8')).trim(),
  redirectUri: callback,
  postLogoutRedirectUri: new URL('/signed-out', origin),
  allowLoopbackHttp: true,
  transactions: {
    async save(state, binding, tx) { pending.set(state, { binding, ...tx }) },
    async take(state, binding) {
      const row = pending.get(state)
      if (!row || row.binding !== binding) return
      pending.delete(state)
      return row
    }
  }
})

const app = express()
app.use((req, res, next) => {
  res.set({ 'Cache-Control': 'no-store', 'Referrer-Policy': 'no-referrer' })
  if (req.get('host') !== 'localhost:3010') return res.sendStatus(400)
  if (req.method === 'POST' && req.get('origin') !== origin) return res.sendStatus(403)
  next()
})
app.get('/', (req, res) => {
  const row = sessions.get(sessionId(req))
  if (row && row.expiresAt > Date.now() && row.verification === 'sms') {
    return res.send('RSVP unlocked<form method="post" action="/logout"><button>Sign out</button></form>')
  }
  res.send('<form method="post" action="/login"><button>Verify phone</button></form>')
})
app.post('/login', async (req, res) => {
  const browserBinding = opaque()
  const url = await client.beginSignIn({ browserBinding, verification: 'sms' })
  res.cookie('club_pending', browserBinding, { ...cookies, maxAge: 900000 })
  res.redirect(303, url.href)
})
app.get('/callback', async (req, res) => {
  const browserBinding = req.headers.cookie?.match(/(?:^|; *)club_pending=([\w-]{43})(?:;|$)/)?.[1]
  if (!browserBinding) return res.sendStatus(400)
  const callbackUrl = new URL(callback)
  callbackUrl.search = new URL(req.originalUrl, origin).search
  const result = await client.completeSignIn({ callbackUrl, browserBinding })
  if (result.verification !== 'sms') return res.sendStatus(403)
  res.clearCookie('club_pending', cookies)
  sessions.delete(sessionId(req))
  const id = opaque()
  sessions.set(id, { ...result, expiresAt: Date.now() + 3600000 })
  res.cookie('club_id', id, { ...cookies, maxAge: 3600000 })
  res.redirect(303, '/')
})
app.post('/logout', (req, res) => {
  const id = sessionId(req)
  const row = sessions.get(id)
  sessions.delete(id)
  res.clearCookie('club_id', cookies)
  res.redirect(303, row ? client.logout({ logoutHint: row.logoutHint }).href : '/signed-out')
})
app.get('/signed-out', (req, res) => res.send('Signed out'))
app.use((error, req, res, next) => {
  if (!(error instanceof VouchError)) return res.sendStatus(500)
  const status = { invalid_callback: 400, access_denied: 403, provider_unavailable: 503 }
  res.status(status[error.code]).send(error.code)
})
app.listen(3010, '127.0.0.1')
```

### Check the behavior

Choose **Verify phone**, authenticate, approve consent and complete the code step. Only a successful SMS callback unlocks the RSVP. Sign out and revisit the home page. Try denying consent on a fresh attempt and check that the RSVP stays locked.

Keep the logout hint and verifier out of logs. This sample uses HTTP cookies for localhost only. Use HTTPS and Secure cookies on a deployed site. See the [workspace app](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/src/relying-app.js) for the SDK and direct OIDC variants.
