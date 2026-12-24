# Market making on order book DEXs

Notes, a thesis and 60 modelled market-making strategies for exchanges with an on-chain order book, followed by a field comparison with arbitrage.

- [Strategies](strategies/README.md): the 60 strategies by category and difficulty
- [Thesis](thesis/README.md): an integrated study of five books
- [Reading notes](notes/README.md): chapter notes on market microstructure

## Field comparison with exchange-to-chain arbitrage

Measured in December 2026 on smaller coins that trade both on a perpetual exchange and in on-chain pools on Base, Arbitrum and Ethereum. The question was which pays a small account better: quoting on the exchange, or trading an on-chain pool against it whenever the two prices part. **In simulation arbitrage came out ahead, mostly because its income was steadier.** Nothing here was traded with real money.

### Profit on about $20,000

Both sides use the same coins, equal reaction speed and each exchange's own fees. Choices such as coin, pool and quote width were made on one half of the 22 days and scored on the other half.

| 1–22 December 2026 | Total | Return | Median day | Days up | Worst day | Largest fall from a peak |
|---|---:|---:|---:|---:|---:|---:|
| Arbitrage, hedged on Aster | +$2,282 | +11.4% | +$76 | 22 of 22 | +$1 | $0 |
| Arbitrage, hedged on Lighter | +$1,906 | +9.5% | +$43 | 22 of 22 | +$5 | $0 |
| Arbitrage, hedged on Hyperliquid | +$1,676 | +8.4% | +$27 | 22 of 22 | +$2 | $0 |
| Market making on Aster, 50 ms reaction | +$1,288 | +6.4% | +$38 | 12 of 22 | −$229 | $391 |
| Market making on Aster, 100 ms reaction | −$690 | −3.4% | −$37 | 7 of 22 | −$174 | $865 |

The market-making rows replay a generic two-sided quoting rule against recorded trades. They are not one of the 60 catalogue strategies. Aster is the only exchange with 22 days for both sides. There arbitrage made 77% more than quoting at 50 ms, a lead of $45 a day that chance could explain (90% range −$23 to +$111). Its lead over quoting at 100 ms was $135 a day (90% range $86 to $185).

On Hyperliquid and Lighter the quoting rule was replayed on a single six-hour evening, so there is no fair percentage. Scaled to a full day it made between +$1 and +$193 on Hyperliquid, with an error of about $360 either way. On Lighter it lost $396 on the free tier and $215 on the paid fast tier. Arbitrage lost between $0.50 and $5 over the same six hours.

### How the 60 strategies did

Only **16 of the 60** could be tested properly. They ran in the repository's simulator with spreads, depth, volatility, order flow and price moves after a fill measured on 68 coin and exchange pairs. Each result below is one strategy on one exchange, 48 in all.

| Orders | Lost | Within noise | Gained | Did not trade |
|---|---:|---:|---:|---:|
| Maker | 32 | 15 | 0 | 1 |
| Taker | 0 | 3 | 1 | 44 |

The one gain, M10 taking on Lighter, was not confirmed by a longer run. Mixed mode was run only before a false price signal was removed (see below). Even with that help it showed 24 losses, 24 results within noise and no gains. The runs used measured order sizes rather than a common $20,000, so only the sign of each result is comparable.

The 16 are [E01](strategies/easy/E01-two-tranche-quotes-for-sweeping-demand.md), [E02](strategies/easy/E02-quoting-to-a-round-trip-margin-until-an-inventory-deadline.md), [E04](strategies/easy/E04-recycling-inventory-through-size-at-fixed-ticks.md), [E05](strategies/easy/E05-inventory-release-at-two-distinct-thresholds.md), [E06](strategies/easy/E06-underwriting-size-against-a-vanishing-exit-level.md), [E07](strategies/easy/E07-pausing-the-exposed-side-after-a-sweep.md), [E08](strategies/easy/E08-capping-the-marginal-toxic-lot.md), [E10](strategies/easy/E10-improving-one-tick-against-a-same-side-backstop.md), [E12](strategies/easy/E12-quoting-a-persistent-public-directional-signal.md), [E16](strategies/easy/E16-sizing-exposure-from-realized-mark-variance.md), [M01](strategies/medium/M01-inventory-opportunity-cost-at-a-reflecting-cap.md), [M03](strategies/medium/M03-retention-of-earned-price-time-priority.md), [M04](strategies/medium/M04-gap-placement-before-a-sweep.md), [M05](strategies/medium/M05-executable-replacement-at-a-funded-second-book.md), [M06](strategies/medium/M06-location-of-a-single-customer-liquidity-commitment.md) and [M10](strategies/medium/M10-whole-lot-factor-hedge-after-an-inventory-fill.md).

### Why the other 44 have no result

**They are untested, not beaten.** They are not traded regularly: each sends orders only in a special situation, and the test market did not contain any of them.

- **42 strategies** stop at their first check. Each needs its own market module, such as a scheduled client (E03), a report of a recent sweep (E18), a funding cutoff (M08), a fee-tier deadline (M12) or a matched spot and perpetual pair (H06). They also place no orders on [Common](strategies/catalogue.md#comparison-on-common), which has none of these modules.
- **M02** needs forced liquidations. The test market had none.
- **E15** needs the contract mark to drift away from the book. The drift first measured turned out to be an artefact of coarse price steps on the reference exchange, and E15 stopped trading once it was removed.

Some of these situations do occur on real exchanges, funding cutoffs and sweeps among them. Those strategies need their inputs measured before anything can be said about them.

### Arbitrage between two perpetual exchanges

The same question was asked of Hyperliquid, Aster and Lighter against each other, on up to 25 coins and with Lighter's free tier. **It is possible but not worthwhile at this size.** Both versions fall far short of the simulated arbitrage against on-chain pools.

**Trading the price gap lost money or found nothing to trade.** Both sides cross the spread at each exchange's real delay, for up to $2,500 a coin. Opening and closing costs far more than the gap usually moves. The last column takes the best eight coins from one half of a six-hour evening, scores them on the other half and scales the result to a day.

| Pair | Typical gap movement | Cost to open and close | Result per day |
|---|---:|---:|---:|
| Hyperliquid and Lighter | 0.023% | 0.15% | −$18 ± $29 |
| Hyperliquid and Aster | 0.024% | 0.26% | −$12 ± $12 |
| Aster and Lighter | 0.021% | 0.23% | $0, no coin qualified |

Waiting for a gap of 0.30% still lost money on every pair when all coins were traded.

**Collecting the funding difference earned about $5 a day.** The position is short on the exchange with the higher funding and long the same amount on the other, with $20,000 on each side, or about 2x leverage on $20,000. Rules were chosen on one half of 18 days and scored on the other. The result was up on 14 of the 18 days and the worst day lost $9. If every order rested and filled, which will not happen in practice, it would have made about $10 a day. The typical difference is about 0.015% a day, so a typical coin needs 11 to 20 days to repay its costs.

The price test covers one evening, and a violent market could look different. The funding test uses rates from 1 to 23 December and ignores changes in the price gap while a position is open. A sharp move can also liquidate one side while the other is in profit. Exchanges that price from an outside feed, such as GMX, were not tested.

### Limits

- **The arbitrage curve is too smooth to expect in practice.** Of 184 regular arbitrage traders followed on-chain over the same 22 days, 48% made money after estimated network fees and the median earned about $0 a day.
- **The one later day was small.** With every choice fixed beforehand, 23 December made between $4 and $11.
- **Income is lumpy and was falling.** The best three days supplied 38% to 48% of profit. The last 11 days made 39% to 60% less than the first 11. Over those last 11 days on Aster, arbitrage made $867 and quoting at 50 ms made $794, nearly all of it on one day.
- **Speed decides it.** With twice the size per pool, landing two seconds late cut arbitrage income by 43% to 77%.
- **Trades still lose.** Between 1% and 5% of arbitrage trades lost money, depending on the exchange.
- **One rule came late.** The larger minimum gap that arbitrage waits for was added after seeing early results.
- **One fee is second-hand.** Aster's taker fee comes from a third party because its own fee page could not be read.

The scripts and raw runs are not stored in this repository.
