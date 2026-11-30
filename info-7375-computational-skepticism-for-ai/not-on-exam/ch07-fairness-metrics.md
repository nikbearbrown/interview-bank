# Chapter 7: Fairness metrics: questions not on the exam

## MA-ch07.23

In a causal graph, a protected attribute A affects a credential E, which feeds a predictor, and unobserved background factors U affect E. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Path-specific fairness allows some paths from the attribute to the prediction and blocks others.
- [ ] B. A counterfactual evaluation holds the background factors U fixed.
- [ ] C. A counterfactual is a quantity observed directly in the data.
- [ ] D. E is a confounder of A and the prediction.
- [ ] E. E is a mediator on the path from A to the prediction.

**Key:** A=T B=T C=F D=F E=T

**Why:**

- A: It treats paths differently according to a judgment about which are acceptable.
- B: The same individual is considered under a different attribute value.
- C: It concerns a hypothetical alternative that is not observed.
- D: A confounder is a common cause of two variables, which E is not here.
- E: A mediator lies on a path between a cause and an outcome.

**Source:** Causal graph vocabulary

**Not on the exam because:** causal graphs (collider, mediator, graph vocabulary)
