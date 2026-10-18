# Infantino2010ParamAnalysisDemo — execution tutorial

[All model results](https://github.com/nmltd/algoquant-examples/wiki/Model-demo-results) · [Pinned source](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/src/main/java/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010ParamAnalysisDemo.java) · [Javadoc](https://nmltd.github.io/algoquant-examples/tech/nmfin/algoquant/demo/model/infantino2010/Infantino2010ParamAnalysisDemo.html)

## What this example teaches

**Using this example.**
Uses SensitivityAnalyzer to evaluate Infantino strategy parameter sets on Yahoo history. The
stock universe is filtered for data availability before simulation. Model fitting windows,
forecast horizons and retained components have separate roles; parameter-search results are
in-sample comparisons unless you add a holdout period.






**Model and publication.**
The thesis combines PCA dimension reduction with regressions of future accumulated log returns
on past accumulated principal-component returns; a separate regime decision can change how
deviations are traded. This is a daily-bar adaptation, not a reproduction of its one-second
quote experiment.





**Implementation in this tutorial.**
Here T=500 is the rolling log-return sample length, k=2 is the retained dimension, N is the
filtered IT-stock count, and H=1,21,...,201 is an accumulation/forecast horizon in
observations. Regime switching is disabled. SensitivityAnalyzer creates an
Infantino2010Strategy per parameter set; synchronized order books supply aligned prices.
Infantino2010LongShortConstantValue reads signal.dReturns(), uses fixed per-stock notional and
does not automatically invest simulator cash. The configured Commission measure records a
statistic; it does not by itself install a broker fee scheme. Search results on the same
interval are not holdout validation.

## Verified execution record

| Item | Value |
| --- | --- |
| Status | completed |
| Run | 39114006111 |
| UTC publication | 2026-10-18 09:11 UTC |
| Source commit | 0097e73c040bdaaddac570e2fe694d9836b676ee |
| Data mode | original main defaults |
| Exit code | 0 |
| Elapsed seconds | 61.6 |
| Time limit seconds | 180 |
| Maximum Java heap | 1200m |

The original main returned successfully. Read the output and model assumptions before interpreting it.

## Reproduce the calculation

Follow the repository setup for JDK 8, Maven credentials and an external NM license. From the repository root:

```bash
mvn -U -Dmaven.test.skip=true clean package
mvn exec:java -Dexec.mainClass=tech.nmfin.algoquant.demo.model.infantino2010.Infantino2010ParamAnalysisDemo
```

The automated run uses `scripts/ModelDemoRunner.java` to initialize the external license before the unchanged main, save JFreeChart windows as PNGs, and exit after main returns. It uses an isolated working directory with the repository datasets/configuration linked in. Running directly may leave desktop windows open.

## Observed output

```text
09:06:55,830 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:06:55,830 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:06:55,831 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
09:06:55,847 |-INFO in ch.qos.logback.core.joran.spi.ConfigurationWatchList@2a18f23c - URL [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml] is not of type file
09:06:55,878 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
09:06:55,879 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
09:06:55,886 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
09:06:55,891 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:55,922 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Using current interpretation time, i.e. now, as time reference.
09:06:55,923 |-INFO in ch.qos.logback.core.joran.action.TimestampAction - Adding property to the context with key="bySecond" and value="2026.10.18,09.06.55" to the LOCAL scope
09:06:55,923 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
09:06:55,925 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [FILE1]
09:06:55,930 |-INFO in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@d7b1517 - Will use zip compression
09:06:55,930 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@d7b1517 - Large window sizes are not allowed.
09:06:55,930 |-WARN in ch.qos.logback.core.rolling.FixedWindowRollingPolicy@d7b1517 - MaxIndex reduced to 21
09:06:55,933 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
09:06:55,934 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - Active log file name: log/algoquant.2026.10.18,09.06.55.log
09:06:55,934 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE1] - File property is set to [log/algoquant.2026.10.18,09.06.55.log]
09:06:55,935 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
09:06:55,935 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
09:06:55,936 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [FILE1] to Logger[ROOT]
09:06:55,936 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
09:06:55,936 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@16c0663d - Registering current configuration as safe fallback point

09:06:56.529 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config.default.xml
09:06:56.531 [main] INFO  t.n.algoquant.util.config.AQConfig,194 - looking up configuration file: config/config.default.xml
09:06:56.531 [main] INFO  t.n.algoquant.util.config.AQConfig,209 - loading config file: file:/home/runner/work/algoquant-examples/algoquant-examples/target/model-results/Infantino2010ParamAnalysisDemo/work/config/config.default.xml
09:06:56.618 [main] INFO  t.n.algoquant.util.config.AQConfig,148 - 09:06:55,830 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
09:06:55,830 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
09:06:55,831 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [jar:file:/home/runner/work/algoquant-examples/algoquant-examples/target/lib/algoquant-dist-3.3.0-SNAPSHOT.jar!/logback.xml]
... excerpt shortened; complete stdout is in the release archive ...
MPWR	-1.270968418684788	1.9727899016637716	-0.11311423180136063	3.5881259224480544E-6	104.0
MRVL	0.4778466686839238	1.9453811584595093	-0.005257459321041958	1.775470211980299E-6	103.0
MSFT	-1.1114996273536235	2.114633109675879	-0.36347010075576064	1.7381922937555452E-6	112.0
MSI	-0.8228316112654284	2.2322121608460295	-0.2402224525850598	1.5787130006677154E-6	118.0
MU	-2.474197825649753	2.1015455519531625	-0.04070211087062659	5.294565163453597E-6	110.0
NTAP	2.5674540187465027	2.306423212297454	0.5226198047587752	1.5514746686825812E-6	122.0
NVDA	2.5396366668865085	2.175115262614226	0.5210674358591603	8.485172408232048E-7	115.0
ON	0.5379791358718649	1.987979035162224	0.18425504842024995	2.814252187029406E-6	105.0
ORCL	3.4454235788434744	2.454173782139901	1.325068196511244	6.123334142435509E-7	130.0
PTC	0.3278977709123865	1.681956470803979	0.12001974353743049	1.3305152918010178E-6	89.0
QCOM	1.9293732511578128	2.1697793085937653	0.7805248687835168	9.725905546276654E-7	115.0
ROP	-0.9934065886773169	1.928253290175266	-0.4320294821795301	1.4218015844744493E-6	102.0
SNPS	-1.0677922752220184	1.866562152809175	-0.4944064022058491	1.2680225419221844E-6	99.0
STX	1.6121902256272733	1.6099073871360179	0.20318392866097906	4.0126840419897205E-6	84.0
SWKS	-0.6231671245768666	2.2864392593485094	0.19393046118988996	3.026100624197623E-6	120.0
TDY	0.7020513548050076	1.8501262301922299	0.19483546674466196	1.0573957058253339E-6	98.0
TER	1.183598632342182	1.989948122190468	0.6925189309930428	1.3439236434364548E-6	105.0
TRMB	-1.8854303476400673	1.9849951347387578	-0.5463226479846827	2.2984134109212733E-6	105.0
TXN	0.07415889482945204	1.9662464003901483	0.2846643166275742	1.772563936347438E-6	104.0
TYL	-0.41126115527004004	2.580546026903528	-0.13913194580957722	2.8211487167107556E-6	136.0
VRSN	-0.9378812507493421	1.702410119616992	-0.5872795725665159	2.1774421316984157E-6	90.0
WDC	-0.6474369912175462	1.8302427684470872	0.03505693907612179	4.192488563195642E-6	96.0
ZBRA	-1.4132296208990738	2.081571448417486	-0.13443484814289863	2.3038080126331873E-6	110.0
Total	3.7493039198452607	107.92122189437293	0.20590208803586038	4.1865079546771676E-5	5703.0201:
Performance Report:
Product	Profit Loss	Commission	Information Ratio For Zero Investment	Max Drawdown Percentage	Execution Count
AAPL	-1.4725268678739667	2.5810063645145114	-0.17555780061196524	2.5781533688237654E-6	136.0
ACN	0.8243465241976082	2.719482005510614	0.15133503200769494	1.4118466066114462E-6	144.0
ADBE	3.9035067830700427	3.212764029820034	0.6272141464387941	1.015866790039013E-6	170.0
ADI	2.625463395495899	2.8713857008730583	0.48146985558310557	7.871226148852726E-7	152.0
ADSK	-0.06055491487495601	2.760151625707531	0.013738648354478411	2.3942779746214258E-6	146.0
AKAM	0.7182742109289393	2.5763199543622757	0.18058460250629854	2.3212564768705675E-6	136.0
AMAT	1.7587600437691435	2.8319053561248095	0.4717764886968808	1.0019153995419526E-6	150.0
AMD	-2.7174147663172334	2.8976797947426416	-0.3151493128672068	5.556964536554767E-6	153.0
APH	-1.9543763229157776	2.1576299824954055	-0.7480236955237436	2.8350843869206597E-6	114.0
CDNS	0.3070674284826964	2.9905957162372165	0.03573450013766991	2.4351393515527385E-6	158.0
CIEN	1.6602623865474015	2.4009387239591415	0.1608414644932523	2.8902779623596108E-6	127.0
COHR	-1.846840302925557	2.167292658485857	-0.759962049436942	2.5598880095783205E-6	115.0
CRM	0.7870463986182585	3.0706155573429452	0.07936142277672534	2.3715252953147676E-6	162.0
CSCO	1.0999013239052147	2.56396052578535	0.267100409547986	1.0513496227847409E-6	136.0
CTSH	4.441916968091391	3.3686294457397543	0.8095472115161251	9.167895796461704E-7	178.0
FFIV	1.3056172794895247	2.9357059585212526	0.3422621586589425	2.108090798804178E-6	155.0
FICO	-0.7717499224236235	2.838843648435864	-0.2423839259624795	2.38098664460566E-6	150.0
FLEX	-1.5122091503581032	3.0676821577078646	-0.1559765770756692	2.4092994369728737E-6	162.0
FSLR	-1.0768709615804255	2.277445879001172	-0.33391662659040755	3.030166033138209E-6	121.0
GEN	3.551037722383626	3.395193444032496	0.9375309934931775	6.293534019618701E-7	180.0
GLW	3.9498563029337674	3.4357182711470218	0.737455808634324	1.0159385806851608E-6	182.0
HPQ	-4.980400094063953	2.2988753764792724	-0.7962542733370217	5.485326897242397E-6	122.0
IBM	0.10243139381054789	2.6229915870734555	0.2167031147907508	8.05654467199287E-7	139.0
INTC	0.3527651180047542	2.567946992797024	0.3922033939652782	8.62282166046602E-7	136.0
INTU	1.129827959695831	2.986017678143758	0.4386025806770044	6.240695668875209E-7	158.0
IT	-0.7498222441645339	1.8197793272483243	-0.4779000248022529	1.5820616199736399E-6	96.0
JBL	-0.2452268669148907	2.6879953980174704	-0.042304213296764336	3.1841297186490857E-6	142.0
KLAC	-1.3531407654518262	2.1965947791775933	-0.2758135597940675	2.3975261987698618E-6	116.0
LRCX	0.3821837133727968	2.3458016779177933	0.17872046869273367	1.3460571138733332E-6	124.0
MCHP	1.694325226941146	2.493725243417711	0.3191334221758504	1.1433350553864494E-6	132.0
MPWR	2.1552134732482955	3.0637925208143595	0.4463997631359155	1.2599359977377102E-6	162.0
MRVL	0.4648228313308209	3.0775836884816834	-0.09429911806190414	1.915746903797876E-6	163.0
MSFT	-0.27773585403338075	2.6820113850971845	-0.3388888374338963	1.2636626040937692E-6	142.0
MSI	-0.6168336521368474	2.4235497795626397	-0.25132178527240473	2.662111550160484E-6	128.0
MU	2.8256581038003787	2.5540860582639056	0.27149806274073707	2.8947159274901863E-6	134.0
NTAP	0.24078290758188814	2.457762802769059	0.21024022944117682	1.6596841697437125E-6	130.0
NVDA	3.7179272001376376	3.4380464869757477	1.0733474574134296	1.201472387347055E-6	182.0
ON	2.0567439449951053	2.8720276768441435	0.41189139289931254	1.9970898225434886E-6	152.0
ORCL	2.322926079505123	3.3589904881730575	0.7030393439246154	7.192366158742316E-7	178.0
PTC	-0.7672956904862076	2.2301309909607316	-0.25326700794623314	1.6007752286742295E-6	118.0
QCOM	1.7859819697914645	2.8113770309318085	0.35351025927014523	8.147578848492363E-7	149.0
ROP	0.9341156483860686	2.495483660489512	0.24022047895563886	1.1150836190403638E-6	132.0
SNPS	0.40169231151230633	2.376861803309406	-0.01890466205423459	8.298076718511577E-7	126.0
STX	-2.965942900395021	2.287877604061292	-0.729536514754623	4.183376612968139E-6	120.0
SWKS	1.3604705558391288	2.4346011989873624	0.324583849321212	1.9397238391510425E-6	128.0
TDY	0.296417135396041	2.453822875448064	-0.05591507141588686	1.2366079881965247E-6	130.0
TER	1.2102059948956594	2.309857377331499	0.2977123088815473	2.1236150805232897E-6	122.0
TRMB	3.202681870665401	2.590670889548426	0.4889287308614065	1.433551933344449E-6	137.0
TXN	2.2499629214871675	2.8732071072126124	0.4611154805163089	7.74991701794072E-7	152.0
TYL	0.12110724649392068	2.844035537025266	0.00996308143566803	1.134788603491092E-6	150.0
VRSN	0.6111595786642283	2.2684965362806024	0.12551700004354777	1.492080014333384E-6	120.0
WDC	-2.6289725409587845	2.6577077362106154	-0.6573426128845873	3.4329618058893747E-6	140.0
ZBRA	-1.0775427262997255	2.49670639752772	-0.12916778597559456	1.7420743678488076E-6	132.0
Total	29.477003409410827	142.19936249312593	0.3410797589291953	2.5542988804750455E-5	7519.0DEMO_RUNNER_MAIN_RETURNED
```

## Downloadable evidence

[Download Infantino2010ParamAnalysisDemo.zip](https://github.com/nmltd/algoquant-examples/releases/download/model-tutorials-run-39114006111/Infantino2010ParamAnalysisDemo.zip) contains stdout, stderr, the execution record, checksums and any exported CSV/chart files.

| Export | Bytes |
| --- | ---: |
| `files/charts/chart-01.png` | 70502 |
| `files/charts/chart-02.png` | 60400 |
| `files/charts/chart-03.png` | 75799 |
| `files/charts/chart-04.png` | 75417 |
| `files/charts/chart-05.png` | 55147 |
| `files/log/SP500-constituents.csv` | 21718 |

## Interpreting the result

Read the reported units: optimizer weights, model-fit coefficients, forecast correlations and simulated P/L are different outputs. Synthetic runs demonstrate the API rather than historical market returns. Inspect undefined values and open positions instead of replacing them with zero. Chart exports visualize exactly this run.

For model assumptions, original publications and adaptation limits, use the [literature guide](https://github.com/nmltd/algoquant-examples/blob/0097e73c040bdaaddac570e2fe694d9836b676ee/docs/model-literature.md).
