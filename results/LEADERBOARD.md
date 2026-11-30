# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 8:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1824 windows, 41602 settled trades, 454 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 917 | 33.7 | 35.1 | $-795.27 | -8.7% | $204.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4056 | 50.7 | 49.8 | $-1051.64 | -2.6% | $-51.64 | -1.6 | done | can't tell from luck |
| value_ev10 | 2140 | 38.0 | 38.9 | $-1303.99 | -6.1% | $-303.99 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3363 | 51.2 | 50.9 | $-1370.59 | -4.1% | $-370.59 | -2.4 | done | losing for real |
| value_ev5 | 3181 | 40.1 | 40.9 | $-1815.26 | -5.7% | $-815.26 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3363 | 48.8 | 49.1 | $-1886.95 | -5.6% | $-886.95 | -3.2 | done | losing for real |
| trend_filter | 2412 | 48.3 | 50.2 | $-2184.49 | -9.1% | $-1184.49 | -4.5 | done | losing for real |
| coinflip | 6038 | 50.2 | 49.8 | $-2309.91 | -3.8% | $-1309.91 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4056 | 49.3 | 50.2 | $-2421.60 | -6.0% | $-1421.60 | -3.8 | done | losing for real |
| always_up | 6038 | 48.4 | 49.0 | $-3598.86 | -6.0% | $-2598.86 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 6038 | 50.1 | 51.2 | $-3805.45 | -6.3% | $-2805.45 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11650 | 47.9 | 48.4 | $-6542.13 |
| ETH | 12642 | 47.8 | 47.4 | $-6417.65 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
