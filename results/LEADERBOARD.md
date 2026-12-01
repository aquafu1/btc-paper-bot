# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 12:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1939 windows, 43297 settled trades, 386 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 971 | 34.3 | 35.3 | $-710.18 | -7.3% | $289.82 | -1.7 | done | can't tell from luck |
| value_ev10 | 2240 | 38.8 | 39.0 | $-1011.69 | -4.5% | $-11.69 | -1.7 | done | can't tell from luck |
| reversal_15m_0.10pct | 4210 | 50.4 | 49.7 | $-1250.21 | -3.0% | $-250.21 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3513 | 51.1 | 50.9 | $-1464.10 | -4.2% | $-464.10 | -2.5 | done | losing for real |
| value_ev5 | 3333 | 40.7 | 41.0 | $-1515.96 | -4.5% | $-515.96 | -2.2 | done | losing for real |
| momentum_60m_0.30pct | 3513 | 48.9 | 49.1 | $-1876.53 | -5.3% | $-876.53 | -3.1 | done | losing for real |
| trend_filter | 2500 | 48.4 | 50.2 | $-2211.76 | -8.8% | $-1211.76 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4210 | 49.6 | 50.3 | $-2251.64 | -5.3% | $-1251.64 | -3.5 | done | losing for real |
| coinflip | 6269 | 50.2 | 49.9 | $-2401.22 | -3.8% | $-1401.22 | -3.0 | done | losing for real |
| always_up | 6269 | 48.5 | 49.0 | $-3586.48 | -5.7% | $-2586.48 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6269 | 50.2 | 51.2 | $-3828.64 | -6.1% | $-2828.64 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12461 | 48.1 | 48.4 | $-6345.81 |
| ETH | 13526 | 48.0 | 47.4 | $-6178.38 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
