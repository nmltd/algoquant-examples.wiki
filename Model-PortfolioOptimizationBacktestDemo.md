# PortfolioOptimizationBacktestDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimizationBacktestDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimizationBacktestDemo.html)

## What this example teaches

Backtests a particular optimizer to see its performance over time using
historical data.




**Using this example.**
Evaluates a portfolio optimizer over historical windows rather than computing one static
allocation. Read the configured estimation, rebalancing and simulation periods together.
Training inputs must be available before the corresponding rebalance decision.






**Model and publication.**
Related theory and the scope of this example are distinguished below.





**Implementation in this tutorial.**
A rolling backtest separates estimated weights from realized returns after rebalancing. Follow
the data-window and rebalance callbacks to see when each estimate is available. Transaction
and turnover conventions belong to the simulation, not the static mean–variance equations.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 4.56 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimizationBacktestDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
09:07:56,934 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:56,934 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:56,935 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:07:56,954 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@546a03af - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:07:57,004 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:07:57,004 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:07:57,016 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:07:57,021 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:57,060 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:07:57,061 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.07.57" to the LOCAL scope
09:07:57,062 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:07:57,066 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:07:57,072 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@721e0f4f - Will use zip compression
09:07:57,072 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@721e0f4f - Large window sizes are not allowed.
09:07:57,073 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@721e0f4f - MaxIndex reduced to 21
09:07:57,076 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:57,077 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.07.57.log
09:07:57,077 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.07.57.log]
09:07:57,078 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:07:57,078 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:07:57,078 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:07:57,078 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:07:57,079 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@28864e92 - Registering current configuration as safe fallback point

09:07:57.180 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config.default.xml
09:07:57.185 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config/config.default.xml
09:07:57.186 [main] INFO  t.n.algoquant.util.config.AQConfig,209 - loading config file: file:/home/runner/work/algoquant-examples/algoquant-examples/target/model-results/PortfolioOptimizationBacktestDemo/work/config/config.default.xml
09:07:57.321 [main] INFO  t.n.algoquant.util.config.AQConfig,148 - 09:07:56,934 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:56,934 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:56,935 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
... excerpt shortened; complete stdout is in the release archive ...
2016-09-09: 0.0
2016-09-12: 0.0
2016-09-13: 0.0
2016-09-14: 0.0
2016-09-15: 0.0
2016-09-16: 0.0
2016-09-19: 0.0
2016-09-20: 0.0
2016-09-21: 0.0
2016-09-22: 0.0
2016-09-23: 0.0
2016-09-26: 0.0
2016-09-27: 0.0
2016-09-28: 0.0
2016-09-29: 0.0
2016-09-30: 0.0
2016-10-03: 0.0
2016-10-04: 0.0
2016-10-05: 0.0
2016-10-06: 0.0
2016-10-07: 0.0
2016-10-10: 0.0
2016-10-11: 0.0
2016-10-12: 0.0
2016-10-13: 0.0
2016-10-14: 0.0
2016-10-17: 0.0
2016-10-18: 0.0
2016-10-19: 0.0
2016-10-20: 0.0
2016-10-21: 0.0
2016-10-24: 0.0
2016-10-25: 0.0
2016-10-26: 0.0
2016-10-27: 0.0
2016-10-28: 0.0
2016-10-31: 0.0
2016-11-01: 0.0
2016-11-02: 0.0
2016-11-03: 0.0
2016-11-04: 0.0
2016-11-07: 0.0
2016-11-08: 0.0
2016-11-09: 0.0
2016-11-10: 0.0
2016-11-11: 0.0
2016-11-14: 0.0
2016-11-15: 0.0
2016-11-16: 0.0
2016-11-17: 0.0
2016-11-18: 0.0
2016-11-21: 0.0
2016-11-22: 0.0
2016-11-23: 0.0
2016-11-25: 0.0
2016-11-28: 0.0
2016-11-29: 0.0
2016-11-30: 0.0
2016-12-01: 0.0
2016-12-02: 0.0
2016-12-05: 0.0
2016-12-06: 0.0
2016-12-07: 0.0
2016-12-08: 0.0
2016-12-09: 0.0
2016-12-12: 0.0
2016-12-13: 0.0
2016-12-14: 0.0
2016-12-15: 0.0
2016-12-16: 0.0
2016-12-19: 0.0
2016-12-20: 0.0
2016-12-21: 0.0
2016-12-22: 0.0
2016-12-23: 0.0
2016-12-27: 0.0
2016-12-28: 0.0
2016-12-29: 0.0
2016-12-30: 0.0

```

## Downloadable evidence

[Download PortfolioOptimizationBacktestDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/PortfolioOptimizationBacktestDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
