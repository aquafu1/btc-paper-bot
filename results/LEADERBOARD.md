# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 8:20 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1681 windows, 39720 settled trades, 336 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 850 | 34.1 | 35.2 | $-694.92 | -8.2% | $305.08 | -1.8 | done | can't tell from luck |
| reversal_15m_0.10pct | 3898 | 50.9 | 49.9 | $-972.01 | -2.5% | $27.99 | -1.5 | done | can't tell from luck |
| value_ev10 | 2006 | 38.4 | 39.1 | $-1117.63 | -5.6% | $-117.63 | -2.0 | done | losing for real |
| reversal_60m_0.30pct | 3251 | 51.2 | 50.9 | $-1397.07 | -4.3% | $-397.07 | -2.5 | done | losing for real |
| value_ev5 | 2992 | 40.3 | 41.0 | $-1622.76 | -5.4% | $-622.76 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3251 | 48.8 | 49.3 | $-1851.92 | -5.7% | $-851.92 | -3.2 | done | losing for real |
| trend_filter | 2318 | 48.3 | 50.3 | $-2151.37 | -9.3% | $-1151.37 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3898 | 49.1 | 50.2 | $-2418.99 | -6.2% | $-1418.99 | -3.9 | done | losing for real |
| coinflip | 5752 | 49.9 | 49.9 | $-2496.83 | -4.3% | $-1496.83 | -3.3 | done | losing for real |
| always_up | 5752 | 48.2 | 49.0 | $-3604.74 | -6.3% | $-2604.74 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 5752 | 50.1 | 51.3 | $-3643.05 | -6.3% | $-2643.05 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 10754 | 47.9 | 48.5 | $-6069.64 |
| ETH | 11656 | 47.8 | 47.6 | $-6317.41 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
