<img src="profile-banner.svg" width="1200" alt="Ankit Singh — software, research and property. Build, verify, share." />

[PROJECTS](#selected-projects) · [RESEARCH](#reproducible-research-studies) · [OPEN SOURCE](#open-source-contributions) · [WRITING](#engineering-writing)

# Ankit Singh

I'm a software developer and open-source contributor in Navi Mumbai, with an academic background in information technology. I build developer tools and reproducible research projects, with an interest in software reliability, rigorous testing and local-first workflows.

| 01 / BUILD | 02 / VERIFY | 03 / SHARE |
| :--- | :--- | :--- |
| Developer tools and research software | Reproducible tests and local-first workflows | Open source and technical writing |

## Selected projects

| Project | What it does |
| --- | --- |
| [Integer Boundary Conformance Lab](https://github.com/iiankitsingh/integer-boundary-conformance-lab) | Reproducible data-engine conformance study across NumPy, pandas, Polars, DuckDB and PyArrow: 59/59 applicable checks and 6 regression tests, with raw results and pinned dependencies. |
| [Agent Cost Guard](https://github.com/iiankitsingh/agent-cost-guard) | A dependency-free Python CLI and web demo for estimating and checking token budgets. [Demo](https://iiankitsingh.github.io/agent-cost-guard/) · [Research artifact](https://doi.org/10.5281/zenodo.25484058) · [Optional UTF-8 byte bound](https://github.com/iiankitsingh/agent-cost-guard/commit/aa8559ca17f1b775e6e9f007724fdb504fef2da8) · [Tokenizer-count audit](https://github.com/iiankitsingh/agent-cost-guard/tree/main/studies/token-count-audit) |
| [Plot3D Visualizer](https://github.com/iiankitsingh/plot3d-visualizer) | An interactive WebGL spatial visualizer with procedural geometry, measurement, and shadow analysis. [Demo](https://iiankitsingh.github.io/plot3d-visualizer/) · [Geometry import correction](https://github.com/iiankitsingh/plot3d-visualizer/commit/13c5f150aba99f7cb2b289913d576fae96220805) |
| [VANM / AeroSearch](https://github.com/iiankitsingh/vanm) | Flight-search frontend project. [Elapsed-duration correction](https://github.com/iiankitsingh/vanm/commit/38d72df5081afda2df460f05efc665953dc18142): nine synthetic tests, exact locked dependency build. No live fare validation. |
| [DevLens](https://github.com/iiankitsingh/devlens-chrome-extension) | A browser extension for inspecting frontend technologies, page structure, and performance. |
| [Parcel Evidence Desk](https://github.com/iiankitsingh/parcel-evidence-desk) | A local-first evidence review demonstration with synthetic records, reproducible receipts, and verification tests. [Optional post-entry presentation (separate branch)](https://github.com/iiankitsingh/parcel-evidence-desk/tree/post-entry/offline-report-presentation/presentation). |

## Reproducible research studies

[Curated research project index](https://iiankitsingh.github.io/research/) — nine reproducible research repositories, grouped by topic.

- [Construction-material escalation risk in India](https://github.com/iiankitsingh/india-construction-material-escalation): independent working paper using 48 months of official WPI data, 324 hypothetical material-price scenarios and independently reproduced results; illustrates how escalation may differ from headline inflation. [Read the paper](https://github.com/iiankitsingh/india-construction-material-escalation/blob/main/paper/india-construction-material-escalation.pdf). [Zenodo DOI](https://doi.org/10.5281/zenodo.25666535) · [Publication page](https://iiankitsingh.github.io/research/india-construction-material-escalation/). [Weight sensitivity extension](https://github.com/iiankitsingh/india-construction-material-escalation/tree/main/basket-weight-sensitivity): 324 exact bounds, 45,756 feasible vertices independently audited. [Historical forecasting backtest](https://github.com/iiankitsingh/india-construction-material-escalation/tree/main/vintage-forecast-backtest): 1,050 vintage-constrained forecasts, independent exact audit. [Observed-vintage revision audit](https://github.com/iiankitsingh/india-construction-material-escalation/tree/main/revision-risk-audit): 369 observed cell revisions, 225 basket-window comparisons, 14 sign reversals. [Material co-movement decomposition](https://github.com/iiankitsingh/india-construction-material-escalation/tree/main/material-comovement-decomposition): 129 aligned historical windows, exact covariance and signed variance allocations, six tests and Mac replay.

- [Global climate trend window audit](https://github.com/iiankitsingh/climate-trend-window-audit): compared NASA GISTEMP v4 and NOAA GlobalTemp 6.1 across 117 overlapping 30-year windows. Both estimate their steepest global trend in 1996–2025; 702 rolling slopes verified by exact rational calculation. Historical analysis; no agency affiliation. [Estimator robustness extension](https://github.com/iiankitsingh/climate-trend-window-audit/tree/main/estimator-robustness): 480 slopes and 8,400 leave-one-year-out refits; recent global trend positive throughout the matched grid. [HadCRUT5 ensemble extension](https://github.com/iiankitsingh/climate-trend-window-audit/tree/main/hadcrut5-ensemble-trend-audit): 47,200 verified slopes, latest window first in 200/200 infilled and 182/200 non-infilled members; six tests. [Calendar-month decomposition](https://github.com/iiankitsingh/climate-trend-window-audit/tree/main/calendar-month-decomposition): 438 annual reconstructions, 171 slopes and 1,314 ranks independently checked; six tests, exact Mac replay. [HadCRUT slope-estimator sensitivity](https://github.com/iiankitsingh/climate-trend-window-audit/tree/main/hadcrut-estimator-sensitivity): 94,400 exact slopes, 68,800 deletion calculations; seven tests and byte-identical Mac replay.
- [Household electricity-meter gap audit](https://github.com/iiankitsingh/household-energy-gap-audit): 2,075,259 historical measurements; 94.87% of missing minutes occur in runs of at least 24 hours. Four independent tests; aggregate-only publication, no occupancy or operational inference. [Multi-day gap sensitivity](https://github.com/iiankitsingh/household-energy-gap-audit/tree/main/multiday-gap-sensitivity): 119 matched historical rolling anchors, five independent aggregate tests and Mac replay; no recovery guarantee or household inference.
- [Concrete benchmark grouped-validation audit](https://github.com/iiankitsingh/concrete-grouped-validation-audit): 1,030 historical rows; fixed HGB MAE increased 36.6% when holding out entire material-recipe keys rather than random rows. Five independent tests; HGB result reproduced on Mac, small KNN cross-platform differences documented. Model-evaluation research only, not engineering or mix design guidance. [Selective-risk extension](https://github.com/iiankitsingh/concrete-grouped-validation-audit/tree/main/selective-reliability): 1,284 held-out group records; retained mean error 19.42% below matched random retention at ~79% retained; six tests and Mac primary replay. Retrospective benchmark only. [Portable replay](https://github.com/iiankitsingh/concrete-grouped-validation-audit/commit/2b4e1c1d1470d4dc01430f83526a1f670bb51022): non-destructive two-run replication and independent audit on Linux and Mac, frozen results unchanged.

- [R² numerical stability](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/r2-translation-invariance): 5,400 metric evaluations with exact rational oracles; separates large-offset input representation loss from computation error. Six tests and exact replay verified.
- [Exact identifier joins](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/exact-id-joins): 75 actual cross-engine conformance cases; integer schemas preserved row-pair identity, deliberate binary64 conversion conflated boundary values. Seven tests and independent oracle.
- [Unsigned integer interoperability](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/unsigned-interoperability): 32 full-range uint64 Parquet round trips and eight mixed-schema checks; exact integer preservation and native promotion behavior independently verified.
- [Retail exact decimal aggregation](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/retail-exact-decimal-aggregation): 541,909 historical invoice lines; 127,516 exact grouped comparisons; eight tests and byte-identical Mac replay. No raw invoice/customer records redistributed, no monetary advice.
- [Timestamp interchange audit](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/timestamp-interchange): 4,288 native reader checks, five timezones, exact integer control; explicit version-specific precision and timezone-label semantics, six tests and exact Mac replay. [DuckDB 2.0.1 comparison](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/timestamp-interchange/duckdb-version-comparison): exact 4,288/4,288 current-version reader checks; historical quantization absent; label semantics distinct. Exact Mac replay.
- [Variance offset conformance](https://github.com/iiankitsingh/integer-boundary-conformance-lab/tree/main/variance-offset-conformance): 8,640 exact-oracle engine checks, zero threshold exceedances in exact centered controls; six tests and independent Mac audit, documented platform effects.

- [Procedural Visual Grounding Pilot](https://github.com/iiankitsingh/procedural-visual-grounding-pilot): 558 original synthetic images, masks and a held-out visual pointing robustness evaluation.
  - [Scoring-reference reproducibility upgrade](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/commit/88646b33c4b4bd0d5e1d67abda3d8eda64f461b7): exact annotation and visible-mask fingerprints; 26 tests and unchanged frozen baseline scores.
  - [Oracle decomposition](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/oracle-decomposition): 1,152 fresh synthetic scenes; a fixed rotation bank improved accuracy by 16.93 percentage points, with remaining failures decomposed by candidate extraction, point representation and ranking.
  - [Pretrained SigLIP region-ranking study](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/siglip-study): 120 held-out synthetic scenes; 85.0% pointing accuracy versus 79.2% for a matched classical comparator. Raw checkpoints, tests and limitations are included.
  - [Statistical reliability audit](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/statistical-reliability): 2,304 paired scenes and 8,000 simulated datasets; pooled +15.58 pp, layout-aware interval 35% wider than the naive interval. Reproducible code, independent audit and limitations included.
  - [Partial-silhouette study](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/partial-silhouette-study): 1,152 fresh synthetic scenes; +21.18 pp under joint rotation and occlusion, with a measured rotation-only trade-off. Exact replay verified.
  - [Occluder geometry generalization](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/occluder-geometry-generalization): 1,008 fresh synthetic scenes; vertical-edge improvement reproduced, but performance decreased 16.94 pp across five alternate geometries. Independently audited, two identical replays.
  - [Absent-object abstention](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/absent-object-abstention): 1,152 held-out synthetic queries; development-only cutoff reduced false accepts from 852/864 to 9/864, with correct-pointing trade-offs and exact replay.
  - [Pretrained SigLIP abstention study](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/siglip-abstention-study): actual zero-shot inference on 108 fresh synthetic scenes; held-out false accepts 216/216 → 20/216, while the matched classical cutoff performed better (5/216). Audited raw scores and checkpoint replay.
  - [OSWorld-G coordinate-resolution audit](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/osworld-g-coordinate-resolution): 510 actual positive benchmark targets, seven coordinate grids, 31,651 checks against official scoring; all targets representable at thousandths resolution, 31 unrepresentable on an integer-percent grid. No model inference.
  - [ScreenSpot-Pro coordinate-resolution audit](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/screenspot-pro-coordinate-resolution): 1,580 valid real annotated rectangles; 148 unrepresentable on a 0–100 integer grid, all representable and one-step center robust on 0–1000. Geometry-only; six tests, deterministic replay.
  - [Aspect-aware coordinate codebook audit](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/aspect-aware-coordinate-codebook): 1,580 ScreenSpot-Pro and 470 OSWorld-G rectangles; 65,600 independent geometry checks. At S=100, equal maximum-budget aspect-aware allocation reduced robust reachability by 3.54 and 2.98 percentage points respectively; subgroup trade-offs and exact replay documented.
  - [Equal-size grid phase sensitivity](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/phase-grid-sensitivity): at S=100 and ±4 pixels, endpoint-to-midcell encoding changed representability for 321/1,580 ScreenSpot-Pro and 42/470 OSWorld-G rectangles despite small or zero net differences. Exact phase histogram, 65,600 direct checks, and deterministic replay.
  - [Bounding-box coordinate capacity audit](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/bbox-coordinate-iou-capacity): 2,050 annotated rectangles; at S=100, exact best-box geometry rescued 46/1,580 ScreenSpot-Pro and 14/470 OSWorld-G targets at IoU≥0.5 versus nearest rounding. 8,200 independent full-codebook checks; not model accuracy.
  - [Bounded perturbation probabilities](https://github.com/iiankitsingh/procedural-visual-grounding-pilot/tree/main/bounded-perturbation-probabilities): 2,050 fixed benchmark rectangles, 49,200 independent geometry checks comparing hypothetical uniform and triangular error shapes; no model behavior measured.
- [Procedural Spatial-Scene Pilot](https://github.com/iiankitsingh/procedural-spatial-scene-pilot): 360 virtual floorplan scenes and 1,440 route evaluations using independent shortest-path checks.
  - [Single-cell perturbation sensitivity](https://github.com/iiankitsingh/procedural-spatial-scene-pilot/tree/main/single-cell-perturbation): 47,853 hypothetical virtual-grid corrections verified against an independent wavefront oracle.
  - [External Moving AI street-grid audit](https://github.com/iiankitsingh/procedural-spatial-scene-pilot/tree/main/movingai-street-grid-audit): 90 benchmark scenarios, 180 official reference checks and 360 independent path validations; 76.84% fewer A* expansions than Dijkstra under fixed graph/tie rules. Six tests, exact Mac replay.
  - [Virtual turn-objective audit](https://github.com/iiankitsingh/procedural-spatial-scene-pilot/tree/main/turn-objective-audit): 1,384 synthetic/exhaustive grids, 5,536 independent weighted graph checks, seven tests and exact Mac replay; pure virtual objective validation.

- [Confidence Intervals Under Skewness](https://github.com/iiankitsingh/mean-ci-under-skewness): fixed-seed Monte Carlo study of Student-t and percentile-bootstrap coverage, with 24,000 raw interval records and eight passing regression tests.
  - [Paired task-cluster coverage](https://github.com/iiankitsingh/mean-ci-under-skewness/tree/main/paired-task-cluster-coverage): 9,000 synthetic datasets and 45,000 intervals; paired task-cluster coverage 95.27% versus independent-trial coverage 84.73% in the 89-task random-dropout setting. Estimand reversals and limitations documented.
  - [Bootstrap interval comparison](https://github.com/iiankitsingh/mean-ci-under-skewness/tree/main/bootstrap-interval-comparison): 60,000 paired interval records across five methods; bootstrap-t improved coverage in tested lognormal scenarios at the cost of longer intervals.
  - [Exact Bernoulli interval coverage](https://github.com/iiankitsingh/mean-ci-under-skewness/tree/main/bernoulli-mean-interval-coverage): 20,140 exact coverage records across five intervals and four sample sizes; 2,235,540 independent membership checks. Rare-event undercoverage and interval-length trade-offs.
  - [Serial dependence interval comparison](https://github.com/iiankitsingh/mean-ci-under-skewness/tree/main/dependence-interval-comparison): 132,000 synthetic intervals; Gaussian strongly correlated n=240 IID coverage 33.90% vs Gaussian oracle 94.60%, dependence-aware intervals partially recover coverage; seven tests and audited Mac replay.
  - [Finite-population selection](https://github.com/iiankitsingh/mean-ci-under-skewness/tree/main/finite-population-selection): 40,000 fictional samples, 280,000 independently audited intervals and exact known-probability HT moments; seven tests and Mac audit; oracle-only design.
- [Bike Demand Forecasting & Leakage Audit](https://github.com/iiankitsingh/bike-demand-leakage-audit): time-aware evaluation on the UCI Bike Sharing dataset, seasonal baselines, a boosted model, and explicit leakage controls.
  - [Seoul cross-city replication](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/seoul-cross-city-forecast-replication): independent city/year dataset; 5,856 scored hours; equal blend MAE 325.40 versus seasonal 337.27 and HGB 355.65; five tests and exact Mac replay.
  - [Rolling-origin forecasting reliability](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/rolling-origin-extension): 8,646 matched hours in six historical folds; scheduled refitting improved pooled MAE, with temporal uncertainty and fold-level trade-offs reported.
  - [Chronological interval calibration](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/chronological-interval-calibration): 7,226 observed historical forecast hours; time-of-day rolling calibration improved 90%-nominal coverage from 84.00% to 89.75% and interval score by 20.46%, with width and conditional-coverage trade-offs documented.
  - [Adaptive interval feedback](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/adaptive-interval-feedback): 173,424 intervals on 7,226 matched hours; grouped feedback improved worst-group coverage from 71.09% to 87.76% and lowered interval score by 5.38%. Five tests and independent full audit passed; historical only.
  - [Asymmetric quantile prediction](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/asymmetric-demand-quantiles): 173,424 matched historical quantile predictions; rolling hour-bin calibration improved HGB q=.90 pinball loss 26.1% versus fixed global calibration.
  - [Point-forecast ensemble](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/point-forecast-blend): 7,226 matched hours, adaptive historical blend MAE 54.77 versus HGB 58.14 and seasonal 60.73; seven tests and paired uncertainty analysis.
  - [Advance-planning horizon audit](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/advance-planning-horizon-audit): 8,389 matched hours, 24/48/168-hour forecasts with strict issue-time cutoffs; five independent tests; no robust weekly-mean MAE difference across the compared leads.
  - [Whole-day air-quality interval coverage](https://github.com/iiankitsingh/bike-demand-leakage-audit/tree/main/beijing-pm25-path-intervals): 3,216 complete station-days/77,184 hours; pooled hourly coverage 90.09% but whole-day coverage 70.09%, day-max 89.61%; seven tests and exact Mac replay. Retrospective cross-domain method comparison only.

## Open-source contributions

[MERGED](#merged-upstream-pull-requests) · [OPEN](#open-submitted-pull-requests) · [CLOSED](#closed-without-an-upstream-merge) · [CO-AUTHORED](#co-authorship-and-release-credit) · [REVIEWS](#research-engineering-and-technical-reviews)

### Merged upstream pull requests

**6 confirmed upstream merges in 4 repositories.** These were merged by upstream maintainers, not merely submitted.

| Project | Merged contribution |
| --- | --- |
| [ChurchCRM](https://github.com/ChurchCRM/CRM) | [#14473](https://github.com/ChurchCRM/CRM/pull/14473) — preserve refresh behavior in the database-outage fallback. |
| [FOREST](https://github.com/mikamikasuki/forest) | [#673](https://github.com/mikamikasuki/forest/pull/673) — exact integer objective comparisons. |
| FOREST | [#674](https://github.com/mikamikasuki/forest/pull/674) — record explicit input provenance receipts. |
| FOREST | [#675](https://github.com/mikamikasuki/forest/pull/675) — prevent historical verification from replacing current producer verdicts. |
| [Lipi Figma](https://github.com/pixel-culture/lipi-figma) | [#5](https://github.com/pixel-culture/lipi-figma/pull/5) — fractional currency and delivery-time localization regressions. |
| [Lipi Skill](https://github.com/not-krishna/lipi-skill) | [#12](https://github.com/not-krishna/lipi-skill/pull/12) — worked Maharashtra Marathi property-search audit with format and placeholder validation. |

### Open submitted pull requests

Selected authored upstream submissions. These are **open, not merged**; a draft is not a maintainer approval.

| Project | Submitted work | Status |
| --- | --- | --- |
| Meta Ax | [#5389](https://github.com/meta/Ax/pull/5389) — restore scale invariance of coefficient of determination | Open |
| Meta StyleX | [#2208](https://github.com/meta/stylex/pull/2208) — enable source maps in Babel transform | Open |
| Meta Facebook iOS SDK | [#4045](https://github.com/meta/facebook-ios-sdk/pull/4045) — privacy-manifest declaration for login kit | Open |
| Meta Facebook Android SDK | [#1427](https://github.com/meta/facebook-android-sdk/pull/1427) — preserve floating-point event value | Open |
| Adobe DA-NX | [#1212](https://github.com/adobe/da-nx/pull/1212) — improve response-status handling | Open |
| Grafana MCP | [#2011](https://github.com/grafana/mcp-grafana/pull/2011) — preserve integration query parameter | Open |
| Hermes Agent | [#174263](https://github.com/NousResearch/hermes-agent/pull/174263) — gateway model-metadata recovery | Open |
| Knolo Core | [#3869](https://github.com/HiveForensics-AI/knolo-core/pull/3869) — pinned local Zencoder integration and published-server smoke test | Open |
| FOREST | [#737](https://github.com/mikamikasuki/forest/pull/737) — train/test split identity consistency; 119 related tests passed | Draft |
| FOREST | [#738](https://github.com/mikamikasuki/forest/pull/738) — reject ambiguous duplicate-key research metrics; 36 related tests passed | Draft |
| FOREST | [#739](https://github.com/mikamikasuki/forest/pull/739) — authoritative completed-run lineage; 10 related tests passed | Draft |
| FOREST | [#740](https://github.com/mikamikasuki/forest/pull/740) — accepted artifact-bound raw verification; six SQLite acceptance tests passed | Draft |
| FOREST | [#756](https://github.com/mikamikasuki/forest/pull/756) — reject infeasible one-pair computed hypothesis tests; 180 related tests passed; both upstream CI checks passed | Draft |
| PyGraphistry | [#3084](https://github.com/graphistry/pygraphistry/pull/3084) — correct integer width in graph path-count computation; 25 targeted regressions passed | Draft |
| Curated project lists | [#959](https://github.com/caramaschiHG/awesome-ai-agents-2026/pull/959) and [#3](https://github.com/Sameersribot/awesome-ai-agents-2027/pull/3) — submitted project listings | Open |

[Browse authored pull requests on GitHub](https://github.com/pulls?q=is%3Apr+author%3Aiiankitsingh).

### Closed without an upstream merge

- **FFmpeg Skill**: [PR #936](https://github.com/kajisho5/ffmpeg-skill/pull/936) — closed without merging the original PR. The maintainer independently incorporated the intended behavior in the v5 rewrite and credited the contribution separately below.

### Co-authorship and release credit

- **FFmpeg Skill v5.0.0**: credited as a co-author on the [v5 main-branch commit](https://github.com/kajisho5/ffmpeg-skill/commit/b9587247e2e1eacbea8311f0f13725bb5bbaa139) and in the [official release notes](https://github.com/kajisho5/ffmpeg-skill/releases/tag/v5.0.0) for output canvas and aspect-ratio behavior. This is release/commit credit, distinct from a merged authored pull request.

### Own repositories and forks

- [Magentic-UI fork PR #1](https://github.com/iiankitsingh/magentic-ui/pull/1) — merged **in my fork only**, not in Microsoft's upstream repository.
- [Agent Cost Guard PR #2](https://github.com/iiankitsingh/agent-cost-guard/pull/2), [#3](https://github.com/iiankitsingh/agent-cost-guard/pull/3), [#4](https://github.com/iiankitsingh/agent-cost-guard/pull/4) — merged in my own repository, not counted among external merges.

Status checked 27 December 2026. Development work includes automated assistance; test evidence and limitations are documented in each contribution.

### Research engineering and technical reviews

- **Vortex (Linux Foundation)**: [Vortex PR #13663 technical review](https://github.com/vortex-data/vortex/pull/13663#issuecomment-8105575053) — reproduced seven empty-projection row-count discrepancies in the pinned Python wrapper using the released native reader and adapter; eight nonempty controls passed on Linux and macOS. PR native build unverified.

- **Allen Institute / Open Instruct**: [PR #2408 checkpoint replay validation](https://github.com/allenai/open-instruct/pull/2408#issuecomment-8103866096) — 48/48 additional synthetic CPU replay cases matched exact uninterrupted batch sequences; prior implementation mismatched all 48. Simulated ranks only.
- **EvoScientist**: [PR #1103 technical validation](https://github.com/EvoScientist/EvoScientist/pull/1103#issuecomment-8103844333) — independently verified 16 exact rich-text conversion cases at the pinned source revision (base: two unchanged controls); SDK/API/client rendering not tested. [The PR author thanked and acknowledged the independent validation](https://github.com/EvoScientist/EvoScientist/pull/1103#issuecomment-8104950749).
- **Allen Institute / Open Instruct**: [PR #2410 technical review](https://github.com/allenai/open-instruct/pull/2410#issuecomment-8103777552) — independent CPU packing-method validation on 60 synthetic cases, including indexed Dataset views; documented a non-blocking subset performance tradeoff. Not upstream merge or full training validation.
- **FOREST statistical validation**: [PR #689 technical review](https://github.com/mikamikasuki/forest/pull/689#issuecomment-8090378583) — reproduced an asymmetric seed-support edge case and verified a minimal rejection condition.
- **Graphistry / PyGraphistry**: [Issue #3083](https://github.com/graphistry/pygraphistry/issues/3083) — reproduced numerical path-count behavior and prepared the draft fix listed in the open submissions section.
- **Microsoft PyRIT — technical research feedback (not a PR):** contributed feedback on scorer reliability; the issue reporter acknowledged the suggestion.
- **OLMo-Eval (Allen Institute) — research comments:** [Omniscience grading](https://github.com/allenai/olmo-eval/issues/611#issuecomment-8084707921), [task-clustered benchmark uncertainty](https://github.com/allenai/olmo-eval/pull/658#issuecomment-8086560932), [repeat-finalization uncertainty](https://github.com/allenai/olmo-eval/pull/621#issuecomment-8087068733), [nested suite aggregation](https://github.com/allenai/olmo-eval/pull/659#issuecomment-8087932665), [CharXiv configuration identity](https://github.com/allenai/olmo-eval/pull/648#issuecomment-8088243272), [system-turn template fallback](https://github.com/allenai/olmo-eval/pull/661#issuecomment-8088006166), and [RoPE registry lifetime](https://github.com/allenai/olmo-eval/pull/656#issuecomment-8096714992) — reproduced numerical and evaluation edge cases and shared testable findings with the project. The RoPE review reproduced a model-load failure with Transformers 5.27.1 and CPU PyTorch using a tiny local Qwen3.5 checkpoint. The #658 author [agreed with the paired-test points](https://github.com/allenai/olmo-eval/pull/658#issuecomment-8089619536) and offered future regression-test coordination after maintainer review.
- **OLMo-Core (Allen Institute)**: [PR #1018 scheduler review](https://github.com/allenai/Olmo-core/pull/1018#issuecomment-8091040560) — reproduced a scalar horizon/zero-duration regression and tested a minimal guard. The author [credited the finding and implemented the guard with regression tests](https://github.com/allenai/Olmo-core/pull/1018#issuecomment-8094567812); the PR remains open. [PR #1025 loss-mask review](https://github.com/allenai/Olmo-core/pull/1025#issuecomment-8091109213) — independently reproduced padding-dependent supervision with actual CPU PyTorch; left/right and standalone controls documented. The author [independently reproduced the observation](https://github.com/allenai/Olmo-core/pull/1025#issuecomment-8091606134). The author [subsequently narrowed the regression tests](https://github.com/allenai/Olmo-core/pull/1025#issuecomment-8095376113) and reported 94 targeted CPU tests passed; the production-loss question remains a separate follow-up. [PR #970 cache cleanup review](https://github.com/allenai/Olmo-core/pull/970#issuecomment-8091974987) — reproduced concurrent file-removal and dangling-symlink edge cases with an isolated filesystem harness. The contributor [confirmed both findings and implemented fixes](https://github.com/allenai/Olmo-core/pull/970#issuecomment-8099436838), reporting ten targeted tests passed; the PR remains open.
- **Hugging Face / Evaluate**: [PR #890 technical review](https://github.com/huggingface/evaluate/pull/890#issuecomment-8087294507) — reproduced a zero-weight bootstrap failure and proposed an explicit invalid-resample policy. [PR #940 technical review](https://github.com/huggingface/evaluate/pull/940#issuecomment-8088309567) — verified precision improvements and residual R² translation sensitivity using an exact rational oracle.
- **Hugging Face / Evaluate distributed compute**: [PR #941 technical review](https://github.com/huggingface/evaluate/pull/941#issuecomment-8090739111) — reproduced a compatibility regression when distributed ranks recreate evaluation objects at different times, with synchronized two-process controls.
- **Hugging Face / Datasets**: [PR #9402 inline technical review](https://github.com/huggingface/datasets/pull/9402#discussion_r5060060264) — reproduced remaining streaming row loss when mapping or selecting columns before shuffle; verified the one-shard workaround. [PR #9357 nullable-integer review](https://github.com/huggingface/datasets/pull/9357#discussion_r5061434238) — reproduced silent identifier rounding above 2^53 in pandas-to-Json conversion and verified a one-line preservation fix against signed/unsigned boundary cases. [Dataset revision comparison discussion #8906](https://github.com/huggingface/datasets/discussions/8906#discussioncomment-20773584) — shared a reproducible typed-value fixture where default pandas conversion hides a real 64-bit change, with an Arrow-backed control.
- **Hugging Face / Hub**: [PR #5668 technical review](https://github.com/huggingface/huggingface_hub/pull/5668#issuecomment-8088032828) — verified checksum integrity for missing and corrupted tracked OS-helper files.
- **Apache Arrow**: [PR #56388 technical review](https://github.com/apache/arrow/pull/56388#issuecomment-8087953478) — independently tested Spark Parquet schema validation and exact 64-bit integer round trips.
- **Microsoft Magentic-UI — fix ready in fork**: [Issue #620 proposal](https://github.com/microsoft/magentic-ui/issues/620#issuecomment-8099731511) — [fork-only patch](https://github.com/iiankitsingh/magentic-ui/pull/1) passed eight CI jobs (1,038 Python tests passed, 17 skipped, one expected failure); upstream PRs are collaborators-only, so no upstream PR or merge is claimed.

The items in this review section are public research feedback and technical investigations, not upstream merges or institutional affiliations.

## Engineering writing

[Engineering Notes](https://iiankitsingh.github.io/) · Original technical articles grounded in reproducible work.

- [An aspect ratio is not a resolution: lessons from FFmpeg Skill 5.0](https://iiankitsingh.github.io/ffmpeg-aspect-ratio/)
- [When one character counts twice: testing Unicode parity across Python and JavaScript](https://iiankitsingh.github.io/unicode-token-parity/)

## Interests

Python · TypeScript · JavaScript · Developer tooling · Automated testing · Data integrity · Reproducible research

[LinkedIn](https://www.linkedin.com/in/iiankitsingh) · [ORCID](https://orcid.org/0009-0004-6707-3666) · [X](https://x.com/iiankitsingh)
