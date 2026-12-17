# Tracking Error in Hedged Tokenised Equities

**RESEARCH NOTE 6 — HEDGE MECHANICS AND PRICE TRACKING**

Alexander McFarlane and Sahil Gujrati  
Keyring.Network (Cayman) Ltd.  
1 December 2026

## Abstract

A basis strategy hedges spot tokenised shares with an equal short perpetual swap so ordinary share price moves cancel out while the short collects funding payments. That hedge slips whenever the two instruments drift apart in price or whenever one leg executes late or at the wrong share size. We decompose hedge error into price-gap drift and quantity mismatch, then measure hourly and daily tracking across the 20 most liquid equity perpetuals on Hyperliquid with matching spot shares as of 4 November 2026. Spot-perpetual price gaps stay modest and bounce back rapidly within a single day, cutting daily tracking volatility to a fraction of independent hourly swings while positive funding compounds steadily. Because ongoing price gaps mean-revert on their own, execution timing and exact share matching govern live hedge quality. Submitting both legs together during active US market hours, enforcing tight fill deadlines and volatility-scaled tolerances, and reconciling positions continuously keep tracking error bounded.

## Sources of hedge tracking error

Suppose a portfolio holds 100 tokenised shares of a US stock and sells short 100 matching perpetual swap contracts. If both instruments track the same stock at one share per unit, a $5 stock drop loses $500 on spot shares and earns $500 on the short swap. Price profit cancels to zero, leaving only funding income.

In real markets, hedge error comes from two completely separate sources. Let $q$ be the number of spot tokens held, $a$ the underlying shares represented by each spot token, $m$ the shares represented by each perpetual contract, and $h$ the actual short swap quantity held. Exact share matching requires setting the short size $h^*$ so that a common share price move $\Delta p$ cancels to zero:

$$
h^* = \frac{q a}{m}, \qquad (q a - h^* m)\,\Delta p = 0.
$$

When each spot token and each swap contract equals one share ($a = m = 1$), exact matching simply means $h^* = q$. Over any hour where the spot price changes by $\Delta P_L$ and the perpetual price changes by $\Delta P_F$, net price profit or loss splits cleanly into price-gap drift plus quantity mismatch:

$$
q\,\Delta P_L - h\,\Delta P_F = q\left(\Delta P_L - \frac{a}{m}\,\Delta P_F\right) + \left(\frac{q a}{m} - h\right)\Delta P_F.
$$

The first term measures pure price divergence, called the basis, $b_t = P_{L,t} - (a/m)\,P_{F,t}$. The second term disappears whenever our short matches our spot shares ($h = h^*$), and otherwise exposes the portfolio to share-price direction because of contract rounding or delayed short execution.

Now look at what happens to the first term over many hours when quantities stay matched ($h = h^*$). Summing Equation (2) across $T$ consecutive hours cancels every intermediate bounce, leaving only the starting and ending basis:

$$
\sum_{t=1}^{T} \left(q\,\Delta P_{L,t} - h^*\,\Delta P_{F,t}\right) = q\,(b_T - b_0).
$$

Equation (3) explains why basis trading works over multi-day holding periods. Ordinary stock volatility grows with the square root of time ($\sqrt{T}$), because random daily moves pile up. By contrast, a temporary spot-perpetual price gap that opens at noon and closes by 4 p.m. adds hourly noise yet adds zero multi-day loss once it reverts.

## Hourly price tracking across 20 tokenised stocks

To test Equation (3) on live markets, we measure pure price-gap error with zero execution delay ($h = h^*$) across the 20 most liquid equity perpetuals on Hyperliquid with matching spot shares as of 4 November 2026. Using October 2026 hourly prices (spot five-minute trade closes paired with Hyperliquid perpetual order book midpoints), we compute hourly hedge error $\varepsilon_t = (q\,\Delta P_{L,t} - h^*\,\Delta P_{F,t}) / (q\,P_{L,t-1})$ in basis points (where one basis point equals 0.01%).

Figure 1 compares hourly tracking error during regular New York stock market hours against all other hours across all 20 stocks, sorted from tightest to widest average error.

![Figure 1: Hourly hedge error across the 20 most liquid matched equity perpetuals (9,262 valid hours, 3 to 30 October 2026, log scale). Bars span median to 99th percentile; dots show means.](figures/hedge-matched-hourly-errors.png)

*Figure 1. Hourly hedge error across the 20 most liquid matched equity perpetuals (9,262 valid hours, 3 to 30 October 2026, log scale). Bars span median to 99th percentile; dots show means.*

Over all hours, average absolute hourly error runs from 5.05 basis points on `GOOGL` up to 28.04 basis points on `KORU`. Pooled average error is 13.41 basis points during New York hours and 11.23 basis points outside regular hours, with average signed error near zero (`-0.19` basis points in session and `+0.13` outside), confirming zero persistent directional bias. Large US stocks (`GOOGL`, `AAPL`, `NVDA`, `META`, and `TSLA`) track within 4.4 to 8.1 basis points per hour, while triple-leveraged exchange-traded funds (`SOXL` and `KORU`) fluctuate four to five times more widely. Table 1 lists representative stocks across that range.

| Stock | Hours | US session | Off hours | 99th pct | Basis SD | Funding/day |
|---|---:|---:|---:|---:|---:|---:|
| GOOGL | 458 | 5.65 | 4.79 | 29.21 | 5.97 | 2.52 |
| AAPL | 452 | 6.72 | 4.43 | 35.60 | 6.17 | 0.45 |
| NVDA | 474 | 7.68 | 5.40 | 31.46 | 6.82 | 1.43 |
| META | 453 | 8.14 | 5.72 | 39.20 | 7.77 | 2.27 |
| TSLA | 458 | 7.89 | 6.00 | 39.00 | 7.73 | 1.98 |
| MU | 471 | 11.84 | 10.00 | 52.08 | 10.89 | 2.15 |
| INTC | 467 | 13.42 | 11.00 | 56.64 | 12.65 | 2.32 |
| CRCL | 497 | 15.60 | 11.92 | 57.99 | 13.07 | 2.98 |
| SNDK | 490 | 14.73 | 12.73 | 79.64 | 13.82 | 2.99 |
| SOXL | 455 | 30.50 | 22.80 | 107.14 | 25.99 | 2.96 |
| KORU | 452 | 26.83 | 28.59 | 131.05 | 30.34 | 2.07 |

A cross-check on `NVDA` comparing direct issuer order book midpoints against exchange trade candles over overlapping October hours confirms that the spot price proxy barely changes aggregate error (6.04 basis points using direct midpoints versus 5.89 basis points using trade candles). Individual hours still differed by 5.42 basis points on average because trade candles include bid-ask bounce and timestamp offsets.

## Daily reversion of hourly tracking error

If hourly price gaps drifted randomly like stock prices, 24-hour tracking standard deviation would grow by $\sqrt{24}$ (nearly five times the hourly figure), ranging from 37.30 basis points on `GOOGL` to 197.54 basis points on `KORU`. Real 24-hour windows show the exact opposite: observed 24-hour standard deviations stay between 7.05 basis points (`TSLA`) and 73.36 basis points (`KORU`), just 0.12 to 0.47 times random-walk scaling.

Figure 2 compares observed 24-hour tracking volatility against independent hourly scaling across all 20 stocks. Every single stock exhibits strong daily mean reversion, compressing tracking volatility by a factor of two to eight.

![Figure 2: Observed 24-hour hedge error standard deviation versus independent random-walk scaling across 20 matched equity perpetuals (3 to 30 October 2026), with compression ratios.](figures/hedge-daily-reversion.png)

*Figure 2. Observed 24-hour hedge error standard deviation versus independent random-walk scaling across 20 matched equity perpetuals (3 to 30 October 2026), with compression ratios.*

That daily cancellation explains why basis noise stays small next to funding income over multi-day holding periods. Across the 12 cross-margin markets in this sample, basis standard deviation stays between 5.97 and 14.26 basis points, and 24-hour tracking volatility spans 7.05 basis points (`TSLA`) to 42.17 basis points (`DRAM`). Over the same four weeks, hourly funding paid shorts positively in 19 of 20 stocks (0.45 to 3.16 basis points per day, summing to 88.4 basis points on `NBIS`), while only `SKHY` paid slightly negative funding (`-0.08` basis points per day). Basis noise bounces inside a narrow range while funding income compounds steadily.

## Tracking error controls

Because temporary basis moves reverse within a day, controlling live tracking error comes down to eliminating the second term of Equation (2). That requires keeping share mismatch ($q a / m - h$) and timing lag between the spot and short legs near zero at entry, during holding, and at exit. Five general design controls enforce tight hedging.

**Direct short execution alongside spot fills.** Submitting the short swap on the derivatives chain in the same cycle as the spot fill removes cross-chain bridge wait times from trade execution. Asynchronous bridge messages handle valuation reporting and margin transfers separately.

**Short opening deadlines and volatility-scaled tolerances.** Pairing short opening reversal deadlines with tight steady-state fill limits and price tolerances scaled to short-term stock volatility ($\sigma$) and execution delay ($\Delta t$) keeps fast markets from stalling fills while capping execution slip.

**Receipt-verified quantities and rounding limits.** Setting each short directly from confirmed on-chain token settlement receipts and capping unhedged residuals below one perpetual contract increment keeps rounding mismatch negligible on institutional orders.

**Regular US market hours.** Restricting ordinary rebalancing to regular New York trading sessions ensures underlying stock exchanges, spot liquidity providers, price feeds, and perpetual order books stay active together.

**Continuous reconciliation and share-ratio checks.** Continuous position reconciliation corrects quantity mismatches promptly, while auditing exact share conversion ratios ($a$ and $m$) across splits and dividends prevents silent quantity drift.

## Limits of these estimates

Four limits apply to these numbers. First, exact share conversion ratios ($a$ and $m$ in Equation 1) must be confirmed per stock across every corporate action instead of assuming 1:1 parity. Second, cash dividends on tokenised shares (net of US withholding tax) and matching perpetual adjustments require live verification across full dividend cycles. Third, October 2026 measurements paired exchange trade candles with perpetual order books. Live trading logs recording simultaneous firm spot fills and perpetual fills are needed to verify execution tracking directly. Fourth, because most excluded intervals occurred outside US market hours and errors revert strongly within a day, October 2026 extreme percentiles describe past dispersion under October 2026 market conditions.
