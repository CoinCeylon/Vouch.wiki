# Local Development & Mock Testing

**Windows setup** · [Windows 11 with WSL2](https://github.com/CoinCeylon/Vouch/wiki/Windows-WSL2)

Use `npm run contact-demo` for real passkey, OpenID Connect and OTP flows with simulated delivery, wallet, signing, proving and receipt checks. No Midnight transaction is submitted. To run the full product, follow [Getting Started](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started). If the Docker stack is running, stop it first with `npm run stack:down`.

You need Node.js 22.12 or newer in the 22.x line, npm, Docker and a Chromium browser with a passkey authenticator. Use a fresh checkout and leave ports 3000–3005 and 55473 free. No chain credentials are needed.

### 1. Prepare two databases

Run in Bash. The password is generated for a disposable loopback-only test database. Keep this terminal open.

```bash
git clone https://github.com/CoinCeylon/Vouch.git
cd Vouch
npm ci
export POSTGRES_PASSWORD="$(openssl rand -hex 24)"
docker run --rm -d --name vouch-walkthrough -e POSTGRES_PASSWORD \
  -e POSTGRES_DB=vouch -p 127.0.0.1:55473:5432 postgres:17
until docker exec vouch-walkthrough pg_isready -h 127.0.0.1 -U postgres -d vouch; do sleep 1; done
docker exec vouch-walkthrough createdb -U postgres vouch_issuer
export DATABASE_URL="postgresql://postgres:$POSTGRES_PASSWORD@127.0.0.1:55473/vouch"
export ISSUER_DATABASE_URL="postgresql://postgres:$POSTGRES_PASSWORD@127.0.0.1:55473/vouch_issuer"
```

### 2. Start the demo

```bash
npm run configure-passkey-demo
export VOUCH_CONFIG="$PWD/.env.vouch.json"
npm run contact-demo
```

Generate the private configuration once. If the file exists, reuse it. Never share it. This launcher builds the SDK and starts both apps, the provider, issuer and simulated wallet.

### 3. Check the outcome

1. Open `http://127.0.0.1:3001`. Choose **Verify email**, enroll or use a passkey, and approve consent.
2. Open the wallet. Enter `reader@example.test`, send the code and retrieve it from the local inbox. Use fictional details only.
3. Submit the code and simulated proof. Return to the sign-in tab and check verification. Expect `verified_email_control: true` and an app-specific subject.
4. Repeat with **Verify phone** and `+12025550142`. Ordinary **Sign in** requests no new verification. A second OpenID Connect client runs at `http://direct.localhost:3002`.

Stop with Ctrl+C. Run `docker stop vouch-walkthrough` to discard these disposable databases. Use [troubleshooting](https://github.com/CoinCeylon/Vouch/wiki/Testing-and-Troubleshooting) for failures.

### Moving to Midnight Preprod

Follow [Getting Started](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started) for a real proof. The stack uses different origins and credentials. Stop the local demo first. See the [demo launchers](https://github.com/CoinCeylon/Vouch/blob/main/apps/demo/README.md).
