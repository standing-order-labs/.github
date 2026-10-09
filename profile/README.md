# Standing Order Labs

**Open-source infrastructure for recurring payments on Stellar.**

We build Soroban smart contracts that let merchants publish subscription plans, let subscribers opt in once, and let anyone trigger each due payment. Funds move straight from subscriber to merchant, and our contracts never hold balances.

## Flagship project

### [standing-order](https://github.com/standing-order-labs/standing-order)

Pull-based recurring payments for any SEP-41 token: subscriptions, memberships, rent and payroll.

- ✅ `v0.1.0` released, with tests and CI
- 🧪 Live on Stellar testnet: [`CC35ZGUDYXYVX3JLP4WK5SS4WTTY45ZLI6V53YY7DFOTJACCK5BTN56D`](https://stellar.expert/explorer/testnet/contract/CC35ZGUDYXYVX3JLP4WK5SS4WTTY45ZLI6V53YY7DFOTJACCK5BTN56D)
- ⚠️ Not audited yet. Please don't use it with real funds

## Get involved

- 🟢 Browse [good first issues](https://github.com/standing-order-labs/standing-order/labels/good%20first%20issue)
- 🗺️ Read the [roadmap](https://github.com/standing-order-labs/standing-order/blob/main/docs/ROADMAP.md) and [architecture](https://github.com/standing-order-labs/standing-order/blob/main/docs/ARCHITECTURE.md)
- 💬 Join the [discussions](https://github.com/standing-order-labs/standing-order/discussions) and tell us what you'd build with recurring payments
- 🔒 Report vulnerabilities privately via our [security policy](https://github.com/standing-order-labs/standing-order/blob/main/SECURITY.md)

## Principles

- **Non-custodial by design.** Users keep control of their funds.
- **Small and auditable.** Minimal contracts, thorough tests, documented security assumptions.
- **Open.** Everything is Apache-2.0 licensed and developed in public.