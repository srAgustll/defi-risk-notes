# yoUSD on Morpho, collateral priced by a number its issuer reports

Read at Ethereum block 26,693,592 on 23 December 2026 at 14.09 UTC.

## Summary

yoUSD is the share token of a YO Protocol vault that takes USDC. It is posted as collateral in one Morpho market, which lends USDC against it with a liquidation threshold of 86%. At the block read the market held 11.16M yoUSD, 95.6% of all the yoUSD that exists on Ethereum, against 9.24M USDC of debt. Twelve days earlier the debt was 4.22M.

The price Morpho uses for yoUSD is the vault's own share price. The vault does not compute that price from what it holds. It reads it from an oracle contract where one address writes it. The same contract limits each new price to 0.1% away from a reference that moves once a day.

## What the issuer says

The YO documentation describes a share price reported through the YO Oracle and vaults that operate across several chains. It says a withdrawal is instant when it is below 5% of the vault and can take up to 24 hours otherwise. I found nothing in it about yoUSD as collateral on Morpho.

## What the chain says

- The market oracle returns 1.076136 USDC for one yoUSD, the same figure the vault returns for converting one share.
- The vault's code is verified. Its total assets are the oracle price multiplied by the share supply. The oracle contract stores a price per vault that only its updater can write. The updater is a plain address, not a multisig. It wrote the price 28 times in the previous 10,000 blocks, the last one an hour before the block read.
- An update is refused if it is more than 0.1% away from the reference price, and the reference is replaced once every 24 hours. The updater and that limit can be changed by the oracle's owner, a timelock with a minimum delay of 48 hours.
- The vault reports 12.55M USDC of total assets. The USDC held at the vault contract is 2.15M, 17% of that. I did not trace where the rest is.
- A redemption is paid at once if the vault has the balance and is queued otherwise. Nothing was queued at the block read. The largest position in the market holds 5.62M yoUSD.
- One contract supplies all the USDC of the market but one dollar. It belongs to a Morpho vault named YO Ecosystem Vault, which the Morpho API lists with KPK as curator and describes as lending against YO Protocol's vault tokens. It has 70.5% of its 14.95M in this market.
- 28 positions carry debt. Two of them carry 68.8% of it. The largest borrows at 71.7% of the value of its collateral. Seven positions with 3.82M of debt borrow at 83% or more, and the closest is at 85.5%.
- Since block 26,576,175 on 7 December there were 33 borrows for 5.13M USDC. Every one of them comes in a transaction that also posts yoUSD as collateral. 1.76M of it was borrowed by one address in the last day.
- No position was liquidated in that period.

## The question

How does a loss larger than 0.1% reach the price?

The limit protects the market from a wrong number. A mistaken or hostile update cannot move the price far in one step. The same limit means that if the assets behind yoUSD lost more than 0.1% in a day, the true price could not be written until the owner changed the limit, which takes 48 hours. In that time Morpho would keep valuing the collateral at the old price and the positions at 85% would not be liquidated. I could not tell from the chain what the plan is for that case.

## Update, 30 December

Read at block 26,741,945 on 30 December at 08.32 UTC.

Most of this position has left, and the vault paid it. Between blocks 26,732,732 and 26,733,735, on 29 December from 01.35 to 04.57 UTC, 8.17M yoUSD was burned in nine transfers. The vault's total assets went from 12.44M to 3.65M USDC and the USDC held at the contract from 4.60M to 0.29M. Debt in the market fell from 9.57M to 2.91M.

At the block read the market holds 3.32M yoUSD, 98.4% of the supply on Ethereum, against 2.90M of debt. The way the price is set has not changed.

## What this does not say

It does not say yoUSD is short of assets. I did not look at where the vault holds the 83% that is not at the contract, so I have nothing to say about it. It does not say the design is wrong. A reported price with a tight limit is a known way to price a vault that works across chains, and the lender here is a vault built for this collateral whose curator may have the answer. It says that the market's price and the market's lender both sit close to the issuer, and that the debt has more than doubled in twelve days.

## Limits

One block for the state, sixteen days for the events. I read the oracle's code and its settings, I did not see an update refused. I did not trace the vault's assets off the contract or on other chains. I did not identify the borrowers or the updater. The curator name comes from the Morpho API, not from the chain. The documentation was read on 22 December 2026 and can change.

## Method

- Morpho Blue `0xBBBB…FFCb`, market `0x20e35137…`, `idToMarketParams`, `market` and `position` at block 26,693,592. `market` again at block 26,605,400 on 11 December.
- yoUSD `0x0000000f…8a65`, `totalSupply`, `totalAssets`, `convertToAssets`, `totalPendingAssets`, `balanceOf` Morpho, and USDC `balanceOf` the vault. Source of the implementation `0xc84a6e01…` as verified on Sourcify.
- YO Oracle `0x6e879d0c…`, `getLatestPrice`, `getAnchor`, `oracleData`, `updater`, `owner`, with its verified source. `getMinDelay` on the owner.
- Market oracle `0xd4f318a4…`, `price`.
- YO Ecosystem Vault `0x355a1c6a…`, `totalAssets`, `owner`, `curator`, and its entry in the Morpho API.
- Every call on two public nodes with the same result on both.
- All logs of the market from block 26,576,175 to block 26,693,592, read on the public MEV Blocker and Tenderly nodes, 703 events, identical on both.
- YO documentation at docs.yo.xyz.
- For the update, `market` of the yoUSD market, and yoUSD `totalSupply`, `totalAssets`, `balanceOf` Morpho and USDC `balanceOf` the vault at ten blocks from 26,693,592 to 26,741,945, and the `Transfer` logs of yoUSD to the zero address from block 26,732,000 to block 26,734,000, with the same result on the public MEV Blocker and Tenderly nodes.
