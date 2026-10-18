# Infantino2010PredictionAnalysisDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010PredictionAnalysisDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010PredictionAnalysisDemo.html)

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
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 1 |
| Elapsed seconds | 5.8 |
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
09:06:56,065 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:06:56,065 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:06:56,067 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:06:56,094 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@34033bd0 - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:06:56,531 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:06:56,532 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:06:56,546 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:06:56,554 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:56,602 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:06:56,603 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.06.56" to the LOCAL scope
09:06:56,604 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:06:56,608 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:06:56,619 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@47fd17e3 - Will use zip compression
09:06:56,619 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@47fd17e3 - Large window sizes are not allowed.
09:06:56,619 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@47fd17e3 - MaxIndex reduced to 21
09:06:56,627 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:56,629 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.06.56.log
09:06:56,629 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.06.56.log]
09:06:56,630 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:06:56,630 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:06:56,632 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:06:56,632 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:06:56,633 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@7cdbc5d3 - Registering current configuration as safe fallback point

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
	at ModelDemoRunner.main(ModelDemoRunner.java:35)
```

## Downloadable evidence

[Download Infantino2010PredictionAnalysisDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/Infantino2010PredictionAnalysisDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/log/SP500-constituents.csv` | 21718 |

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
