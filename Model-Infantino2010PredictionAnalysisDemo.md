# Infantino2010PredictionAnalysisDemo — quantitative model reference

<!-- PAGE_CATEGORY_START -->
[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Quantitative model references](https://github.com/nmltd/algoquant-examples/wiki/Quantitative-models) · [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)

This quantitative model reference is provided for study, further research and application within the AlgoQuant framework. Read the research idea and implementation choices separately from the execution record.
<!-- PAGE_CATEGORY_END -->

[All examples and documentation](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010PredictionAnalysisDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010PredictionAnalysisDemo.html)

<!-- MODEL_INTRO_START -->
## Paper introduction

[Leandro R. Infantino and Savion Itzhaki, *Developing high-frequency equities trading models* (MIT MBA thesis, 2010)](https://dspace.mit.edu/handle/1721.1/59122) asks whether common movements across equities can help forecast short-horizon returns. The thesis studies liquid US equities at intraday frequencies, roughly seconds to minutes; it is not a daily moving-average crossover model.

The model uses principal component analysis (PCA) to summarize correlated stock returns with a smaller set of common factors. Regressions relate accumulated past component returns to future accumulated stock returns. This accounts for different stock exposures rather than assuming every stock should follow the same market-average return. The thesis also discusses deciding between mean-reverting and trending behavior.

The useful distinction is between finding common factors, fitting a forecast, and turning that forecast into positions. Evidence of a fitted relationship alone does not establish executable profits after costs. This repository adapts the idea to daily Yahoo data; its observation horizons, universe, sizing and regime settings must be read separately from the thesis. See thesis Sections 2.2–2.4 for the model. The original model sections were reviewed.

### How this demo connects to the idea

DynamicInfantino2010PCA receives T=500, k=2 and H=120 by default; N follows setupStocks(). MovingWindowOfReturns creates realized log-return comparisons and Covariance accumulates prediction/realization diagnostics. The CSV is a forecast-diagnostic output, not simulated account NAV. Overlapping H-period observations can be serially dependent; correlation alone does not establish tradable performance.
<!-- MODEL_INTRO_END -->

## What this example teaches

Analyzes the correlation between predicted returns and realized returns to
check if the prediction algorithm has any prediction power.

**Using this example.**
Compares predicted and realized returns for the Infantino model and writes correlation
analysis to log/pca-corr.csv.zip. This is forecast analysis rather than a funded portfolio
simulation; a prediction correlation is not an account return.

**Model and publication.**
PCA supplies a low-dimensional systematic-return representation for an accumulated-return
regression. This example studies the forecasts on daily data, unlike the thesis’s intraday
experiment.

**Implementation in this tutorial.**
DynamicInfantino2010PCA receives T=500, k=2 and H=120 by default; N follows setupStocks().
MovingWindowOfReturns creates realized log-return comparisons and Covariance accumulates
prediction/realization diagnostics. The CSV is a forecast-diagnostic output, not simulated
account NAV. Overlapping H-period observations can be serially dependent; correlation alone
does not establish tradable performance.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | failed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:54 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 1 |
| Elapsed seconds | 4.25 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The demo raised an exception or did not return normally. This is not a verified numerical result.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.infantino2010.Infantino2010PredictionAnalysisDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

**This is an incomplete or blocked run. Output below is diagnostic or partial, not a verified strategy result.**

```text

java.lang.RuntimeException: stock not found in SP500: BWA
	at tech.nmfin.algoquant.execution.datatype.product.stock.usa.SP500.stock(tu:229)
	at tech.nmfin.algoquant.demo.model.infantino2010.TestData.sp500(TestData.java:179)
	at tech.nmfin.algoquant.demo.model.infantino2010.TestData.access$100(TestData.java:57)
	at tech.nmfin.algoquant.demo.model.infantino2010.TestData$1.stocks(TestData.java:69)
	at tech.nmfin.algoquant.demo.model.infantino2010.TestData$5.stocks(TestData.java:157)
	at tech.nmfin.algoquant.demo.model.infantino2010.Infantino2010PredictionAnalysisDemo.setupStocks(Infantino2010PredictionAnalysisDemo.java:98)
	at tech.nmfin.algoquant.demo.model.infantino2010.Infantino2010PredictionAnalysisDemo.main(Infantino2010PredictionAnalysisDemo.java:90)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at ModelDemoRunner.main(ModelDemoRunner.java:38)
```

## Diagnostic and prerequisites

```text
DEMO_RUNNER_FAILURE java.lang.RuntimeException
java.lang.RuntimeException: stock not found in SP500: BWA
```

## Downloadable evidence

[Download Infantino2010PredictionAnalysisDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/Infantino2010PredictionAnalysisDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/derived-charts/charts.json` | 3 |

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
