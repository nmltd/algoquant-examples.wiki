# CoinBacktestDemo — AlgoQuant usage tutorial

<!-- PAGE_CATEGORY_START -->
[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Tutorials](https://github.com/nmltd/algoquant-examples/wiki/Tutorials) · [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)

**These examples are tutorials that teach how to use AlgoQuant. Their numerical results are incidental and irrelevant to their teaching purpose.** Use them to learn API calls, simulation setup, data flow and reporting. The technical examples use synthetic quick-mode data. Read a result here as an illustration of a library call, not as investment evidence.
<!-- PAGE_CATEGORY_END -->

[Tutorials and quantitative model references](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/f497645628296f441e1e254127a7547d15106bbc/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/coin/CoinBacktestDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/coin/CoinBacktestDemo.html)

<!-- MODEL_INTRO_START -->
## Paper introduction

[Harry Markowitz, *Portfolio Selection* (1952)](https://doi.org/10.1111/j.1540-6261.1952.tb01525.x) explains diversification as a portfolio problem: an asset's risk cannot be judged independently of how its returns move with the other holdings. Expected portfolio return is a weighted mean; portfolio variance depends on the full covariance matrix.

The efficient set contains portfolios for which expected return cannot be improved without accepting more variance, or variance reduced without giving up expected return. An investor selects a tradeoff according to preferences and constraints. Holding many positively correlated assets need not provide much diversification.

The framework assumes the relevant return means and covariances are supplied. In practice, estimates can be unstable and constraints can materially change the answer. A solved optimization is therefore a set of weights under assumptions, not evidence of future outperformance. The original article was reviewed. Rolling calibration, rebalance schedules, costs and the dataset used here belong to the demo, not to the static 1952 formulation.

### How this demo connects to the idea

Reuses asset-allocation algorithms on a historical crypto dataset; a crypto universe and rebalancing experiment are not a reproduction of Markowitz’s original illustrations. Inspect listing dates, missing observations and constituent selection before interpreting optimizer comparisons.
<!-- MODEL_INTRO_END -->

## What this example teaches

Compares the different asset allocation algorithms.

**Using this example.**
Loads the local crypto-markets CSV ZIP through JesseventCoinDataUtils and compares
allocation algorithms. The dataset path is test-data/coin/crypto-markets.csv.zip; its
historical coverage and constituent selection constrain the comparison.

**Model and publication.**
Related theory and the scope of this example are distinguished below.

**Implementation in this tutorial.**
Reuses asset-allocation algorithms on a historical crypto dataset; a crypto universe and
rebalancing experiment are not a reproduction of Markowitz’s original illustrations. Inspect
listing dates, missing observations and constituent selection before interpreting optimizer
comparisons.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | [39122217560](https://github.com/nmltd/algoquant/actions/runs/39122217560) |
| UTC publication | 2026-10-18 11:43 UTC |
| Source commit | f497645628296f441e1e254127a7547d15106bbc |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 67.4 |
| Time limit seconds | 1800 |
| Maximum Java heap | 6g |
| AlgoQuant source commit | `aba178deb0e78dc72184546a1e0934c3abce74a1` |
| NM Dev source commit | `04c12d1640fb700f52a2f7dc5cadf560040490e6` |
| Combined runtime SHA-256 | `c1199a1c204cc4ffdf937b756bceacaf30bb64f35a844770490fea268742379b` |

The original main returned successfully without a detected calculation error. Read its assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.coin.CoinBacktestDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
11:14:32.124 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.150 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-02T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.170 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-03T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.187 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-04T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.203 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-05T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.217 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-06T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.231 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-07T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.245 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-08T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.259 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-09T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.273 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-10T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.286 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-11T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.299 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-12T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.310 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-13T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.322 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-14T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.335 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-15T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.348 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-16T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.361 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-17T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.372 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-18T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.382 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-19T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.392 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-20T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.402 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-21T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.414 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-22T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.428 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-23T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.439 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-24T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.449 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-25T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.459 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-26T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.471 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-27T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.481 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-28T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.491 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-29T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:14:32.502 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-30T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
... excerpt shortened; complete stdout is in the release archive ...
11:15:24.062 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:24.063 [main] INFO  t.n.a.m.s.rebalance.RebalancePortfolioTechnical - products with not enough data (2): [CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:24.315 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'equal' (window=P12M, rebalance=P9M)
11:15:24.629 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'bitcoin-only' (window=P3M, rebalance=P12M)...
11:15:24.629 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^IRX from the Internet from 2014-12-01T00:00 to 2018-01-31T16:00
11:15:24.658 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the Internet from 2014-09-01T00:00 to 2019-01-15T16:00
11:15:24.740 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2015-01-01T00:00
11:15:24.755 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:24.770 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:24.790 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:24.801 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:24.825 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:24.842 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:24.870 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:25.092 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'bitcoin-only' (window=P3M, rebalance=P12M)
11:15:25.092 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'equal' (window=P3M, rebalance=P12M)...
11:15:25.092 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the 
... excerpt shortened ...
ng weights for rebalancing point at 2015-01-01T00:00
11:15:25.136 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:25.148 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:25.167 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:25.178 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:25.202 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:25.218 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:25.247 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:25.465 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'equal' (window=P3M, rebalance=P12M)
11:15:25.742 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'bitcoin-only' (window=P6M, rebalance=P12M)...
11:15:25.742 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^IRX from the Internet from 2014-12-01T00:00 to 2018-01-31T16:00
11:15:25.780 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the Internet from 2014-06-01T00:00 to 2019-01-15T16:00
11:15:25.810 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2015-01-01T00:00
11:15:25.824 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:25.836 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:25.855 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:25.867 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:25.891 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:25.907 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:25.936 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:25.936 [main] INFO  t.n.a.m.s.rebalance.RebalancePortfolioTechnical - products with not enough data (2): [CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:26.228 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'bitcoin-only' (window=P6M, rebalance=P12M)
11:15:26.228 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'equal' (window=P6M, rebalance=P12M)...
11:15:26.228 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the Internet from 2014-06-01T00:00 to 2019-01-15T16:00
11:15:26.260 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2015-01-01T00:00
11:15:26.275 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:26.287 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:26.306 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:26.318 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:26.341 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:26.357 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:26.385 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:26.386 [main] INFO  t.n.a.m.s.rebalance.RebalancePortfolioTechnical - products with not enough data (2): [CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:26.618 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'equal' (window=P6M, rebalance=P12M)
11:15:26.884 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'bitcoin-only' (window=P12M, rebalance=P12M)...
11:15:26.884 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^IRX from the Internet from 2014-12-01T00:00 to 2018-01-31T16:00
11:15:26.922 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the Internet from 2013-12-01T00:00 to 2019-01-15T16:00
11:15:26.954 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2015-01-01T00:00
11:15:26.968 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:26.980 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:26.999 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:27.010 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:27.034 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:27.050 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:27.079 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:27.079 [main] INFO  t.n.a.m.s.rebalance.RebalancePortfolioTechnical - products with not enough data (2): [CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:27.328 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'bitcoin-only' (window=P12M, rebalance=P12M)
11:15:27.329 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Running algorithm 'equal' (window=P12M, rebalance=P12M)...
11:15:27.329 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory - reading Yahoo! data for ^GSPC from the Internet from 2013-12-01T00:00 to 2019-01-15T16:00
11:15:27.360 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2015-01-01T00:00
11:15:27.375 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2015-01-01T00:00 (size = 2): [CoinProduct[BTC/USD], CoinProduct[XRP/USD]]
11:15:27.386 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2016-01-01T00:00
11:15:27.405 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2016-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:27.417 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2017-01-01T00:00
11:15:27.441 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2017-01-01T00:00 (size = 1): [CoinProduct[BTC/USD]]
11:15:27.457 [main] INFO  t.n.a.m.strategy.rebalance.RebalancePortfolio - Calculating weights for rebalancing point at 2018-01-01T00:00
11:15:27.486 [main] INFO  t.n.a.data.historicaldata.coin.CoinDataProvider - filtered coin products at 2018-01-01T00:00 (size = 5): [CoinProduct[BTC/USD], CoinProduct[ETH/USD], CoinProduct[XRP/USD], CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:27.487 [main] INFO  t.n.a.m.s.rebalance.RebalancePortfolioTechnical - products with not enough data (2): [CoinProduct[BCH/USD], CoinProduct[ADA/USD]]
11:15:27.767 [main] INFO  t.n.a.m.p.s.OptimizationAlgorithmComparisonSimulation - Finished algorithm 'equal' (window=P12M, rebalance=P12M)
11:15:28.047 [main] INFO  t.n.a.execution.report.SimulationResultsExporter - Saving to /home/runner/work/algoquant/algoquant/target/model-results/CoinBacktestDemo/work/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv...
11:15:28.156 [main] INFO  t.n.a.execution.report.SimulationResultsExporter - Saving to /home/runner/work/algoquant/algoquant/target/model-results/CoinBacktestDemo/work/log/CoinBacktestDemo.2026.10.18,11.15.28.executions.csv...
11:15:28.162 [main] INFO  t.n.a.execution.report.SimulationResultsExporter - Saving to /home/runner/work/algoquant/algoquant/target/model-results/CoinBacktestDemo/work/log/CoinBacktestDemo.2026.10.18,11.15.28.trades.csv...
11:15:28.172 [main] INFO  t.n.a.execution.report.ValueHistoriesExporter - Saving to /home/runner/work/algoquant/algoquant/target/model-results/CoinBacktestDemo/work/log/CoinBacktestDemo.2026.10.18,11.15.28.weights.csv.zip...
```

## Charts from this run

![Chart 1](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-01.png)

![Chart 2](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-02.png)

![Chart 3](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-03.png)

![Chart 4](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-04.png)

![Chart 5](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-05.png)

![Chart 6](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-06.png)

![Chart 7](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-07.png)

![Chart 8](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-08.png)

![Chart 9](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-09.png)

![Chart 10](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-10.png)

![Chart 11](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-11.png)

![Chart 12](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-12.png)

![Chart 13](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-13.png)

![Chart 14](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-14.png)

![Chart 15](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-15.png)

![Chart 16](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-16.png)

![Chart 17](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-17.png)

![Chart 18](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-18.png)

![Chart 19](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-19.png)

![Chart 20](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-20.png)

![Chart 21](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-21.png)

![Chart 22](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-22.png)

![Chart 23](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-23.png)

![Chart 24](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-24.png)

![Chart 25](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-25.png)

![Chart 26](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-26.png)

![Chart 27](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-27.png)

![Chart 28](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-28.png)

![Chart 29](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-29.png)

![Chart 30](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-30.png)

![Chart 31](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-31.png)

![Chart 32](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-32.png)

![Chart 33](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-33.png)

![Chart 34](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-34.png)

![Chart 35](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-35.png)

![Chart 36](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-36.png)

![Chart 37](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-37.png)

![Chart 38](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-38.png)

![Chart 39](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-39.png)

![Chart 40](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-40.png)

![Chart 41](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-41.png)

![Chart 42](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-42.png)

![Chart 43](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-43.png)

![Chart 44](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-44.png)

![Chart 45](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-45.png)

![Chart 46](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-46.png)

![Chart 47](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-47.png)

![Chart 48](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-48.png)

![Chart 49](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-49.png)

![Chart 50](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-50.png)

![Chart 51](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-51.png)

![Chart 52](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-52.png)

![Chart 53](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-53.png)

![Chart 54](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-54.png)

![Chart 55](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-55.png)

![Chart 56](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-56.png)

![Chart 57](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-57.png)

![Chart 58](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-58.png)

![Chart 59](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-59.png)

![Chart 60](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-60.png)

### Recorded executions/trades — part 1

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-01.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 61](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-61.png)

### Recorded executions/trades — part 2

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.executions.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-02.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 62](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-62.png)

### CSV performance statistics (panel set 1)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-03.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 63](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-63.png)

### CSV performance statistics (panel set 2)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-04.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 64](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-64.png)

### CSV performance statistics (panel set 3)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-05.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 65](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-65.png)

### CSV performance statistics (panel set 4)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-06.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 66](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-66.png)

### CSV performance statistics (panel set 5)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-07.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 67](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-67.png)

### CSV performance statistics (panel set 6)

One axis per measure; raw units and report definitions retained. Empty Product selects aggregate account rows.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-08.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 68](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-68.png)

### Recorded executions/trades — part 1

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-09.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 69](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-69.png)

### Recorded executions/trades — part 2

Observations are recorded events in file order, not a continuous market-price series; quantities are not signed exposure.

Derived from `files/log/CoinBacktestDemo.2026.10.18,11.15.28.trades.csv` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-derived-10.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 70](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo-chart-70.png)

## Downloadable evidence

[Download CoinBacktestDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/CoinBacktestDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 86823 |
| `files/charts/chart-02.png` | 108258 |
| `files/charts/chart-03.png` | 96806 |
| `files/charts/chart-04.png` | 106122 |
| `files/charts/chart-05.png` | 95957 |
| `files/charts/chart-06.png` | 102288 |
| `files/charts/chart-07.png` | 89573 |
| `files/charts/chart-08.png` | 123144 |
| `files/charts/chart-09.png` | 89204 |
| `files/charts/chart-10.png` | 123071 |
| `files/charts/chart-11.png` | 89958 |
| `files/charts/chart-12.png` | 117909 |
| `files/charts/chart-13.png` | 85479 |
| `files/charts/chart-14.png` | 125176 |
| `files/charts/chart-15.png` | 85303 |
| `files/charts/chart-16.png` | 124579 |
| `files/charts/chart-17.png` | 88026 |
| `files/charts/chart-18.png` | 118710 |
| `files/charts/chart-19.png` | 96475 |
| `files/charts/chart-20.png` | 130169 |
| `files/charts/chart-21.png` | 95904 |
| `files/charts/chart-22.png` | 129991 |
| `files/charts/chart-23.png` | 92073 |
| `files/charts/chart-24.png` | 122618 |
| `files/charts/chart-25.png` | 91997 |
| `files/charts/chart-26.png` | 117491 |
| `files/charts/chart-27.png` | 92055 |
| `files/charts/chart-28.png` | 117776 |
| `files/charts/chart-29.png` | 91847 |
| `files/charts/chart-30.png` | 117576 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P12M) monthly returns.png` | 114886 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P12M).png` | 86106 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P3M) monthly returns.png` | 114764 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P3M).png` | 86261 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P6M) monthly returns.png` | 115083 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P12M,P6M).png` | 86318 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P12M) monthly returns.png` | 100870 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P12M).png` | 90728 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P3M) monthly returns.png` | 106992 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P3M).png` | 81266 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P6M) monthly returns.png` | 104488 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P1M,P6M).png` | 91779 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P12M) monthly returns.png` | 115902 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P12M).png` | 84484 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P3M) monthly returns.png` | 120388 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P3M).png` | 84127 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P6M) monthly returns.png` | 120360 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P3M,P6M).png` | 83932 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P12M) monthly returns.png` | 115468 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P12M).png` | 82693 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P3M) monthly returns.png` | 121054 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P3M).png` | 80208 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P6M) monthly returns.png` | 120440 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P6M,P6M).png` | 80130 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P12M) monthly returns.png` | 122963 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P12M).png` | 86474 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P3M) monthly returns.png` | 130250 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P3M).png` | 91180 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P6M) monthly returns.png` | 130007 |
| `files/log/20261018111455/Portfolio Optimization Algorithms (P9M,P6M).png` | 90925 |
| `files/log/CoinBacktestDemo.2026.10.18,11.15.28.executions.csv` | 38278 |
| `files/log/CoinBacktestDemo.2026.10.18,11.15.28.measures.csv` | 108510 |
| `files/log/CoinBacktestDemo.2026.10.18,11.15.28.trades.csv` | 49617 |
| `files/derived-charts/charts.json` | 5707 |
| `files/derived-charts/derived-01.csv` | 31922 |
| `files/derived-charts/derived-01.png` | 222883 |
| `files/derived-charts/derived-02.csv` | 21348 |
| `files/derived-charts/derived-02.png` | 206053 |
| `files/derived-charts/derived-03.csv` | 9597 |
| `files/derived-charts/derived-03.png` | 187635 |
| `files/derived-charts/derived-04.csv` | 11264 |
| `files/derived-charts/derived-04.png` | 200120 |
| `files/derived-charts/derived-05.csv` | 11523 |
| `files/derived-charts/derived-05.png` | 202536 |
| `files/derived-charts/derived-06.csv` | 10993 |
| `files/derived-charts/derived-06.png` | 196281 |
| `files/derived-charts/derived-07.csv` | 10336 |
| `files/derived-charts/derived-07.png` | 191906 |
| `files/derived-charts/derived-08.csv` | 4773 |
| `files/derived-charts/derived-08.png` | 128339 |
| `files/derived-charts/derived-09.csv` | 39857 |
| `files/derived-charts/derived-09.png` | 248927 |
| `files/derived-charts/derived-10.csv` | 8560 |
| `files/derived-charts/derived-10.png` | 103305 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/b5ff14254bd3f89035d8e96d7499713c1def27f7/docs/model-literature.md).
