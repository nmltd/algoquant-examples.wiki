# CovarianceComparisonDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/CovarianceComparisonDemo.html)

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
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 1 |
| Elapsed seconds | 1.8 |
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
09:06:59,612 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:06:59,613 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:06:59,613 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:06:59,636 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@35851384 - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:06:59,683 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:06:59,683 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:06:59,692 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:06:59,699 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:59,740 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:06:59,741 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.06.59" to the LOCAL scope
09:06:59,742 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:06:59,746 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:06:59,753 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@649d209a - Will use zip compression
09:06:59,753 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@649d209a - Large window sizes are not allowed.
09:06:59,753 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@649d209a - MaxIndex reduced to 21
09:06:59,757 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:59,758 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.06.59.log
09:06:59,758 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.06.59.log]
09:06:59,759 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:06:59,759 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:06:59,760 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:06:59,760 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:06:59,760 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@6adca536 - Registering current configuration as safe fallback point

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
	at ModelDemoRunner.main(ModelDemoRunner.java:35)
```

## Downloadable evidence

[Download CovarianceComparisonDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/CovarianceComparisonDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
