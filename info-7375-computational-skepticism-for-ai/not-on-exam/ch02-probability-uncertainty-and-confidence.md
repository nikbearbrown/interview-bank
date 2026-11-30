# Chapter 2: Probability, uncertainty and the confidence illusion: questions not on the exam

## MA-ch02.31

A reliability diagram shows four bins as pairs (mean predicted probability, observed fraction of positives): (0.15, 0.22), (0.45, 0.47), (0.75, 0.62), (0.95, 0.80). Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A reliability diagram plots observed frequency against mean predicted probability by bin.
- [ ] B. A point above the diagonal at low predicted probability shows the model understates risk in that bin.
- [ ] C. A curve that rises with predicted probability establishes that the model is calibrated.
- [ ] D. Points below the diagonal at high predicted probability indicate overconfidence.
- [ ] E. Small bins give noisy observed frequencies, so bin counts or intervals belong alongside the points.

**Key:** A=T B=T C=F D=T E=T

**Why:**

- A: A calibrated model lies near the diagonal.
- B: Events occur more often than predicted.
- C: A rising curve shows sensible ranking; calibration needs points near the diagonal.
- D: Stated probabilities exceed observed frequencies there.
- E: Sampling noise grows as the number of cases per bin falls.

**Source:** Reliability diagram and overconfidence

**Not on the exam because:** the reliability diagram

## MA-ch02.32

An evaluation reports a single expected calibration error (ECE) for a classifier, with predictions grouped into bins. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. ECE is the misclassification rate at a 0.5 cutoff.
- [ ] B. ECE is the count-weighted mean absolute gap between mean predicted probability and observed frequency across bins.
- [ ] C. A perfectly calibrated model has a measured ECE of zero on a finite test set.
- [ ] D. Maximum calibration error is the count-weighted average of the bin gaps.
- [ ] E. ECE does not depend on the number and placement of bins.

**Key:** A=F B=T C=F D=F E=F

**Why:**

- A: ECE measures probability gaps, not classification errors.
- B: Weighting by bin count makes ECE an average over cases.
- C: Sampling noise gives a positive expected ECE even for a perfectly calibrated model.
- D: Maximum calibration error is the largest gap among the bins, not a weighted average.
- E: Different binning schemes give different ECE values.

**Source:** Expected and maximum calibration error

**Not on the exam because:** ECE versus MCE is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-ch02.33

A classifier reports confidence 0.90 for every held-out case. Group X is 80% correct and group Y is 100% correct, in equal numbers. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Pooled calibration implies each group is calibrated.
- [ ] B. A pooled calibration check suffices to show each group is calibrated.
- [ ] C. A single global rescaling fitted on the pooled data would find nothing to correct.
- [ ] D. Overconfidence means stated confidence is below observed accuracy.
- [ ] E. Pooled calibration at 0.90 coexists with overconfidence for group X and underconfidence for group Y.

**Key:** A=F B=F C=T D=F E=T

**Why:**

- A: The pooled average can be correct while each group is miscalibrated.
- B: Calibration should be checked within subgroups because offsetting errors hide in the aggregate.
- C: The pooled point already lies on the diagonal.
- D: Overconfidence is stated confidence above observed accuracy.
- E: Opposite gaps average out in the pool.

**Source:** Subgroup calibration

**Not on the exam because:** aggregate versus subgroup calibration is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)
