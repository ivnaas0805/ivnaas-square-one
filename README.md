# Square One Chess Player Rating (Elo) Prediction

**Candidate Name:** Saanvi D<br>
**Roll Number:** 260101085

## Overview
This repository contains my solution for the Square One recruitment task hosted by IITG.ai.

### Task 1: Chess Player Rating (Elo) Prediction
- **Approach:** Exploratory data analysis (EDA), data cleaning and validation, chess move feature engineering, and tabular/ML modeling to predict `white_elo` and `black_elo` evaluated by Mean Absolute Error (MAE).
- **Files:**
  - `task1/solution.ipynb`: End-to-end EDA, cleaning, validation, and model training pipeline.
  - `task1/submission.csv`: Generated predictions (`id,elo`).
  - `task1/requirements.txt`: Python dependencies for Task 1.
Predict the White and Black players' Elo ratings from game metadata and move sequences. The solution uses data cleaning, chess-aware feature engineering and regression models, evaluated using mean absolute error (MAE).
Exploratory data analysis and cleaning
- The raw training set contained 144,134 rows. Consolidating duplicate game IDs produced 142,634 unique games.
- Investigated inconsistent Elo strings, missing ratings, duplicate records, result labels, SAN/UCI notation and time-control formats.
- Normalized rating values and treated invalid or missing targets as missing rather than imputing them. After cleaning, 356 White and 357 Black ratings were missing.
- Normalized time-control categories and extracted base time and increment where available. These fields were frequently missing.
Feature engineering
Parsed UCI moves and replayed games using python-chess to derive features such as move counts, captures, checks, castling, promotions and piece movement. Added game-phase features and encoded relevant metadata. White and Black ratings were modeled separately.
Model comparison
The following combined validation MAEs were recorded during the original experiments:
Model	Validation MAE<br>
Linear Regression	218.931<br>
Random Forest	214.282<br>
XGBoost	208.926<br>
CatBoost was also trained and used for the final Kaggle submission.<br> The recorded Kaggle score was 226 MAE. Validation and leaderboard scores are measured on different data and need not match.<br>
Submission
The prediction file contains 14,732 rows with id and elo columns, in sample-submission order. Each test game has a White and a Black prediction
