# Paper trading leaderboard (FAKE money)

**Updated Sun Nov 29, 4:35 PM CT.** Running since Tue Nov 10, 3:15 PM CT: 1810 windows, 41386 settled trades, 417 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 912 | 33.7 | 35.2 | $-800.03 | -8.8% | $199.97 | -2.0 | done | losing for real |
| reversal_15m_0.10pct | 4033 | 50.7 | 49.8 | $-1045.78 | -2.6% | $-45.78 | -1.6 | done | can't tell from luck |
| reversal_60m_0.30pct | 3344 | 51.3 | 50.9 | $-1317.50 | -3.9% | $-317.50 | -2.3 | done | losing for real |
| value_ev10 | 2128 | 37.9 | 39.0 | $-1357.36 | -6.4% | $-357.36 | -2.4 | done | losing for real |
| value_ev5 | 3166 | 40.0 | 40.9 | $-1892.61 | -6.0% | $-892.61 | -2.8 | done | losing for real |
| momentum_60m_0.30pct | 3344 | 48.7 | 49.2 | $-1950.55 | -5.8% | $-950.55 | -3.4 | done | losing for real |
| trend_filter | 2393 | 48.2 | 50.3 | $-2266.19 | -9.5% | $-1266.19 | -4.8 | done | losing for real |
| coinflip | 6011 | 50.2 | 49.8 | $-2345.59 | -3.9% | $-1345.59 | -3.0 | done | losing for real |
| momentum_15m_0.10pct | 4033 | 49.3 | 50.3 | $-2414.48 | -6.0% | $-1414.48 | -3.8 | done | losing for real |
| always_up | 6011 | 48.3 | 49.0 | $-3678.09 | -6.1% | $-2678.09 | -4.7 | done | losing for real |
| momentum_5m_0.00pct | 6011 | 50.1 | 51.2 | $-3861.42 | -6.4% | $-2861.42 | -5.1 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11545 | 47.8 | 48.4 | $-6797.73 |
| ETH | 12531 | 47.8 | 47.4 | $-6547.64 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
