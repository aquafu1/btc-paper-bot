# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 12:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1793 windows, 41128 settled trades, 352 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 904 | 33.7 | 35.2 | $-781.57 | -8.6% | $218.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4010 | 50.7 | 49.8 | $-1034.48 | -2.6% | $-34.48 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3321 | 51.2 | 50.9 | $-1340.03 | -4.0% | $-340.03 | -2.4 | done | losing for real |
| value_ev10 | 2114 | 37.9 | 39.0 | $-1341.31 | -6.3% | $-341.31 | -2.4 | done | losing for real |
| value_ev5 | 3145 | 40.0 | 40.9 | $-1897.33 | -6.0% | $-897.33 | -2.9 | done | losing for real |
| momentum_60m_0.30pct | 3321 | 48.8 | 49.2 | $-1918.22 | -5.8% | $-918.22 | -3.3 | done | losing for real |
| trend_filter | 2375 | 48.2 | 50.3 | $-2255.11 | -9.5% | $-1255.11 | -4.7 | done | losing for real |
| coinflip | 5976 | 50.2 | 49.8 | $-2329.17 | -3.9% | $-1329.17 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4010 | 49.3 | 50.2 | $-2427.88 | -6.1% | $-1427.88 | -3.9 | done | losing for real |
| always_up | 5976 | 48.4 | 49.0 | $-3580.35 | -6.0% | $-2580.35 | -4.6 | done | losing for real |
| momentum_5m_0.00pct | 5976 | 50.1 | 51.2 | $-3857.54 | -6.5% | $-2857.54 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11422 | 47.9 | 48.4 | $-6595.73 |
| ETH | 12396 | 47.8 | 47.4 | $-6583.03 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
