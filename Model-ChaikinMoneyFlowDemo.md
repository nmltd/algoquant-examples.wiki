# ChaikinMoneyFlowDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/technical/ChaikinMoneyFlowDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/technical/ChaikinMoneyFlowDemo.html)

## What this example teaches

A simple strategy based on the Chaikin Money Flow. Using moving averages on
price changes and the CMF, the implemented rule targets +1 unit when price
changes are positive and CMF is negative, and -1 unit for the reverse signs.
It targets zero otherwise.

Prices are synthetic by default; use `--live` for Yahoo history and
`--charts` for a desktop indicator chart. The report goes to the console.




**Using this example.**
Uses an OHLCV indicator to choose a target position and submits the difference from the
filled position. Quantity is in signed product units, not dollars. DemoSupport controls the
default synthetic inputs and optional live data and charts.






**Model and publication.**
No single original research publication is claimed for this library/example policy.





**Implementation in this tutorial.**
Chaikin money flow compares accumulated money-flow volume with total volume over a rolling
window. The demo combines indicator and price-change signs to choose unit targets. See the
implemented rule above rather than assuming a textbook divergence interpretation.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | blocked-license |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | synthetic --quick |
| Exit code | 1 |
| Elapsed seconds | 1.25 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The external license was not accepted for this calculation.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.technical.ChaikinMoneyFlowDemo -Dexec.args="--quick"
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

**This is an incomplete or blocked run. Output below is diagnostic or partial, not a verified strategy result.**

```text
09:07:22,567 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:22,567 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:22,571 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:07:22,638 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@63d4e2ba - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:07:22,767 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:07:22,768 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:07:22,788 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:07:22,809 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:22,942 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:07:22,950 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.07.22" to the LOCAL scope
09:07:22,950 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:07:22,957 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:07:22,975 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7bb11784 - Will use zip compression
09:07:22,984 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7bb11784 - Large window sizes are not allowed.
09:07:22,984 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7bb11784 - MaxIndex reduced to 21
09:07:22,998 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:23,006 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.07.22.log
09:07:23,006 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.07.22.log]
09:07:23,007 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:07:23,007 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:07:23,008 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:07:23,008 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:07:23,013 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@33a10788 - Registering current configuration as safe fallback point

dev.nm.misc.license.LicenseError: license has been loaded already (loaded license from: license file: /home/runner/work/algoquant-examples/algoquant-examples/license/nm.lic)
```

## Downloadable evidence

[Download ChaikinMoneyFlowDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/ChaikinMoneyFlowDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Use the first relevant exception and the source configuration to resolve the prerequisite or code issue, then rerun. A missing dataset requires the correct original schema and period; substituting synthetic values would be a different experiment. A timeout establishes only that this bounded attempt did not finish.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
