# Foundations (probability and statistics for skeptics): questions not on the exam

## MA-3.4

A team tests 20 prompt variants against a baseline, each at significance level 0.05, and none truly differs. Which statements use the terms correctly? Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. The family-wise error rate is the expected share of false findings among the discoveries.
- [ ] B. The false discovery rate is the expected proportion of false findings among the results declared significant.
- [ ] C. Testing 20 variants and reporting the best raw p-value is a multiple comparisons (multiplicity) problem.
- [ ] D. The Benjamini–Hochberg procedure controls the family-wise error rate.
- [ ] E. The Bonferroni correction divides the significance level by the number of tests.

**Key:** A=F B=T C=T D=F E=T

**Why:**

- A: That describes the false discovery rate; the family-wise error rate is the probability of at least one false positive.
- B: It is a weaker guarantee than controlling the family-wise error rate.
- C: The chance of at least one false positive grows with the number of tests.
- D: Benjamini–Hochberg controls the false discovery rate; Bonferroni and Holm control the family-wise error rate.
- E: With 20 tests the per-test threshold becomes 0.05 / 20 = 0.0025.

**Source:** Multiple comparisons, Bonferroni, family-wise error rate, false discovery rate

**Not on the exam because:** FWER versus FDR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-4.1

A survey records age for each respondent and asks for income, which some respondents leave blank. Which statements use the missingness terms correctly? Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Missing not at random (MNAR) means missingness depends on the unobserved value itself, such as higher earners skipping because of income.
- [ ] B. Whether income is missing not at random can be confirmed from the observed values alone.
- [ ] C. Higher earners skipping the income question because of their income is missing at random.
- [ ] D. Missing completely at random (MCAR) means missingness is unrelated to the observed variables and to the unobserved values.
- [ ] E. Missing at random (MAR) means missingness depends on observed variables, such as older respondents skipping more often, and not on the missing value itself.

**Key:** A=T B=F C=F D=T E=T

**Why:**

- A: The reason for the gap is the very value that is absent.
- B: The observed data cannot reveal dependence on unobserved values; it takes outside knowledge or assumptions.
- C: Missingness driven by the value itself is MNAR, not MAR.
- D: MCAR is the least problematic missingness mechanism.
- E: Conditioning on the observed variable removes the dependence.

**Source:** MCAR, MAR, MNAR

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-4.6

A hospital estimates 30-day readmission from follow-up calls that reach only part of the patients; poorer-health patients are reached less often, and health status is recorded for each patient. Which statements use the terms correctly? Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Complete-case analysis (listwise deletion) is justified when the missingness is MCAR, meaning unrelated to the data.
- [ ] B. When missingness depends on a recorded variable such as health status, weighting or imputing within strata can correct the bias.
- [ ] C. Dropping the incomplete rows gives an unbiased estimate when missingness depends on health status.
- [ ] D. Under MNAR, a sensitivity analysis shows how conclusions change under different assumptions about the missingness mechanism.
- [ ] E. A missingness indicator is a technique that makes MNAR data identifiable from the observed values.

**Key:** A=T B=T C=F D=T E=F

**Why:**

- A: Dropping incomplete rows leaves an unbiased subsample only under MCAR.
- B: Inverse probability weighting and stratified imputation use the observed variable.
- C: Under MAR, complete-case analysis is biased because the reached patients differ from the rest.
- D: The observed data cannot settle the mechanism, so assumptions are varied.
- E: A missingness indicator is a column that records which values were missing; it does not make the mechanism identifiable.

**Source:** Complete-case analysis, inverse probability weighting, sensitivity analysis, missingness indicator

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)
