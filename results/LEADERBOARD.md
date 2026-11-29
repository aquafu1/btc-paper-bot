# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 5:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1764 windows, 40709 settled trades, 383 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 892 | 33.9 | 35.2 | $-743.18 | -8.3% | $256.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3966 | 50.7 | 49.8 | $-1063.60 | -2.7% | $-63.60 | -1.7 | done | can't tell from luck |
| value_ev10 | 2090 | 38.1 | 39.0 | $-1263.19 | -6.0% | $-263.19 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3290 | 51.1 | 50.9 | $-1416.02 | -4.3% | $-416.02 | -2.5 | done | losing for real |
| value_ev5 | 3106 | 40.1 | 40.9 | $-1756.72 | -5.7% | $-756.72 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3290 | 48.9 | 49.2 | $-1804.12 | -5.5% | $-804.12 | -3.1 | done | losing for real |
| trend_filter | 2355 | 48.3 | 50.3 | $-2172.75 | -9.2% | $-1172.75 | -4.6 | done | losing for real |
| coinflip | 5918 | 50.2 | 49.9 | $-2313.14 | -3.9% | $-1313.14 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3966 | 49.3 | 50.2 | $-2344.00 | -5.9% | $-1344.00 | -3.8 | done | losing for real |
| always_up | 5918 | 48.3 | 49.0 | $-3600.93 | -6.1% | $-2600.93 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5918 | 50.1 | 51.3 | $-3777.84 | -6.4% | $-2777.84 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11213 | 47.9 | 48.5 | $-6287.81 |
| ETH | 12186 | 47.8 | 47.5 | $-6383.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
