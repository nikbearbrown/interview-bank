# Jargon test: data validation and provenance: questions not on the exam

## MA-jargon.18

Income is missing more often for people with high income, and a reviewer asks for the exact missingness type. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. MCAR means the chance of a value being missing is unrelated to observed and unobserved values.
- [ ] B. MAR means missingness depends on observed variables but not on the missing value once they are accounted for.
- [ ] C. This pattern is MNAR, missing not at random.
- [ ] D. Older respondents skipping a question, with age recorded, is MNAR.
- [ ] E. Dropping incomplete rows is unbiased under MNAR.

**Key:** A=T B=T C=T D=F E=F

**Why:**

- A: MCAR is missing completely at random.
- B: MAR is missing at random given recorded variables.
- C: Missingness depends on the unobserved value itself.
- D: It depends on an observed variable, so it is MAR.
- E: Under MNAR the remaining rows are a biased sample.

**Source:** MCAR vs MAR vs MNAR

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)

## MA-jargon.19

Match each situation to a missingness type. Check each statement that is true. Each statement is worth 1 point (5 points total).

- [ ] A. Respondents with low recorded education skip an income question more often, which is MAR.
- [ ] B. Imputing the column mean is a test that distinguishes MNAR from MAR.
- [ ] C. MCAR means missingness depends on the value that is missing.
- [ ] D. A sensor drops readings at random because of power glitches unrelated to the readings, which is MCAR.
- [ ] E. Patients with the worst symptoms miss follow-up so their symptom score is missing, which is MAR.

**Key:** A=T B=F C=F D=T E=F

**Why:**

- A: Missingness depends on a recorded variable.
- B: Imputation is a repair, not a diagnostic of the mechanism.
- C: That describes MNAR.
- D: Unrelated causes give missing completely at random.
- E: Missingness depends on the unobserved score, so it is MNAR.

**Source:** Missingness situations

**Not on the exam because:** MCAR / MAR / MNAR is in the glossary to study, not on the exam (Professor Bear, 2026-11-30)
