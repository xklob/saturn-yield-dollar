# Saturn Yield Dollar

Saturn is a DeFi protocol that connects dollar liquidity to yield from digital credit. It has two user-facing tokens:

- **USDat** is the liquid dollar token. It is designed to stay close to one U.S. dollar and to be used for payments, settlement, and DeFi liquidity.
- **sUSDat** is the staked, yield-bearing token. Users deposit USDat into the sUSDat vault and receive shares in a pool whose value is intended to grow as Saturn's digital credit positions generate yield.

This repository contains the Solidity contracts for the sUSDat side of the protocol:

- `StakedUSDat`: an ERC-4626 vault that accepts USDat, mints sUSDat, tracks STRC exposure, vests rewards, and routes exits through a withdrawal queue.
- `WithdrawalQueueERC721`: an NFT-based withdrawal queue where each redemption request is represented by a transferable ERC-721 receipt.
- `StrcPriceOracle`: a guarded wrapper around a Chainlink-compatible STRC price feed.

The broader Saturn product includes the USDat token, the Saturn web application, M0 and stablecoin routing, offchain STRC custody, proof-of-reserves work, and secondary-market integrations. Those parts are referenced here where they affect how these contracts are meant to be used, but they are not all implemented in this repository.

## Why Saturn Exists

Saturn's product thesis is that Bitcoin is becoming a base collateral asset for a new credit market. Strategy has issued instruments such as STRC, a short-duration preferred equity instrument tied to Strategy's Bitcoin-backed balance sheet. Saturn packages exposure to that digital credit into dollar-denominated products that can be used onchain.

The protocol separates liquidity from yield:

1. A user who wants a liquid dollar asset holds USDat.
2. A user who wants digital-credit yield stakes USDat and receives sUSDat.
3. Saturn's operators allocate backing between liquid reserves and STRC exposure.
4. STRC yield is reflected in the sUSDat vault over time, increasing the amount of USDat that each sUSDat share can claim.

The target yield discussed in Saturn's public docs is 11%+. That target is not a fixed return guaranteed by the smart contracts. The contracts provide accounting, access control, queueing, oracle checks, and reward vesting for the strategy.

## Token Model

### USDat

USDat is Saturn's stablecoin layer. According to the public docs and app, users can mint or redeem USDat through Saturn's interface after onboarding. USDat is designed to be fully collateralized and, at launch, backed primarily by tokenized U.S. Treasury exposure through M0's `$M` product and supported stablecoins such as USDC.

USDat itself is not implemented in this repository. `StakedUSDat` treats USDat as the ERC-20 asset deposited into the vault. The deployed USDat token is an external dependency passed to the sUSDat proxy during initialization.

In the broader protocol, onboarded users can mint USDat by depositing approved assets through Saturn's interface. The public docs describe `$M` and USDC as launch assets, with supported assets normalized to dollar value before USDat is minted. Redemptions route USDat back through the M0 Swap Facility, unwrap to Wrapped `$M`, and then use USDC liquidity such as the documented Uniswap V3 1 bps route. Users who are not directly onboarded may still access liquidity through supported secondary markets such as Curve, subject to market conditions and pool depth.

### sUSDat

sUSDat is an ERC-4626 tokenized vault over USDat:

- Users deposit USDat and receive sUSDat shares.
- The vault charges a default deposit fee of 10 basis points, or 0.10%, when `feeRecipient` is set.
- The vault has 18 decimals while USDat uses 6 decimals.
- The vault uses an ERC-4626 decimal offset of 12 to reduce inflation-attack risk on early deposits.
- Direct ERC-4626 `withdraw` and `redeem` are disabled. Users exit through `requestRedeem`, which creates a withdrawal request NFT.

The key mental model is "shares versus assets." USDat is the asset. sUSDat is a share of the vault. If the vault's assets grow from vested STRC rewards, each share can be worth more USDat.

## Strategy and Reserve Policy

Saturn's docs describe STRC as the launch digital-credit strategy for sUSDat. STRC is Strategy's perpetual preferred equity instrument, designed to pay a monthly dividend and backed by Strategy's Bitcoin-heavy balance sheet. Saturn uses STRC because it offers a dollar-denominated, yield-generating exposure tied to Bitcoin-backed credit rather than direct Bitcoin price exposure.

The docs also describe a dynamic reserve policy based on a backing ratio. At a high level, a stronger backing ratio permits more STRC exposure for higher yield, while a weaker backing ratio shifts the reserve toward U.S. Treasury exposure for stability.

| Strategy backing ratio | Target STRC allocation described in docs |
| ---: | ---: |
| Above 3.5 | 100% |
| Above 3.0 | 80% |
| Above 2.5 | 60% |
| Above 2.0 | 40% |
| Above 1.5 | 20% |
| 1.0 | 0% |

The current contracts do not include an automated reserve-allocation controller or backing-ratio oracle. In this repository, reserve movements are represented by processor calls such as `convertFromUsdat`, `convertFromStrc`, and `transferInRewards`, with oracle and tolerance checks around execution prices.

## Fees and Risk Reserve

There are two different fee concepts:

- The **onchain deposit fee** is implemented in `StakedUSDat`. It defaults to 10 bps and is sent to `feeRecipient` during deposits when configured.
- The **protocol yield fee** is described in Saturn's public docs as a 10% fee on sUSDat-generated yield, with an initial bootstrap period where that fee is returned to sUSDat holders. This repository does not currently implement a separate yield-fee accounting module.

The docs also describe a protocol risk reserve intended to help absorb shocks and defend the system. At launch, the risk reserve is described as being funded by yield from USDat reserves, with future protocol fees potentially contributing as the system matures. That reserve is a protocol-level operating mechanism, not a separate contract in this repository.

## How the Smart Contracts Work

### `StakedUSDat`

`StakedUSDat` is the main sUSDat vault. It inherits OpenZeppelin ERC-4626, ERC-20 Permit, AccessControl, Pausable, ReentrancyGuard, and UUPS upgradeability.

It tracks two sources of value:

- `usdatBalance`: USDat held or owed by the vault, using USDat's 6-decimal unit.
- `strcBalance`: the protocol's internally tracked STRC exposure, also represented in the protocol's accounting unit.

`totalAssets()` returns:

```text
usdatBalance + value of vested STRC
```

The STRC value is calculated with `StrcPriceOracle.getPrice()`. Unvested rewards are excluded so that new depositors cannot immediately capture newly reported yield.

Main user functions:

- `depositWithMinShares(assets, receiver, minShares)`: deposit USDat with slippage protection.
- `mintWithMaxAssets(shares, receiver, maxAssets)`: mint an exact number of shares with a maximum USDat spend.
- `depositWithPermit(...)` and `mintWithPermit(...)`: combine token approval and deposit or mint in one transaction, including overloads for smart contract wallet signatures.
- `requestRedeem(shares, minUsdatReceived)`: escrow sUSDat shares in the withdrawal queue and mint a withdrawal NFT.
- `claim()` and `claimBatch(tokenIds)`: claim processed withdrawals through the queue.

Main operator functions:

- `convertFromUsdat(usdatAmount, strcAmount, strcPurchasePrice)`: records a move from liquid USDat into STRC exposure and transfers USDat to the processor for execution.
- `convertFromStrc(strcAmount, usdatAmount, strcSalePrice)`: records a sale of vested STRC back into USDat and pulls USDat from the processor.
- `transferInRewards(strcAmount)`: adds STRC rewards and starts a linear vest.
- `burnQueuedShares(shares, strcAmount)`: callable only by the withdrawal queue after a batch is processed.
- `collectDust(amount)`: returns rounding dust from queue processing to the vault.

The default reward vest is 30 days. It can be changed by the admin, but only when no rewards are currently vesting, and it may not exceed 90 days. Each reward transfer is capped by `maxRewardsBps`, which defaults to 250 bps, or 2.5% of `totalAssets()`.

### `WithdrawalQueueERC721`

`WithdrawalQueueERC721` turns each sUSDat redemption into an NFT called `Saturn Withdrawal Request` (`sWR`). This makes a queued withdrawal visible, transferable when allowed, and easy to track.

The withdrawal lifecycle is:

1. **Request**: A user calls `StakedUSDat.requestRedeem`. Their sUSDat shares move to the queue, and the queue mints an NFT with status `Requested`.
2. **Lock**: A processor calls `lockRequests` for a batch. Locked requests move to `InProgress`, preventing normal users from raising their minimum acceptable USDat while the batch is being executed.
3. **Process**: The processor sells STRC offchain, sends USDat to the queue, and calls `processRequests`. The queue verifies the execution price, oracle price, total USDat, total STRC sold, and expected share value within the configured tolerance.
4. **Claim**: Users burn their processed NFT through `claim`, `claimBatch`, `claimAll`, or the forwarding functions on `StakedUSDat`, and receive USDat.

The queue allocates USDat pro rata by shares:

```text
userUsdat = totalUsdatReceived * userShares / totalBatchShares
```

Any rounding dust is returned to `StakedUSDat` through `collectDust`. The queue also exposes helper views such as `getClaimable`, `getPending`, `getRequest`, `getStatus`, `getPendingCount`, and `getPendingIdsInRange`.

### `StrcPriceOracle`

`StrcPriceOracle` wraps a Chainlink-compatible feed. The vault and queue use it to validate STRC purchases, STRC sales, withdrawal processing, and reward valuation.

The oracle wrapper enforces:

- nonzero oracle address,
- positive price answers,
- price freshness,
- price bounds,
- an admin-configurable underlying oracle.

The default staleness limit is 26 hours, with a hard maximum of 36 hours. The default bounds are $20 to $150 using 8 oracle decimals.

## Accounting and Yield Flow

The vault intentionally separates reported STRC exposure from claimable value.

When Saturn buys STRC, the processor calls `convertFromUsdat`. This lowers `usdatBalance`, raises `strcBalance`, and sends USDat to the processor. The reported execution price must match both the STRC amount and oracle price within the configured tolerance. The default tolerance is 2000 bps, or 20%.

When Saturn sells STRC outside the withdrawal queue, the processor calls `convertFromStrc`. This lowers `strcBalance`, raises `usdatBalance`, and transfers USDat from the processor to the vault. Only vested STRC can be sold this way.

When Saturn reports STRC rewards, the processor calls `transferInRewards`. The rewards are added to `strcBalance`, but they do not become part of `totalAssets()` all at once. They vest linearly:

```text
unvested = remainingVestingTime * vestingAmount / vestingPeriod
vested = strcBalance - unvested
```

This design is meant to reduce front-running. A user who deposits immediately after a reward update receives shares priced without instantly claiming the full new reward.

## Deposits, Staking, and Unstaking

### Deposit Example

Suppose Alice deposits 1,000 USDat into the vault while the deposit fee is 10 bps.

1. Alice approves `StakedUSDat` to spend USDat, or uses a permit function.
2. She calls `depositWithMinShares(1000e6, alice, minShares)`.
3. The vault transfers the fee to `feeRecipient`.
4. The net USDat increases `usdatBalance`.
5. Alice receives sUSDat shares based on the current vault exchange rate.

If the previewed share amount is below `minShares`, the transaction reverts.

### Unstake Example

Suppose Alice wants to exit 100 sUSDat.

1. Alice calls `requestRedeem(shares, minUsdatReceived)`.
2. The vault checks that the previewed value is at least the minimum withdrawal amount of 10 USDat.
3. The vault transfers Alice's shares to the withdrawal queue.
4. The queue mints Alice an `sWR` NFT.
5. A processor locks and processes a batch after selling STRC for USDat.
6. Alice claims USDat and the NFT is burned.

The queue model means unstaking is not instant. It depends on processor execution and available liquidity. Users who need immediate liquidity may use secondary markets where available.

## Roles and Permissions

The protocol uses OpenZeppelin `AccessControl`.

| Role | Contract | Purpose |
| --- | --- | --- |
| `DEFAULT_ADMIN_ROLE` | All protocol contracts | Grants roles, authorizes UUPS upgrades, changes admin parameters, unpauses contracts. |
| `PROCESSOR_ROLE` | `StakedUSDat` | Records STRC purchases, STRC sales, and reward transfers. |
| `PROCESSOR_ROLE` | `WithdrawalQueueERC721` | Locks, unlocks, and processes withdrawal batches. |
| `COMPLIANCE_ROLE` | `StakedUSDat` | Blacklists addresses and pauses the vault. |
| `COMPLIANCE_ROLE` | `WithdrawalQueueERC721` | Pauses the queue and seizes blacklisted users' pending or processed requests. |
| `STAKED_USDAT_ROLE` | `WithdrawalQueueERC721` | Allows only the sUSDat vault to create requests, claim for users, and coordinate burns. |

The admin cannot be blacklisted by `StakedUSDat`. The compliance role can pause contracts, while only the default admin can unpause them.

## Compliance Controls

`StakedUSDat` maintains its own blacklist. Transfers, deposits, redemptions, and claims reject blacklisted addresses. It also exposes `redistributeLockedAmount`, which lets the admin burn a blacklisted account's sUSDat balance so remaining holders absorb that value.

`WithdrawalQueueERC721` checks both the sUSDat blacklist and USDat's `isFrozen` status. Pending withdrawal NFTs can be seized from blacklisted holders, and processed USDat owed to blacklisted holders can be seized before claim.

These controls are part of the permissioned and compliance-oriented product design described in Saturn's docs.

## Risk Model and Trust Assumptions

The smart contracts enforce several protections:

- oracle freshness and price bounds,
- execution price checks against the oracle,
- slippage protection for deposits and withdrawals,
- linear reward vesting,
- no sale of unvested STRC,
- withdrawal queue batch validation,
- pausing,
- blacklisting and frozen-account checks,
- UUPS upgrade authorization.

The protocol still depends on offchain and governance assumptions:

- STRC exposure is held and traded offchain by Saturn's operating structure.
- Processors must honestly execute STRC purchases and sales, subject to oracle and accounting checks.
- Admins can upgrade the UUPS proxies and change parameters.
- The Chainlink-compatible STRC oracle must remain available and accurate within the configured bounds.
- USDat minting, redemption, onboarding, and M0 routing are outside this repository.
- Saturn's public docs describe proof-of-reserves and NAV-oracle work, but those systems are not implemented in these contracts.

The GitBook risk pages discuss Bitcoin price shocks and STRC dividend deferral. From the contract perspective, those risks show up as changes in STRC market price, oracle values, available liquidity, or reward timing.

## Transparency, Custody, and Audits

The Saturn docs describe two transparency models:

- USDat capital is held in the USDat system and can be inspected onchain.
- sUSDat includes offchain STRC exposure, so it requires additional reporting beyond contract balances.

Saturn's public docs say the team is working with Accountable on real-time proof of reserves and that Chainlink will publish a NAV oracle using that data feed. Those systems are important to the full protocol, but they are not implemented in these contracts.

The docs describe STRC custody through a BVI professional fund structure with institutional custody and administration. They also link to audits from Certora and Three Sigma. Audit PDFs are linked from the public docs rather than stored in this repository.

## Deployment

The deployment scripts use CreateX for deterministic addresses. `StrcPriceOracle` and both ERC-1967 proxies are deterministic. Implementation contracts are deployed with normal `CREATE` and can change when a proxy is upgraded.

Current checked-in deployment scripts and artifacts identify these addresses:

| Network | Chain ID | Contract | Address |
| --- | ---: | --- | --- |
| Ethereum | 1 | USDat token | [`0x23238f20b894f29041f48D88eE91131C395Aaa71`](https://etherscan.io/address/0x23238f20b894f29041f48D88eE91131C395Aaa71) |
| Ethereum | 1 | STRC price oracle wrapper | [`0x5f7eCD0D045c393da6cb6c933c671AC305A871BF`](https://etherscan.io/address/0x5f7eCD0D045c393da6cb6c933c671AC305A871BF) |
| Ethereum | 1 | Withdrawal queue proxy | [`0x4Bc9FEC04F0F95e9b42a3EF18F3C96fB57923D2e`](https://etherscan.io/address/0x4Bc9FEC04F0F95e9b42a3EF18F3C96fB57923D2e) |
| Ethereum | 1 | sUSDat proxy | [`0xD166337499E176bbC38a1FBd113Ab144e5bd2Df7`](https://etherscan.io/address/0xD166337499E176bbC38a1FBd113Ab144e5bd2Df7) |
| Sepolia | 11155111 | STRC price oracle wrapper | [`0x5f7eCD0D045c393da6cb6c933c671AC305A871BF`](https://sepolia.etherscan.io/address/0x5f7eCD0D045c393da6cb6c933c671AC305A871BF) |
| Sepolia | 11155111 | Withdrawal queue proxy | [`0x4Bc9FEC04F0F95e9b42a3EF18F3C96fB57923D2e`](https://sepolia.etherscan.io/address/0x4Bc9FEC04F0F95e9b42a3EF18F3C96fB57923D2e) |
| Sepolia | 11155111 | sUSDat proxy | [`0xD166337499E176bbC38a1FBd113Ab144e5bd2Df7`](https://sepolia.etherscan.io/address/0xD166337499E176bbC38a1FBd113Ab144e5bd2Df7) |
| Sepolia | 11155111 | Mock Chainlink oracle | [`0x99AC1d95B3bb883BC11f4B49399C06e96a118a8D`](https://sepolia.etherscan.io/address/0x99AC1d95B3bb883BC11f4B49399C06e96a118a8D) |

Because the sUSDat and withdrawal queue contracts are UUPS proxies, use the proxy address as the integration address. If an implementation address is needed, check the proxy's current ERC-1967 implementation slot or the verified proxy page on Etherscan.

## User-Facing App

The Saturn app at [`app.saturn.credit`](https://app.saturn.credit/) is the primary user interface. It exposes:

- **Deposit**: swap and stake flows for USDC, USDat, and sUSDat.
- **Strategies**: routes across Saturn, Curve, Pendle, Morpho, and Strata with points multipliers.
- **Insights**: TVL, APY, reserve-ratio, collateral, and Strategy-related credit metrics.
- **Portfolio**: connected-wallet positions.

The app is also where Saturn communicates dynamic values such as TVL, expected APY, fair value, balances, and points. Those numbers should not be hardcoded from this README.

## Repository Layout

```text
src/
  StakedUSDat.sol                 ERC-4626 sUSDat vault
  WithdrawalQueueERC721.sol       ERC-721 withdrawal queue
  StrcPriceOracle.sol             Chainlink-compatible oracle wrapper
  interfaces/                     Public protocol interfaces

script/
  Deploy.s.sol                    Full deployment using CreateX
  UpgradeStakedUSDat.s.sol        UUPS upgrade script for sUSDat
  UpgradeWithdrawalQueueERC721.s.sol
  DeployMockOracle.s.sol          Testnet mock oracle deployment
  OracleHeartbeat.s.sol           Testnet mock oracle timestamp refresh
  README.md                       Deployment notes and role summary

test/
  DecimalOffset.t.sol             ERC-4626 decimal-offset behavior
  DecimalValidation.t.sol         Conversion, reward, and withdrawal accounting
  mocks/                          Test-only oracle mocks

abi/                              Generated ABIs for deployed integrations
broadcast/                        Checked-in deployment and upgrade broadcasts
foundry.toml                      Foundry configuration and remappings
```

## Development

Install Foundry, initialize submodules, then run the standard checks:

```sh
git submodule update --init --recursive
forge build
forge test
forge fmt --check
```

Useful commands:

```sh
forge build --sizes     # compile and report contract sizes
forge test -vvv         # verbose test output for debugging
forge fmt               # format Solidity files
forge snapshot          # record gas snapshots when gas changes matter
```

CI runs `forge fmt --check`, `forge build --sizes`, and `forge test -vvv`.

## Deployment Commands

Create a local `.env` with deployment credentials and addresses. Required values for `Deploy.s.sol` are:

```sh
PRIVATE_KEY=<deployer_private_key>
RPC_URL=<rpc_endpoint>
USDAT=<usdat_token_address>
ORACLE=<chainlink_compatible_strc_oracle>
ETHERSCAN_API_KEY=<etherscan_api_key>
```

Optional values default to the deployer:

```sh
ADMIN=<admin_address>
PROCESSOR=<processor_address>
COMPLIANCE=<compliance_address>
DEPOSIT_FEE_RECIPIENT=<fee_recipient_address>
```

Deploy:

```sh
source .env && forge script script/Deploy.s.sol --rpc-url "$RPC_URL" --private-key "$PRIVATE_KEY" --broadcast
```

Upgrade:

```sh
source .env && forge script script/UpgradeStakedUSDat.s.sol --rpc-url "$RPC_URL" --broadcast --private-key "$ADMIN_PRIVATE_KEY"
source .env && forge script script/UpgradeWithdrawalQueueERC721.s.sol --rpc-url "$RPC_URL" --broadcast --private-key "$ADMIN_PRIVATE_KEY"
```

Never commit private keys, RPC credentials, or environment files.

## External References

- [Saturn docs](https://saturncredit.gitbook.io/saturn-docs)
- [Saturn app](https://app.saturn.credit/)
- [Saturn website](https://saturn.credit/)
- [Deployment guide](script/README.md)
- [Foundry documentation](https://book.getfoundry.sh/)
