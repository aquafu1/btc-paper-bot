# Paper trading leaderboard (FAKE money)

**Updated Sat Nov 28, 7:00 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1724 windows, 40242 settled trades, 337 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 876 | 33.7 | 35.2 | $-785.97 | -9.0% | $214.03 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 3933 | 50.7 | 49.9 | $-1069.78 | -2.7% | $-69.78 | -1.7 | done | can't tell from luck |
| value_ev10 | 2054 | 37.9 | 39.0 | $-1337.74 | -6.5% | $-337.74 | -2.4 | done | losing for real |
| reversal_60m_0.30pct | 3268 | 51.1 | 50.9 | $-1415.47 | -4.3% | $-415.47 | -2.5 | done | losing for real |
| momentum_60m_0.30pct | 3268 | 48.9 | 49.2 | $-1833.54 | -5.6% | $-833.54 | -3.2 | done | losing for real |
| value_ev5 | 3057 | 40.0 | 40.9 | $-1870.83 | -6.1% | $-870.83 | -2.9 | done | losing for real |
| trend_filter | 2339 | 48.3 | 50.3 | $-2166.85 | -9.3% | $-1166.85 | -4.6 | done | losing for real |
| momentum_15m_0.10pct | 3933 | 49.3 | 50.2 | $-2353.46 | -6.0% | $-1353.46 | -3.8 | done | losing for real |
| coinflip | 5838 | 50.1 | 49.8 | $-2409.95 | -4.1% | $-1409.95 | -3.2 | done | losing for real |
| momentum_5m_0.00pct | 5838 | 50.2 | 51.3 | $-3620.72 | -6.2% | $-2620.72 | -4.9 | done | losing for real |
| always_up | 5838 | 48.3 | 49.0 | $-3643.42 | -6.2% | $-2643.42 | -4.7 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11002 | 47.9 | 48.5 | $-6448.50 |
| ETH | 11930 | 47.8 | 47.5 | $-6474.99 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
