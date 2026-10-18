# Lai2010NPEBModelDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/portfoliooptimization/Lai2010NPEBModelDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/portfoliooptimization/Lai2010NPEBModelDemo.html)

## What this example teaches

**Using this example.**
Exercises Lai portfolio optimization with Yahoo estimation data and writes performance and
P/L CSV outputs under log. Resampling and optimization settings affect both runtime and the
solution; inspect the estimation and evaluation intervals before interpreting the
comparison.






**Model and publication.**
Lai, Xing and Chen incorporate uncertainty in estimated moments into predictive portfolio risk
and develop a nonparametric empirical-Bayes resampling rule. “2010” in the API is historical
naming; the cited journal article appeared in 2011.





**Implementation in this tutorial.**
The active configuration uses Lai2010NPEBModel, a long-only MV optimizer, Ledoit–Wolf moments,
an AR resampler, 100 bootstraps, lambda=1.4, a one-year calibration window and quarterly
rebalancing. These choices adapt the framework; they do not reproduce all models or tables
from the article. Follow the template’s data interval and rebalance strategy separately from
the CSV exporters.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 13.78 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.portfoliooptimization.Lai2010NPEBModelDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:07:09,058 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@215be6bb - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:07:09,128 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:07:09,129 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:07:09,147 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:07:09,161 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:09,210 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:07:09,211 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.07.09" to the LOCAL scope
09:07:09,212 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:07:09,215 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:07:09,225 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@4439f31e - Will use zip compression
09:07:09,226 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@4439f31e - Large window sizes are not allowed.
09:07:09,226 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@4439f31e - MaxIndex reduced to 21
09:07:09,230 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:07:09,231 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.07.09.log
09:07:09,231 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.07.09.log]
09:07:09,232 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:07:09,232 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:07:09,232 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:07:09,232 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:07:09,233 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@5dfcfece - Registering current configuration as safe fallback point

09:07:09.263 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config.default.xml
09:07:09.266 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config/config.default.xml
09:07:09.266 [main] INFO  t.n.algoquant.util.config.AQConfig,209 - loading config file: file:/home/runner/work/algoquant-examples/algoquant-examples/target/model-results/Lai2010NPEBModelDemo/work/config/config.default.xml
09:07:09.416 [main] INFO  t.n.algoquant.util.config.AQConfig,148 - 09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:07:09,014 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
... excerpt shortened; complete stdout is in the release archive ...
09:07:11.121 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:11.121 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for ORCL from the Internet from 2007-12-27T00:00 to 2013-01-01T16:00
09:07:11.246 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/ORCL.csv.zip
09:07:11.318 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/ORCL.csv.zip
09:07:11.327 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:11.327 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for AAPL from the Internet from 2007-12-27T00:00 to 2013-01-01T16:00
09:07:11.429 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/AAPL.csv.zip
09:07:11.505 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/AAPL.csv.zip
09:07:11.512 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:11.512 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for AMZN from the Internet from 2007-12-27T00:00 to 2013-01-01T16:00
09:07:11.599 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/AMZN.csv.zip
09:07:11.661 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/AMZN.csv.zip
09:07:11.662 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:11.662 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for IBM from the Internet from 2007-12-27T00:00 to 2013-01-01T16:00
09:07:11.792 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/IBM.csv.zip
09:07:11.830 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/IBM.csv.zip
09:07:11.837 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:11.840 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for MSFT from the Internet from 2007-12-27T00:00 to 2013-01-01T16:00
09:07:11.943 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/MSFT.csv.zip
09:07:11.968 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/MSFT.csv.zip
09:07:12.141 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2008-01-01T00:00
09:07:12.144 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:12.144 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for ORCL from the Internet from 2000-01-01T00:00 to 2026-10-17T16:00
09:07:12.385 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/20261018/ORCL.csv.zip
09:07:12.527 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/20261018/ORCL.csv.zip
09:07:12.555 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:12.555 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for AAPL from the Internet from 2000-01-01T00:00 to 2026-10-17T16:00
09:07:12.760 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/20261018/AAPL.csv.zip
09:07:12.879 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/20261018/AAPL.csv.zip
09:07:12.881 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:12.881 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for AMZN from the Internet from 2000-01-01T00:00 to 2026-10-17T16:00
09:07:13.112 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/20261018/AMZN.csv.zip
09:07:13.300 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/20261018/AMZN.csv.zip
09:07:13.311 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:13.311 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for IBM from the Internet from 2000-01-01T00:00 to 2026-10-17T16:00
09:07:13.652 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/20261018/IBM.csv.zip
09:07:13.784 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/20261018/IBM.csv.zip
09:07:13.788 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,237 - failed to load from file, reason: no data read from file; load from web
09:07:13.789 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for MSFT from the Internet from 2000-01-01T00:00 to 2026-10-17T16:00
09:07:13.974 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,30 - writing csv.zip file ./log/Yahoo/20261018/MSFT.csv.zip
09:07:14.087 [main] INFO  t.n.a.d.h.y.YahooEODCsvZipFileWriter,81 - finished writing ./log/Yahoo/20261018/MSFT.csv.zip
optimal eta = 2.100000
09:07:15.875 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2008-04-01T00:00
optimal eta = 8.000000
09:07:16.475 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2008-07-01T00:00
optimal eta = 1.300000
09:07:17.029 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2008-10-01T00:00
optimal eta = 1.000000
09:07:17.399 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2009-01-01T00:00
optimal eta = 1.000000
09:07:17.667 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2009-04-01T00:00
optimal eta = 1.000000
09:07:17.911 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2009-07-01T00:00
optimal eta = 1.000000
09:07:18.181 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2009-10-01T00:00
optimal eta = 1.500000
09:07:18.524 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2010-01-01T00:00
optimal eta = 1.800000
09:07:18.742 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2010-04-01T00:00
optimal eta = 1.700000
09:07:18.975 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2010-07-01T00:00
optimal eta = 1.600000
09:07:19.194 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2010-10-01T00:00
optimal eta = 1.300000
09:07:19.381 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2011-01-01T00:00
optimal eta = 1.300000
09:07:19.568 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2011-04-01T00:00
optimal eta = 1.300000
09:07:19.741 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2011-07-01T00:00
optimal eta = 1.400000
09:07:20.028 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2011-10-01T00:00
optimal eta = 1.200000
09:07:20.359 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2012-01-01T00:00
optimal eta = 5.400000
09:07:20.573 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2012-04-01T00:00
optimal eta = 1.200000
09:07:20.759 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2012-07-01T00:00
optimal eta = 1.400000
09:07:21.015 [main] INFO  t.n.a.m.s.r.RebalancePortfolio,173 - Calculating weights for rebalancing point at 2012-10-01T00:00
optimal eta = 6.800000
```

## Downloadable evidence

[Download Lai2010NPEBModelDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/Lai2010NPEBModelDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/log/lai2010NPEBModelDemo-performance.20080101-20130101.csv` | 672 |
| `files/log/lai2010NPEBModelDemo-pnl.20080101-20130101.csv` | 157541 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
