# Auto-Deleveraging Risk on Short Perpetual Swaps

**RESEARCH NOTE 7 — FORCED CLOSURE STRESS AND HEDGE RECOVERY**

Alexander McFarlane and Sahil Gujrati  
Keyring.Network (Cayman) Ltd.  
1 December 2026

## Abstract

A basis strategy holds spot shares and shorts matching perpetual swaps so ordinary price moves cancel out while the short earns funding payments. During a sharp crash, however, a perpetual exchange can forcibly close profitable short positions through auto-deleveraging (ADL) to cover bankrupt buyers, leaving the portfolio holding unhedged shares while prices keep falling. Because equity perpetual markets are young and have recorded no forced closures to date, we measure weekend order book depth and stress test a severe market drop to see where this risk concentrates and how fast recovery works. Weekend buy depth falls roughly in half, and forced closure risk concentrates in isolated-margin markets that lack an exchange insurance fund. When a forced closure hits, reopening the short within minutes cuts average loss by 36%, whereas waiting an hour forfeits nearly all protection. Solving auto-deleveraging across cross-margin and isolated-margin accounts relies on two active controls: exiting and re-entering winning shorts to curtail open profit and move down the queue, backed by fast short replacement if a crash hits first.

## How forced closures work

A basis strategy pairs a long spot share with an equal short perpetual swap so ordinary price moves cancel out while the short collects funding payments. Suppose a portfolio holds $100 of shares and opens a $100 short swap. If the share price drops 20% in fifteen minutes to $80, the shares lose $20 while the short swap gains $20, so the combined position breaks even. On the other side of that swap, leveraged buyers who borrowed heavily to bet on rising prices lose all their cash and go bankrupt.

Normally, the exchange closes bankrupt buyers by selling their trades into resting buy orders on the order book, and covers any remaining shortfall from the exchange insurance fund. During a sudden crash, both can run dry before every bankrupt trade clears. When that happens, the exchange uses auto-deleveraging (ADL), an emergency solvency rule that forcibly closes profitable short accounts at the bankruptcy price to balance its ledger. If the exchange closes our profitable short at $80, our hedge vanishes mid-crash and we are left holding unhedged shares while prices are still falling.

Exchanges rank profitable shorts by how much each account has gained and how little cash backs its trade. Using Hyperliquid's published ranking rule as a concrete example, consider a short swap opened at entry price $P_0$ with current price $P_F$, remaining contract units $h_{\mathrm{rem}}$, remaining position value $N_{\mathrm{rem}} = h_{\mathrm{rem}} P_F$, and posted cash $C_{\mathrm{cash}}$. Account balance $E_{\mathrm{acct}}$ (posted cash plus open profit) and queue score $I_{\mathrm{ADL}}$ satisfy:

$$
E_{\mathrm{acct}} = C_{\mathrm{cash}} + h_{\mathrm{rem}}(P_0 - P_F), \qquad I_{\mathrm{ADL}} = \frac{P_F}{P_0}\cdot\frac{N_{\mathrm{rem}}}{E_{\mathrm{acct}}}.
$$

A higher score $I_{\mathrm{ADL}}$ places an account closer to the front of the exchange's forced closure queue. Profitable accounts holding high leverage relative to posted cash stand first in line. Changing a nominal leverage setting on a cross-margin account without changing posted cash leaves $E_{\mathrm{acct}}$ and queue rank untouched.

Public equity perpetual markets are young and have recorded no public ADL events to date. Waiting for a live crash to measure exposure would leave capital unprotected. We ask a conditional question: what happens if the 20 most liquid equity perpetuals on Hyperliquid with matching spot shares (as of 4 November 2026) drop 20% together in 15 minutes? We test both a smooth 15-minute fall and three sudden 7.17% drops that compound to the same 20% decline. To learn whether forced closures trim a small slice of a trade or wipe it out completely, we examine the 10 October 2025 crypto crash (34,983 forced closures across 162 crypto contracts totalling $2.10 billion, with zero equity overlap). Fully 92.65% of selected accounts lost their entire position at once, which is why our stress test models full short removal.

We test an equal-weighted basket across these 20 markets, normalised to $100 of spot shares per stock ($2,000 total, matching the dollar scale in Figures 2 and 3 so every $20 equals 1% of portfolio value). Each stock sits in its own separate margin account with no shared cash across accounts. Eight markets allow 20 times maximum leverage (5% upfront cash, called initial margin) and twelve allow 10 times (10% initial margin), giving an 8.0% average upfront margin. Twelve markets support cross margin backed by the exchange insurance fund, while eight operate in isolated mode with no insurance fund.

## Weekend liquidity and stress test assumptions

Auto-deleveraging begins only when resting buy orders cannot absorb bankrupt buyers, so our first step is measuring how deep those buy orders stay across the week. Using October 2026 order books across these 20 markets, we find that buy orders thin out across every single stock at weekends while US stock exchanges are closed. Median buy depth within 1% of the midpoint drops to 53.1% of weekday depth, spanning 32.2% on `SOXL` and 33.7% on `NBIS` up to 69.2% on `CRCL`. Figure 1 displays the measured weekend depth ratio for every stock.

![Figure 1: Weekend median buy depth within 1% of midpoint as a percentage of weekday depth across the 20 most liquid Hyperliquid equity perpetuals as of 4 November 2026 (180,068 snapshots, 2 October to 2 November 2026).](figures/adl-weekend-liquidity.png)

*Figure 1. Weekend median buy depth within 1% of midpoint as a percentage of weekday depth across the 20 most liquid Hyperliquid equity perpetuals as of 4 November 2026 (180,068 snapshots, 2 October to 2 November 2026).*

Public market feeds show resting buy and sell orders, yet exchanges keep individual trader balances and the live size of the exchange insurance fund private. To run 1,024 simulated crashes split evenly across weekday and weekend starting times from those October order books, we supply four explicit assumptions and test each one from mild to extreme:

- **Buyers close to bankruptcy.** We assume 0.1% of all active trades (open interest) belong to heavily leveraged buyers near bankruptcy. Because this share is unseen, we test from ten times smaller (0.01%) up to ten times larger (1.0%).
- **Other profitable shorts ahead of us in line.** We split the remaining short market across 32 simulated competing traders per stock, with varied account sizes and leverage spread evenly from 2 times up to each market's limit. Because fewer competitors ahead of us raises our risk, we also test 8 competing traders, 128 competing traders, and competitors holding less spare cash.
- **Selling bankrupt trades into the order book.** Because displayed buy orders vanish quickly during a panic, bankrupt sales can use only 25% of resting buy orders within 1% of the midpoint.
- **The exchange insurance fund.** On the 12 cross-margin markets, the exchange insurance fund steps in after resting bids run thin and before auto-deleveraging starts. In the base case, it can absorb up to three times the starting displayed depth and starts with 25% spare capital. We also test a near-empty fund (2% capital) and removing the insurance fund entirely.

Every liquidation and forced closure runs in time order across the 15-minute crash, updating the exchange insurance fund and each trader's cash balance after every step. Whenever our account ties with another trader in the queue, the simulation closes our account first so risk estimates stay cautious.

## Where forced closure risk concentrates

Under the base assumptions, a simultaneous 20% crash bankrupts more leveraged buyers than the exchange's order books and insurance fund can absorb. In every simulated crash, the exchange turns on auto-deleveraging somewhere in the market, and it forcibly closes at least one of our 20 profitable shorts in 50.8% of crashes overall (54.7% at weekends).

| Scenario | Margin ratio | Week average | Weekend |
|---|---:|---:|---:|
| Base case | 8.0% | 50.8% | 54.7% |
| No insurance fund | 8.0% | 83.6% | 85.5% |
| Half trade size | 8.0% | 50.8% | 54.7% |
| Cross-margin 12 | 7.1% | 8.2% | 15.6% |
| Cross-margin full | 7.1% | 8.2% | 15.6% |

Testing one change at a time in Figure 2 and Table 1 (where margin ratio is our posted short cash divided by initial short value) shows where forced closure risk concentrates. Almost all of that risk sits in the eight isolated-margin markets that lack an exchange insurance fund. Restricting the basket to the 12 cross-margin markets cuts market-wide auto-deleveraging from 100% to 28.7% and drops our forced closure risk to 8.2%, even with the full portfolio placed into those 12 stocks (`Cross-only $2,000` in Figure 2). Cutting position size in half (`$50 per name` in Figure 2) halves the dollars at risk while leaving selection unchanged at 50.8%, because the exchange ranks accounts by leverage and profit alone. Figure 2 also plots two lower-leverage reference cases (`10x` and `5x` caps) that lower queue rank solely by parking extra idle cash on the exchange, which directly dilutes return on capital.

![Figure 2: Modelled chance that the exchange forcibly closes at least one of our shorts during a 20% crash across 1,024 weekday and weekend runs (weighted by weekday and weekend hours).](figures/adl-selection-mitigations.png)

*Figure 2. Modelled chance that the exchange forcibly closes at least one of our shorts during a 20% crash across 1,024 weekday and weekend runs (weighted by weekday and weekend hours).*

Private competitor holdings drive the widest spread in outcomes. Changing the number of competing short traders from 8 to 32 to 128 shifts our crash selection from 80.4% to 50.8% to 5.6%. Expanding bankrupt buyers to 1.0% of active trades lifts selection to 94.7%, removing the exchange insurance fund lifts it to 83.6%, and replacing the smooth 15-minute drop with three sudden 7.17% jumps yields 51.1%. When competing short accounts hold less spare cash than we do, they stand ahead of us in every run and our account is never picked.

That 50.8% forced closure rate applies only if a simultaneous 20% 15-minute crash actually happens. To translate it into a seven-day risk estimate over horizon $H$, we assume annual arrival rates for severe crashes ($r_{C,k}$) and smaller non-crash liquidation waves ($r_{O,k}$). Each time period $k$ (weekday or weekend) lasts $T_k$ of the 8,760 hours in a year. Pairing those annual rates with the modelled selection chances during crashes ($p_{C,k}$) and ordinary waves ($p_{O,k}$) under independent random arrivals gives:

$$
P(\text{ADL in } H) = 1 - \exp\!\left(-\sum_{k} \frac{T_k}{8,760}\,\bigl(r_{C,k}\,p_{C,k} + r_{O,k}\,p_{O,k}\bigr)\right).
$$

Ordinary 15-minute price swings outside a 20% crash caused zero forced closures across all historical windows. Table 2 shows how seven-day probabilities shift across assumed annual rates, written as crashes per year over smaller waves per year (so `0.1 / 12` means one crash per decade and twelve smaller waves per year). We also test tripling the crash rate at weekends (`3x weekend rate`) and assuming a 1% selection chance during ordinary waves (`1% outside wave`). Every arrival rate in Table 2 is a scenario input chosen to test sensitivity.

| Sensitivity case | Annual rates | Weekend mult | 7-day prob | Weekend prob | Given crash |
|---|---:|---:|---:|---:|---:|
| Low frequency | 0.1 / 12 | 1x | 0.097% | 0.041% | 50.76% |
| Illustrative | 1 / 52 | 1x | 0.968% | 0.408% | 50.98% |
| Higher frequency | 4 / 365 | 1x | 3.817% | 1.621% | 51.69% |
| 3x weekend rate | 1 / 52 | 3x | 1.775% | 1.218% | 52.89% |
| 1% outside wave | 1 / 52 | 1x | 1.950% | 0.793% | 51.46% |

## Losses after a forced closure and recovery options

After estimating how often forced closure hits, we measure how much money our portfolio loses once a short disappears mid-crash. Across every simulated crash where our account was hit (527 of 1,024 runs), the exchange closed the entire short on at least one stock. Removed short value averaged 8.2% of the basket, rising to 15.0% in the worst 5% of runs (the 95th percentile). Peak unhedged spot exposure averaged 7.2% of basket value (13.9% at the 95th percentile).

Once a short closes early, a portfolio manager faces four practical choices: do nothing for 24 hours, reopen the short swap quickly (after 5 minutes, 60 minutes, or 24 hours), or sell the uncovered spot shares after 60 minutes. We test each policy on the real 24-hour price moves after each simulated crash, using remaining order book depth and an assumed trading fee of 5 basis points (0.05%, where one basis point is one hundredth of a percentage point). Figure 3 plots extra losses against an intact hedge in dollars on the $2,000 test basket (where $20 equals 1% of portfolio value), and Table 3 reports the same outcomes as percentages of portfolio value. The `Unrestored` column counts how many of the 527 affected runs still lacked a replacement short after 24 hours because resting bids ran out.

| Recovery policy | Mean loss | 95th pct | 99th pct | Average time | Unrestored |
|---|---:|---:|---:|---:|---:|
| No recovery | 1.01% | 1.98% | 2.48% | None | 527 |
| Replace 5 min | 0.65% | 1.33% | 1.77% | 7.9 min | 1 |
| Replace 60 min | 0.96% | 1.94% | 2.40% | 61.6 min | 1 |
| Replace 24 h | 1.01% | 1.99% | 2.48% | 1,441.6 min | 1 |
| Sell spot 60m | 1.00% | 2.03% | 2.52% | 61.6 min | 0 |

Speed accounts for almost all of the loss reduction after a forced closure. Reopening the short five minutes after a five-minute detection check cuts average loss by 36%, from 1.01% to 0.65% of portfolio value ($20.16 down to $12.93 on the $2,000 test basket). That five-minute rule also cuts loss in the worst 5% of runs by 32%, from 1.98% down to 1.33%. Waiting 60 minutes gives back nearly all of that saving (0.96% average loss). Selling the uncovered spot share after 60 minutes at an assumed 80 basis point (0.80%) discount leaves a 1.00% average loss and a 2.03% loss at the 95th percentile. Figure 3 compares the 24-hour loss curves across all four recovery policies.

![Figure 3: Cumulative distribution of 24-hour extra losses in USD on the $2,000 test basket (where $20 equals 1% of value) across 527 forced-closure crash runs.](figures/adl-recovery-losses.png)

*Figure 3. Cumulative distribution of 24-hour extra losses in USD on the $2,000 test basket (where $20 equals 1% of value) across 527 forced-closure crash runs.*

Rapid short replacement introduces two secondary risks that require oversight. Under five-minute replacement, 76 of the 527 affected runs suffered a second forced closure while the crash continued, so fast re-entry must stay monitored until volatility subsides. Zero reopened shorts faced margin liquidation during post-crash price rebounds in this sample, though a sharper rebound could still strain local short cash.

## How we solve auto-deleveraging risk

Because trading isolated-margin markets remains part of the strategy alongside cross-margin markets, avoiding isolated markets removes only part of the problem, and parking extra idle cash dilutes return on capital. Solving auto-deleveraging across both cross-margin and isolated-margin accounts relies on two active controls:

1. **Exit and re-enter winning shorts to curtail open profit:** because exchanges target accounts with large open gains first, closing a profitable short and immediately reopening it locks in realised cash and resets open profit to zero. On a stock that falls from $100 to $80, rolling the short resets entry price to $80 and open profit to $0, moving the account down the ADL queue across cross-margin and isolated-margin markets without parking idle cash. The practical trade-off is choosing a profit reset threshold that balances queue protection against round-trip trading fees.
2. **Monitor continuously and automate fast hedge recovery:** if a sudden crash causes an early closure before a profit reset completes, ADL converts the short into cash on the perpetual exchange while spot shares remain exposed to further drops. Because waiting an hour forfeits nearly all protection, a production system should detect closures within seconds, pause new exposure, and reopen closed shorts within minutes while watching for repeat closures.

## Limits of these estimates

Five limits apply to these numbers. First, private competitor accounts drive a wide spread in selection chance (5.6% to 80.4%) and cannot replace real exchange records. Second, our static crash simulation held short entry prices fixed and did not model dynamic profit-reset rolls, so setting exact roll thresholds against trading fees remains a next step. Third, severe crash frequencies on equity perpetuals remain unmeasured in live trading, keeping seven-day probabilities dependent on assumed arrival rates. Fourth, reported 24-hour recovery losses omit funding shifts, borrowing interest, network fees, and cross-chain transfer delays. Fifth, moving from stress scenarios to calibrated risk forecasts will require live forced closure records, exchange insurance fund disclosures, and measured recovery executions as equity perpetual markets mature.
