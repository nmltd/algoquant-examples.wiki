# SMA2Demo011 — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/technical/SMA2Demo011.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/technical/SMA2Demo011.html)

## What this example teaches

Runs a fixed two-simple-moving-average crossover strategy using the simulator builder.
The fast and slow lags count price observations (daily bars in this example).
Prices are synthetic by default; pass `--live` for Yahoo history and
`--charts` for a desktop chart. The report is written to the console.



**Using this example.**
Shows another explicit SMA2 simulator setup; compare its configured measures and currency
assumptions with SMA2Demo010. The built-in strategy uses fixed unit positions, and lag
lengths count observations rather than elapsed calendar days.






**Model and publication.**
No single original research publication is claimed for this library/example policy.





**Implementation in this tutorial.**
The signal compares a fast and a slow arithmetic mean of prices. A fast mean above or below
the slow mean produces a directional target after the required history is available. Lag
parameters count observations. SMA2DynamicDemo additionally recalibrates parameters on
trailing windows; that procedure is separate from the crossover formula.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:17 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | synthetic --quick |
| Exit code | 0 |
| Elapsed seconds | 1.19 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.technical.SMA2Demo011 -Dexec.args="--quick"
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text

Data: deterministic SYNTHETIC prices; charts: false; quick: true
09:13:15.966 [main] INFO  t.n.a.d.model.technical.SMA2Demo011,101 - SMA2product=META @ NASDAQ, fastlag=1, slowlag=5
Simulation checked: 846 NAV observations; 35 executions.
09:13:16.271 [main] INFO  t.n.a.d.model.technical.SMA2Demo011,134 - Performance Report:
Product	Profit Loss	Information Ratio For Trades	Omega For Trades
META	531.9030146233272	5.120161167704888	Infinity
Total	531.9030146233272	5.120161167704888	Infinity
```

## Downloadable evidence

[Download SMA2Demo011.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/SMA2Demo011.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
