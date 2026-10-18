# MRModelPeriodicDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/volarb/MRModelPeriodicDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/volarb/MRModelPeriodicDemo.html)

## What this example teaches

**Using this example.**
Applies a periodic mean-reversion model to local GainCapital data. Separate the model period
from the timestamps delivered by the cache, and distinguish the model signal from the
strategy scale used to translate it into orders.






**Model and publication.**
No single original research publication is claimed for this library/example policy.





**Implementation in this tutorial.**
The periodic variant updates its continuous deviation state after the configured duration
has elapsed; its mean estimator still receives each tick. The strategy rounds the target
into tradable quantities.
These are library-specific spread/grid trading policies. A basket converts product prices into
a spread; the configured mean-reversion model maps its level or deviation into a desired
state, and MeanReversionStrategy translates that state into product orders. Grid distance,
periodic/ranged update behavior and scale are distinct controls. The folder name does not mean
that option implied volatility is being traded. Mean reversion is an assumption to check, not
a property guaranteed by this policy.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 4.66 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.volarb.MRModelPeriodicDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
09:07:47,895 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:47,899 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:47,901 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:07:47,955 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@2eee9593 - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:07:48,044 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:07:48,045 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:07:48,061 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:07:48,079 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:48,183 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:07:48,188 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.07.48" to the LOCAL scope
09:07:48,189 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:07:48,196 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:07:48,218 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7907ec20 - Will use zip compression
09:07:48,218 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7907ec20 - Large window sizes are not allowed.
09:07:48,218 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@7907ec20 - MaxIndex reduced to 21
09:07:48,225 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:48,226 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.07.48.log
09:07:48,226 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.07.48.log]
09:07:48,227 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:07:48,227 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:07:48,228 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:07:48,228 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:07:48,228 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@546a03af - Registering current configuration as safe fallback point

09:07:50.622 [main] INFO  t.n.a.d.m.volarb.MRModelPeriodicDemo,139 - Performance Report:
Product	Profit Loss	Information Ratio For Trades	Omega For Trades
NZD/CHF	25.56499999994412	-0.016708033391661208	-0.05927228300866238
Total	25.56499999994412	-0.016708033391661208	-0.05927228300866238
```

## Downloadable evidence

[Download MRModelPeriodicDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/MRModelPeriodicDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 100377 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
