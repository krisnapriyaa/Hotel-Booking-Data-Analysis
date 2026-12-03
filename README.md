# 🏨 Hotel Booking Data Analysis

## 📌 Project Overview

This project explores hotel booking data to understand booking trends, customer behaviour, cancellation patterns, and pricing differences between City Hotels and Resort Hotels.

The project applies data cleaning, exploratory data analysis (EDA), data visualisation, and statistical hypothesis testing using Python.

## 🎯 Objectives

- Explore hotel booking patterns.
- Identify monthly booking trends.
- Analyse Average Daily Rate (ADR) distributions.
- Compare cancellation rates between hotel types.
- Identify the most common guest countries.
- Statistically compare average ADR between City Hotels and Resort Hotels.

## 📂 Dataset

**Dataset:** Hotel Booking Demand

**Source:** [Kaggle – Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

- Original records: 119,390
- Original columns: 32

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## 🧹 Data Cleaning

The cleaning process included:

- Identifying and handling missing values.
- Checking and removing exact duplicate records.
- Investigating ADR outliers using the IQR method.
- Checking for invalid negative ADR values.
- Saving the cleaned dataset for further analysis.

Missing-value replacements were based on documented assumptions. Extreme ADR values were investigated rather than automatically removed.

## 📊 Exploratory Data Analysis

Five visualisations were created:

1. Hotel type booking distribution.
2. Monthly booking trends.
3. ADR distribution.
4. Cancellation rate by hotel type.
5. Top 10 guest countries.

Each visualisation includes an interpretation of the observed pattern.

## 🧪 Statistical Hypothesis Testing

**Research Question:** Is there a significant difference in average ADR between City Hotels and Resort Hotels?

**Null Hypothesis (H₀):** There is no significant difference in average ADR between the two hotel types.

**Alternative Hypothesis (H₁):** There is a significant difference in average ADR between the two hotel types.

**Test Used:** Welch's Independent Two-Sample T-Test

**Significance Level:** 0.05

### Results

| Metric | Result |
|---|---:|
| City Hotel Mean ADR | 110.99 |
| Resort Hotel Mean ADR | 99.03 |
| Mean Difference | 11.96 |
| T-statistic | 29.62 |
| P-value | 2.03 × 10⁻¹⁹¹ |
| Cohen's d | 0.219 |
| 95% Confidence Interval | 11.17 – 12.75 |

### Interpretation

The p-value is significantly below 0.05. Therefore, the null hypothesis is rejected.

The results provide strong statistical evidence that the average ADR differs between City Hotels and Resort Hotels. City Hotels have an average ADR approximately 11.96 units higher than Resort Hotels.

The standardized effect size (Cohen's d = 0.219) indicates a small effect.

## 📌 Key Conclusion

This project demonstrates how data science techniques can be used to explore hotel booking patterns, understand cancellation behaviour, investigate pricing differences, and perform statistical testing.

## ⚠️ Limitations

- The analysis uses historical booking records.
- Missing-value handling involves documented assumptions.
- Extreme ADR values may represent genuine bookings.
- Statistical significance does not imply causation.
- Findings may not represent current hotel booking behaviour.

## 🚀 How to Run

1. Download the notebook from this repository.
2. Download the dataset from the Kaggle link above.
3. Open [Google Colab](https://colab.research.google.com/).
4. Upload the notebook and dataset.
5. Run the notebook cells in order.

## 👩‍💻 Author

**K K Krisnapriyaa**

B.Tech – Information Technology

**Project:** Hotel Booking Data Analysis
