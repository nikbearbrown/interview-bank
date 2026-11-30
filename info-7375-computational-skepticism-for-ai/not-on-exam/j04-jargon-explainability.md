# Jargon test: explainability: questions not on the exam

## MA-jargon.46

A heat map highlights regions of a chest X-ray that drove a classifier's output. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A saliency map is a counterfactual explanation.
- [ ] B. A highlighted region shows where the disease is located in the patient.
- [ ] C. An attribution method assigns each input feature a share of a prediction.
- [ ] D. Shapley values are one kind of attribution method.
- [ ] E. A saliency map shows which input regions most affect the model's output score.

**Key:** A=F B=F C=T D=T E=T

**Why:**

- A: A counterfactual describes an altered input that flips the outcome; a saliency map scores existing inputs.
- B: The map describes the model's reliance, not the patient's biology.
- C: Attribution divides a prediction among inputs.
- D: Shapley values attribute a prediction to features using a game-theoretic definition.
- E: Saliency is a sensitivity of the output to the input.

**Source:** Saliency and attribution

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-jargon.51

An analyst lists four explanation tools: LIME, SHAP, permutation importance and a partial dependence plot, and asks which is which. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. SHAP assigns attributions based on Shapley values.
- [ ] B. A partial dependence plot is a local explanation of one prediction.
- [ ] C. Permutation importance measures how much performance drops when one feature is shuffled.
- [ ] D. LIME fits a local surrogate on perturbed points near one input.
- [ ] E. Integrated gradients is a global surrogate model.

**Key:** A=T B=F C=T D=T E=F

**Why:**

- A: SHAP is the Shapley value attribution method.
- B: It averages over many rows to show an input's average effect, a global view.
- C: It is a global importance measure based on shuffling.
- D: LIME is a local surrogate method.
- E: Integrated gradients is an attribution method that accumulates gradients along a path from a baseline.

**Source:** Named explanation methods

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)
