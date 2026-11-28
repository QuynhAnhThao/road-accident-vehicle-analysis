# 🚗 Road Accident & Vehicle Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black)

## Project Overview

This project analyses road crash and vehicle data in Victoria, Australia, to explore accident patterns, crash severity, and vehicle characteristics.

The project includes data profiling and cleaning using Python, followed by interactive visualisation in Power BI.



## Data Sources

This project uses two road crash datasets from Victoria, Australia:

- **Accident:** Crash details, severity, casualties, dates, and road conditions.
- **Vehicle:** Vehicle types, characteristics, occupancy, and crash involvement.

The datasets are linked using `ACCIDENT_NO`.

The raw datasets are included in the [`data/raw/`](data/raw/) folder, and the cleaned datasets are available in [`data/processed/`](data/processed/).

## Tools & Technologies

- **Python:** pandas, NumPy, Matplotlib
- **Power BI:** Power Query, DAX, interactive dashboards
- **Jupyter Notebook:** Data profiling and cleaning

## Data Preparation

The data preparation process is documented in two notebooks:

- [`01_data_profiling.ipynb`](notebooks/01_data_profiling.ipynb): Examines missing values, duplicates, unusual values, and data consistency.
- [`02_data_cleaning.ipynb`](notebooks/02_data_cleaning.ipynb): Handles missing and invalid values, standardises categories, applies imputation, and validates the cleaned datasets.

Accidents with inconsistent vehicle counts are excluded from the cleaned datasets and saved separately as exception records.


## Power BI Dashboard

The interactive Power BI report contains three pages:

### 1. Road Crash Overview & Severity Analysis

Examines crash trends, severity distribution, accident types, and DCA groups.

![Road Crash Overview](dashboard/screenshots/Crash%20Overview%20%26%20Severity.png)

### 2. Crash Patterns & Road Environment Analysis

Explores crash patterns by day, time, road type, speed zone, and traffic control.

![Crash Patterns](dashboard/screenshots/Crash%20Patterns%20%26%20Road%20Environment.png)

### 3. Vehicle Involvement & Safety Analysis

Analyses vehicle types, vehicle age, occupancy status, and their relationships with crash severity.

![Vehicle Analysis](dashboard/screenshots/Vehicle%20Analysis.png)


## Key Findings & Insights

### 1. Crash frequency and severity tell different stories

Rear-end and same-direction crashes were the most common, with **52,607 crashes** and a **25.18% severe-crash rate**.

Opposing and crossing movement crashes occurred less frequently (**24,237 crashes**) but had a much higher severe-crash rate of **43.24%**.

This shows why looking only at crash counts can be misleading. Some less frequent crash types have a much higher proportion of fatal or serious injury outcomes.

### 2. Run-off-road crashes had a high severity rate

Around **95.8% of fixed-object crashes** were classified as run-off-road or loss-of-control crashes. This group had a **52.36% severe-crash rate**.

The high proportion of severe crashes makes this group worth examining further, particularly where vehicles leave the road and collide with roadside objects.

### 3. Weekend and overnight crashes were more severe

Friday recorded the highest number of crashes, while Sunday had a higher severe-crash rate of approximately **42%**.

The rate was particularly high on Sundays between **3 AM and 5 AM**, reaching approximately **53%**.

Although crash numbers were lower during some overnight periods, a larger proportion of these crashes resulted in fatal or serious injuries.

### 4. Crash severity varied by speed zone

Most recorded crashes occurred in urban speed zones, particularly **50–60 km/h** areas.

However, crashes in higher-speed zones generally had higher severe-crash rates.

This suggests that areas with the most crashes are not necessarily the same areas where crashes have the most serious outcomes.

### 5. Motorcycles and quad bikes had higher crash severity

Motorcycles and quad bikes had a **49.29% severe-crash rate**, compared with **35.88% across all vehicle types**.

The rate remained relatively high for both newer and older motorcycles and quad bikes. Vehicle type therefore appears to be an important consideration alongside vehicle age when examining crash severity.

---

## Recommendations

Based on these findings, three areas could be considered for further road-safety investigation.

### 1. Focus on high-severity time periods

Weekend nights and early mornings had relatively high severe-crash rates.

Road-safety agencies could examine these periods more closely to understand whether factors such as speeding, fatigue, or impaired driving contributed to the recorded crashes.

Depending on the findings, targeted enforcement or awareness campaigns could be considered.

### 2. Review locations with severe crash patterns

Run-off-road, fixed-object, and opposing/crossing movement crashes were associated with higher severity rates.

Further analysis could identify locations where these types of crashes occur repeatedly. Road conditions, lighting, barriers, and intersection layouts could then be reviewed to determine whether safety improvements are needed.

### 3. Pay more attention to motorcycle safety

Motorcycles and quad bikes had a higher severe-crash rate than the overall vehicle population, regardless of vehicle age.

Further investigation could examine the circumstances of these crashes, including road conditions and rider characteristics.

The results could help inform motorcycle safety education, awareness activities, or other targeted measures.

## Project Structure

```text
road-accident-vehicle-analysis/
├── dashboard/
│   ├── road-crash-dashboard.pbix
│   └── screenshots/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   └── 02_data_cleaning.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```


## How to Run

1. Clone the repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebooks in order:
   - `01_data_profiling.ipynb`
   - `02_data_cleaning.ipynb`
4. Open the Power BI report in the `dashboard/` folder.

The cleaning notebook exports the processed datasets to `data/processed/`.

## Limitations

Some missing values were imputed using median values, which may not represent actual vehicle characteristics. Records with inconsistent vehicle counts were excluded from the cleaned datasets but preserved separately for traceability.
