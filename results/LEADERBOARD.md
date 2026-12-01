# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 11:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1935 windows, 43247 settled trades, 400 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 968 | 34.1 | 35.2 | $-754.00 | -7.8% | $246.00 | -1.8 | done | can't tell from luck |
| value_ev10 | 2235 | 38.6 | 39.0 | $-1090.66 | -4.9% | $-90.66 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 4205 | 50.4 | 49.7 | $-1250.90 | -3.0% | $-250.90 | -1.9 | done | can't tell from luck |
| reversal_60m_0.30pct | 3512 | 51.1 | 50.9 | $-1454.10 | -4.1% | $-454.10 | -2.5 | done | losing for real |
| value_ev5 | 3327 | 40.6 | 41.0 | $-1584.93 | -4.8% | $-584.93 | -2.3 | done | losing for real |
| momentum_60m_0.30pct | 3512 | 48.9 | 49.1 | $-1889.13 | -5.4% | $-889.13 | -3.2 | done | losing for real |
| trend_filter | 2497 | 48.4 | 50.2 | $-2204.35 | -8.8% | $-1204.35 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4205 | 49.6 | 50.3 | $-2270.48 | -5.4% | $-1270.48 | -3.5 | done | losing for real |
| coinflip | 6262 | 50.2 | 49.9 | $-2378.01 | -3.8% | $-1378.01 | -3.0 | done | losing for real |
| always_up | 6262 | 48.5 | 49.0 | $-3516.48 | -5.6% | $-2516.48 | -4.4 | done | losing for real |
| momentum_5m_0.00pct | 6262 | 50.2 | 51.2 | $-3859.51 | -6.2% | $-2859.51 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12433 | 48.1 | 48.4 | $-6379.86 |
| ETH | 13504 | 48.0 | 47.4 | $-6288.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
