# Verify, don't collect.

**Windows setup** · [Windows 11 with WSL2](https://github.com/CoinCeylon/Vouch/wiki/Windows-WSL2)

A book club wants to check that a member controls a phone before accepting an RSVP. With Vouch the club receives an app-specific account ID and a verified result. The number stays out of the club's sign-in response.

**[Get started with Docker on Midnight Preprod](https://github.com/CoinCeylon/Vouch/wiki/Getting-Started)** · [How it works](https://github.com/CoinCeylon/Vouch/wiki/Core-Concepts) · [Source](https://github.com/CoinCeylon/Vouch)

| Choose your role | Start here | Build | Look up |
|---|---|---|---|
| I'm building an app | [Register a client](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Onboarding) | [Express tutorial](https://github.com/CoinCeylon/Vouch/wiki/Relying-Party-Tutorial) | [SDK reference](https://github.com/CoinCeylon/Vouch/wiki/SDK-Reference) |
| I'm becoming an issuer | [Set up trust](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Onboarding) | [Deliver a code and sign](https://github.com/CoinCeylon/Vouch/wiki/Issuer-Tutorial) | [Issuer API](https://github.com/CoinCeylon/Vouch/wiki/Issuer-API) |

### Before integrating

Vouch is a **Midnight Preprod prototype**. All packages are private npm workspaces. Run the examples from a checkout of `main`. The Docker stack uses real testnet proofs with simulated delivery.

**Testing the SDK without Preprod keys?** Follow [Local Development & Mock Testing](https://github.com/CoinCeylon/Vouch/wiki/Local-Development-and-Mock-Testing) for a simulated proof flow.

Read [Architecture and privacy](https://github.com/CoinCeylon/Vouch/wiki/Architecture-and-Privacy) for who sees what, including the hosted relay tradeoff. For implementation details see [Credentials and proofs](https://github.com/CoinCeylon/Vouch/wiki/Credentials-and-Proofs), [Code samples](https://github.com/CoinCeylon/Vouch/wiki/Code-Samples) and [Testing and troubleshooting](https://github.com/CoinCeylon/Vouch/wiki/Testing-and-Troubleshooting).
