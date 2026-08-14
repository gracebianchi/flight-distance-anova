# Paper Airplane Flight Distance: Factorial ANOVA

An experimental design and statistical analysis project investigating how paper airplane design and added nose mass affect flight distance.

Our team conducted **64 randomized flight trials** using a balanced **2 × 4 factorial design**. We analyzed log-transformed flight distance using a two-way ANOVA, evaluated model assumptions, and performed Tukey HSD comparisons to identify differences among treatment combinations.

[View the full report](./PSTAT-122-Final-Project.pdf) · [View the Quarto source](./PSTAT%20122%20Final%20Project.qmd) · [View the experiment data](./Pstat_122_Final_Data.xlsx)

![Four paper airplane designs used in the experiment](./All%20Airplanes.png)

## Research Question

How do paper airplane design and the addition of a paperclip to the nose affect flight distance—and does the effect of the added mass depend on the airplane design?

## Experimental Design

The experiment used two fixed factors:

| Factor          | Levels                                                |
| --------------- | ----------------------------------------------------- |
| Airplane design | A: Water Plane, B: Basic Dart, C: Raven, D: Tail Spin |
| Added nose mass | With paperclip, without paperclip                     |

The complete factorial design produced eight treatment combinations.

| Design Component             |                                Value |
| ---------------------------- | -----------------------------------: |
| Treatment combinations       |                                    8 |
| Replications per combination |                                    8 |
| Total flight trials          |                                   64 |
| Response variable            |            Flight distance in inches |
| Experimental unit            | One newly constructed paper airplane |
| Trial order                  |        Randomized in advance using R |

Trials were conducted indoors to reduce environmental variation. Three experimenters alternated throws, and flight distances were recorded using a consistent starting point and smartphone measurement application.

## Statistical Workflow

1. Generated a randomized trial order in R.
2. Collected and summarized flight-distance measurements.
3. Compared treatment distributions using boxplots and an interaction plot.
4. Applied a logarithmic transformation to flight distance.
5. Fit a two-way ANOVA with design, paperclip condition, and their interaction.
6. Evaluated residual normality and homogeneity of variance.
7. Conducted Tukey HSD comparisons across the eight treatment combinations.

The fitted model was:

```r
model_log <- aov(
  log(Distance) ~ Design * Paperclip,
  data = plane_data
)
```

## Results

The two-way ANOVA found statistically significant effects for airplane design, paperclip condition, and their interaction.

| Effect                         | F-statistic |     p-value | Conclusion  |
| ------------------------------ | ----------: | ----------: | ----------- |
| Airplane design                |       12.08 | 3.32 × 10⁻⁶ | Significant |
| Paperclip condition            |       18.20 | 7.72 × 10⁻⁵ | Significant |
| Design × paperclip interaction |        8.36 | 1.11 × 10⁻⁴ | Significant |

The significant interaction is the most important result: the effect of adding a paperclip was not consistent across airplane designs.

## Key Findings

* Adding a paperclip increased the observed mean flight distance for Designs A, B, and C but decreased it for Design D.
* Design B with a paperclip achieved the highest mean flight distance at approximately **224 inches**.
* Design A without a paperclip had the lowest mean flight distance at approximately **106 inches**.
* Design B with a paperclip significantly outperformed several other treatment combinations in the Tukey HSD analysis.
* The contrasting results across designs demonstrate that the effect of added mass depends on the airplane's structure.

Observed mean flight distances by treatment were:

| Design          | Without Paperclip | With Paperclip |
| --------------- | ----------------: | -------------: |
| A — Water Plane |          106.3 in |       162.5 in |
| B — Basic Dart  |          187.4 in |       224.4 in |
| C — Raven       |          114.5 in |       191.3 in |
| D — Tail Spin   |          164.8 in |       136.4 in |

## Model Diagnostics

The analysis was performed on log-transformed flight distance to improve the residual distribution and stabilize variance.

Diagnostic results provided no strong evidence against the ANOVA assumptions:

| Diagnostic                            |    Result |
| ------------------------------------- | --------: |
| Shapiro–Wilk residual normality test  | p = 0.858 |
| Bartlett homogeneity-of-variance test | p = 0.366 |

Residual-versus-fitted and normal Q–Q plots were also examined before interpreting the ANOVA results.

## Tools and Methods

* **R**
* **Quarto**
* **Two-way factorial ANOVA**
* **Tukey HSD multiple comparisons**
* **Experimental randomization**
* **Log transformation**
* **Residual diagnostics**
* **Data visualization**
* `ggplot2`
* `dplyr`
* `tidyr`
* `readxl`
* `kableExtra`

## Data

The dataset contains 64 original observations collected during the experiment.

| Variable    | Description                                          |
| ----------- | ---------------------------------------------------- |
| `Design`    | Paper airplane design: A, B, C, or D                 |
| `Paperclip` | Whether a paperclip was added to the airplane's nose |
| `Distance`  | Flight distance measured in inches                   |

## Repository Contents

| File                          | Description                                               |
| ----------------------------- | --------------------------------------------------------- |
| `PSTAT 122 Final Project.qmd` | Quarto source containing the complete analysis and R code |
| `PSTAT-122-Final-Project.pdf` | Rendered 19-page project report                           |
| `Pstat_122_Final_Data.xlsx`   | Original experimental data containing 64 flight trials    |
| `All Airplanes.png`           | Photograph of the four airplane designs                   |
| `Airplane A Folding.png`      | Folding instructions for Design A                         |
| `Airplane B Folding.png`      | Folding instructions for Design B                         |
| `Airplane C Folding.png`      | Folding instructions for Design C                         |
| `Airplane D Folding.png`      | Folding instructions for Design D                         |

## Limitations

* Throwing force, release angle, and initial velocity could not be controlled perfectly.
* Thrower identity was not included as a blocking factor in the statistical model.
* Small differences in folding could introduce construction variability.
* Smartphone-based distance measurements may contain measurement error.
* Results are limited to the four designs and one paperclip configuration tested.
* Findings from paper airplanes should not be generalized directly to full-scale aircraft.

## Future Improvements

Future versions of the experiment could:

* Use a mechanical launcher to standardize force and release angle.
* Record and model thrower effects using blocking or a mixed-effects model.
* Test multiple paperclip weights and placement locations.
* Increase the number of replications per treatment.
* Report effect sizes and confidence intervals alongside p-values.
* Evaluate additional airplane designs and environmental conditions.

## Academic Context

Completed as a group final project for **PSTAT 122: Design and Analysis of Experiments** during Winter 2026.

**Group:** Grace Bianchi, Maya Trieu, and Chloe Lo Papa
