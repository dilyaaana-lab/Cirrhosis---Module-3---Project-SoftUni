<div align="center">

# 🩺 Liver Cirrhosis & Lab Marker Analysis

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" />
  <img src="https://img.shields.io/badge/Seaborn-9333ea?style=for-the-badge&logo=python&logoColor=white" />
</p>

</div>

---

## 🧬 What is Cirrhosis?

> **Cirrhosis** is a chronic liver disease characterized by liver damage and scarring, which leads to liver dysfunction. Common causes include liver infections (such as Hepatitis C), long-term alcohol consumption, and medication-induced liver injury.

---

## 💉 Key Laboratory Markers

Blood tests for cirrhosis evaluate liver synthetic function, detoxification capacity, cellular injury, and portal hypertension.

| Marker | Expected Level in Cirrhosis | Clinical Interpretation |
| :--- | :---: | :--- |
| **Albumin (ALB)** | Low (`<35–50 g/L`) | Indicates impaired synthetic function, leading to fluid accumulation (ascites or swelling). |
| **Prothrombin Time (PT) / INR** | Prolonged / Elevated | Reflects reduced production of blood-clotting factors, increasing bleeding risk. |
| **Total / Direct Bilirubin (BIL)** | Elevated | Shows impaired bilirubin clearance, which can cause jaundice. |
| **Platelet Count** | Low (`<150 × 10⁹/L`) | Caused by decreased thrombopoietin production and splenic sequestration due to portal hypertension. |
| **AST & ALT** | Variable (Mildly elevated / Normal) | Indicators of ongoing liver cell injury. |
| **ALP & GGT** | Normal to Elevated | Elevations suggest bile duct stress or cholestasis. |
| **Creatinine & Sodium** | Rising CREA / Low Na | Monitored for kidney involvement and fluid imbalance (e.g., hepatorenal syndrome). |
| **Total Proteins (PROT)** | Low / Variable | Measured alongside albumin to assess overall protein synthesis. |

---

## 🧮 AST/ALT Ratio: Calculation & Clinical Meaning

The **AST/ALT ratio** (also known as the **De Ritis ratio**) is calculated by dividing the Aspartate Aminotransferase (AST) level by the Alanine Aminotransferase (ALT) level:

$$\text{De Ritis Ratio} = \frac{\text{AST}}{\text{ALT}}$$

### Clinical Significance

* **Ratio > 2:1** — Classically associated with **alcohol-related liver disease**.
* **Ratio < 1** — More typical in **non-alcoholic fatty liver disease (NAFLD)** or **chronic viral hepatitis** (though the ratio can rise above 1 as cirrhosis progresses).

---

## 🗄️ Data & Methodology

This project combines and standardizes two clinical datasets to explore lab value relationships and distinguish healthy blood donors from patients with liver disease:

| Dataset File | Description | Status |
| :--- | :--- | :---: |
| `HepatitisCdata.csv` | Clinical lab markers for healthy blood donors and Hepatitis C / Fibrosis / Cirrhosis patients. | ![Cleaned](https://img.shields.io/badge/Standardized-8b5cf6) |
| `indian_liver_patient.csv` | Clinical liver patient records used for cross-dataset validation and marker comparison. | ![Cleaned](https://img.shields.io/badge/Standardized-8b5cf6) |

### Data Preprocessing

* **Unit Standardization:** Converting `Albumin` and `Total Proteins` from `g/dL` to `g/L` ($\times 10$), and `Bilirubin` from `mg/dL` to `µmol/L` ($\times 17.1$).
* **Mapping:** Gender (`m`/`f`) and disease category standardization.
* **Missing-Value Handling:** Checked via `isnull().sum()` and resolved using `dropna()`.

---

## 📊 Visualizations & Correlation Matrix

### 1. Boxplots
Used to compare the distribution of liver lab values across age groups (`< 30`, `30–45`, `46–60`, `60+`) and gender.

### 2. Correlation Matrix (Spearman Correlation)
Used to evaluate relationships between key laboratory markers and disease categories.

| Marker | ALB | BIL | AST | ALT | ALP | PROT |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ALB** | **1.00** | -0.42 | -0.35 | -0.12 | -0.28 | 0.68 |
| **BIL** | -0.42 | **1.00** | 0.51 | 0.29 | 0.34 | -0.25 |
| **AST** | -0.35 | 0.51 | **1.00** | 0.74 | 0.31 | -0.09 |
| **ALT** | -0.12 | 0.29 | 0.74 | **1.00** | 0.26 | 0.04 |
| **ALP** | -0.28 | 0.34 | 0.31 | 0.26 | **1.00** | -0.11 |
| **PROT** | 0.68 | -0.25 | -0.09 | 0.04 | -0.11 | **1.00** |

> **Interpretation Scale:** Strong Positive (`> 0.5`) | Moderate Positive (`0.2 to 0.5`) | Weak / None (`-0.2 to 0.2`) | Negative (`< -0.2`)



## Two datasets from Kaggle

Using two datasets from ***Kaggle*** (https://www.kaggle.com/) :

**Hepatitis C Prediction Dataset**

https://www.kaggle.com/datasets/fedesoriano/hepatitis-c-dataset


and


**Indian Liver Patient Records** 

https://www.kaggle.com/datasets/uciml/indian-liver-patient-records


## References and Literature

Primary Academic Literature and Medical Textbooks
* **Shargel, L., & Yu, A. B. C.** *Applied Biopharmaceutics & Pharmacokinetics* (7th Ed.) — Reference for physiological clearance, hepatic metabolism, and pharmacokinetic principles.
* **Bulgarian Medical Textbooks (Internal Medicine & Hepatology):** Academic literature on liver pathology, diagnostic interpretation of hepatic enzymes (AST, ALT, ALP), bilirubin metabolism, and chronic liver diseases (Hepatitis & Cirrhosis).

---

Python Documentation \& Visualization Guides
* **Pandas Development Team:** *Pandas Documentation — Data Manipulation, Cleaning & Standardization.* Available at: [https://pandas.pydata.org/docs/](https://pandas.pydata.org/docs/)
* **NumPy Developers:** *NumPy Reference Guide & Mathematical Functions.* Available at: [https://numpy.org/doc/](https://numpy.org/doc/)
* **Matplotlib Development Team:** *Matplotlib Documentation & Histogram Visualization Guides (`matplotlib.pyplot.hist`).* Available at: [https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html)
* **Pandas Visualization Guide (Histograms & Distributions):** *Chart Visualization — Histograms (`DataFrame.plot.hist`).* Available at: [https://pandas.pydata.org/docs/user_guide/visualization.html#histograms](https://pandas.pydata.org/docs/user_guide/visualization.html#histograms)

---
Online Medical Courses \& Educational Resources
* **Udemy Medical Courses:** Specialized video lectures and clinical case studies on Hepatology, Liver Cirrhosis, and Viral Hepatitis pathophysiology and lab diagnostics.
* **Jupyter Notebook Documentation:** Markdown and LaTeX formatting guides for scientific data analysis and reporting.
