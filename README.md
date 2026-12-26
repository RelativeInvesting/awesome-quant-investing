# Awesome Quant Investing

![Relative Investing research guide](assets/cover.svg)

<a name="guide"></a>

**66 tools across 12 categories** · [8 books and 2 free courses](#books-and-free-courses) · [How we choose](RESEARCH.md) · [Suggest a tool](CONTRIBUTING.md)

A curated guide to free and paid quantitative investing tools for stock and ETF research, portfolio backtesting, factor investing and financial data APIs. Each section introduces the method, illustrates it with a research question and describes the tools available for that work.

| Discover | Test | Research |
| :---: | :---: | :---: |
| [Benchmarks and markets](#benchmark-and-market-comparisons) | [Backtests](#portfolio-backtests) | [Economics](#economic-history) |
| [ETF overlap](#etf-holdings-and-costs) | [Tracking](#portfolio-tracking) | [Data APIs](#market-data-and-apis) |
| [Screeners](#stock-screens) | [Retirement](#retirement-simulations) | [Risk models](#risk-and-allocation-code) |
| [Valuation](#filings-and-valuation) | [Factors](#factor-research) | [Trading code](#strategy-testing-code) |

**Free** for the task shown · **Freemium** with upgrades · **Paid** access · **Open** code you can run yourself

<sub>December 2026 edition · Relative Investing’s creator also builds Better Than SPY and EasyCompare. Both are included below.</sub>

## Benchmark and market comparisons

Relative performance measures how an investment fares against a reference such as a broad index fund, a sector fund or an existing holding. Total returns include reinvested distributions. Comparing investments over the same dates and shifting the starting month shows whether a lead depended on a particular period.

> **Example question**<br>Which US technology ETFs outperformed QQQ over both three and five years, and how did their volatility compare?

| Tool | Scope and features |
| :--- | :--- |
| [**Better Than SPY**](https://betterthanspy.com/app)<br><sub>![Freemium](assets/freemium.svg)</sub> | Better Than SPY screens US stocks and ETFs for alternatives that outperformed an existing holding across multiple periods. It compares returns, volatility and drawdowns against that holding. |
| [**EasyCompare**](https://easycompare.io/)<br><sub>![Freemium](assets/freemium.svg)</sub> | EasyCompare uses interactive charts and rankings to compare large groups of investments across categories and time periods. Risk and correlation measures help assess diversification. |
| [**Total Real Returns**](https://totalrealreturns.com/)<br><sub>![Free](assets/free.svg)</sub> | Total Real Returns charts the growth of investments with dividends reinvested. Its inflation adjustment shows how much of a nominal gain translated into greater purchasing power. |
| [**PortfoliosLab**](https://portfolioslab.com/tools/stock-comparison)<br><sub>![Freemium](assets/freemium.svg)</sub> | PortfoliosLab compares stocks and funds on a common growth chart and in tables of returns, risk-adjusted ratios, drawdowns, volatility and correlations. Adding a recently launched fund can shorten the shared history. |
| [**Dividend Channel**](https://www.dividendchannel.com/drip-returns-calculator/)<br><sub>![Free](assets/free.svg)</sub> | Dividend Channel’s calculator compares the value of the same investment with dividends reinvested or taken as cash. It reports how reinvestment changes the number of shares held over time. |


## ETF holdings and costs

Two funds can hold many of the same securities in very different proportions. Weighted overlap measures their shared exposure. For funds tracking the same index, the gap between fund and index returns also captures effects that the expense ratio alone misses.

> **Example question**<br>How would replacing 20% of a VOO position with QQQ change the weight of the ten largest companies?

| Tool | Scope and features |
| :--- | :--- |
| [**ETF Research Center**](https://www.etfrc.com/funds/overlap.php)<br><sub>![Free](assets/free.svg)</sub> | ETF Research Center’s overlap report identifies shared holdings between two US ETFs and measures their overlap by portfolio weight. Small positions contribute less to the measure than large ones. |
| [**etf.com**](https://www.etf.com/tools/etf-comparison)<br><sub>![Free](assets/free.svg)</sub> | The etf.com comparison tool displays two funds’ exposures, fees and performance side by side. The underlying indexes help explain differences between funds in the same category. |
| [**justETF**](https://www.justetf.com/en/search.html?search=ETFS)<br><sub>![Freemium](assets/freemium.svg)</sub> | justETF covers European UCITS funds. Its screener distinguishes funds by index, replication method and distribution policy. Premium plans add portfolio analysis features. |
| [**TrackingDifferences**](https://www.trackingdifferences.com/)<br><sub>![Free](assets/free.svg)</sub> | TrackingDifferences compares European ETFs with their underlying indexes over successive years. The annual figures help distinguish a persistent return gap from an isolated deviation. |


## Stock screens

Stock screens narrow a universe using rules for valuation, profitability, leverage or price behavior. Industry comparisons help account for differences in capital requirements and typical debt levels.

> **Example question**<br>Which industrial companies increased operating margins over three years while reducing debt relative to earnings?

| Tool | Scope and features |
| :--- | :--- |
| [**Finviz**](https://finviz.com/screener.ashx)<br><sub>![Freemium](assets/freemium.svg)</sub> | Finviz combines valuation, balance sheet and price filters with charts and market maps. Its visual results help compare trends across the companies that pass a screen. Elite adds exports and real-time data. |
| [**Stock Analysis**](https://stockanalysis.com/stocks/screener/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Stock Analysis connects stock screens to company financial statements, ratios and price histories. Users can investigate the figures behind a match. Paid plans expand downloads and alerts. |
| [**TradingView**](https://www.tradingview.com/screener/)<br><sub>![Freemium](assets/freemium.svg)</sub> | TradingView combines cross-market screening with interactive price charts and technical indicators. Its filters cover price trends and trading volume. Some exchange data costs extra. |
| [**Koyfin**](https://www.koyfin.com/pricing/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Koyfin brings together company financials, market data, watchlists and customizable charts. Investors can compare peer valuations with historical ranges. Financial history varies by plan. |
| [**TIKR**](https://www.tikr.com/pricing)<br><sub>![Freemium](assets/freemium.svg)</sub> | TIKR combines financial statements, analyst estimates and valuation data for company research. The free tier focuses on US equities. Paid plans extend geographic coverage and historical depth. |
| [**Portfolio123**](https://www.portfolio123.com/)<br><sub>![Paid](assets/paid.svg)</sub> | Portfolio123 lets researchers define a stock universe, rank companies on multiple criteria and backtest selection and rebalancing rules. The trial provides access to screening and backtesting. |

[↑ Back to the guide](#guide)
## Filings and valuation

Company filings document financial results and accounting policies. Earnings calls provide management’s interpretation, while valuation models translate assumptions about growth and risk into estimates of value.

> **Example question**<br>How much of a company’s reported revenue growth came from acquisitions rather than existing operations?

| Tool | Scope and features |
| :--- | :--- |
| [**SEC EDGAR**](https://www.sec.gov/edgar/search/)<br><sub>![Free](assets/free.svg)</sub> | EDGAR is the SEC’s public archive of company and fund filings. Full-text search covers financial statements, footnotes, risk disclosures and amendments, including changes in how companies report business segments. |
| [**Quartr Mobile**](https://quartr.com/products/mobile-app)<br><sub>![Free](assets/free.svg)</sub> | Quartr’s mobile app provides earnings call audio, searchable transcripts and investor materials. Analysts can compare prepared remarks with management’s responses during Q&A. The professional desktop product is separate. |
| [**Dataroma**](https://www.dataroma.com/m/home.php)<br><sub>![Free](assets/free.svg)</sub> | Dataroma summarizes selected investment managers’ reported US equity positions and quarterly changes. The disclosures arrive with a lag and represent only part of each manager’s portfolio. |
| [**WhaleWisdom**](https://whalewisdom.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | WhaleWisdom organizes regulatory filings into institutional ownership histories. Researchers can follow position changes across successive 13F reports. Historical depth and bulk access depend on the plan. |
| [**Alpha Spread**](https://www.alphaspread.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Alpha Spread estimates company value using discounted cash flow and relative valuation models. Its scenarios show how assumptions about growth and profitability affect the estimates. |
| [**Damodaran Online**](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/data.html)<br><sub>![Free](assets/free.svg)</sub> | Aswath Damodaran’s datasets provide industry margins, valuation multiples and country risk premiums. Each release supplies dated inputs for comparing a company with its industry or building a valuation model. |


## Portfolio backtests

A portfolio backtest reconstructs how a set of allocation and rebalancing rules would have performed historically. Varying the start date helps reveal how much the result depends on the market conditions at entry.

[Compare four free portfolio backtesting tools](free-portfolio-backtesting-tools.md) · [Download the worksheet](backtest-worksheet.csv)

> **Example question**<br>How did annual rebalancing affect the worst drawdown and recovery time of a 60% stock, 40% bond portfolio across different starting years?

| Tool | Scope and features |
| :--- | :--- |
| [**testfolio**](https://testfol.io/)<br><sub>![Freemium](assets/freemium.svg)</sub> | testfolio simulates portfolio allocations, recurring contributions and tactical rules. The free tier supports backtests and comparisons. [Pro](https://testfol.io/pricing/) adds saved tests, downloads and tracking. |
| [**Portfolio Visualizer**](https://www.portfoliovisualizer.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Portfolio Visualizer combines portfolio backtesting, factor analysis, optimization and Monte Carlo simulation. Free backtests cover up to 15 assets with limited history. [Paid plans](https://www.portfoliovisualizer.com/pricing) support larger portfolios and saved models. |
| [**Curvo Backtest**](https://curvo.eu/backtest/en)<br><sub>![Free](assets/free.svg)</sub> | Curvo Backtest compares portfolios of European index funds in euros. For some funds, underlying index data extends the simulation to years before the fund itself began trading. |
| [**Portfolio Charts**](https://portfoliocharts.com/charts/)<br><sub>![Free](assets/free.svg)</sub> | Portfolio Charts illustrates how asset allocations performed across different starting years, holding periods and inflation environments. Long asset-class histories support comparisons of losses and recovery times. |
| [**LazyPortfolioETF**](https://www.lazyportfolioetf.com/)<br><sub>![Free](assets/free.svg)</sub> | LazyPortfolioETF documents model portfolios, their ETF allocations and historical performance. Its return and drawdown tables provide reference points for evaluating a proposed allocation. |
| [**ETFreplay**](https://www.etfreplay.com/)<br><sub>![Paid](assets/paid.svg)</sub> | ETFreplay focuses on ETF strategies that use relative strength, trend signals and rotation rules. Historical tests show how fund selection changes over time and how frequently the strategy trades. |


## Portfolio tracking

Time-weighted returns separate investment performance from the timing of external cash flows. Money-weighted returns reflect the amounts and dates of deposits and withdrawals. A benchmark portfolio with identical cash flows provides a comparison in dollars.

> **Example question**<br>What would the account be worth today if every contribution had gone into an S&P 500 fund on the same date?

| Tool | Scope and features |
| :--- | :--- |
| [**Portfolio Performance**](https://github.com/portfolio-performance/portfolio)<br><sub>![Open](assets/open.svg)</sub> | Portfolio Performance maintains a local ledger of accounts, securities and transactions. It calculates both time-weighted returns and internal rates of return. Imported trades and cash balances require reconciliation. |
| [**Ghostfolio**](https://ghostfol.io/)<br><sub>![Open](assets/open.svg)</sub> | Ghostfolio consolidates investment accounts into a dashboard for tracking holdings, allocation and performance. Users can run the software on their own infrastructure or subscribe to managed hosting. |
| [**Sharesight**](https://www.sharesight.com/us/pricing/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Sharesight tracks investment performance across trades, dividends and currency movements. It separates these contributions in portfolio reports. The free plan covers one portfolio with up to 10 holdings. |
| [**Portseido**](https://www.portseido.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Portseido imports trading histories and calculates portfolio performance relative to a benchmark. Its reports cover investment growth and income. The [free plan](https://www.portseido.com/pricing/) includes up to 100 transactions. |
| [**Snowball Analytics**](https://snowball-analytics.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Snowball Analytics tracks holdings, distributions and projected dividend income across a portfolio. Forecasts depend on assumptions about future payouts, particularly for funds with irregular distributions. |
| [**Digrin**](https://www.digrin.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Digrin combines a dividend calendar with payment histories and portfolio income tracking. The calendar shows how payments from several holdings are distributed throughout the year. |

[↑ Back to the guide](#guide)
## Retirement simulations

Withdrawals make the order of investment returns important. Early losses can force a retiree to sell more shares to fund spending, leaving fewer shares to participate in a recovery. Simulations can measure both portfolio longevity and the spending cuts required.

> **Example question**<br>How much would a flexible withdrawal rule have reduced spending during the worst historical retirement periods?

| Tool | Scope and features |
| :--- | :--- |
| [**FI Calc**](https://ficalc.app/)<br><sub>![Free](assets/free.svg)</sub> | FI Calc tests retirement spending rules against historical market periods. It reports the distribution of annual withdrawals, making it possible to compare spending stability with the likelihood of portfolio depletion in the sample. |
| [**cFIREsim**](https://www.cfiresim.com/)<br><sub>![Free](assets/free.svg)</sub> | cFIREsim simulates retirement across historical starting dates with scheduled changes in savings, pensions and expenses. The results identify which starting periods exhausted the portfolio. |
| [**FIRECalc**](https://www.firecalc.com/)<br><sub>![Free](assets/free.svg)</sub> | FIRECalc applies a retirement budget to many historical market sequences. Its portfolio paths show how widely outcomes varied and when the least favorable periods depleted savings. |
| [**ProjectionLab**](https://projectionlab.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | ProjectionLab maps income, expenses, assets and financial milestones on a timeline. Its free features support initial planning. Paid features include saving scenarios for later comparisons. |
| [**Boldin**](https://www.boldin.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Boldin models retirement income, expenses and savings for US households. Paid features support more detailed comparisons of tax strategies and alternative retirement scenarios. |


## Factor research

Factor models estimate how much of a portfolio’s return is associated with common exposures such as market risk, company size, value and momentum. Results depend on the market, the sample period and how the researcher defines each factor.

> **Example question**<br>How much of a small-cap fund’s excess return remains after accounting for its exposure to small companies and value stocks?

| Tool | Scope and features |
| :--- | :--- |
| [**Kenneth French Data Library**](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)<br><sub>![Free](assets/free.svg)</sub> | Kenneth French’s library provides factor returns and portfolios grouped by company characteristics across regions. Researchers must match observation frequencies and convert percentage units consistently. |
| [**AQR Data Sets**](https://www.aqr.com/Insights/Datasets)<br><sub>![Free](assets/free.svg)</sub> | AQR publishes datasets accompanying its studies of quality, defensive investing and trend following. Each series uses the investment definitions and sample design of its corresponding paper. |
| [**Global q**](https://global-q.org/factors.html)<br><sub>![Free](assets/free.svg)</sub> | Global q provides research factors based on investment and profitability alongside market and size effects. Researchers can compare how alternative models account for a portfolio’s returns. |
| [**Global Factor Data**](https://jkpfactors.com/)<br><sub>![Free](assets/free.svg)</sub> | The Jensen, Kelly and Pedersen datasets organize equity characteristics and factor returns across countries. Country coverage and sample dates determine which markets can be compared directly. |
| [**Open Source Asset Pricing**](https://www.openassetpricing.com/)<br><sub>![Free](assets/free.svg)</sub> | Open Source Asset Pricing provides published stock return predictors and replication code. The code lets researchers examine how signal definitions and portfolio construction choices affect reported results. |


## Economic history

Economic series often undergo revisions after publication. Historical releases, also called vintages, let researchers reconstruct the information available when an investment decision was made.

> **Example question**<br>Would a rule based on GDP growth have generated the same signals using the first release and the latest revised figures?

| Tool | Scope and features |
| :--- | :--- |
| [**FRED**](https://fred.stlouisfed.org/)<br><sub>![Free](assets/free.svg)</sub> | FRED brings together interest rates, inflation and economic activity from multiple sources. Its charts and exports support frequency conversions and transformations such as year-over-year growth. |
| [**ALFRED**](https://alfred.stlouisfed.org/)<br><sub>![Free](assets/free.svg)</sub> | ALFRED preserves successive releases of economic series. Its historical vintages let researchers reproduce the data available on a given date and measure the effects of later revisions. |
| [**US Treasury**](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics)<br><sub>![Free](assets/free.svg)</sub> | The US Treasury publishes nominal and real yield curves across maturities. These series describe borrowing rates at particular dates. Bond fund total returns also reflect income and changes in market prices. |
| [**Bureau of Labor Statistics**](https://www.bls.gov/data/)<br><sub>![Free](assets/free.svg)</sub> | The Bureau of Labor Statistics publishes consumer prices and employment data by geography and category. Series identifiers distinguish seasonally adjusted observations from unadjusted data. |
| [**Cboe VIX History**](https://www.cboe.com/tradable-products/vix/vix-historical-data)<br><sub>![Free](assets/free.svg)</sub> | Cboe publishes daily historical observations for the VIX, an index of expected S&P 500 volatility implied by options. The series helps researchers compare volatility conditions across market declines. |

[↑ Back to the guide](#guide)
## Market data and APIs

Market datasets differ in how they handle distributions, stock splits, ticker changes and delistings. These choices affect measured returns and which securities remain in a historical sample. Licensing also determines which results can be shared.

> **Example question**<br>How much does a historical stock screen change when the sample includes companies that later delisted?

| Tool | Scope and features |
| :--- | :--- |
| [**EODHD**](https://eodhd.com/pricing)<br><sub>![Freemium](assets/freemium.svg)</sub> | EODHD supplies historical prices with split and dividend adjustments by ticker. Paid bulk access returns a full exchange for a specified trading date, supporting market-wide comparisons. |
| [**Tiingo**](https://www.tiingo.com/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Tiingo provides end-of-day prices and corporate action information for maintaining a local price history. Splits and dividends can revise adjusted values and require a refresh of affected histories. |
| [**Massive**](https://massive.com/stocks)<br><sub>![Freemium](assets/freemium.svg)</sub> | Massive provides US market data including daily price bars across tickers. Grouped bars adjust for splits by default. Total return calculations require separate treatment of cash dividends. |
| [**Alpha Vantage**](https://www.alphavantage.co/)<br><sub>![Freemium](assets/freemium.svg)</sub> | Alpha Vantage supplies price histories, technical indicators and economic series through an API. A free key supports small requests. Some adjusted and intraday endpoints require premium access. |
| [**Financial Modeling Prep**](https://site.financialmodelingprep.com/pricing-plans)<br><sub>![Freemium](assets/freemium.svg)</sub> | Financial Modeling Prep combines market prices, company profiles and financial statements. Its APIs support screens that combine valuation and operating data. Historical depth and download limits vary by plan. |
| [**Norgate Data**](https://norgatedata.com/)<br><sub>![Paid](assets/paid.svg)</sub> | Norgate Data supplies historical prices and, on eligible plans, delisted securities and historical index membership. These support studies of past investment universes. Its local updater requires Windows. |
| [**SEC Company Facts API**](https://www.sec.gov/edgar/sec-api-documentation)<br><sub>![Free](assets/free.svg)</sub> | The SEC Company Facts API provides structured accounting observations from company filings. Units, fiscal periods and filing dates help distinguish comparable figures from restatements or overlapping periods. |
| [**AI K-Stock Data**](https://aikstockdata.com/en/mcp)<br><sub>![Free](assets/free.svg)</sub> | AI K-Stock Data supplies settled T+1 closing prices and market caps for KOSPI, KOSDAQ and KONEX stocks, DART filings with receipt times, and quarterly and provisional earnings through dated JSON files and a keyless remote MCP server. Its coverage is Korean listed companies only and there are no real-time quotes. Data may be quoted for non-commercial use with attribution; commercial redistribution is not permitted. |


## Risk and allocation code

Portfolio optimization translates estimates of returns, risk and correlations into investment weights. Comparing those weights across estimation periods can reveal sensitivity to small changes in the inputs.

> **Example question**<br>How stable are minimum-variance portfolio weights when the estimation window changes from one year to three?

| Tool | Scope and features |
| :--- | :--- |
| [**QuantStats**](https://github.com/ranaroussi/quantstats)<br><sub>![Open](assets/open.svg)</sub> | QuantStats generates performance reports from Python return series. Its charts and statistics compare cumulative growth, drawdowns and risk-adjusted performance with a benchmark. Annualization depends on the input frequency. |
| [**PyPortfolioOpt**](https://github.com/PyPortfolio/PyPortfolioOpt)<br><sub>![Open](assets/open.svg)</sub> | PyPortfolioOpt implements portfolio optimization in Python with configurable return estimates, covariance models and weight constraints. Researchers can compare the allocations produced by different risk estimates. |
| [**Riskfolio-Lib**](https://github.com/dcajasn/Riskfolio-Lib)<br><sub>![Open](assets/open.svg)</sub> | Riskfolio-Lib supports portfolio optimization and risk budgeting in Python. It offers several ways to measure losses, including tail risk, and shows how those choices affect asset weights. |
| [**skfolio**](https://github.com/skfolio/skfolio)<br><sub>![Open](assets/open.svg)</sub> | skfolio provides portfolio estimators compatible with scikit-learn workflows. Its validation tools evaluate fitted allocations on successive periods that were excluded from estimation. |
| [**PerformanceAnalytics**](https://github.com/braverock/PerformanceAnalytics)<br><sub>![Open](assets/open.svg)</sub> | PerformanceAnalytics is an R package for assessing return series. It provides downside risk measures, performance ratios and drawdown tables that describe both the depth and duration of losses. |


## Strategy testing code

A strategy backtest specifies when information becomes available, when orders can execute and how much trading costs. Evaluating the rule on a later period kept out of model selection helps assess whether its results generalize.

> **Example question**<br>Does a monthly momentum strategy still outperform after trading costs if orders execute one day after the signal?

| Tool | Scope and features |
| :--- | :--- |
| [**Backtesting.py**](https://github.com/kernc/backtesting.py)<br><sub>![Open](assets/open.svg)</sub> | Backtesting.py simulates trading rules on a single instrument’s price bars. Its trade records and performance summaries let researchers inspect individual fills alongside parameter tests. |
| [**vectorbt**](https://github.com/polakowo/vectorbt)<br><sub>![Open](assets/open.svg)</sub> | vectorbt uses arrays to simulate many trading rules or parameter combinations in Python. A separate evaluation period helps assess how well the selected rule performs on unseen data. |
| [**bt**](https://github.com/pmorissette/bt)<br><sub>![Open](assets/open.svg)</sub> | bt builds portfolio strategies from reusable Python steps for security selection, position sizing and rebalancing. Researchers can vary one step while holding the other allocation rules fixed. |
| [**LEAN**](https://github.com/QuantConnect/Lean)<br><sub>![Open](assets/open.svg)</sub> | LEAN is an event-driven engine for simulating trading strategies in C# or Python. It handles orders and corporate actions. Market data and hosted computing services may cost extra. |
| [**Zipline Reloaded**](https://github.com/stefan-jansen/zipline-reloaded)<br><sub>![Open](assets/open.svg)</sub> | Zipline Reloaded runs Python trading rules against a market calendar and historical data bundles. Researchers can schedule portfolio decisions and inspect simulated positions after preparing a consistent dataset. |
| [**Backtrader**](https://github.com/mementum/backtrader)<br><sub>![Open](assets/open.svg)</sub> | Backtrader simulates order handling and portfolio positions across multiple data feeds. It supports custom indicators and broker integrations. Compatibility depends on the Python version and broker interface. |

## Books and free courses

These readings cover the rationale for indexing, the evidence behind factor strategies and the design of historical tests. The final two books focus on implementation and validation.

> **Example question**<br>How would an investor distinguish a repeatable investment signal from a pattern found by testing many rules?

Book titles link to Amazon US without affiliate tags. The lectures below are free.

### Investing foundations

| Book and author | What to look for |
| :--- | :--- |
| [**The Little Book of Common Sense Investing**](https://www.amazon.com/dp/1119404509)<br><sub>John C. Bogle</sub> | How large a lead does an active strategy need to overcome fees and trading costs? |
| [**A Random Walk Down Wall Street**](https://www.amazon.com/dp/1324051132)<br><sub>Burton G. Malkiel</sub> | What evidence would convince you that a pattern in past prices can predict future returns? |
| [**The Psychology of Money**](https://www.amazon.com/dp/0857197681)<br><sub>Morgan Housel</sub> | Which parts of a long-term plan might you abandon during a drawdown? |

### Factors and portfolio research

| Book and author | What to look for |
| :--- | :--- |
| [**What Works on Wall Street**](https://www.amazon.com/dp/0071625763)<br><sub>James P. O’Shaughnessy</sub> | How does the ranking of a stock screen change when you split a long test into shorter periods? |
| [**Quantitative Momentum**](https://www.amazon.com/dp/111923719X)<br><sub>Wesley R. Gray and Jack R. Vogel</sub> | If two stocks gained the same amount, does the path each took tell you anything useful? |
| [**Expected Returns**](https://www.amazon.com/dp/1119990726)<br><sub>Antti Ilmanen</sub> | How can starting valuations and yields change what you expect from a portfolio? |

### Building and testing strategies

| Book and author | What to look for |
| :--- | :--- |
| [**Quantitative Trading**](https://www.amazon.com/dp/1119800064)<br><sub>Ernest P. Chan</sub> | What can go wrong between a promising backtest and the first live trade? |
| [**Advances in Financial Machine Learning**](https://www.amazon.com/dp/1119482089)<br><sub>Marcos López de Prado</sub> | How can overlapping observations leak information between training and test samples? |

### Free university courses

- [**Financial Markets**](https://oyc.yale.edu/economics/econ-252) · Open Yale Courses. Robert Shiller explores how financial institutions distribute risk and how human behavior shapes markets.
- [**Topics in Mathematics with Applications in Finance**](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/) · MIT OpenCourseWare. Follow the mathematics behind portfolio theory, risk and derivatives pricing.

[↑ Back to the guide](#guide)

---

**Found a changed paywall or a better tool?** [Send a correction](CONTRIBUTING.md) with the task you tried and a link to the evidence.
