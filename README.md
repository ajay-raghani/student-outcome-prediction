# Predicting Student Dropout and Academic Success

Predicts whether a student will **drop out, stay enrolled or graduate**, using 4,424 records from a Portuguese higher education institution.

## Results

All choices were made by 5-fold cross-validation on 80% of the students. The other 20% were used once, at the end.

| Model | CV macro F1 | Test macro F1 | Test accuracy | Dropouts found |
|---|---|---|---|---|
| **XGBoost (selected by CV)** | 0.730 | 0.684 | 73.1% | 69% |
| Gradient boosting | 0.727 | 0.690 | 73.0% | 69% |
| LightGBM | 0.727 | 0.698 | 73.3% | 69% |
| Random forest | 0.725 | 0.725 | 77.4% | 73% |
| Logistic regression | 0.724 | 0.690 | 72.5% | 68% |
| Bagged forest | 0.723 | 0.723 | 76.5% | 71% |
| Always predict "Graduate" | - | 0.222 | 49.9% | 0% |

- **No model is clearly best.** The CV differences are smaller than the variation between folds.
- **Class weights helped** macro F1 (0.694 to 0.717 on average), at a small cost in accuracy.
- **One semester of results is enough for most of the performance:** macro F1 is 0.575 at enrolment, 0.693 after one semester and 0.730 after two.
- **Students who are still enrolled are the hardest to identify.**

## Run it

```bash
pip install -r requirements.txt
jupyter notebook student_outcome_prediction.ipynb
```

The full run takes several minutes.

## Files

- `student_outcome_prediction.ipynb`: analysis, models and results
- `report.pdf`: project report
- `dataset.csv`: the data
- `figures/`: charts created by the notebook

## Limitations

The data comes from one institution, and the results show associations, not causes. The model uses gender, age and family background, so check its errors for each group before any real use.

## Data credit

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict Students' Dropout and Academic Success*. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89 (CC BY 4.0)
