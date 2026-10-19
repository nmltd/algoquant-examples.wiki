# Tutorials: learn how to use AlgoQuant

<!-- RELEASE_332_START -->
## Latest release: AlgoQuant 3.3.2

AlgoQuant is a framework for studying, simulating, researching and applying quantitative strategies. Start with the tutorials to learn its APIs; tutorial numerical results are incidental to their teaching purpose.

- [Release and downloads](https://github.com/nmltd/algoquant/releases/tag/v3.3.2); Maven: `tech.nmfin:algoquant-dist:3.3.2`.
- [Yahoo, Sina and Eastmoney stock/index history and CSV ZIP caching](https://github.com/nmltd/algoquant-examples/wiki/Historical-data-downloaders).
- [Updated CSI300 data-loading tutorial](https://github.com/nmltd/algoquant-examples/wiki/Model-CSI300SimulationDemo).
- [Complete compatibility survey and known limitations](https://github.com/nmltd/algoquant-examples/wiki/Compatibility-3.3.2): 84 main sources compile, 31 tests pass; 49 demos completed cleanly, four returned with errors/warnings, one failed, one needed credentials, one aggregate timed out, and the web app passed dedicated checks. Release promotion reused validation without rerunning test suites.

These observations concern execution, not financial validity. CSI300 completed both default baselines but skipped some constituent histories and reported NaN correlation measures. The 990-optimizer grid was not run.
<!-- RELEASE_332_END -->

[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home)

**These examples are tutorials that teach how to use AlgoQuant. Their numerical results are incidental and irrelevant to their teaching purpose.** Use them to learn API calls, simulation setup, data flow and reporting. The technical examples use synthetic quick-mode data. Read a result here as an illustration of a library call, not as investment evidence.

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

## Tutorial support

[DemoSupport](https://github.com/nmltd/algoquant-examples/wiki/DemoSupport) explains shared setup. [Methodology](https://github.com/nmltd/algoquant-examples/wiki/Data-and-methodology) and [reproduction instructions](https://github.com/nmltd/algoquant-examples/wiki/Reproduce-the-results) describe the earlier technical run. Full numerical records remain on each example page and in [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records).
