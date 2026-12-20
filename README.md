![Awesome Quant Investing by Relative Investing](assets/cover.svg)

<a name="guide"></a>

**66 tools across 12 categories** · [8 books and 2 free courses](#books-and-free-courses) · [How we choose](RESEARCH.md) · [Suggest a tool](CONTRIBUTING.md)

Which ETFs beat your benchmark? Does a second fund actually diversify your holdings? Would your strategy still work if you started a year later? Choose a task below to see what you can do for free and when a subscription helps.

| Find investments | Test a portfolio | Work with data |
| :--- | :--- | :--- |
| [01 · Benchmark comparisons](#benchmark-comparisons) | [05 · Portfolio backtests](#portfolio-backtests) | [09 · Economic history](#economic-history) |
| [02 · ETF holdings and costs](#etf-holdings-and-costs) | [06 · Portfolio tracking](#portfolio-tracking) | [10 · Market data and APIs](#market-data-and-apis) |
| [03 · Stock screens](#stock-screens) | [07 · Retirement simulations](#retirement-simulations) | [11 · Risk and allocation code](#risk-and-allocation-code) |
| [04 · Filings and valuation](#filings-and-valuation) | [08 · Factor research](#factor-research) | [12 · Strategy testing code](#strategy-testing-code) |

**Free** covers the task described. **Freemium** has a free tier with paid upgrades. **Paid** requires payment for the main workflow, even if a trial is available. **Open** means source code is available to run yourself. Check licenses, data costs and hosting separately.

<sub>December 2026 edition · Relative Investing’s creator also builds Better Than SPY and EasyCompare. Both are included below.</sub>

## Benchmark comparisons

**What else beat my benchmark, and how often?** Start with a fund you already own. Compare total returns over shared dates, then check the largest loss along the way.

| Tool | When to use it |
| :--- | :--- |
| [**Better Than SPY**](https://betterthanspy.com/app)<br>`Freemium` | Find US ETFs that beat a benchmark across several periods. Sort by drawdown to see how far each winner fell from its peak. Pro adds stock results and hourly updates. |
| [**EasyCompare**](https://easycompare.io/)<br>`Freemium` | Rank a shortlist side by side across time periods. Free covers 10 tickers and five years. Pro raises those limits to 200 and 40 years where history exists. |
| [**Total Real Returns**](https://totalrealreturns.com/)<br>`Free` | Check the difference between reinvesting dividends and losing purchasing power to inflation. Useful for a quick second opinion on a chart. |
| [**PortfoliosLab**](https://portfolioslab.com/tools/stock-comparison)<br>`Freemium` | Compare drawdowns, volatility and correlations for a mix of stocks and funds. Check the common starting date when adding a young fund. |
| [**Dividend Channel**](https://www.dividendchannel.com/drip-returns-calculator/)<br>`Free` | Run the same holding period with and without dividend reinvestment. The calculator shows how the final share count changes. |


## ETF holdings and costs

**Does another ETF diversify my portfolio or double up on companies I own?** Try VOO and QQQ. Count shared companies, then check how much money each fund actually puts in them.

| Tool | When to use it |
| :--- | :--- |
| [**ETF Research Center**](https://www.etfrc.com/funds/overlap.php)<br>`Free` | Enter two US ETFs for a weight-based overlap check. A shared holding at a tiny weight contributes little to the overlap. |
| [**etf.com**](https://www.etf.com/tools/etf-comparison)<br>`Free` | Put two ETFs side by side to compare exposures, fees and performance. Check the underlying indexes before treating them as substitutes. |
| [**justETF**](https://www.justetf.com/en/search.html?search=ETFS)<br>`Freemium` | Screen European UCITS funds by index, replication and distribution policy. Premium adds portfolio features. |
| [**TrackingDifferences**](https://www.trackingdifferences.com/)<br>`Free` | Compare how closely European ETFs followed their indexes over successive years. Match the benchmark and share class first. |


## Stock screens

**Where can I find companies with growing profits and less debt?** Try screening one industry at a time. A leverage threshold that suits a software company can rule out an entire banking universe.

| Tool | When to use it |
| :--- | :--- |
| [**Finviz**](https://finviz.com/screener.ashx)<br>`Freemium` | Combine valuation, balance sheet and price filters, then scan the results as charts. Elite adds exports and real-time data. |
| [**Stock Analysis**](https://stockanalysis.com/stocks/screener/)<br>`Freemium` | Build a stock screen with financial ratios and inspect the statements behind a match. Paid plans expand downloads and alerts. |
| [**TradingView**](https://www.tradingview.com/screener/)<br>`Freemium` | Scan multiple markets for price trends and volume changes. Check exchange data fees separately from the charting plan. |
| [**Koyfin**](https://www.koyfin.com/pricing/)<br>`Freemium` | Build a watchlist and chart peer valuations against their history. Compare plan limits on historical financials before subscribing. |
| [**TIKR**](https://www.tikr.com/pricing)<br>`Freemium` | Start with US financial statements and estimates. Paid plans extend geographic coverage and financial history. |
| [**Portfolio123**](https://www.portfolio123.com/)<br>`Paid` | Turn a ranking rule into a historical stock screen. Use the trial to check the data universe and rebalance rules. |

[↑ Back to the guide](#guide)
## Filings and valuation

**Can I trace this valuation or ownership claim to the source?** After a screen, pick one company. Find the filing date, check the footnotes and separate the reporting period from the day investors learned the numbers.

| Tool | When to use it |
| :--- | :--- |
| [**SEC EDGAR**](https://www.sec.gov/edgar/search/)<br>`Free` | Search full filings for a change in segment reporting, a covenant or a risk factor. Read amendments alongside the original filing. |
| [**Quartr Mobile**](https://quartr.com/products/mobile-app)<br>`Free` | Listen to management answer analyst questions and search transcripts on a phone. The professional desktop product is separate. |
| [**Dataroma**](https://www.dataroma.com/m/home.php)<br>`Free` | Review a selection of managers’ reported US holdings and quarterly changes. Reports arrive with a lag and omit parts of a portfolio. |
| [**WhaleWisdom**](https://whalewisdom.com/)<br>`Freemium` | Trace institutional positions across 13F filings. Deeper history and bulk access depend on the subscription. |
| [**Alpha Spread**](https://www.alphaspread.com/)<br>`Freemium` | Inspect valuation assumptions for a company. Try changing the growth case before relying on the displayed estimate. |
| [**Damodaran Online**](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/data.html)<br>`Free` | Get industry margins, valuation multiples and country risk premiums for a model. Record the dataset vintage. |


## Portfolio backtests

**Would the result survive a different start date or rebalancing schedule?** Compare a 60/40 portfolio with a single equity fund. Keep deposits identical, move the start forward a year, and compare recovery times.

| Tool | When to use it |
| :--- | :--- |
| [**testfolio**](https://testfol.io/)<br>`Freemium` | Backtest allocations and tactical rules for free. [Pro](https://testfol.io/pricing/) adds saved tests, downloads and tracking. |
| [**Portfolio Visualizer**](https://www.portfoliovisualizer.com/)<br>`Freemium` | Test up to 15 assets with limited history on the free tier. [Paid plans](https://www.portfoliovisualizer.com/pricing) expand the universe and let you save models. |
| [**Curvo Backtest**](https://curvo.eu/backtest/en)<br>`Free` | Compare portfolios of European index funds in euros. Check where an index supplies history before a fund launched. |
| [**Portfolio Charts**](https://portfoliocharts.com/charts/)<br>`Free` | Explore the range of outcomes across different starting years. Asset-class histories make this useful for long allocation studies. |
| [**LazyPortfolioETF**](https://www.lazyportfolioetf.com/)<br>`Free` | Compare published model portfolios and their historical drawdowns. Start here if you need a reference allocation. |
| [**ETFreplay**](https://www.etfreplay.com/)<br>`Paid` | Test relative strength and ETF rotation rules. Check how often the strategy trades before assuming costs are small. |


## Portfolio tracking

**Did I beat the market after accounting for my deposits?** Compare against a hypothetical benchmark that received the same cash on the same dates. A money-weighted account return and a fund’s published return answer different questions.

| Tool | When to use it |
| :--- | :--- |
| [**Portfolio Performance**](https://github.com/portfolio-performance/portfolio)<br>`Open` | Keep a local investment ledger and inspect both time-weighted returns and your internal rate of return. Imports need reconciliation. |
| [**Ghostfolio**](https://ghostfol.io/)<br>`Open` | Consolidate accounts and inspect allocations in a self-hosted dashboard. A managed subscription is available if you prefer to skip hosting. |
| [**Sharesight**](https://www.sharesight.com/us/pricing/)<br>`Freemium` | Track dividends and currency effects. The free plan covers one portfolio with up to 10 holdings. |
| [**Portseido**](https://www.portseido.com/)<br>`Freemium` | Import trades and compare performance with a benchmark. The [free plan](https://www.portseido.com/pricing/) covers 100 transactions. |
| [**Snowball Analytics**](https://snowball-analytics.com/)<br>`Freemium` | Track distributions and estimate future dividend income. Check the assumptions for irregular payouts. |
| [**Digrin**](https://www.digrin.com/)<br>`Freemium` | Build a dividend calendar and inspect changes in payouts. Useful when the question is income timing across several holdings. |

[↑ Back to the guide](#guide)
## Retirement simulations

**How much does a bad first decade change a withdrawal plan?** Start with fixed spending, then try a rule that cuts withdrawals after losses. Compare the lowest spending level as well as the ending balance.

| Tool | When to use it |
| :--- | :--- |
| [**FI Calc**](https://ficalc.app/)<br>`Free` | Compare withdrawal rules across historical retirement periods. Look at the range of annual spending under flexible rules. |
| [**cFIREsim**](https://www.cfiresim.com/)<br>`Free` | Model changes in savings, pensions or spending on specific dates. Check the retirement cohorts that depleted their balances. |
| [**FIRECalc**](https://www.firecalc.com/)<br>`Free` | Test the same retirement budget against many historical start years. Read the worst paths alongside the summary. |
| [**ProjectionLab**](https://projectionlab.com/)<br>`Freemium` | Map cash flows and milestones on a timeline. Try the free planning features before paying for saved scenarios. |
| [**Boldin**](https://www.boldin.com/)<br>`Freemium` | Model a US household’s retirement income and expenses. Paid features add deeper scenario and tax analysis. |


## Factor research

**Did my strategy find an edge or just load up on small value stocks?** Match markets, currencies and dates before running a regression. Compare your result under two different definitions of value.

| Tool | When to use it |
| :--- | :--- |
| [**Kenneth French Data Library**](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)<br>`Free` | Download regional factors and sorted portfolios. Use monthly factors with monthly returns and check whether the file reports percentages. |
| [**AQR Data Sets**](https://www.aqr.com/Insights/Datasets)<br>`Free` | Revisit published research on quality, defensive investing and trend following. Each dataset follows its paper’s definitions. |
| [**Global q**](https://global-q.org/factors.html)<br>`Free` | Test whether investment and profitability factors explain returns that looked unusual under a simpler model. |
| [**Global Factor Data**](https://jkpfactors.com/)<br>`Free` | Compare characteristics across countries using the Jensen, Kelly and Pedersen research data. Inspect market coverage for each test. |
| [**Open Source Asset Pricing**](https://www.openassetpricing.com/)<br>`Free` | Explore published signals and replication code. Check how a signal changes with a different construction rule. |


## Economic history

**What could an investor actually have known on that date?** Retrieve a historical GDP estimate, then check how it changed after revisions. Use the release date when testing a trading rule.

| Tool | When to use it |
| :--- | :--- |
| [**FRED**](https://fred.stlouisfed.org/)<br>`Free` | Chart rates, inflation and economic activity together. Align frequencies and transformations before exporting. |
| [**ALFRED**](https://alfred.stlouisfed.org/)<br>`Free` | Retrieve past releases of a series as they appeared on a chosen date. Use it to keep later revisions out of a historical test. |
| [**US Treasury**](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics)<br>`Free` | Compare nominal and real yield curves by maturity. A yield series alone does not measure a bond fund’s total return. |
| [**Bureau of Labor Statistics**](https://www.bls.gov/data/)<br>`Free` | Select CPI or employment series by geography and category. Record whether you selected seasonal adjustment. |
| [**Cboe VIX History**](https://www.cboe.com/tradable-products/vix/vix-historical-data)<br>`Free` | Download daily volatility index observations. Use the index as a market condition when examining drawdowns. |

[↑ Back to the guide](#guide)
## Market data and APIs

**Where can I get clean historical data without paying for unnecessary features?** Check one split, one cash dividend and one delisting before scaling up. Confirm that the license covers your intended use, especially for public projects.

| Tool | When to use it |
| :--- | :--- |
| [**EODHD**](https://eodhd.com/pricing)<br>`Freemium` | Pull adjusted histories by ticker. Paid bulk access can fetch a whole exchange for one date, useful for a market-wide screen. |
| [**Tiingo**](https://www.tiingo.com/)<br>`Freemium` | Build an end-of-day price cache. Refresh affected histories when a split or dividend changes the adjusted series. |
| [**Massive**](https://massive.com/stocks)<br>`Freemium` | Fetch a daily US market snapshot. The grouped price bars account for splits by default. Model cash dividends separately for total returns. |
| [**Alpha Vantage**](https://www.alphavantage.co/)<br>`Freemium` | Prototype with a free API key and small requests. Check which adjusted or intraday endpoints require premium access. |
| [**Financial Modeling Prep**](https://site.financialmodelingprep.com/pricing-plans)<br>`Freemium` | Combine financial statements with company profiles and price series. Check the plan for historical depth and download limits. |
| [**Norgate Data**](https://norgatedata.com/)<br>`Paid` | Research past stock universes including delistings on eligible plans. Check the Windows updater requirements before choosing a workflow. |
| [**SEC Company Facts API**](https://www.sec.gov/edgar/sec-api-documentation)<br>`Free` | Pull standardized accounting facts from filings. Check units, fiscal periods and filing dates before combining records. |


## Risk and allocation code

**How fragile are the weights my optimizer chose?** Fit on one sample, then evaluate on a later period. Compare turnover and losses against a simple equal-weight allocation.

| Tool | When to use it |
| :--- | :--- |
| [**QuantStats**](https://github.com/ranaroussi/quantstats)<br>`Open` | Generate a Python performance report from returns with drawdowns and benchmark comparisons. Verify the return frequency. |
| [**PyPortfolioOpt**](https://github.com/PyPortfolio/PyPortfolioOpt)<br>`Open` | Build a constrained portfolio in Python and test how different covariance estimates affect the weights. |
| [**Riskfolio-Lib**](https://github.com/dcajasn/Riskfolio-Lib)<br>`Open` | Compare risk budgeting and optimization across different loss measures in Python, including tail risk. |
| [**skfolio**](https://github.com/skfolio/skfolio)<br>`Open` | Use a scikit-learn style workflow to evaluate portfolio estimators on successive out-of-sample periods. |
| [**PerformanceAnalytics**](https://github.com/braverock/PerformanceAnalytics)<br>`Open` | Calculate downside risk, performance ratios and drawdown tables for return series in R. |


## Strategy testing code

**Would a trading rule still work after fees, slippage and execution delays?** Run a buy-and-hold control, delay trades by one bar and vary costs. Keep a final period untouched until the rule is fixed.

| Tool | When to use it |
| :--- | :--- |
| [**Backtesting.py**](https://github.com/kernc/backtesting.py)<br>`Open` | Build a compact Python test from one instrument’s price bars. Inspect individual fills before searching parameter combinations. |
| [**vectorbt**](https://github.com/polakowo/vectorbt)<br>`Open` | Evaluate many parameter combinations with arrays in Python. Reserve a separate period to check the winning rule. |
| [**bt**](https://github.com/pmorissette/bt)<br>`Open` | Define portfolio selection, weighting and rebalancing as reusable Python steps. Useful for allocation strategies. |
| [**LEAN**](https://github.com/QuantConnect/Lean)<br>`Open` | Simulate orders and corporate actions in an event-driven engine using C# or Python. Data and cloud services may cost extra. |
| [**Zipline Reloaded**](https://github.com/stefan-jansen/zipline-reloaded)<br>`Open` | Schedule trading rules against a market calendar in Python. Budget time for ingesting a consistent data bundle. |
| [**Backtrader**](https://github.com/mementum/backtrader)<br>`Open` | Prototype order handling across several data feeds. Check compatibility with your Python version and broker before integrating. |

## Books and free courses

Start with Bogle if you’re choosing a benchmark. Try Gray and Vogel if you’re building a stock screen, or Chan if you’re ready to turn a rule into a backtest.

Book titles link to Amazon US without affiliate tags. The lectures below are free.

### Investing foundations

| Book and author | A question to read for |
| :--- | :--- |
| [**The Little Book of Common Sense Investing**](https://www.amazon.com/dp/1119404509)<br>John C. Bogle | How large a lead does an active strategy need to overcome fees and trading costs? |
| [**A Random Walk Down Wall Street**](https://www.amazon.com/dp/1324051132)<br>Burton G. Malkiel | What evidence would convince you that a pattern in past prices can predict future returns? |
| [**The Psychology of Money**](https://www.amazon.com/dp/0857197681)<br>Morgan Housel | Which parts of a long-term plan might you abandon during a drawdown? |

### Factors and portfolio research

| Book and author | A question to read for |
| :--- | :--- |
| [**What Works on Wall Street**](https://www.amazon.com/dp/0071625763)<br>James P. O’Shaughnessy | How does the ranking of a stock screen change when you split a long test into shorter periods? |
| [**Quantitative Momentum**](https://www.amazon.com/dp/111923719X)<br>Wesley R. Gray and Jack R. Vogel | If two stocks gained the same amount, does the path each took tell you anything useful? |
| [**Expected Returns**](https://www.amazon.com/dp/1119990726)<br>Antti Ilmanen | How can starting valuations and yields change what you expect from a portfolio? |

### Building and testing strategies

| Book and author | A question to read for |
| :--- | :--- |
| [**Quantitative Trading**](https://www.amazon.com/dp/1119800064)<br>Ernest P. Chan | What can go wrong between a promising backtest and the first live trade? |
| [**Advances in Financial Machine Learning**](https://www.amazon.com/dp/1119482089)<br>Marcos López de Prado | How can overlapping observations leak information between training and test samples? |

### Free university courses

- [**Financial Markets**](https://oyc.yale.edu/economics/econ-252) · Open Yale Courses. Robert Shiller explores how financial institutions distribute risk and how human behavior shapes markets.
- [**Topics in Mathematics with Applications in Finance**](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/) · MIT OpenCourseWare. Follow the mathematics behind portfolio theory, risk and derivatives pricing.

[↑ Back to the guide](#guide)

---

**Found a changed paywall or a better tool?** [Send a correction](CONTRIBUTING.md) with the task you tried and a link to the evidence.
