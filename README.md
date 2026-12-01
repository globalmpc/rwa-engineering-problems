# RWA engineering problems

A public list of engineering problems that come up when building real-world-asset (RWA) products on BNB Chain and other EVM chains, and the small open-source packages that close them.

We are the team behind Global MPC. Every problem here is one we hit while building: a mining-tokenization wallet, an evidence registry, a waitlist with sponsored gas, and the reporting around them. We write each problem down so other teams can recognise it early, and so we can see which ones are worth solving in code.

If this list is useful to you, a star helps other RWA teams find it.

## How to use this repository

- **Read the list below.** Each problem is an issue with the symptoms, why it matters for RWA, and what would close it.
- **Add your own.** Open an issue with the problem form. Tell us the chain, the setup, and what you tried. You do not need to propose a solution.
- **Say you hit one.** Comment on an issue with your case. We build packages for the problems people confirm, not the ones we find interesting.

## The list

| # | Problem | Status |
|---|---|---|
| 1 | Reading a contract's history on BNB Chain is unreliable | Closed by [`@globalmpc/evm-log-walker`](https://www.npmjs.com/package/@globalmpc/evm-log-walker) 0.1.3 |
| 2 | A contract's creation block is not recorded anywhere you can reach for free | Closed by [`@globalmpc/evm-log-walker`](https://www.npmjs.com/package/@globalmpc/evm-log-walker) 0.1.3 (`creation-block` CLI) |
| 3 | Bulk payouts cannot be checked against what was meant to be paid | Closed by [`@globalmpc/transfer-ledger`](https://www.npmjs.com/package/@globalmpc/transfer-ledger) 0.1.1 |
| 4 | Small dApps cannot publish the activity numbers they are scored on | Closed by [`@globalmpc/dapp-stats`](https://www.npmjs.com/package/@globalmpc/dapp-stats) 0.1.1 |
| 5 | Off-chain evidence has no public, dated record | Open |
| 6 | Claim wording drifts between the app, the site and marketing | Open |
| 7 | Every Flutter wallet rebuilds the recovery-phrase screens, and they break the same ways | Closed by [`mnemonic_backup_flow`](https://pub.dev/packages/mnemonic_backup_flow) 0.3.2 |
| 8 | Sponsored-gas relayers get stuck with no visible symptom | Open |
| 9 | A hot wallet's key signs whatever it is asked | Closed by [`@globalmpc/sign-guard`](https://www.npmjs.com/package/@globalmpc/sign-guard) 0.1.0 |
| 10 | A hot-wallet takeover is visible on chain, and nobody is watching | Closed by [`@globalmpc/hot-wallet-watch`](https://www.npmjs.com/package/@globalmpc/hot-wallet-watch) 0.1.0 |
| 11 | Address-poisoning look-alikes get copied from transaction history | Closed by [`@globalmpc/address-guard`](https://www.npmjs.com/package/@globalmpc/address-guard) 0.1.1 and [`address_guard`](https://pub.dev/packages/address_guard) 0.2.2 |

Status means: **Open** (written down, no code yet), **Package in progress** (being built), **Closed by \<package\>** (a released package solves it; the issue is closed with a comment naming the package and version, and reopened if it does not cover a reported case).

## Packages

| Package | Version | Closes | Install |
|---|---|---|---|
| [`@globalmpc/evm-log-walker`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/evm-log-walker) (npm) | 0.1.3 | 1, 2 | `npm install @globalmpc/evm-log-walker` |
| [`@globalmpc/dapp-stats`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/dapp-stats) (npm) | 0.1.1 | 4 | `npm install @globalmpc/dapp-stats` |
| [`@globalmpc/transfer-ledger`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/transfer-ledger) (npm) | 0.1.1 | 3 | `npm install @globalmpc/transfer-ledger` |
| [`@globalmpc/holder-snapshot`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/holder-snapshot) (npm) | 0.1.1 | — | `npm install @globalmpc/holder-snapshot` |
| [`@globalmpc/address-guard`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/address-guard) (npm) | 0.1.1 | 11 | `npm install @globalmpc/address-guard` |
| [`@globalmpc/sign-guard`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/sign-guard) (npm) | 0.1.0 | 9 | `npm install @globalmpc/sign-guard` |
| [`@globalmpc/hot-wallet-watch`](https://github.com/globalmpc/rwa-kit-js/tree/main/packages/hot-wallet-watch) (npm) | 0.1.0 | 10 | `npm install @globalmpc/hot-wallet-watch` |
| [`mnemonic_backup_flow`](https://github.com/globalmpc/rwa-kit-flutter/tree/main/packages/mnemonic_backup_flow) (pub.dev) | 0.3.2 | 7 | `flutter pub add mnemonic_backup_flow` |
| [`address_guard`](https://github.com/globalmpc/rwa-kit-flutter/tree/main/packages/address_guard) (pub.dev) | 0.2.2 | 11 | `flutter pub add address_guard` |

`@globalmpc/holder-snapshot` plans who is owed what for a payout round (snapshot and distribution CSV). It does not close a numbered problem on this list yet; the check that everyone was paid once is problem 3 / `transfer-ledger`.

## Technology Stack

- **Blockchain:** BNB Smart Chain, opBNB and other EVM-compatible chains.
- **Packages:** TypeScript on npm in [`rwa-kit-js`](https://github.com/globalmpc/rwa-kit-js), Flutter on pub.dev in [`rwa-kit-flutter`](https://github.com/globalmpc/rwa-kit-flutter).
- **This repository:** the problem list and the issue form. It contains no code.

## Supported Networks

The problems on this list come from work on these networks, and the packages are built for them:

- **BNB Smart Chain Mainnet (Chain ID: 56)**: default network of the `dapp-stats` CLI.
- **BNB Smart Chain Testnet (Chain ID: 97)**: `dapp-stats --network bsc --testnet`.
- **opBNB Mainnet (Chain ID: 204)**: through your own endpoint; `evm-log-walker` documents the limits of the public opBNB endpoints.
- Other EVM networks where a package says so, see each package's README.

## Scope

- These are engineering problems, not product ideas or token topics.
- We publish hashes, code and numbers. No package here holds funds or private keys for you. Problems 9 and 10 are about protecting the keys you already hold: limiting what they sign, and watching the wallets they control. Problem 11 is about flagging look-alike recipient addresses before a send.
- If a package gets no outside use after 30 days, we say so in its README and put it in maintenance. We would rather keep a short honest list than a long one.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security problems in a package go through that package's repository, see [SECURITY.md](SECURITY.md).

## License

The text in this repository is MIT, see [LICENSE](LICENSE). Each package carries its own licence file.
