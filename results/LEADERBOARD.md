# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 2:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1755 windows, 40586 settled trades, 339 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 889 | 33.6 | 35.2 | $-808.76 | -9.1% | $191.24 | -2.1 | done | losing for real |
| reversal_15m_0.10pct | 3956 | 50.7 | 49.9 | $-1121.65 | -2.8% | $-121.65 | -1.8 | done | can't tell from luck |
| value_ev10 | 2082 | 37.9 | 39.0 | $-1370.69 | -6.6% | $-370.69 | -2.5 | done | losing for real |
| reversal_60m_0.30pct | 3278 | 51.1 | 50.9 | $-1430.94 | -4.4% | $-430.94 | -2.6 | done | losing for real |
| momentum_60m_0.30pct | 3278 | 48.9 | 49.2 | $-1839.13 | -5.6% | $-839.13 | -3.2 | done | losing for real |
| value_ev5 | 3095 | 40.0 | 40.9 | $-1899.68 | -6.1% | $-899.68 | -2.9 | done | losing for real |
| trend_filter | 2349 | 48.4 | 50.3 | $-2151.25 | -9.2% | $-1151.25 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 3956 | 49.3 | 50.2 | $-2328.74 | -5.9% | $-1328.74 | -3.7 | done | losing for real |
| coinflip | 5901 | 50.2 | 49.9 | $-2349.83 | -4.0% | $-1349.83 | -3.1 | done | losing for real |
| always_up | 5901 | 48.4 | 49.0 | $-3565.86 | -6.0% | $-2565.86 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5901 | 50.2 | 51.3 | $-3683.21 | -6.2% | $-2683.21 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11156 | 47.9 | 48.5 | $-6383.59 |
| ETH | 12120 | 47.8 | 47.5 | $-6581.92 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
