# [M-01] Withdrawal of Settled Supply Does Not Reduce the Daily Debt Quota


## Summary

Withdrawing settled lender supply reduces the vault’s current supply-relative borrowing capacity, but does not update the already cached dailyDebtIncreaseLimitLeft. As a result, a borrower can exceed the daily debt quota implied by the remaining settled supply until the quota is recalculated, weakening the intended supply-relative debt-increase safeguard.

## Finding Description

V4Vault calculates the daily debt quota from settled supply through _calculateDailyLimit(), which uses _settledLentAssets() and MAX_DAILY_DEBT_INCREASE_X32.

However, _withdraw() updates lender shares, transfers the withdrawn assets, and adjusts dailyLendNetInflow without recalculating the cached dailyDebtIncreaseLimitLeft.

The quota is recalculated by _resetDailyDebtIncreaseLimit() only when explicitly forced or when the UTC day changes. The borrow() path calls this function with force = false, so a borrow later on the same day can continue using the quota calculated before the withdrawal.

This creates the following sequence :

1. The vault begins with 1,000 units of settled supply, and the daily debt quota is approximately 100 units (10%).

2. A lender withdraws 900 units of settled supply, leaving 100 units.

3. The cached daily debt quota remains approximately 100 units, although recalculating it from the remaining settled supply would produce approximately 10 units.

4. A borrower can borrow 90 units in the same UTC day because the amount is below the stale quota, even though it is substantially above the quota implied by the remaining supply.

The production code therefore fails to keep this supply-relative limit synchronized with settled-supply withdrawals. The source comments describe withdrawals of settled supply as shrinking the relevant bounds immediately, which supports the intended behavior.

This finding concerns the daily debt-increase quota, not the separate per-token concentration limit. The proof of concept disables the separate supply-relative per-token cap to isolate the daily-quota issue.

The global debt limit, available liquidity, authorization, and collateral-health checks continue to apply. The issue is that the daily debt-increase safeguard can permit borrowing above its intended current-supply-based threshold, not that those other checks are necessarily bypassed.

Relevant implementation locations :

- src/vault/V4Vault.sol — _withdraw() : updates supply and dailyLendNetInflow but does not reconcile the daily debt quota.

- src/vault/V4Vault.sol — borrow() : calls _resetDailyDebtIncreaseLimit(newLendExchangeRateX96, false) before enforcing dailyDebtIncreaseLimitLeft.

- src/vault/V4Vault.sol — _settledLentAssets() and _calculateDailyLimit() : derive the supply-relative limit.

- src/vault/V4Vault.sol — _resetDailyDebtIncreaseLimit() : recalculates the stored quota only when forced or when the UTC day changes.

## Impact Explanation

The daily debt-increase quota no longer reliably enforces the configured supply-relative borrowing threshold after settled supply is withdrawn.

In the proof of concept, settled supply falls from 1,000 units to 100 units. The corresponding 10% quota falls from approximately 100 units to approximately 10 units, but the cached quota remains approximately 100 units. A 90-unit borrow can therefore succeed against the stale quota.

This permits materially greater same-day debt growth than the remaining supply-based threshold allows. It weakens a protocol risk-control mechanism intended to limit debt increases relative to settled lender supply.

The demonstrated impact is a bypass of the intended daily debt quota. The proof of concept does not establish an automatic loss of funds, insolvency, or a bypass of the global debt limit or collateral-health checks; those should not be claimed as direct consequences without additional evidence.

## Likelihood Explanation

The sequence does not require a privileged or malicious administrator. A lender can withdraw settled supply through the normal withdrawal path, and a borrower with an authorized position can subsequently attempt to borrow within the same UTC day.

The stale value persists because the withdrawal does not recalculate the daily debt quota and the next ordinary borrow does not force a recalculation while the stored reset day remains current. The issue is therefore reproducible whenever a qualifying withdrawal reduces settled supply and a subsequent borrow relies on the still-higher cached quota. The practical amount that can be borrowed remains bounded by the vault’s other applicable checks, including liquidity, global debt limits, and collateral health.

## Proof of Concept

Add the following regression test to test/vault/V4VaultTemporaryDepositCap.t.sol. It isolates the daily-quota behavior by disabling the separate supply-relative per-token cap.

1. Primary exploit test : Demonstrates that withdrawing settled supply leaves the quota stale and that a borrow exceeding the recalculated quota can succeed.

```
function testV4LE127_WithdrawalOfSettledSupplyLeavesDailyDebtQuotaStale() public {
        // Establish a 10% daily debt quota with no minimum.
        // The initial 1000e18 supply is fully settled.
        vault.setLimits(0, 1e30, 1e30, 10e18, 0);

        // Implementation-defined sentinel:
        // _checkTokenDebtLimit() uses globalDebtLimit as the budget when the factor
        // equals type(uint32).max, and skips its supply-relative factor check.
        // This isolates the daily debt quota without removing collateral health checks.
        vault.setTokenConfig(token, COLLATERAL_FACTOR_X32, type(uint32).max);

        uint256 id = _createLoan(10e18);

        uint256 initialSupply = vault.totalSupply();
        uint256 debtLimitFactorX32 = vault.MAX_DAILY_DEBT_INCREASE_X32();
        uint256 initialQuota = initialSupply * debtLimitFactorX32 / Q32;
        uint32 quotaResetDay = vault.dailyDebtIncreaseLimitLastReset();

        assertEq(initialSupply, 1000e18, "precondition: initial settled supply");
        assertEq(vault.dailyDebtIncreaseLimitMin(), 0, "precondition: no quota minimum");
        assertEq(vault.dailyDebtIncreaseLimitLeft(), initialQuota, "initial quota should be 10% of supply");
        assertEq(vault.dailyLendNetInflow(), 0, "precondition: no unsettled inflow");

        // Withdraw 900e18 of settled supply, leaving 100e18.
        vm.prank(lender);
        vault.withdraw(900e18, lender, lender);

        uint256 remainingSupply = vault.totalSupply();
        uint256 quotaIfRecomputed = remainingSupply * debtLimitFactorX32 / Q32;

        assertEq(remainingSupply, 100e18, "withdrawal should leave 100e18 supply");
        assertEq(vault.dailyLendNetInflow(), 0, "withdrawal was from settled supply");
        assertEq(vault.dailyDebtIncreaseLimitLastReset(), quotaResetDay, "test must remain within the same UTC day");
        assertLt(quotaIfRecomputed, initialQuota, "remaining supply implies a smaller quota");

        // The daily debt quota has not been recalculated by the withdrawal.
        assertEq(
            vault.dailyDebtIncreaseLimitLeft(),
            initialQuota,
            "withdrawal leaves the previously established quota unchanged"
        );

        // Attempt a borrow that exceeds the quota implied by remaining supply,
        // but fits the still-stored daily quota.
        uint256 borrowAmount = 90e18;

        assertGt(borrowAmount, quotaIfRecomputed, "borrow exceeds recalculated quota");
        assertGt(borrowAmount, quotaIfRecomputed * 8, "borrow exceeds eight times the recalculated quota");
        assertLe(borrowAmount, vault.dailyDebtIncreaseLimitLeft(), "borrow fits stale quota");
        assertGe(asset.balanceOf(address(vault)), borrowAmount, "vault cash must cover the borrow");
        assertGe(vault.globalDebtLimit(), borrowAmount, "global debt limit must not be the blocker");

        uint256 borrowerBalanceBefore = asset.balanceOf(borrower);

        _borrow(id, borrowAmount);

        assertEq(asset.balanceOf(borrower) - borrowerBalanceBefore, borrowAmount, "borrow should complete");
        assertEq(vault.dailyDebtIncreaseLimitLeft(), initialQuota - borrowAmount, "borrow consumes the stale quota");

        (uint256 debt,,,,) = vault.loanInfo(id);
        assertEq(debt, borrowAmount, "loan records the borrowed amount");
    }
```
2. Control test : Demonstrates that after a forced recalculation, the same borrow is rejected with DailyDebtIncreaseLimit().

```
function testV4LE127_RecalculatedDailyDebtQuotaBlocksOverQuotaBorrow() public {
        vault.setLimits(0, 1e30, 1e30, 10e18, 0);
        vault.setTokenConfig(token, COLLATERAL_FACTOR_X32, type(uint32).max);

        uint256 id = _createLoan(10e18);

        uint256 initialSupply = vault.totalSupply();
        uint256 debtLimitFactorX32 = vault.MAX_DAILY_DEBT_INCREASE_X32();
        uint256 initialQuota = initialSupply * debtLimitFactorX32 / Q32;

        assertEq(vault.dailyDebtIncreaseLimitLeft(), initialQuota, "initial quota");

        // Same withdrawal as the primary PoC.
        vm.prank(lender);
        vault.withdraw(900e18, lender, lender);

        uint256 remainingSupply = vault.totalSupply();
        uint256 quotaIfRecomputed = remainingSupply * debtLimitFactorX32 / Q32;

        assertEq(remainingSupply, 100e18, "remaining supply");
        assertEq(vault.dailyDebtIncreaseLimitLeft(), initialQuota, "quota remains stale before recalculation");

        // The test contract acts through the authorized configuration path.
        // setLimits() forces the daily quota to be recalculated.
        vault.setLimits(0, 1e30, 1e30, 10e18, 0);

        assertEq(
            vault.dailyDebtIncreaseLimitLeft(),
            quotaIfRecomputed,
            "forced reset should recalculate quota from remaining settled supply"
        );

        uint256 borrowAmount = 90e18;
        assertGt(borrowAmount, vault.dailyDebtIncreaseLimitLeft(), "borrow exceeds recalculated quota");

        uint256 borrowerBalanceBefore = asset.balanceOf(borrower);

        vm.prank(borrower);
        vm.expectRevert(abi.encodeWithSignature("DailyDebtIncreaseLimit()"));
        vault.borrow(id, borrowAmount);

        assertEq(asset.balanceOf(borrower), borrowerBalanceBefore, "reverted borrow must not transfer assets");
        assertEq(
            vault.dailyDebtIncreaseLimitLeft(),
            quotaIfRecomputed,
            "reverted borrow must not change the recalculated quota"
        );

        (uint256 debt,,,,) = vault.loanInfo(id);
        assertEq(debt, 0, "reverted borrow must not create debt");
    }
```

## Recommendation

Reconcile the daily debt quota when settled supply decreases during _withdraw(). The correction must preserve the day’s existing debt-increase accounting: simply force-resetting the quota to the full recalculated allowance on each withdrawal could inadvertently restore quota already consumed earlier that day.

A robust fix should maintain sufficient accounting to derive the current quota ceiling from settled supply and preserve borrowing/repayment usage under the protocol’s existing semantics. After the withdrawal, update the remaining allowance to reflect the reduced ceiling and current-day net debt-increase accounting, clamping the remaining allowance at zero when appropriate.

Add regression coverage for both cases :

1. A settled-supply withdrawal reduces the quota immediately, and a subsequent borrow above the revised quota reverts with DailyDebtIncreaseLimit().

2. A same-day deposit cannot increase the quota beyond the settled-supply-based limit, and repayment/withdrawal sequences preserve the intended quota accounting.

This fix should keep the daily debt quota consistent with the live settled-supply basis without resetting the daily borrowing allowance or weakening existing controls.


