# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1843 windows, 41866 settled trades, 343 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 919 | 33.7 | 35.1 | $-789.78 | -8.6% | $210.22 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4082 | 50.6 | 49.7 | $-1077.82 | -2.6% | $-77.82 | -1.7 | done | can't tell from luck |
| value_ev10 | 2150 | 38.2 | 39.0 | $-1253.15 | -5.8% | $-253.15 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3385 | 51.3 | 50.9 | $-1329.63 | -3.9% | $-329.63 | -2.3 | done | losing for real |
| value_ev5 | 3205 | 40.2 | 41.0 | $-1808.64 | -5.6% | $-808.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3385 | 48.7 | 49.1 | $-1928.80 | -5.7% | $-928.80 | -3.3 | done | losing for real |
| trend_filter | 2424 | 48.3 | 50.2 | $-2196.31 | -9.1% | $-1196.31 | -4.6 | done | losing for real |
| coinflip | 6078 | 50.2 | 49.8 | $-2381.82 | -3.9% | $-1381.82 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 4082 | 49.4 | 50.3 | $-2411.09 | -5.9% | $-1411.09 | -3.8 | done | losing for real |
| always_up | 6078 | 48.5 | 49.0 | $-3525.06 | -5.8% | $-2525.06 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6078 | 50.2 | 51.2 | $-3758.21 | -6.2% | $-2758.21 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11772 | 48.0 | 48.4 | $-6560.68 |
| ETH | 12784 | 47.9 | 47.4 | $-6315.41 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
