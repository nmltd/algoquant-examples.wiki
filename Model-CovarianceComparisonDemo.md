# CovarianceComparisonDemo — AlgoQuant usage tutorial

<!-- PAGE_CATEGORY_START -->
[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Tutorials](https://github.com/nmltd/algoquant-examples/wiki/Tutorials) · [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)

**These examples are tutorials that teach how to use AlgoQuant. Their numerical results are incidental and irrelevant to their teaching purpose.** Use them to learn API calls, simulation setup, data flow and reporting. The technical examples use synthetic quick-mode data. Read a result here as an illustration of a library call, not as investment evidence.
<!-- PAGE_CATEGORY_END -->

[All examples and documentation](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.html)

<!-- MODEL_INTRO_START -->
## Related papers introduction

[Olivier Ledoit and Michael Wolf, *A well-conditioned estimator for large-dimensional covariance matrices* (2004)](https://doi.org/10.1016/S0047-259X(03)00096-4) addresses noisy sample covariance estimates, especially when the number of assets is large relative to the observations. Shrinkage combines sample information with a more structured target to reduce estimation error and improve conditioning.

Their later [*Nonlinear shrinkage estimation of large-dimensional covariance matrices* (2012)](https://doi.org/10.1214/12-AOS989) adjusts sample eigenvalues nonlinearly rather than applying one common linear shrinkage rule. These are covariance-estimation methods; a better matrix estimate does not, on its own, specify a trading strategy.

This page provides conceptual background from the original publication abstracts. The demo compares sample covariance with the library's `LedoitWolf2004` and `LedoitWolf2016` implementations. The latter class name alone does not establish which version or numerical procedure exactly matches either reference. Read the invoked API and convergence diagnostics; this run's eigensolver failure prevents a completed comparison.

### How this demo connects to the idea

This example compares estimators; it does not define a stand-alone trading model. Covariance summarizes joint variability of returns, so data frequency, demeaning, sample size and asset ordering affect the optimizer input. Inspect each estimator invoked before interpreting a numerical difference.
<!-- MODEL_INTRO_END -->

## What this example teaches

**Using this example.**
Compares covariance calculations for the data assembled in main. Keep the observations-by-
assets orientation consistent across estimators; covariance estimates are inputs to
portfolio optimization, not strategy performance measures.

**Model and publication.**
Related theory and the scope of this example are distinguished below.

**Implementation in this tutorial.**
This example compares estimators; it does not define a stand-alone trading model. Covariance
summarizes joint variability of returns, so data frequency, demeaning, sample size and asset
ordering affect the optimizer input. Inspect each estimator invoked before interpreting a
numerical difference.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | failed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:54 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 1 |
| Elapsed seconds | 1.54 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The demo raised an exception or did not return normally. This is not a verified numerical result.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.CovarianceComparisonDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

**This is an incomplete or blocked run. Output below is diagnostic or partial, not a verified strategy result.**

```text

java.lang.RuntimeException: error in estimatedPopulationEigenvalues: java.lang.RuntimeException: eigenvalue failed to converge, the maximum number of iterations (2) is reached
	at dev.nm.stat.covariance.nlshrink.TauEstimator.estimatedPopulationEigenvalues(qgb:72)
	at dev.nm.stat.covariance.nlshrink.LedoitWolf2016$Result.<init>(mkb:166)
	at dev.nm.stat.covariance.nlshrink.LedoitWolf2016$Result.<init>(mkb:79)
	at dev.nm.stat.covariance.nlshrink.LedoitWolf2016.estimate(mkb:220)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.CovarianceComparisonDemo.compare(CovarianceComparisonDemo.java:131)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.CovarianceComparisonDemo.run(CovarianceComparisonDemo.java:87)
	at tech.nmfin.algoquant.demo.model.portfoliooptimization.CovarianceComparisonDemo.main(CovarianceComparisonDemo.java:77)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at ModelDemoRunner.main(ModelDemoRunner.java:38)
```

## Diagnostic and prerequisites

```text
DEMO_RUNNER_FAILURE java.lang.RuntimeException
java.lang.RuntimeException: error in estimatedPopulationEigenvalues: java.lang.RuntimeException: eigenvalue failed to converge, the maximum number of iterations (2) is reached
```

## Downloadable evidence

[Download CovarianceComparisonDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorial-charts-run-39114360151/CovarianceComparisonDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/derived-charts/charts.json` | 3 |

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
