# KnightSatchellTran1995MLEDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/src/main/java/tech/nmfin/algoquant/demo/model/kst1995/KnightSatchellTran1995MLEDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/kst1995/KnightSatchellTran1995MLEDemo.html)

## What this example teaches

Compares the fitted model with the real model.




**Using this example.**
Generates observations from a configured Knight-Satchell-Tran model and fits its parameters
by maximum likelihood. Compare fitted and generating parameters to understand the estimator;
finite samples and random draws affect the result.






**Model and publication.**
The original model concerns asymmetric upward and downward returns. The publication identity
was verified, but its full text was unavailable; distributional and estimator details below
follow the code/API, not an asserted paper reproduction.





**Implementation in this tutorial.**
Generate N=100 returns from KnightSatchellTran1995, fit them with
KnightSatchellTran1995MLE.fitModel and compare generating versus fitted parameters. The
parameters supplied to the constructor govern the return generator; GMA12 then computes model-
based holding-time and long-return statistics. These are analytical/simulation diagnostics
without a funded trading account.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114360151 |
| UTC publication | 2026-10-18 09:17 UTC |
| Source commit | 355aa9242fc2a247b256aecc8406cbb409aa5ff3 |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 1.23 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.kst1995.KnightSatchellTran1995MLEDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
state 0: q = 0.605634, alpha0 = 0.903740, rate0 = 0.887672; state 1: p = 0.035714, alpha1 = 1.234315, rate1 = 1.657855; mu: 0.993544
the probability of holding till time = 1: 0.266667
the expected pnl for long position: -0.750000
the probability of holding till time = 1: 0.279896the expected pnl for long position: -0.990526DEMO_RUNNER_MAIN_RETURNED
```

## Downloadable evidence

[Download KnightSatchellTran1995MLEDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114360151/KnightSatchellTran1995MLEDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/355aa9242fc2a247b256aecc8406cbb409aa5ff3/docs/model-literature.md).
