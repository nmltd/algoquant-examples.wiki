# MRModelPeriodicDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/volarb/MRModelPeriodicDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/volarb/MRModelPeriodicDemo.html)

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
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:17 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 2.94 |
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

09:13:18.576 [main] INFO  t.n.a.d.m.volarb.MRModelPeriodicDemo,139 - Performance Report:
Product	Profit Loss	Information Ratio For Trades	Omega For Trades
NZD/CHF	25.56499999994412	-0.016708033391661208	-0.05927228300866238
Total	25.56499999994412	-0.016708033391661208	-0.05927228300866238
```

## Charts from this run

![Chart 1](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/MRModelPeriodicDemo-chart-01.png)

## Downloadable evidence

[Download MRModelPeriodicDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/MRModelPeriodicDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 102769 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
