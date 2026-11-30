# Chapter 4: Robustness and distribution shift: questions not on the exam

## MA-ch04.4

A vendor says a model is 'robust to attacks', and a buyer asks for the claim in standard threat-modelling terms. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A white-box attacker knows the model, including its weights and gradients.
- [ ] B. A black-box attacker with query access can submit inputs and read outputs but has no view of the weights.
- [ ] C. A threat model states the attacker's goal, knowledge and allowed changes.
- [ ] D. A black-box attack needs the attacker to hold the target's weights but not its training data.
- [ ] E. Threat model is another name for the network architecture.

**Key:** A=T B=T C=T D=F E=F

**Why:**

- A: White-box names full access to the model internals.
- B: Black-box describes access through outputs alone.
- C: It makes a robustness claim testable.
- D: Black-box means no access to the weights.
- E: It describes the adversary, not the network.

**Source:** Threat model, white-box, black-box

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.6

A team has no access to a deployed classifier's weights or gradients, trains its own classifier on similar public data, crafts images against it and submits them to the deployed system. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Hiding weights and gradients removes the risk of adversarial inputs.
- [ ] B. A transfer attack requires reading gradients of the deployed model.
- [ ] C. A query-based black-box attack estimates a useful direction from repeated outputs of the deployed system.
- [ ] D. This is a transfer attack: perturbations crafted on one model often fool another model trained on similar data.
- [ ] E. The attacker's own classifier is called a surrogate model.

**Key:** A=F B=F C=T D=T E=T

**Why:**

- A: Transfer and query attacks work without internals.
- B: Gradients come from the surrogate, not the target.
- C: It needs outputs, not weights.
- D: Transferability is the property being exploited.
- E: A surrogate stands in for the unreachable target.

**Source:** Transfer attack and surrogate model

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.7

A defended classifier keeps 74% accuracy under a white-box gradient attack but only 41% under a transfer attack at the same budget. The defense includes a non-differentiable preprocessing step. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Gradient masking is another name for adversarial training.
- [ ] B. Gradient masking is a method for certifying robustness.
- [ ] C. An adaptive attack is one that ignores the defense so results can be compared across defenses.
- [ ] D. A transfer attack that beats the white-box attack is a warning sign of gradient masking.
- [ ] E. Gradient masking is a defense side effect that makes gradients uninformative, so gradient attacks fail without the model being robust.

**Key:** A=F B=F C=F D=T E=T

**Why:**

- A: Adversarial training is a min-max training procedure.
- B: It is an evaluation artefact, not a certificate.
- C: An adaptive attack is designed with knowledge of the defense.
- D: A weaker-information attack should not win if gradients were informative.
- E: The attack fails, the model does not become safe.

**Source:** Gradient masking

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.8

A reviewer asks the authors of a defense to run attacks designed against it, because the defense adds randomness and a non-differentiable step. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Replacing a non-differentiable step with a differentiable stand-in is a standard adaptive technique.
- [ ] B. Adaptive attack and transfer attack are synonyms.
- [ ] C. An adaptive attack is built with knowledge of the defense it targets.
- [ ] D. Random restarts are a certification technique.
- [ ] E. Averaging gradients over the defense's random transformations is a standard adaptive technique for randomised defenses.

**Key:** A=T B=F C=T D=F E=T

**Why:**

- A: It restores usable gradients.
- B: Transfer describes where the attack was crafted; adaptive describes use of defense knowledge.
- C: It tests the defense as deployed, not a generic attack.
- D: Restarts begin the attack from several starting points; they do not prove anything.
- E: It handles the randomness.

**Source:** Adaptive attacks

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.9

Group 1 runs a strong 100-step gradient attack and reports 52% accuracy. Group 2 uses a sound but incomplete verifier and certifies 45% of the same images at the same budget. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Certified accuracy is a lower bound on true robust accuracy.
- [ ] B. Accuracy under the strongest known attack is an upper bound on true robust accuracy.
- [ ] C. Accuracy under attack is a lower bound on true robust accuracy.
- [ ] D. Reporting both numbers brackets the true robust accuracy between 45% and 52%.
- [ ] E. A sound but incomplete verifier can overstate robustness.

**Key:** A=T B=T C=F D=T E=F

**Why:**

- A: Only images proved robust are counted.
- B: A failed search does not prove no adversarial example exists.
- C: It is an upper bound.
- D: Lower bound and upper bound together bracket the truth.
- E: Sound means it never certifies a non-robust image; incompleteness makes it understate.

**Source:** Empirical bound versus certified bound

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.10

A smoothed classifier returns the class that a base classifier outputs most often when Gaussian noise is added to the input, and a certificate is quoted as an L2 radius. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. A verifier that sometimes returns 'unknown' is called incomplete.
- [ ] B. An L2 certificate of radius R automatically covers an L∞ budget of the same number R.
- [ ] C. A randomized-smoothing certificate depends on a statistical estimate from many noise samples.
- [ ] D. A certified L2 radius covers each perturbation shorter than the radius, up to the small failure probability of the statistical procedure.
- [ ] E. The prediction of a smoothed classifier is a majority vote of the base classifier under noise.

**Key:** A=T B=F C=T D=T E=T

**Why:**

- A: Incomplete means it fails to settle some robust inputs.
- B: An L∞ ball of size ε contains changes of L2 length up to ε√d, which exceeds ε.
- C: That is why the guarantee is probabilistic.
- D: The guarantee is on the norm ball, with a probabilistic caveat.
- E: That is the construction of randomized smoothing.

**Source:** Certified robustness and randomized smoothing

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.11

A training run uses an inner loop of multi-step projected gradient ascent inside an L∞ ball and then updates the weights once on the perturbed minibatch. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Projected gradient ascent on the loss takes repeated gradient steps and projects back into the allowed perturbation set after each.
- [ ] B. Adversarial training usually raises clean accuracy.
- [ ] C. Robust accuracy after adversarial training is an empirical result and not a proof.
- [ ] D. Adversarial training is a min-max problem: the inner step maximises loss over perturbations and the outer step minimises it over weights.
- [ ] E. Adversarial training at one threat model covers other norms and patches by construction.

**Key:** A=T B=F C=T D=T E=F

**Why:**

- A: Projection keeps the change within the budget.
- B: It typically costs clean accuracy.
- C: A stronger attack may lower it.
- D: That is the min-max structure.
- E: The protection is tied to the threat model used in training.

**Source:** Adversarial training and PGD

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.44

A write-up compares gradient-sign and projected gradient descent attacks. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Random restarts mean repeating adversarial training with different seeds.
- [ ] B. Projection in this attack means dropping input features.
- [ ] C. Projected gradient descent takes a single step.
- [ ] D. The gradient-sign method is iterative with projection.
- [ ] E. Projected gradient descent is an iterative attack that projects back into the allowed set after each step.

**Key:** A=F B=F C=F D=F E=T

**Why:**

- A: Restarts mean starting the attack from several random initial perturbations.
- B: It means returning to the budget set.
- C: It iterates.
- D: It takes one step.
- E: Iteration and projection define it.

**Source:** Attack procedure terms

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.47

A certificate for a smoothed classifier is reported with a radius and a noise level. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. The certified radius grows with the gap between the top-class probability and the runner-up probability under noise.
- [ ] B. Large noise levels can reduce clean accuracy.
- [ ] C. Randomized smoothing needs many noise samples per prediction.
- [ ] D. A certificate in one norm extends to other norms at no cost.
- [ ] E. Certification suits narrow, high-stakes properties.

**Key:** A=T B=T C=T D=F E=T

**Why:**

- A: A bigger margin allows a bigger radius.
- B: Noisy inputs are harder to classify.
- C: That raises its cost.
- D: Covering another norm needs a separate argument.
- E: Its cost and scope favour them.

**Source:** Certificate properties and costs

**Not on the exam because:** attack classes and defences (for later, not this exam)

## MA-ch04.48

A training log notes the cost and scope of adversarial training with a multi-step inner attack. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Protection is tied to the threat model used in training.
- [ ] B. Held-out robust accuracy is used to choose when to stop training.
- [ ] C. Adversarial training yields a certified guarantee.
- [ ] D. Adversarial training typically lowers clean accuracy.
- [ ] E. A K-step inner attack makes each batch cost about K + 1 gradient computations.

**Key:** A=T B=T C=F D=T E=T

**Why:**

- A: Other norms, budgets or patches may not be covered.
- B: It guards against robust overfitting.
- C: It yields an empirical result.
- D: Robustness is bought with clean accuracy.
- E: K attack steps plus one weight update.

**Source:** Costs and scope of adversarial training

**Not on the exam because:** attack classes and defences (for later, not this exam)
