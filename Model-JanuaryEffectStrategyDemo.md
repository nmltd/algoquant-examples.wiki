# JanuaryEffectStrategyDemo — quantitative model reference

<!-- PAGE_CATEGORY_START -->
[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Quantitative model references](https://github.com/nmltd/algoquant-examples/wiki/Quantitative-models) · [Execution records](https://github.com/nmltd/algoquant-examples/wiki/Execution-records)

This quantitative model reference is provided for study, further research and application within the AlgoQuant framework. Read the research idea and implementation choices separately from the execution record.
<!-- PAGE_CATEGORY_END -->

[Tutorials and quantitative model references](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/januaryeffect/JanuaryEffectStrategyDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/januaryeffect/JanuaryEffectStrategyDemo.html)

<!-- MODEL_INTRO_START -->
## Related paper introduction

[Michael S. Rozeff and William R. Kinney Jr., *Capital market seasonality: The case of stock returns* (1976)](https://doi.org/10.1016/0304-405X(76)90028-3) reports evidence that average monthly NYSE returns differed across the calendar, with unusually large January returns contributing strongly to the pattern. Its historical sample covers 1904–1974, and the abstract notes an exception in 1929–1940.

That is evidence of a historical seasonal pattern, not a rule that every stock rises in January or a guarantee that the effect survives costs. A calendar strategy still needs an explicit universe, entry and exit dates, sizing, data conventions and an evaluation period.

The paper is related empirical background only. This demo uses its own January-effect policy and dataset; it does not reproduce the paper's sample or statistical tests. The introduction is based on the original publisher abstract, not a full-text replication review.

### How this demo connects to the idea

This is a calendar-rule illustration: schedule daily callbacks, open one unit near year-end and flatten after the configured new-year date. The code does not estimate a seasonal premium or implement a causal explanation of the January effect. It is not presented as a replication of a specific empirical publication.
<!-- MODEL_INTRO_END -->

## What this example teaches

Demonstrates how to set up the simulator to simulate the tutorial strategy,
`JanuaryEffectStrategy`.

**Using this example.**
Supplies market data, capital, timing context and measures to the JanuaryEffectStrategy
example. The strategy trades one unit; initial capital is not an instruction to invest the
whole account. Inspect the scheduled event dates together with the available price
observations.

**Model and publication.**
No single original research publication is claimed for this library/example policy.

**Implementation in this tutorial.**
This is a calendar-rule illustration: schedule daily callbacks, open one unit near year-end
and flatten after the configured new-year date. The code does not estimate a seasonal premium
or implement a causal explanation of the January effect. It is not presented as a replication
of a specific empirical publication.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | [39114360151](https://github.com/nmltd/algoquant-examples/actions/runs/39114360151) |
| UTC publication | 2026-10-18 11:43 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 9.13 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.januaryeffect.JanuaryEffectStrategyDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text

09:12:30.109 [main] INFO  t.n.a.d.m.j.JanuaryEffectStrategy,97 - initialize at 2000-01-01T00:00
09:12:30.127 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config.default.xml
09:12:30.128 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config/config.default.xml
09:12:30.128 [main] INFO  t.n.algoquant.util.config.AQConfig,209 - loading config file: file:/home/runner/work/algoquant-examples/algoquant-examples/target/model-results/JanuaryEffectStrategyDemo/work/config/config.default.xml


09:12:30.269 [main] INFO  t.n.algoquant.util.config.AQConfig,95 - current directory: /home/runner/work/algoquant-examples/algoquant-examples/target/model-results/JanuaryEffectStrategyDemo/work
09:12:30.269 [main] INFO  t.n.algoquant.util.config.AQConfig,169 - current config:
09:12:30.278 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - nm.license: /home/runner/work/algoquant-examples/algoquant-examples/license/nm.lic
09:12:30.282 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_FOLDER: ./test-data
09:12:30.282 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_GAINCAPITAL: ${DATA_FOLDER}/processed/gaincapital/extracted-from-raw-arrange-by-dates
09:12:30.282 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_BLOOMBERG: ${DATA_FOLDER}/processed/bloomberg
09:12:30.283 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_YAHOO: ${DATA_FOLDER}/yahoo
09:12:30.283 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_SGX: ${DATA_FOLDER}/raw/sgx
09:12:30.283 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_HOLIDAYS: ./log/holidays
09:12:30.284 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - DATA_COMPUSTAT_HK: ${DATA_FOLDER}/[database configuration redacted]/hk
09:12:30.284 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_OUTPUT_FOLDER: ./log/
09:12:30.285 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_PLOT_WIDTH: 800
09:12:30.285 [main] INFO  t.n.algoquant.util.config.AQConfig,11 - PDF_PLOT_HEIGHT: 600
09:12:31.364 [main] INFO  t.n.a.d.h.yahoo.YahooEODCacheFactory,196 - reading Yahoo! data for ^HSI from the Internet from 2000-01-01T00:00 to 2012-02-01T16:00
09:12:33.235 [main] INFO  t.n.a.d.m.j.JanuaryEffectStrategyDemo,101 - report = Performance Report:
Product	Profit Loss	Execution Count	Information Ratio For Periods	Omega For Periods
^HSI	5313.6591796875	24.0	0.7648742222272568	6.80475528523084
Total	5313.6591796875	24.0	0.6560871616691525	3.348813567373397
```

## Charts from this run

![Chart 1](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/JanuaryEffectStrategyDemo-chart-01.png)

### Reported performance statistics

Products and aggregate shown exactly as reported; P/L is monetary, not percent. Currency conventions belong to the demo.

Derived from `stdout.log` using the precision available in that file. [Download plotted data](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/JanuaryEffectStrategyDemo-derived-01.csv). Undefined or malformed cells are omitted, never replaced by zero.

![Chart 2](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/JanuaryEffectStrategyDemo-chart-02.png)

## Downloadable evidence

[Download JanuaryEffectStrategyDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/demo-repairs-20261018-39124210734/JanuaryEffectStrategyDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 101224 |
| `files/derived-charts/charts.json` | 521 |
| `files/derived-charts/derived-01.csv` | 345 |
| `files/derived-charts/derived-01.png` | 94385 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/b5ff14254bd3f89035d8e96d7499713c1def27f7/docs/model-literature.md).
