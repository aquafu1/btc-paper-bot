# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:45 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1795 windows, 41154 settled trades, 373 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 904 | 33.7 | 35.2 | $-781.57 | -8.6% | $218.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4014 | 50.7 | 49.8 | $-1074.48 | -2.7% | $-74.48 | -1.7 | done | can't tell from luck |
| reversal_60m_0.30pct | 3322 | 51.3 | 50.9 | $-1326.36 | -4.0% | $-326.36 | -2.3 | done | losing for real |
| value_ev10 | 2115 | 37.9 | 39.0 | $-1351.31 | -6.4% | $-351.31 | -2.4 | done | losing for real |
| value_ev5 | 3148 | 40.0 | 40.9 | $-1883.36 | -6.0% | $-883.36 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3322 | 48.7 | 49.2 | $-1928.22 | -5.8% | $-928.22 | -3.3 | done | losing for real |
| trend_filter | 2375 | 48.2 | 50.3 | $-2255.11 | -9.5% | $-1255.11 | -4.7 | done | losing for real |
| coinflip | 5980 | 50.2 | 49.8 | $-2325.64 | -3.9% | $-1325.64 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4014 | 49.3 | 50.2 | $-2382.43 | -5.9% | $-1382.43 | -3.8 | done | losing for real |
| always_up | 5980 | 48.4 | 49.0 | $-3534.90 | -5.9% | $-2534.90 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5980 | 50.1 | 51.2 | $-3812.10 | -6.4% | $-2812.10 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11434 | 47.9 | 48.4 | $-6571.45 |
| ETH | 12410 | 47.8 | 47.4 | $-6499.79 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
