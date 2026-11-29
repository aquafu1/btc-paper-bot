# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1771 windows, 40832 settled trades, 381 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 895 | 33.9 | 35.2 | $-748.45 | -8.4% | $251.55 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3978 | 50.6 | 49.8 | $-1127.12 | -2.8% | $-127.12 | -1.8 | done | can't tell from luck |
| value_ev10 | 2098 | 38.0 | 39.0 | $-1296.85 | -6.2% | $-296.85 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3302 | 51.1 | 50.9 | $-1425.12 | -4.3% | $-425.12 | -2.5 | done | losing for real |
| value_ev5 | 3118 | 40.1 | 40.9 | $-1809.66 | -5.8% | $-809.66 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3302 | 48.9 | 49.2 | $-1826.16 | -5.5% | $-826.16 | -3.2 | done | losing for real |
| trend_filter | 2362 | 48.3 | 50.3 | $-2177.73 | -9.2% | $-1177.73 | -4.6 | done | losing for real |
| coinflip | 5933 | 50.2 | 49.9 | $-2290.25 | -3.9% | $-1290.25 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 3978 | 49.4 | 50.2 | $-2302.99 | -5.8% | $-1302.99 | -3.7 | done | losing for real |
| always_up | 5933 | 48.4 | 49.0 | $-3556.63 | -6.0% | $-2556.63 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5933 | 50.1 | 51.3 | $-3796.93 | -6.4% | $-2796.93 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11266 | 47.9 | 48.5 | $-6362.20 |
| ETH | 12256 | 47.8 | 47.5 | $-6411.46 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
