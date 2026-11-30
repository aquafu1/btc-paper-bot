# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 9:05 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1876 windows, 42331 settled trades, 397 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 931 | 33.7 | 35.2 | $-816.52 | -8.8% | $183.48 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4118 | 50.5 | 49.7 | $-1177.70 | -2.9% | $-177.70 | -1.8 | done | can't tell from luck |
| value_ev10 | 2178 | 38.2 | 39.0 | $-1287.76 | -5.9% | $-287.76 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3430 | 51.3 | 50.9 | $-1338.20 | -3.9% | $-338.20 | -2.3 | done | losing for real |
| value_ev5 | 3249 | 40.3 | 41.0 | $-1819.82 | -5.6% | $-819.82 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3430 | 48.7 | 49.1 | $-1940.31 | -5.7% | $-940.31 | -3.3 | done | losing for real |
| trend_filter | 2448 | 48.4 | 50.2 | $-2151.19 | -8.8% | $-1151.19 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4118 | 49.5 | 50.3 | $-2326.09 | -5.6% | $-1326.09 | -3.7 | done | losing for real |
| coinflip | 6143 | 50.1 | 49.9 | $-2471.85 | -4.0% | $-1471.85 | -3.2 | done | losing for real |
| always_up | 6143 | 48.5 | 49.0 | $-3557.11 | -5.8% | $-2557.11 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6143 | 50.3 | 51.2 | $-3704.81 | -6.0% | $-2704.81 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11989 | 48.0 | 48.5 | $-6680.36 |
| ETH | 13032 | 47.9 | 47.4 | $-6326.75 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
