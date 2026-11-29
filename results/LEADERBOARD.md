# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 2:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1754 windows, 40562 settled trades, 347 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 889 | 33.6 | 35.2 | $-808.76 | -9.1% | $191.24 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3954 | 50.7 | 49.9 | $-1101.65 | -2.8% | $-101.65 | -1.7 | done | can't tell from luck |
| value_ev10 | 2080 | 37.8 | 39.0 | $-1394.66 | -6.7% | $-394.66 | -2.5 | done | losing for real |
| reversal_60m_0.30pct | 3276 | 51.2 | 50.9 | $-1410.94 | -4.3% | $-410.94 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3276 | 48.8 | 49.2 | $-1865.97 | -5.7% | $-865.97 | -3.2 | done | losing for real |
| value_ev5 | 3092 | 39.9 | 40.9 | $-1937.90 | -6.3% | $-937.90 | -3.0 | done | losing for real |
| trend_filter | 2347 | 48.3 | 50.3 | $-2178.09 | -9.3% | $-1178.09 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3954 | 49.3 | 50.2 | $-2354.36 | -6.0% | $-1354.36 | -3.8 | done | losing for real |
| coinflip | 5898 | 50.2 | 49.9 | $-2363.80 | -4.0% | $-1363.80 | -3.1 | done | losing for real |
| always_up | 5898 | 48.4 | 49.0 | $-3535.86 | -6.0% | $-2535.86 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5898 | 50.2 | 51.3 | $-3721.42 | -6.3% | $-2721.42 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11148 | 47.9 | 48.5 | $-6439.15 |
| ETH | 12104 | 47.8 | 47.5 | $-6650.02 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
