# [M-01] Irreversible AML authorization consumption before async redemption finality causes operational liveness degradation and retry denial

## Target

https://etherscan.io/address/0x50AE1e4A612A4623b747aEeFb30aFBA82804e12c

**Asset Type :** Smart Contract

## Description

DedicatedVaultRouter.requestRedeem() irreversibly consumes replay-protected AML authorization at request creation time, before the
asynchronous redemption lifecycle reaches settlement finality.

Because redemption settlement is asynchronous and may remain pending for extended periods, users cannot retry identical redemption intents during operational degradation scenarios despite settlement not being finalized.

This creates an avoidable liveness and operational integrity issue where :

-   AML authorization is permanently consumed
-   redemption settlement remains pending or delayed
-   identical redemption intents cannot be retried
-   users are forced into timeout-based recovery paths or offchain AML reauthorization workflows.

The issue is particularly relevant because the protocol itself documents asynchronous issuer/redemption processing windows and delayed settlement behavior.

## Vulnerability Details

The router consumes AML authorization immediately upon successful redemption request creation :

``` solidity
usedSignatures[_messageHash] = true;
```

However, redemption completion is asynchronous and operationally dependent. The redemption lifecycle continues through :

-   redemption proxy deployment
-   downstream vault settlement
-   issuer-side processing
-   async redemption handling
-   timeout-based recovery mechanisms

During this period :

-   settlement finality is not guaranteed
-   operational delays/failures may occur naturally
-   users cannot retry identical intents because AML authorization has
    already been irreversibly consumed.

If users attempt to resubmit the same redemption request using the same
still-valid AML authorization, the request reverts with :

``` solidity
AmlSignatureAlreadyUsed()
```

even though the original redemption lifecycle has not finalized.

The protocol itself explicitly documents asynchronous redemption
processing windows and delayed issuer settlement behavior, meaning this
can occur during natural operational flow.

## Impact Details

This issue can cause :

-   operational redemption lockouts,
-   retry denial during async settlement degradation,
-   compliance workflow desynchronization,
-   forced timeout-based recovery flows,
-   unnecessary offchain AML reauthorization requirements,
-   degraded user liveness guarantees.

Importantly :

-   this does NOT directly cause theft of funds,
-   this does NOT rely on same-transaction rollback inconsistencies,
-   this does NOT require malicious governance,
-   this does NOT require oracle manipulation.

Instead, the issue arises from irreversible authorization consumption
occurring before async lifecycle finality is guaranteed.

## Proof of Concept

To run the test copy paste below test function inside the protocol test
suite file **DedicatedVaultRouter.js**

``` javascript
it("Should irreversibly consume AML authorization before async redemption lifecycle finality", async function () {
      const {
        router,
        nuvaVault,
        owner,
        user,
        amount,
        asset: routerAsset,
        amlSigner,
      } = await loadFixture(deployRouterFixture);

      const { redemptionProxyImplementation } = await loadFixture(
        deployRedemptionProxyFixture,
      );

      // ------------------------------------------------------------
      // Configure redemption proxy implementation
      // ------------------------------------------------------------
      await router
        .connect(owner)
        .setRedemptionProxyImplementation(
          await redemptionProxyImplementation.getAddress(),
        );

      const routerAddress = await router.getAddress();

      // ------------------------------------------------------------
      // Step 1:
      // User deposits successfully and receives vault shares
      // ------------------------------------------------------------
      const depositDeadline =
        (await ethers.provider.getBlock("latest")).timestamp + 3600;

      await routerAsset
        .connect(user)
        .approve(routerAddress, amount);

      const depositSignature = await signAML(
        amlSigner,
        routerAddress,
        user.address,
        amount,
        user.address,
        depositDeadline,
      );

      await router
        .connect(user)
        .deposit(
          amount,
          user.address,
          0n,
          0n,
          0n,
          depositSignature,
          depositDeadline,
        );

      const userShares = await nuvaVault.balanceOf(user.address);

      expect(userShares).to.be.gt(0n);

      // ------------------------------------------------------------
      // Step 2:
      // User approves router for redeem flow
      // ------------------------------------------------------------
      await nuvaVault
        .connect(user)
        .approve(routerAddress, userShares);

      // ------------------------------------------------------------
      // Step 3:
      // Generate valid AML redemption authorization
      // ------------------------------------------------------------
      const redeemDeadline =
        (await ethers.provider.getBlock("latest")).timestamp + 3600;

      const redeemSignature = await signRedeemAML(
        amlSigner,
        routerAddress,
        user.address,
        userShares,
        redeemDeadline,
      );

      // ------------------------------------------------------------
      // Step 4:
      // Redemption request succeeds.
      //
      // IMPORTANT:
      // AML authorization is permanently consumed here.
      //
      // However:
      // redemption settlement is asynchronous and NOT finalized.
      // ------------------------------------------------------------
      const tx = await router
        .connect(user)
        .requestRedeem(
          userShares,
          0n,
          redeemSignature,
          redeemDeadline,
        );

      const receipt = await tx.wait();

      const redemptionEvent = receipt.logs.find(
        (log) =>
          log.fragment &&
          log.fragment.name === "RedemptionRequested",
      );

      expect(redemptionEvent).to.not.equal(undefined);

      const redemptionProxy = redemptionEvent.args[1];

      expect(redemptionProxy).to.not.equal(
        ethers.ZeroAddress,
      );

      await expect(
        router
          .connect(user)
          .requestRedeem(
            userShares,
            0n,
            redeemSignature,
            redeemDeadline,
          ),
      ).to.be.revertedWithCustomError(
        router,
        "AmlSignatureAlreadyUsed",
      );

      await expect(
        router
          .connect(user)
          .sweepUserRedemption(redemptionProxy),
      ).to.be.revertedWithCustomError(
        router,
        "TimeoutNotReached",
      );

      expect(
        await router.redemptionProxyToUser(
          redemptionProxy,
        ),
      ).to.equal(user.address);
    });
```

## Recommended Mitigation

Consider delaying AML authorization consumption until :

-   redemption settlement finality,
-   successful downstream completion,
-   or irreversible lifecycle commitment.

Alternatively :

-   bind AML authorization to unique redemption request IDs,
-   allow retry semantics during pending settlement windows,
-   or implement explicit retry-safe authorization lifecycle management
    for asynchronous redemption flows.
