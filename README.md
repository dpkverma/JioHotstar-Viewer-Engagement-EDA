# JioHotstar Viewer Engagement EDA

End-to-end exploratory data analysis of a messy, simulated JioHotstar viewing-session export: from raw CSV to a clean, analysis-ready dataset, and then to findings a content strategy team can act on.

> **Note:** the dataset is simulated for practice. It is not real JioHotstar user data.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458)
![matplotlib](https://img.shields.io/badge/matplotlib-visualisation-11557c)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## Table of Contents
1. [Business Problem](#business-problem)
2. [Dataset](#dataset)
3. [Approach](#approach)
4. [Key Findings](#key-findings)
5. [Visual Highlights](#visual-highlights)
6. [Judgement Calls and Data Trust](#judgement-calls-and-data-trust)
7. [Repository Structure](#repository-structure)
8. [How to Run](#how-to-run)
9. [Tech Stack](#tech-stack)
10. [Limitations and Next Steps](#limitations-and-next-steps)

---

## Business Problem
A streaming platform's content team reviews viewing data every quarter to decide which shows to renew, which time slots to change, and where viewers drop off mid-episode. The quarter's raw export had real-world quality problems: mixed date and time formats, gaps from app crashes, and duplicate rows from a tracking script that fired twice on reconnects.

The goal was to clean this export with clearly justified decisions, then answer questions such as:
- Which devices and genres hold viewers until the end?
- Which genre and device combinations under-perform or over-perform?
- Does the IPL season (March to May) show up in engagement?

## Dataset
`data/hotstar_viewer_engagement.csv`: 800 rows and 15 columns of viewing sessions, January to June 2024.

| Column | Description |
|---|---|
| `user_id` | Viewer ID (a user can appear in many sessions) |
| `content_title` | Show, match or episode watched |
| `genre` | Cricket, Drama, Comedy, Reality Show, Kids, News, Regional Cinema, Thriller, Devotional |
| `language` | Audio language of the session |
| `device` | Mobile, Smart TV, Laptop or Tablet (some blanks) |
| `subscription_plan` | Free, Mobile Plan, Super Plan, Premium Plan |
| `city` | Viewer's city |
| `age` | Viewer age (some blank or invalid) |
| `watch_date` | Session date, in mixed formats |
| `start_time` | Session start time, in 24-hour and 12-hour formats |
| `watch_duration` | Minutes watched (text with "min", negatives, extreme values, blanks) |
| `percent_completed` | Percentage of the content watched |
| `data_consumed_mb` | Data used in the session (MB) |
| `rating` | 1 to 5 stars (about 54% blank) |
| `subtitles_used` | Yes / No (some blank) |

## Approach

**1. Data cleaning**

| Issue | Treatment | Why |
|---|---|---|
| `age` blanks and invalid values (for example 145) | Values outside 13 to 90 set to missing, then filled with the median | Age is right-skewed, so the median is more robust than the mean |
| `device` blanks | Filled with `Unknown` | The device was never recorded; guessing would invent data |
| `watch_duration` text, blanks | Stripped `min`, converted to float, blanks filled with the genre median | Session length differs by genre, so a genre-level median is fairer than one global value |
| `rating` (about 54% blank) | Left as NaN, plus an `is_rated` flag | Most viewers never rate; filling would create a false average |
| `subtitles_used` blanks | Filled with `Unknown` | Keeps the three states (Yes, No, not recorded) separate |
| Exact duplicates (35 rows) | Dropped | All 15 columns match, which is consistent with the double-fire tracking bug |
| Near-duplicates (15 rows) | Kept one row, set `device` to `Unknown` | Same user, content, date, start time and duration with only the device different; there is no time gap that would indicate a real re-login |
| Negative `watch_duration` (32 rows) | Converted with `abs()` | Data usage and completion stayed consistent with the positive value, so it looked like a sign error |
| `watch_duration` above 800 minutes (5 rows) | Dropped | A clear gap follows the dense 600 to 780 minute group, so these looked like logging errors |

Final dataset: **745 rows** (800 raw, minus 35 exact duplicates, 15 near-duplicates and 5 extreme sessions).

**2. Date and time standardisation.** Five different date formats were parsed into one `datetime`. All numeric dates were confirmed to be day-first: slash dates never have a second part above 6 and dash dates have months from 1 to 6, and the data spans January to June only. This avoids silently swapping day and month. Date and time were combined into `watch_timestamp`, and `day_of_week`, `month` and a weekend flag were derived.

**3. Feature engineering.** `age_group` (Teen, Young, Adult, Mature Adult, Senior), `prime_time_flag` (start between 7 PM and 11 PM), `completion_bucket` (Dropped-off up to 25%, Partial up to 90%, Full above 90%) and `high_completion_flag` (80% or more).

**4. Analysis.** Univariate, bivariate and multivariate views, using histograms, boxplots, bar charts, a line chart and a pair plot.

## Key Findings

1. **Device vs completion.** Laptop has the highest average completion (65.7%). Mobile (60.8%) and Smart TV (60.0%) are close together, and Tablet is lowest among known devices (54.5%). Smart TV has the most sessions but not the best completion, so improving "continue watching" and recommendations there has the largest reach.
2. **Device + genre.** **Tablet + Devotional** (46.4% average completion, 10 sessions) is the weakest reliable combination, so the content format or tablet experience for this genre needs attention. The top and bottom combinations overall involve the `Unknown` device with only 4 to 5 sessions each, so they are low-confidence and should be re-checked once device tracking is fixed. Among known devices, **Laptop + Reality Show** (70.1%) and **Laptop + News** (68.6%) over-perform.
3. **Genre vs watch time.** **Drama** has the highest total watch time (5,698 minutes) and the highest session count, so it has both reach and engagement. **Kids** is lowest on both.
4. **IPL seasonality.** Cricket watch time spikes sharply in **March** (about 2,476 minutes, roughly 3 to 8 times any other month). Total platform watch time also peaks in March, but it does not stay clearly elevated through May, so the IPL effect is mainly a Cricket-genre effect. Cricket promotions should launch before March.
5. **Subscription plan vs session length.** Median session length is similar across plans (37 to 43 minutes). The higher Mobile Plan average (60 minutes) comes from a few very long sessions, so plan type is not a strong driver of session length.

## Visual Highlights

**Watch duration, before and after outlier treatment**

![Watch duration before and after outlier treatment](images/watch_duration_distribution.png)

**Average completion by device**

![Average percent completed by device](images/device_completion.png)

**Total watch time by genre**

![Total watch time by genre](images/genre_watch_duration.png)

**Monthly total watch time (Jan to Jun 2024)**

![Monthly total watch time](images/monthly_watch_duration.png)

**Monthly Cricket watch time (IPL spike)**

![Monthly Cricket watch time](images/monthly_cricket_watch_duration.png)

**Multivariate view (pair plot)**

![Pair plot by subscription plan](images/pairplot.png)

Longer sessions consume proportionally more data, while completion and age show no strong relationship with the other variables. The extreme sessions are visible as a separate cluster, and the pattern looks similar across all four plans.

## Judgement Calls and Data Trust
These decisions were made without 100% certain evidence, so they affect how much the numbers should be trusted:
- **Negative durations** were treated as sign errors and made positive.
- **Sessions above 800 minutes** were dropped based on a visible gap in the data, not a business rule.
- **Near-duplicate rows** had their device set to `Unknown`, which weakens any device-level result that involves them.
- **Age range 13 to 90** is a business assumption, not a fixed rule.
- **Rating** was not imputed, so rating analysis only reflects the roughly 46% of sessions that were rated.
- **Missing `watch_duration`** was filled with the genre median, which slightly shrinks variation within each genre.

## Repository Structure
```
JioHotstar-Viewer-Engagement-EDA/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── data/
│   └── hotstar_viewer_engagement.csv
├── notebooks/
│   └── JioHotstar_Viewer_Engagement_EDA.ipynb
└── images/
    ├── watch_duration_distribution.png
    ├── device_completion.png
    ├── genre_watch_duration.png
    ├── monthly_watch_duration.png
    ├── monthly_cricket_watch_duration.png
    └── pairplot.png
```

## How to Run
```bash
git clone https://github.com/dpkverma/JioHotstar-Viewer-Engagement-EDA.git
cd JioHotstar-Viewer-Engagement-EDA

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook notebooks/JioHotstar_Viewer_Engagement_EDA.ipynb
```
Run the notebook from inside the `notebooks/` folder so the relative paths (`../data`, `../images`) resolve. All outputs are already saved in the notebook, so it can also be read directly on GitHub without running it.

## Tech Stack
Python, pandas, NumPy, matplotlib, seaborn (pair plot and some charts), SciPy, Jupyter.

## Limitations and Next Steps
- The dataset is simulated and small (745 clean sessions), so combination-level results (device by genre) rest on small groups, some under 10 sessions.
- Seasonality is based on one half-year window; a full year, or several years, is needed to confirm an IPL effect.
- Next steps: add a significance test (for example ANOVA or Kruskal-Wallis) for the device completion gap, and analyse drop-off by content title to guide renewal decisions.

## Author
**Deepak** · [LinkedIn](https://www.linkedin.com/in/deepak-b5a7b23b3/) · [GitHub](https://github.com/dpkverma)
