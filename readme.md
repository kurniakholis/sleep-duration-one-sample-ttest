# Sleep Duration Statistical Analysis using One Sample T-Test

## Project Overview

This project analyzes whether the average sleep duration in the dataset significantly differs from the WHO-recommended sleep duration of 7 hours per day using inferential statistics in Python.

The analysis includes:

- Exploratory Data Analysis (EDA)
- Shapiro-Wilk Normality Test
- One Sample T-Test
- Confidence Interval Analysis
- Effect Size (Cohen’s d)

---

## Dataset

Dataset: Sleep Health and Lifestyle Dataset

Source: Kaggle

The dataset contains information related to:
- Sleep duration
- Physical activity
- Stress level
- BMI category
- Occupation
- Heart rate
- Sleep disorder
- Other lifestyle and health indicators

---

## Research Question

Does the average sleep duration significantly differ from the WHO-recommended sleep duration of 7 hours per day?

---

## Statistical Methods

### 1. Exploratory Data Analysis (EDA)
Used to visually inspect the distribution of sleep duration data through histograms and descriptive statistics.

### 2. Shapiro-Wilk Normality Test
Used to evaluate whether the sleep duration data follows a normal distribution.

### 3. One Sample T-Test
Used to determine whether the sample mean sleep duration significantly differs from the benchmark value of 7 hours.

### 4. Confidence Interval
Used to estimate the likely range of the true population mean sleep duration.

### 5. Cohen’s d Effect Size
Used to measure the practical magnitude of the difference between the sample mean and the benchmark.

---

## Key Findings

- The sleep duration data was not perfectly normally distributed based on the Shapiro-Wilk test.
- Despite the normality violation, the large sample size supported the robustness of the one-sample t-test under the Central Limit Theorem.
- The one-sample t-test indicated a statistically significant difference between the sample mean and the WHO benchmark.
- The sample mean sleep duration was slightly higher than 7 hours per day.
- Cohen’s d indicated a relatively small practical effect size.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy

---

## Project Structure

```bash
sleep-duration-one-sample-ttest/
│
├── data/
│   └── Sleep_health_and_lifestyle_dataset.csv
│
├── notebook/
│   └── analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

---

## Conclusion

The analysis suggests that the average sleep duration in the dataset is statistically higher than the WHO-recommended sleep duration of 7 hours per day.

However, the effect size analysis indicates that the practical magnitude of the difference is relatively small.

---

## Author

Kurnia Kholis