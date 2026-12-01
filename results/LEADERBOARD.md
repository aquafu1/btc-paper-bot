# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 8:15 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1921 windows, 43013 settled trades, 454 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 952 | 33.9 | 35.3 | $-796.99 | -8.4% | $203.01 | -2.0 | done | can't tell from luck |
| value_ev10 | 2216 | 38.5 | 39.1 | $-1156.00 | -5.2% | $-156.00 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4187 | 50.5 | 49.7 | $-1188.91 | -2.8% | $-188.91 | -1.8 | done | can't tell from luck |
| reversal_60m_0.30pct | 3494 | 51.2 | 50.9 | $-1409.94 | -4.0% | $-409.94 | -2.4 | done | losing for real |
| value_ev5 | 3304 | 40.6 | 41.0 | $-1653.05 | -5.0% | $-653.05 | -2.4 | done | losing for real |
| momentum_60m_0.30pct | 3494 | 48.8 | 49.1 | $-1890.77 | -5.4% | $-890.77 | -3.2 | done | losing for real |
| trend_filter | 2483 | 48.4 | 50.2 | $-2172.36 | -8.7% | $-1172.36 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4187 | 49.5 | 50.3 | $-2309.12 | -5.5% | $-1309.12 | -3.6 | done | losing for real |
| coinflip | 6232 | 50.2 | 49.9 | $-2350.05 | -3.8% | $-1350.05 | -3.0 | done | losing for real |
| always_up | 6232 | 48.4 | 49.0 | $-3601.57 | -5.8% | $-2601.57 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6232 | 50.2 | 51.2 | $-3781.91 | -6.1% | $-2781.91 | -4.9 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 12318 | 48.1 | 48.5 | $-6483.71 |
| ETH | 13385 | 48.0 | 47.4 | $-6242.73 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
