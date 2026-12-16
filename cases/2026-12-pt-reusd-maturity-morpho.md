# PT-reUSD at maturity on Morpho, where the debt went

Read at six Ethereum blocks, from 26,545,882 on 3 December 2026 to 26,605,466 on 11 December 2026.

## Summary

PT-reUSD-10DEC2026 matured on 10 December 2026 at 00:00 UTC. At that block it still backed 96.81M of debt in two Morpho markets, one in USDC and one in USDT, both at 91.5% LLTV.

Twenty four hours later the debt was 33.38M. Two thirds of it had closed in one day, and there is no `Liquidate` event in either market between the first and the last block I read.

Most of what was repaid did not leave Morpho. Of the 130 addresses that repaid, 26 borrowed again in the same hours against the next PT-reUSD or against reUSD itself. Those 26 repaid 38.4M and borrowed 39.4M.

So a monitor that watches liquidations saw nothing that day, and a monitor that watches the debt of one market saw it fall by two thirds. Neither shows that more than half of it reappeared in other markets of the same issuer.

## The six readings

Debt open in the two markets, USDC and USDT added one to one.

- Seven days before, block 26,545,882. 119.72M.
- One day before, block 26,588,910. 102.62M.
- Maturity, block 26,596,070. 96.81M.
- Twelve hours after, block 26,599,656. 46.98M.
- Twenty four hours after, block 26,603,250. 33.38M.
- Last reading, block 26,605,466, 11 December at 07:26 UTC. 30.37M.

The PT held by the Morpho contract fell from 150.62M to 37.39M over the same blocks. The market oracle returned 0.9978 seven days before and exactly 1 from maturity on.

In the week before maturity the debt fell by 22.9M. In the twelve hours after it fell by 49.8M. Borrowers waited for the date.

## Who repaid and what they did next

Between maturity and the last reading 130 addresses repaid 66.45M in the two markets.

26 of them also borrowed in that window. They repaid 38.42M and borrowed 39.43M, of which 24.47M against PT-reUSD-20MAY2027 and 14.97M against reUSD.

The other 104 addresses repaid 28.03M and did not borrow in those markets in the window.

## How this compares with August

In August an earlier PT-reUSD saw [33 liquidations in 14 minutes](2026-08-pt-reusd-liquidations-morpho.md) on Morpho. In December the same kind of collateral reached its date with close to 100M of debt open and no liquidation at all. The exit this time was the maturity, not a pool and not a liquidator.

## What this does not say

It does not say the same collateral was rolled. The link between a repayment and a new borrow is the address and the window, nothing more.

It does not say the exit is over. 30.37M was still open at the last block, against a PT that no longer earns anything.

What I am still trying to work out is what the lenders of those two markets could withdraw during the twelve hours in which half of the debt came back.

## Limits

Six blocks. Borrows are gross, taken from events, and an address can repay again inside the window. I did not follow the PT after it left Morpho, so I do not know how much was redeemed with the issuer and how much was sold.

## Method

Every figure is a contract read at the block or an event of the window, the same on two public nodes, mainnet.gateway.tenderly.co and rpc.mevblocker.io.

- Morpho Blue `0xBBBBBbbB…EFFCb` (`market`, `idToMarketParams`), markets `0x1e9d6146…fc64` (USDC) and `0x6acd1885…14ca` (USDT), and the oracle of each market (`price`).
- PT-reUSD-10DEC2026 (`balanceOf` of the Morpho contract).
- `Repay`, `Borrow` and `Liquidate` events of Morpho Blue between blocks 26,596,070 and 26,605,466, and `Liquidate` back to block 26,545,882.
