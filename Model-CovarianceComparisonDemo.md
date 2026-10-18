# CovarianceComparisonDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.html)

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
| UTC publication | 2026-10-18 09:17 UTC |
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

[Download CovarianceComparisonDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/CovarianceComparisonDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
