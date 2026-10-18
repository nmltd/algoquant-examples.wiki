# AccumulationDistributionLineDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/technical/AccumulationDistributionLineDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/technical/AccumulationDistributionLineDemo.html)

## What this example teaches

Demonstrates an ADL/price divergence strategy driven by daily OHLCV bars.
The implemented rule targets +1 unit when smoothed price changes are positive
and smoothed money-flow volume is negative, and -1 unit for the reverse signs.
It targets zero otherwise. This documents the actual rule, rather than assuming
the more usual bullish-divergence interpretation.

Prices are synthetic by default; `--live` downloads Yahoo history.
Pass `--charts` to plot the ADL; performance measures appear in the console.



**Using this example.**
Adapts OHLCV bars to an indicator-driven strategy and sends only the change from current
position to the target. Order quantities are signed product units; this fixed-unit example
does not invest all account cash. DemoSupport controls licensing, synthetic data and
optional live downloads.






**Model and publication.**
No single original research publication is claimed for this library/example policy.





**Implementation in this tutorial.**
Accumulation/distribution aggregates volume signed by the close’s location within its high-low
range. The demo combines that indicator with smoothed price changes. Its actual target rule,
documented above, is an example policy and is not evidence that a divergence signal has
positive expected return.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:17 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | synthetic --quick |
| Exit code | 0 |
| Elapsed seconds | 0.93 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.technical.AccumulationDistributionLineDemo -Dexec.args="--quick"
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text

Data: deterministic SYNTHETIC prices; charts: false; quick: true
Simulation checked: 1304 NAV observations; 103 executions.
09:12:36.414 [main] INFO  t.n.a.d.m.t.AccumulationDistributionLineDemo,138 - Performance Report:
Product	Profit Loss	Information Ratio For Trades	Omega For Trades
AAPL	320.3584623213392	1.0189458623959644	20.224689078550735
Total	320.3584623213392	1.0189458623959644	20.224689078550735
```

## Downloadable evidence

[Download AccumulationDistributionLineDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/AccumulationDistributionLineDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
