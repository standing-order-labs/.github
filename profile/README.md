# Standing Order Labs

**Open-source infrastructure for recurring payments on Stellar.**

We build Soroban smart contracts and tooling that let merchants publish subscription plans, let subscribers opt in once, and let anyone trigger each due payment. Funds move straight from subscriber to merchant. Our contracts never hold balances.

## Flagship project

### [standing-order](https://github.com/standing-order-labs/standing-order)

Pull-based recurring payments for any SEP-41 token: subscriptions, memberships, rent and payroll.

- `subscription-manager` Soroban contract with tests and CI
- Live on Stellar testnet: [`CCBRIU3PTRLFZIE7FH2FNEW4L4TXZUIZZYDIC4WY67NT6ECLVGFOO25I`](https://stellar.expert/explorer/testnet/contract/CCBRIU3PTRLFZIE7FH2FNEW4L4TXZUIZZYDIC4WY67NT6ECLVGFOO25I)
- TypeScript keeper bot in [`apps/keeper`](https://github.com/standing-order-labs/standing-order/tree/main/apps/keeper)
- TypeScript SDK (`packages/sdk`), React hooks (`packages/react`) and a Next.js demo with Freighter (`apps/web`)
- Not audited yet. Please don't use it with real funds

## What makes it different

- **Funds stay in the subscriber's wallet.** Charges are pulled through a bounded token allowance, with no deposit vault and no custody contract.
- **Permissionless keepers.** Anyone can trigger a due charge, and the plan fixes the destination, amount and timing.
- **Small and auditable.** One focused contract, documented security assumptions, tests for every rule.

## Get involved

- Start here: [how to contribute](https://github.com/standing-order-labs/standing-order/issues/31)
- Browse [good first issues](https://github.com/standing-order-labs/standing-order/labels/good%20first%20issue) and [help wanted](https://github.com/standing-order-labs/standing-order/labels/help%20wanted)
- Read the [roadmap](https://github.com/standing-order-labs/standing-order/blob/main/docs/ROADMAP.md) and [architecture](https://github.com/standing-order-labs/standing-order/blob/main/docs/ARCHITECTURE.md)
- Join the [discussions](https://github.com/standing-order-labs/standing-order/discussions) and tell us what you would build with recurring payments
- Report vulnerabilities privately via our [security policy](https://github.com/standing-order-labs/standing-order/blob/main/SECURITY.md)

## Principles

- **Non-custodial by design.** Users keep control of their funds.
- **Open.** Everything is Apache-2.0 licensed and developed in public.
- **Responsive.** We aim to review pull requests within 48 hours.
