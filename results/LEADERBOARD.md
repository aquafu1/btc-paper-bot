# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 2:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1946 windows, 43403 settled trades, 387 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 978 | 34.6 | 35.2 | $-623.53 | -6.4% | $376.47 | -1.5 | done | can't tell from luck |
| value_ev10 | 2250 | 38.9 | 39.0 | $-907.92 | -4.0% | $92.08 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4219 | 50.4 | 49.7 | $-1240.81 | -2.9% | $-240.81 | -1.9 | done | can't tell from luck |
| value_ev5 | 3344 | 40.8 | 41.0 | $-1422.20 | -4.3% | $-422.20 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3520 | 51.1 | 50.9 | $-1450.27 | -4.1% | $-450.27 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3520 | 48.9 | 49.1 | $-1877.70 | -5.3% | $-877.70 | -3.1 | done | losing for real |
| trend_filter | 2507 | 48.4 | 50.2 | $-2205.33 | -8.8% | $-1205.33 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4219 | 49.6 | 50.3 | $-2212.87 | -5.2% | $-1212.87 | -3.4 | done | losing for real |
| coinflip | 6282 | 50.2 | 49.9 | $-2400.64 | -3.8% | $-1400.64 | -3.0 | done | losing for real |
| always_up | 6282 | 48.5 | 49.0 | $-3503.38 | -5.6% | $-2503.38 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6282 | 50.1 | 51.2 | $-3817.97 | -6.1% | $-2817.97 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12513 | 48.1 | 48.4 | $-6192.94 |
| ETH | 13580 | 48.0 | 47.4 | $-5885.47 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
