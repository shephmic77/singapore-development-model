# Can Singapore's Development Model Be Reproduced?

Michael Shepherd | SODA 308 | Final paper available

[Portfolio project card](https://michael-shepherd.vercel.app/?project=singapore)

## Research question

How transferable are the ideas behind Singapore's development approach? I want to understand what contributed to Singapore's success, what its tradeoffs were, and which ideas could work elsewhere. I am not trying to prove that Singapore's model is either good or bad.

## Start here

You do not need to know R or run any code to review this project.

| Material | Where to look |
| --- | --- |
| **Final paper** | [PDF](01%20-%20Research%20Papers/Final%20Paper/SODA308_Final_Paper.pdf) · [Word](01%20-%20Research%20Papers/Final%20Paper/SODA308_Final_Paper.docx) |
| Original papers | [Research papers](01%20-%20Research%20Papers/README.md) |
| Presentations | [Presentation 1](01%20-%20Research%20Papers/Presentation/07_singapore_development_research_presentation.pptx) · [Presentation 2 (research update)](01%20-%20Research%20Papers/Presentation/SODA%20308%20Presentation%202.pptx) |
| Final paper and remaining research | [Research status](#final-paper-and-remaining-research) |
| Preliminary findings | [Overview](06%20-%20Archive/Research%20Workspace/docs/current_results.md) · [Newer findings](06%20-%20Archive/Research%20Workspace/docs/better_measure_findings.md) |
| Graphs | [Visual overview](02%20-%20Results/Graphs/five_area_overview.png) · [All graphs](02%20-%20Results/Graphs/) |
| Datasets | [Readable datasets](06%20-%20Archive/Research%20Workspace/data/readable) · [Data guide](03%20-%20Data/README.md) |
| Results tables | [Readable tables](02%20-%20Results/Statistical%20Results/) |
| Methods | [Overview](06%20-%20Archive/Research%20Workspace/docs/current_methods.md) · [Newer methods](06%20-%20Archive/Research%20Workspace/docs/better_measure_methods.md) |
| Sources | [Source guide](06%20-%20Archive/Research%20Workspace/SOURCE_NOTES.md) |
| Code | [R scripts](06%20-%20Archive/Research%20Workspace/scripts/README.md) |

For full visual reports, select **Code > Download ZIP**, extract the folder, and open [BETTER_MEASURES.html](06%20-%20Archive/Research%20Workspace/outputs/BETTER_MEASURES.html), [CURRENT_RESULTS.html](06%20-%20Archive/Research%20Workspace/outputs/CURRENT_RESULTS.html), or [HISTORICAL_POLICY_ANALYSIS.html](06%20-%20Archive/Research%20Workspace/outputs/HISTORICAL_POLICY_ANALYSIS.html) in a browser. GitHub displays HTML source rather than the rendered reports. [START_HERE.html](06%20-%20Archive/Research%20Workspace/outputs/START_HERE.html) is the complete output catalog.

## What I am comparing

Singapore and ten other economies: Malaysia, Philippines, Thailand, Indonesia, South Korea, Hong Kong, Ghana, Zambia, Argentina and El Salvador. Hong Kong is a separately reported economy. A broader international reference provides unweighted available-economy averages by indicator and year.

I examine four aspects of development policy: political institutions, trade/openness, government effectiveness, and state involvement. I compare five areas of development: economic performance, living standards, happiness and well-being, freedom and governance, and social and distributional outcomes. Not every area has a complete composite score. The goal is to compare individual measures and outcomes rather than force an overall ranking.

## Preliminary findings

- [Life expectancy](02%20-%20Results/Graphs/singapore_life_expectancy_peers.png): Singapore's World Bank series rises from 67.23 years in 1965 to 83.35 in 2024.
- [Happiness](02%20-%20Results/Graphs/happiness_latest_period.png): Singapore's published 2023–2025 life evaluation is 6.585, compared with a matched reference mean of 5.643. This does not support assuming Singapore is unhappy.
- [State ownership and public investment](02%20-%20Results/Graphs/ownership_and_investment_2019.png): these measure different aspects of government involvement. The ownership index is an expert assessment, not an asset percentage.
- [Income inequality](02%20-%20Results/Graphs/standardized_inequality_common_year.png): 2016 is the latest shared year for all eleven cases in the standardized series. These are provider-modeled estimates, not new direct survey observations.
- [Ownership models](02%20-%20Results/Statistical%20Results/main_ownership_associations.csv): all three main confidence intervals include zero.

These are preliminary descriptive findings and statistical associations, not proof of causal effects or policy transferability.

## Final paper and remaining research

The final paper is available in [PDF](01%20-%20Research%20Papers/Final%20Paper/SODA308_Final_Paper.pdf) and [Word](01%20-%20Research%20Papers/Final%20Paper/SODA308_Final_Paper.docx). It includes the literature review, data and methods, findings, discussion, limitations, conclusion, references, and appendix. The earlier rough draft is still available in the research papers folder.

The paper compares development beyond GDP using five areas, provisional scores, individual indicators, and international reference data. It includes historical international percentiles for life expectancy and GDP per capita, not an overall ranking of every country across all five areas.

| Hypothesis | Conclusion in the final paper |
| --- | --- |
| H1: State capacity | Mixed results. The relationship with growth depends on model specification; changes in living standards were not directly tested. |
| H2: Conditional government intervention | Not directly tested. The existing ownership and public investment results are inconclusive. |
| H3: Success beyond GDP | Descriptive comparisons support the broader idea. A direct comparison of countries at similar income levels remains unfinished. |

These limitations are part of the final paper, not evidence that the hypotheses were fully tested. The [historical gap pilot](06%20-%20Archive/Research%20Workspace/outputs/HISTORICAL_GAP_PILOT.html) keeps project estimates separate from source observations.

## Important limitations

State ownership and public investment do not capture all industrial policy or directed credit. Happiness is measured using published multi-year periods, not invented annual values. Freedom measures overlap with democracy measures, so overlapping predictors are excluded where appropriate. Social outcomes remain separate: observed PIP surveys, standardized SWIID estimates, and UNDP gender inequality (missing for Hong Kong). SWIID draw-based regression is withheld because compatibility checks remain unresolved. Missing data, measurement uncertainty, confounding and sample selection limit interpretation.

## Technical materials

The original research workspace is preserved in the archive so scripts and reports remain linked. [Full documentation](06%20-%20Archive/Research%20Workspace/docs/README.md), [definitions](06%20-%20Archive/Research%20Workspace/metadata/README.md), [validation](06%20-%20Archive/Research%20Workspace/tests/README.md), [work log](06%20-%20Archive/Research%20Workspace/docs/work_log.md), and [sync instructions](06%20-%20Archive/Research%20Workspace/docs/github_sync.md) are available for detailed review.

Open [SODA308.Rproj](06%20-%20Archive/Research%20Workspace/SODA308.Rproj) from the archived research workspace in RStudio and run:

```r
source("run_all.R")
browseURL(normalizePath("outputs/BETTER_MEASURES.html"))
```

First runs require internet access. Packages are not lockfile-pinned. Raw downloads and installed packages are excluded from GitHub. Code is [MIT licensed](LICENSE); external data retains its original terms.
