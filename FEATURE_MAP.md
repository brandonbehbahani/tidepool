# FEATURE_MAP — tidepool

## 1. Overview & Architecture

TidepoolHub is a small Foundry/Solidity project: one non-upgradeable ERC-1155 contract that sells and redeems shares of a single pool against a USDC-like ERC-20, priced on a linear bonding curve. `src/TidepoolHub.sol` holds all state and token movement; `src/libraries/CurveMath.sol` is pure fixed-point math. The curve is `P(s) = M·s`, with theoretical reserve `R(s) = M·s²/2` and `M = 1e15`. There is no frontend, backend, CI workflow, or deploy script; the README lists Buffer, Staker, and deploy scripts as out of scope.

```
buy(usdcAmount)
  -> CurveMath.sharesForCost(supply, usdcAmount, M)   [0 shares => revert ZeroAmount]
  -> usdc.safeTransferFrom(buyer -> hub)
  -> supply += shares; reserve += usdcAmount -> _mint(POOL_ID) -> emit Bought

sell(shares)
  -> CurveMath.sellRefund(supply, shares, M) -> paid = min(gross, reserve)   [0 paid => revert ZeroAmount]
  -> supply -= shares; reserve -= paid -> _burn(POOL_ID)
  -> usdc.safeTransfer(hub -> seller) -> emit Sold
```

## 2. Feature Map

The only test command the repo defines is `forge test -vv`. The Verification column names the relevant tests in `test/TidepoolHub.t.sol`.

| Feature | Entry Point (Route / CLI / Contract / UI) | Key Files & Symbols | State / Data / External Deps | Verification |
|---|---|---|---|---|
| Hub construction | Contract: `constructor(IERC20 usdc_)` | `src/TidepoolHub.sol`: `usdc`, `ZeroAddress` | Immutable `usdc`; hardcoded placeholder metadata URI | `test_constructor_revertsOnZeroUsdc` |
| Buy shares | Contract: `buy(uint256 usdcAmount)` | `src/TidepoolHub.sol`: `buy`, `Bought`, `ZeroAmount`; `CurveMath.sharesForCost` | Writes `supply`, `reserve`, ERC-1155 balance; needs prior USDC `approve` | `test_buy_mintsSharesAndIncreasesReserve`, `test_buy_revertsOnZeroAmount`, `test_buy_revertsWhenDustMintsZeroShares`, `test_buy_emitsBought` |
| Sell shares | Contract: `sell(uint256 shares)` | `src/TidepoolHub.sol`: `sell`, `Sold`, `InsufficientShares`, `ZeroAmount`; `CurveMath.sellRefund` | Writes `supply`, `reserve`, ERC-1155 balance; pays USDC, capped at `reserve` | `test_sell_burnsSharesAndPaysRefund`, `test_reserveAccounting_buyThenPartialSell`, `test_sellPaysMinGrossAndReserve`, `test_sell_emitsSold`, and the `test_sell_reverts*` tests |
| Spot price | Contract view: `spot()` | `src/TidepoolHub.sol`: `spot`; `CurveMath.spotPrice` | Reads `supply` | `test_spotIncreasesWithSupply`, `test_curveMath_spotPrice` |
| Quote: USDC in → shares out | Contract view: `quoteBuy(uint256 usdcAmount)` | `src/TidepoolHub.sol`: `quoteBuy`; `CurveMath.sharesForCost` | Reads `supply` | `test_quoteBuy_matchesBuyMint`, `test_quoteBuy_zeroWhenDustTooSmall` (only checks input `0`) |
| Quote: shares in → USDC out | Contract view: `quoteSell(uint256 shares)` | `src/TidepoolHub.sol`: `quoteSell`; `CurveMath.sellRefund` | Reads `supply`, `reserve`; same cap as `sell` | `test_quoteSell_matchesSellPayout` |
| Quote: target shares → USDC cost | Contract view: `quoteBuyShares(uint256 shares)` | `src/TidepoolHub.sol`: `quoteBuyShares`; `CurveMath.buyCost` | Reads `supply`; theoretical cost, not a guaranteed mint | `test_quoteBuyShares_matchesBuyCost`, `test_quoteBuyShares_buyUndershootsTarget` |
| ERC-1155 share token | Inherited API: `balanceOf`, `safeTransferFrom`, `setApprovalForAll`, etc. | `src/TidepoolHub.sol`: `POOL_ID` (always `1`) | OpenZeppelin `ERC1155` | `test_poolIdIsOne`; balances are checked in buy/sell tests, but share transfers are untested |
| Curve math | Internal library (no external entry point) | `src/libraries/CurveMath.sol`: `spotPrice`, `buyCost`, `sellRefund`, `sharesForCost`, `sqrt`, `WAD` | Pure; 1e18 fixed-point | `test_buySellMathIdentity`, `test_buySellMathIdentity_nonzeroSupply`, `test_curveMath_spotPrice` |
| Mock collateral | Contract: `mint(address to, uint256 amount)` (unrestricted) | `src/mocks/MockUSDC.sol`: `MockUSDC` | OpenZeppelin `ERC20`, 18 decimals; test use only | Used by `setUp` |
| Dependency bootstrap | CLI: `./scripts/bootstrap.sh` | `scripts/bootstrap.sh`, `.gitmodules`, `remappings.txt` | Needs `forge` on `PATH` and network access | Prints `Bootstrap complete`; does not itself compile or test (see section 5) |

## 3. Repository Layout

```
.
├── README.md                     # Summary, setup, test command, scope
├── foundry.toml                  # solc 0.8.20, optimizer (200 runs), paths, remappings
├── remappings.txt                # Same two remappings as foundry.toml
├── .gitmodules                   # forge-std and openzeppelin-contracts submodules
├── .gitignore                    # Ignores cache/, out/, docs/, .env*, /lib/
├── scripts/
│   └── bootstrap.sh              # Installs missing Foundry dependencies
├── src/
│   ├── TidepoolHub.sol           # The hub: state, buy/sell, quotes, events, errors
│   ├── libraries/
│   │   └── CurveMath.sol         # Linear curve math and integer sqrt
│   └── mocks/
│       └── MockUSDC.sol          # 18-decimal, open-mint test token
├── test/
│   └── TidepoolHub.t.sol         # Entire test suite (hub and math)
└── lib/                          # Git submodules; empty until initialized
    ├── forge-std/
    └── openzeppelin-contracts/
```

## 4. Build, Test & Verification Commands

Commands are taken from `README.md`. **Verification run (2026-12-22, Foundry 1.8.3):**

- With the submodules checked out at the commits this repo pins, `forge test -vv` **fails to compile**: the pinned `lib/openzeppelin-contracts` is commit `9a02119` (on OpenZeppelin `master`, past `v4.8.0`), whose `ERC1155.sol` requires `^0.8.24`, while `foundry.toml` sets `solc_version = "0.8.20"`. Retrying with `--use 0.8.24` fails with `Function "mcopy" not found`.
- In a scratch copy with `lib/openzeppelin-contracts` switched to `v5.0.2` (the version `README.md` and `scripts/bootstrap.sh` name), `forge test -vv` passes: **23 passed, 0 failed**.

```bash
# Check that forge is on PATH, then install dependencies whose lib/ directory is missing
./scripts/bootstrap.sh

# Manual alternative to the bootstrap script
forge install foundry-rs/forge-std
forge install OpenZeppelin/openzeppelin-contracts@v5.0.2

# Compile everything and run the full test suite; -vv also prints logs
forge test -vv
```

If the `lib/` directories exist but are empty, use standard Git instead (not a repo-defined command):

```bash
# Populate both submodules at the commits pinned by this repo
git submodule update --init --recursive
```

No lint, format, coverage, or CI commands are defined.

## 5. Known Gotchas & Invariants

**Setup**

- **Bootstrap can falsely succeed.** `scripts/bootstrap.sh` only checks whether each `lib/` directory exists. A clone without `--recurse-submodules` leaves them empty, so the script skips installation and still prints `Bootstrap complete`.
- **`forge install` flags differ.** The script passes `--no-commit` but the README commands do not. Support for that flag depends on the Foundry version, and the repo does not pin one.
- **`/lib/` is both ignored and tracked.** `.gitignore` excludes it, but the two submodule pins are committed. **The pinned OpenZeppelin commit does not match `v5.0.2`.** It is `9a02119`, a later `master` commit that needs solc 0.8.24+, so a fresh recursive clone does not compile with the repo's solc 0.8.20. Checking out `v5.0.2` makes the suite pass (see §4).
- **Keep remappings in sync.** They are duplicated in `foundry.toml` and `remappings.txt`.
- **No env vars are required.** `.env` files are ignored, but nothing in the repo reads one.

**Accounting invariants**

- `supply` must equal the total minted `POOL_ID` shares. Only `buy` and `sell` change it.
- `reserve` is internal accounting, not `usdc.balanceOf(hub)`. USDC sent directly to the hub is not counted, and no function recovers it.
- `buy` credits the full `usdcAmount`, so fee-on-transfer tokens would leave `reserve` overstated.
- Rounding dust from buys stays in `reserve`, so it can be nonzero after all shares are sold. There is no withdrawal function.
- Sell payouts are always `min(sellRefund, reserve)`. Keep the logic in `sell` and `quoteSell` identical.
- Preserve the check order: zero-share buys and zero-payout sells must revert with `ZeroAmount` before any state change or transfer. Both functions are `nonReentrant`; no test exercises reentrancy.

**Integration pitfalls**

- **Decimals:** `MockUSDC` uses 18 decimals, while real USDC uses 6. The hub never normalizes decimals, so `M` and the test amounts assume 18-decimal collateral.
- **No slippage protection:** `buy` and `sell` take no minimum output or deadline. Quotes are only valid for the current `supply` and `reserve`.
- **Quotes do not mirror every revert:** `quoteBuy` and `quoteSell` can return `0` where the matching transaction reverts. `quoteSell` ignores the caller's balance, and reverts with `CurveMath: ds>s` if `shares > supply`.
- **`quoteBuyShares` can undershoot:** paying the quoted cost may mint slightly fewer shares than requested.
- **Contract buyers** must implement the ERC-1155 receiver hook, or `_mint` reverts.
- **Very large values revert:** `sharesForCost` computes `s * s` in checked `uint256` arithmetic.
- **No admin surface:** there is no owner, pause, fee, or upgrade path. `POOL_ID` and `M` are constants, and `usdc` is fixed at deployment.
- **The metadata URI is a placeholder** hardcoded in the constructor; the repo contains no metadata files.

**When changing code**

- Tests redeclare `M`, `WAD`, and the `Bought`/`Sold` events, so update `test/TidepoolHub.t.sol` alongside any change to them.
- `docs/` is gitignored, so new files placed there will not be tracked by default.
