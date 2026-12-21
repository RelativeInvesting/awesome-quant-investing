# Free portfolio backtesting tools and Portfolio Visualizer alternatives

[← Awesome Quant Investing](README.md#portfolio-backtests)

A portfolio backtest answers a conditional question. Given these investments, weights and trading rules, how would the portfolio have behaved? The choice of tool depends on whether you need the history of particular funds, a longer asset class record or a way to vary the rules.

## Which tool fits the question?

| Research question | Where to start | What to check |
| --- | --- | --- |
| Can I model a portfolio of tickers I already hold? | [Portfolio Visualizer](https://www.portfoliovisualizer.com/pricing) includes backtests for up to 15 assets on its free plan. | History is limited and the current partial month is excluded. Record the actual first and last months in the result. |
| Can I change a strategy and rerun the test without a subscription? | [testfolio](https://testfol.io/) offers free portfolio backtests. | [Saving full tests, downloads and monitoring](https://testfol.io/pricing/) are paid features. Keep a separate record of your inputs. |
| How did a European ETF portfolio perform? | [Curvo Backtest](https://curvo.eu/backtest/en) lets you build a portfolio or inspect examples such as VWCE and IWDA with EMIM without signing up. | Check the reporting currency and whether the series extends before fund launch. Without a login, saved portfolios stay in that browser. |
| Did the result depend on when I started? | [Portfolio Charts](https://portfoliocharts.com/charts/) offers rolling returns, drawdowns and portfolio growth charts for asset allocations. | Select the home country and check currency and inflation settings before comparing with a nominal fund return. |

This comparison uses the providers’ published documentation and public tool descriptions. The example below uses invented returns so the arithmetic can be checked independently. It is not a performance ranking of the four services.

## A two-year test you can check by hand

Start with $10,000. Put $6,000 in stocks and $4,000 in bonds. Stocks gain 25% in year one and lose 20% in year two. Bonds earn zero both years. Assume no taxes, fees or cash flows.

| At each step | Leave the holdings alone | Rebalance once |
| --- | ---: | ---: |
| End of year one | $11,500 | $11,500 |
| Stocks going into year two | $7,500 | $6,900 |
| Bonds going into year two | $4,000 | $4,600 |
| End of year two | $10,000 | $10,120 |
| Cumulative return | 0% | 1.2% |

The rebalanced portfolio moved $600 from stocks to bonds at the end of year one. That $600 avoided a 20% decline, explaining the entire $120 difference. If stocks had gained 20% instead, the same trade would have cost $120 in missed gains.

**Now add a deposit.** Put $1,000 into bonds immediately after the rebalance and leave it there. The ending balance rises to $11,120. Of the $1,120 increase over the initial balance, $1,000 came from the investor. A report showing 11.2% as investment performance would be counting the deposit as a gain.

## How to compare two backtests on real data

1. Use the same share classes and currency. Start with the first complete month available for every holding in both tools. End with the last complete month they share.
2. Run a 60% stock and 40% bond allocation with dividends reinvested, no contributions and no rebalancing. Compare the first month where balances diverge.
3. Turn on annual rebalancing in both tools. Check whether the trade happens at calendar year-end or on the anniversary of the start date.
4. Repeat with a monthly contribution. Record when the cash arrives and whether it goes to target weights or underweight holdings.
5. Compare the deepest decline and recovery date using the same observation frequency. A month-end series can miss a loss that reversed before month-end.

[Download the comparison worksheet](backtest-worksheet.csv) to record two runs. If the inputs match but the outputs differ, include the first divergent month when [reporting the discrepancy](CONTRIBUTING.md).
