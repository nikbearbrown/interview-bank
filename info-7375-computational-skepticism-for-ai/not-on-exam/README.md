# Questions not on the exam

**Executive summary.** These 47 multiple-answer questions were moved out of the question bank on 2026-11-30 because their topics are not on the fall 2026 exam. They are kept, with their keys and reasons, for study after the class. Nothing in this folder is drawn into a practice exam, and the build scripts do not read it.

| Topic | Questions | Why it is not on the exam |
|---|---:|---|
| How attribution methods work (SHAP, LIME, saliency maps, partial dependence, permutation importance) | 19 | The ideas of explainability and observability are required; particular techniques are not (Professor Bear, 2026-11-19) |
| Attack classes and defences (white-box, black-box, transfer, PGD, adversarial training, gradient masking, certificates) | 10 | "For later, not for this exam" (2026-11-16) |
| Causal graphs (collider, mediator, graph vocabulary) | 3 | In the glossary to look up and study (2026-11-19) |
| Cohen's kappa | 2 | In the glossary for study after the class (2026-11-19) |
| The reliability diagram | 1 | It is a chart, and visualization is not on the exam (2026-11-30) |
| MCAR / MAR / MNAR (the missingness types) | 8 | In the glossary to study, not on the exam (2026-11-30) |
| ECE versus MCE | 2 | In the glossary to study, not on the exam (2026-11-30) |
| FWER versus FDR | 1 | In the glossary to study, not on the exam (2026-11-30) |
| Aggregate versus subgroup calibration | 1 | In the glossary to study, not on the exam (2026-11-30) |

Each file has the same name as the bank file its questions came from, and every question ends with a "Not on the exam because" line. To put a question back, move its block into the file of the same name in `multiple-answer/` and run `python3 -I scripts/check_format.py && python3 -I scripts/build_json.py`.

**Not moved.** Questions that only mention a method while testing an idea that is on the exam (for example interpretable by design, or importance versus causal effect) stay in the bank. So do about twenty questions with one or two statements on these topics, and the questions on rung 3 of Pearl's ladder, exchangeability and positivity, which wait on the instructor's call.
