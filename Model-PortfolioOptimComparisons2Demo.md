# PortfolioOptimComparisons2Demo — AlgoQuant usage tutorial

<!-- PAGE_CATEGORY_START -->
[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Tutorials](https://github.com/nmltd/algoquant-examples/wiki/Tutorials) · [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)

**These examples are tutorials that teach how to use AlgoQuant. Their numerical results are incidental and irrelevant to their teaching purpose.** Use them to learn API calls, simulation setup, data flow and reporting. The technical examples use synthetic quick-mode data. Read a result here as an illustration of a library call, not as investment evidence.
<!-- PAGE_CATEGORY_END -->

[All examples and documentation](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimComparisons2Demo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimComparisons2Demo.html)

<!-- MODEL_INTRO_START -->
## Related papers introduction

[Harry Markowitz, *Portfolio Selection* (1952)](https://doi.org/10.1111/j.1540-6261.1952.tb01525.x) explains diversification as a portfolio problem: an asset's risk cannot be judged independently of how its returns move with the other holdings. Expected portfolio return is a weighted mean; portfolio variance depends on the full covariance matrix.

The efficient set contains portfolios for which expected return cannot be improved without accepting more variance, or variance reduced without giving up expected return. An investor selects a tradeoff according to preferences and constraints. Holding many positively correlated assets need not provide much diversification.

The framework assumes the relevant return means and covariances are supplied. In practice, estimates can be unstable and constraints can materially change the answer. A solved optimization is therefore a set of weights under assumptions, not evidence of future outperformance. The original article was reviewed. Rolling calibration, rebalance schedules, costs and the dataset used here belong to the demo, not to the static 1952 formulation.

This comparison also includes [Corvalán’s near-efficient diversification framework (2005)](https://www.bcentral.cl/contenido/-/details/documento-de-trabajo-n-336) and [Lai, Xing and Chen’s estimation-risk framework (2011)](https://doi.org/10.1214/10-AOAS422). The first permits diversification within a tolerance of a risk–return target; the second accounts for uncertain estimated inputs through predictive/resampling methods. Equal-weight and simplified-input baselines help distinguish the effects of estimation, optimization and post-processing. A common historical interval does not make the algorithms’ objectives identical.

### How this demo connects to the idea

Compares allocation methods on selected historical/local data. A common estimation window and asset ordering are required for a fair comparison. Several alternative dataset branches are embedded in main; results depend on the branch and its data coverage.
<!-- MODEL_INTRO_END -->

## What this example teaches

Compares the different asset allocation algorithms. Prices are from
historical data.

**Using this example.**
Compares allocation algorithms on historical price data. Some branches reference local China
datasets and an absolute Windows Compustat path; choose the intended branch and configure
those inputs before running. Consistent asset ordering and common estimation periods are
essential to the comparison.

**Model and publication.**
Related theory and the scope of this example are distinguished below.

**Implementation in this tutorial.**
Compares allocation methods on selected historical/local data. A common estimation window and
asset ordering are required for a fair comparison. Several alternative dataset branches are
embedded in main; results depend on the branch and its data coverage.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:54 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 7.27 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text

09:12:34.932 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation,12 - Running algorithm 'equal' (window=P6M, rebalance=P6M)...
09:12:35.004 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config.default.xml
09:12:35.005 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config/config.default.xml
09:12:35.006 [main] INFO  t.n.algoquant.util.config.AQConfig,209 - loading config file: file:/home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/config/config.default.xml


09:12:35.205 [main] INFO  t.n.algoquant.util.config.AQConfig,95 - current directory: /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work
09:12:35.205 [main] INFO  t.n.algoquant.util.config.AQConfig,169 - current config:
09:12:35.223 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - nm.license: /home/runner/work/algoquant-examples/algoquant-examples/license/nm.lic
09:12:35.224 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_FOLDER: ./test-data
09:12:35.224 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_GAINCAPITAL: ${DATA_FOLDER}/processed/gaincapital/extracted-from-raw-arrange-by-dates
09:12:35.225 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_BLOOMBERG: ${DATA_FOLDER}/processed/bloomberg
09:12:35.225 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_YAHOO: ${DATA_FOLDER}/yahoo
09:12:35.225 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_SGX: ${DATA_FOLDER}/raw/sgx
09:12:35.228 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_HOLIDAYS: ./log/holidays
09:12:35.229 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_COMPUSTAT_HK: ${DATA_FOLDER}/[database configuration redacted]/hk
09:12:35.229 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_OUTPUT_FOLDER: ./log/
09:12:35.230 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_PLOT_WIDTH: 800
09:12:35.230 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_PLOT_HEIGHT: 600
09:12:36.386 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for ^IRX from the Internet from 2016-06-29T00:00 to 2018-08-04T16:00
09:12:36.502 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for ^GSPC from the Internet from 2015-06-01T00:00 to 2019-01-15T16:00
09:12:36.722 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2016-07-29T00:00
09:12:36.725 [main] INFO  t.n.a.m.s.r.RebalancePortfolioTechnical,153 - dropped products with no data (13): [low_risk_1(CNY), low_risk_2(CNY), low_risk_3(CNY), low_risk_4(CNY), low_risk_5(CNY), risk_1(CNY), risk_2(CNY), risk_3(CNY), risk_4(CNY), risk_5(CNY), risk_6(CNY), risk_7(CNY), risk_8(CNY)]
09:12:36.735 [main] WARN  t.n.a.m.s.r.RebalancePortfolio,194 - failed to compute new positions: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
	at tech.nmfin.algoquant.data.cache.util.Cache2ReturnsMatrix.s(bkb:15)
	at tech.nmfin.algoquant.data.cache.util.Cache2ReturnsMatrix.<init>(bkb:191)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolioTechnical.s(r:340)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolioTechnical.getPositions(r:196)
... excerpt shortened; complete stdout is in the release archive ...
	at tech.nmfin.portfoliooptimization.lai2010.Lai2010NPEBModel.optimalWeights(gj:13)
	at tech.nmfin.portfoliooptimization.Lai2010OptimizationAlgorithm.getOptimalWeights(ri:51)
	at tech.nmfin.algoquant.model.portfoliooptimization.corvalan2005.Corvalan2005Diversifier.getOptimalWeights(yb:58)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolioTechnical.getPositions(r:19)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolio.s(z:196)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolio.onEvent(z:11)
	at tech.nmfin.algoquant.execution.component.simulator.message.handler.ChannelMessageHandlerFactories$1$1.handle(hmb:200)
	at tech.nmfin.algoquant.execution.component.simulator.message.dispatcher.SimpleChannelMessageDispatcher.dispatch(pfb:187)
	at tech.nmfin.algoquant.execution.component.simulator.StrategyComponent.dispatch(ybb:150)
	at dev.nm.nmutils.circuit.controller.SingleThreadedController.run(uwb:137)
	at tech.nmfin.algoquant.execution.component.simulator.SimpleSimulator.run(ujb:132)
	at tech.nmfin.algoquant.execution.simulation.template.SimTemplateUtils.run(kq:48)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.PortfolioOptimizationSimulation.run(ym:767)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.s(ne:437)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.s(ne:163)
	at java.util.LinkedHashMap$LinkedEntrySet.forEach(LinkedHashMap.java:671)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.run(ne:193)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.lambda$run$1(PortfolioOptimComparisons2Demo.java:230)
	at java.lang.Iterable.forEach(Iterable.java:75)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.run(PortfolioOptimComparisons2Demo.java:135)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.demo_csv_0000(PortfolioOptimComparisons2Demo.java:276)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.demo_csv_0010(PortfolioOptimComparisons2Demo.java:286)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.main(PortfolioOptimComparisons2Demo.java:436)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at ModelDemoRunner.main(ModelDemoRunner.java:38)
09:12:39.455 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2018-07-29T00:00
09:12:39.457 [main] WARN  t.n.a.m.s.r.RebalancePortfolio,194 - failed to compute new positions: lag (1) must be < length of the time series (1)
java.lang.IllegalArgumentException: lag (1) must be < length of the time series (1)
	at dev.nm.misc.ArgumentAssertion.assertTrue(meb:430)
	at dev.nm.stat.timeseries.linear.univariate.sample.SampleAutoCovariance.evaluate(dz:50)
	at dev.nm.stat.timeseries.linear.univariate.sample.SampleAutoCorrelation.evaluate(er:63)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009$1.forLagOrder(ss:43)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009ForObject.getOptimalLag(xd:437)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009ForObject.getOptimalBlockLength(xd:305)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009ForObject.<init>(xd:190)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009ForObject.<init>(xd:204)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009.<init>(ss:212)
	at dev.nm.stat.random.sampler.resampler.bootstrap.block.PattonPolitisWhite2009.<init>(ss:228)
	at dev.nm.stat.random.sampler.resampler.multivariate.GroupResampler.<init>(qp:27)
	at tech.nmfin.portfoliooptimization.lai2010.ceta.npeb.resampler.GroupResamplerFactory$1.<init>(zf:168)
	at tech.nmfin.portfoliooptimization.lai2010.ceta.npeb.resampler.GroupResamplerFactory.newResampler(zf:185)
	at tech.nmfin.portfoliooptimization.lai2010.ceta.npeb.NPEBPortfolioMomentsEstimator.<init>(vj:12)
	at tech.nmfin.portfoliooptimization.lai2010.Lai2010NPEBModel.optimalWeights(gj:13)
	at tech.nmfin.portfoliooptimization.Lai2010OptimizationAlgorithm.getOptimalWeights(ri:51)
	at tech.nmfin.algoquant.model.portfoliooptimization.corvalan2005.Corvalan2005Diversifier.getOptimalWeights(yb:58)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolioTechnical.getPositions(r:19)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolio.s(z:196)
	at tech.nmfin.algoquant.model.strategy.rebalance.RebalancePortfolio.onEvent(z:11)
	at tech.nmfin.algoquant.execution.component.simulator.message.handler.ChannelMessageHandlerFactories$1$1.handle(hmb:200)
	at tech.nmfin.algoquant.execution.component.simulator.message.dispatcher.SimpleChannelMessageDispatcher.dispatch(pfb:187)
	at tech.nmfin.algoquant.execution.component.simulator.StrategyComponent.dispatch(ybb:150)
	at dev.nm.nmutils.circuit.controller.SingleThreadedController.run(uwb:137)
	at tech.nmfin.algoquant.execution.component.simulator.SimpleSimulator.run(ujb:132)
	at tech.nmfin.algoquant.execution.simulation.template.SimTemplateUtils.run(kq:48)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.PortfolioOptimizationSimulation.run(ym:767)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.s(ne:437)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.s(ne:163)
	at java.util.LinkedHashMap$LinkedEntrySet.forEach(LinkedHashMap.java:671)
	at tech.nmfin.algoquant.model.portfoliooptimization.simulation.OptimizationAlgorithmComparisonSimulation.run(ne:193)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.lambda$run$1(PortfolioOptimComparisons2Demo.java:230)
	at java.lang.Iterable.forEach(Iterable.java:75)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.run(PortfolioOptimComparisons2Demo.java:135)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.demo_csv_0000(PortfolioOptimComparisons2Demo.java:276)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.demo_csv_0010(PortfolioOptimComparisons2Demo.java:286)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimComparisons2Demo.main(PortfolioOptimComparisons2Demo.java:436)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at ModelDemoRunner.main(ModelDemoRunner.java:38)
09:12:39.571 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation,179 - Finished algorithm 'lai2010-corvalan' (window=P6M, rebalance=P6M)
09:12:40.766 [main] INFO  t.n.a.e.r.SimulationResultsExporter,766 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv...
09:12:40.791 [main] INFO  t.n.a.e.r.SimulationResultsExporter,766 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv...
09:12:40.796 [main] INFO  t.n.a.e.r.SimulationResultsExporter,766 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv...
09:12:40.802 [main] INFO  t.n.a.e.r.ValueHistoriesExporter,64 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv...
09:12:40.808 [main] INFO  t.n.a.e.r.ValueHistoriesExporter,64 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.actual.weights.csv...
09:12:40.812 [main] INFO  t.n.a.e.r.ValueHistoriesExporter,64 - Saving to /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimComparisons2Demo/work/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.profit.csv...
```

**Execution caveat:** Main returned, but the log contains exceptions, failed operations or undefined values. This records process completion only; inspect the diagnostic below before treating any output as a valid backtest.

## Diagnostic and prerequisites

```text
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: lag (1) must be < length of the time series (1)
java.lang.IllegalArgumentException: lag (1) must be < length of the time series (1)
java.lang.IllegalArgumentException: lag (1) must be < length of the time series (1)
java.lang.IllegalArgumentException: lag (1) must be < length of the time series (1)
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: The ending index must not be smaller than the beginning index!
java.lang.IllegalArgumentException: The ending index must not be smaller than the beginning index!
java.lang.IllegalArgumentException: The ending index must not be smaller than the beginning index!
java.lang.IllegalArgumentException: The ending index must not be smaller than the beginning index!
java.lang.IllegalArgumentException: input caches become empty after filtering
java.lang.IllegalArgumentException: The ending index must not be smaller than the beginning index!
```

## Charts from this run

![Chart 1](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-01.png)

![Chart 2](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-02.png)

![Chart 3](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-03.png)

![Chart 4](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-04.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=equal

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.actual.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-01.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 5](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-05.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=markowitz-corvalan

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.actual.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-02.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 6](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-06.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=equal

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-03.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 7](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-07.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=plugin-markowitz

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-04.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 8](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-08.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=sample-mean-equal-cor

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-05.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 9](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-09.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=equal-mean-shrank-cov

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-06.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 10](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-10.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=sample-mean-shrank-cov/markowitz

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-07.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 11](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-11.png)

### weights allocation — rebalance=P6M, window=P6M, riskAverse=10000.0, shrinkage=0.5, algorithm=markowitz-corvalan

Asset order follows CSV columns; each panel is one rebalance observation.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-08.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 12](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-12.png)

### Recorded executions/trades — part 1

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-09.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 13](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-13.png)

### Recorded executions/trades — part 2

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-10.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 14](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-14.png)

### Recorded executions/trades — part 3

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-11.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 15](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-15.png)

### Recorded executions/trades — part 4

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-12.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 16](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-16.png)

### Recorded executions/trades — part 5

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-13.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 17](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-17.png)

### CSV performance statistics (panel set 1)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-14.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 18](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-18.png)

### CSV performance statistics (panel set 2)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-15.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 19](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-19.png)

### CSV performance statistics (panel set 3)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-16.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 20](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-20.png)

### CSV performance statistics (panel set 4)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-17.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 21](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-21.png)

### CSV performance statistics (panel set 5)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-18.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 22](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-22.png)

### CSV performance statistics (panel set 6)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-19.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 23](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-23.png)

### Reported P/L history — part 1

Source dates and raw P/L values are preserved; this is not reconstructed NAV or percentage return.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.profit.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-20.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 24](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-24.png)

### Reported P/L history — part 2

Source dates and raw P/L values are preserved; this is not reconstructed NAV or percentage return.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.profit.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-21.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 25](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-25.png)

### Recorded executions/trades — part 1

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-22.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 26](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-26.png)

### Recorded executions/trades — part 2

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-23.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 27](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-27.png)

### Recorded executions/trades — part 3

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-24.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 28](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-28.png)

### Recorded executions/trades — part 4

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-25.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 29](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-29.png)

### Recorded executions/trades — part 5

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-derived-26.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 30](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo-chart-30.png)

## Downloadable evidence

[Download PortfolioOptimComparisons2Demo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/PortfolioOptimComparisons2Demo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 74498 |
| `files/charts/chart-02.png` | 91207 |
| `files/log/20261018091234/Portfolio Optimization Algorithms (P6M,P6M,10000.00,0.50) monthly returns.png` | 88753 |
| `files/log/20261018091234/Portfolio Optimization Algorithms (P6M,P6M,10000.00,0.50).png` | 73737 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.actual.weights.csv` | 3706 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.computed.weights.csv` | 3708 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.executions.csv` | 4974 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.measures.csv` | 38958 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.profit.csv` | 65723 |
| `files/log/PortfolioOptimComparisons2Demo.2026.10.18,09.12.40.trades.csv` | 5724 |
| `files/derived-charts/charts.json` | 15519 |
| `files/derived-charts/derived-01.csv` | 2600 |
| `files/derived-charts/derived-01.png` | 106723 |
| `files/derived-charts/derived-02.csv` | 1770 |
| `files/derived-charts/derived-02.png` | 106853 |
| `files/derived-charts/derived-03.csv` | 2602 |
| `files/derived-charts/derived-03.png` | 106723 |
| `files/derived-charts/derived-04.csv` | 1770 |
| `files/derived-charts/derived-04.png` | 109211 |
| `files/derived-charts/derived-05.csv` | 1770 |
| `files/derived-charts/derived-05.png` | 108809 |
| `files/derived-charts/derived-06.csv` | 1770 |
| `files/derived-charts/derived-06.png` | 109063 |
| `files/derived-charts/derived-07.csv` | 1770 |
| `files/derived-charts/derived-07.png` | 108988 |
| `files/derived-charts/derived-08.csv` | 1770 |
| `files/derived-charts/derived-08.png` | 106853 |
| `files/derived-charts/derived-09.csv` | 1808 |
| `files/derived-charts/derived-09.png` | 180893 |
| `files/derived-charts/derived-10.csv` | 1327 |
| `files/derived-charts/derived-10.png` | 177969 |
| `files/derived-charts/derived-11.csv` | 1263 |
| `files/derived-charts/derived-11.png` | 179162 |
| `files/derived-charts/derived-12.csv` | 1240 |
| `files/derived-charts/derived-12.png` | 178455 |
| `files/derived-charts/derived-13.csv` | 414 |
| `files/derived-charts/derived-13.png` | 80434 |
| `files/derived-charts/derived-14.csv` | 4051 |
| `files/derived-charts/derived-14.png` | 131454 |
| `files/derived-charts/derived-15.csv` | 4625 |
| `files/derived-charts/derived-15.png` | 145376 |
| `files/derived-charts/derived-16.csv` | 4718 |
| `files/derived-charts/derived-16.png` | 145741 |
| `files/derived-charts/derived-17.csv` | 4282 |
| `files/derived-charts/derived-17.png` | 153777 |
| `files/derived-charts/derived-18.csv` | 4331 |
| `files/derived-charts/derived-18.png` | 150285 |
| `files/derived-charts/derived-19.csv` | 2024 |
| `files/derived-charts/derived-19.png` | 106112 |
| `files/derived-charts/derived-20.csv` | 52810 |
| `files/derived-charts/derived-20.png` | 192018 |
| `files/derived-charts/derived-21.csv` | 30411 |
| `files/derived-charts/derived-21.png` | 122386 |
| `files/derived-charts/derived-22.csv` | 1411 |
| `files/derived-charts/derived-22.png` | 189783 |
| `files/derived-charts/derived-23.csv` | 1068 |
| `files/derived-charts/derived-23.png` | 182067 |
| `files/derived-charts/derived-24.csv` | 1017 |
| `files/derived-charts/derived-24.png` | 181488 |
| `files/derived-charts/derived-25.csv` | 1020 |
| `files/derived-charts/derived-25.png` | 180522 |
| `files/derived-charts/derived-26.csv` | 355 |
| `files/derived-charts/derived-26.png` | 85937 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
