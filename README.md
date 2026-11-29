# Smoking and Health Analysis Dashboard

**Student:** Pradeepa Venkatachalam | **Tool used:** Power BI

## 1. Project overview
This dashboard examines smoking status, smoking intensity and duration, and clinical health outcomes across 10,000 patient records to highlight where respiratory, cardiovascular, and organ risks concentrate. It is intended for healthcare analysts, clinical planners, and public-health reviewers evaluating smoking-related health patterns.

## 2. Dataset
The dataset (`Smoking_Health_Analysis.csv`) contains **10,000 rows** and **15 columns** covering diagnosis dates from **January 1, 2021** to **September 30, 2026**, across patients aged **18 to 85** (average age **51.25**) in five regions (`North`, `West`, `South`, `East`, and `Central`). Each row includes patient demographics (`Patient_ID`, `Age`, `Gender`, `Region`, `Diagnosis_Date`), smoking metrics (`Smoking_Status`, `Cigarettes_Per_Day`, `Years_Smoking`), and health/clinical indicators (`Diagnosed_Organ`, `Health_Condition`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, and `Resting_Heart_Rate_bpm`). The dashboard covers overall patient and smoker counts, cigarettes per day and years of smoking, affected organs and diagnosed health conditions, age group and smoking status breakdowns, and cholesterol across blood pressure risk categories.

## 3. Data preparation
- **Checks done:** Verified all 10,000 rows and 15 columns for missing/null values (**0 missing values** across every column), checked for duplicate rows and duplicate `Patient_ID` entries (**0 duplicates**), and confirmed data types for numeric fields (`Age`, `Cigarettes_Per_Day`, `Years_Smoking`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, `Resting_Heart_Rate_bpm`), text fields, and `Diagnosis_Date`.
- **Fields I created:**
  - `Age Group` (DAX `SWITCH` calculated column): Groups `Age` into `"18-29"` (`<= 29`), `"30-44"` (`<= 44`), `"45-59"` (`<= 59`), and `"60+"`.
  - `BP Risk Category` (DAX nested `IF` calculated column): Classifies blood pressure into `"Lower Range"` (`Systolic_BP_mmHg < 120 && Diastolic_BP_mmHg < 80`), `"Elevated"` (`Systolic_BP_mmHg <= 129 && Diastolic_BP_mmHg < 80`), and `"High"` (all other readings).
- **How I treated data issues / exclusions:** Kept the raw dataset in `data/` completely untouched without overwriting source columns or dates. Retained explicit non-event labels (`No Diagnosed Condition` and `No Recorded Organ Condition`) rather than deleting rows, and filtered out those non-event labels on the recorded condition KPI visuals (`5,772` recorded health conditions and `7,227` recorded organ patients) so counts reflect actual recorded conditions.

## 4. KPI definitions
- **Total Patients:** Distinct/row count of `Patient_ID` (`10,000` / `10K` across the full dataset).
- **Current Smokers:** Count of patients filtered to `Smoking_Status = "Current Smoker"` (`3,015` patients, or `30.15%` of total patients).
- **Recorded Health Conditions / Recorded Organ Patients:** Count of patients with a diagnosed condition (`Health_Condition <> "No Diagnosed Condition"`, equaling `5,772` patients) and count of patients with an affected organ (`Diagnosed_Organ <> "No Recorded Organ Condition"`, equaling `7,227` patients).

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Smoker share and daily intensity:** Out of **10,000** patients, **3,015** (**30.15%**) are Current Smokers, **2,722** (**27.22%**) are Former Smokers, and **4,263** (**42.63%**) have Never Smoked; Current Smokers average **17.11** cigarettes per day and **17.67** years of smoking.
2. **Respiratory and organ burden:** **7,227** patients have a recorded organ condition, led by **Lungs** (**2,792** records) and **Heart** (**2,197** records), while **5,772** have a diagnosed health condition—most notably **COPD** (**717**), **Reduced Lung Function** (**689**), **Asthma** (**550**), and **Coronary Artery Disease** (**530**).
3. **Age, smoking duration, and blood pressure risk:** Older adults (`60+`, **3,734** patients) form the largest age cohort, longer average smoking durations appear in conditions such as **Coronary Artery Disease** (**10.35** average years smoking), and **6,049** patients fall into the **High** blood pressure risk category with an average total cholesterol of **197.81 mg/dL** (compared to **195.35 mg/dL** in **Lower Range** and **195.73 mg/dL** in **Elevated**).

## 7. Recommendations
1. **Target smoking-cessation support at Current Smokers:** Because **30.15%** (**3,015** patients) actively smoke an average of **17.11** cigarettes per day for **17.67** years, prioritize structured cessation programs and early lung/cardiovascular screening for heavy and long-term smokers.
2. **Focus preventive screening on respiratory and cardiovascular risk groups:** Since respiratory issues (**COPD** at **717**, **Reduced Lung Function** at **689**) and **Lungs** (**2,792**) / **Heart** (**2,197**) organ records represent major burdens—especially among older age groups and higher blood pressure risk tiers—pair routine BP and cholesterol checks with targeted respiratory assessments.

## 8. How to use the dashboard
Click any bar, segment, or category on the charts to cross-filter the rest of the dashboard visuals (and use any applied report/page slicers or filter pane options) to inspect specific smoking statuses, age groups, blood pressure risk categories, or health conditions; click the selected element again or clear filters to return to the full 10,000-patient view.

## 9. Limitations
This dashboard reflects a single-page view of **10,000** records from **2021-01-01** to **2026-09-30** and does not establish direct medical causation or track longitudinal follow-up outcomes over time for individual patients. It also does not include unrecorded clinical variables such as exact pack-year history, medication adherence, diet/physical activity, or socioeconomic factors beyond the 15 columns provided.