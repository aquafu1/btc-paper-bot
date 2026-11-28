# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 12:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1697 windows, 39920 settled trades, 358 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 860 | 34.0 | 35.2 | $-734.51 | -8.5% | $265.49 | -1.9 | done | can't tell from luck |
| reversal_15m_0.10pct | 3914 | 50.7 | 49.9 | $-1069.84 | -2.7% | $-69.84 | -1.7 | done | can't tell from luck |
| value_ev10 | 2021 | 38.2 | 39.0 | $-1185.11 | -5.9% | $-185.11 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3259 | 51.2 | 50.9 | $-1400.69 | -4.3% | $-400.69 | -2.5 | done | losing for real |
| value_ev5 | 3014 | 40.2 | 41.0 | $-1693.93 | -5.6% | $-693.93 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3259 | 48.8 | 49.2 | $-1839.20 | -5.6% | $-839.20 | -3.2 | done | losing for real |
| trend_filter | 2327 | 48.3 | 50.4 | $-2156.13 | -9.3% | $-1156.13 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3914 | 49.3 | 50.2 | $-2345.30 | -6.0% | $-1345.30 | -3.8 | done | losing for real |
| coinflip | 5784 | 50.0 | 49.9 | $-2468.27 | -4.3% | $-1468.27 | -3.3 | done | losing for real |
| momentum_5m_0.00pct | 5784 | 50.2 | 51.3 | $-3540.48 | -6.1% | $-2540.48 | -4.8 | done | losing for real |
| always_up | 5784 | 48.3 | 49.0 | $-3594.21 | -6.2% | $-2594.21 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10851 | 47.9 | 48.5 | $-6240.47 |
| ETH | 11759 | 47.9 | 47.6 | $-6202.98 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
