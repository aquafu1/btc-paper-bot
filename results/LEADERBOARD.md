# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 11:15 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1885 windows, 42452 settled trades, 386 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 933 | 33.7 | 35.2 | $-836.52 | -9.0% | $163.48 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 4133 | 50.5 | 49.7 | $-1161.93 | -2.8% | $-161.93 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3440 | 51.4 | 50.9 | $-1259.42 | -3.7% | $-259.42 | -2.2 | done | losing for real |
| value_ev10 | 2181 | 38.2 | 39.0 | $-1296.15 | -5.9% | $-296.15 | -2.3 | done | losing for real |
| value_ev5 | 3256 | 40.3 | 41.0 | $-1805.73 | -5.5% | $-805.73 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3440 | 48.6 | 49.1 | $-2020.79 | -5.9% | $-1020.79 | -3.4 | done | losing for real |
| trend_filter | 2456 | 48.3 | 50.2 | $-2231.19 | -9.1% | $-1231.19 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 4133 | 49.5 | 50.3 | $-2349.22 | -5.7% | $-1349.22 | -3.7 | done | losing for real |
| coinflip | 6160 | 50.2 | 49.9 | $-2411.74 | -3.9% | $-1411.74 | -3.1 | done | losing for real |
| always_up | 6160 | 48.4 | 49.0 | $-3592.84 | -5.8% | $-2592.84 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6160 | 50.2 | 51.2 | $-3778.97 | -6.1% | $-2778.97 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12054 | 48.0 | 48.5 | $-6754.51 |
| ETH | 13088 | 47.9 | 47.4 | $-6405.75 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
