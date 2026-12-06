# Water Supply Reliability Monitoring in NYC Public Housing

**DSA 2050 · Data Science Methodology · Five-week applied project · Option 06**
USIU-Africa, School of Science and Technology

> **Decision question:** *Which zones show recurring disruption or abnormal consumption?*

Every month NYCHA's water and utilities team has to decide where to send a limited number
of crews. This repository turns 66,432 public water bills into a ranked monthly list that
answers that question, and it separates the two problems that look identical in the data:
**a meter that is not being read** and **water that is actually being wasted**.

---

## Table of contents

- [The decision this supports](#the-decision-this-supports)
- [Results at a glance](#results-at-a-glance)
- [The headline finding](#the-headline-finding)
- [What we recommend](#what-we-recommend)
- [Data provenance](#data-provenance)
- [How the pipeline works](#how-the-pipeline-works)
- [Setup](#setup)
- [Steps to reproduce](#steps-to-reproduce)
- [Repository map](#repository-map)
- [Outputs you can open without running anything](#outputs-you-can-open-without-running-anything)
- [Roles and contributions](#roles-and-contributions)
- [Methodological choices worth defending](#methodological-choices-worth-defending)
- [Limitations](#limitations)
- [AI assistance](#ai-assistance)
- [Licences](#licences)

---

## The decision this supports

| Element | Our framing |
|---|---|
| **Stakeholder** | NYCHA water and utilities management team, with NYC DEP for supply incidents |
| **Decision** | Each month: send a meter repair, send a leak or supply inspection, or do nothing |
| **Unit of analysis** | Development-month (a zone is a NYCHA development; the wider zone is a borough) |
| **Scope** | 104 developments with metered bills, January 2013 to May 2025 |
| **Out of scope** | "FHA" scattered houses, which are 43% of raw rows and are not development zones |

**Research questions**

1. **Abnormal consumption.** Which developments repeatedly use more or less water than
   expected from their own history, and what is the excess worth?
2. **Measurement gaps.** How many development-months are measurement gaps rather than real
   readings, and which developments have recurring gaps?
3. **Corroboration.** Do abnormal months coincide with 311 supply-disruption spikes in the
   same borough?
4. **Method.** Does a development-specific rule flag more useful months than one citywide
   per-apartment threshold?

---

## Results at a glance

*Figures from the run of 16 November 2026. Every number below is reproduced by the three
notebooks in this repository.*

| | |
|---|---|
| Raw bills downloaded | **66,432** |
| Clean metered bills after nine cleaning rules | **28,635** |
| Developments | **104** (29 only partly metered) |
| Development-months in the panel | **9,609** |
| Development-months that are a measurement gap | **33.4%** |
| Median use, whole-metered developments | **203 gal/apt/day** |

**The priority list, test period (Jan 2023 to May 2025, 60 developments with metered bills)**

| Action | Trigger | Developments |
|---|---|---|
| Fix metering first | 6 or more gap months | **28** |
| Inspect for leaks or supply issues | 3 or more abnormal months | **8** |
| Monitor | neither | **24** |

**Method comparison, test period**

| Method | Test MAE (log scale) | Note |
|---|---|---|
| Baseline 1: seasonal naive (same month last year) | 0.211 | |
| Baseline 2: persistence (last actual month) | 0.135 | 36% better than seasonal naive |
| Candidate: gradient-boosting correction to persistence | **0.133** | only 1.5% better than persistence |

**Decision rules, same 691 test development-months**

| Rule | Months flagged | Lift vs 311 supply spikes | Flags on largest third of developments |
|---|---|---|---|
| A: citywide 5th/95th percentile band | 12.5% | 2.6× | 35% |
| B: development-specific robust z-score | **8.3%** | **3.4×** | **11%** |

Operating threshold: **\|z\| > 4.5**, chosen on the 2022 validation year to flag at most 5%
of development-months. It flags 4.4% in 2022 and 6.0% on the test period, with lift 3.35.

---

## The headline finding

**Measurement gaps are the biggest reliability problem, and they are growing.**

One development-month in three is a gap: 22.4% estimated, 8.9% missing, 2.1% zero read.
The estimated share of billed months fell to 18.6% in 2018, then rose to 36.9% in 2024 and
**41.2%** in the first five months of 2025.

This matters because **an estimated bill is not a measurement.** The utility builds it from
earlier readings, so it moves a median of 2.7% from month to month, against 6.8% for a real
reading. Against an expected-use model an estimated month therefore looks perfectly normal,
which means **a leak during an estimated month is invisible**. Zero readings have the
opposite problem: they are flagged 33.3% of the time against 10.8% for real readings, so
they generate false alarms unless they are recognised as gaps first.

That is why the pipeline labels gaps *before* it flags anything, and why recommendation 1
is to fix meter reading before judging consumption.

---

## What we recommend

1. **Restore meter reading before judging consumption.** Start with the 12 developments
   estimated or missing in 27 to 29 of the last 29 months: Ingersoll, Lower East Side Rehab
   (Group 5), Claremont Rehab (Groups 2 and 4), Queensbridge South, Van Dyke I,
   Drew-Hamilton, International Tower, Ocean Bay (Oceanside), Lower East Side I Infill,
   UPACA (Site 5) and 154 West 84th Street.
   *Success: estimated share of billed months back under 20%.*
2. **Inspect the 8 developments with recurring abnormal use:** Rehab Program (College
   Point), Rangel, Taft, Marlboro, Melrose, Stapleton, Smith and Whitman. Check billing
   records first for one-month spikes that reverse.
3. **Adopt Rule B at \|z\| > 4.5 as the monthly screen,** applied after gap labelling.
   Review the threshold each quarter against crew capacity.
4. **Meter the whole estate at the 29 partially metered developments,** so use can be
   compared per apartment at all.
5. **Run the randomised test in `docs/07_ab_test_protocol.md`** before scaling proactive
   inspection citywide.

**Does inspection pay?** At the operating threshold the median high-use flag is worth about
**USD 3,200** of excess water and sewer charges in a single month, against an assumed
**USD 400** crew visit. Inspections pay off if just **2.5%** of flags are real problems, or
**7.6%** if the single largest flag is excluded as a probable billing error.

---

## Data provenance

Four public sources, downloaded on 16 November 2026 by `src/download_data.py`. Raw files are
git-ignored; the exact request addresses, row counts, file sizes and SHA-256 hashes are
recorded in `data/raw_manifest.csv`.

| | Dataset | Producer | Format · raw rows | Link |
|---|---|---|---|---|
| **A** | Water Consumption And Cost (2013 – May 2025) | NYCHA via NYC Open Data (`66be-66yr`) | CSV · 66,432 | <https://data.cityofnewyork.us/d/66be-66yr> |
| **B** | NYCHA Development Data Book (1 Jan 2025) | NYCHA via NYC Open Data (`evjd-dqpz`) | CSV · 346 | <https://data.cityofnewyork.us/d/evjd-dqpz> |
| **C** | 311 Service Requests, "Water System" (counts only) | NYC 311 / OTI (`76ig-c548` + `erm2-nwe9`) | JSON API · 11,252 | <https://data.cityofnewyork.us/d/76ig-c548> · <https://data.cityofnewyork.us/d/erm2-nwe9> |
| **D** | Historical daily weather, Central Park | Open-Meteo (ERA5, ECMWF/Copernicus) | JSON API · 4,534 | <https://open-meteo.com/en/docs/historical-weather-api> |

**A note on source C.** NYC split its 311 dataset in December 2025, so the download script
queries both halves and combines them. Only aggregate counts are downloaded. Dataset A holds
no tenant information, so **no personal data enters this repository**.

**Keys.** `tds` is the development ID: primary key in B, foreign key in A.
1 HCF = 748 US gallons. Full field-by-field documentation is in `docs/04_data_dictionary.md`.

---

## How the pipeline works

```
download_data.py        four public sources  ->  data/raw/ + raw_manifest.csv
        |
notebook 01             SQLite build, quality audit, cleaning C1-C9,
                        gap labels, metering coverage  ->  panel_labeled.csv
        |
notebook 02             ten figures, subgroup comparisons,
                        cluster bootstrap, sampling check
        |
notebook 03             baselines vs candidate, leakage checks,
                        Rule A vs Rule B, sensitivity, cost, priority list
        |
reports/                16 result tables + 10 figures + final report
dashboard.html          interactive version of all of the above
```

**Two layers, deliberately separated.** There are no records of confirmed leaks anywhere in
the public data, so the method cannot be trained to detect leaks directly. Instead it
(1) predicts each development's expected use for the month, then (2) flags months that sit
far from expected. Keeping these apart is what makes the result defensible without ground
truth.

**Cleaning: 66,432 raw bills to 28,635 clean metered bills.** Only impossible or unusable
rows were removed. Extreme but possible values were kept and flagged, because abnormal
consumption is the thing being looked for.

| Rule | What it does | Rows removed |
|---|---|---|
| C1 | Standardise types, dates and text | 0 |
| C2 | Drop exact duplicate rows | 4,660 |
| C3 | Drop rows with no month, development ID or consumption | 749 |
| C4 | Keep the five boroughs (drop scattered "FHA" houses) | 26,258 |
| C5 | Drop accounts with no meter | 2,498 |
| C6 | Drop sewer-only and fire-service lines | 2,611 |
| C7 | Drop invalid billing periods (≤ 0 or > 62 days) | 898 |
| C8 | Drop negative consumption | 0 |
| C9 | De-duplicate meter-period bills, keeping the actual read | 123 |

**The documented join (`q07`).** A `LEFT JOIN` from `bills_clean` to `developments` keeps
every bill. 28,635 rows before, 28,635 after, so **no fan-out**; 1,174 unmatched rows trace
to 32 development IDs absent from the Data Book and are listed in
`reports/unmatched_developments.csv`.

**Validation split, by date and never shuffled.** Train ≤ Dec 2021 (7,308 months),
validate on 2022 (731), test Jan 2023 to May 2025 (1,570). A random split would let the
model see 2024 in order to predict 2023.

---

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/sylvainenzo/DSA2050-END-PROJECT.git
cd DSA2050-END-PROJECT

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

---

## Steps to reproduce

```bash
# 1. Download the four public sources into data/raw/ (about 2 minutes)
python src/download_data.py

# 2. Run the notebooks in order, each with Restart & Run All
jupyter lab
```

| Order | Notebook | Produces |
|---|---|---|
| 1 | `notebooks/01_acquisition_quality.ipynb` | SQLite database, quality audit, cleaning log, labelled panel |
| 2 | `notebooks/02_eda_sampling.ipynb` | Figures 1 to 8, subgroup tables, bootstrap intervals, sampling check |
| 3 | `notebooks/03_baseline_evaluation.ipynb` | Metric comparison, rule comparison, sensitivity, costs, priority list |

Outputs land in `reports/` (16 CSV tables) and `reports/figures/` (ten PNGs).

**Reproducibility.** Every random operation is seeded and the bootstrap uses a fixed seed,
so a fresh clone produces byte-identical outputs. Each member ran all three notebooks from a
clean copy and confirmed the numbers match the report.

SQL lives in `sql/queries.sql` as 13 named blocks plus two views. The notebooks run them by
name, and they can also be pasted straight into DB Browser for SQLite.

---

## Repository map

```
README.md                     this file
CONTRIBUTIONS.md              individual contributions, signed
requirements.txt, .gitignore

data/README.md                sources, licences, how to get the data
data/raw/                     downloaded files (git-ignored, rebuilt by the script)
data/processed/               SQLite database + labelled panel (git-ignored)
data/sample/                  15-row previews (committed, so the repo is readable)
data/raw_manifest.csv         URL, rows, size and SHA-256 of every download

notebooks/01_acquisition_quality.ipynb
notebooks/02_eda_sampling.ipynb
notebooks/03_baseline_evaluation.ipynb

sql/queries.sql               13 named queries + 2 views
src/download_data.py          acquisition
src/water_utils.py            shared functions used by all three notebooks

docs/01_project_charter.md    stakeholder, decision, questions, success measures
docs/02_source_register.md    provenance and licence check
docs/03_work_plan.md          week-by-week owners and deliverables
docs/04_data_dictionary.md    every field, type and meaning
docs/05_decisions_log.md      every exclusion and judgement call, with row counts
docs/06_interim_memo.md       Week 3 findings memo
docs/07_ab_test_protocol.md   randomised experiment design
docs/08_report_and_slides_outline.md

reports/final_report.pdf      the written report
reports/*.csv                 16 result tables
reports/figures/*.png         ten labelled figures
slides/presentation.pdf       the deck
dashboard.html                interactive dashboard, opens in any browser
```

---

## Outputs you can open without running anything

| File | What it shows |
|---|---|
| `dashboard.html` | The whole analysis, interactive. Double-click it; no server needed |
| `reports/final_report.pdf` | The written report |
| `reports/priority_list.csv` | **The answer to the decision question**: every development, its gap months, its abnormal months and its recommended action |
| `reports/metric_comparison.csv` | Baselines vs candidate on train, validation and test |
| `reports/rule_comparison.csv` | Rule A vs Rule B on the same development-months |
| `reports/sensitivity_table.csv` | How the flag rate and lift move with the threshold |
| `reports/cost_of_errors.csv` | The cost case, with and without the largest flag |
| `reports/cleaning_log.csv` | Row counts before and after each cleaning rule |
| `reports/bootstrap_ci_by_borough.csv` | Borough estimates with 95% cluster-bootstrap intervals |

---

## Roles and contributions

All three members worked on this project as a single group across all five weeks. The lead
roles below record who was **accountable** for a stage and who answers questions on it in
the oral defence. They do not mean that one member worked on a stage alone: every notebook
was run by all three, and no figure, table, query or number entered the report until at
least two members had reproduced it independently.

| Member (ID) | Lead role | Weeks | Notebook owned | Report sections | Slides |
|---|---|---|---|---|---|
| **Sylvain Biket** (674139) | Data and SQL lead | 1–2 | `01_acquisition_quality` | 3, 4, 5 | 1–3 |
| **Victor Apamo** (673804) | EDA and uncertainty lead | 3 | `02_eda_sampling` | 6, 9 | 4, 5, 9 |
| **Whitney Jebor** (673308) | Modelling and evaluation lead | 4 | `03_baseline_evaluation` | 7, 8, 10 | 6–8 |

### Sylvain Biket — Data and SQL lead

- Wrote `src/download_data.py` and the raw manifest with SHA-256 hashes of every download.
- Found that NYC had split the 311 dataset in December 2025 and changed the script to query
  both halves, recovering the 2013–2019 complaints that would otherwise have been missing.
- Built `data/processed/water.db` and wrote all 13 SQL queries and two monthly views.
- Ran the documented join and its row-count check (`q07`): no fan-out, 1,174 unmatched rows
  traced to 32 development IDs.
- Wrote and justified cleaning rules C1 to C9, keeping extreme but possible values.
- Designed the measurement-gap labels and the metering-coverage rule.
- Kept `docs/05_decisions_log.md`; wrote `data/README.md` and the source register.
- **Verified:** re-ran notebook 03 on a fresh clone and checked the cost figures.

### Victor Apamo — EDA and uncertainty lead

- Produced and annotated all ten figures in `reports/figures/`.
- Established the central finding that gaps, not consumption, dominate reliability.
- Ran the cluster bootstrap over whole developments (2,000 draws), on the argument that
  months from the same development are correlated so resampling rows would understate
  uncertainty. Showed the Bronx − Queens difference of 100 gal/apt/day has a 95% interval of
  [−7, 197], which includes zero.
- Ran the sampling comparison: 1,000 repeated 25% samples, simple random against
  borough-stratified, showing stratification helps only slightly.
- **Challenged the group's starting assumption** that an estimated bill is about as good as
  a real reading, and rejected it. This changed the modelling design.
- Investigated and discarded the weather hypothesis (r = −0.01).
- Wrote `docs/06_interim_memo.md` and, as the member who wrote neither notebook 01 nor 03,
  ran the Week 5 independent fresh-clone test.

### Whitney Jebor — Modelling and evaluation lead

- Designed the two-layer method that made the project workable without ground truth.
- Built the baselines and the gradient-boosting candidate, fitted with an absolute-error
  loss so a single extreme reading cannot drag the model.
- Wrote the five leakage checks, each enforced by an `assert` in notebook 03.
- Compared Rule A and Rule B on the same 691 development-months.
- Chose the operating threshold on the **validation** year, not on test.
- Ran the sensitivity, cost and failure-case analysis, inspecting the ten largest errors by
  hand and classifying them as reversing spikes, partial metering or level shifts.
- Built the priority list and wrote `docs/07_ab_test_protocol.md`, including the honest
  finding that a 10% effect is not detectable with today's metered portfolio.
- **Verified:** re-ran notebook 01 from the raw downloads and confirmed the cleaning counts.

### Done jointly by all three

The charter, source register and work plan. The data dictionary. The choice of a time-based
split and the decision to label gaps before flagging. The executive summary, the framing, the
recommendations and monitoring plan, and the references. This dashboard. The slide deck and
the rehearsal. The proof-read of the report.

**How we checked each other.** We met twice a week. In the first meeting we agreed the
week's scope against the brief; in the second we ran each other's notebooks with Restart and
Run All on a fresh clone and challenged the results. One branch per member, and every merge
into `main` needed a pull request reviewed by a different member.

Signatures and date are in [`CONTRIBUTIONS.md`](CONTRIBUTIONS.md).

---

## Methodological choices worth defending

These are the decisions most likely to be questioned, and the reasoning behind each.

**Why not just use a citywide threshold?** Because developments are not comparable.
Rule A flags 12.5% of months and puts 35% of its flags on the largest third of
developments; Rule B flags 8.3%, puts 11% on the largest third, and its flags coincide with
311 supply spikes 3.4 times as often as chance. Rule A also cannot score the 29 partially
metered developments at all.

**Why keep a model that only beats persistence by 1.5%?** We report this honestly rather
than hiding it. The candidate had the lowest *validation* error, so it was the pre-committed
choice for flagging. But the useful finding for NYCHA is the opposite of an impressive one:
*"compare with the last actual reading"* does almost all the work, and is far simpler to
operate. The report says so.

**Why was the threshold not tuned on the test set?** Choosing k from the test table would be
leakage. The smallest k whose 2022 validation flag rate stays within crew capacity is 4.5,
and we then report how it behaved on test rather than adjusting it.

**Why exclude estimated reads from the model?** Because they are carried-forward guesses,
not measurements, and including them would teach the model that water use barely changes.

**Why a cluster bootstrap rather than an ordinary one?** Months from the same development
are correlated. Resampling rows would produce intervals that are far too narrow and would
make borough differences look real when they are not.

---

## Limitations

- **No ground truth.** Without inspection or repair records we cannot measure how many flags
  are real problems or how many leaks were missed. Every accuracy claim here is about
  predicting water use, not about detecting leaks.
- **Coarse corroboration.** A 311 spike in a borough says little about one development, and
  weather comes from a single point in Central Park.
- **Coverage.** 29 of 104 developments are only partly metered, about 50 a month still have
  metered bills by 2025, and 898 quarterly bills were dropped. Borough intervals are wide.
- **Snapshot attributes.** Apartment counts come from the 1 January 2025 Data Book and are
  assumed constant back to 2013.
- **Association, not cause.** Nothing here explains *why* the Bronx uses more water per
  apartment or why estimates are rising. Meter failure, access problems and staffing are all
  consistent with the data.
- **Generalisation.** These results describe NYCHA in New York. The method transfers to
  another utility only where bills record reading status, zone sizes are known and incident
  logs exist.

---

## AI assistance

We used an AI assistant (Claude, by Anthropic) to draft starter code, SQL query structure and
document templates, to explain methods, and to help draft the report.

Every figure, number and statement comes from our own run of the notebooks on the downloaded
data. We verified the work by re-running every notebook from a fresh clone, comparing each
number in the report against the notebook output, reading every SQL query and cleaning rule,
and checking row counts against the NYC Open Data portal. Interpretations and recommendations
are the group's own, and each member can explain the methods and results in the oral defence.

Full declaration in [`CONTRIBUTIONS.md`](CONTRIBUTIONS.md) and Section 12 of the report.

---

## Licences

Datasets A, B and C are published under the
[NYC Open Data Terms of Use](https://www.nyc.gov/html/data/terms.html).
Dataset D is published by Open-Meteo under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — *weather data by Open-Meteo.com*.

This is student coursework submitted for DSA 2050 at USIU-Africa. See `data/README.md` for
the per-source licence notes.
