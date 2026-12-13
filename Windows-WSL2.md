# Run Vouch on Windows 11 with WSL2

Use Ubuntu in WSL2 for the repository, Node.js and Docker commands. Open the app in **Chrome on Windows** and use Windows Hello or another passkey authenticator. This guide targets x64 PCs.

| Choose one path | What you need | Windows browser |
|---|---|---|
| [Local walkthrough](#local-walkthrough) | No deployment credentials. Simulated signing and proofs. | http://127.0.0.1:3001 |
| [Midnight Preprod](#midnight-preprod) | Compact, operator credentials and a ready sponsor for hosted proofs | http://localhost:3001 |

Both paths simulate email and SMS delivery. Use fictional contact details. Run one path at a time because they share ports.

## 1. Prepare Windows

Open **PowerShell as Administrator**. For a new installation run the following command, restart when prompted, then launch Ubuntu and create your Linux username and password.

```powershell
wsl --install -d Ubuntu
```

In PowerShell, update WSL and check that Ubuntu shows version **2**.

```powershell
wsl --update
wsl -l -v
```

If the distribution shows version 1, use `wsl --set-version Ubuntu 2` with the exact name from the list. See [Microsoft's installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install).

Install [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Use Linux containers. Under **Settings → General** select **Use the WSL 2 based engine**, then enable Ubuntu in **Resources → WSL Integration** and apply the changes. Use [Docker Desktop's integration](https://docs.docker.com/desktop/features/wsl/) as the engine for this guide. Skip installing a second Docker engine inside Ubuntu.

## 2. Prepare Ubuntu

Run all remaining terminal commands in **Ubuntu Bash** as your regular user. Install Linux Node.js 22.12 or newer in the 22.x line. This example uses [nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```bash
cd ~
sudo apt update
sudo apt install -y git curl ca-certificates openssl build-essential
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22
node -p 'process.platform + " " + process.version'
type -a node npm
docker info --format '{{.OSType}}'
docker compose version
```

Expect Linux Node and npm paths, `linux` from Docker and Compose 2.23 or newer. Resolve failures before continuing. Clone from your [Linux home directory](https://learn.microsoft.com/en-us/windows/wsl/filesystems) to keep permissions and Linux dependencies consistent. Avoid `/mnt/c`. If you already cloned into `~/Vouch`, skip the clone.

```bash
cd ~
git clone https://github.com/CoinCeylon/Vouch.git
cd ~/Vouch
npm ci
node --test scripts/stack/host.test.mjs
```

The six setup tests need no Preprod credentials.

## Local walkthrough

Leave ports 3000–3005 and 55473 available. From `~/Vouch`, keep this terminal open so the database URLs stay available. On a fresh run, start a disposable PostgreSQL container and create two databases.

```bash
export POSTGRES_PASSWORD="$(openssl rand -hex 24)"
docker run --rm -d --name vouch-walkthrough -e POSTGRES_PASSWORD \
  -e POSTGRES_DB=vouch -p 127.0.0.1:55473:5432 postgres:17
```

After Docker starts the container, run the following commands.

```bash
until docker exec vouch-walkthrough pg_isready -h 127.0.0.1 -U postgres -d vouch; do sleep 1; done
docker exec vouch-walkthrough createdb -U postgres vouch_issuer
export DATABASE_URL="postgresql://postgres:$POSTGRES_PASSWORD@127.0.0.1:55473/vouch"
export ISSUER_DATABASE_URL="postgresql://postgres:$POSTGRES_PASSWORD@127.0.0.1:55473/vouch_issuer"
if [ ! -f .env.vouch.json ]; then npm run configure-passkey-demo; fi
export VOUCH_CONFIG="$PWD/.env.vouch.json"
npm run contact-demo
```

Open http://127.0.0.1:3001 in Windows Chrome. Choose **Verify email**, create a passkey, approve consent and open the wallet. Use `reader@example.test`, retrieve the code via the inbox link and submit the simulated proof. Return to sign-in and check for `verified_email_control: true`.

Stop with Ctrl+C. Restart in the same shell with `npm run contact-demo`. When finished, `docker stop vouch-walkthrough` discards both temporary databases. Repeat this section to recreate them. See [local testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing) for regression tests.

## Midnight Preprod

Stop the local walkthrough. Allow at least 20 GB free for the checkout and sufficient space on the Windows drive hosting Docker data. Leave ports 3000, 3001, 3004–3006 and 5173 free. Follow [Midnight's Windows Compact setup](https://docs.midnight.network/guides/windows-compact-setup) to install the Linux devtools inside Ubuntu. Reopen Ubuntu after installation.

```bash
cd ~/Vouch
compact update 0.37.0
compact compile --version
```

Confirm the compiler reports **0.37.0** before building.

```bash
(cd contracts && npm ci && npm run compile:s7a)
npm run stack:init
```

Initialization preserves existing files under `~/.config/vouch/p6`. Keep that directory outside the repository with mode 700. Populate the P6 section of a private root `.env` using `.env.example` and the [operator credentials guide](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started). Supply `BLOCKFROST_PROJECT_ID`, matching `VOUCH_ISSUER_SK_EMAIL` and `VOUCH_ISSUER_SK_SMS`, and for hosted proving a funded Preprod sponsor's `VOUCH_SPONSOR_SEED` and `VOUCH_SPONSOR_STATE_PASSWORD`. Never commit these values. Initialization cannot generate the signing keys for the deployed contract.

```bash
npm run stack:preflight
npm run stack:up
npm run stack:check
```

Resolve any failed checks. Wait for http://relay.localhost:3006/health to report ready. Open http://localhost:3001 in Windows Chrome and choose **Verify phone**. Complete sign-in and consent, open the wallet, choose United States (+1) and enter `2025550142`. Retrieve the code from http://inbox.localhost:3005 and submit verification. After finalization the app should unlock event RSVPs.

Use `npm run stack:logs` for progress. Stop with `npm run stack:down` to preserve volumes. Restart with `npm run stack:up` and repeat `npm run stack:check`.

### Optional automated browser check

Install Linux Chrome or Chromium inside Ubuntu for automation only. The smoke test detects it on PATH or accepts an absolute Linux executable path via `CHROME_PATH`. With a ready relay, `npm run stack:smoke -- --full` submits a **real Preprod claim** and uses sponsor test funds. Append `--sms` to test phone verification. Manual Windows demonstrations need only Windows Chrome.

## Troubleshooting

| Symptom | Action |
|---|---|
| Docker missing or unreachable | Start Docker Desktop and check Ubuntu integration. Reopen Ubuntu and retry `docker info`. If WSL Integration is absent, switch to Linux containers. |
| Windows Node or npm appears first | Run `nvm use 22` in Ubuntu, verify `type -a node npm`, then run `npm ci` in the Linux checkout. |
| Secret directory permissions fail | Use a private Linux directory under your home. Check `VOUCH_P6_DIR` in the shell and private configuration. Preserve existing secrets when moving a setup. |
| Missing proof files | Check the compiler version and repeat the contract build. Preflight requires the generated proof assets. |
| Browser cannot connect | Check port conflicts on Windows and Ubuntu, Docker service health and [WSL localhost forwarding](https://learn.microsoft.com/en-us/windows/wsl/networking). Keep the exact browser origins shown above for passkeys and redirects. Keep ports bound to loopback. |
| Passkey prompt is absent | Configure Windows Hello or a passkey authenticator. Allow wallet pop-ups and use the same Windows Chrome profile throughout the flow. |

See [Testing and Troubleshooting](https://github.com/CoinCeylon/Vouch/wiki/Testing-and-Troubleshooting) for service diagnostics.
