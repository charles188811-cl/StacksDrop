# StacksDrop

Comprehensive guide for the StacksDrop smart-contract project (Clarinet-based tests).

## Project overview

This repository contains a Stacks smart contract (`contracts/StacksDrop.clar`) and an automated test suite written using Clarinet and Vitest. The project uses the Clarinet testing environment and the Clarinet SDK to run the contract unit tests against a local emulated Stacks chain.

Key files and folders
- `contracts/StacksDrop.clar` — the Clarity contract source
- `tests/StacksDrop.test.ts` — TypeScript tests that exercise the contract
- `settings/` — environment toml files for Devnet, Testnet and Mainnet
- `Clarinet.toml` — Clarinet configuration
- `package.json` — npm scripts and dependencies

## Prerequisites

- Node.js 18+ (recommended). Confirm with `node -v`.
- npm (comes with Node.js) or an equivalent package manager.
- Clarinet (used to compile/validate/deploy Clarity contracts locally). See the Clarinet README:
  https://github.com/hirosystems/clarinet — install the latest binary for macOS per their instructions.

Optional developer tools
- VS Code (or your preferred editor)
- `chokidar-cli` is used in the repo for file watch scripts (already declared as a dependency if you use the npm scripts provided).

## Install

1. Clone the repo and change to the project directory.
2. Install Node dependencies:

```bash
npm install
```

3. Install Clarinet (see the Clarinet repo for platform-specific instructions). After installation, verify with:

```bash
clarinet --version
```

## NPM scripts

This project exposes a few useful npm scripts (defined in `package.json`):

- `npm test` — run the test suite via Vitest (uses the Clarinet test environment)
- `npm run test:report` — run tests and generate coverage/cost reports
- `npm run test:watch` — runs a file watcher that reruns tests on contract or test changes

Use these the same way you'd use any npm script, for example:

```bash
npm test
npm run test:report
```

## Clarinet commands and checks

Before running tests or deploying, it's useful to validate contracts using Clarinet:

- Check contracts for compile-time errors:

```bash
clarinet check
```

- Run clarinet tests directly (Clarinet will use `Clarinet.toml` and the `contracts/` folder):

```bash
clarinet test
```

- Start an interactive Clarinet console (local chain) if you want to experiment manually:

```bash
clarinet console
```

Note: The project uses a Vitest environment which integrates with Clarinet (see dependency `vitest-environment-clarinet`). Usually you'll run tests through `npm test`, which launches Vitest with the Clarinet environment.

## Running tests

1. Ensure Clarinet is installed and available on your PATH.
2. Install node dependencies (see Install above).
3. Run the test suite:

```bash
npm test
```

If you want coverage and additional reporting (costs), run:

```bash
npm run test:report
```

For fast iteration during development, use the watch script:

```bash
npm run test:watch
```

## Environment settings

This repo contains environment settings under the `settings/` folder for different networks:

- `settings/Devnet.toml` — local development network settings
- `settings/Testnet.toml` — Stacks testnet configuration
- `settings/Mainnet.toml` — production/mainnet configuration

Clarinet will pick up settings from `Clarinet.toml` and the `settings/` folder—adjust these files if you need to change accounts, initial balances, or network ports for local testing.

## Contract reference

Primary contract source: `contracts/StacksDrop.clar`.

Read the contract source for the exact public functions, events, and permissions. Tests live in `tests/` and demonstrate the expected contract behavior and how the contract is interacted with by clients.

Suggested quick inspection steps
- Open `contracts/StacksDrop.clar` to review public functions and maps.
- Open `tests/StacksDrop.test.ts` to see usage examples and expectations. These tests are the best place to learn how the contract is intended to be used.

## Using the Clarinet SDK in tests

This repo includes `@hirosystems/clarinet-sdk` and `@stacks/transactions` for building and signing transactions in tests. The TypeScript tests typically demonstrate how to:

- Build transactions that call contract functions
- Submit transactions to the Clarinet emulated node
- Assert on transaction receipts and contract state

If you'd like to extend tests, follow current test patterns in `tests/StacksDrop.test.ts`.

## Troubleshooting

- If `clarinet` command is not found: ensure Clarinet is installed and on your PATH.
- If tests fail with compilation errors: run `clarinet check` to see contract compile errors.
- If tests timeout or cannot reach the local node: ensure no other process is using Clarinet's configured ports and that Clarinet can start the local chain.

## Contributing

1. Fork the repo and create a feature branch.
2. Add tests for new behavior or bug fixes.
3. Run `npm test` and ensure all tests pass locally.
4. Open a PR with a clear description of your changes.

## License

This repository does not specify a license file. Add or modify `LICENSE` if you want to apply a specific license.

## Contacts & References

- Clarinet (Hiro) — https://github.com/hirosystems/clarinet
- Clarinet SDK docs — see `@hirosystems/clarinet-sdk`
- Stacks transactions library — https://github.com/blockstack/stacks.js

---

If you'd like, I can also:
- add a minimal `CONTRIBUTING.md` or `LICENSE` file,
- run the test suite here and report the result,
- or extract the public contract API into a short reference section in this README.

Feel free to tell me which of those you'd like next.
