# How Much Does Playing at Home Increase a Team's Win Rate?

**Course Project:** Cisco Data Analytics Essentials  
**Author:** [Abreham123-op](https://github.com/Abreham123-op)  
**Status:** Phase 1 – Problem Definition & Data Identification

---

## 1. Problem Definition
In football (soccer), playing at home is widely believed to give teams a major competitive edge through familiar pitch conditions, reduced travel fatigue, and crowd support. This project investigates historical match records to quantify that edge rather than relying on intuition.

- **Core Question:** How much does playing at home increase a team's win rate?
- **Initial Hypothesis:** Home teams win significantly more matches than away teams (roughly 45%–50% of total games) and achieve a higher average goal difference across seasons.
- **Value of the Analysis:** Quantifying home-field advantage helps coaches adjust away-match tactics, enables sports analysts to build more accurate match-prediction baselines, and shows club management how home conditions correlate with results.
- **Analysis Type:** Primarily **Descriptive Analytics** (measuring historical win rates, draws, losses, and goal averages), with optional **Diagnostic Analytics** (examining shots on target, cards, or fouls to explore *why* the gap occurs).

---

## 2. Data Sources & Elements
Data is sourced from open historical sports archives:
- **Primary Source:** [Football-Data.co.uk](https://www.football-data.co.uk/) (Historical CSV match files)
- **Secondary Reference:** [Kaggle – European Soccer Database](https://www.kaggle.com/datasets/hugomathien/soccer)

### Key Data Elements
| Column / Element | Description |
| :--- | :--- |
| `Div` / `Season` | League division and season year |
| `Date` | Match date |
| `HomeTeam` / `AwayTeam` | Participating clubs |
| `FTHG` / `FTAG` | Full-time home goals and full-time away goals |
| `FTR` | Full-time result (`H` = Home Win, `D` = Draw, `A` = Away Win) |

---

## 3. Data Cleaning & Preparation
*[In Progress – Will document missing value checks, duplicate removal, date standardization, and league filtering steps once raw CSVs are imported.]*

---

## 4. Analysis & Visualizations
*[In Progress – Will embed summary tables and charts comparing Home Win %, Draw %, Away Win %, and multi-season trends here.]*

---

## 5. Key Findings & Reflection
*[In Progress – Will compare final results against the initial hypothesis and summarize actionable takeaways.]*