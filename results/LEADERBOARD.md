# Paper trading leaderboard (FAKE money)

**Updated Mon Nov 30, 5:35 AM CT.** Running since Tue Nov 10, 3:15 PM CT: 1862 windows, 42127 settled trades, 367 waiting for results. Coins: BTC, ETH, SOL, XRP.

Each strategy: $1000 fake bankroll, $10 per trade, bought ~20s after each 15-min window opens at the real Polymarket order-book price, with Polymarket's real fee, settled by Polymarket's official result.

| Strategy | Trades | Win % | Break-even % | P&L | ROI | Bankroll | z | Hits 200 | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| value_ev20 | 922 | 33.7 | 35.1 | $-790.57 | -8.6% | $209.43 | -2.0 | done | can't tell from luck |
| reversal_15m_0.10pct | 4102 | 50.6 | 49.8 | $-1101.86 | -2.7% | $-101.86 | -1.7 | done | can't tell from luck |
| value_ev10 | 2166 | 38.2 | 39.0 | $-1248.40 | -5.8% | $-248.40 | -2.2 | done | losing for real |
| reversal_60m_0.30pct | 3411 | 51.2 | 50.9 | $-1370.60 | -4.0% | $-370.60 | -2.4 | done | losing for real |
| value_ev5 | 3229 | 40.2 | 41.0 | $-1821.64 | -5.6% | $-821.64 | -2.7 | done | losing for real |
| momentum_60m_0.30pct | 3411 | 48.8 | 49.1 | $-1874.83 | -5.5% | $-874.83 | -3.2 | done | losing for real |
| trend_filter | 2439 | 48.4 | 50.2 | $-2166.21 | -8.9% | $-1166.21 | -4.5 | done | losing for real |
| momentum_15m_0.10pct | 4102 | 49.4 | 50.3 | $-2366.37 | -5.8% | $-1366.37 | -3.7 | done | losing for real |
| coinflip | 6115 | 50.1 | 49.9 | $-2448.33 | -4.0% | $-1448.33 | -3.1 | done | losing for real |
| always_up | 6115 | 48.5 | 49.0 | $-3529.20 | -5.8% | $-2529.20 | -4.5 | done | losing for real |
| momentum_5m_0.00pct | 6115 | 50.2 | 51.2 | $-3798.40 | -6.2% | $-2798.40 | -5.0 | done | losing for real |

## By coin (all strategies)

| Coin | Trades | Win % | Break-even % | P&L |
|---|---|---|---|---|
| BTC | 11892 | 48.0 | 48.5 | $-6616.13 |
| ETH | 12925 | 47.9 | 47.4 | $-6316.03 |
| SOL | 8627 | 48.3 | 48.4 | $-4336.33 |
| XRP | 8683 | 48.1 | 48.2 | $-5247.90 |

**How to read this:** a strategy makes money only if **Win % beats Break-even %**. Ignore anything under 200 trades. It should also clearly beat `coinflip` (random picks). **z** = how many standard errors the average profit is above zero; "real edge?" needs z of 2 or more, and even then let it keep running before trusting it. The 4 coins usually move together, so a strategy's trades in the same window aren't fully independent.

Older test trades (Nov 9-10, entered 6-10 min late with a guessed fee) are kept in `archive_v1_trades.csv` and left out of these stats.
