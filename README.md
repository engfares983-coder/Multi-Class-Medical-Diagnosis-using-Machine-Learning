# 🏥 Biomechanical Features for Orthopedic Patients Classification

This repository contains a Machine Learning project to classify patients into three orthopedic categories (**Hernia, Spondylolisthesis, or Normal**) using biomedical features extracted from the pelvis and spine.

## 📌 Project Overview
Automating the detection of spinal abnormalities assists orthopedic surgeons in making faster, data-driven diagnoses. This project trains and evaluates a **Random Forest Classifier** optimized for handling class imbalance to achieve stable predictions.

## 📊 Dataset Features (EDA)
The dataset comprises 6 biomechanical attributes derived from lateral radiographs:
* `pelvic_incidence`: Angle of pelvic incidence.
* `pelvic_tilt`: Pelvic tilt value.
* `lumbar_lordosis_angle`: Angle of lumbar lordosis.
* `sacral_slope`: Sacral slope measurement.
* `pelvic_radius`: Pelvic radius value.
* `degree_spondylolisthesis`: Grade or degree of spondylolisthesis.
* `class`: Target label (`Hernia`, `Spondylolisthesis`, `Normal`).

## 🛠️ Tech Stack & Dependencies
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Core Libraries:** `scikit-learn`, `pandas`, `numpy`

## 🤖 Model & Optimization
* **Algorithm:** Random Forest Classifier (`n_estimators=100`)
* **Handling Imbalance:** Applied `class_weight='balanced'` and training data balancing to ensure robust classification across minority medical classes.

## 📈 Evaluation Results
The final Random Forest model achieved an **overall accuracy of 80%**. Below is the detailed classification report:

| Medical Condition | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **Hernia** | 0.60 | 0.50 | 0.55 | 12 |
| **Normal** | 0.71 | 0.75 | 0.73 | 20 |
| **Spondylolisthesis** | 0.96 | 1.00 | 0.98 | 24 |
| **Overall Accuracy** | | | **0.80** | **56** |

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Run the Jupyter Notebook and execute all cells to reproduce the results.
