# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 12:30 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1842 windows, 41837 settled trades, 366 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 918 | 33.7 | 35.1 | $-805.27 | -8.8% | $194.73 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4080 | 50.6 | 49.7 | $-1106.98 | -2.7% | $-106.98 | -1.7 | done | can't tell from luck |
| value_ev10 | 2149 | 38.2 | 39.0 | $-1268.63 | -5.9% | $-268.63 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3381 | 51.2 | 50.9 | $-1369.77 | -4.1% | $-369.77 | -2.4 | done | losing for real |
| value_ev5 | 3203 | 40.1 | 41.0 | $-1830.73 | -5.7% | $-830.73 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3381 | 48.8 | 49.1 | $-1888.80 | -5.6% | $-888.80 | -3.2 | done | losing for real |
| trend_filter | 2423 | 48.4 | 50.2 | $-2186.31 | -9.0% | $-1186.31 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4080 | 49.4 | 50.3 | $-2391.09 | -5.9% | $-1391.09 | -3.8 | done | losing for real |
| coinflip | 6074 | 50.2 | 49.8 | $-2398.29 | -3.9% | $-1398.29 | -3.1 | done | losing for real |
| always_up | 6074 | 48.4 | 49.0 | $-3565.20 | -5.9% | $-2565.20 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6074 | 50.2 | 51.2 | $-3772.87 | -6.2% | $-2772.87 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11759 | 47.9 | 48.4 | $-6608.38 |
| ETH | 12768 | 47.9 | 47.4 | $-6391.34 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
