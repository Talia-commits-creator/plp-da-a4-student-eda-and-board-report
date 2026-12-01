# PLP Data Analytics Assignment 4
## Student EDA and Duka Electronics Board Report

This repository contains two data analytics engagements completed using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Engagement 1: Student Performance Analysis

The first engagement explores student performance data from 1,200 simulated learners across six Kenyan counties.

The analysis investigates:
- Student performance and performance bands.
- Attendance and study-hour patterns.
- Differences across gender, school type, and county.
- Relationships between study hours, attendance, and academic performance.
- Areas requiring targeted educational support.

### Key Findings

1. The overall average student score was 72.01.
2. Approximately 8.25% of students were classified as At Risk.
3. Study hours had a positive correlation with average scores (r = 0.704).
4. Private schools recorded an average score approximately 5.55 points higher than public schools.
5. Nairobi had the highest proportion of At Risk students (9.24%).

### Recommendations

- Prioritise targeted academic support in Nairobi and Mombasa.
- Investigate attendance and study habits and strengthen structured learning support.

### Limitations

The dataset is simulated. Correlation does not establish causation, and other factors affecting academic performance may not be represented.

## Engagement 2: Duka Electronics H1 2026 Board Report

The second engagement analyses 1,000 simulated sales transactions from January to June 2026.

### Key Findings

- Total revenue was KES 71,792,500.
- Nairobi contributed KES 26,106,100 in revenue.
- Laptops generated the highest product revenue at KES 41,535,000.
- Overall Q2 revenue was slightly lower than Q1.
- Eldoret recorded the strongest branch-level quarter-on-quarter growth, while Mombasa and Nakuru experienced declines.

### Board Recommendations

Protect Nairobi's strong revenue base, investigate the declines in Mombasa and Nakuru, and examine the growth opportunities in Eldoret and Kisumu.

### One-Page Board Report

![Duka Electronics Board Report](reports/duka_board_report.png)

### Interactive Dashboard

[Open the Duka Electronics H1 2026 Dashboard](https://datastudio.google.com/reporting/a119dc7f-c0e0-4351-8426-72c4320ec262)

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   pip install -r requirements.txt

3. Run the data generator:

   python generate_data.py

4. Open student_eda.ipynb to explore student performance.
5. Open board_report.ipynb to explore Duka Electronics sales.

## Repository Contents

- generate_data.py: Dataset generation scripts.
- student_eda.ipynb: Student performance exploratory data analysis.
- board_report.ipynb: Duka Electronics analysis and board report.
- figures/: Exported charts and dashboard screenshots.
- reports/: Final one-page board report.
- dashboard.md: Interactive dashboard link and documentation.
- requirements.txt: Required Python libraries.

## Board Summary (150 Words)

Duka Electronics generated KES 71.79 million in revenue from 1,000 transactions during the first half of 2026. Nairobi was the strongest branch, contributing KES 26.11 million, making it an important revenue base to protect. Laptops dominated product performance, generating KES 41.54 million, or approximately 57.9% of total revenue. Although overall revenue remained relatively stable between the first and second quarters, performance varied considerably across branches. Eldoret recorded the strongest quarter-on-quarter growth at approximately 49.94%, while Mombasa and Nakuru experienced declines of 25.46% and 26.52%, respectively. These differences suggest that management should avoid relying solely on overall revenue figures when evaluating branch performance. The board should protect Nairobi's performance, investigate the causes of declining sales in Mombasa and Nakuru, and identify the practices contributing to growth in Eldoret and Kisumu. Product concentration in laptops also warrants monitoring to manage revenue risk.
