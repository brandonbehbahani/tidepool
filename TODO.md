# TODO — tidepool

Working checklist for AI coding agents. `FEATURE_MAP.md` describes what exists; this file says what to do next.

## Bot workflow (verification-first)

1. Read `FEATURE_MAP.md` and this file before changing anything.
2. Pick **one** unchecked task, or its smallest useful slice. Write a brief plan before coding.
3. Work on a new branch. Keep the diff small and limited to that task.
4. Run the repo's verification command from `FEATURE_MAP.md` §4 and record the actual result:
   ```bash
   forge test -vv
   ```
   If `lib/forge-std` or `lib/openzeppelin-contracts` is empty, first run `git submodule update --init --recursive`. If `forge` is unavailable, record "not run" and leave the task unchecked.
5. When verified, mark the task `[x]` with the date and evidence: command, result, and the SHA of the commit containing the change. Add a row to the run log.
6. Update `FEATURE_MAP.md` if behavior, files, or commands changed.
7. Open a PR for review. Never merge, deploy, or push to `main`/`master`. Never commit secrets, `.env` files, or runtime/build output (`out/`, `cache/`, `broadcast/`).

Tasks marked **(needs decision)** change the contract's interface or economics. Get the maintainer's choice before implementing them.

## 1. Known issues & correctness

- [ ] **Make bootstrap handle empty submodule directories.** `scripts/bootstrap.sh` only tests `[[ ! -d lib/... ]]`, so a clone with empty `lib/` directories skips installation and still prints `Bootstrap complete`. Check for actual contents, and populate existing submodules at their pinned commits.
  - Verify: in a fresh clone without `--recurse-submodules`, run `./scripts/bootstrap.sh`, then `forge test -vv`.
- [ ] **Characterize rounding in `CurveMath.sellRefund`.** In `src/libraries/CurveMath.sol`, `term2` is rounded down and then subtracted, which can round the refund up. Hand-worked example, not yet run: with `m = 1e15`, `s = 500`, `ds = 1e21 + 500`, `buyCost(s, ds)` is `5e20 + 250` but `sellRefund(s + ds, ds)` is `5e20 + 1250`; the exact value is about `5e20 + 1000`. Add this case as a test, and measure whether a buy-then-sell round trip can return more than was paid.
  - Verify: new test in `test/TidepoolHub.t.sol` passes with the observed values; `forge test -vv`.
- [ ] **Correct the "at most 1 wei" claim in the tests.** The comment in `test_buySellMathIdentity_nonzeroSupply` states a general 1-wei bound but only checks small inputs; the example above differs by 1000 wei. Limit the comment to the tested inputs or state a bound that scales with `ds`. Do the rounding task first.
  - Verify: `forge test --match-test test_buySellMathIdentity_nonzeroSupply -vv`, then `forge test -vv`.
- [ ] **Decide the supported collateral decimals (needs decision).** `TidepoolHub` never normalizes decimals. `src/mocks/MockUSDC.sol` uses 18 and notes that Base USDC uses 6. Either document an 18-decimal-only assumption or design 6-decimal support.
  - Verify: the decision is recorded in `README.md`; if code changes, add 6-decimal buy, sell, and quote tests and run `forge test -vv`.

## 2. Tests & verification

- [ ] **Record a baseline test run.** `FEATURE_MAP.md` §4 says its commands were never run. Do this before any code change.
  - Verify: `forge test -vv`; log the pass/fail counts and `forge --version` in the run log, and update §4.
- [ ] **Fix the misleading dust quote test.** `test_quoteBuy_zeroWhenDustTooSmall` only checks `quoteBuy(0)`. The real dust case is already asserted in `test_buy_revertsWhenDustMintsZeroShares`, so rename the test or make it cover nonzero dust.
  - Verify: `forge test --match-test quoteBuy -vv`, then `forge test -vv`.
- [ ] **Add fuzz tests for `CurveMath`.** The suite uses fixed inputs only. With bounded inputs, cover `sqrt` (`z*z <= x < (z+1)*(z+1)`) and `buyCost(s, sharesForCost(s, cost, M), M) <= cost`.
  - Verify: `forge test --match-test testFuzz -vv`, using the `testFuzz_` name prefix.
- [ ] **Add invariant tests for hub accounting.** Across random multi-user `buy`/`sell` sequences, check that `supply` equals the sum of holder balances and `reserve <= usdc.balanceOf(hub)`.
  - Verify: `forge test --match-test invariant -vv`, using the `invariant_` name prefix.
- [ ] **Test selling transferred shares.** No test covers ERC-1155 transfers. Have Alice buy and transfer to Bob, then check that Bob can sell, Alice cannot, and the transfer leaves `supply` and `reserve` unchanged.
  - Verify: new test passes under `forge test -vv`.
- [ ] **Test contract buyers and reentrancy.** `buy` calls `_mint`, which invokes the ERC-1155 receiver hook on contract buyers. Cover a buyer without the hook (reverts), a valid receiver (succeeds), and a receiver that reenters `buy` or `sell` (blocked by `nonReentrant`).
  - Verify: new tests pass under `forge test -vv`, asserting unchanged state after each revert.
- [ ] **Test unspecified edge reverts.** Cover `buy` without USDC approval, `quoteSell(shares > supply)` reverting with `CurveMath: ds>s`, and overflow for a very large `usdcAmount`.
  - Verify: new `vm.expectRevert` tests pass under `forge test -vv`.

## 3. Docs & developer experience

- [ ] **Align the dependency setup instructions.** `README.md` omits the submodule command and runs `forge install` without the `--no-commit` flag used by `scripts/bootstrap.sh`. Document one recommended path and state the Foundry version it was tested with.
  - Verify: follow the README exactly in a fresh clone, ending with `forge test -vv`.
- [ ] **Fix the OpenZeppelin pin.** The README and bootstrap script name `v5.0.2`, but the committed submodule is `9a02119` (OpenZeppelin `master`, after `v4.8.0`), which needs solc 0.8.24+. On 2026-12-22 a recursive clone failed `forge test -vv` to compile under solc 0.8.20, while a scratch copy on `v5.0.2` passed 23/23. Proposed: re-pin `lib/openzeppelin-contracts` to `v5.0.2` (or change the documented version and solc together).
  - Verify: after initializing submodules, compare `git -C lib/openzeppelin-contracts rev-parse HEAD` with `git -C lib/openzeppelin-contracts rev-parse 'v5.0.2^{commit}'` (fetch tags if needed).
- [ ] **Document the quote functions and integration limits in `README.md`.** It covers `buy` and `sell` but not `spot`, `quoteBuy`, `quoteSell`, or `quoteBuyShares`. Include the undershoot behavior and the lack of slippage protection.
  - Verify: manually compare each statement with `src/TidepoolHub.sol`; `forge test --match-test quote -vv`.

## 4. Proposed improvements

These are proposals, not defects or committed scope. Buffer, Staker, and deploy scripts are out of scope per `README.md`.

- [ ] **Proposal: add slippage protection (needs decision).** `buy` and `sell` accept no minimum output or deadline, so execution can differ from an earlier quote. Agree on the interface first, including whether the existing signatures stay.
  - Verify: tests for the exact limit, limit missed, and another user trading between quote and execution; `forge test -vv`.
- [ ] **Proposal: add a CI workflow.** The repo has none. Run the tests on pull requests with submodules checked out, a pinned Foundry version, and no secrets or deploy steps.
  - Verify: the workflow's `forge test -vv` step passes on the PR.

## Run log

| Date | Task | Branch / PR | Verification | Notes |
|---|---|---|---|---|
