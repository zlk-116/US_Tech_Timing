# US Technology Equity Timing with Duration and Convexity

## Overview

Research on the interest-rate sensitivity of US technology equities using duration and convexity, with a timing strategy backtested in Python against an equity–bond portfolio benchmark and the Nasdaq-100.

## Research Background

Duration and convexity are commonly used in bond analysis, but also provide a framework for understanding interest-rate sensitivity across assets. In discounted valuation, asset value depends on future payoffs, their timing, and the discount rate. Duration describes price sensitivity to interest rates; convexity describes how that sensitivity changes.

Technology equities often depend more heavily on distant earnings and are therefore considered long-duration assets. However, a growth stock's interest-rate sensitivity can change: as earnings materialize, near-term cash flows evolve, and growth expectations shift, the same interest-rate move can have a different effect on its price.

This research extends the duration–convexity framework to US technology equities, examines changes in interest-rate sensitivity across periods, and tests its application to market timing and portfolio allocation.

## Backtest Results

The strategy delivers an annualized return of 8.55%, versus 6.65% for the portfolio benchmark, and a Sharpe ratio of 0.721 versus 0.607. Relative to the Nasdaq-100 alone, annualized returns are slightly lower, while volatility and maximum drawdown are substantially lower.

Relative to the portfolio benchmark, higher returns come with higher volatility and maximum drawdown.

| Metric | Strategy | Portfolio benchmark | Nasdaq-100 |
|---|---|---|---|
| Annualized return | 8.55% | 6.65% | 9.10% |
| Annualized volatility | 10.48% | 9.31% | 19.36% |
| Sharpe ratio | 0.721 | 0.607 | 0.418 |
| Calmar ratio | 0.300 | 0.260 | 0.160 |
| Maximum drawdown | 28.56% | 25.57% | 56.78% |

Sample: 2006-01-01 to 2026-06-08. Metrics follow the original backtest workbook; maximum drawdown is expressed as a positive loss magnitude.

![Portfolio value and drawdown](assets/performance.png)

## Annual Returns

2026 returns are through June 8.

![Annual returns](assets/annual.png)

## Project Contents

- Technology equities and interest rates under a duration–convexity framework.
- Strategy backtests, portfolio benchmarks, and single-asset comparisons.
- Daily portfolio values, annual and monthly performance, drawdowns, and risk-adjusted returns.
- Research reports, Python programs, and updatable results workbooks.

[Performance and annual return details](docs/results.md)

## Public Materials

This repository presents research topics, historical results charts, and summary statistics. Source code, signal formulas, strategy parameters, rebalancing rules, and raw data files are not published here.
