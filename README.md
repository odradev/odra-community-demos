# Odra community demos

Smart contracts for [Casper](https://casper.network), built from ideas of the Casper community.

Someone describes an idea to a bot in the community's Telegram channel. An AI agent writes the
contract in [Odra](https://odra.dev), its tests and a web app, and deploys it to the Casper
testnet. A maintainer reviews the result, and what passes is published here as a demo anyone can
try in the browser.

This repository is being set up. Nothing is published yet.

## How an idea becomes a demo

```mermaid
flowchart LR
    A[Idea in Telegram] --> B[Bot asks questions,<br/>writes a short spec]
    B --> C[GitHub issue]
    C --> D{Maintainer<br/>approves?}
    D -- yes --> E[Agent builds the demo<br/>in a container]
    E --> F[Pull request]
    F --> G{Maintainer<br/>reviews}
    G -- merged --> H[Published on the site]
```

1. **Idea.** A community member tells the bot what they would like to see. The bot asks until
   the idea fits in a short spec: what the contract does, who uses it, what the page shows.
2. **Issue.** The bot opens an issue with the spec and answers in the channel with its link.
3. **Approval.** A maintainer labels the issue `approved`, or closes it with a reason. Nothing
   is built before that: a build takes about an hour of an agent's work and a few hundred
   testnet CSPR.
4. **Build.** An agent in a container builds the demo by the rules in [CLAUDE.md](CLAUDE.md),
   deploys it to the testnet, runs it once there and opens a pull request.
5. **Review.** A maintainer reads the contract, tries the page with a wallet and merges or asks
   for changes. The agent cannot merge.
6. **Published.** A merge to `main` rebuilds the site. The bot tells the channel.

## What a demo is

- One contract (sometimes with a test token beside it), small enough to read in one sitting.
- Tests that run on OdraVM and on CasperVM.
- A CLI with the scenario that was run on the testnet.
- A static web app in the shared Odra style. It reads the contract's state straight from the
  node and sends transactions through the visitor's wallet.

A demo has no server and no database: everything it remembers is in its contract. An idea that
needs one is out of scope.

## Layout

```
<demo>/              one directory per demo, a standalone Odra project
├── src/             contract and tests
├── bin/             CLI and the demo scenario
├── web/             the web app
└── README.md        what it does and how to use it
vesting/             the reference demo the agent copies its structure from; not on the site
style/               the Odra web style shared by every app
site/                the page that lists the demos, and the script that assembles the site
CLAUDE.md            the rules the agent builds by
```

## Running a demo yourself

You need Rust and [cargo-odra](https://github.com/odradev/cargo-odra). Inside a demo's directory:

```bash
cargo odra test            # tests on OdraVM
cargo odra test -b casper  # build the wasm and test on CasperVM
```

The web app: `cargo odra build`, `cargo odra generate-client`, then in `web/`:
`npm run reader`, `npm install`, `npm run dev`.

## Status and safety

- The contracts are written by an AI agent from a short description. They are examples, they are
  not audited, and they run on the testnet. Do not put real funds behind them.
- A demo here never asks for a recovery phrase or a private key, and never asks a wallet to sign
  for the mainnet. If a page under this name does, it is not ours: please report it in an issue.
- Reviewed does not mean audited. A maintainer checks that a demo does what it says and does
  nothing else; that is not a security review.
