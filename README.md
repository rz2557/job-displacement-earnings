# What does losing a job early in a career cost?

Preliminary analysis of how an early-career layoff or plant closing affects earnings, using the NLSY79. Course project for Computational Social Science, NYU Abu Dhabi.


## Question

Among NLSY79 respondents with at least two years of work experience, does a first layoff or plant closing at 3-10 years of experience leave a lasting scar on earnings relative to similar workers who were never separated? Does the scar differ by sex, race and region?

## Design

- **Treated:** 2,026 workers with a first layoff or plant closing 3-10 years into the labor market. **Control:** 1,056 workers with no job separation in the window.
- **Outcome:** log real annual wage income (2021 dollars), positive income only.
- **Time alignment:** labor-market entry = birth year + highest grade + 6; event time K = years since displacement, K = -2 to 12.
- **Methods:** survey-weighted within-person difference-in-differences (person-level bootstrap), event-study regressions with calendar-year effects and person-clustered standard errors (Holm-corrected), propensity-score (ATT) weighting on AFQT, education, age, sex, race and pre-event earnings, plus attrition and covariate-balance checks.

## Preliminary findings

- Weighted DiD: log income falls by about 0.61, then 0.42 relative to controls; intervals exclude zero.
- Displaced workers are not behind before the event (median pre-event earnings $15.6k vs $16.7k) and fall behind and stay behind after it.
- The scar appears for both sexes and in all three racial groups; the dollar gap is larger for men.
- Pre-trend tests reject parallel trends in the simpler event-study models and do not reject in the richest specification, so long-run effects remain model-dependent.
- Treated workers also drop out of the survey faster (64% vs 72% still interviewed in 2022), which is a threat to validity.

## Contents

| File | Description |
|---|---|
| `job_displacement_analysis.ipynb` | Full analysis (Python: pandas, statsmodels). Outputs cleared. |

## Reproducing

The NLSY79 extract is not included. Download it from the [NLSY79 Investigator](https://www.nlsinfo.org/investigator/) and save it as `latest_3_NLSY_79.csv`. The notebook was written for Google Colab; replace the `files.upload()` call with a local path if running elsewhere.
