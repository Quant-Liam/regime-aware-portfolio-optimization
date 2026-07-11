# Regime-Aware Portfolio Optimization and Strategy Comparison

## Overview

This project compares two systematic portfolio-construction frameworks across multiple market environments, including the Global Financial Crisis, the post-crisis expansion, the COVID-19 shock, and the post-COVID period.

The objective was not simply to identify the strategy with the highest historical return. The analysis focused on how different optimization objectives, estimation windows, and portfolio constraints affected:

- risk-adjusted performance,
- tail risk,
- drawdowns,
- factor exposure,
- benchmark-relative behavior,
- and robustness across market regimes.

The project combines factor-based expected-return estimation, covariance modeling, constrained optimization, and regime-specific backtesting across a diversified ETF universe.

---

## Investment Question

How does portfolio performance change when the optimizer moves from a direct expected-return objective to a benchmark-relative, tracking-error-adjusted objective?

Two strategies were evaluated:

1. **Risk-adjusted expected-return optimization**
2. **Benchmark-relative optimization incorporating SPY and tracking error**

Both strategies use the same underlying return estimates, covariance structure, risk-aversion parameter, and portfolio constraints. This allows the analysis to isolate the effect of the optimization objective itself.

---

## Strategy Framework

### Strategy 1: Risk-Adjusted Expected Return

The first strategy maximizes estimated portfolio return while penalizing total portfolio risk:

```text
maximize: expected portfolio return - risk penalty
```

Subject to:

- controlled aggregate market beta,
- full-investment constraint,
- and upper and lower bounds on individual asset weights.

This formulation attempts to maximize the tradeoff between expected return and total portfolio volatility while controlling aggregate market exposure.

---

### Strategy 2: Benchmark-Relative Optimization

The second strategy evaluates excess return relative to SPY and scales that opportunity by tracking error:

```text
maximize: benchmark-relative return / tracking error - risk penalty
```

Subject to:

- controlled aggregate market beta,
- full-investment constraint,
- and upper and lower bounds on individual asset weights.

This objective is closer to an active-management framework because it explicitly considers performance relative to a benchmark and penalizes deviations from that benchmark through tracking-error volatility.

---

## Expected-Return Model

Expected returns were estimated using the Fama-French three-factor framework.

The model incorporates:

- the risk-free rate,
- market excess return,
- the size factor, or SMB,
- the value factor, or HML,
- and asset-specific alpha.

Rolling estimation windows were used to allow expected-return estimates and covariance assumptions to respond to changing market conditions.

---

## Investment Universe

The portfolio was constructed from 12 liquid ETFs spanning equities, commodities, fixed income, currencies, and international markets:

| Ticker | Exposure |
|---|---|
| FXE | Euro |
| EWJ | Japanese equities |
| GLD | Gold |
| QQQ | Nasdaq-100 |
| SPY | U.S. large-cap equities |
| SHV | Short-term U.S. Treasuries |
| DBA | Agricultural commodities |
| USO | Crude oil |
| XBI | Biotechnology |
| ILF | Latin American equities |
| EPP | Asia-Pacific equities |
| FEZ | Eurozone equities |

SPY was used as the primary market benchmark.

---

## Market Regimes

Performance was evaluated separately across five distinct market environments:

| Regime | Period |
|---|---|
| Pre-Subprime | January 2007 - July 2007 |
| Subprime Crisis | August 2007 - March 2009 |
| Post-Subprime | April 2009 - December 2019 |
| COVID-19 Crisis | February 2020 - April 2020 |
| Post-COVID | May 2020 onward |

Separating the backtest into regimes made it possible to evaluate whether a strategy's performance was structurally persistent or concentrated in specific volatility environments.

---

## Parameter Search

The backtesting framework evaluated multiple combinations of rolling lookback windows for:

- expected returns,
- and covariance estimation.

The tested windows included:

- 40 trading days,
- 90 trading days,
- 180 trading days.

The implementation generated combinations of return and covariance lookbacks and stored the resulting strategy outputs in Python dictionaries for comparison.

The primary analysis focused on:

- 40-day expected-return lookback with a 90-day covariance lookback
- 90-day expected-return lookback with a 90-day covariance lookback

A constant risk-aversion parameter of 0.1 was applied across both strategies.

---

## Backtesting and Risk Analytics

Each strategy was evaluated using a broad set of return, risk, and tail-distribution metrics:

- cumulative return,
- arithmetic mean return,
- geometric mean return,
- minimum daily return,
- volatility,
- Sharpe ratio,
- maximum drawdown,
- skewness,
- kurtosis,
- 95% Value at Risk,
- 95% Conditional Value at Risk.

The inclusion of skewness, kurtosis, VaR, and CVaR was particularly important because the strategy returns displayed non-normal behavior and material tail risk during stressed markets.

---

## Key Findings

### Strategy 1

The direct expected-return optimizer produced highly unstable results.

It generated strong short-term gains during periods of extreme volatility, most notably during the COVID-19 crisis. However, those gains were accompanied by:

- extreme drawdowns,
- highly negative geometric returns in several regimes,
- unstable cumulative P&L,
- significant tail risk,
- and near-total capital loss over longer testing periods.

For the 40-day expected-return and 90-day covariance specification, maximum drawdowns reached approximately:

- **-92.9%** during the Subprime Crisis,
- **-97.5%** during the post-Subprime period,
- **-99.2%** during the post-COVID period.

This strategy appeared to exploit short-lived volatility or directional opportunities, but it lacked sufficient risk controls to remain viable as a persistent allocation strategy.

The results highlight an important quantitative-investing lesson: maximizing estimated return does not necessarily produce a robust portfolio when forecasts are noisy, weights are leveraged, and covariance estimates are unstable.

---

### Strategy 2

The benchmark-relative strategy generated substantially more controlled return distributions.

Compared with Strategy 1, it produced:

- much lower volatility,
- smaller daily losses,
- materially reduced drawdowns,
- less extreme tail behavior,
- and more stable cumulative P&L.

For the 40-day expected-return and 90-day covariance specification, maximum drawdowns were approximately:

- **-1.6%** during the pre-Subprime period,
- **-20.5%** during the Subprime Crisis,
- **-32.7%** during the post-Subprime period,
- **-6.8%** during the COVID-19 crisis,
- **-23.4%** during the post-COVID period.

Although Strategy 2 did not consistently generate strong excess returns, it demonstrated that benchmark-relative construction and tracking-error control can materially improve portfolio stability.

The result illustrates the difference between maximizing modeled alpha and building a portfolio capable of surviving estimation error and changing market conditions.

---

## Quantitative Takeaways

### Optimization objectives matter

The strongest return forecast is not useful if the optimizer translates small estimation errors into extreme portfolio positions.

Strategy 1's poor long-run performance demonstrates how unconstrained or weakly controlled mean-variance optimization can amplify noisy expected-return estimates.

### Risk-adjusted stability can be more valuable than raw upside

Strategy 2 sacrificed some upside during high-volatility periods but delivered substantially better capital preservation.

This is particularly relevant for institutional portfolio management, where drawdown control, tracking error, and consistency may be more important than isolated periods of outperformance.

### Market-regime analysis is essential

A strategy that appears attractive during a crisis may perform poorly during ordinary markets.

Testing across multiple regimes exposed where returns were generated and prevented a single high-performing period from dominating the overall conclusion.

### Tail metrics provide information that volatility alone cannot

Several return distributions exhibited long tails, negative skewness, and elevated kurtosis.

VaR, CVaR, skewness, and kurtosis provided a more complete view of strategy risk than standard deviation alone.

### Longer lookbacks do not automatically improve robustness

The 90-day return-estimation window produced tighter return distributions in some cases, but it did not eliminate large drawdowns in Strategy 1.

This suggests that the core problem was not only parameter noise. The structure of the optimization objective and the resulting portfolio exposures were also major drivers of instability.

---

## Skills Demonstrated

This project demonstrates experience relevant to quantitative research, systematic investing, and portfolio-risk roles:

- constrained portfolio optimization with CVXPY,
- factor-based expected-return modeling,
- Fama-French factor analysis,
- rolling covariance estimation,
- market-beta estimation,
- active-risk and tracking-error modeling,
- multi-asset portfolio construction,
- systematic parameter testing,
- regime-based backtesting,
- benchmark-relative performance analysis,
- drawdown and tail-risk measurement,
- VaR and CVaR implementation,
- interpretation of non-normal return distributions,
- and translating backtest results into an investment recommendation.

---

## Technology

The project was implemented in Python using tools such as:

- `pandas`
- `numpy`
- `cvxpy`
- `matplotlib`
- `scipy`
- statistical and financial-data libraries

---

## Limitations

The results should be interpreted as a research exercise rather than a production-ready trading strategy.

Important limitations include:

- transaction costs were not explicitly modeled,
- bid-ask spreads and market impact were excluded,
- portfolio turnover was not directly penalized,
- ETF availability limited some early-period estimation windows,
- portfolio weights permitted leverage and short exposure,
- expected returns were highly sensitive to rolling estimation windows,
- model selection was performed using historical data,
- and no independent out-of-sample or live-paper-trading period was included.

These limitations are especially important for Strategy 1, where high turnover, leverage, and unstable weights could make realized performance materially worse than the backtest.

---

## Potential Improvements

Future versions of the framework could include:

- explicit transaction-cost modeling,
- turnover penalties,
- gross- and net-exposure limits,
- volatility targeting,
- shrinkage covariance estimators,
- robust optimization,
- Black-Litterman expected returns,
- factor-neutral portfolio constraints,
- walk-forward parameter selection,
- nested out-of-sample testing,
- drawdown-based allocation controls,
- and dynamic risk aversion based on volatility regimes.

A production-oriented implementation could also compare the strategies against simpler baselines such as:

- equal weighting,
- inverse-volatility weighting,
- minimum-variance allocation,
- risk parity,
- and buy-and-hold SPY.

---

## Conclusion

The project shows that portfolio optimization should be evaluated as a complete risk-allocation process rather than solely as a return-maximization problem.

The direct expected-return optimizer generated significant upside during short periods of market stress but failed to preserve capital across longer horizons. The benchmark-relative strategy produced lower but more stable returns, with substantially better drawdown and volatility characteristics.

The central finding is that **portfolio-construction discipline, exposure constraints, and benchmark-relative risk controls can be more important than the expected-return signal itself**.

---

## Disclaimer

This repository is an academic research project created for a graduate-level portfolio theory course. It is provided for educational and demonstration purposes only and does not constitute investment advice.
