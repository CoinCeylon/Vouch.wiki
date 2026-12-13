# Run Vouch on Midnight Preprod

**Windows setup** · [Windows 11 with WSL2](https://github.com/CoinCeylon/Vouch/wiki/Windows-WSL2)

Start the full Docker stack, sign in with a passkey and verify an email using a real zero-knowledge proof on **Midnight Preprod**. Email and SMS delivery are simulated. The issuer signs a real credential and the app receives a verified result only after the matching receipt finalizes.

**No Preprod credentials yet?** Use [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing) to exercise the SDK, passkeys and OTP flow without submitting a proof.

## 1. Check prerequisites

- Node.js 22.12+ in the 22.x line, npm, Git and the Compact 0.37.0 compiler available through the `compact` command.
- Docker Engine running, Docker Compose 2.23+ and at least 20 GB free.
- Chrome with a passkey authenticator. Leave localhost ports 3000, 3001, 3004, 3005, 3006 and 5173 free. Stop any running mock demo first.
- Operator access to the credentials below. The repository does not ship private deployment keys.

## 2. Install and compile

Use a fresh checkout of `main`. Run these commands in Bash.

```bash
git clone https://github.com/CoinCeylon/Vouch.git
cd Vouch
npm ci
(cd contracts && npm ci && npm run compile:s7a)
```

The [contract build](https://github.com/CoinCeylon/Vouch/blob/main/contracts/package.json) produces the proof assets under `contracts/managed/vouch-claim/`. Compilation does not deploy a new contract. This walkthrough uses the configured Preprod deployment.

## 3. Initialize and configure

```bash
npm run stack:init
```

Run once per setup. [Initialization](https://github.com/CoinCeylon/Vouch/blob/main/scripts/stack/init.mjs) creates the local SSO configuration, demo client secret, OTP secret and database passwords under `$HOME/.config/vouch/p6` by default. It preserves existing files. Keep this directory private and outside the checkout.

Set these variables in the shell or a private root `.env` using the P6 section of [the template](https://github.com/CoinCeylon/Vouch/blob/main/.env.example). Exported values override the file. Quote values containing spaces or a hash character. Never commit secrets or use a mainnet wallet.

| Variable | What the operator needs |
|---|---|
| `BLOCKFROST_PROJECT_ID` | A Midnight Preprod project ID |
| `VOUCH_ISSUER_SK_EMAIL` | Email issuer signing scalar in decimal |
| `VOUCH_ISSUER_SK_SMS` | SMS issuer signing scalar in decimal |
| `VOUCH_SPONSOR_SEED` | Hosted mode only. Dedicated Preprod sponsor wallet with registered test DUST |
| `VOUCH_SPONSOR_STATE_PASSWORD` | Hosted mode only. Password protecting the relay wallet snapshot. Reuse it on restart |

The two issuer keys must match the public keys pinned in the deployment. Random replacements will fail verification. For a new issuer, see [Issuer onboarding](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Onboarding). For sponsor setup, see [the relay guide](https://github.com/CoinCeylon/Vouch/blob/main/packages/relay/README.md).

## 4. Start and check the stack

**Default · Hosted proving** uses the relay and its proof server. The browser needs no extension.

```bash
npm run stack:preflight
npm run stack:up
npm run stack:check
```

Resolve any `FIX` messages before proceeding. Startup repeats preflight, builds the containers and waits for health checks. The final command checks the configured isolation, ports and secret mounts. If the relay reports `syncing`, wait for it to become ready at `http://relay.localhost:3006/health` before submitting.

**Alternative · Local Lace** requires Lace on Preprod, test DUST and your own local proof server. Follow [wallet setup](https://github.com/CoinCeylon/Vouch/blob/main/packages/wallet/SETUP.md). Skip the sponsor variables and use this sequence instead. Issuer keys and Blockfrost are still required.

```bash
npm run stack:preflight -- --no-relay
npm run stack:up -- --no-relay
npm run stack:check -- --no-relay
```

Relay and hosted proof-server checks are skipped in this mode.

## 5. Verify an email

1. Open [the demo app](http://localhost:3001) in Chrome. Choose **Verify email**. Register or use a passkey and approve consent.
2. In the wallet, enter `reader@example.test` and choose **Send code**. Use fictional contact details only.
3. Read the six-digit code at [the local inbox](http://inbox.localhost:3005), enter it in the wallet and choose **Submit verification**. Approve the transaction in Lace if using local proving.
4. Wait for confirmation, then return to the app. Look for **Email control verified**. The signed claim is `verified_email_control: true`. The SDK returns `verification: 'email'` and a pairwise subject. The app does not receive the address.
5. For SMS, choose **Verify phone** and use `+12025550142`. Expect `verified_phone_control: true`. Ordinary sign-in requests no new verification.

## 6. Inspect or stop

```bash
npm run stack:logs
```

Check issuer signing, receipt registration and finalization. Stop following logs with Ctrl+C. If startup failed, try `npm run stack:logs -- --all`. For help see [Testing and troubleshooting](https://github.com/CoinCeylon/Vouch/wiki/Testing-and-Troubleshooting).

```bash
npm run stack:down
```

This preserves database volumes and the sponsor snapshot. Use `npm run stack:up` to restart with hosted proving. To integrate your own app, [register a relying party](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Onboarding).
