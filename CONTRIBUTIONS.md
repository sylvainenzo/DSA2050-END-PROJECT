# Individual Contributions

**DSA 2050 · Five-Week Applied Data Science Methodology Project · Option 06: Water Supply Reliability Monitoring**
USIU-Africa · Repository: <https://github.com/sylvainenzo/DSA2050-END-PROJECT>

---

## How we worked

All three members worked on this project as a single group across all five weeks. The lead
roles below record who was **accountable** for a stage of the pipeline and who answers
questions on it in the oral defence. They do not mean that one member worked on that stage
alone.

- We met **twice a week**. In the first meeting we agreed the week's scope against the
  brief; in the second we ran each other's notebooks with Restart & Run All on a fresh
  clone and challenged the results.
- **One branch per member.** Every merge into `main` needed a pull request reviewed by a
  different member.
- **No figure, table, SQL query or number entered the report until at least two members had
  reproduced it independently.**
- Every member ran all three notebooks at least once before Week 5, so each can explain the
  whole pipeline and not only their own stage.

| Member (ID) | Lead role | Weeks | Notebook owned | Report sections | Slides |
|---|---|---|---|---|---|
| **Sylvain Biket** (674139) | Data & SQL lead | 1–2 | `01_acquisition_quality` | 3, 4, 5 | 1–3 |
| **Victor Apamo** (673804) | EDA & uncertainty lead | 3 | `02_eda_sampling` | 6, 9 | 4, 5, 9 |
| **Whitney Jebor** (673308) | Modelling & evaluation lead | 4 | `03_baseline_evaluation` | 7, 8, 10 | 6–8 |

---

## Sylvain Biket (674139) — Data & SQL lead

**Built the acquisition layer.** Wrote `src/download_data.py`, which pulls all four sources
and writes `data/raw_manifest.csv` with the request address, row count, file size and
SHA-256 hash of every download.

**Solved the 311 dataset split.** Found that NYC had split the 311 dataset in December 2025
and changed the script to query both halves and combine them, recovering the 2013–2019
complaints that would otherwise have been silently missing.

**Built the database and the SQL layer.** Loaded all four sources into
`data/processed/water.db` and wrote the 13 named queries and two monthly views in
`sql/queries.sql`: row counts, `GROUP BY`, a `WHERE` filter, `GROUP BY … HAVING`,
missingness, duplicates, type and range checks, and the join validation.

**Ran the documented join and its row-count check (`q07`).** Confirmed 28,635 rows before
and after the `LEFT JOIN`, so no fan-out, and traced the 1,174 unmatched rows to 32
development IDs absent from the Data Book, recorded in `reports/unmatched_developments.csv`.

**Wrote and justified cleaning rules C1 to C9.** Took 66,432 raw bills to 28,635 clean
metered bills, keeping extreme but possible values and flagging them rather than deleting
them, on the grounds that abnormal consumption is the thing being looked for.

**Designed the measurement-gap labels.** Built the complete development-month grid and the
four gap labels, and wrote the metering-coverage rule that separates whole-metered from
partially metered developments at 25 gallons per apartment per day.

**Kept the decisions log.** Recorded every exclusion and judgement call in
`docs/05_decisions_log.md` with its date, row count and risk. Also wrote `data/README.md`
and the source register.

**Verification role.** Re-ran Whitney's notebook 03 on a fresh clone and checked the
cost-of-errors figures against the billing data.

**Files:** `src/download_data.py`, `sql/queries.sql`,
`notebooks/01_acquisition_quality.ipynb`, `docs/05_decisions_log.md`,
`docs/02_source_register.md`, `data/README.md`

---

## Victor Apamo (673804) — EDA & uncertainty lead

**Produced and annotated all ten figures.** Figures 1 to 8 in notebook 02 and the figures
reproduced in the report, each written to `reports/figures/` at a fixed size and resolution
so they regenerate identically.

**Established the central finding of the exploration.** Showed that measurement gaps, not
consumption, dominate the reliability picture, and that the estimated share of billed months
fell to 18.6% in 2018 before rising to 36.9% in 2024 and 41.2% in the first five months of
2025.

**Ran the uncertainty analysis.** Implemented the cluster bootstrap over whole developments
with 2,000 draws, on the argument that months from the same development are correlated so
resampling rows would understate the uncertainty. Showed that the Bronx − Queens difference
of 100 gal/apt/day has a 95% interval of [−7, 197], which includes zero, so no borough is
clearly different.

**Ran the sampling comparison.** Drew 1,000 repeated 25% samples under simple random and
borough-stratified designs, and showed stratification narrows the range only slightly: a
sample can track a citywide trend but cannot choose individual developments.

**Challenged the group's starting assumption.** Tested the belief that *an estimated bill is
about as good as a real reading* and rejected it: estimated months move a median of 2.7%
month to month against 6.8% for real reads, and sit lower at 12.0 against 26.4 HCF/day.
**This result changed the modelling design**, because estimated values were then excluded
from the target and from the history features.

**Investigated and discarded the weather hypothesis.** Found a Pearson correlation of −0.01
between monthly use and temperature, and found that hydrant complaints outnumber supply
complaints four to one and mostly reflect summer hydrant openings, so they were excluded
from the disruption signal.

**Ran the Week 5 independent reproducibility test.** As the member who wrote neither
notebook 01 nor notebook 03, Victor ran the fresh-clone check required by the work plan.

**Files:** `notebooks/02_eda_sampling.ipynb`, `reports/figures/`, `docs/06_interim_memo.md`

---

## Whitney Jebor (673308) — Modelling & evaluation lead

**Designed the two-layer method.** Separated predicting expected use from deciding which
months to flag. This is what made the project workable without any record of confirmed
leaks.

**Built the baselines and the candidate.** Seasonal naive, persistence, and a
gradient-boosting model that learns a correction to persistence, fitted with an
absolute-error loss so a single extreme reading cannot drag the whole model. Scored all
three on exactly the same development-months so the comparison is fair.

**Wrote and ran the leakage checks.** Five controls, each enforced by an `assert` in
notebook 03: shifted history, actual reads only, a chronological split, scales learned on
train and validation only, and 311 thresholds from training years only.

**Compared the two decision rules.** Scored Rule A and Rule B on the same 691 test
development-months and showed Rule B flags fewer months (8.3% vs 12.5%), coincides with 311
supply spikes 3.4× as often as chance (Rule A: 2.6×), and does not concentrate on large
developments (11% vs 35%).

**Chose the operating threshold without leakage.** Selected the smallest threshold whose
flag rate on the 2022 validation year stays within crew capacity, giving |z| > 4.5, and
reported how it then behaved on the test period rather than tuning on test.

**Ran the sensitivity, cost and failure analysis.** Produced the threshold sweep, priced
excess water at USD 9.64 per HCF from the training years, reported the cost case both with
and without the single largest flag, and inspected the ten largest errors by hand to
classify them as reversing spikes, partial metering or level shifts.

**Built the priority list that answers the decision question** — the 28 fix-metering, 8
inspect and 24 monitor split — and wrote the A/B-test protocol, including the honest
finding that a 10% effect is **not** detectable with today's metered portfolio (45
developments per arm needed, 44 available).

**Verification role.** Re-ran Sylvain's notebook 01 from the raw downloads and confirmed the
cleaning row counts.

**Files:** `notebooks/03_baseline_evaluation.ipynb`, `docs/07_ab_test_protocol.md`

---

## Work done jointly by all three members

- **Week 1:** project charter, source register, work plan, dataset selection and approval
- The data dictionary (`docs/04_data_dictionary.md`)
- The choice of a time-based train/validation/test split, and the decision to label
  measurement gaps **before** flagging anything
- Report Section 1 (executive summary), Section 2 (framing), Section 11 (recommendations
  and monitoring plan), Section 12 (references and AI declaration) and Section 13
- The interactive dashboard (`dashboard.html`)
- The slide deck and the rehearsal; slide 10 is presented by all three
- The proof-read of the final report
- **Reproducibility check:** each member ran all three notebooks from a fresh copy of the
  repository and confirmed the numbers match the report

---

## Agreed split of effort

The group assessed the effort as **even** across the three members. Each member led one
stage, contributed to the other two, verified a stage they had not written, and took an
equal share of the writing, the dashboard and the presentation.

---

## AI assistance declaration

We used an AI assistant (Claude, by Anthropic) to draft starter code, SQL query structure
and document templates, to explain methods, and to help draft the report and slides.

We verified the work by:

- re-running every notebook ourselves from a fresh copy of the repository
- comparing every number in the report and slides against the notebook outputs
- reading every SQL query and every cleaning rule
- checking row counts against the NYC Open Data portal

Interpretations and recommendations are the group's own. Each member can explain the
methods, decisions and results in the oral defence.

---

Signed: Sylvain Biket \_\_\_\_\_\_\_\_\_\_\_\_  Victor Apamo \_\_\_\_\_\_\_\_\_\_\_\_  Whitney Jebor \_\_\_\_\_\_\_\_\_\_\_\_   Date: \_\_\_\_\_\_\_\_\_\_\_\_
