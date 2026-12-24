# Standing Order Labs

**Open-source tools for Stellar payments that do only what was agreed.**

When somebody signs a payment, three things can go wrong. The payment has no limits. The contract asks for
a signature that can be used for something else. The program that signs does not notice what it signs. We
have one project for each.

| Project | Question it answers | For | State |
| --- | --- | --- | --- |
| [standing-order](https://github.com/standing-order-labs/standing-order) | How can a merchant charge every month, and never more than agreed? | Apps with subscriptions, memberships or payroll | On testnet, [latest release](https://github.com/standing-order-labs/standing-order/releases/latest) |
| [strayauth](https://github.com/standing-order-labs/strayauth) | Can part of a signed call be submitted on its own? | Contract developers, before they deploy and in CI | Early, [latest release](https://github.com/standing-order-labs/strayauth/releases/latest) |
| [signbait](https://github.com/standing-order-labs/signbait) | What would my signer lose to a dishonest request? | Developers of wallets, payment services and agents | Early, [latest release](https://github.com/standing-order-labs/signbait/releases/latest) |

None of them has been audited. Please don't use them with real funds.

## standing-order

Recurring payments for any SEP-41 token. Merchants publish plans, subscribers opt in once, and anyone can
trigger a payment that is due. The plan fixes the destination, the amount and the timing. Funds go straight
from subscriber to merchant, and the contract holds no balance.

- Contract on testnet: [`CCBRIU3PTRLFZIE7FH2FNEW4L4TXZUIZZYDIC4WY67NT6ECLVGFOO25I`](https://stellar.expert/explorer/testnet/contract/CCBRIU3PTRLFZIE7FH2FNEW4L4TXZUIZZYDIC4WY67NT6ECLVGFOO25I)
- With a keeper bot, a TypeScript SDK, React hooks and a [demo app](https://standing-order-six.vercel.app/)

## strayauth

A contract that moves a user's tokens and forgets `require_auth()` can pass all its tests. The user's
signature then covers only the transfer, and somebody else can submit that transfer without the rest.
strayauth submits each such part alone in a local ledger and reports what happened.

- A Rust library for tests, and a command that checks a transaction before anyone signs it
- [Testnet record](https://github.com/standing-order-labs/strayauth/blob/main/docs/deployments/testnet.md): for four contracts, the prediction matched the network

## signbait

A test harness that gives a signer honest and hostile requests, runs what it signs in a local ledger, and
counts what the user lost. It works with a program in any language. It is for testing your own signer. The
hostile contracts run only locally or on testnet, with throwaway keys.

- Built-in signers with fixed rules to compare with
- One model, `openai/gpt-oss-120b`, was tested in three runs on 2026-12-24:
  [results](https://github.com/standing-order-labs/signbait/blob/main/docs/results/2026-12-24-gpt-oss-120b/README.md)
- [Testnet record](https://github.com/standing-order-labs/signbait/blob/main/docs/deployments/testnet.md): four scenarios with two signers, with the same results as locally

## Get involved

| | Contributing | Roadmap | Report a vulnerability |
| --- | --- | --- | --- |
| standing-order | [Guide](https://github.com/standing-order-labs/standing-order/blob/main/CONTRIBUTING.md), [good first issues](https://github.com/standing-order-labs/standing-order/labels/good%20first%20issue) | [Roadmap](https://github.com/standing-order-labs/standing-order/blob/main/docs/ROADMAP.md) | [Policy](https://github.com/standing-order-labs/standing-order/blob/main/SECURITY.md) |
| strayauth | [Guide](https://github.com/standing-order-labs/strayauth/blob/main/CONTRIBUTING.md), [good first issues](https://github.com/standing-order-labs/strayauth/labels/good%20first%20issue) | [Roadmap](https://github.com/standing-order-labs/strayauth/blob/main/docs/ROADMAP.md) | [Policy](https://github.com/standing-order-labs/strayauth/blob/main/SECURITY.md) |
| signbait | [Guide](https://github.com/standing-order-labs/signbait/blob/main/CONTRIBUTING.md), [good first issues](https://github.com/standing-order-labs/signbait/labels/good%20first%20issue) | [Roadmap](https://github.com/standing-order-labs/signbait/blob/main/docs/ROADMAP.md) | [Policy](https://github.com/standing-order-labs/signbait/blob/main/SECURITY.md) |

Comment on an issue before you start, and wait until it is assigned to you.

One maintainer looks after all three projects, for 21 or more hours a week in total. You get a first
response within 5 business days. Everything is developed in public under the Apache-2.0 licence.
