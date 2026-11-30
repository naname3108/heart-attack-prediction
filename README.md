# Heart Attack Risk Prediction

Data mining project that predicts heart attack risk from routine clinical measurements, comparing a **Random Forest** with a **Support Vector Machine (SVM)**.

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| Random Forest | **98.36%** | 99.01% | 97.09% | 98.04% |
| SVM (RBF kernel, C = 25) | 93.44% | 90.65% | 94.17% | 92.38% |

*Numbers from the run saved in the notebook (70/30 split). The final report's run gave 98.48% for Random Forest and 88% for SVM; Random Forest has no fixed seed, so results move slightly between runs.*

Data mining team project, Missouri State University, Spring 2024.
Team: **Anh Minh Nhat Doan**, Shadman Sakib, Tony Astuhuaman and Ryan Eskridge.

## What we did

1. **Data.** 1,319 patient records with age, gender, heart rate, systolic and diastolic blood pressure, blood sugar, and the cardiac biomarkers CK-MB and troponin.
2. **Exploration.** Class balance, distributions, box plots and a correlation heatmap.
3. **Cleaning.** Removed outliers in heart rate, CK-MB, troponin and blood sugar with the IQR rule (812 records left), then standardised the features.
4. **Models.** Random Forest and an RBF-kernel SVM (parameters chosen with grid search, as described in the report), evaluated on accuracy, precision, recall, F1 and the confusion matrix.

**Takeaway:** Random Forest handled the mix of vital signs and biomarker levels better than SVM, with very few false alarms (99% precision).

## How to run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
# download Medicaldataset.csv next to the notebook (see data/README.md)
jupyter notebook heart_attack_prediction.ipynb
```

## Documents

- [Final report (PDF)](docs/Final_Report.pdf)

## Tech

Python, pandas, scikit-learn (Random Forest, SVM), matplotlib, seaborn, Jupyter.
