# PT-USD3 on Morpho, two unwinds and a closed exit

Read from Ethereum block 26,450,579 on 19 November 2026 to block 26,489,733 on 25 November, one reading every six hours. Updated on 10 December and at maturity, with a last reading at block 26,655,332 on 18 December.

## Summary

PT-USD3-17DEC2026 is posted as collateral in three Morpho markets. Between 19 and 25 November the PT held in those markets fell from 66.07M to 47.65M, and the debt against it from 49.64M to 34.60M. Nothing was liquidated. The fall came in two windows of six hours, on 22 November between 04.13 and 10.13 UTC and on 24 November between 16.13 and 22.13 UTC.

In the same days the USDC that USD3 can pay out at once went from 13.93M to zero. It reached 599 USDC at the end of the first window and has stayed between 0 and 979 since. A borrower who wants to leave through USD3 today has to sell the PT on Pendle or wait for maturity on 17 December.

## The first window, 22 November

I read every Morpho, PT and USD3 event between blocks 26,468,188 and 26,469,983.

- Collateral in the three PT markets fell by 9.47M PT and debt by 7.52M.
- Two addresses account for about 80% of the PT withdrawn and the debt repaid. One repaid 4.17M, withdrew 5.1M PT and took 4.40M USDC out of USD3. The other repaid 3.18M in 14 transactions, twelve of them of about 241,770, withdrew 3.88M PT, and used a helper contract that withdrew from USD3 at each step.
- 10.93M PT went back to the YT contract, which is PT and YT redeemed together for USD3 before maturity.
- 12.31M left USD3 in the window, which is what emptied the instant exit.

## The second window, 24 November

I read every Morpho, PT and USD3 event between blocks 26,486,138 and 26,487,935. All the activity in the PT markets falls between 16.48 and 19.35 UTC.

- Collateral in the PT markets fell by 6.01M PT, 3.49M in the lineal 30% market and 2.52M in the Ojo 20% market. The USDT market did not move. Debt fell by 5.10M, 3.01M and 2.09M in the same two markets. Nothing was liquidated.
- The net figure hides more movement. 9.14M PT was withdrawn and 7.63M repaid, while 3.13M PT was posted and 2.53M borrowed.
- The second address of 22 November did most of it. It had closed its position in the first window and opened a new one of 6.50M PT afterwards. On 24 November it repaid 5.33M in 11 transactions and withdrew all 6.50M PT, again through a helper contract. The contract is a different one from 22 November. The transactions were sent by the same account as on 22 November.
- The first address of 22 November is not in this window. It closed the 6.80M PT it still had between the two windows.
- A third address repaid 2.30M in the Ojo 20% market, withdrew 2.64M PT and posted 0.12M back. Its position went from 3.07M PT to 0.54M.
- In the same hours a fourth address, with no position before, posted 3.01M PT in the lineal 30% market and borrowed 2.32M against it, in nine steps. In six of them the USDC it borrowed is equal, to the cent, to the PT the second address withdrew in its next step. It also put 2.80M into USD3.
- 9.21M PT went back to the YT contract, 6.50M of it from the helper contract and 2.52M from the third address.
- 9.29M left USD3 and 3.29M came in, a net 6.00M. The helper contract took out 6.50M and the third address 2.52M.

The three addresses with positions are accounts with no code. The helper contracts and the router they call are contracts. I did not look at who they belong to.

## Where the markets are now

At block 26,489,733 the Pendle implied price of PT was 0.99228 and the price the lineal 30% market uses was 0.98206, a gap of 1.03% that has narrowed every day as maturity gets closer. Utilisation in that market went from 90.6% on 19 November to 71.0%. PT supply fell from 88.89M to 71.43M.

## Update, 10 December

Read again at block 26,596,310 on 10 December, seven days before maturity.

- PT held in the three Morpho markets is 40.54M, down from 47.65M on 25 November. Debt against it is 31.00M, down from 34.60M.
- The instant exit through USD3 never reopened. Since 25 November the most USD3 could pay out at once was 3,720 USDC, and today it is 3 USDC.
- The Pendle pool holds 3.93M PT, against 31.00M of debt still open.
- The gap between the Pendle price and the price each market uses has almost closed, 0.30%, 0.11% and minus 0.04%, as the PT converges to par.
- Utilisation in the three markets is between 89% and 91%.
- One position was liquidated in the three markets after 25 November, on 8 December at 23.17 UTC in the USDT market. It held 0.63 PT against 0.57 USDT of debt. The liquidator repaid 0.10 USDT and took 0.10 PT, and no bad debt was recorded. None of the 31.00M of debt has gone through a liquidation.

So most of the remaining debt is now waiting for 17 December, when the PT can be redeemed. The question in the next section narrows to seven days.

## Maturity, 17 December

Read at seven blocks, from 16 December at 00.00 UTC to 18 December at 06.06 UTC. The PT matured at block 26,646,332.

- Debt against the PT was 25.66M one day before maturity, 22.69M one hour before, 21.75M at maturity, 17.38M one hour after, 15.85M four hours after and 13.26M at 06.08 UTC.
- PT held in the three Morpho markets went from 36.00M to 16.87M over the same blocks, and PT supply from 54.30M to 31.59M.
- Thirty hours after maturity, at block 26,655,332, debt against the PT was 2.67M, PT in the three markets 3.50M and PT supply 8.12M.
- No position was liquidated in the three markets between blocks 26,639,153 and 26,655,332.
- The price the two USDC markets use for the PT has been 1.0000 since maturity. The USDT market reads 1.0010.
- The instant exit through USD3 was zero at all seven blocks. The market that lends USDC against USD3 was between 93.8% and 100% used around maturity and 87.8% used thirty hours later.

So the question of 10 December has an answer. Of the 21.75M of debt open at maturity, 19.08M closed in the thirty hours after it with no liquidation, while the exit of the underlying stayed closed. 2.67M is still open.

## What this does not say

An unwind with no liquidation is not stress. It says the borrowers who left found the USDC to repay. It does not say how they found it with the exit through USD3 at zero the whole time. That is the part I have not read yet.

## Limits

Readings every six hours until 25 November, so the windows are known to six hours. Within each window the events give the block. The event logs come from one node. Their net totals match the readings of the three nodes to the unit for collateral, PT supply and USD3 assets, and to within the interest accrued for debt. I followed the positions of the named addresses only at the reading blocks. I did not look at who holds USD3, where the USDC went after it left, or why. For maturity I read balances and liquidations only, so I do not yet know where the USDC that repaid the 19.08M came from.

## Method

- Morpho Blue `0xBBBB…FFCb`, the three PT markets (`0xf8c5aa31…`, `0xecabc12c…`, `0x37a584c9…`), `market` and `position` at each block.
- PT `0x7f47c3e6…Eb4D` (`totalSupply`, balances in Morpho and in the Pendle pool), YT `0x5cffcc9d…`, Pendle implied price from the market contract.
- USD3 `0x056B269E…5eCc` (`totalAssets`, `maxWithdraw`).
- The six hour readings come from the publicnode node. I read the same calls again at the 20 reading blocks from 26,450,579 to 26,489,733 on the public Blast and Tenderly nodes. Every figure matched exactly on both.
- For both windows, `SupplyCollateral`, `WithdrawCollateral`, `Borrow`, `Repay` and `Liquidate` logs from Morpho and `Transfer`, `Deposit` and `Withdraw` logs from PT and USD3, in 80 block requests to the drpc node.
- For the update, `Liquidate` logs of the three markets from block 26,489,733 to block 26,601,661, read on the public Tenderly and MEV Blocker nodes with the same result. The position before and after the liquidation was read on Tenderly and Blast.
- For maturity, the same calls at blocks 26,639,153, 26,646,033, 26,646,332, 26,646,631, 26,647,529, 26,648,170 and 26,655,332 on the public Tenderly and MEV Blocker nodes, equal at every block. `Liquidate` logs of the three markets between the first and the last of those blocks on both nodes. As a control, the same request without the market filter returns the known events of other markets on each node.
