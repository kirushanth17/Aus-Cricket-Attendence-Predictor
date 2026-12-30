# 🏏 Australian ODI Attendance Predictor

### Predicting Cricket Stadium Attendance Using Machine Learning

[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-blue)]()
[![Python](https://img.shields.io/badge/Python-3.x-yellow)]()
[![Project](https://img.shields.io/badge/ML%20Zoomcamp-Capstone-green)]()
[![Status](https://img.shields.io/badge/Status-In%20Progress-orange)]()

---

## 📌 Project Overview

Cricket stadiums can sometimes have large numbers of empty seats, even when matches are expected to attract considerable public interest.

But what if match organizers could estimate how many spectators might attend a match before it takes place?

Could historical match information help predict stadium attendance? Could those predictions help organizers make better decisions about marketing, audience targeting and ticket pricing?

This project explores these questions through a machine-learning regression approach.

The initial implementation focuses on historical **Australian One Day International (ODI) cricket matches**, using match-related information to predict spectator attendance.

The project is being developed as part of the **Machine Learning Zoomcamp Capstone Project**.

---

## 💡 1. How the Idea Started

The original motivation for this project came from observing Sri Lankan cricket.

There are matches where stadiums appear to have significant numbers of empty seats. This raised an interesting question in my mind:

**What if cricket organizers could predict expected attendance before a match and plan their marketing activities accordingly?**

For example:

- If a match is expected to attract fewer spectators, organizers could increase promotional activities.
- Marketing campaigns could target particular audience groups.
- Ticket prices or promotional offers could potentially be adjusted to encourage attendance.
- If a match is expected to attract a large crowd, organizers could prepare stadium operations and resources accordingly.

The idea was not simply to predict a number. It was to explore whether attendance prediction could eventually support better decision-making in cricket event management.

### Why not start with Sri Lankan cricket?

My initial intention was to investigate this problem using Sri Lankan cricket matches.

However, I could not find a sufficiently reliable and accessible historical dataset containing official stadium attendance figures for Sri Lankan venues.

Without reliable historical attendance records, building and evaluating a meaningful prediction model would be difficult.

Instead of abandoning the idea, I decided to look for another cricket environment where historical attendance data was available.

### How I found the Australian dataset

During this search, I discovered a research publication titled:

*An Economic Analysis of Attendance Demand for One Day International Cricket*

The publication by Sacheti, Gregory-Smith and Paton includes supplementary historical ODI datasets covering Australian and English cricket.

The supplementary data provided an opportunity to explore the same general problem using a different cricket environment.

I therefore decided to begin with Australian ODI matches as the first case study.

**The original motivation remains connected to Sri Lankan cricket, while Australia provides the initial dataset for developing and evaluating the machine-learning approach.**

---

## 🎯 2. Problem Definition

The problem can be expressed as a supervised machine-learning regression task.

Given information available before an Australian ODI match, estimate the number of spectators expected to attend that match.

### Input (X)

Potential pre-match information:

- Match venue
- Opponent team
- Match year and month
- Home and away team ratings
- Relative team strength
- Day or night match information
- Public holiday information
- International cricket activity at the venue

### Target (Y)

`att` — actual recorded spectator attendance.

### Expected output

A numerical prediction representing the estimated number of spectators.

For example, a hypothetical prediction might look like:

```text
Match: Australia vs India
Venue: Melbourne
Predicted Attendance: 42,500 spectators
```

*This is an illustrative example, not an actual model prediction.*

---

## 🎯 3. Project Objectives

The main objectives are:

1. Understand and investigate the historical Australian ODI dataset.
2. Identify potentially useful factors associated with match attendance.
3. Prepare a clean dataset suitable for machine learning.
4. Perform exploratory data analysis to understand attendance patterns.
5. Develop meaningful features from the available match information.
6. Train and compare multiple regression models.
7. Evaluate model performance using appropriate regression metrics.
8. Select a model based on validation performance.
9. Develop a reproducible prediction workflow.
10. Explore how attendance predictions could eventually support sports marketing and event-planning decisions.

---

## 📊 4. Dataset Information

### Dataset source

The project uses the historical Australian ODI attendance dataset obtained from the supplementary information accompanying the following publication:

**Sacheti, A., Gregory-Smith, I., & Paton, D. (2015).**

*Supplementary information for: An Economic Analysis of Attendance Demand for One Day International Cricket.*

Wiley Online Library.

- DOI: [10.1111/1475-4932.12239](https://doi.org/10.1111/1475-4932.12239)
- Supplementary file: `ecor12239-sup-0001-Supinfo.zip`
- [Official Wiley publication page](https://onlinelibrary.wiley.com/doi/10.1111/1475-4932.12239)

### Initial dataset overview

The Australian supplementary dataset was initially inspected and contains:

| Dataset property | Value |
|---|---:|
| Total observations | 347 |
| Total variables | 52 |
| Records with attendance values | 340 |
| Records with missing attendance | 7 |

These are initial inspection figures. Further data cleaning and validation are still required.

### Target variable

| Variable | Description | Role |
|---|---|---|
| `att` | Recorded spectator attendance | Target (Y) |

### Initial candidate features

The following variables are candidates for the first version of the model.

| Variable | Initial purpose |
|---|---|
| `venue` | Match venue |
| `opp` | Opponent team |
| `year` | Match year |
| `date` | Source of date-related features such as month |
| `homeicc` | Home team ICC rating |
| `awayicc` | Away team ICC rating |
| `ratingscer` | Relative team-rating measure; definition to verify |
| `dn` | Day/night match information; coding to verify |
| `hol` | Public holiday information |
| `intldays` | International cricket activity at the venue |

The exact definitions, coding and suitability of these variables will be verified using the supplementary Stata command files and dataset documentation.

Feature selection is not final. Additional variables may be considered after understanding their definitions and whether they would genuinely be available before a match.

### Data preparation principles

- Preserve the original source dataset.
- Investigate missing attendance records.
- Check for duplicate observations.
- Verify variable definitions and data types.
- Identify categorical and numerical variables.
- Avoid target leakage.
- Use only information reasonably available before the match for prediction.
- Document every significant cleaning and transformation decision.

**Dataset redistribution:** The original dataset is kept separately from the public repository while its redistribution permissions are being clarified. A converted CSV will be included only if redistribution is permitted. Converting a third-party dataset into CSV does not remove its original licensing restrictions.

---

## 🧠 5. Initial Machine Learning Approach

This project will follow a structured machine-learning workflow.

### Stage 1 — Data Understanding

- Load the original dataset.
- Understand all 52 variables.
- Inspect data types and value distributions.
- Identify missing values.
- Understand the meaning of the variables.
- Separate the target variable from candidate features.

### Stage 2 — Data Cleaning

- Handle missing attendance records.
- Investigate duplicate matches.
- Check inconsistent or invalid values.
- Correct data types.
- Document all cleaning decisions.

### Stage 3 — Exploratory Data Analysis (EDA)

Investigate questions such as:

- Which Australian venues attract the highest attendance?
- Does attendance differ between opponents?
- Are certain months associated with higher attendance?
- Do day and night matches show different attendance patterns?
- Is attendance associated with team ratings?
- Are there changes in attendance over time?

Visualizations will be used to identify patterns and potential relationships.

### Stage 4 — Feature Engineering

Potential engineered features include:

- Month extracted from match date.
- Difference between home and away team ratings.
- Categorical encoding for venues and opponents.
- Additional date-related features where justified.

Every feature will be evaluated for its predictive usefulness and availability before the match.

### Stage 5 — Model Training

The first models to investigate are:

| Model | Purpose |
|---|---|
| Dummy Regressor | Establish a baseline |
| Linear Regression | Understand basic relationships |
| Random Forest Regressor | Explore nonlinear relationships |

Additional models may be considered if they provide meaningful improvements.

### Stage 6 — Model Evaluation

The models will be compared using:

**MAE — Mean Absolute Error**

Measures the average absolute difference between actual and predicted attendance.

**RMSE — Root Mean Squared Error**

Penalizes larger prediction errors more heavily.

**R² — Coefficient of Determination**

Measures how much variation in attendance is explained by the model.

A time-aware validation strategy will be considered because the project uses historical match data and should test performance on later matches.

### Stage 7 — Model Selection

The final model will be selected based on validation results, prediction errors and generalization performance rather than complexity alone.

### Stage 8 — Deployment

The longer-term plan is to build a simple interface or API that allows users to provide pre-match information and receive an estimated attendance figure.

Deployment will be considered after the modelling workflow is working reliably.

---

## 🗺️ 6. Project Roadmap

| Phase | Work | Status |
|---|---|---|
| 01 | Identify real-world problem | Completed |
| 02 | Define project idea and scope | Completed |
| 03 | Find historical attendance dataset | Completed |
| 04 | Initial dataset inspection | Completed |
| 05 | Identify target variable | Completed |
| 06 | Verify all variable definitions | In progress |
| 07 | Establish GitHub repository | In progress |
| 08 | Clarify dataset redistribution permissions | Pending |
| 09 | Data cleaning and preparation | Not started |
| 10 | Exploratory data analysis | Not started |
| 11 | Feature engineering | Not started |
| 12 | Baseline and regression models | Not started |
| 13 | Model evaluation and selection | Not started |
| 14 | Prediction pipeline | Not started |
| 15 | Deployment | Not started |

**Current development focus:** Understanding the source dataset, verifying variable definitions, preparing the repository and establishing a reproducible data-processing workflow.

---

## 🗂️ 7. Repository Structure

The project is organized to separate datasets, experiments, reusable code, documentation and model artifacts.

```text
australian-odi-attendance-predictor/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   ├── 04_feature_engineering.ipynb
│   └── 05_model_training.ipynb
│
├── src/
│   ├── __init__.py
│   ├── data_preparation.py
│   ├── features.py
│   ├── train.py
│   └── predict.py
│
├── models/
│
├── docs/
│   ├── PROJECT_PROPOSAL.md
│   ├── REFERENCES.md
│   ├── DATA_DICTIONARY.md
│   ├── FEATURE_SELECTION.md
│   └── DATA_CLEANING_LOG.md
│
├── tests/
│
├── api/
│
├── .github/
│   └── workflows/
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

Some folders and files will be populated as development progresses.

---

## 🛠️ 8. Technology Stack

| Technology | Planned use |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine-learning models |
| Jupyter Notebook | Data exploration and experimentation |
| Git | Version control |
| GitHub | Source code and project documentation |
| FastAPI | Potential prediction API |
| Docker | Potential containerization |

The initial development will focus on Python, data preparation and Scikit-learn. Additional technologies will be introduced when necessary.

---

## ⚠️ 9. Scope and Limitations

### Current scope

- Australian One Day International cricket matches.
- Historical spectator attendance as the prediction target.
- Pre-match information as model inputs.
- Regression-based attendance prediction.

### Current limitations

- The initial dataset is relatively small.
- Seven observations have missing attendance values.
- Historical attendance patterns may not represent current spectator behaviour.
- The available data may not include every factor influencing attendance.
- The model's performance outside Australian ODI cricket is not established.
- Ticket-pricing and marketing effectiveness cannot be determined from attendance prediction alone.

### Important distinction

The current model aims to predict attendance. It does not directly predict the optimal ticket price or prove that a particular marketing campaign will increase attendance.

Those questions would require additional data and separate analysis.

---

## 🚀 10. Future Possibilities

If the initial approach produces useful results, possible future directions include:

- Exploring other countries and cricket formats.
- Investigating reliable Sri Lankan cricket attendance data.
- Comparing attendance patterns between cricket-playing countries.
- Exploring the relationship between ticket prices and attendance.
- Investigating the impact of marketing and promotional campaigns.
- Developing an attendance prediction tool for cricket event organizers.

These are potential extensions, not part of the initial model scope.

---

## 📚 11. References and Attribution

### Dataset source

Sacheti, A., Gregory-Smith, I., & Paton, D. (2015). *Supplementary information for: An Economic Analysis of Attendance Demand for One Day International Cricket.*

Wiley Online Library.

[https://doi.org/10.1111/1475-4932.12239](https://doi.org/10.1111/1475-4932.12239)

### Related research publication

Sacheti, A., Gregory-Smith, I., & Paton, D. (2016). An Economic Analysis of Attendance Demand for One Day International Cricket. *Economic Record*, 92(296), 121–136.

[https://doi.org/10.1111/1475-4932.12239](https://doi.org/10.1111/1475-4932.12239)

The original dataset is credited to its respective authors. This project independently explores a predictive machine-learning application using the supplementary data as its starting point. It does not aim to reproduce the original publication's econometric methodology or findings.

---

## 👨‍💻 12. About This Project

This is an educational machine-learning project developed as part of the Machine Learning Zoomcamp Capstone Project.

The project is an exploration of how machine learning could be applied to a real-world problem in cricket: understanding and predicting stadium attendance.

It begins with Australian ODI cricket, but the broader motivation comes from the potential to make cricket event planning and audience engagement more data-driven.

**Project status:** Active development.

**Contributions, suggestions and feedback are welcome.**





The historical cricket attendance data used in this project originates from the supplementary information accompanying Sacheti, Gregory-Smith and Paton's research paper. Please refer to docs/REFERENCES.md for the full citation. The MIT licence applies to this project's original code, not automatically to third-party research materials.