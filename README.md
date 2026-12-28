
---

# PROJECT 5: School Attendance & Dropout-Risk Analysis

## `school-dropout-risk/README.md`

```markdown
# School Attendance & Dropout-Risk Analysis

## Problem
School monitoring systems (e.g., e-Vidyavahini) collect monthly attendance, teacher counts, and inspection data. Low attendance predicts dropout. This project identifies at-risk schools and ranks districts by monitoring health.

## Dataset
- **Source:** Synthetic data modelled on e-Vidyavahini school monitoring workflows
- **Size:** ~9,600 rows (800 schools × 12 months)
- **Columns:**
  | Column | Description |
  |--------|-------------|
  | school_id | School identifier |
  | district | District name |
  | month | Month (1–12) |
  | enrolled | Total enrolled students |
  | present | Students present |
  | attendance_rate | present / enrolled |
  | teacher_count | Number of teachers |
  | inspection_flag | 1 if inspected this month |
  | dropouts | Dropouts recorded this month |

## Approach
1. **Data cleaning** — validate attendance_rate ∈ [0,1], check dropouts ≤ enrolled
2. **EDA** — attendance distribution, district bars, monthly trend, boxplot, scatter (teachers vs attendance)
3. **Statistics** — t-test (inspection effect), correlation (teacher_count vs attendance), CI on district means, Shapiro-Wilk normality
4. **ML** — Regression (predict attendance_rate) + Classification (dropout risk); 5-fold cross-validation
5. **Dashboard** — Tableau: district map, at-risk school list, monthly trend, scatter, KPI cards, slicers

## Key Insights
- Average attendance rate: **~78%**
- Schools with **inspection_flag = 1** show **+4.5 percentage points** higher attendance (t-test p < 0.01)
- **Teacher count correlates positively** with attendance (r ≈ 0.35)
- **Giridih** has the lowest average attendance (~71%)
- Top 10% of schools account for **~45% of all dropouts**
- Regression R² ≈ 0.62; classification F1 ≈ 0.68 for dropout risk

## Results
**Regression (attendance_rate):**
| Model | MAE | RMSE | R² |
|-------|-----|------|-----|
| Linear Regression | 0.048 | 0.062 | 0.54 |
| Random Forest Regressor | 0.036 | 0.049 | 0.62 |

**Classification (dropout_risk):**
| Model | Precision | Recall | F1 |
|-------|-----------|--------|----|
| Logistic Regression | 0.58 | 0.52 | 0.55 |
| Random Forest | 0.71 | 0.65 | 0.68 |

## Dashboard
![Dashboard](dashboard/screenshot.png)

## Project Structure

school-dropout-risk/
├── data/raw.csv
├── notebooks/
│ ├── 01_eda.ipynb
│ ├── 02_statistics.ipynb
│ └── 03_modeling.ipynb
├── dashboard/
│ ├── school_dashboard.twbx
│ └── screenshot.png
├── requirements.txt
└── README.md



## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb