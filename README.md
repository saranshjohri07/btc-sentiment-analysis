# BTC Sentiment × Trader Analysis

An analytical deep-dive into how Bitcoin market sentiment (Fear & Greed Index) 
influences real trader behavior and profitability using on-chain data from Hyperliquid.

> 📊 104,402 trades · 👤 32 traders · 🪙 6 coins · 📅 419 days (Dec 2023 – May 2025)

---

## 🔑 Key Findings

- 📈 Extreme Greed produced the highest avg PnL ($130) and win rate (89.2%)
- 😨 Fear triggered the largest trade sizes ($8,041 avg) — and they paid off
- ⚠️ All 9 liquidations happened during Greed — overconfidence kills, not panic
- 🚀 SOL in Greed (+$891 avg PnL) and ETH in Fear (+$473 avg PnL) are the strongest edges
- 💎 HYPE was the only coin profitable across every single sentiment class

---

## 📂 Analysis Sections

| Section                    | What It Covers                                          |
-------------------------------------------------------------------------------------
| 📊 Sentiment Distribution | Trade and day count across each sentiment class          |
| 💰 PnL by Sentiment       | Avg PnL, median PnL, win rate per sentiment              |
| 🔄 Trader Behavior        | Long/Short bias, trade size, liquidations by mood        |
| 🏆 Top Trader Analysis    | Best performers, sentiment heatmap, contrarian detection |
| 🪙 Coin Analysis          | Which coins win and lose in each sentiment regime        |
| 💡 Strategy Insights      | 6 actionable findings backed by data                     |

---

## 🛠 Tech Stack

Python · Pandas · Matplotlib · Seaborn

---

## 📁 Structure

```
├── trader_analysis.ipynb       # Full analysis notebook
├── fear_greed_index.csv        # Bitcoin Fear & Greed Index dataset
├── historical_data.csv         # Hyperliquid on-chain trader data
├── sentiment_distribution.png
├── pnl_by_sentiment.png
├── trader_behavior.png
├── top_trader_analysis.png
├── coin_analysis.png
└── README.md
```