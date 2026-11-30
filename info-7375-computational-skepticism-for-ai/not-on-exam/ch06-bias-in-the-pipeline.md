# Chapter 6: Bias, where it enters and who is responsible: questions not on the exam

## MA-ch06.29

Two annotators label 100 clinical notes. They agree on 90, and each calls 90% of the notes positive. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Cohen's kappa corrects observed agreement for the agreement expected by chance.
- [ ] B. Kappa can be low even when raw agreement is high.
- [ ] C. Inter-annotator agreement measures consistency of labelling, not validity.
- [ ] D. Chance agreement is high when one category dominates, so kappa falls below raw agreement.
- [ ] E. Agreement between annotators is a measure of label validity.

**Key:** A=T B=T C=T D=T E=F

**Why:**

- A: Kappa is observed agreement minus chance agreement, scaled by the maximum possible improvement over chance.
- B: A dominant category inflates chance agreement, which lowers kappa.
- C: Annotators can agree with each other and share the same systematic error.
- D: A skewed class balance inflates the chance term.
- E: Validity asks whether labels capture the true condition, which agreement does not show.

**Source:** Cohen's kappa and label validity

**Not on the exam because:** Cohen's kappa

## MA-ch06.36

An analyst adjusts a comparison for a variable that is influenced by both the treatment and the outcome, and separately for a variable lying on the path from treatment to outcome. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Conditioning on a collider can create a spurious association between its causes.
- [ ] B. Adding more adjustment variables reduces bias whatever their causal role.
- [ ] C. A variable with arrows pointing into it from two other variables is a collider.
- [ ] D. A mediator lies on the path from treatment to outcome, so adjusting for it blocks part of the effect.
- [ ] E. A confounder is a variable caused by the treatment.

**Key:** A=T B=F C=T D=T E=F

**Why:**

- A: Adjusting for a common effect opens a path that was closed.
- B: Adjusting for colliders or mediators can introduce or block real paths.
- C: A collider is a common effect of two variables.
- D: Mediators carry the effect, and conditioning on them removes that part.
- E: A confounder is a cause of both treatment and outcome, and a variable caused by treatment is a mediator or descendant.

**Source:** Collider, mediator and adjustment

**Not on the exam because:** causal graphs (collider, mediator, graph vocabulary)
