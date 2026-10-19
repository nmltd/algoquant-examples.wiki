# AlgoQuant: tutorials and quantitative strategy research

<!-- ALGOQUANT_APPS_START -->
## Try the AlgoQuant web apps

[**Open the AlgoQuant apps directory**](https://tools.nmfin.tech/) to explore interactive applications built with the framework, directly in your browser.

- [**SMA2 Strategy Lab**](https://tools.nmfin.tech/sma2/): configure a moving-average crossover backtest and compare its portfolio history and performance measures with buy-and-hold and the S&P 500.
- [**Performance Analyzer**](https://tools.nmfin.tech/performance/): import daily NAV or price data from a public Google Sheet or CSV, compare accounts and benchmarks, and export reports.

These applications illustrate how AlgoQuant supports strategy research, simulation and performance analysis. Their outputs depend on the chosen data and assumptions and do not establish future investment performance.
<!-- ALGOQUANT_APPS_END -->

<!-- RELEASE_332_START -->
## Latest release: AlgoQuant 3.3.2

AlgoQuant is a framework for studying, simulating, researching and applying quantitative strategies. Start with the tutorials to learn its APIs; tutorial numerical results are incidental to their teaching purpose.

- [Release and downloads](https://github.com/nmltd/algoquant/releases/tag/v3.3.2); Maven: `tech.nmfin:algoquant-dist:3.3.2`.
- [Yahoo, Sina and Eastmoney stock/index history and CSV ZIP caching](https://github.com/nmltd/algoquant-examples/wiki/Historical-data-downloaders).
- [Updated CSI300 data-loading tutorial](https://github.com/nmltd/algoquant-examples/wiki/Model-CSI300SimulationDemo).
- [Complete compatibility survey and known limitations](https://github.com/nmltd/algoquant-examples/wiki/Compatibility-3.3.2): 84 main sources compile, 31 tests pass; 49 demos completed cleanly, four returned with errors/warnings, one failed, one needed credentials, one aggregate timed out, and the web app passed dedicated checks. Release promotion reused validation without rerunning test suites.

These observations concern execution, not financial validity. CSI300 completed both default baselines but skipped some constituent histories and reported NaN correlation measures. The 990-optimizer grid was not run.
<!-- RELEASE_332_END -->

**AlgoQuant is a framework and a host/hub for studying, simulating, researching and applying quantitative strategies.** It provides the building blocks for data handling, strategy logic, orders, execution, portfolio construction and performance analysis. You can bring your own quantitative models, adapt the supplied implementations and compare alternatives within the same framework.

## 1. Tutorials — learn how to use AlgoQuant

**These examples are tutorials that teach how to use AlgoQuant. Their numerical results are incidental and irrelevant to their teaching purpose.** Use them to learn API calls, simulation setup, data flow and reporting. The technical examples use synthetic quick-mode data. Read a result here as an illustration of a library call, not as investment evidence.

Start with **SMA2Demo010**, then explore strategy configuration, indicators, simulation workflows and portfolio APIs.

### Technical tutorials

| Example | What to study |
| --- | --- |
| [SMA2Demo010](https://github.com/nmltd/algoquant-examples/wiki/Model-SMA2Demo010) | Build a first SMA crossover simulation and read its report. |
| [SMA2Demo011](https://github.com/nmltd/algoquant-examples/wiki/Model-SMA2Demo011) | Explore another SMA strategy configuration. |
| [SMA2Demo020](https://github.com/nmltd/algoquant-examples/wiki/Model-SMA2Demo020) | Configure signals, execution and performance measures. |
| [SMA2DynamicDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-SMA2DynamicDemo) | Run parameter/rebalance experiments and export reports. |
| [AccumulationDistributionLineDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-AccumulationDistributionLineDemo) | Use a price/volume indicator in a simulation. |
| [ChaikinMoneyFlowDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-ChaikinMoneyFlowDemo) | Configure a rolling volume-flow indicator. |

### Framework and data tutorials

| Example | What to study |
| --- | --- |
| [TutorialStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-TutorialStrategyDemo) | Follow market events, orders, fills and reporting. |
| [BootstrapSimulationDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-BootstrapSimulationDemo) | Use resampling and repeated simulations; a framework lesson. |
| [GMA12Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-GMA12Demo) | Call return-model and analytical-rule APIs. |
| [CoinBacktestDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-CoinBacktestDemo) | Apply backtesting infrastructure to a crypto dataset. |
| [CSI300SimulationDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-CSI300SimulationDemo) | Configure a constituent universe and historical-data simulation. |

### Portfolio workflow tutorials

| Example | What to study |
| --- | --- |
| [PortfolioOptimizationAlgorithmDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-PortfolioOptimizationAlgorithmDemo) | Call an optimizer and map weights to products. |
| [PortfolioOptimizationBacktestDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-PortfolioOptimizationBacktestDemo) | Connect rolling weight estimation with simulation. |
| [PortfolioOptimComparisons1Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-PortfolioOptimComparisons1Demo) | Compare allocation algorithms on common generated inputs. |
| [PortfolioOptimComparisons2Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-PortfolioOptimComparisons2Demo) | Compare allocation workflows, reports and rebalancing. |
| [SOCPMarkowitzComparisonDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-SOCPMarkowitzComparisonDemo) | Compare solver formulations and numerical outputs. |
| [CovarianceComparisonDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-CovarianceComparisonDemo) | Compare covariance estimators and inspect numerical diagnostics. |
| [MarkowitzBigDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MarkowitzBigDemo) | Exercise optimizer scaling on generated high-dimensional inputs. |
| [PerformanceOptimizedYahooEODPortfolioDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-PerformanceOptimizedYahooEODPortfolioDemo) | Assemble a search objective from performance measures. |

<a id="model-demo-results"></a>
## 2. Quantitative model references — study, research and application

We provide quantitative model implementations as references for study, further research, actual usage and application. They offer starting points for understanding published ideas, testing assumptions and developing your own strategies. Each page explains the underlying idea, its publication where identified, the Java adaptation, and the recorded outputs. Allocation methods, statistical models and trading policies are identified by their role; they are not all standalone trading systems.

### Trend following and regimes

| Example | What to study |
| --- | --- |
| [Dai2011LongOnlyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Dai2011LongOnlyDemo) | Dai–Zhang–Zhu regime-switching trend following. |

### Statistical arbitrage and mean reversion

| Example | What to study |
| --- | --- |
| [KagiMRBasketSimulationDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-KagiMRBasketSimulationDemo) | Sparse mean-reverting basket construction with a Kagi trading adaptation. |
| [MultiPeriodKagiMRStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MultiPeriodKagiMRStrategyDemo) | Repeated-period basket estimation and simulation. |
| [Elliott2005StrategyDemo1](https://github.com/nmltd/algoquant-examples/wiki/Model-Elliott2005StrategyDemo1) | Latent-spread pairs-trading model and signal customization. |
| [Elliott2005StrategyDemo2](https://github.com/nmltd/algoquant-examples/wiki/Model-Elliott2005StrategyDemo2) | Alternative pairs-trading configuration. |
| [MeanReversionBasedOnSpreadQuantileDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MeanReversionBasedOnSpreadQuantileDemo) | Spread-quantile rule related to pairs trading. |
| [OULogSpreadCRRASignalDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-OULogSpreadCRRASignalDemo) | OU spread dynamics and CRRA allocation calculations. |

### Forecasting and factor models

| Example | What to study |
| --- | --- |
| [Infantino2010ParamAnalysisDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Infantino2010ParamAnalysisDemo) | PCA-based accumulated-return forecasts and parameter sensitivity. |
| [Infantino2010PredictionAnalysisDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Infantino2010PredictionAnalysisDemo) | Analyze forecasts against observed returns. |
| [EconomicModelStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-EconomicModelStrategyDemo) | Construct a strategy using economic factor inputs. |
| [FundamentalModelStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-FundamentalModelStrategyDemo) | Construct a strategy using fundamental factor inputs. |

### Portfolio allocation

| Example | What to study |
| --- | --- |
| [MarkowitzDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MarkowitzDemo) | Mean–variance allocation in a historical simulation. |
| [Corvalan2005Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-Corvalan2005Demo) | Diversification among nearly equivalent risk–return allocations. |
| [Lai2010NPEBModelDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Lai2010NPEBModelDemo) | Allocation accounting for uncertain estimates through resampling. |

### Statistical and seasonal models

| Example | What to study |
| --- | --- |
| [KnightSatchellTran1995MLEDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-KnightSatchellTran1995MLEDemo) | Fit an asymmetric return-distribution model; a statistical foundation. |
| [JanuaryEffectStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-JanuaryEffectStrategyDemo) | Study an explicitly configured calendar-seasonality policy. |

### Grid and inventory policies

| Example | What to study |
| --- | --- |
| [MRModelFixedGridDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelFixedGridDemo) | Fixed-grid inventory policy. |
| [MRModelFixedGridOnSGXDataDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelFixedGridOnSGXDataDemo) | Fixed-grid policy applied to SGX observations. |
| [MRModelPeriodicDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelPeriodicDemo) | Periodically updated mean-reversion policy. |
| [MRModelRanged1Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelRanged1Demo) | Range-based mean-reversion policy. |
| [MRModelRanged2Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelRanged2Demo) | Alternative range-based policy. |
| [MeanReversionPortfolioDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MeanReversionPortfolioDemo) | Simulate a portfolio of mean-reversion components. |

## 3. Build and investigate your own strategies

Use the framework to connect data → model/signal → position sizing → orders/execution → account valuation → performance analysis. Compare assumptions and implementations, reproduce a calculation, and extend it with your own data and evaluation design. Research-oriented adaptations and policies without an identified paper are labelled on their pages.

## 4. Documentation and execution evidence

- [Public source and setup](https://github.com/nmltd/algoquant-examples)
- [AlgoQuant API documentation](https://nmltd.github.io/algoquant/)
- [Example Javadoc](https://nmltd.github.io/algoquant-examples/)
- [Original publications and implementation guide](https://github.com/nmltd/algoquant-examples/blob/main/docs/model-literature.md)
- [Complete execution records, run status and downloads](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)
- [Technical tutorial methodology](https://github.com/nmltd/algoquant-examples/wiki/Data-and-methodology) and [reproduction instructions](https://github.com/nmltd/algoquant-examples/wiki/Reproduce-the-results)
