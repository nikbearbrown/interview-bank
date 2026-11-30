# Chapter 5: Model explainability: questions not on the exam

## MA-ch05.2

An analyst holds a trained classifier and asks four questions. Q1: for one applicant, how is the gap between the score and the average score divided among the inputs? Q2: for one denied applicant, what small input change would flip the decision? Q3: near one applicant, what simple model approximates the classifier? Q4: across a held-out set, how much does accuracy fall when one input column is shuffled? Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Q4 is answered by permutation importance, which is a global measure.
- [ ] B. Q2 is answered by a Shapley value.
- [ ] C. Q2 is answered by a counterfactual explanation.
- [ ] D. Q3 is answered by fitting a local surrogate model, as LIME does.
- [ ] E. Q1 is answered by a feature attribution such as a Shapley value.

**Key:** A=T B=F C=T D=T E=T

**Why:**

- A: Permutation importance is the performance drop when a column is shuffled, summarized over a data set.
- B: Q2 is answered by a counterfactual explanation; Shapley values divide a gap, they do not search for a flip.
- C: A counterfactual explanation names a changed input set that would reverse the decision.
- D: A local surrogate is a simple model fitted to the classifier's outputs near one input.
- E: An attribution splits the difference between one prediction and a reference prediction across inputs.

**Source:** Matching questions to methods

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.4

A lender explains one denial with Shapley values and finds that the main reason changes when the explanation is measured against a different reference group. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Comparing with approved applicants and comparing with the whole population ask different questions, so the top reason can differ.
- [ ] B. By efficiency, the values sum to the applicant's prediction minus the reference's expected prediction.
- [ ] C. Shapley values depend on the model alone, so the choice of reference leaves the values unchanged.
- [ ] D. The reference is part of what a Shapley explanation says, since the values describe a gap from the reference prediction.
- [ ] E. A different top reason across references is a property of the contrast chosen and does not mean the model changed.

**Key:** A=T B=T C=F D=T E=T

**Why:**

- A: Each reference defines a different contrast, such as why denied rather than approved.
- B: Efficiency fixes the total that the attributions must split.
- C: The value function is built from the reference, so a different reference changes the values.
- D: Shapley values split the difference between the prediction and the expected prediction under the reference.
- E: The model is fixed; the reference supplies the comparison.

**Source:** Reference (baseline) in Shapley values

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.5

A data scientist lists four properties that a feature attribution can satisfy: efficiency, symmetry, dummy and additivity. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Satisfying these properties shows that the attributions are causal effects of the inputs in the world.
- [ ] B. Efficiency means the attributions sum to the prediction minus the baseline prediction.
- [ ] C. Symmetry means an input listed earlier in the feature vector receives the larger value.
- [ ] D. Additivity means the attributions for a sum of two models equal the sums of the models' attributions.
- [ ] E. The dummy property means an input that makes no difference to the output receives a value of zero.

**Key:** A=F B=T C=F D=T E=T

**Why:**

- A: The properties constrain how credit is divided among inputs of the model, not what happens under intervention.
- B: Efficiency says the whole gap is distributed with nothing left over.
- C: Symmetry says inputs that play interchangeable roles receive equal values; list order is irrelevant.
- D: Attribution of a combined model decomposes into the parts' attributions.
- E: A null input earns no credit.

**Source:** Shapley axioms

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.6

A colleague says: "SHAP is the unique attribution method with efficiency, symmetry, dummy and additivity, so it is the correct way to explain a model." Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. For a fixed value function, the Shapley value is the unique allocation satisfying efficiency, symmetry, dummy and additivity.
- [ ] B. Satisfying the properties makes sampling estimates of Shapley values free of estimation error.
- [ ] C. The value function, meaning how a subset of inputs is valued, is a different choice from the allocation rule.
- [ ] D. The four properties also fix the value function, so the choice between marginal and conditional valuation is already settled.
- [ ] E. The properties show that the attribution answers the question a given user wants answered.

**Key:** A=T B=F C=T D=F E=F

**Why:**

- A: This is the uniqueness result for the allocation rule.
- B: Sampled estimates have variance even though the target quantity is well defined.
- C: Marginal and conditional value functions give different Shapley values under the same rule.
- D: The value function is a separate modeling choice that the axioms do not determine.
- E: Uniqueness of the rule says nothing about whether the explanation fits the purpose.

**Source:** Value function versus allocation rule

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.8

Two columns in a data set are exact copies of each other. Three models, one using the first column, one using the second, and one using both equally, give identical predictions on every row, yet their attributions differ. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Two columns that are exact copies are an extreme case of multicollinearity.
- [ ] B. Shapley values split credit equally between exact copies regardless of what the model reads.
- [ ] C. A model that gives the second copy a value of zero shows that the second copy carries no information about the outcome.
- [ ] D. A zero attribution means the model does not use the input, which differs from the input being uninformative about the outcome.
- [ ] E. Models with identical predictions on the observed rows can receive different attributions.

**Key:** A=T B=F C=F D=T E=T

**Why:**

- A: Multicollinearity means inputs are strongly correlated, so their separate roles are hard to identify.
- B: Credit follows the model's use; a model reading one copy credits that one under the marginal version.
- C: The copy carries the same information; the model simply does not read it.
- D: Use by the model and information in the data are different properties.
- E: Attribution describes how the model reads its inputs, not the predictions alone.

**Source:** Attribution versus information in the data

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.9

A team averages two models' predicted probabilities to form an ensemble and asks how to explain the ensemble. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Averaging two models makes the attributions of the ensemble zero when the members disagree about an input.
- [ ] B. Additivity says the ensemble's attribution equals the larger of the two models' attributions.
- [ ] C. The ensemble's attributions sum to its prediction minus its average prediction, by efficiency.
- [ ] D. The ensemble's attribution for an input equals the average of the two models' attributions, by additivity.
- [ ] E. The ensemble's attributions need a fresh computation because they are not obtainable from the two models' attributions.

**Key:** A=F B=F C=T D=T E=F

**Why:**

- A: Disagreement shrinks the averaged value only partly; it does not cancel to zero.
- B: Additivity is linear combination, not a maximum.
- C: Efficiency applies to the ensemble as it does to each member.
- D: Attributions of a sum or average decompose into the parts' attributions.
- E: Additivity makes the combination direct when the same reference is used.

**Source:** Additivity of attributions

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.10

An analyst computes exact Shapley values by evaluating the model on subsets of the input features, called coalitions. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. TreeSHAP ignores the tree structure and enumerates the coalitions one by one.
- [ ] B. KernelSHAP is model-specific and needs the model's internal weights.
- [ ] C. Exact computation grows exponentially with the number of inputs because the number of coalitions doubles with each added input.
- [ ] D. Averaging marginal contributions over random feature orderings gives a sampling (Monte Carlo) estimate of Shapley values.
- [ ] E. The cost of exact computation grows linearly with the number of inputs.

**Key:** A=F B=F C=T D=T E=F

**Why:**

- A: TreeSHAP uses the tree structure to avoid full enumeration.
- B: KernelSHAP is model-agnostic and needs only the model's outputs.
- C: With n inputs there are 2 to the power n coalitions.
- D: Permutation sampling trades exactness for speed.
- E: Exact enumeration is exponential, which is why approximations are used.

**Source:** Computing Shapley values

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.11

A model predicts y as s times x, where s is a binary input equal to +1 for half the customers and -1 for the others, independent of x. A partial dependence plot for x comes out flat. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Partial dependence plots show causal effects of x even when x is correlated with other inputs.
- [ ] B. The partial dependence plot is the average of the individual conditional expectation (ICE) curves.
- [ ] C. Opposite-sloping ICE curves can average to a flat partial dependence plot, hiding the interaction with s.
- [ ] D. A flat partial dependence plot shows that x has no influence on individual predictions.
- [ ] E. ICE plots are a global summary and partial dependence plots are local.

**Key:** A=F B=T C=T D=F E=F

**Why:**

- A: Averaging over unrealistic combinations can mislead, and the plot describes the model, not causation.
- B: PDP is the pointwise mean of the ICE curves.
- C: Averaging conceals heterogeneity across instances.
- D: Individual predictions still change with x; the average hides it.
- E: ICE curves are per instance (local); the PDP averages them (global).

**Source:** Partial dependence versus ICE

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.12

A team reports importance scores for a random forest. Permutation importance is computed on held-out data, and the forest also reports impurity-based importance. One input is a random customer ID, and two other columns are copies of each other. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Impurity-based importance is measured on held-out data.
- [ ] B. With two copies of the same information, shuffling one column can understate reliance, because the model can use the other copy.
- [ ] C. Impurity-based importance can favour inputs with many distinct values, such as an ID, because they offer more candidate splits.
- [ ] D. Permutation importance is the drop in model performance when one input column is shuffled.
- [ ] E. A positive permutation importance shows that the input has a causal effect on the real-world outcome.

**Key:** A=F B=T C=T D=T E=F

**Why:**

- A: Impurity-based importance totals split gains on the training data.
- B: Correlated inputs share credit, so single-column permutation importance is diluted.
- C: High-cardinality inputs can earn importance by fitting noise.
- D: Shuffling breaks the link between the column and the label, and the score drop measures reliance.
- E: Permutation importance measures reliance by the model, which is predictive, not causal.

**Source:** Permutation versus impurity-based importance

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.14

A researcher compares plain gradient saliency with integrated gradients (IG) on the model f(x1, x2) equal to the sum x1 + x2 capped at 1, at the input (1, 1) with baseline (0, 0). Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. The choice of baseline can change IG attributions, so the baseline is part of the explanation.
- [ ] B. A plain gradient saliency map satisfies completeness.
- [ ] C. A gradient can be near zero where the output is saturated, so a saliency map can miss an input that matters.
- [ ] D. Integrated gradients attribute by integrating the gradient along a path from a baseline to the input.
- [ ] E. Completeness means the attributions sum to the output at the input minus the output at the baseline.

**Key:** A=T B=F C=T D=T E=T

**Why:**

- A: A different baseline gives a different path and different values.
- B: Plain gradients do not sum to the change in output; IG was built to fix this.
- C: Gradient saturation hides influence in flat regions.
- D: IG accumulates gradient along the straight-line path.
- E: This is the IG counterpart of efficiency.

**Source:** Integrated gradients and completeness

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.15

A team tests a saliency-map method for a chest X-ray classifier by recomputing the maps after replacing the trained weights with random weights (model randomization) and after retraining on shuffled labels (data randomization). The maps barely change. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Maps that stay the same with random weights show the method is insensitive to what the model learned.
- [ ] B. A method whose maps act like an edge detector whichever model is used is describing the image, not the model.
- [ ] C. Passing both randomization tests is sufficient to establish that a method is faithful.
- [ ] D. Radiologists approving the maps is a test of faithfulness.
- [ ] E. Retraining on shuffled labels is called a data randomization test.

**Key:** A=T B=T C=F D=F E=T

**Why:**

- A: An explanation of a trained model should differ from that of an untrained model.
- B: An explanation insensitive to the model fails the sanity checks.
- C: These are necessary sanity checks, not proof of faithfulness.
- D: Approval measures plausibility, not whether the maps reflect the model.
- E: It checks whether maps depend on the relation between inputs and labels.

**Source:** Sanity checks for saliency maps

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.16

Two attribution methods, P and Q, rank pixels of chest X-rays. A deletion test replaces the top-ranked pixels with a grey value and measures how far the classifier's predicted probability falls, with a random ranking as the comparison. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A large drop after deleting a region shows that the region causes the disease in patients.
- [ ] B. A deletion test measures how plausible the highlighted regions look to a clinician.
- [ ] C. Replacing pixels can create images unlike the training data, so some of the drop can reflect the replacement rather than importance.
- [ ] D. A drop just slightly larger than the random-ranking drop is strong evidence of faithfulness.
- [ ] E. A deletion test removes the highest-ranked features and checks whether the model's output falls.

**Key:** A=F B=F C=T D=F E=T

**Why:**

- A: The drop shows model sensitivity, not a causal role in the patient.
- B: Plausibility is a human rating; a deletion test checks model behavior.
- C: This is the out-of-distribution problem of perturbation-based tests.
- D: The random ranking is the baseline, and a small gap is weak evidence.
- E: A faithful ranking should identify features the model relies on.

**Source:** Deletion test

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.21

A manager runs LIME twice on the same input of a deterministic classifier and gets different top features. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. The overlap of top-k feature sets across runs, such as the Jaccard similarity, quantifies stability.
- [ ] B. Drawing more perturbed samples typically reduces run-to-run variation.
- [ ] C. The variation shows that the classifier returns different outputs for the same input.
- [ ] D. The variation comes from the random sampling of perturbed points, which makes the explanation unstable.
- [ ] E. Picking the run whose features look most sensible is cherry-picking, not a way to settle the disagreement.

**Key:** A=T B=T C=F D=T E=T

**Why:**

- A: Jaccard similarity is the size of the intersection over the size of the union.
- B: A larger sample reduces randomness in the fitted surrogate.
- C: The classifier is deterministic; the sampling inside the explainer varies.
- D: LIME's surrogate is fitted to random samples.
- E: Selecting by plausibility ignores the evidence about instability.

**Source:** Instability of LIME

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.22

LIME fits a weighted linear model to the classifier's outputs on synthetic points sampled around one input, and the weighted R-squared of the fit is low. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A well-fitting local surrogate describes the classifier far from the input.
- [ ] B. Because LIME applies to many kinds of classifier, its coefficients are faithful regardless of the fit.
- [ ] C. Independently perturbed points are guaranteed to resemble real data.
- [ ] D. Widening the neighborhood improves how well a linear model fits the classifier's local behavior.
- [ ] E. A low weighted R-squared signals low fidelity: the surrogate reproduces little of the classifier's local behavior.

**Key:** A=F B=F C=F D=F E=T

**Why:**

- A: The explanation is local; fit near one input says nothing about distant regions.
- B: Model-agnostic does not mean faithful; fit quality must be checked.
- C: Independent perturbation can create unrealistic, out-of-distribution points.
- D: A wider region is more nonlinear; a narrower one fits better but covers less.
- E: Fidelity is how closely the surrogate matches the model near the input.

**Source:** Fidelity of a local surrogate

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.36

A team must report importance for a random-forest model of loan default using three tools: impurity-based importance, permutation importance on held-out data, and the mean absolute Shapley value. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. The mean absolute Shapley value summarizes the typical size of an input's contribution to predictions.
- [ ] B. Different importance measures answer different questions, so they can rank inputs differently.
- [ ] C. The mean absolute Shapley value shows whether an input raises or lowers predictions on average.
- [ ] D. Permutation importance measures how large an input's contribution to the predictions is, not its effect on accuracy.
- [ ] E. Permutation importance is computed from the training-time splits of the trees.

**Key:** A=T B=T C=F D=F E=F

**Why:**

- A: Taking absolute values and averaging over rows gives a global magnitude.
- B: One measures split gain, one measures performance loss, one measures contribution size.
- C: The absolute value discards direction.
- D: It measures the effect on performance; contribution size is what Shapley magnitudes measure.
- E: Permutation importance uses performance after shuffling, ideally on held-out data.

**Source:** Choosing an importance measure

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.39

In a model, the output rises only when inputs A and B are both present, and input C never changes the output. A team explains the output with Shapley values. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Shapley values divide the joint contribution of interacting inputs between them.
- [ ] B. An interaction means the effect of one input depends on the value of another.
- [ ] C. An input's marginal contribution depends on which other inputs are already present, so Shapley values average over orderings.
- [ ] D. An input with no effect alone can still have a nonzero Shapley value through interactions.
- [ ] E. Removing one input at a time gives effects that add up to the total, even with an interaction.

**Key:** A=T B=T C=T D=T E=F

**Why:**

- A: Averaging marginal contributions over orderings shares the interaction credit.
- B: The contribution of A depends on whether B is present.
- C: Averaging over coalitions makes the credit independent of order.
- D: Its marginal contribution can be positive in some coalitions.
- E: With an interaction, one-at-a-time effects can miss or double count the joint contribution.

**Source:** Interactions and Shapley values

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)

## MA-ch05.40

An analyst groups explanation methods by how they access the model. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A saliency map assigns importance scores to input regions, often from gradients.
- [ ] B. Gradient-based methods apply directly to a model made of decision trees.
- [ ] C. TreeSHAP is model-specific, because it uses the structure of tree ensembles.
- [ ] D. Integrated gradients is model-specific, because it needs a differentiable model.
- [ ] E. LIME and KernelSHAP are model-agnostic, because they need just the model's outputs.

**Key:** A=T B=F C=T D=T E=T

**Why:**

- A: It highlights which pixels the output is most sensitive to.
- B: Tree ensembles are not differentiable in the inputs.
- C: It exploits the tree structure for efficient computation.
- D: It uses gradients of the output with respect to the inputs.
- E: They query the model as a black box.

**Source:** Model-agnostic versus model-specific methods

**Not on the exam because:** attribution methods (how SHAP, LIME, saliency maps, partial dependence and permutation importance work)
