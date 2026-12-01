# Paper trading leaderboard (FAKE money)

**Updated Tue Dec 01, 7:45 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1967 windows, 43672 settled trades, 387 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 988 | 34.6 | 35.3 | $-636.74 | -6.4% | $363.26 | -1.5 | done | can't tell from luck |
| value_ev10 | 2270 | 39.0 | 39.0 | $-886.41 | -3.9% | $113.59 | -1.5 | done | can't tell from luck |
| reversal_15m_0.10pct | 4242 | 50.4 | 49.7 | $-1202.09 | -2.8% | $-202.09 | -1.8 | done | can't tell from luck |
| value_ev5 | 3371 | 40.8 | 41.0 | $-1431.60 | -4.2% | $-431.60 | -2.1 | done | losing for real |
| reversal_60m_0.30pct | 3534 | 51.1 | 50.9 | $-1462.33 | -4.1% | $-462.33 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3534 | 48.9 | 49.1 | $-1880.22 | -5.3% | $-880.22 | -3.1 | done | losing for real |
| trend_filter | 2519 | 48.5 | 50.2 | $-2171.06 | -8.6% | $-1171.06 | -4.4 | done | losing for real |
| momentum_15m_0.10pct | 4242 | 49.6 | 50.2 | $-2255.20 | -5.3% | $-1255.20 | -3.5 | done | losing for real |
| coinflip | 6324 | 50.3 | 49.9 | $-2343.26 | -3.7% | $-1343.26 | -3.0 | done | losing for real |
| always_up | 6324 | 48.5 | 49.0 | $-3475.71 | -5.5% | $-2475.71 | -4.3 | done | losing for real |
| momentum_5m_0.00pct | 6324 | 50.2 | 51.2 | $-3819.83 | -6.0% | $-2819.83 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12646 | 48.2 | 48.4 | $-6211.87 |
| ETH | 13716 | 48.1 | 47.4 | $-5768.35 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
