# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 2:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1754 windows, 40570 settled trades, 339 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 889 | 33.6 | 35.2 | $-808.76 | -9.1% | $191.24 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3954 | 50.7 | 49.9 | $-1101.65 | -2.8% | $-101.65 | -1.7 | done | can't tell from luck |
| value_ev10 | 2081 | 37.9 | 39.0 | $-1382.07 | -6.6% | $-382.07 | -2.5 | done | losing for real |
| reversal_60m_0.30pct | 3277 | 51.1 | 50.9 | $-1420.94 | -4.3% | $-420.94 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3277 | 48.9 | 49.2 | $-1853.38 | -5.7% | $-853.38 | -3.2 | done | losing for real |
| value_ev5 | 3093 | 39.9 | 40.9 | $-1925.30 | -6.2% | $-925.30 | -2.9 | done | losing for real |
| trend_filter | 2348 | 48.3 | 50.3 | $-2165.50 | -9.2% | $-1165.50 | -4.6 | done | losing for real |
| coinflip | 5899 | 50.2 | 49.9 | $-2351.21 | -4.0% | $-1351.21 | -3.1 | done | losing for real |
| momentum_15m_0.10pct | 3954 | 49.3 | 50.2 | $-2354.36 | -6.0% | $-1354.36 | -3.8 | done | losing for real |
| always_up | 5899 | 48.4 | 49.0 | $-3545.86 | -6.0% | $-2545.86 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5899 | 50.2 | 51.3 | $-3708.83 | -6.3% | $-2708.83 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11156 | 47.9 | 48.5 | $-6383.59 |
| ETH | 12104 | 47.8 | 47.5 | $-6650.02 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
