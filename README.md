# Can Singapore's Development Model Be Reproduced?

Michael Shepherd | SODA 308 | Research in progress

## Research question

How transferable are the ideas behind Singapore's development approach? I want to understand what contributed to Singapore's success, what its tradeoffs were, and which ideas could work elsewhere. I am not trying to prove that Singapore's model is either good or bad.

## Start here

You do not need to know R or run any code to review this project.

| Material | Where to look |
| --- | --- |
| Original papers and presentation | [Coursework](coursework/README.md) |
| Paper outline and remaining work | [Research progress](#paper-outline-and-remaining-work) |
| Preliminary findings | [Overview](docs/current_results.md) · [Newer findings](docs/better_measure_findings.md) |
| Graphs | [Visual overview](outputs/figures/five_area_overview.png) · [All graphs](outputs/figures/) |
| Datasets | [Readable datasets](data/readable/) · [Data guide](data/README.md) |
| Results tables | [Readable tables](outputs/readable_tables/) |
| Methods | [Overview](docs/current_methods.md) · [Newer methods](docs/better_measure_methods.md) |
| Sources | [Source guide](SOURCE_NOTES.md) |
| Code | [R scripts](scripts/README.md) |

For full visual reports, select **Code > Download ZIP**, extract the folder, and open [BETTER_MEASURES.html](outputs/BETTER_MEASURES.html), [CURRENT_RESULTS.html](outputs/CURRENT_RESULTS.html), or [HISTORICAL_POLICY_ANALYSIS.html](outputs/HISTORICAL_POLICY_ANALYSIS.html) in a browser. GitHub displays HTML source rather than the rendered reports. [START_HERE.html](outputs/START_HERE.html) is the complete output catalog.

## What I am comparing

Singapore and ten other economies: Malaysia, Philippines, Thailand, Indonesia, South Korea, Hong Kong, Ghana, Zambia, Argentina and El Salvador. Hong Kong is a separately reported economy. A broader international reference provides unweighted available-economy averages by indicator and year.

I examine four aspects of development policy: political institutions, trade/openness, government effectiveness, and state involvement. I compare five areas of development: economic performance, living standards, happiness and well-being, freedom and governance, and social and distributional outcomes. Not every area has a complete composite score. The goal is to compare individual measures and outcomes rather than force an overall ranking.

## Preliminary findings

- [Life expectancy](outputs/figures/singapore_life_expectancy_peers.png): Singapore's World Bank series rises from 67.23 years in 1965 to 83.35 in 2024.
- [Happiness](outputs/figures/happiness_latest_period.png): Singapore's published 2023–2025 life evaluation is 6.585, compared with a matched reference mean of 5.643. This does not support assuming Singapore is unhappy.
- [State ownership and public investment](outputs/figures/ownership_and_investment_2019.png): these measure different aspects of government involvement. The ownership index is an expert assessment, not an asset percentage.
- [Income inequality](outputs/figures/standardized_inequality_common_year.png): 2016 is the latest shared year for all eleven cases in the standardized series. These are provider-modeled estimates, not new direct survey observations.
- [Ownership models](outputs/readable_tables/main_ownership_associations.csv): all three main confidence intervals include zero.

These are preliminary descriptive findings and statistical associations, not proof of causal effects or policy transferability.

## Paper outline and remaining work

The rough draft is submitted separately. The introduction, literature review, and research question and hypotheses are drafted. Methods and results are in progress. The discussion, conclusion and appendix are outlines that still need completion.

| Section | Existing work and next steps |
| --- | --- |
| Introduction and literature review | [Original papers](coursework/README.md); refine and verify references. |
| Data and methods | [Coverage](outputs/readable_tables/case_missingness.csv); finalize eras, variables, and samples. |
| Development over time | [Peer comparisons](outputs/readable_tables/singapore_peer_comparisons.csv); finalize global percentile comparisons and comparable years. |
| H1: State capacity | [Existing models](outputs/readable_tables/expanded_model_coefficients.csv); finalize the capacity test. |
| H2: Conditional government intervention | [Ownership models](outputs/readable_tables/main_ownership_associations.csv); test the interaction with government effectiveness. Current ownership coefficients do not test that interaction. |
| H3: Success beyond GDP | [Five-area comparison](outputs/readable_tables/five_area_comparison.csv); explicitly compare similar-income economies. |
| Discussion and conclusion | Interpret the results after completing the tests; distinguish associations from causal claims. |
| Appendix and references | [Output catalog](metadata/output_catalog.csv) and [source guide](SOURCE_NOTES.md); finalize tables and citations. |

See [how the original papers connect to the analysis](docs/coursework_and_current_analysis.md) and the [paper visual guide](docs/paper_visual_guide.md). The [historical gap pilot](outputs/HISTORICAL_GAP_PILOT.html) keeps project estimates separate from source observations.

## Important limitations

State ownership and public investment do not capture all industrial policy or directed credit. Happiness is measured using published multi-year periods, not invented annual values. Freedom measures overlap with democracy measures, so overlapping predictors are excluded where appropriate. Social outcomes remain separate: observed PIP surveys, standardized SWIID estimates, and UNDP gender inequality (missing for Hong Kong). SWIID draw-based regression is withheld because compatibility checks remain unresolved. Missing data, measurement uncertainty, confounding and sample selection limit interpretation.

## Technical materials

The existing folder layout is preserved so scripts and reports remain linked. [Full documentation](docs/README.md), [definitions](metadata/README.md), [validation](tests/README.md), [work log](docs/work_log.md), and [sync instructions](docs/github_sync.md) are available for detailed review.

Open SODA308.Rproj in RStudio and run:

```r
source("run_all.R")
browseURL(normalizePath("outputs/BETTER_MEASURES.html"))
```

First runs require internet access. Packages are not lockfile-pinned. Raw downloads and installed packages are excluded from GitHub. Code is [MIT licensed](LICENSE); external data retains its original terms.
