# CARRY on Morpho, collateral that only approved addresses can receive

Read at Ethereum block 26,676,950 on 21 December 2026 at 06.24 UTC.

## Summary

CARRY is the receipt token of the Vault Street Carry vault. It is posted as collateral in one Morpho market, which lends USDC against it with a liquidation threshold of 77%. At the block read the market held 2.66M CARRY, 72.8% of all the CARRY that exists, against 1.79M USDC of debt.

The token only moves to addresses on its issuer's whitelist. A transfer of 1 CARRY from Morpho to an address picked at random is refused by the token contract. A Morpho liquidation pays the liquidator by sending the collateral to whoever calls it. So in this market a liquidation can only be completed by an address the issuer has approved beforehand.

## What the issuer says

The issuer's page for CARRY describes the transfer model as permissioned, whitelisted addresses only. Its terms, last updated on 31 July 2026, ask holders not to transfer the token unless "the proposed transferee has been added to the whitelist in accordance with the Platform procedures".

Redemption is with the issuer, in USDC, once a month. Requests close at 00.00 UTC on the 27th and are settled by the 5th of the following month, with up to 20 business days more in periods of stress. A faster route exists for up to 10% of the vault's net asset value per month, on a best efforts basis.

## What the chain says

- I simulated a transfer of 1 CARRY out of the Morpho contract at the block read. To two addresses with no history it reverts with the error `0xdf17e316` followed by the destination address. The public signature database resolves that selector to `NotWhitelisted(address)`. From Morpho to Morpho it returns true. So Morpho is on the whitelist and the check is on the receiver.
- The market holds 1,998,183 USDC supplied and 1,789,306 borrowed, 89.5% used. Its oracle prices one CARRY at 1.0327 USDC, which values the collateral at 2.75M.
- Five positions hold all the collateral. Three of them hold 98.7% of it and borrow at 66.1%, 65.9% and 61.5% of its value. The largest would reach the threshold with a fall of about 14% in the price the oracle reports.
- One contract supplies all the USDC but one dollar.
- The market was created at block 25,831,858 on 25 August 2026. No position has been liquidated in it since.

## The question

Is there an address on the whitelist that would liquidate?

If there is, the market works like any other, with a shorter list of liquidators. If there is not, a position that crosses the threshold stays open until the issuer approves someone, and whoever takes the collateral then leaves through the monthly redemption. I could not tell which of the two it is from the chain.

## What this does not say

It does not say the market is in trouble. The three large positions are 11 to 15 points below the threshold and nothing has been liquidated in four months. It does not say the design is wrong either. A token that only approved holders can receive is what the issuer's terms describe, and the lender may know exactly who would liquidate. It says that the answer is not visible from outside.

## Limits

One block. I simulated transfers, I did not see a real liquidation succeed or fail. I did not read the whitelist itself, so I do not know how many addresses are on it or whether any of them runs a liquidation bot. I did not look at who the five borrowers or the lender are. The issuer's terms were read on 21 December 2026 and can change.

## Method

- Morpho Blue `0xBBBB…FFCb`, market `0x6abf4d2e…`, `idToMarketParams`, `market` and `position` at block 26,676,950.
- CARRY `0xF05F7Ab9…D004`, `totalSupply` and `balanceOf` Morpho. `eth_call` of `transfer` sent from the Morpho address, to two unused addresses and to Morpho itself.
- Oracle `0xc78bcc29…`, `price`.
- Every call on the public Tenderly and publicnode nodes, with the same result on both.
- `Liquidate` logs of the market from block 25,831,858 to block 26,676,950, read on the public Tenderly and MEV Blocker nodes with the same result. As a control, the same request without the market filter returns 30 events of other markets on each node over the last 10,000 blocks.
- Issuer documents at docs.vaultstreet.com, the CARRY overview, the terms of service and the vault schedule for CARRY.
