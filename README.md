# Student Performance Data Cleaning, Integration & Analysis Report

## 1. Project Objective
The goal of this project is to clean, preprocess, enrich, and visualize a student academic performance dataset in Google Colab using Python (`pandas` and `matplotlib`).

---

## 2. Dataset Overview
The final merged dataset contains **19 columns** combining student academic records with department metadata:

* **Student & Demographics:** `Student_ID`, `Name`, `Gender`, `Department`, `Section`
* **Engagement & Background:** `Attendance_Pct`, `Study_Hours_Per_Week`, `Internet_Access`, `Parental_Education`, `Extracurricular`
* **Subject Scores:** `Math`, `Python`, `Statistics`, `DBMS`, `English`
* **Exam & Derived Metrics:** `Exam_Date`, `Avg_Score` (mean of the 5 subject scores)
* **Department Metadata (Merged):** `HOD`, `Block`

---

## 3. Data Cleaning & Preprocessing
The following steps were performed on the raw dataset:

1. **Duplicate Removal:**
   * Removed duplicate records using `df.drop_duplicates()` and reset the DataFrame index.
2. **Missing Value Imputation:**
   * **Categorical columns:** Filled missing `Gender` values with `"Unknown"`, `Parental_Education` with the mode (`"High School"`), and `Extracurricular` with `"None"`.
   * **Numerical columns:** Filled missing values in `Attendance_Pct`, `Study_Hours_Per_Week`, `Math`, `Python`, and `English` using each column's median.
3. **Feature Engineering:**
   * Created `Avg_Score` as the row-wise mean across `Math`, `Python`, `Statistics`, `DBMS`, and `English`.
4. **Data Integration (Merge):**
   * Merged department-level details (`HOD` and `Block`) onto the student dataset using a left join on `Department`:
     * **CS:** Dr. Ramesh (Block A)
     * **IT:** Dr. Anitha (Block A)
     * **ECE:** Dr. Suresh (Block B)
     * **Mechanical:** Dr. Mohan (Block C)
     * **Commerce:** Dr. Latha (Block D)
5. **Export:**
   * Saved the cleaned and merged dataset to CSV (`cleaned_students.csv`) with `index=False`.

---

## 4. Exploratory Data Visualization
Using `matplotlib`, a 2×2 visual dashboard was created to inspect:
1. **Score Distribution by Subject** (Boxplot across all 5 subjects)
2. **Average Score by Department** (Bar chart comparing departmental performance)
3. **Attendance % vs. Average Score** (Scatter plot)
4. **Study Hours Per Week Distribution** (Histogram)

---

## 5. Data Quality Notes & Next Steps
If you plan to do further modeling or reporting, consider addressing these remaining edge cases observed in the dataset:
* **Gender casing:** Standardize `FEMALE` and `male` to `Female` and `Male` (`df["Gender"] = df["Gender"].str.title()`).
* **Study hours outliers:** `Study_Hours_Per_Week` contains a negative value (`-4.0` for `S1218`) and unusually high values (`70.0`–`90.0` for `S1198`, `S1333`, `S1048`, `S1387`).
* **Low score outliers:** `Statistics` has extreme low values (`0.0` for `S1406`, `2.0` for `S1261`).

---

## 6. Conclusion
The raw student dataset was successfully deduplicated, imputed, enriched with department metadata (`HOD` and `Block`), and summarized through `Avg_Score` and `matplotlib` visualizations, resulting in an analysis-ready CSV.
