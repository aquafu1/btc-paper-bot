# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1986 windows, 43996 settled trades, 392 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 1006 | 34.3 | 35.3 | $-739.58 | -7.4% | $260.42 | -1.8 | done | can't tell from luck |
| value_ev10 | 2299 | 38.8 | 39.0 | $-989.00 | -4.3% | $11.00 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4275 | 50.5 | 49.7 | $-1203.22 | -2.8% | $-203.22 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3558 | 51.1 | 50.8 | $-1488.23 | -4.2% | $-488.23 | -2.5 | done | losing for real |
| value_ev5 | 3401 | 40.7 | 41.0 | $-1523.04 | -4.5% | $-523.04 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3558 | 48.9 | 49.1 | $-1883.32 | -5.3% | $-883.32 | -3.1 | done | losing for real |
| trend_filter | 2535 | 48.4 | 50.2 | $-2193.92 | -8.7% | $-1193.92 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4275 | 49.5 | 50.2 | $-2317.09 | -5.4% | $-1317.09 | -3.6 | done | losing for real |
| coinflip | 6363 | 50.2 | 49.9 | $-2436.56 | -3.8% | $-1436.56 | -3.1 | done | losing for real |
| always_up | 6363 | 48.5 | 49.0 | $-3554.03 | -5.6% | $-2554.03 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6363 | 50.1 | 51.2 | $-3870.48 | -6.1% | $-2870.48 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12811 | 48.1 | 48.4 | $-6345.48 |
| ETH | 13875 | 47.9 | 47.3 | $-6268.75 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
