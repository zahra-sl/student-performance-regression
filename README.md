# Student Performance Regression Analysis

How much does weekly study time explain exam scores, and does the teaching method make a difference? This project answers both questions on a synthetic dataset of 120 students, using simple linear regression, ANOVA, ANCOVA and a one-sample t-test.

It was completed as a course project for a university Regression course.

## Dataset

`students_performance.csv` has 120 rows and no missing values.

| Column | Description |
|---|---|
| `student_id` | Row identifier (1–120) |
| `study_hours` | Weekly study hours for the course (2.1–17.4) |
| `exam_score` | Final exam score (48.7–91.0) |
| `teaching_method` | Teaching method: A, B or C |

## What the notebook covers

1. **Exploratory analysis:** summary statistics, histograms, scatter plot, correlation
2. **Simple linear regression:** OLS fit, coefficient tests, R² from the model and by hand
3. **ANOVA and ANCOVA:** exam scores compared across the three teaching methods, without and with control for study hours
4. **One-sample t-test:** is the mean score above the passing mark of 60?
5. **Prediction and extrapolation:** confidence and prediction intervals, sensitivity to the slope, linear vs. quadratic model
6. **Residual analysis:** residual plots and the Shapiro–Wilk normality test

## Results

The fitted line is:

```
exam_score = 42.43 + 2.82 × study_hours
```

| Question | Result |
|---|---|
| Correlation between study hours and score | r = 0.839 |
| Variation in scores explained by study hours | R² = 0.704 |
| Effect of one extra study hour per week | +2.82 points (95% CI 2.49 to 3.16, p < 0.001) |
| Difference between teaching methods (one-way ANOVA) | Not significant (F = 0.017, p = 0.983) |
| Difference between teaching methods at equal study hours (ANCOVA) | Significant but small (F = 5.62, p = 0.005; R² rises from 0.704 to 0.731) |
| Mean score compared with 60 | 69.98, significantly higher (t = 11.70, p < 0.001) |
| Normality of residuals (Shapiro–Wilk) | Not rejected (p = 0.595) |

Predictions are only reasonable inside the observed range of study hours. At 30 hours the line predicts a score of 127, which is impossible on a 100-point exam.

## Files

| File | Content |
|---|---|
| `student_performance_regression.ipynb` | Full analysis with code, plots and comments |
| `students_performance.csv` | Dataset |
| `report_en.pdf` | Written report |

## How to run

```bash
pip install numpy pandas matplotlib seaborn scipy statsmodels notebook
jupyter notebook student_performance_regression.ipynb
```

Keep the CSV file in the same folder as the notebook, then choose **Run All**.
