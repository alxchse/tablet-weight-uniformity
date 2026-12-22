# Tablet Weight Uniformity

A Six Sigma study of how consistent tablet weight is across three brands of 500 mg acetaminophen: Tylenol Extra Strength, Amazon Basic Care and CVS Extra Strength.

We weighed and measured 270 tablets (3 brands × 3 bottles × 30 tablets). Each tablet was measured twice, by two different people. The R scripts here check the measurement system, compare the brands, split up the sources of variation, and run control charts and capability analysis.

## Findings

**No brand is measurably more consistent than another, and all 269 tablets analyzed fall within ±5% of their brand's mean weight.**

| Brand | Tablets | Mean weight (mg) | SD (mg) | CV | Cp [95% CI] | Outside ±5% |
|---|---|---|---|---|---|---|
| Tylenol Extra Strength | 90 | 647.74 | 7.37 | 1.14% | 1.45 [1.36, 1.72] | 0 |
| Amazon Basic Care | 89 | 557.39 | 5.89 | 1.06% | 1.64 [1.54, 1.89] | 0 |
| CVS Extra Strength | 90 | 554.37 | 6.00 | 1.08% | 1.50 [1.33, 1.95] | 0 |

- **Consistency:** the brands' relative variability does not differ significantly (Bartlett's test, p = 0.78). Mean weights do differ, which we attribute to formulation, since every tablet is labeled 500 mg.
- **Source of variation:** within a brand, about 97% of the variation is between tablets in the same bottle and about 3% is between bottles. Amazon's bottles differ slightly when tested alone (p = 0.044), but a nested ANOVA across all brands does not confirm a bottle effect (p = 0.27).
- **Stability:** no subgroup falls outside the control limits. CVS trips two of the eight special-cause tests. Both signals cross a boundary between bottles, so we read them as a result of charting bottles end to end.
- **Measurement:** measurement error is 12.4% of within-brand variance for weight, but about 65% for length and width. Length and width are therefore supplementary only.

![Tablet weights by brand against the ±5% limits](fig_capability_hist.png)

## Running the analysis

You need R and these packages:

```r
install.packages(c("tidyverse", "moments", "ggpubr", "patchwork"))
```

`patchwork` is optional. Without it, multi-panel figures are saved as separate files.

1. **Add the data.** Save `Measurements.csv` as `data/Measurements`, or change `path_raw` in `00_setup.R`.
2. **Add the course functions.** Download [`functions_process_control.R`](https://github.com/timothyfraser/sysen/blob/main/functions/functions_process_control.R) from the course repository and put it in a folder named `functions/`.
3. **Run the scripts in order** from the folder that contains them:

```sh
Rscript 01_msa.R
Rscript 02_descriptives.R
Rscript 03_variance_decomposition.R
Rscript 04_control_charts.R
Rscript 05_capability.R
```

Each script runs `00_setup.R` itself. Run `01_msa.R` first, because it creates the `tablets.csv` file that the others read. `05_capability.R` takes a few minutes because it bootstraps the confidence intervals. For a quick trial, lower `REPS` in that file.

## Scripts

| Script | What it does | Main output |
|---|---|---|
| `00_setup.R` | Loads packages and reshapes the raw sheet to one row per tablet per measurer | `measurements_tidy.csv` |
| `01_msa.R` | Measurement error, measurer bias, and screening for recording errors | `tablets.csv`, `paired_t_tests.csv`, `fig1_msa.png` |
| `02_descriptives.R` | Summary statistics and brand comparisons | `anova_brand.csv`, `fig2_variation.png` |
| `03_variance_decomposition.R` | Variation between brands, bottles and tablets | `variance_decomposition.csv`, `variance_nested.csv`, `fig5_tests.png` |
| `04_control_charts.R` | X-bar and S charts, and the eight special-cause tests | `spc_tests.csv`, `fig3_control_charts.png` |
| `05_capability.R` | Cp, Cpk, Pp and Ppk with bootstrapped intervals | `capability.csv`, `fig4_capability.png`, `fig_capability_hist.png` |

## Data

`Measurements.csv` is the original recording sheet. It has nine bottle blocks side by side, with five header rows for bottle, brand, lot, measurer and measurement. `00_setup.R` turns it into `measurements_tidy.csv`, which has 540 rows:

| Column | Meaning |
|---|---|
| `brand`, `bottle`, `lot` | Product, bottle number (1–9), and the lot and expiry on the label |
| `measurer` | Which of the two readings (1 or 2) |
| `pill` | Tablet number within the bottle (1–30) |
| `weight` | Weight in mg, to 0.1 mg |
| `length`, `width` | Size in mm, to 0.01 mm |

One tablet (Amazon, Bottle 9, tablet 30) is excluded because its two weight readings were 41.3 mg apart. `tablets.csv` holds the remaining 269 tablets, with the two readings averaged.

## Limitations

- Each brand is represented by one manufacturing lot, so the results do not describe a brand's production overall.
- The ±5% limits are an assumed benchmark centered on each brand's own mean, not a verified specification. Centering them this way makes Cpk equal Cp and Ppk equal Pp.
- Tablets were not sampled in production order, so the control charts cannot show drift over time.
- We did not test acetaminophen content. Weight stands in for dose only if the ingredient is evenly mixed.
- In 18 of the 270 tablets, the two weight readings differ by more than the range-chart limit (6.04 mg). Only the one described above was excluded.

## Credits

by Alexandra Chase, Gabriel Czako, Dathy Pham, Isabel Wilmot and Samaa Zaman.

Methods and process control functions come from Timothy Fraser's Six Sigma course at Cornell University: [course repository](https://github.com/timothyfraser/sysen).
