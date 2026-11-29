# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 11:50 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1791 windows, 41094 settled trades, 378 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 902 | 33.7 | 35.2 | $-786.42 | -8.7% | $213.58 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4007 | 50.7 | 49.8 | $-1034.05 | -2.6% | $-34.05 | -1.6 | done | can't tell from luck |
| value_ev10 | 2111 | 37.9 | 39.0 | $-1336.16 | -6.3% | $-336.16 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3318 | 51.2 | 50.9 | $-1364.45 | -4.1% | $-364.45 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3318 | 48.8 | 49.2 | $-1888.22 | -5.7% | $-888.22 | -3.3 | done | losing for real |
| value_ev5 | 3141 | 40.0 | 40.9 | $-1905.30 | -6.1% | $-905.30 | -2.9 | done | losing for real |
| trend_filter | 2374 | 48.2 | 50.3 | $-2245.11 | -9.5% | $-1245.11 | -4.7 | done | losing for real |
| coinflip | 5972 | 50.2 | 49.8 | $-2327.39 | -3.9% | $-1327.39 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4007 | 49.3 | 50.3 | $-2421.00 | -6.0% | $-1421.00 | -3.9 | done | losing for real |
| always_up | 5972 | 48.4 | 49.0 | $-3617.89 | -6.1% | $-2617.89 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5972 | 50.1 | 51.2 | $-3879.98 | -6.5% | $-2879.98 | -5.2 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11406 | 47.8 | 48.4 | $-6609.21 |
| ETH | 12378 | 47.7 | 47.4 | $-6612.53 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
