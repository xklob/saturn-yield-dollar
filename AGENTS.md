# Repository Guidelines

## Project Structure & Module Organization

This is a Foundry Solidity project for the sUSDat protocol. Core contracts live in `src/`, with public interfaces in `src/interfaces/`. Deployment and upgrade automation lives in `script/`; see `script/README.md` before changing salts, roles, or deployment order. Tests live in `test/`, with reusable mocks in `test/mocks/`. Generated ABIs are checked into `abi/`. Foundry dependencies are Git submodules under `lib/`, and compiler artifacts go to ignored `out/` and `cache/`.

## Build, Test, and Development Commands

- `forge build`: compile contracts.
- `forge build --sizes`: compile and report contract sizes; this is part of CI.
- `forge test`: run the Solidity test suite.
- `forge test -vvv`: run tests with CI-level verbosity for debugging failures.
- `forge fmt`: format Solidity sources and tests.
- `forge fmt --check`: verify formatting without rewriting files; this is required by CI.
- `forge snapshot`: generate gas snapshots when gas behavior is relevant to a change.

For deployment work, source a local `.env` and run the relevant script:

```sh
source .env && forge script script/Deploy.s.sol --rpc-url "$RPC_URL" --private-key "$PRIVATE_KEY" --broadcast
```

Never commit private keys, RPC secrets, or `.env.*` files.

## Coding Style & Naming Conventions

Use Solidity `^0.8.20` and keep code formatted with `forge fmt`. Follow the existing style: PascalCase contracts and libraries, PascalCase interfaces prefixed with `I`, mixedCase functions and variables, and UPPER_SNAKE_CASE constants. Prefer custom errors and role constants over stringly typed checks. Keep NatSpec on external protocol behavior, especially roles, upgrades, accounting, oracles, and redemption flows.

## Testing Guidelines

Write Foundry tests in `test/*.t.sol`. Name test contracts with a `Test` suffix and test functions with the `test_` prefix, such as `test_DecimalOffset_FirstAndSecondDeposit`. Add regression tests for accounting, decimal conversion, access control, upgrade paths, pausing, and oracle edge cases. Run `forge test` locally before opening a PR; run `forge test -vvv` when investigating a failing case.

## Commit & Pull Request Guidelines

Recent history uses short, imperative subjects such as `Fix pausing on sUSDat and WithdrawalQueue` and issue-scoped subjects such as `Issue I02: Get decimal for strc price dynamically`. Keep commits focused and reference the issue or PR number when available. PRs should describe the behavior change, identify affected contracts or scripts, list validation commands, and call out deployment or upgrade implications. Include ABI or broadcast artifacts only when intentional.
