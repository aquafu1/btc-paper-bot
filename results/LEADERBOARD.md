# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 6:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1770 windows, 40808 settled trades, 400 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 894 | 33.8 | 35.2 | $-763.18 | -8.5% | $236.82 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3976 | 50.6 | 49.8 | $-1131.85 | -2.8% | $-131.85 | -1.8 | done | can't tell from luck |
| value_ev10 | 2096 | 38.0 | 39.0 | $-1301.58 | -6.2% | $-301.58 | -2.3 | done | losing for real |
| reversal_60m_0.30pct | 3300 | 51.1 | 50.9 | $-1442.67 | -4.4% | $-442.67 | -2.6 | done | losing for real |
| value_ev5 | 3115 | 40.1 | 40.9 | $-1804.39 | -5.8% | $-804.39 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3300 | 48.9 | 49.2 | $-1806.16 | -5.5% | $-806.16 | -3.1 | done | losing for real |
| trend_filter | 2361 | 48.3 | 50.3 | $-2192.46 | -9.3% | $-1192.46 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3976 | 49.4 | 50.2 | $-2302.36 | -5.8% | $-1302.36 | -3.7 | done | losing for real |
| coinflip | 5930 | 50.2 | 49.9 | $-2303.16 | -3.9% | $-1303.16 | -3.0 | done | losing for real |
| always_up | 5930 | 48.4 | 49.0 | $-3551.36 | -6.0% | $-2551.36 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5930 | 50.1 | 51.3 | $-3829.20 | -6.5% | $-2829.20 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11260 | 47.9 | 48.5 | $-6356.75 |
| ETH | 12238 | 47.8 | 47.5 | $-6487.39 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
