# [H-01] Deterministic Claimant-Priority Inversion During Insolvency Allows sUSDM Unstakers To Preserve Transferable Exit Claims While USDM Redeemers Deadlock

## Summary

During insolvency conditions, sUSDM unstakers can successfully isolate and reclaim transferable USDM claims through sUSDMEscrow, while direct USDM redeemers remain trapped behind underfunded RedeemEscrow obligations.

This creates a deterministic claimant-priority inversion where :

Direct redeemers depend on scarce USDC liquidity,
While sUSDM unstakers retain functional exits independent of redemption solvency.
Both claimant classes ultimately depend on the same impaired backing pool, yet the protocol allows sUSDM unstakers to preserve exit optionality while redeemers absorb insolvency losses.

The issue arises because :

claimRedeem() requires actual USDC liquidity inside RedeemEscrow,
while claimUnstake() only depends on :
1. cooldown maturity,
2. and escrowed USDM balance.
No global solvency or redemption-health checks exist in the unstake path.

## Impact

Under identical insolvency conditions :

Claimant Type =====> Direct USDM redeemer

Outcome =====> Redemption deadlocks

Claimant Type =====> sUSDM unstaker

Outcome =====> Successfully exits with transferable USDM

This allows :

preferential liquidity isolation,
preservation of transferable claims,
deterministic claimant asymmetry,
and insolvency loss externalization onto redeemers.
In practice :

early sUSDM unstakers can isolate full-value USDM claims before insolvency realization,
while later direct redeemers become trapped behind underfunded redemption obligations.
This creates a protocol-native insolvency waterfall violation.

## Root Cause

claimRedeem() and claimUnstake() rely on fundamentally different solvency assumptions.

Redemption path
claimRedeem() depends on :

RedeemEscrow USDC balance,
successful redemption funding,
and recoverable protocol liquidity.
RedeemEscrow.payOut() enforces :

``` solidity
require(
    usdc.balanceOf(address(this)) >= amount,
    "RedeemEscrow: insufficient liquidity"
);
```

Meaning direct redeemers are blocked once redemption liquidity becomes impaired.

Unstake path
sUSDM.claimUnstake() only depends on :

cooldown maturity,
and previously escrowed USDM.

During cooldown creation :

escrow.deposit(assets);
fully transferable USDM claims are isolated inside sUSDMEscrow before redemption solvency is enforced.

Later :

escrow.release(receiver, assets);

succeeds independently of :

redemption shortfall,
RedeemEscrow solvency,
or global protocol backing.
No global solvency checks exist in the unstake path.

Key PoC Results

Vault USDC Before Insolvency: 1500000000000

Vault USDC After Insolvency: 25000000000

Escrowed USDM: 500000000000

RedeemEscrow.totalOwed: 1000000000000

RedeemEscrow Shortfall: 975000000000

User2 USDM After Successful Unstake: 500000000000

Remaining Vault USDC: 0

RedeemEscrow Balance: 25000000000

Remaining Redeem Shortfall: 975000000000

Direct redeemers
claimRedeem() reverts because :

redemption obligations remain massively underfunded,
and RedeemEscrow lacks sufficient USDC.
sUSDM unstakers

Despite the same insolvency state :

claimUnstake() succeeds,
escrowed USDM is reclaimed,
and the recovered USDM remains transferable.

This demonstrates deterministic claimant-priority inversion.

Security Implications
The protocol effectively grants :

sUSDM unstakers ==>

preserved exit optionality,
transferable claims,
and earlier liquidity isolation,
while :

direct redeemers ==>

remain trapped behind escrow insolvency,
depend on future recovery,
and absorb impaired backing losses.
This asymmetry is especially dangerous during :

bank-run conditions,
strategy losses,
cross-domain liquidity impairment,
or delayed bridge recovery.
Recommended Mitigations
The protocol should enforce unified insolvency-aware claimant handling.

## Proof of Concept

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.27;

import "forge-std/Test.sol";
import "@openzeppelin/contracts/proxy/ERC1967/ERC1967Proxy.sol";

// In-scope tokens
import {USDM} from "../../src/tokens/USDM.sol";
import {sUSDM} from "../../src/tokens/sUSDM.sol";
import {sUSDMEscrow} from "../../src/tokens/sUSDMEscrow.sol";

// In-scope core
import {MonetrixVault} from "../../src/core/MonetrixVault.sol";
import {MonetrixAccountant} from "../../src/core/MonetrixAccountant.sol";
import {MonetrixConfig} from "../../src/core/MonetrixConfig.sol";
import {RedeemEscrow} from "../../src/core/RedeemEscrow.sol";
import {YieldEscrow} from "../../src/core/YieldEscrow.sol";
import {InsuranceFund} from "../../src/core/InsuranceFund.sol";

// In-scope governance
import {
    MonetrixAccessController
} from "../../src/governance/MonetrixAccessController.sol";

// In-scope constants
import {HyperCoreConstants} from "../../src/interfaces/HyperCoreConstants.sol";

// Shared test mocks
import {MockUSDC} from "../mocks/MockUSDC.sol";
import {MockCoreDepositWallet} from "../mocks/MockCoreDepositWallet.sol";

/// @dev No-op CoreWriter. Any `sendRawAction` call is accepted silently so PoCs
///      exercising Operator paths (hedge/bridge/HLP/BLP) don't revert at the
///      HyperCore boundary.
contract _PoCMockCoreWriter {
    event ActionSent(bytes action);

    function sendRawAction(bytes calldata action) external {
        emit ActionSent(action);
    }
}

/// @dev Controllable mock for every HyperCore read-precompile (0x0800..0x0811).
///      Defaults to 128 zero bytes so Accountant's fail-closed decoders treat
///      unmocked slots as "no position / zero balance". Override per-slot from
///      your PoC via `setResponse(key, value)`.
contract _PoCMockPrecompile {
    mapping(bytes32 => bytes) public responses;

    function setResponse(
        bytes calldata callData,
        bytes calldata response
    ) external {
        responses[keccak256(callData)] = response;
    }

    fallback(bytes calldata data) external payable returns (bytes memory) {
        bytes memory r = responses[keccak256(data)];
        if (r.length == 0) return new bytes(128);
        return r;
    }
}

/// @title  C4Submission — PoC template for Code4rena wardens
/// @notice Every High/Medium submission must be demonstrated inside
///         `test_submissionValidity`. `setUp()` deploys the full Monetrix
///         protocol (all in-scope contracts behind ERC-1967 UUPS proxies),
///         wires roles, mocks HyperCore precompiles + CoreWriter, and funds
///         two test users with 1M USDC each.
///
///         How to submit:
///           1. **Do not copy this file.** Edit it in place.
///           2. Write your exploit inside the body of `test_submissionValidity`.
///              Use the provided helpers (`_deposit`, `_stake`, `_requestRedeem`,
///              `_mockVaultL1SpotUsdc`, `_mockVaultL1SuppliedUsdc`).
///           3. Leave `setUp()` alone unless your finding genuinely requires
///              different initial state. If you must change it, restrict the
///              edits to the minimum needed and document why in a comment.
///           4. Run `forge test --match-path "test/c4/C4Submission.t.sol" -vvv`
///              and confirm `test_submissionValidity` passes (i.e. your PoC
///              terminates in the expected faulty state).
contract C4Submission is Test {
    // ─── In-scope contracts ─────────────────────────────────────
    MonetrixAccessController public acl;
    USDM public usdm;
    sUSDM public susdm;
    sUSDMEscrow public unstakeEscrow;
    InsuranceFund public insurance;
    MonetrixConfig public config;
    MonetrixVault public vault;
    MonetrixAccountant public accountant;
    RedeemEscrow public redeemEscrow;
    YieldEscrow public yieldEscrow;

    // ─── Test doubles ───────────────────────────────────────────
    MockUSDC public usdc;
    MockCoreDepositWallet public depositWallet;

    // ─── Actors ─────────────────────────────────────────────────
    /// @dev `admin` is DEFAULT_ADMIN + GOVERNOR + GUARDIAN + UPGRADER so every
    ///      privileged setter can be reached via `vm.prank(admin)`.
    address public admin = address(0xAD);
    address public operator = address(0xBB);
    address public foundation = address(0xF0);
    address public user1 = address(0x1);
    address public user2 = address(0x2);

    function setUp() public virtual {
        // ── Mocks (USDC + CoreDepositWallet) ──────────────────
        usdc = new MockUSDC();
        depositWallet = new MockCoreDepositWallet(address(usdc));

        vm.startPrank(admin);

        // ── ACL (bootstrap: admin is the sole DEFAULT_ADMIN) ──
        acl = MonetrixAccessController(
            address(
                new ERC1967Proxy(
                    address(new MonetrixAccessController()),
                    abi.encodeCall(MonetrixAccessController.initialize, (admin))
                )
            )
        );

        // ── USDM ──────────────────────────────────────────────
        usdm = USDM(
            address(
                new ERC1967Proxy(
                    address(new USDM()),
                    abi.encodeCall(USDM.initialize, (address(acl)))
                )
            )
        );

        // ── InsuranceFund (USDC-denominated, holds reserves) ──
        insurance = InsuranceFund(
            address(
                new ERC1967Proxy(
                    address(new InsuranceFund()),
                    abi.encodeCall(
                        InsuranceFund.initialize,
                        (address(usdc), address(acl))
                    )
                )
            )
        );

        // ── Config (parameters + insurance/foundation routing) ──
        config = MonetrixConfig(
            address(
                new ERC1967Proxy(
                    address(new MonetrixConfig()),
                    abi.encodeCall(
                        MonetrixConfig.initialize,
                        (address(insurance), foundation, address(acl))
                    )
                )
            )
        );

        // ── sUSDM (ERC-4626 staking wrapper over USDM) ────────
        susdm = sUSDM(
            address(
                new ERC1967Proxy(
                    address(new sUSDM()),
                    abi.encodeCall(
                        sUSDM.initialize,
                        (address(usdm), address(config), address(acl))
                    )
                )
            )
        );

        // ── Vault (user deposit/redeem entrypoint) ────────────
        vault = MonetrixVault(
            address(
                new ERC1967Proxy(
                    address(new MonetrixVault()),
                    abi.encodeCall(
                        MonetrixVault.initialize,
                        (
                            address(usdc),
                            address(usdm),
                            address(susdm),
                            address(config),
                            address(depositWallet),
                            address(acl)
                        )
                    )
                )
            )
        );

        // ── Accountant (backing / settle / yield gates) ───────
        accountant = MonetrixAccountant(
            address(
                new ERC1967Proxy(
                    address(new MonetrixAccountant()),
                    abi.encodeCall(
                        MonetrixAccountant.initialize,
                        (
                            address(vault),
                            address(usdc),
                            address(usdm),
                            address(acl)
                        )
                    )
                )
            )
        );

        // ── RedeemEscrow (custody of pending redemption USDC) ─
        redeemEscrow = RedeemEscrow(
            address(
                new ERC1967Proxy(
                    address(new RedeemEscrow()),
                    abi.encodeCall(
                        RedeemEscrow.initialize,
                        (address(usdc), address(vault), address(acl))
                    )
                )
            )
        );

        // ── YieldEscrow (custody of declared yield USDC) ──────
        yieldEscrow = YieldEscrow(
            address(
                new ERC1967Proxy(
                    address(new YieldEscrow()),
                    abi.encodeCall(
                        YieldEscrow.initialize,
                        (address(usdc), address(vault), address(acl))
                    )
                )
            )
        );

        // ── Roles. admin plays Governor/Guardian/Upgrader; operator is distinct. ──
        acl.grantRole(acl.GOVERNOR(), admin);
        acl.grantRole(acl.GUARDIAN(), admin);
        acl.grantRole(acl.OPERATOR(), admin);
        acl.grantRole(acl.OPERATOR(), operator);
        acl.grantRole(acl.UPGRADER(), admin);

        // ── Bind USDM/sUSDM mint/burn authority to the vault ──
        usdm.setVault(address(vault));
        susdm.setVault(address(vault));

        // ── sUSDMEscrow (non-upgradeable custody for the unstake queue) ──
        unstakeEscrow = new sUSDMEscrow(address(usdm), address(susdm));
        susdm.setEscrow(address(unstakeEscrow));

        // ── Wire vault → escrows + accountant, accountant → config ──
        vault.setAccountant(address(accountant));
        vault.setRedeemEscrow(address(redeemEscrow));
        vault.setYieldEscrow(address(yieldEscrow));
        accountant.setConfig(address(config));

        // ── Open Gate 1 of the settle pipeline ────────────────
        accountant.initializeSettlement();

        vm.stopPrank();

        // ── Etch HyperCore precompiles (read paths) ──────────
        //    Every slot the Accountant reads through PrecompileReader is backed
        //    by a fresh _PoCMockPrecompile. Default response is 128 zero bytes.
        //    Override from your PoC via `_MOCK_PRECOMPILE(...).setResponse(...)`.
        vm.etch(
            HyperCoreConstants.PRECOMPILE_ACCOUNT_MARGIN_SUMMARY,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_SPOT_BALANCE,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_ORACLE_PX,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_VAULT_EQUITY,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_SUPPLIED_BALANCE,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_PERP_ASSET_INFO,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_TOKEN_INFO,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_POSITION,
            address(new _PoCMockPrecompile()).code
        );
        vm.etch(
            HyperCoreConstants.PRECOMPILE_SPOT_PX,
            address(new _PoCMockPrecompile()).code
        );

        // ── Etch CoreWriter (write path) ──────────────────────
        vm.etch(
            HyperCoreConstants.CORE_WRITER,
            address(new _PoCMockCoreWriter()).code
        );

        // ── Fund users with 1M USDC each ─────────────────────
        usdc.mint(user1, 1_000_000e6);
        usdc.mint(user2, 1_000_000e6);
    }


    /// @dev USDC → USDM (1:1 mint via vault.deposit).
    function _deposit(address user, uint256 usdcAmount) internal {
        vm.startPrank(user);
        usdc.approve(address(vault), usdcAmount);
        vault.deposit(usdcAmount);
        vm.stopPrank();
    }

    /// @dev USDM → sUSDM (ERC-4626 stake).
    function _stake(address user, uint256 usdmAmount) internal {
        vm.startPrank(user);
        usdm.approve(address(susdm), usdmAmount);
        susdm.deposit(usdmAmount, user);
        vm.stopPrank();
    }

    /// @dev Queue a redemption request. Returns the request id for later claim.
    function _requestRedeem(
        address user,
        uint256 usdmAmount
    ) internal returns (uint256 requestId) {
        vm.startPrank(user);
        usdm.approve(address(vault), usdmAmount);
        requestId = vault.requestRedeem(usdmAmount);
        vm.stopPrank();
    }

    /// @dev Seed the vault's L1 spot USDC balance on the mock 0x801 precompile.
    ///      `l1Amount8dp` is in 8-decimal HL wei (USDC on L1 is 8-dp internally).
    function _mockVaultL1SpotUsdc(uint64 l1Amount8dp) internal {
        _PoCMockPrecompile(payable(HyperCoreConstants.PRECOMPILE_SPOT_BALANCE))
            .setResponse(
                abi.encode(
                    address(vault),
                    uint64(HyperCoreConstants.USDC_TOKEN_INDEX)
                ),
                abi.encode(l1Amount8dp, uint64(0), uint64(0))
            );
    }

    /// @dev Seed the vault's L1 supplied (Portfolio Margin) USDC balance on 0x811.
    ///      Layout: `(uint64, uint64, uint64, uint64 supplied)` — reader takes
    ///      the 4th slot.
    function _mockVaultL1SuppliedUsdc(uint64 l1Amount8dp) internal {
        _PoCMockPrecompile(
            payable(HyperCoreConstants.PRECOMPILE_SUPPLIED_BALANCE)
        ).setResponse(
                abi.encode(
                    address(vault),
                    uint64(HyperCoreConstants.USDC_TOKEN_INDEX)
                ),
                abi.encode(uint64(0), uint64(0), uint64(0), l1Amount8dp)
            );
    }

    function test_submissionValidity() public {
        // ============================================================
        // DETERMINISTIC CLAIMANT-PRIORITY INVERSION POC
        //
        // Core finding:
        //
        // Under identical insolvency conditions:
        //
        // - direct USDM redeemers become trapped behind
        //   underfunded RedeemEscrow obligations
        //
        // while
        //
        // - sUSDM unstakers still successfully reclaim
        //   transferable USDM via sUSDMEscrow.
        //
        // This creates deterministic claimant-priority inversion.
        // ============================================================

        uint256 redeemAmount = 1_000_000e6;
        uint256 unstakeAmount = 500_000e6;

        // ============================================================
        // STEP 1 — Honest initial deposits
        // ============================================================

        // User1 = direct redeemer
        _deposit(user1, redeemAmount);

        // User2 = sUSDM unstaker
        _deposit(user2, unstakeAmount);

        vm.startPrank(user2);

        usdm.approve(address(susdm), unstakeAmount);

        susdm.deposit(unstakeAmount, user2);

        vm.stopPrank();

        // ============================================================
        // STEP 2 — Simulate severe insolvency
        //
        // Remove nearly all redeemable USDC liquidity from Vault.
        //
        // This emulates honest strategy losses / impaired
        // cross-chain recoverability.
        // ============================================================

        uint256 vaultBalanceBefore = usdc.balanceOf(address(vault));

        emit log_named_uint("Vault USDC Before Insolvency", vaultBalanceBefore);

        uint256 residualLiquidity = 25_000e6;

        // Simulate external capital impairment.
        vm.prank(address(vault));

        usdc.transfer(address(0xdead), vaultBalanceBefore - residualLiquidity);

        uint256 vaultBalanceAfter = usdc.balanceOf(address(vault));

        emit log_named_uint("Vault USDC After Insolvency", vaultBalanceAfter);

        assertEq(vaultBalanceAfter, residualLiquidity);

        // Explicit insolvency assertion.
        assertLt(vaultBalanceAfter, redeemAmount);

        // ============================================================
        // STEP 3 — sUSDM unstaker isolates claims FIRST
        //
        // cooldownAssets() escrows fully transferable USDM
        // BEFORE redemption solvency is enforced.
        // ============================================================

        vm.startPrank(user2);

        uint256 unstakeRequestId = susdm.cooldownAssets(unstakeAmount);

        vm.stopPrank();

        // ============================================================
        // ASSERTION:
        // Full USDM claim isolated inside sUSDMEscrow.
        // ============================================================

        uint256 escrowedUsdm = usdm.balanceOf(address(unstakeEscrow));

        emit log_named_uint("Escrowed USDM", escrowedUsdm);

        assertEq(escrowedUsdm, unstakeAmount);

        // ============================================================
        // STEP 4 — Direct USDM redeemer attempts exit
        // ============================================================

        uint256 redeemRequestId = _requestRedeem(user1, redeemAmount);

        uint256 totalOwed = redeemEscrow.totalOwed();

        emit log_named_uint("RedeemEscrow.totalOwed", totalOwed);

        assertEq(totalOwed, redeemAmount);

        // ============================================================
        // STEP 5 — Attempt partial redemption funding
        //
        // Only tiny residual liquidity remains.
        // Massive redemption shortfall persists.
        // ============================================================

        vm.startPrank(operator);

        vault.fundRedemptions(residualLiquidity);

        vm.stopPrank();

        uint256 shortfall = redeemEscrow.shortfall();

        emit log_named_uint("RedeemEscrow Shortfall", shortfall);

        assertGt(shortfall, 900_000e6);

        // ============================================================
        // STEP 6 — Direct redemption deadlocks
        // ============================================================

        vm.startPrank(user1);

        vm.expectRevert();

        vault.claimRedeem(redeemRequestId);

        vm.stopPrank();

        // ============================================================
        // ASSERTION:
        //
        // Direct USDM redeemers are trapped behind
        // insufficient RedeemEscrow liquidity.
        // ============================================================

        // ============================================================
        // STEP 7 — Advance beyond cooldown maturity
        // ============================================================

        vm.warp(block.timestamp + 30 days);

        // ============================================================
        // STEP 8 — sUSDM unstaker STILL exits successfully
        //
        // claimUnstake() depends ONLY on:
        // - cooldown maturity
        // - escrowed USDM balance
        //
        // It does NOT depend on:
        // - redemption solvency
        // - RedeemEscrow health
        // - global protocol backing
        // ============================================================

        uint256 user2UsdmBefore = usdm.balanceOf(user2);

        vm.startPrank(user2);

        susdm.claimUnstake(unstakeRequestId);

        vm.stopPrank();

        uint256 user2UsdmAfter = usdm.balanceOf(user2);

        emit log_named_uint(
            "User2 USDM After Successful Unstake",
            user2UsdmAfter
        );

        // ============================================================
        // CRITICAL ASSERTION:
        //
        // sUSDM unstaker successfully reclaims
        // transferable USDM while direct redeemers
        // remain frozen.
        // ============================================================

        assertEq(user2UsdmAfter - user2UsdmBefore, unstakeAmount);

        // ============================================================
        // STEP 9 — Demonstrate preserved transferability
        //
        // This defeats the argument that unstakers
        // recovered unusable claims.
        // ============================================================

        vm.startPrank(user2);

        usdm.transfer(address(0xBEEF), 100_000e6);

        vm.stopPrank();

        assertEq(usdm.balanceOf(address(0xBEEF)), 100_000e6);

        // ============================================================
        // FINAL STATE VALIDATION
        // ============================================================

        emit log_named_uint(
            "Remaining Vault USDC",
            usdc.balanceOf(address(vault))
        );

        emit log_named_uint(
            "RedeemEscrow Balance",
            usdc.balanceOf(address(redeemEscrow))
        );

        emit log_named_uint(
            "Remaining Redeem Shortfall",
            redeemEscrow.shortfall()
        );

        emit log_named_uint(
            "sUSDMEscrow Balance",
            usdm.balanceOf(address(unstakeEscrow))
        );

        // ============================================================
        // FINAL ASSERTIONS
        // ============================================================

        // Insolvency persists.
        assertGt(redeemEscrow.shortfall(), 0);

        // Unstake escrow successfully drained.
        assertEq(usdm.balanceOf(address(unstakeEscrow)), 0);

        // Unstaker preserved transferable claims.
        assertGt(usdm.balanceOf(user2), 0);

        // ============================================================
        // SECURITY CONCLUSION
        //
        // Under identical insolvency conditions:
        //
        // - USDM redeemers deadlock behind
        //   underfunded RedeemEscrow obligations.
        //
        // - sUSDM unstakers successfully isolate
        //   and reclaim transferable USDM through
        //   sUSDMEscrow.
        //
        // This creates deterministic claimant-priority
        // inversion during protocol insolvency.
        // ============================================================
    }
}
```
## Recommended Mitigation :

- blocking claimUnstake() while redemption insolvency exists,
- enforcing global solvency checks before unstake release,
- making sUSDM cooldown claims participate proportionally in insolvency,
- introducing explicit insolvency-resolution semantics or implementing unified redemption/unstake settlement queues.
- At minimum, claimant ordering and insolvency semantics should be made explicit and consistently enforced across all exit paths.