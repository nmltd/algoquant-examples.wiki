# Quantitative model references

[Wiki home](https://github.com/nmltd/algoquant-examples/wiki/Home) · [Start with the tutorials](https://github.com/nmltd/algoquant-examples/wiki/Tutorials)

**AlgoQuant is a framework and a host/hub for studying, simulating, researching and applying quantitative strategies.** It provides the building blocks for data handling, strategy logic, orders, execution, portfolio construction and performance analysis. You can bring your own quantitative models, adapt the supplied implementations and compare alternatives within the same framework.

We provide quantitative model implementations as references for study, further research, actual usage and application. They offer starting points for understanding published ideas, testing assumptions and developing your own strategies. Each page explains the underlying idea, its publication where identified, the Java adaptation, and the recorded outputs. Allocation methods, statistical models and trading policies are identified by their role; they are not all standalone trading systems.

### Trend following and regimes

| Example | What to study |
| --- | --- |
| [Dai2011LongOnlyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Dai2011LongOnlyDemo) | Dai–Zhang–Zhu regime-switching trend following. |

### Statistical arbitrage and mean reversion

| Example | What to study |
| --- | --- |
| [KagiMRBasketSimulationDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-KagiMRBasketSimulationDemo) | Sparse mean-reverting basket construction with a Kagi trading adaptation. |
| [MultiPeriodKagiMRStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MultiPeriodKagiMRStrategyDemo) | Repeated-period basket estimation and simulation. |
| [Elliott2005StrategyDemo1](https://github.com/nmltd/algoquant-examples/wiki/Model-Elliott2005StrategyDemo1) | Latent-spread pairs-trading model and signal customization. |
| [Elliott2005StrategyDemo2](https://github.com/nmltd/algoquant-examples/wiki/Model-Elliott2005StrategyDemo2) | Alternative pairs-trading configuration. |
| [MeanReversionBasedOnSpreadQuantileDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MeanReversionBasedOnSpreadQuantileDemo) | Spread-quantile rule related to pairs trading. |
| [OULogSpreadCRRASignalDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-OULogSpreadCRRASignalDemo) | OU spread dynamics and CRRA allocation calculations. |

### Forecasting and factor models

| Example | What to study |
| --- | --- |
| [Infantino2010ParamAnalysisDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Infantino2010ParamAnalysisDemo) | PCA-based accumulated-return forecasts and parameter sensitivity. |
| [Infantino2010PredictionAnalysisDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Infantino2010PredictionAnalysisDemo) | Analyze forecasts against observed returns. |
| [EconomicModelStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-EconomicModelStrategyDemo) | Construct a strategy using economic factor inputs. |
| [FundamentalModelStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-FundamentalModelStrategyDemo) | Construct a strategy using fundamental factor inputs. |

### Portfolio allocation

| Example | What to study |
| --- | --- |
| [MarkowitzDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MarkowitzDemo) | Mean–variance allocation in a historical simulation. |
| [Corvalan2005Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-Corvalan2005Demo) | Diversification among nearly equivalent risk–return allocations. |
| [Lai2010NPEBModelDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-Lai2010NPEBModelDemo) | Allocation accounting for uncertain estimates through resampling. |

### Statistical and seasonal models

| Example | What to study |
| --- | --- |
| [KnightSatchellTran1995MLEDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-KnightSatchellTran1995MLEDemo) | Fit an asymmetric return-distribution model; a statistical foundation. |
| [JanuaryEffectStrategyDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-JanuaryEffectStrategyDemo) | Study an explicitly configured calendar-seasonality policy. |

### Grid and inventory policies

| Example | What to study |
| --- | --- |
| [MRModelFixedGridDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelFixedGridDemo) | Fixed-grid inventory policy. |
| [MRModelFixedGridOnSGXDataDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelFixedGridOnSGXDataDemo) | Fixed-grid policy applied to SGX observations. |
| [MRModelPeriodicDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelPeriodicDemo) | Periodically updated mean-reversion policy. |
| [MRModelRanged1Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelRanged1Demo) | Range-based mean-reversion policy. |
| [MRModelRanged2Demo](https://github.com/nmltd/algoquant-examples/wiki/Model-MRModelRanged2Demo) | Alternative range-based policy. |
| [MeanReversionPortfolioDemo](https://github.com/nmltd/algoquant-examples/wiki/Model-MeanReversionPortfolioDemo) | Simulate a portfolio of mean-reversion components. |

