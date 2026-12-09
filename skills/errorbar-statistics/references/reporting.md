# Reporting results

A report a reviewer can check: what was compared, how big the difference is, how sure we are, and
how it was tested. With Errorbar, the result already holds the numbers and a methods sentence;
quote them rather than recomputing.

## The results sentence

Lead with the effect and its interval, then the test:

> Knockout mice gained 4.1 g less than wild type (95% CI 1.2 to 7.0 g; Welch's t test,
> t(13.6) = 3.04, P = 0.009; n = 8 mice per group).

- **Effect size in the outcome's units first**: a difference in means, a ratio of geometric means,
  a slope, an odds ratio, a hazard ratio, an EC50 with its interval. Add a standardized effect
  (Cohen's d, Hedges' g, η², r) where the field expects one.
- **The 95% confidence interval** of that effect.
- **The exact P value** to two significant figures (P = 0.009, P = 0.21), or P < 0.001. Never "P =
  0.000", "NS" alone, or stars alone in text.
- **The test statistic and its degrees of freedom** where the test has them.
- **n in experimental units** for each group, and what the unit was.

For more than two groups, give the overall test, then each planned comparison with its adjusted P
value and the difference's interval, and name the correction (Tukey, Dunnett, Holm, Benjamini-
Hochberg).

## Words that match the evidence

| The result | Write | Avoid |
| --- | --- | --- |
| P < α, interval excludes no effect | "X was higher than Y by ..." | "proved", "highly significant" |
| P ≥ α, wide interval | "The data did not detect a difference; the interval runs from -2 to 9 g, so a difference of up to 9 g cannot be ruled out" | "no difference", "X had no effect" |
| P ≥ α, narrow interval inside a pre-set margin | "X and Y were equivalent within ±1 g (TOST, P = 0.01)" | |
| P just above α | Report it like any other P value | "trend towards significance", "marginally significant" |

## Exploratory analyses

Name the primary test, then list every other test run on the same groups, labelled exploratory,
with its result. With Errorbar, the rigor report lists them (`rigor.earlier`). Write, for example:

> As an exploratory analysis, a Mann-Whitney test gave P = 0.04. It was run after the primary
> Welch's t test (P = 0.07) and is not corrected for that.

## Exclusions

State how many values were excluded, from which groups, why, and the result with every value
included (Errorbar's `with_all`).

## The methods paragraph

Errorbar's `methods` field gives one sentence per analysis. A full paragraph adds:

- The software and its version or the date of the analysis (the Errorbar app's Write methods
  names its build), and that the analysis was chosen before the data were examined, when that is
  true.
- The experimental unit and how technical replicates were combined (averaged per unit, or a
  nested or mixed model).
- The test, its options (two-sided, Welch, the correction for multiple comparisons) and α.
- How assumptions were checked and what was done about them.
- How outliers and missing values were handled.

## Figure legends

Every legend says:

- What each point is (one mouse, one culture) and n per group.
- What the bar or line is (mean, median) and what the error bars are (SD, SEM or 95% CI). SD shows
  the spread of the data; a 95% CI shows the uncertainty of the mean. SEM alone is rarely the best
  choice.
- Which test gave the P values or stars, the correction, and what the stars mean
  (* P < 0.05, ** P < 0.01, *** P < 0.001), or the exact P values on the brackets.

## A plain-language summary

End with one or two sentences for the person, in their terms: what the experiment found, how
certain it is, and what would make it more certain (more animals, a planned replication). Keep
claims to what the design supports: a correlation does not show cause, and a result in cells does
not show the same in animals.
