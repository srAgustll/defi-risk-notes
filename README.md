# DeFi risk notes

Notes on collateral risk in lending markets (Aave, Morpho, Pendle PTs) by Màrius Agustí Palau.

Every note asks one of three questions. What price does the protocol see for the collateral, and what price does the market pay? Can the collateral be sold when it has to be? When a position is liquidated, how does it run and who gets paid?

Each note states the block it was read at and lists the contracts and transactions behind every figure, so anyone can check it against the chain.

## Notes

| Date | Note | What it covers |
|---|---|---|
| 2026-12-31 | [XAUE on Morpho, a price the issuer publishes and an exit that needs the issuer's list](cases/2026-12-xaue-published-price-morpho.md) | A gold token priced at a value its issuer publishes, posted against 8.71M of USDT debt that arrived in two days, a redemption that only approved addresses can request, and an open market that took about 40,000 dollars |
| 2026-12-30 | [sUSDat on Morpho, an exit that waits for an operator and a fee that changes with the hour](cases/2026-12-susdat-operator-queue-morpho.md) | A vault token that can only be redeemed through a queue an operator processes, a fee of 0.1% or 3% depending on the hour, and five days and fifteen hours over Christmas with about 3M waiting and no request processed |
| 2026-12-23, updated 2026-12-30 | [yoUSD on Morpho, collateral priced by a number its issuer reports](cases/2026-12-yousd-reported-price-morpho.md) | A vault token whose price one address writes, limited to 0.1% a day, posted against 9.24M of USDC debt that more than doubled in twelve days, the open question of how a larger loss would reach the price, and how 8.17M yoUSD was redeemed and paid on 29 December |
| 2026-12-21 | [CARRY on Morpho, collateral that only approved addresses can receive](cases/2026-12-carry-whitelist-morpho.md) | A token that only moves to whitelisted addresses, posted against 1.79M of USDC debt, what a simulated transfer out of Morpho returns, and the open question of who could liquidate |
| 2026-11-25, updated 2026-12-24 | [PT-USD3 on Morpho, two unwinds and a closed exit](cases/2026-11-pt-usd3-unwind-morpho.md) | Two unwinds of six hours in November with no liquidation, an exit through the underlying that stayed at zero, how 19.08M of the 21.75M of debt open at maturity closed in thirty hours, and how most of it was borrowed again against USD3 by the same addresses |
| 2026-12-11 | [PT-reUSD at maturity on Morpho, where the debt went](cases/2026-12-pt-reusd-maturity-morpho.md) | 96.81M of debt open at maturity, two thirds repaid in a day with no liquidation, and how much of it was borrowed again against the next PT and against reUSD |
| 2026-11-23 | [How old the prices Aave uses are, Ethereum Core](cases/2026-11-aave-price-age.md) | How long before the block each Chainlink answer behind Aave V3 Core was written, which collateral rides on the two stablecoin answers that are written once a day, and how much of the supply that is |
| 2026-11-18 | [How four lending venues price wstETH](cases/2026-11-wsteth-four-venues.md) | What Aave, Spark, Compound and Morpho multiply the Lido exchange rate by, and where the market price of stETH enters the price path of each, read at one block |
| 2026-11-09, updated 2026-11-16 | [What Aave sees when it prices collateral, a map of Ethereum Core](cases/2026-11-aave-oracle-map.md) | Which collateral Aave prices without looking at its own market, who borrows against it, and how much debt would sit below health factor 1 if that collateral traded 5% under the oracle |
| 2026-11-06 | [tBTC on Aave while redemption is paused, the price Aave sees and the exit a liquidator has](cases/2026-11-tbtc-aave-redemption-pause.md) | A frozen reserve priced at BTC / USD, who borrows against it, how much tBTC a fall in BTC would release, and how the on chain exit for that tBTC shrank from about 215 to about 135 tBTC in three days |
| 2026-10-30 | [A 60M USDT position on Aave waiting for liquidation](cases/2026-10-binance-exploit-aave-leg.md) | The Binance exploiter's Aave position, why the USDT blacklist does not reach it, how the liquidation was expected to run, and how it ran on 4 November |
| 2026-08-25 | [PT-reUSD liquidations on Morpho, where the collateral went](cases/2026-08-pt-reusd-liquidations-morpho.md) | 33 liquidations in 14 minutes, why 96% of the seized PT never left Morpho, and what that means for exit liquidity on PT collateral |

## Record

[What these notes said before something happened, and what the chain showed afterwards](RECORD.md). One entry settled so far, three open.

## How these notes are made

Figures come from direct contract reads at a stated block, transaction receipts and public explorers. Prices are the Aave oracle unless a note says otherwise, and market prices from DefiLlama are labelled as such. When a number is an estimate, the note says how it was built.

The analysis and the writing are mine. The scripts that pull the data were built with AI assistance and are not published here.

Corrections are welcome. Open an issue with the block or transaction you read differently.

## Contact

[LinkedIn](https://www.linkedin.com/in/mariusagusti) · [X](https://x.com/SrAugustII)
