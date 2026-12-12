# Final Project 08 · Wheat Seed Varieties (LDA with shrinkage)

- **Dataset:** UCI Seeds (210 kernels, 7 geometric features, 3 varieties: Kama, Rosa, Canadian)
- **Model:** Linear discriminant analysis (lsqr solver) with tuned `shrinkage`
- **Main metric:** Accuracy (stratified 5-fold CV on a 75% training split, 25% held-out test)

## Results

| Model | CV Accuracy (mean) |
|---|---|
| Majority-class dummy | 0.338 |
| Gaussian naive Bayes | 0.929 |
| Logistic regression | 0.930 |
| **LDA (shrinkage = 0.0)** | **0.968 ± 0.035** |

| Test-set metric | Value |
|---|---|
| Accuracy | 0.925 |
| Balanced accuracy | 0.924 |
| Macro F1 | 0.924 |
| ROC AUC (macro, OvR) | 0.994 |

## Figures

![Class balance](figures/fig01_class_balance.png)
![PCA scree](figures/fig02_pca_scree.png)
![Imputation](figures/fig03_imputation.png)
![CV folds](figures/fig04_cv_folds.png)
![Model comparison](figures/fig05_model_comparison.png)
![Learning curve](figures/fig06_learning_curve.png)
![Validation curve](figures/fig07_validation_curve.png)
![Confusion matrix](figures/fig08_confusion_matrix.png)
![Per-class metrics](figures/fig09_per_class_metrics.png)
![ROC curve](figures/fig10_roc_curve.png)
![LDA vs PCA](figures/fig11_lda_vs_pca.png)

## Three technical insights

<!-- TODO (yours): write 3 insights, each citing a figure and a number. -->

## Limitations

<!-- TODO (yours): 2 limitations of the model/data. -->
