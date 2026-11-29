# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 11:50 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1743 windows, 40431 settled trades, 324 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 882 | 33.8 | 35.2 | $-763.62 | -8.7% | $236.38 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 3944 | 50.7 | 49.9 | $-1083.59 | -2.7% | $-83.59 | -1.7 | done | can't tell from luck |
| value_ev10 | 2069 | 37.9 | 39.0 | $-1356.29 | -6.6% | $-356.29 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3270 | 51.2 | 50.9 | $-1404.56 | -4.3% | $-404.56 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3270 | 48.8 | 49.2 | $-1853.54 | -5.7% | $-853.54 | -3.2 | done | losing for real |
| value_ev5 | 3077 | 40.0 | 40.9 | $-1876.95 | -6.1% | $-876.95 | -2.9 | done | losing for real |
| trend_filter | 2344 | 48.3 | 50.3 | $-2178.24 | -9.3% | $-1178.24 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3944 | 49.3 | 50.2 | $-2352.70 | -6.0% | $-1352.70 | -3.8 | done | losing for real |
| coinflip | 5877 | 50.1 | 49.8 | $-2409.98 | -4.1% | $-1409.98 | -3.2 | done | losing for real |
| always_up | 5877 | 48.4 | 49.0 | $-3488.54 | -5.9% | $-2488.54 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 5877 | 50.1 | 51.3 | $-3751.20 | -6.4% | $-2751.20 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11085 | 47.9 | 48.5 | $-6444.52 |
| ETH | 12036 | 47.8 | 47.5 | $-6490.45 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
