# Risk-Aware Rule-Based Trading Strategies for BTC/USDT and ETH/USDT

**Inter IIT Bootcamp – Quant '26** · IIT Guwahati

Two daily trading strategies, one for BTC/USDT and one for ETH/USDT. They run on a **custom event-driven backtesting engine written from scratch** (no backtesting or trading library) over **1 January 2021 – 31 December 2025**. The engine charges **0.15% on every executed leg** and uses **no leverage**.

**Team:** Bhawesh Kumar Agrawal · Krishna Jain. We designed, coded and tested everything together.

---

## Results

| Metric | BTC strategy | BTC buy & hold | ETH strategy | ETH buy & hold |
|---|---:|---:|---:|---:|
| **Total return** | **886.3%** | 198.8% | **901.0%** | 307.7% |
| CAGR | 58.1% | 24.5% | 58.5% | 32.5% |
| **Sharpe ratio** | **1.33** | 0.67 | **1.28** | 0.75 |
| Sortino ratio | 2.06 | – | 2.16 | – |
| **Max drawdown** | **31.2%** | 76.6% | **35.1%** | 79.3% |
| Calendar quarters beaten | 11 / 20 | – | 12 / 20 | – |
| Closed trades | 106 | – | 71 | – |
| Win rate | 48.1% | – | 42.3% | – |

- **2022 bear market:** BTC returned **-1.6%** against **-64.2%** for buy & hold. ETH returned **+48.5%** against **-67.5%**.
- **Long-only (shorting switched off):** BTC 651.2% (Sharpe 1.21, max DD 30.2%) and ETH 898.1% (Sharpe 1.29, max DD 29.6%). Both still beat buy & hold on return, Sharpe and drawdown.

> **Read the numbers with care.** All results come from one 5-year historical sample, which was also the development sample. They are **in-sample** backtests, not out-of-sample forecasts. The robustness tests below exist to show how fragile or stable the results are.

![BTC equity curve, drawdown and position](assets/btc_equity_drawdown.png)
![ETH equity curve, drawdown and position](assets/eth_equity_drawdown.png)

---

## Strategy design

### Shared engine and risk rules
- **Causal timing:** signals use data up to the close of day *t* and execute at the **next open**. Hard stops are checked against the next bar's high/low, with gap-through fills at the open.
- **Volatility-target sizing:** entry weight = clip(target vol / EWMA vol (λ = 0.94), 10%, 100%). Gross exposure is capped at 100%, so there is no leverage.
- **Volatility regime with hysteresis:** the current EWMA volatility is ranked against the trailing 365 days. High-vol mode turns on at the 67th percentile and off below the 50th. High vol uses fast SMA windows (10/20/30/40); otherwise slow windows (50/100/150/200).
- **Composite band score:** the mean sign of (close − SMA) over the four windows. A hysteresis state machine controls direction, so the position does not flip on every daily sign change.

### BTC/USDT: vote-gated trend core + satellite + short sleeve
- **Core long** turns on when at least **2 of 3** agree: close > 100-day EMA, 56-day return > 0, MACD(12,26,9) histogram > 0.
- **Flow-aware sizing:** size is cut by up to 25% when the taker-buy order-flow z-score is adverse.
- **Washout satellite:** buys capitulation below the Keltner lower band (EMA20 − 1.5 ATR) when the flow and cumulative-volume-delta z-scores are negative. It is held for at most 7 days.
- **Short sleeve:** follows the regime band at half size with a 4 ATR stop, only when neither long sleeve is active.
- **Stops:** 3 ATR on the core and satellite, with re-entry lockouts after a stop.

### ETH/USDT: regime-switched composite band
- Enters long or short when the band score reaches **±0.75** and exits toward flat at 0. Shorts are scaled to 0.20.
- **2 ATR hard stop** on either side.
- **Shock exit:** closes a long after a return below −2.5 daily sigmas on at least 1.5× the trailing volume.

Shorting is controlled by a single `allow_short` flag in `BTC_CFG` and `ETH_CFG`.

---

## What we tried and did not keep

We ran the research as a series of increasingly constrained experiments, and kept a rule only if it improved risk-adjusted returns without breaking causal timing.

| Idea | Outcome |
|---|---|
| Gaussian HMM regime model | Replaced by a simpler, transparent EWMA-volatility percentile regime |
| Minimum holding-time constraints | Not kept: they delayed exits in sharp reversals |
| Hurst-exponent gate | Not needed once flow-sensitive sizing was in place |
| CUSUM, alternative and trailing stops | Not stable enough; fixed ATR stops were kept |
| Bitcoin power-law / Kelly blends | Treated as long-horizon context, not a daily signal |
| ML 5-day direction model | No out-of-sample skill (AUC ≈ 0.50), so kept only as an explainability audit |

---

## Robustness and correctness checks

**Engine self-checks.** All 9 pass for both markets:
- equity identity
- gross profit − gross loss = net profit
- per-trade compounding
- next-open fills
- fees exactly 0.15% of traded notional
- no overlapping trades
- exposure caps
- **no look-ahead**: the last 25% of the data is cut off, everything is rebuilt, and the overlapping values must match exactly

**Monte Carlo 1 – trade resampling (5,000 paths):** probability of profit was **97.8% (BTC)** and **98.6% (ETH)**.
![Trade resampling](assets/monte_carlo_trade_resampling.png)

**Monte Carlo 2 – parameter perturbation (200 runs, ±25% on every parameter):** 100% of runs were profitable. The perturbed Sharpe beat buy & hold in 99.5% (BTC) and 100% (ETH) of runs.
![Parameter perturbation](assets/monte_carlo_parameter_perturbation.png)

**Synthetic markets (10 market types × 24 seeds × 1,826 days):**
- Both strategies have a positive median return in **7 of 10** market types.
- They lose in low-vol chop, mean-reversion and whipsaw markets, which is the expected failure mode for trend followers.

![Synthetic market stress test](assets/synthetic_market_stress_test.png)

**Explainability:**
- A gradient-boosted surrogate model reproduces the strategies' long/not-long decisions with a time-series-CV **AUC of 0.94**.
- **SHAP** shows that 88% (BTC) and 82% (ETH) of its feature importance comes from the strategy's own inputs.

---

## Repository layout

```
.
├── quant_bootcamp_submission.ipynb   # full pipeline: data → features → engine → metrics → robustness → ML audit
├── data/                             # put BTCUSDT.csv and ETHUSDT.csv here (not committed, see data/README.md)
├── assets/                           # figures used in this README
├── report/
│   ├── Strategy_Report.pdf           # 24-page strategy, backtest and robustness report
│   └── Presentation.pdf              # presentation deck
└── requirements.txt
```

The notebook runs top to bottom in 14 sections:
1. configuration
2. data
3. features
4. backtest engine
5. metrics
6. self-checks
7. results
8. charts
9. risk plan
10. Monte Carlo 1
11. Monte Carlo 2
12. synthetic markets
13. ML explainability
14. saved outputs

## How to run

```bash
pip install -r requirements.txt
# put the daily CSVs in ./data (see data/README.md)
jupyter notebook quant_bootcamp_submission.ipynb   # then Restart & Run All
```

- Tables, trade logs and figures are written to `results_submission/`.
- To get the long-only results, set `allow_short=False` in `BTC_CFG` and `ETH_CFG` (in the Configuration cell) and re-run.
- Change `OUTPUT_DIR` first if you want to keep both sets of outputs.

## Limitations
- There are only 5 years of data, with 20 calendar quarters and a few independent market cycles. The results are evidence for this design, not proof of lasting alpha.
- Borrow fees and perpetual-futures funding on shorts are **not** modelled, so the with-short figures are the more optimistic of the two.
- BTC's quarter-beat rate is fragile under parameter perturbation: only 45% of runs stay above 50%. ETH's is more stable.

## References
1. I. K. Senel and F. Yilmaz. *Bitcoin valuation through power law analysis: Evidence for long-term mean reversion and short-term momentum.* Journal of Business, Economics and Finance, 2026.
2. I. J. Vera Marun. *Asymptotic invariance of Kelly allocation under power-law asset dynamics: Evidence from Bitcoin.* arXiv:2609.22612, 2026.
