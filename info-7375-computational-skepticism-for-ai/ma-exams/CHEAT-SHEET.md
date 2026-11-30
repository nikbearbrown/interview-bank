# INFO 7375 Computational Skepticism for AI: exam cheat sheet

**Status: DRAFT v0.2, 2026-11-30, for TA review.** Written by Claude from the jargon glossary, the question bank, the course's exam term list and Professor Bear's exam notes of 2026-11-16, 2026-11-19 and 2026-11-30. **The instructor has not signed it off.** Version 0.2 brings the sheet in line with the exam scope: it adds the five supervisory capacities, observability, and Chapters 8, 9, 11 and 12, and it marks what is not on the exam. Definitions come from the glossary and the term list; the few lines that add general knowledge are marked *(not checked)*.

Full term list: [GLOSSARY-jargon-midterm.md](GLOSSARY-jargon-midterm.md). Practice: [practice-exams](practice-exams) and the [question bank](question-bank/INDEX.md). In the course repository: the [exam term list](https://github.com/nikbearbrown/info-7375-computational-skepticism-for-ai/blob/main/docs/Exam%20terms%20-%20compact%20list.md), the [case checklist](https://github.com/nikbearbrown/info-7375-computational-skepticism-for-ai/blob/main/glossary/CASE-CHECKLIST.md) and the [course glossary](https://github.com/nikbearbrown/info-7375-computational-skepticism-for-ai/blob/main/glossary/GLOSSARY.md).

## Executive summary

**What this is.** One sheet of the words and numbers the exam leans on. The exam is a language test: if you can name the exact term, you can tell a model exactly what to check. "Check that the model is good" is a guess; "report sensitivity and specificity at a 0.5 threshold with a Wilson interval" is a claim.

**How to use it.** Read "What is on the exam", then the ten-second version, then the "tell apart" table: most wrong answers come from swapping two near-neighbour terms. For any line you cannot say in your own words, look it up in the glossary, then take a practice exam.

**What the exam asks.** 100 points, on paper. Part A: five cases, 10 points each. A case gives a scenario, the instruction given to an AI analyst, and the analyst's output with at least one real defect; you name the defect, name the concept, say what to check, rewrite the instruction, and state the consequence in plain words. Part B: ten multiple-answer questions, 5 points each: five statements, each true or false on its own, 1 point each. A statement is not false because it sounds strong; decide whether it is true.

**Where it stops.** Chapters 1 to 9, the calibration half of Chapter 11, the one accountability point of Chapter 12, and observability. The question bank behind the practice exams covers Foundations and Chapters 1 to 7 only, so there are no practice multiple-answer questions yet for Chapters 8, 9, 11 and 12.

## What is on the exam

| Area | On the exam | Not on the exam |
|---|---|---|
| The opening agent chapters | What observability is | |
| 1 to 3: toolkit, probability, data validation | All three chapters. Why exploratory data analysis matters (multiple-answer only) | A case about exploratory data analysis |
| 4: Robustness | What robustness, an adversarial example and a perturbation are; prompt injection; natural adversarial examples | The other attack classes (gradient-based or white-box, query-based or black-box, transfer, patch). For later, to be confirmed: FGSM, PGD, adversarial training, randomized smoothing, certificates |
| 5: Explainability | What explainability, interpretability and transparency mean | How LIME, SHAP and the other attribution methods work |
| 6: Bias | The ten ways in; where bias lives; Pearl's ladder, rungs 1 and 2 | Cohen's kappa; causal graphs (both stay in the glossary to study) |
| 7: Fairness | The fairness criteria; the impossibility theorem | |
| 8 and 9: agents, delegation | Agent failure modes; the five supervisory capacities; who checks what | |
| 10: Visualization | | The whole chapter |
| 11: Uncertainty | What uncertainty is; calibration and its numbers | The reliability diagram (a chart); the verb taxonomy and the rest of the communicating half |
| 12: Accountability | One point: the AI is not accountable, you are | The rest of the chapter |
| 13: Limits of AI | | The whole chapter (to be confirmed in class) |

**Questions you can expect** (Professor Bear's exam-writing rules):

- One case is about an **accuracy claim**. First question: how was it calculated? Look for a small dataset, settings adjusted until the number came out right, the other runs not shown, no confidence interval, no power calculation.
- One case is a **bias case**, and it asks which of the ten ways in it is.
- In **every case**, each adjustment between the raw data and the result (inverse probability weighting, reweighting, imputing, dropping rows, changing a threshold) must be recorded with its assumption. An unrecorded adjustment is a real defect.
- One multiple-answer question shows a **fitted model**, such as a regression line, and asks whether and where there is bias.
- One multiple-answer question gives examples and asks **rung 1 or rung 2**.
- Probability questions use both **probability and likelihood**, with dice, a 52-card deck or coins.

## The ten-second version

- Skepticism tests a claim and keeps what survives; cynicism rejects without testing.
- A claim you cannot falsify, you cannot test. A test that cannot fail is not a test.
- Past results are evidence; they do not guarantee the next case.
- A test set is used once. Reusing it to choose models is adaptive overfitting.
- A p-value is P(data this extreme | null), not P(hypothesis | data).
- A 95% interval describes the procedure over repeated samples, not a 95% chance for this one interval.
- Confidence is not accuracy; they match only if the model is calibrated.
- Valid is not correct: data can pass every rule and still be false.
- We plot data because nobody can read 10,000 rows, and the same summary numbers can hide very different data.
- Say which drift: covariate shift, label shift or concept drift.
- An explanation can be plausible and unfaithful.
- "It is biased" names nothing. Say which way in, and whether it lives in the sample, the labels or the structure.
- Rung 1 watches; rung 2 sets. Ask: did anyone set X, or only watch it?
- Fairness needs a named criterion; when base rates differ you cannot have them all, and a person chooses the trade-off.
- When a measure becomes a target it stops being a good measure (Goodhart).
- An agent acts: a wrong output is a changed state of the world, not one wrong label.
- "The agent says it is done" is a report, not the state. Check the state.
- Fluent is not correct: a smooth answer earns trust it has not shown.
- The AI is not accountable. When you sign off, it is as if you did the work.

## The five supervisory capacities (Chapters 1, 8, 9)

The human part of the work split. A capacity counts only in **operational form**: a concrete, documented step in the pipeline, not a feeling of having been careful.

| Capacity | What you do |
|---|---|
| Plausibility auditing | Use what you know about the world to ask whether an output could even be true, before anything else |
| Problem formulation | State exactly what question the AI is being asked, and check it matches the question that matters |
| Tool orchestration | Decide which tool fits which sub-problem: AI, human judgment, a different model, or **no tool yet** |
| Interpretive judgment | Read an output in the context of the deployment: the same number means different things in different fields. You supply the meaning and the accountability an explanation cannot supply for itself |
| Executive integration | Combine the outputs of several tools, models and people into one decision that someone owns |

## In every case, ask (the case checklist)

1. **What exactly are we measuring, and is it what we want?** A stand-in can be gamed (Goodhart: screen résumés by keyword and applicants add the keywords).
2. **What are the checks, and who does them?** Are the checks there, are they the right ones, and is the right party, AI or human, doing each? Could each check fail? The AI saying it checked is not an independent check.
3. **For an accuracy claim: how was it calculated?** See the accuracy case above.
4. **For every adjustment: is it recorded?** With the assumption it rests on, so the result traces back through every step.

The chapter-by-chapter checks are in the [case checklist](https://github.com/nikbearbrown/info-7375-computational-skepticism-for-ai/blob/main/glossary/CASE-CHECKLIST.md).

## Numbers and formulas to know

| Name | Statement |
|---|---|
| Bayes (odds form) | posterior odds = prior odds x likelihood ratio |
| Odds | p / (1 - p); log-odds = log(p / (1 - p)) |
| PPV (precision) | of those flagged, the share truly positive; depends on the base rate |
| Sensitivity / specificity | share of true positives caught / share of true negatives cleared |
| False positive rate | 1 - specificity; false negative rate = 1 - sensitivity |
| Bias of an estimator | E[estimate] - true value: the average miss over every dataset you might collect |
| Mean squared error | variance + squared bias |
| Inverse probability weighting | weight each person kept by 1 / (their chance of being selected); only as good as that estimated chance |
| Standard error | SD of a statistic over repeated samples; shrinks as n grows |
| Empirical rule | about 68 / 95 / 99.7 percent within 1 / 2 / 3 SD (normal) |
| Chebyshev | at most 1/k^2 of values lie more than k SD from the mean, any distribution |
| IQR rule | outlier if beyond 1.5 IQR past the first or third quartile |
| Rule of three | zero events in n trials: approximate 95% upper bound is 3/n |
| Bonferroni | divide the significance level by the number of tests (controls family-wise error) |
| Power | 1 - Type II error rate |
| Brier score | mean squared gap between predicted probability and the 0/1 outcome; lower is better |
| Expected Calibration Error (ECE) | sort predictions into confidence bins; average, weighted by bin size, the gap between confidence and accuracy. Report the bin count |
| Maximum Calibration Error (MCE) | the largest bin gap, not the average |
| Temperature scaling | divide the model's raw scores by one learned number T, fit on a held-out calibration set |
| Four-fifths rule | selection-rate ratio below 0.8 is evidence of adverse impact |
| AUC | chance a random positive scores above a random negative |
| Jaccard | overlap / union of two sets |

## Tell apart (most wrong answers are here)

| Pair | The difference |
|---|---|
| Skepticism vs cynicism | tests then accepts what survives / rejects without testing |
| Verification vs validation | built to the spec / meets the real need |
| Claim vs evidence; report vs state | what was said / what you can confirm; what happened / what is true now |
| Reproducible vs accurate | same result again / true result |
| Probability vs likelihood | what you expect given a model (a fair coin gives heads with probability 0.5) / how well a model fits what you saw |
| Statistical vs practical significance | unlikely under the null / large enough to matter |
| Confidence interval vs credible interval | procedure covers the truth in 95% of repeats / posterior probability of the parameter |
| Prediction interval vs confidence interval | one future value (wider) / the mean |
| FWER vs FDR | at least one false positive / share of rejections that are false |
| Exploratory vs confirmatory | generates hypotheses / tests one stated in advance |
| Accuracy vs calibration vs discrimination | share correct / stated probability matches frequency / ranks positives above negatives |
| Overconfident vs underconfident | stated confidence above / below actual correctness |
| ECE vs MCE | average gap across bins / the worst bin |
| Aggregate vs subgroup calibration | one number for everyone / the same check for each named group, where the aggregate can hide a failure |
| Validity vs correctness | satisfies the rules / is true |
| Provenance vs lineage | where data came from and who handled it / the transformations applied since |
| Schema check vs semantic check | names and types / values make sense |
| MCAR / MAR / MNAR | missingness unrelated to anything / depends on observed variables / depends on the missing value |
| Sample vs population | the records you have / the whole group the model will be used on |
| Selection bias vs measurement bias | how cases entered / how values were recorded |
| Biased vs unbiased estimator | lands off the true value on average, always to the same side / lands on it on average, though any one estimate may miss |
| Covariate shift vs label shift vs concept drift | P(x) changes / P(y) changes / P(y given x) changes |
| Drift vs adversarial perturbation | the world changes over time / someone, or a rare input, alters the input |
| Adversarial example vs natural adversarial example | an input deliberately altered so the answer flips while a person sees no real change / no attacker: a rare, long-tail input the model never generalized to |
| Clean vs robust accuracy | unaltered inputs / inputs within the perturbation budget |
| Transparency vs explainability vs interpretability | the insides can be inspected / each output comes with a stated reason / a person can predict what the system will do on new cases |
| Observability vs evaluation | recording what a running system did so you can investigate it / applying a criterion to that behaviour. A complete trace of a failure is still a failure |
| Faithful vs plausible explanation | reflects what the model computed / sounds reasonable |
| Local vs global explanation | one prediction / overall behaviour |
| Importance vs causal effect | what the model relies on / what would change the outcome |
| Rung 1 vs rung 2 | association: we watched X and Y go together / intervention: we set X and saw what happened to Y |
| Correlates vs causes | reproduces a pattern in the data / would change the outcome if you changed it |
| Disparity vs bias | an observed gap / a systematic error or unfairness |
| Disparate treatment vs disparate impact | uses the attribute / neutral rule, unequal effect |
| Demographic parity vs equal opportunity vs equalized odds | equal selection rate / equal true positive rate / equal TPR and FPR |
| Predictive parity vs calibration within groups | equal PPV / probabilities mean the same in each group |
| Group vs individual fairness | groups end up with the same rates / similar people get similar treatment |
| Fairness through unawareness vs awareness | drops the attribute, but proxies still carry it / decides openly how much group membership counts |
| Pre- vs in- vs post-processing | change the data / change the training objective / adjust outputs |
| Prediction system vs consequence system | outputs are statements about the world / outputs are changes to the world |
| Displayed vs verified identity | a name anyone can change / an identity confirmed by a check a changed name cannot fake |
| Silent failure vs silent success | fails and tells no one / finishes with no signal, so the two look the same |
| Stakes vs verification cost | how much damage a wrong answer does / how much work it takes a person to check the output |

## Ten ways in: where bias enters (Chapter 6)

**Recommended for your sheet** (Professor Bear, 2026-11-19). One case on the exam turns on a bias, and it asks you to name which kind of bias it is. "It is biased" does not identify the problem; the way in does, and the way in decides the check and the fix. Chapter 6 calls these the ten entry points where bias, an estimate that misses its target on average, is born.

| Way in | Where it enters | The tell |
|---|---|---|
| Selection bias | Who got into the sample depended on what happened to them (a "complete labs within six hours" query drops the sickest patients) | Did getting in depend on the outcome? More data from the same query only gives a sharper wrong answer |
| Sampling bias | Selection's special case: a group was hard to reach (a survey sent out through LinkedIn) | Compare the sample with known population sizes, then reweight |
| Confirmation bias | The researcher's belief shapes which data is collected, kept and reported | Was the hypothesis fixed before the outcomes were seen (pre-registration)? |
| Observer bias | A labeler's prior leaks into one measurement (the annotator who knows the past diagnosis) | Agreement between labelers changes when they are blinded (measured with Cohen's kappa: not on the exam; in the glossary for study after the class) |
| Self-report bias | People's reports about themselves lean toward what looks good (vote more, drink less) | Check against an outside record |
| Data-coding bias | Judgment is needed to put free text into categories ("not bad": positive or neutral?) | Low agreement on certain items, not certain people |
| Publication bias | Significant results get published; null results stay in drawers | A lopsided funnel plot |
| Data-entry bias | Typing errors that follow a pattern (the right code is buried, so the nearest one gets picked) | Outlier and consistency checks, verified against the source |
| Historical bias | Nothing is wrong with the data: it faithfully records a world you do not want to copy (ten years of promotion records) | The model is accurate, and its accuracy is the harm |
| Implicit bias | The unconscious associations of the people in the pipeline: the medium the human-judgment ways flow through, not one point | A gap between groups in an audit is a flag, not a verdict |

**Where it lives** (Chapter 6's three flavors): in the **sample** (dataset bias: selection, sampling, data entry), in the **labels** (label bias: observer, data coding, historical, self-report), or in the **structure** the model is deployed into (structural bias: implicit, confirmation, structural amplification). A sample problem is fixed by resampling or reweighting; a label problem by fixing the labeling process or the proxy; a structural problem cannot be fixed from inside the model or the dataset.

**Bias in a fitted model.** Bias is systematic error: the prediction misses in one direction on average. Read it from the residuals (actual minus fitted). Random scatter on both sides of the line is not bias. A pattern is: a straight line through curved data sits above the points in one stretch and below them in another, or one group sits consistently above the line. A high R² does not rule out bias in one region, and more data of the same kind does not fix the wrong model form.

## By chapter

**Foundations.** Conditional probability, chain rule, independence (P(A and B) = P(A)P(B)); base rate fallacy and the transposed conditional (prosecutor's fallacy); central limit theorem needs finite variance; Cauchy has no mean, so averages never settle; Anscombe's quartet means plot your data; Simpson's paradox is a reversal when groups merge; correlation zero does not mean independent; precision vs accuracy; aleatoric (irreducible) vs epistemic (reducible with data) uncertainty.

**The opening agent chapters.** Observability: measuring and recording what a running model or agent does (inputs, outputs, tool calls, errors, real outcomes) so you can investigate its behaviour. More logging is not automatically better observability, and observability is not evaluation.

**1. The skeptic's toolkit.** The five supervisory capacities (above). Falsifier, scope, assumption, rival hypotheses, underdetermination. Cherry-picking, moving the goalposts, circular reporting. Held-out data: validation tunes, test is for the final estimate once. Benchmark contamination. LLM-as-judge shows self-preference bias. Goodhart, gaming a metric and reward hacking. The fluency trap: the smoother the output, the more you trust it and your own judgment of it. Mutation testing checks that tests can fail. Solve-verify asymmetry: checking is cheaper than producing. Human-in-the-loop only helps if approval is real (no rubber-stamping, segregation of duties). Least privilege. Silent failure.

**2. Probability, uncertainty, confidence.** Probability and likelihood; prior, likelihood, posterior (Bayes). Base rate, false positive, specificity, true-positive rate, positive predictive value. Loss is what a wrong answer costs, not how often it happens. Heavy-tailed distributions: the next observation keeps moving the mean. Null, p-value, Type I and II errors, power. No evidence of an effect is not evidence of none (use an equivalence test). Multiple comparisons: Bonferroni and Holm control FWER, Benjamini-Hochberg controls FDR. P-hacking, HARKing, preregistration, winner's curse. Calibration: ECE, Brier score, log loss; a decorative number is a confident-looking number nobody has checked. Proper scoring rules reward honest probabilities. Temperature scaling adjusts the probabilities and leaves the ranking (and so AUC) unchanged *(not checked)*. Detecting distribution shift: the model looks equally confident while the world changes, so watch inputs, outputs and above all real outcomes.

**3. Data validation and provenance.** Sample, population, target population, subpopulation; convenience sample vs representative sample. Why exploratory data analysis matters: a person cannot read thousands of rows, people see patterns in pictures, and summary numbers can hide the shape (multiple-answer only; no case). Schema, type, range and cross-field checks; referential integrity and orphans; sentinel values (-999 looks real). Silent drops in joins; anti-join finds what was lost; fan-out multiplies rows. Coverage error and undercoverage; nonresponse bias; selection on the outcome; survivorship; Berkson's paradox; selective labels and reject inference. Label noise (Cohen's kappa: not on the exam). Leakage kinds: target, entity, preprocessing, temporal. Group split and temporal split prevent them.

**4. Robustness and distribution shift.** Required: robustness (what a model's reaction to altered inputs reveals about what it learned), adversarial example, perturbation, adversarial testing, prompt injection (instructions slipped to an agent inside what looks like ordinary data), natural adversarial examples. Semantic invariance: the answer stays the same when the wording changes and the meaning does not. Robustness profile: what the model is robust against and what it is not, instead of one number. Shift types (above); report worst-group accuracy and slices. *For later, not this exam:* the other attack classes, FGSM and PGD, adversarial training, gradient masking, randomized smoothing and certified radius.

**5. Explainability.** Transparency, explainability and interpretability (above). Interpretable by design vs post-hoc. Faithful vs plausible. Counterfactual explanation: how the prediction would change if a feature had a different value. Rashomon effect: many models fit equally, explain differently. Feature importance describes the model, not the world. Chain-of-thought can be unfaithful rationalization; a self-explanation audit sets what an agent says it did next to what it did. A shortcut is a spurious feature that matches the label in training and does not carry over. *Not on the exam, learn them:* how LIME, SHAP (Shapley properties, TreeSHAP, KernelSHAP), permutation importance and the other attribution methods work.

**6. Bias in the pipeline.** The ten ways in and the three places bias lives (above). Bias of an estimator; biased measurement; proxies. Inverse probability weighting fixes selection bias only if the variable that decided who got in was recorded. Disaggregated and intersectional evaluation instead of a pooled metric. Pearl's ladder: rung 1 association (seeing, P(Y | X)), rung 2 intervention (doing, P(Y | do(X = x))); rung 3, counterfactual (imagining), is not confirmed for the exam. Confounder; confounding by indication. Feedback loops. *Not on the exam:* Cohen's kappa and causal graphs (in the glossary to study). *In the question bank but not on the exam term list:* exchangeability, positivity, average treatment effect, mediator and collider.

**7. Fairness metrics.** Criteria (above): demographic parity, equalized odds, calibration parity, predictive parity. Group vs individual fairness; fairness through unawareness vs awareness. The impossibility theorem: when base rates differ across groups, calibration parity, equal false-positive rates and equal false-negative rates cannot all hold. Choosing which one gives way is a values claim that a person makes and defends, not a technical setting. Threshold; accuracy-fairness trade-off. Counterfactual fairness asks whether this person would have got the same decision in a different group (it uses a causal graph: not on the exam). Generalized Entropy Index: one number for how unequally benefit or error is spread, split into between-group and within-group parts.

**8. Validating agentic AI.** Prediction system vs consequence system. An agent is a model connected to tools, memory and messaging, so its outputs are state changes. Named failures: false success report (says done, the world says not); cascading hallucination (one agent's small error is relied on and made worse by the next); authority laundering (data passed between agents borrows authority nobody checked); autonomy-competence gap (acts independently beyond what it understands); identity confusion; runaway loops (no stopping condition); resource exhaustion. Displayed vs verified identity. Effective data scope: everything that can actually be pulled out through the agent's access, not what the team intended. Need to know: give the agent only what the task needs. Audit trail: the per-action record of inputs, outputs, tool calls, decisions and reviewers.

**9. Delegation and trust.** The work split: the AI does AI things, people do the five capacities. Delegation map: for each pipeline step, who owns it (AI, human or hybrid), what goes in and out, and what must be true before the next step. Handoff condition: the signal that a step finished correctly; it is testable if someone who did not build the pipeline can tell whether it was met. Match verification cost to stakes. Distribution match: does the input look like what the AI was trained on? Point of failure and single point of failure. Do not delegate: problem formulation, plausibility auditing, interpretive judgment under stakes, and sign-off. AI Use Disclosure: what was used, on which step, and how it was verified.

**11. Uncertainty and calibration (half of the chapter).** Calibration: among 1,000 cases where the model says 70%, about 700 turn out positive. Overconfidence: says 90%, right 70% of the time. Brier score, and its parts: the base-rate (uncertainty) component and resolution, how well the model tells cases apart. ECE with its bin count; MCE for the worst bin. Subgroup calibration: check each named group against the overall value. Temperature scaling: a cheap fix fitted on a calibration set; check it on the deployment population, not only that set. Conformal prediction: returns a set of labels built to contain the true one with a chosen probability; the cost is larger sets. What calibration cannot see: a model calibrated on yesterday's data can be confidently wrong after distribution shift, so validate at the real deployment site (external validation). Sensitivity analysis: change the assumptions and see whether the conclusion holds. *Not on the exam:* the reliability diagram, the verb taxonomy, and writing for two readers.

**12. Accountability (one point).** The AI is not accountable; you are. When you sign off you sign your name, and it is as if you did the work, however much the AI did. That is why a human must be in the accountability chain. A sign-off needs substance behind it: the checks you ran.

## Wrong word, right word

- "Make it more accurate so it's fair" needs a fairness criterion.
- "Check the data is clean" means named checks: schema, missingness, duplicates, outliers.
- "90 percent confident so 90 percent accurate" needs calibration.
- "The data drifted" says which kind.
- "Tested on the test set so it is validated" mixes verification and validation, and a reused test set is contaminated.
- "It does not use gender so it is unbiased" ignores proxies.
- "The model is robust" says against what: which inputs, which changes.
- "We checked many things and one was significant" is p-hacking without a multiplicity correction.
- "It is biased" says which way in.
- "A human reviews it" says who, what they check, and what a pass looks like.
- "The agent completed the task" is a report; say what state you checked.
- "The model is 94 percent accurate" says how that was calculated, on how much data, with what interval.

## What you will not be asked

- **Chapter 10, visualization**, except why exploratory data analysis matters (multiple-answer only).
- **The reliability diagram** (calibration curve): it is a chart (Professor Bear, 2026-11-30). Calibration and its numbers are on the exam.
- **The communicating half of Chapter 11**, the rest of Chapter 12, and Chapter 13 (Chapter 13 to be confirmed in class).
- **How specific methods work:** LIME, SHAP and the other attribution methods; the attack classes other than prompt injection and natural adversarial examples.
- **Cohen's kappa and causal graphs:** in the glossary to look up and study, not on the exam.

**Open for the instructor.**

- **The bank tests terms that are out.** The multiple-answer question bank still has questions on white-box and black-box attacks, SHAP, causal graphs, exchangeability and positivity. The practice exams drawn from it can therefore ask things this sheet says are not on the exam.
- **Rung 3 of Pearl's ladder.** Rungs 1 and 2 were named for the exam; counterfactual is still a priority term on the term list.
- **Epistemic and aleatoric uncertainty.** The book defines them in a Chapter 11 section that is not on the exam, yet the case checklist asks which kind an uncertainty is. This sheet keeps the pair under Foundations.
- **The folder's README** still describes an older exam format (ten cases, no multiple-answer questions).
