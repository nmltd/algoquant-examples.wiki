# PortfolioOptimizationAlgorithmDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimizationAlgorithmDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/PortfolioOptimizationAlgorithmDemo.html)

## What this example teaches

Shows how to compute the asset weights using a portfolio optimization
algorithm.




**Using this example.**
Calls getOptimalWeights on a returns matrix, then applies TopNOptimizationAlgorithm and
associates the vector with products using PortfolioWeights. Rows are observations and
columns are products. The zero initial vector and null optional arguments shown here belong
to this optimizer configuration; check the concrete algorithm contract before reusing them.






**Model and publication.**
Related theory and the scope of this example are distinguished below.





**Implementation in this tutorial.**
Builds a composable Lai2010OptimizationAlgorithm with a long-only/shrunk-mean optimizer,
Ledoit–Wolf moments and a resampler, then uses getOptimalWeights and a TopN transformation.
The selected components and post-processing define an adaptation, not a paper replication.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 36.1 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.PortfolioOptimizationAlgorithmDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
09:07:09,680 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:09,680 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:09,681 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:07:09,712 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@d7b1517 - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:07:09,774 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:07:09,775 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:07:09,788 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:07:09,798 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:09,841 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:07:09,842 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.07.09" to the LOCAL scope
09:07:09,843 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:07:09,846 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:07:09,853 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@16c0663d - Will use zip compression
09:07:09,854 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@16c0663d - Large window sizes are not allowed.
09:07:09,854 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@16c0663d - MaxIndex reduced to 21
09:07:09,858 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:09,859 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.07.09.log
09:07:09,859 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.07.09.log]
09:07:09,860 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:07:09,860 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:07:09,861 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:07:09,861 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:07:09,862 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@23223dd8 - Registering current configuration as safe fallback point

optimal eta = 0.000000
{0(USD)=1.0, 1(USD)=0.0, 2(USD)=0.0, 3(USD)=0.0, 4(USD)=0.0, 5(USD)=0.0, 6(USD)=0.0, 7(USD)=0.0, 8(USD)=0.0, 9(USD)=0.0}
full w: [1.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000] 
w: [1.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000] 
w_size: 10
w_mean: mean: 0.100000; N: 10
sum: 1.0
```

## Downloadable evidence

[Download PortfolioOptimizationAlgorithmDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/PortfolioOptimizationAlgorithmDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
