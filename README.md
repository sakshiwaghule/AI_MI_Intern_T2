# AI_MI_Intern_T2
Medical Appointment Data Cleaning
# 1. Objective
The primary goal of this project was to perform a comprehensive Data Quality Audit and Cleaning on the **Medical Appointment No Shows** dataset. This process ensures the data is reliable, complete, and ready for exploratory data analysis (EDA) or predictive modeling.

# 2. Dataset Profile
**Original Records:** 110,527
**Attributes:** 14 (including Patient ID, Appointment ID, Demographics, and Health Conditions)
**Target Variable:** `No-show` (Indicates if the patient attended their appointment)

# 3. Data Cleaning Workflow
The cleaning pipeline followed a structured approach to ensure data integrity:
**Missing Value Detection:** Utilized `.isnull().sum()` to pinpoint gaps in the data. Visual analysis was conducted via bar charts to identify any systemic data loss across columns.
* **High-Threshold Filtering:** Implemented a logic to automatically drop any columns containing more than 50% missing values to prevent the introduction of bias through excessive estimation.
**Custom Imputation Strategy:**
**Numerical Data:** Applied **Mean Imputation** to continuous variables (like Age) to maintain the central tendency of the distribution.
**Categorical Data:** Applied **Mode Imputation** (Most Frequent Value) to object-based columns to preserve the most likely classification.
**Validation & Verification:** A post-cleaning audit was performed to confirm a **zero-null state**, ensuring 100% data density.

# 4. Key Findings & Quality Report
**Data Completeness:** The original dataset was found to be exceptionally well-maintained, with 0% missing values across all primary features.
**Dimensionality:** No columns were dropped, as all attributes met the required data density thresholds.
**Final Output:** The resulting dataset, `Medical_Appointment_Final_Cleaned.csv`, is a validated, high-fidelity version of the original data, optimized for machine learning workflows.

# 5. Tools Used
**Python 3.x**
**Pandas:** For data manipulation and imputation.
**Matplotlib:** For missing data pattern visualization.
