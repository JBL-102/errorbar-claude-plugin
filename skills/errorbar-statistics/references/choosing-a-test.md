# Choosing a test

The same decisions Errorbar's test advisor makes, for when the advisor is not connected. Find the
row whose design matches the answers from step 1, then read across. The Errorbar column gives the
analysis id and options to pass to `errorbar_run_analysis` when Errorbar is connected.

Three answers decide most choices: the **kind of outcome**, whether groups are **matched**, and
whether there are **several measurements per experimental unit**. When the last one is yes, read
the nested rows first: they override the rest.

## A measurement per unit, compared between groups

| Design | Primary test | Errorbar | If the data argue otherwise |
| --- | --- | --- | --- |
| One group against a known value | One-sample t test | `one_sample` with `mu` | Wilcoxon signed-rank (same analysis) |
| Two independent groups | Welch's t test | `ttest`, `welch: true` | Positive and right-skewed: `lognormal: true` (ratio of geometric means). Otherwise skewed: Mann-Whitney, `mann_whitney` |
| Two matched groups (before and after, paired by litter or day) | Paired t test | `ttest`, `paired: true` | Skewed differences: Wilcoxon matched-pairs, `wilcoxon` |
| Three or more independent groups, every pair compared | One-way ANOVA with Tukey's comparisons | `anova1`, `posthoc: "tukey"` | Unequal spreads: Welch's ANOVA with Games-Howell, `welch_anova`. Skewed: `lognormal: true`, or Kruskal-Wallis with Dunn's, `kruskal` |
| Three or more independent groups, each against one control | One-way ANOVA with Dunnett's comparisons | `anova1`, `posthoc: "dunnett"`, `control` | As above |
| Three or more matched conditions (each subject in every one) | Repeated-measures ANOVA (a mixed model when values are missing) | `rm_anova` | Skewed: Friedman with Dunn's, `friedman` |
| Two factors (genotype and treatment) | Two-way ANOVA | `anova2` | Skewed: aligned rank transform ANOVA, `art_anova` |
| Two factors, one of them measured repeatedly on each subject | Two-way repeated-measures ANOVA | `anova2`, `matching: "columns"` (each row's subjects measured in every column) or `matching: "rows"` | Missing values: linear mixed model, `lmm` |
| Independent groups adjusted for a baseline measured on each unit | ANCOVA | `ancova` (multiple-variables table) | Without the baseline: the plain test above |
| Several measurements per unit (cells per animal, wells per culture) | Nested comparison: a mixed model with the unit as a random effect, or the unit means compared | `nested` | Several factors or covariates: `lmm` with `subjectVar` |
| The same comparison on thousands of rows (genes, proteins) | One test per row with false discovery rate control | `multiple_t` | Small n per row: moderated t, `tTest: "moderated"` |
| Showing that two groups are the same within a margin | Equivalence test (TOST) | `tost` with a margin | |

Notes:

- Welch's t test is the default for two groups: it does not assume equal variances and loses
  almost nothing when they are equal.
- Choose between every-pair and against-control comparisons from the question, before seeing the
  data. Comparing only the pairs of interest (`selectedPairs`) gives more power than every pair.
- A rank test answers a different question (whether values tend to be larger) from a t test (a
  difference in means). Prefer logarithms for multiplicative data, and report the rank test's
  question in words.

## Curves over dose, concentration or time

| Goal | Analysis | Errorbar |
| --- | --- | --- |
| Dose-response: EC50 or IC50 and Hill slope | Four-parameter logistic fit | `nonlin`, `model: "conc4"` (or a log-dose model) |
| Compare EC50s between curves | Global fit with shared parameters, or a ratio of EC50s | `ec50_compare` |
| Read unknowns off a standard curve (ELISA, BCA) | Four-parameter logistic, usually weighted 1/Y² | `nonlin`, `model: "4pl"`, `weighting: "1/y2"`, `unknowns` |
| A straight line | Linear regression | `linreg`; compare lines with `compare_lines` |
| Summarise each curve by its area | Area under the curve, then compare areas between groups | `auc` |
| Growth curves (OD over time per well) | Growth rate, lag and doubling time per well | `growth_curves` |
| Concentration over time after a dose | Non-compartmental pharmacokinetics | `pk_nca` |
| Measurements over time on the same subjects, compared between groups | A mixed model, not a t test at each time point | `lmm` (or `mmrm` for fixed visits) |

## Two measurements on each unit

| Goal | Analysis | Errorbar |
| --- | --- | --- |
| How strongly they move together | Pearson correlation (Spearman for ranks or curved relations) | `correlation` |
| Predict one from the other | Linear regression | `linreg` |
| Several pairs from each subject | Repeated-measures correlation | `rmcorr` |
| Holding other variables constant | Partial correlation | `partial_corr` |

## Counts in categories

| Design | Analysis | Errorbar |
| --- | --- | --- |
| Groups by outcome (a 2 x 2 or larger table) | Fisher's exact test for small counts, chi-square otherwise; report the odds ratio or risk difference | `contingency` |
| One proportion against a value | Binomial test | `binomial_test` |
| Matched yes/no on the same subjects | Cochran's Q with Holm-adjusted pairs (with two conditions it equals McNemar's test) | `cochran_q`; for two conditions as a 2 x 2 table of pairs, `mcnemar` |
| Tables stratified by litter, centre or batch | Cochran-Mantel-Haenszel | `cmh` |
| Ordered groups (doses) and a yes/no outcome | Chi-square test for trend | `chi2_trend` |

## Time to an event

| Goal | Analysis | Errorbar |
| --- | --- | --- |
| Compare survival curves | Kaplan-Meier with the log-rank test; hazard ratio with its CI | `survival`, `cox: true` |
| Adjust for other variables | Cox regression | `coxreg` |
| Competing events | Cumulative incidence with Gray's test | `cuminc` |

## An outcome explained by several predictors

Pick the regression by what the outcome is:

| Outcome | Analysis | Errorbar |
| --- | --- | --- |
| A measurement | Multiple linear regression | `mlr` |
| Yes or no | Logistic regression | `logistic` |
| A count | Poisson regression; negative binomial when the counts vary more than Poisson allows | `poisson`, `negbin` |
| Ordered categories | Ordinal regression | `ordinal` |
| Unordered categories | Multinomial regression | `multinomial` |
| Any of these, with repeated measures or clusters | Mixed model | `lmm` (measurement), `glmm` (yes/no, counts) |

## Agreement

| Goal | Analysis | Errorbar |
| --- | --- | --- |
| Two methods measuring the same samples | Bland-Altman limits of agreement | `bland_altman`; also `passing_bablok` or `deming` |
| A single number for how well two methods agree | Lin's concordance correlation | `ccc` |
| Two raters classifying | Cohen's kappa | `kappa` |
| Three or more raters classifying | Fleiss' kappa | `fleiss_kappa` |
| Raters giving scores, or repeat measurements | Intraclass correlation | `icc`; with missing ratings, `kripp_alpha` |

A correlation is not agreement: two methods can correlate perfectly and still differ by a constant.

## Many variables per sample

| Goal | Analysis | Errorbar |
| --- | --- | --- |
| Main patterns | PCA | `pca` |
| Natural groups | Clustering, clustered heat map | `clusters`, `heatmap` |
| Separate known groups | PLS-DA or LDA | `plsda`, `lda` |
| Overlap of gene lists | Venn and UpSet with overlap tests | `gene_overlap` |
| Enrichment of a gene list, or a ranked list | Over-representation, GSEA | `ora`, `gsea` |
| Microbiome diversity | Alpha and beta diversity | `alpha_diversity`, `beta_diversity` |
| Daily rhythms | Cosinor, or a rhythm scan over many rows | `cosinor`, `rhythm_scan` |

## Everything else

Errorbar has about 150 analyses, including Bayesian versions of the common tests, psychology
(factor analysis, SEM, mediation, IRT), clinical (diagnostic accuracy, propensity scores),
ecology and chemistry methods. With Errorbar connected, `errorbar_list_analyses` lists them all
with their options. When a design fits none of these rows, say so and name what is unusual about
it, rather than picking the nearest row.
