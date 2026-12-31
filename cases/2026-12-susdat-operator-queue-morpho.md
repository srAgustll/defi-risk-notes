# sUSDat on Morpho, an exit that waits for an operator and a fee that changes with the hour

Read at Ethereum block 26,700,667 on 24 December 2026 at 13.55 UTC, with earlier readings on 21, 22 and 23 December. Updated on 30 and 31 December with what happened over Christmas, in the sections before the limits.

## Summary

sUSDat is a vault token that takes USDat. It is posted as collateral in two Morpho markets, and its Pendle PT that matures on 14 January 2027 in a third. The three carry 3.05M of debt.

The contract does not let a holder redeem directly. A holder files a request, an operator processes it, and then the holder claims. The fee for that redemption is 0.1% while the vault is in what its code calls regular mode and 3% outside it. In the last seven days the vault was in regular mode for about 31 hours out of 168.

Nothing here is under stress. The positions I could see are far from liquidation. The note is about what a liquidator would hold if one of them were not.

## What the chain says

- The vault reports 25.50M USDat of total assets for 24.19M sUSDat, so one sUSDat is worth 1.0539 USDat. 25.01M of the assets, 98.1%, is the value the vault recognises in one module. 0.49M is USDat held at the vault.
- The verified code has `redeem` and `withdraw` switched off. The only way out is `requestRedeem`, which hands the shares to a queue contract. An address with the operator role then calls `processRequests`, and the holder calls `claim`.
- A request is skipped, not failed, when the vault holds less USDat than the request needs. It stays in the queue.
- The vault has three modes. In regular mode the redemption fee is 0.1%. In elevated mode it is 3%. In restricted mode no request is processed at all. Regular mode has to be authorised each time and the code caps one authorisation at eight hours. When it runs out the vault falls back to elevated by itself.
- In the last 50,400 blocks, seven days, regular mode was authorised five times, on 17, 18, 21, 22 and 23 December. Each started between 14.29 and 15.05 UTC and ran until 21.00 UTC. At the block read the vault was in elevated mode and the fee was 3%.
- Morpho holds 3.65M sUSDat, 15.1% of the supply, worth 3.85M USDat. It also holds 1.86M of the PT.
- The sUSDat / USDT market has a liquidation threshold of 86%, which gives a liquidator a bonus of 4.4%, and prices sUSDat at its redemption value. Debt 1.00M.
- The sUSDat / USDC market has a threshold of 91.5% and a bonus of 2.6%. Its oracle returned 0.9450 of the redemption value at each of five blocks between 21 and 24 December. Debt 0.83M.
- The PT / USDC market has a threshold of 91.5% and a bonus of 2.6%. Debt 1.23M.
- 191,976 sUSDat was waiting in the queue at the block read, and 128,996 USDat was processed and not yet claimed.
- Between 22 December at 14.13 UTC and 23 December at 02.13 UTC the supply of sUSDat fell from 31.50M to 24.73M, 21.5%, in 29 burns from the queue contract. The largest came between blocks 26,686,945 and 26,687,338, inside the regular window of 22 December. USDat held at the vault went from 5.65M to 0.35M over the same hours.

## The question

Who processes a request at a weekend, and with what?

The fee is covered. In the USDT market the bonus is 4.4% against a fee of 3%. In the USDC market the bonus is 2.6%, below the fee, and the oracle already prices the collateral 5.5% under its redemption value, which leaves room. So a liquidator who redeems outside regular hours still comes out ahead on paper.

What is not covered by anything I could read is time. A liquidator ends up with sUSDat that only an operator can turn into USDat, from a vault that holds 0.49M of it against 3.85M posted on Morpho, and whose other 98% sits in one module. The redemptions of 22 December were served inside the regular window. I found nothing on chain that says how long a request filed on a Friday night waits.

## What this does not say

It does not say the design is wrong. A fee that rises when the underlying market is closed, and an oracle with a haircut, are both ways of handling exactly this. It does not say the positions are at risk. It does not say the vault could not pay the 21.5% that left on 22 December. It paid it.

## Update, 30 December

Read at block 26,741,945 on 30 December at 08.32 UTC.

- The last redemption out of the queue was on 24 December at 17.02 UTC. Since 25 December at 01.07 UTC the supply of sUSDat has stood at 23.17M and the USDat held at the vault at 0.11M.
- Regular mode was not authorised on 25, 26 or 27 December. It was authorised on 28 December from 14.32 UTC and on 29 December from 14.39 UTC, both until 21.00 UTC.
- On 28 December between 15.40 and 19.52 UTC about 3.0M sUSDat entered the queue. The sUSDat held by Morpho fell from 3.67M to 1.43M. Debt fell from 0.85M to 0.11M in the USDC market and from 1.00M to 0.74M in the USDT market. Borrowers repaid and filed their collateral for redemption.
- Inside the window of 28 December the queue contract logged 21 requests and 11 cancellations. Inside the window of 29 December it logged 4 requests, 2 cancellations and ten updates of its minimum share price. It logged no processed withdrawal in either window, and none since.
- At the block read 2.94M sUSDat is waiting, worth 3.11M USDat. The vault holds 0.11M USDat.

So the question has a first answer for a holiday week. For five days and fifteen hours no request was processed, and two regular windows opened and closed with about 3M waiting.

I do not know why. The vault holds less USDat than the queue asks for and the code skips a request in that case, but I did not check whether the operator tried. The issuer may have published a holiday schedule that I did not look for. The three markets still carry 2.09M of debt, and the PT matures on 14 January.

## Update, 31 December

Read at block 26,749,420 on 31 December at 09.38 UTC.

- On 30 December at 15.02 and 15.04 UTC the operator processed 16 requests, 1.00M sUSDat paid as 1.06M USDat. The gap since the last processed request was five days and twenty-two hours.
- The queue held 3.08M sUSDat just before and 2.08M just after. It holds 2.45M at the block read.

## Limits

I did not read the issuer's documentation, so everything here comes from the verified code and the chain. I did not look at what the module holds or how its value is computed. I did not decode the oracle of the USDC market or the oracle of the PT market, I only compared their output with the redemption value. I did not read the health of each position on chain. Seven days is a short window for the modes and it includes one weekend. I did not see a request skipped for lack of USDat, I read that the code does it.

## Method

- sUSDat `0xd1663374…2df7`, implementation `0x2b7074cf…` as verified on Sourcify. `totalSupply`, `totalAssets`, `convertToAssets`, `usdatBalance`, `marketMode`, `regularModeValidUntil`, `redemptionFeeBps`, `baseRedemptionFeeBps`, `elevatedRedemptionFeeBps`, `balanceOf` Morpho and the queue.
- Queue `0x4bc9fec0…3d2e`, implementation `0xdaf6f852…` as verified on Sourcify. USDat `0x23238f20…` `balanceOf` the vault and the queue.
- Module `0x3c0f0b50…`, `recognizedValue`.
- Morpho Blue `0xBBBB…FFCb`, markets `0x9c714afc…`, `0x3c4a46ca…` and `0x7fb1a1db…`, `idToMarketParams` and `market`, and `price` on each market oracle.
- `RegularModeAuthorized` and `MarketModeChanged` logs of sUSDat from block 26,650,267 to block 26,700,667, the same ten events on the public MEV Blocker and Tenderly nodes.
- Earlier readings at blocks 26,679,305, 26,686,465, 26,690,045 and 26,693,625. `Transfer` logs to the zero address between the second and the third.
- Every call on two public nodes with the same result on both.
- For the update, the same reads at twelve blocks from 26,700,667 to 26,741,945, the mode logs of sUSDat and every log of the queue contract from block 26,729,400 to block 26,741,945, with the same result on the public MEV Blocker and Tenderly nodes.
- For the update of 31 December, every log of the queue contract from block 26,741,946 to block 26,749,420 and the sUSDat held by the queue at blocks 26,743,881, 26,743,895 and 26,749,420, with the same result on both nodes.
