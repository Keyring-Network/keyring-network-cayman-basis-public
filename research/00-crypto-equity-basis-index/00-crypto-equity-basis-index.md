# Crypto-Equity Basis Risk Premia Index

**QUANT RESEARCH**

Alexander McFarlane  
Keyring.Network (Cayman) Ltd.  
1 December 2026

## Abstract

We introduce a rules-based equity-basis index that measures the net funding yield earned by shorting tokenised equity perpetual swaps hedged with matching spot shares. The index serves three jobs. It must be tradable as written, split cleanly into one standalone sub-index per stock, and act as an objective reference index so any live fund can be judged against fixed rules on the same stocks, capital, and costs. Continuous global demand for leveraged US share exposure on perpetual exchanges keeps funding mostly positive, yet practical frictions around market hours, stablecoin borrowing, cross-chain margin, and trading depth block simple arbitrage. We study how funding behaves across stocks, tune lookbacks, stock counts, trading speed, and borrowing limits across 275 test runs, and design two-layer dynamic margin reserves. Combining a 21-day trailing funding signal, gradual regular-session rebalancing, and modest spot leverage delivers steady market-neutral yield with minimal drawdowns across development and continuation periods, even during steep cryptocurrency sell-offs. This paper sets out the research basis for the accompanying rulebook.

## Structural source of equity-basis yield

A basis trade pairs a long spot share with an equal short perpetual swap so ordinary share price moves cancel out while the short collects hourly funding payments. Suppose a portfolio holds $100 of spot shares and opens a matching $100 short swap. If the share rises or falls by $5, the two legs offset each other, leaving the portfolio to keep the ongoing funding transfers paid by leveraged buyers. Figure 1 shows that equity perpetual swaps paid predominantly positive hourly funding across eligible stocks throughout our development period.

![Figure 1: Weekly mean annualised funding across historically eligible equity perpetuals during development. Whiskers show one standard deviation across stocks; shading shows positive-funding share.](figures/funding.png)

*Figure 1. Weekly mean annualised funding across historically eligible equity perpetuals during development. Whiskers show one standard deviation across stocks; shading shows positive-funding share.*

Positive funding persists because continuous global demand for leveraged US stock exposure outpaces the arbitrage capital available to absorb it. Digital-asset traders use equity perpetuals on venues such as Hyperliquid to trade stocks like Nvidia (`NVDA`), Tesla (`TSLA`), and Alphabet (`GOOGL`) around the clock using stablecoin collateral without traditional brokerage onboarding. Buying pressure pushes perpetual prices slightly above underlying share prices, creating a steady hourly payment to short sellers.

Traditional arbitrage desks cannot easily flatten that spread because bridging US shares into on-chain perpetual markets entails four structural frictions. First, US stock exchanges open for only six and a half hours on weekdays while perpetuals trade continuously, creating overnight and weekend gaps. Second, financing spot tokenised shares on-chain requires borrowing stablecoins at rates above traditional equity financing. Third, spot collateral and short perpetuals sit on separate venues that cannot net margin automatically today, forcing traders to hold separate collateral buffers. Fourth, corporate actions, security verification, and cross-chain transfers add real operational hurdles.

The Crypto-Equity Basis Risk Premia Index captures this structural yield systematically while controlling all four frictions. It uses modest 1.25 times spot leverage (20% loan to value), restricts ordinary rebalancing to regular New York trading hours when liquidity is deepest, caps trades inside observed perpetual volume, and automates dynamic margin reserves. The result is a market-neutral yield driven by structural demand for leveraged equity derivatives, independent of stock or cryptocurrency direction.

## Headline yield and backtest performance

### Performance on deployed strategy capital

Across both our 32-week development period (December 2025 to July 2026) and a 10-week fixed-rule continuation (July to October 2026), the index delivered steady net funding yield with shallow drawdowns. Headline performance is measured on deployed strategy capital (investor funds committed to active hedged positions, pending trades, and required margin reserves). Idle cash temporarily released when market capacity shrinks earns zero interest and stays separate so headline figures reflect active investor capital. Including idle cash lowers measured yield to 6.15% in sample (weekly Sharpe 7.90) and 4.24% out of sample (Sharpe 8.54), where Sharpe ratio measures excess return divided by volatility.

| Period | Annual yield | Cumulative | Weekly Sharpe | Max drawdown | Mean deployment |
|---|---:|---:|---:|---:|---:|
| In sample | 6.67% | 4.04% | 7.74 | -0.32% | 80.70% |
| Out of sample | 5.01% | 0.96% | 9.17 | -0.07% | 89.20% |

The continuation window carries the exact same open account forward from 27 July through 5 October 2026 without resetting positions, debt, or reserves. Because those continuation dates were reviewed in earlier automated checks, they test chronological stability under frozen rules instead of an unseen holdout. Figure 2 plots cumulative net yield on deployed capital across the full period. Figure 3 tracks rolling seven-day annualised yield alongside 28-day Sharpe ratio, showing brief negative funding dips in spring before steady positive gains resumed across summer and autumn.

![Figure 2: Cumulative net yield on deployed strategy capital from 15 December 2025 to 5 October 2026 (5,376 in-sample and 1,704 continuation hours). Vertical line shows 27 July 2026.](figures/deployed-capital-pnl.png)

*Figure 2. Cumulative net yield on deployed strategy capital from 15 December 2025 to 5 October 2026 (5,376 in-sample and 1,704 continuation hours). Vertical line shows 27 July 2026.*

![Figure 3: Rolling seven-day annualised net yield and 28-day daily Sharpe ratio on deployed capital through 5 October 2026. Dotted early segments use estimated inputs.](figures/adopted-rulebook-performance.png)

*Figure 3. Rolling seven-day annualised net yield and 28-day daily Sharpe ratio on deployed capital through 5 October 2026. Dotted early segments use estimated inputs.*

### Return and cost breakdown

Breaking down in-sample profit shows that negative-funding hours are the largest single drag on gross funding receipts, ahead of both borrowing interest and trading costs. Figure 4 expresses every component in basis points of opening deployed capital (where one basis point equals 0.01%). Gross positive funding contributed 1,025.6 basis points, while negative funding deducted 414.3 basis points to leave 611.3 basis points of net funding. Borrowing interest at 6% deducted 104.6 basis points, spot execution deducted 66.8 basis points, and perpetual execution deducted 43.4 basis points. The resulting 396.5 arithmetic basis points compound to the 4.04% cumulative (6.67% annualised) headline yield.

![Figure 4: In-sample profit breakdown in basis points of opening deployed capital, from positive funding through negative funding, borrowing, and trading costs to net yield.](figures/strategy-capital-waterfall-bps.png)

*Figure 4. In-sample profit breakdown in basis points of opening deployed capital, from positive funding through negative funding, borrowing, and trading costs to net yield.*

### Capacity, diversification, and hindsight comparison

Investor admission scales automatically with observed market liquidity. Cumulative admitted capital reached $34.43 million during development (ending fund value $35.78 million with zero new inflows during continuation). Figure 5 traces daily available capacity, target deployed capital, and actual deployed capital. Deployed strategy capital stayed 80.70% invested in sample (89.20% out of sample), while idle released cash averaged 9.33% of fund value in sample (14.85% out of sample).

![Figure 5: In-sample daily target capacity, deployed capital, and strategy-capital split through 26 July 2026, with released cash shown below as a share of fund value.](figures/adopted-rulebook-capacity-is.png)

*Figure 5. In-sample daily target capacity, deployed capital, and strategy-capital split through 26 July 2026, with released cash shown below as a share of fund value.*

Portfolio weights stay diversified across eligible stocks under a 15% single-stock cap. Figure 6 plots weekly stock weights as shares of fund value through 26 July 2026, showing smooth entries and exits across monthly reviews without breaching concentration caps.

![Figure 6: Weekly in-sample stock weights as shares of fund value through 26 July 2026, with active membership spans outlined and cash excluded.](figures/adopted-rulebook-holdings-is.png)

*Figure 6. Weekly in-sample stock weights as shares of fund value through 26 July 2026, with active membership spans outlined and cash excluded.*

To test how much available yield our simple 21-day signal captures, Figure 7 compares our causal strategy against hindsight portfolios that know future funding in advance under identical leverage, financing, and margin rules. On total fund value during development, the causal index earned 6.15% annualised (daily Sharpe 9.29). That sits within 26 to 27 basis points of hindsight portfolios refreshing every 21 days (6.41%, Sharpe 9.27) or daily (6.42%, Sharpe 8.96) inside the same top-20 universe. Expanding hindsight selection across every supported stock lifted return to 6.80% (Sharpe 10.66) on $49.01 million of capacity.

![Figure 7: In-sample cumulative fund-value returns and rolling seven-day gaps comparing the causal index against bounded hindsight portfolios through 26 July 2026.](figures/adopted-rulebook-funding-gap-is.png)

*Figure 7. In-sample cumulative fund-value returns and rolling seven-day gaps comparing the causal index against bounded hindsight portfolios through 26 July 2026.*

### Performance across Bitcoin market regimes

Equity perpetual funding rises alongside digital-asset risk appetite yet stayed positive even during severe cryptocurrency sell-offs. Figure 8 splits in-sample days into five equal groups (quintiles) sorted by daily Bitcoin return, comparing annualised strategy return against Bitcoin and Ether. Average annualised strategy yield remained positive in every single group: 4.91% in the worst Bitcoin quintile (Q1, where Bitcoin averaged -994.9% annualised) and 4.43% in Q2, climbing to 5.81% in Q3, 8.73% in Q4, and 10.21% in Q5 (Bitcoin +1,054.0%).

![Figure 8: In-sample annualised mean daily strategy, Bitcoin, and Ether returns across five Bitcoin-return quintiles (162 complete UTC days, 15 February to 26 July 2026).](figures/index-return-quintiles-is.png)

*Figure 8. In-sample annualised mean daily strategy, Bitcoin, and Ether returns across five Bitcoin-return quintiles (162 complete UTC days, 15 February to 26 July 2026).*

## Strategy structure and rules

### Hedged exposure and spot financing

For each selected stock, the index buys tokenised spot shares through firm issuer quotes during regular US market hours [1] and sells short an equal number of matching equity perpetual contracts. Spot leverage measures total spot share exposure divided by the investor capital funding that spot leg before short margin and reserves. Equivalently, loan to value (LTV) measures borrowed dollars divided by spot share value.

At 1.25 times spot leverage (20% LTV), buying $1 million of spot shares combines $800,000 of investor capital with $200,000 of borrowed stablecoins. Short perpetual margin is borrowed separately on top of the spot loan, with all borrowed balances accruing interest at a fixed 6% annual research rate [2], while investor capital funds the shared liquid reserve directly at zero interest. Figure 9 summarises this financing structure.

![Figure 9: Matched spot share and short perpetual structure at 1.25 times spot leverage, with short perpetual margin financed separately from spot borrowing.](figures/leveraged-spot-hedge.png)

*Figure 9. Matched spot share and short perpetual structure at 1.25 times spot leverage, with short perpetual margin financed separately from spot borrowing.*

### Stock selection, funding signal, and trading rules

Perpetual trading volume across tokenised equities grew rapidly during 2026 (Figure 10). Before admission, every token-perpetual pair passes a primary security audit to exclude ticker collisions such as `SKHX` (a 2x leveraged exchange-traded fund paired against a single Korean stock) and `DELL` (conflicting company metadata) [1].

![Figure 10: Quarterly perpetual trading volume for historically eligible equity perpetuals under original review dates and volume definitions.](figures/volume-history.png)

*Figure 10. Quarterly perpetual trading volume for historically eligible equity perpetuals under original review dates and volume definitions.*

Portfolio construction follows four fixed rules:

1. **Monthly universe review:** once a month (on the 25th, or the next regular US session), the index selects up to 20 stocks ranked by 21-day perpetual volume that have matching spot shares and complete 21-day volume and funding histories. Both cross-margin and isolated-margin markets qualify under separate per-stock collateral accounting, and newly listed perpetuals entering the top 20 prompt an off-cycle review after 21 complete days.

2. **Funding score after entry costs:** each day at midnight UTC, expected annual funding $\widehat r_i$ equals each stock's trailing 21-day average hourly funding (lagged one hour). Existing holdings keep their raw score because entry costs are already paid. New additions deduct combined spot and perpetual entry costs $c_i$ spread over a 21-day recovery horizon ($H = 504$ hours, $Y = 8{,}760$ hours per year), adjusting for execution slice delays $\delta_{ij}$ across $n_i$ equal child orders and the one-hour funding lag:

$$
s_i^{\mathrm{new}}=\widehat r_i\frac{1}{n_i}\sum_{j=1}^{n_i}\frac{\max(H-\delta_{ij}-1,0)}{H}-\frac{Y}{H}c_i.
$$

3. **Diversification cap:** capital goes strictly to stocks with positive scores, capped at 15% of fund value per stock, with at least seven qualifying stocks required for full deployment.

4. **Regular-hour paced execution:** ordinary portfolio changes spread evenly across ten regular New York stock sessions using a time-weighted average price (TWAP) schedule. Daily buys plus sells may not exceed 10% of trailing seven-session regular-hour perpetual volume, modelled one-sided perpetual slippage may not exceed 25 basis points, and new investor inflows admit up to seven-session deployment capacity [1], [5], [6].

### Two-layer margin and return boundaries

Because spot shares and short perpetuals sit on separate venues that cannot net margin automatically today, sharp stock rallies erode cash on the short account even while the spot shares gain equal value. To protect short accounts across cross-chain transfer delays without parking excessive cash inside every single-stock account, the index uses two dynamic reserve layers calibrated via 99% expected shortfall (ES, the average loss in the worst 1% of historical windows) [3]:

- **Local short margin layer:** each stock's short account holds the higher of exchange initial margin or maintenance margin plus one-hour 99% ES covering upward rallies and negative funding.
- **Shared reserve layer:** whenever any held stock exhausts its raw one-hour target, a shared liquid reserve on the derivatives chain covers aggregate extra maintenance cash across all held stocks over the next three hours, crediting actual posted local cash once with no factor shortcuts.

Rolling reserves update daily at 01:00 UTC using up to two years of trailing history once enough observations exist (after a fixed 2% startup reserve). Whenever fewer than ten joint stress events exist, the shared reserve falls back to the largest combined four-hour historical demand. Before overnight, weekend, and holiday closures, the index pre-funds a separate cash allowance covering the largest two-year daily reserve jump times scheduled closed-market updates.

Headline return replays follow one explicit accounting boundary: hourly funding simulations hold spot-perpetual price gaps flat between bars and assume margin transfers settle between hourly observations. Reported yields therefore measure net funding after borrowing interest and modelled trading costs, while price-basis drift, forced closure losses, corporate-action friction, gas fees, and terminal unwind costs are studied separately in the companion notes.

## Parameter design and leverage limits

Every parameter sweep replays the same 33-week development period (including one startup week) on total fund value so every candidate rule shares one capital denominator. On that clock, our 1.25 times baseline returns 5.96% annualised (weekly Sharpe 7.64) on $34.43 million of admitted capital. Across 275 test configurations, 263 finished funded, one finished unfunded (a 5% per-stock cap), eleven failed solvency checks at 85% to 98% LTV, and zero halted for margin reserve rules [4].

### Spot leverage and the solvency limit

Higher spot borrowing boosts percentage yield while lowering Sharpe stability and shrinking investor capacity. Figure 11 tests baseline spot LTV from 0% (no borrowing) to 50% (2.00 times spot leverage). Annualised return rises from 5.65% to 6.86%, while weekly Sharpe drops from 8.84 to 5.69 as fixed 6% loan interest magnifies negative-funding weeks, and admitted capital shrinks from $42.90 million to $21.73 million as borrowed notional hits volume ceilings sooner.

![Figure 11: In-sample annualised return, weekly Sharpe, and admitted capital across spot LTV settings from 0% to 50%. The baseline uses 20% LTV (1.25 times leverage).](figures/ltv.png)

*Figure 11. In-sample annualised return, weekly Sharpe, and admitted capital across spot LTV settings from 0% to 50%. The baseline uses 20% LTV (1.25 times leverage).*

Figure 12 extends spot LTV up to 80% (5.00 times spot leverage) over a matched 21-week funded window on deployed capital. Yield rises from 7.72% at 30% LTV to 12.20% at 80% LTV, yet weekly Sharpe drops from 7.92 to 3.86 as return uncertainty more than triples (2.22% to 7.33%). Every setting from 85% through 98% LTV fails per-position solvency checks because combined spot debt and borrowed short margin exceed spot collateral. Keeping the core index at 20% LTV (1.25 times leverage) preserves high Sharpe stability, wide capacity, and ample distance from solvency limits.

![Figure 12: Matched-period deployed-capital yield and weekly Sharpe across completed spot borrowing settings up to 80% LTV (2 March to 26 July 2026). Error bars show one standard deviation.](figures/spot-leverage-clean.png)

*Figure 12. Matched-period deployed-capital yield and weekly Sharpe across completed spot borrowing settings up to 80% LTV (2 March to 26 July 2026). Error bars show one standard deviation.*

### Lookback, stock count, and trading speed

Three design choices govern turnover and scale: signal lookback, stock count, and execution speed. Figure 13 tests eight lookbacks from 1 to 90 days. One-day signals churn and drop return to 4.26% (Sharpe 5.68), while 90-day signals lag regime shifts (3.88%, Sharpe 4.97). The 21-day lookback peaks on both return (5.96%) and Sharpe (7.64).

![Figure 13: Annualised fund-value return and weekly Sharpe across eight funding lookbacks from 1 to 90 days at 1.25 times spot leverage.](figures/lookback.png)

*Figure 13. Annualised fund-value return and weekly Sharpe across eight funding lookbacks from 1 to 90 days at 1.25 times spot leverage.*

Figure 14 compares four stock pools under both funding ranking and equal weighting. Seven large technology stocks reach Sharpe 9.24 (5.62% return) yet admit only $10.87 million. Our top-20 ranked rule admits $34.43 million at 5.96% return (Sharpe 7.64), while all ranked names admit $48.58 million at 6.17% (Sharpe 7.56). Funding ranking beats equal weighting on both Sharpe and capacity in every pool.

![Figure 14: Weekly Sharpe ratio and admitted capital across eight stock-pool and weighting rules at 1.25 times spot leverage.](figures/universes.png)

*Figure 14. Weekly Sharpe ratio and admitted capital across eight stock-pool and weighting rules at 1.25 times spot leverage.*

Figure 15 varies rebalancing speed from 1 to 28 US trading sessions. One-session rebalancing cuts Sharpe to 5.06 (5.64% return) through slippage. Ten sessions earn 5.96% (Sharpe 7.64), close to the twelve-session Sharpe peak (7.73 at 5.84%), before signal decay drags 28-session return down to 3.97% (Sharpe 6.44).

![Figure 15: Annualised return and weekly Sharpe across 28 rebalancing durations from 1 to 28 US trading sessions at 1.25 times spot leverage.](figures/twap.png)

*Figure 15. Annualised return and weekly Sharpe across 28 rebalancing durations from 1 to 28 US trading sessions at 1.25 times spot leverage.*

## Active reserves, venue mix, and on-chain structure

### Dynamic margin reserves through time

Dynamic margin buffers adapt daily as holdings rotate and stock volatility changes. Figure 16 stacks local short margin beneath the shared ES reserve as percentages of total short value through 26 July 2026. Once rolling ES activated in February 2026, the shared reserve averaged $334,975 (peaking at $654,221) while separate closed-market cash peaked at $1,633,383. On 26 July 2026, joint three-hour shared bridge ES equalled $598,616 (1.69% of fund value) versus $1.14 million standalone, and external reporting fees scaled down sharply with fund size [3].

![Figure 16: In-sample local short margin stacked below the shared ES reserve through 26 July 2026 as percentages of short value, excluding separate closure cash.](figures/published-es-margin-is.png)

*Figure 16. In-sample local short margin stacked below the shared ES reserve through 26 July 2026 as percentages of short value, excluding separate closure cash.*

### Cross-margin and inclusive universes

Cross-margin perpetual markets carry an exchange insurance fund, whereas isolated-margin markets do not. We therefore compare our full 20-stock inclusive universe against a 10-stock control and a retrospective 10-stock cross-margin subset (using Hyperliquid's 27 November 2026 cross-margin list, keeping separate per-stock collateral accounting throughout). Table 2 and Figure 17 report deployed-capital performance across all three settings.

| Portfolio | IS yield | IS Sharpe | OOS yield | OOS Sharpe | Admitted USD |
|---|---:|---:|---:|---:|---:|
| Inclusive 20 | 6.67% | 7.74 | 5.01% | 9.17 | $34.43M |
| Inclusive 10 | 6.61% | 7.33 | 4.37% | 8.18 | $20.32M |
| Cross-only 10 | 7.92% | 9.06 | 5.87% | 11.33 | $19.87M |

Trimming the inclusive universe from 20 stocks to 10 lowers capacity from $34.43 million to $20.32 million and trims continuation yield from 5.01% to 4.37%. The retrospective 10-stock cross-margin subset retains $19.87 million of capacity at 7.92% in sample (Sharpe 9.06) and 5.87% out of sample (Sharpe 11.33). Because cross-margin listings expanded over time, this subset provides a retrospective structural comparison under a dated cross-margin list. Live operations can trade both cross-margin and isolated-margin markets alongside active auto-deleveraging controls [7].

![Figure 17: Development fund-value returns and admitted capital comparing Inclusive 20, Inclusive 10, and retrospective Cross-only 10 portfolios at 1.25 times spot leverage.](figures/cross-margin-universe.png)

*Figure 17. Development fund-value returns and admitted capital comparing Inclusive 20, Inclusive 10, and retrospective Cross-only 10 portfolios at 1.25 times spot leverage.*

### On-chain system overview

On-chain execution separates investor shares, per-stock hedged pair contracts, stablecoin lending pools, and shared margin reserves into independent smart-contract layers across the spot and derivatives chains [5]. Figure 18 illustrates the conceptual economic flow at 1.25 times spot leverage. Investors deposit stablecoins into a top-level index contract that allocates across per-stock pairs, borrowing stablecoins against hedged collateral, backing short margin accounts with a shared derivatives-chain reserve, and settling holder redemptions strictly during regular US stock market hours. Companion notes detail the contract architecture, precompile audit, corporate-action freezes, and session-gated liquidation design [5], alongside empirical tracking error [6] and auto-deleveraging recovery [7].

![Figure 18: Conceptual modular index, per-stock basis pair, and shared margin reserve structure at 1.25 times spot leverage.](figures/strategy-overview.png)

*Figure 18. Conceptual modular index, per-stock basis pair, and shared margin reserve structure at 1.25 times spot leverage.*

## Limits of these estimates

An earlier study evaluated this index at 2.00 times spot leverage (50% LTV) with a fixed 2% shared reserve, earning 7.69% in sample (Sharpe 5.61) and 4.74% out of sample (Sharpe 5.36) on deployed capital. Moving to 1.25 times spot leverage with rolling ES reserves and closed-market cash planning traded roughly one percentage point of in-sample yield for far higher risk-adjusted stability (Sharpe 7.74 in sample, 9.17 out of sample) and wider capacity.

Five boundaries apply to all figures in this paper.

**Flat-price funding accounting.** Headline net yields exclude spot-perpetual price-basis drift, forced closure slippage, corporate-action friction, and full unwind costs.

**Retrospective execution and lending inputs.** October 2026 indicative spot quotes, archived perpetual order books, and early volume estimates are applied across earlier months, and historical issuer minting and lending capacity remain unverified.

**Continuation status.** The ten-week continuation through 5 October 2026 appeared in prior automated checks and tests chronological rule stability under frozen rules.

**Historical reserve bounds.** Both the sparse-sample maximum and closed-market cash allowance rely on past two-year windows and cannot guarantee coverage against unseen shocks.

**External operating fees.** Blockchain gas and cross-chain reporting costs sit outside net strategy yield and require live verification alongside realised transfer latency.

## Appendix: Companion research papers

Detailed technical analyses supporting each component of the Crypto-Equity Basis Risk Premia Index are available in seven standalone companion notes listed below. Please contact the Keyring team to request copies or discuss any topic in more detail.

- [1] A. McFarlane, "Spot Execution Venues and Price Basis," Keyring Research Note 1, Dec. 2026.
- [2] A. McFarlane, "Stablecoin Lending and Borrowing Costs," Keyring Research Note 2, Dec. 2026.
- [3] A. McFarlane, "Two-Layer Margin and Bridge Stress," Keyring Research Note 3, Dec. 2026.
- [4] A. McFarlane, "Signal Construction and Leverage Limits," Keyring Research Note 4, Dec. 2026.
- [5] A. McFarlane, "Protocol Architecture and Liquidations," Keyring Research Note 5, Dec. 2026.
- [6] A. McFarlane and S. Gujrati, "Tracking Error in Hedged Tokenised Equities," Keyring Research Note 6, Dec. 2026 ([PDF](../06-hedging-and-tracking-error/06-hedging-and-tracking-error.pdf), [Markdown](../06-hedging-and-tracking-error/06-hedging-and-tracking-error.md)).
- [7] A. McFarlane and S. Gujrati, "Auto-Deleveraging Risk on Short Perpetual Swaps," Keyring Research Note 7, Dec. 2026 ([PDF](../07-auto-deleveraging-risk-and-recovery/07-auto-deleveraging-risk-and-recovery.pdf), [Markdown](../07-auto-deleveraging-risk-and-recovery/07-auto-deleveraging-risk-and-recovery.md)).
