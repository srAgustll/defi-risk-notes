# XAUE on Morpho, a price the issuer publishes and an exit that needs the issuer's list

Read at Ethereum block 26,751,569 on 31 December 2026 at 16.51 UTC, with earlier readings at eleven daily blocks from 20 December.

## Summary

XAUE is a token redeemed in XAUt, the gold token, at a value per unit that its own oracle publishes. It is posted as collateral in two Morpho markets, one that lends USDT and one that lends XAUt. The debt in the USDT market went from 16 USDT to 8.71M in two days.

The price both markets use is that published value. A redemption can only be requested by an address the issuer has approved, and neither Morpho nor an address with no history is approved. The open market for the token took about 40,000 dollars at the block read.

Nothing here is under stress. Every position sits far from its threshold and the issuer has paid 131 of the 132 redemptions ever requested, most of them in minutes. The note is about what a liquidator would hold and where it could take it.

## What the chain says

- Morpho holds 5.22M XAUE, 29.1% of the 17.94M in existence. It held 0.76M from 20 to 29 December, 4.51M on 30 December and 5.22M at the block read. At the published value that is about 5,296 XAUt, or 18.95M dollars.
- The USDT market has a liquidation threshold of 77%, which gives a liquidator a bonus of 7.4%. Supply 9.85M USDT, debt 8.71M, 88% in use, borrow rate 5.1% a year. Debt was 16 USDT on 29 December and 2.39M on 30 December, both read at the same hour.
- Three addresses carry all of that debt but 14 USDT. They owe 6.11M, 1.52M and 1.08M. They would reach liquidation after a fall in the price of 31%, 29% and 29%.
- The XAUt market has the same threshold. Supply 548 XAUt, debt 463 XAUt, about 1.66M dollars, borrow rate 1.2% a year. It has barely moved since 20 December. Five addresses borrow, and the two closest would reach liquidation after a fall of 16%.
- In each market a single contract supplies everything that is lent. The two contracts have the same code, each set up for its own asset.
- The oracle of both markets reads a feed named "XAUE / XAUT NAV". The USDT market multiplies it by a gold price feed. The NAV feed returned 1.01469 XAUt for 1,000 XAUE, and its timestamp is always the time of the block.
- In the verified code that value is a base figure plus a yearly rate applied to the time elapsed. The rate is 1.5% and an address with the updater role sets both, at most once a day. As written, the value between updates only goes up.
- The token transfers freely unless the sender is blacklisted or the token is paused. A simulated transfer from Morpho to an address with no history went through.
- A simulated redemption request reverted with `NotWhitelisted`, both from Morpho and from an address with no history. The whitelist is managed by a 3 of 4 multisig.
- A redemption is paid when a single address with the approver role approves it. The payment comes out of a custody contract that held 9.80 XAUt at the block read. Upgrades and role changes go through a timelock of 24 hours.
- Since the first request on 24 March 2026 the token logged 132 requests, 131 executed and 1 rejected, from nine addresses. Half were paid within four minutes and 127 within an hour. The largest, 82.24 XAUt, took 24 hours. The total paid in nine months is 212.36 XAUt, about 0.76M dollars. The last request was on 24 December.
- KyberSwap and ParaSwap found one pool. 1,000 XAUE returned 1.65% under the published value and 10,000 XAUE returned 2.0% under. From 25,000 XAUE up KyberSwap found no route and ParaSwap returned the same 11.46 XAUt whatever the size.

## The question

Where does a liquidator take the token?

It can receive it. The transfer is open. From there the two ways out are a redemption, which needs an approval it does not have, and a sale, into a pool that gave about 40,000 dollars at the block read. The collateral posted on Morpho is about 25 times everything the issuer has redeemed since March, and most of it arrived in two days.

The bonus of 7.4% is paid in a token valued at the published figure. That figure does not come from a market, so on the day a liquidation is needed the bonus is 7.4% of a number the issuer sets, held by someone who may not be able to turn it into XAUt.

The distance to the threshold is wide, and in the XAUt market the price cannot fall at all as the oracle is written, since both sides are counted in gold. In the USDT market the only thing that moves is gold itself. A fall of 29% in gold is far. It is also the one day when the three positions, the single lender and the single pool would all meet.

## What this does not say

It does not say the issuer will not pay. It has paid every request but the first one. It does not say the borrowers and the lender are strangers. One contract lending to three addresses that arrived together may well be an arrangement between parties who know each other, with the redemption agreed outside the chain. It does not say the oracle is wrong for these markets. A published value is the usual choice for a token with no deep market, and whoever created the markets chose a threshold of 77% with it.

## Limits

I did not read the issuer's documentation or terms, so everything here comes from the verified code and the chain. I did not identify the borrowers, the two lending contracts or who is on the whitelist. I did not check what backs the token outside the custody contract. The quotes are quotes at one moment, not executed sales. The simulations show what the code returns today for an address that is not approved and say nothing about how fast an approval can be obtained.

## Method

- XAUE `0xd5d6840e…f87a` and its oracle `0x0618bd11…4169`, implementations as verified on Sourcify. `totalSupply`, `balanceOf` Morpho, `totalPendingAssets`, `redemptionCount`, `paused`, `whitelist`, `blacklist`, `getLatestPrice`, `baseNetValue`, `currentAPR`, role members, and XAUt `balanceOf` the custody contract `0xc86daf84…9e6b`.
- Morpho Blue `0xBBBB…FFCb`, markets `0xd5243ef6…8c27` and `0xf94a9977…0e8d`, `idToMarketParams`, `market` and `position` for each address, `price` on the oracles `0x5902cbd0…8629` and `0xee13455f…55e6`, their feeds, and `borrowRateView` on the rate model.
- `transfer` and `requestRedemption` simulated with `eth_call` from Morpho and from an address with no history.
- The 132 redemption records and every redemption log of the token from block 24,715,912 to the block read, the same 264 logs on the public MEV Blocker and Tenderly nodes.
- The same reads at one block a day from 20 to 30 December.
- Every call on two public nodes with the same result on both.
