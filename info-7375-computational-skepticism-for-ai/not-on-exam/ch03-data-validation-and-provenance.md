# Chapter 3: Data validation and the epistemic frame of a dataset: questions not on the exam

## MA-ch03.7

In a city, diseases A and B are independent of each other. A hospital admits people who have A or B (or both) and a small share of people who have neither. An analyst studies how A and B are related using only the hospital's admission records and finds a negative association. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Admission is a confounder of diseases A and B.
- [ ] B. Admission is a collider, a common effect of A and B.
- [ ] C. Analyzing just the admitted patients conditions on the collider and can create a spurious association, an example of Berkson's paradox.
- [ ] D. Adjusting for age and sex in a regression on the admission records removes the artifact.
- [ ] E. In the full population the association is absent, so the pattern in the admission records is an artifact of how patients enter the data.

**Key:** A=F B=T C=T D=F E=T

**Why:**

- A: A confounder is a common cause of two variables; admission is caused by them, not a cause of them.
- B: A collider is a variable influenced by two or more other variables.
- C: Conditioning on a collider opens a non-causal path between its causes, which is the mechanism of Berkson's paradox.
- D: Unrelated covariates do not undo the selection, which depends on A and B themselves.
- E: A spurious association is one that appears in the analyzed data but not in the population it is meant to describe.

**Source:** Collider bias and Berkson's paradox

**Not on the exam because:** causal graphs (collider, mediator, graph vocabulary)

## MA-ch03.17

Two annotators independently label the same items as toxic or not toxic, and the team computes agreement between them. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Observed agreement is the share of items given the same label by both annotators.
- [ ] B. Cohen's kappa adjusts observed agreement for agreement expected by chance.
- [ ] C. Kappa is usually higher than observed agreement because it adds credit for chance agreement.
- [ ] D. Disagreement between annotators establishes that the labeling guideline is flawed.
- [ ] E. Chance agreement depends on how often each annotator uses each label.

**Key:** A=T B=T C=F D=F E=T

**Why:**

- A: Observed agreement is a raw proportion of matching labels.
- B: Kappa measures agreement beyond what chance would produce.
- C: Kappa subtracts chance agreement, so it is lower than raw agreement.
- D: Disagreement can also come from ambiguous items, annotator error or legitimate differences in judgment.
- E: Expected agreement is computed from each annotator's label frequencies, so it is not fixed at one half.

**Source:** Inter-annotator agreement and Cohen's kappa

**Not on the exam because:** Cohen's kappa

## MA-ch03.9

A dataset has blank values in several columns. The standard missingness mechanisms are MCAR (missing completely at random), MAR (missing at random, given the observed data) and MNAR (missing not at random). Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Younger respondents skipping an income question more often, with skipping unrelated to income within age groups, is MAR.
- [ ] B. High earners skipping an income question because of how much they earn is MAR.
- [ ] C. Sensor readings lost at random moments, unrelated to the quantity measured, are MCAR.
- [ ] D. Tests on the observed data can confirm that missingness is MAR rather than MNAR given enough rows.
- [ ] E. A patient skipping a final visit because the measured condition has worsened is MNAR.

**Key:** A=T B=F C=T D=F E=T

**Why:**

- A: When missingness depends on an observed variable such as age, and on nothing further, the mechanism is MAR.
- B: Missingness driven by the unobserved value itself is MNAR.
- C: MCAR means the chance of a blank is independent of observed and unobserved values.
- D: MAR and MNAR differ in dependence on values that were not recorded, which the observed data cannot reveal.
- E: A blank caused by the value it hides is the defining case of MNAR.

**Source:** MCAR, MAR and MNAR

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-ch03.12

An analyst decides how to handle blanks in a numeric column and knows the mechanism that produced them. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Under MCAR, complete-case analysis (listwise deletion) gives an unbiased mean at the cost of precision.
- [ ] B. Multiple imputation creates one best completed dataset and discards the uncertainty about the filled values.
- [ ] C. Filling a categorical column with its mean is a meaningful imputation.
- [ ] D. When the largest values go missing because they are large, the mechanism is MAR and deletion leaves the mean unbiased.
- [ ] E. When missingness depends on an observed column, imputing within groups of that column reduces bias compared with deleting rows.

**Key:** A=T B=F C=F D=F E=T

**Why:**

- A: Under MCAR the complete rows are a random subset, so deletion loses information but not accuracy.
- B: Multiple imputation creates several completed datasets and pools the results so imputation uncertainty is carried through.
- C: A mean of categories has no meaning; the most frequent class or a model-based method is used instead.
- D: Values missing because of their size are MNAR, and deleting them leaves a truncated, biased sample.
- E: Under MAR, conditioning on the observed driver of missingness lets the imputation reflect the missing rows.

**Source:** Complete-case analysis and multiple imputation

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-ch03.34

A dataset of loan applicants has an income column with many blanks. A missingness plot shows that blanks are far more common among applicants under 25, and the blank rate does not differ by region or loan size. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A blank rate that differs by age rules out MCAR.
- [ ] B. The observed data distinguish MAR from MNAR by comparing blank rates across age groups.
- [ ] C. A sensitivity analysis varies the assumed link between missingness and the unobserved income to see how results change.
- [ ] D. Dropping the blank rows is the handling that fits MAR.
- [ ] E. MNAR means missingness depends on observed variables such as age.

**Key:** A=T B=F C=T D=F E=F

**Why:**

- A: MCAR requires blanks to be unrelated to observed variables, and age is observed.
- B: Telling MAR from MNAR requires knowing whether blanks depend on income itself, which was not recorded.
- C: Sensitivity analysis tests how conclusions hold under alternative assumptions about unobservable mechanisms.
- D: Under MAR, a method that uses age, such as imputation or stratified analysis, fits better than deletion.
- E: MNAR means missingness depends on the unobserved value; dependence on observed variables is MAR.

**Source:** Judging the missingness mechanism and sensitivity analysis

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-ch03.35

A team must treat a numeric predictor with 15% blank values before fitting a regression. They are comparing complete-case analysis, mean filling and multiple imputation. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Under MNAR, multiple imputation corrects bias without further assumptions.
- [ ] B. Multiple imputation assumes MAR given the variables in the imputation model.
- [ ] C. Complete-case analysis is also called listwise deletion.
- [ ] D. Mean filling assumes MCAR.
- [ ] E. Sensitivity analysis reports how results change under alternative assumptions about the missing values.

**Key:** A=F B=T C=T D=T E=T

**Why:**

- A: MNAR calls for explicit modeling of the missingness or sensitivity analysis, not a method that assumes MAR.
- B: Multiple imputation draws plausible values conditional on the observed variables in the model.
- C: Listwise deletion removes any row with a blank, which is the complete-case approach.
- D: Mean filling treats missing values as typical of the observed ones, which holds under MCAR.
- E: Sensitivity analysis shows how much conclusions depend on an untestable assumption.

**Source:** Choosing among missing-data treatments

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)
