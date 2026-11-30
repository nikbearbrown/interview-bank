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
