# Experimental Results

## 1. Experimental Setup

This section presents the experimental evaluation of a fine-tuned RoBERTa Transformer model for identifying informative COVID-19 English tweets.

| Parameter | Configuration |
|---|---|
| Pre-trained Model | RoBERTa-base |
| Framework | TensorFlow 2.7.0 |
| Transformer Library | Hugging Face Transformers |
| Optimizer | Adam |
| Learning Rate | 5e-5 |
| Training Epochs | 20 |
| Training Environment | Google Colab TPU |
| Classification Task | Binary Text Classification |
| Classes | Informative / Uninformative |

---

## 2. Dataset Distribution

The research uses the WNUT-2020 Task 2 dataset for informative COVID-19 English tweet identification.

| Dataset | Informative | Uninformative | Total |
|---|---:|---:|---:|
| Training | 3,303 | 3,697 | 7,000 |
| Validation | 472 | 528 | 1,000 |
| Test | 944 | 1,056 | 2,000 |

![Dataset Distribution](dataset_distribution.png)

---

## 3. Baseline Model Comparison

The proposed RoBERTa model is compared against traditional machine learning and deep learning baseline models.

### Validation Results

| Model | F1-score (%) | Accuracy (%) |
|---|---:|---:|
| Random Forest | 81.59 | 82.07 |
| SVM | 82.71 | 82.05 |
| CNN | 83.74 | 83.07 |
| **RoBERTa** | **85.26** | **85.40** |

![Model Performance Comparison](model_comparison.png)

The reported validation results show that RoBERTa achieved the highest F1-score and accuracy among the evaluated models.

---

## 4. RoBERTa Test Performance

The following metrics are calculated from the saved notebook test confusion matrix.

| Metric | Result |
|---|---:|
| Accuracy | 84.51% |
| Weighted Precision | 84.51% |
| Weighted Recall | 84.51% |
| Weighted F1-score | 84.50% |
| Correct Predictions | 1,691 |
| Incorrect Predictions | 310 |
| Evaluated Samples | 2,001 |

![Test Performance Metrics](test_metrics.png)

---

## 5. Confusion Matrix

The confusion matrix illustrates the distribution of correct and incorrect predictions for informative and uninformative tweets.

![Confusion Matrix](confusion_matrix.png)

---

## 6. Class-Level Performance

Comparison of Precision, Recall, and F1-score for each classification category.

![Class Performance](class_performance.png)

The class-level evaluation provides additional insight into classification errors and differences in model performance across the two categories.

---

## 7. Training and Validation Accuracy

The following graph illustrates the evolution of training and validation accuracy throughout 20 training epochs.

![Training and Validation Accuracy](training_accuracy.png)

---

## 8. Training and Validation Loss

The loss curves provide insight into model convergence and generalization performance.

![Training and Validation Loss](training_loss.png)

The difference between training and validation performance indicates signs of overfitting, suggesting potential improvements through regularization, early stopping, and checkpoint selection.

---

## 9. Experimental Data and Performance Metrics

All experimental results are available in structured CSV and Excel formats.

| Resource | Description |
|---|---|
| [Model Comparison](model_comparison.csv) | Validation performance of RoBERTa and baseline models |
| [Classification Report](classification_report.csv) | Precision, Recall, F1-score, and Support |
| [Test Performance Metrics](test_metrics.csv) | Detailed RoBERTa test performance |
| [Training History](training_history.csv) | Training and validation metrics across 20 epochs |
| [Confusion Matrix Data](confusion_matrix.csv) | Actual and predicted class counts |
| [Dataset Distribution](dataset_distribution.csv) | Dataset composition and class distribution |
| [Research Notes](research_notes.csv) | Data provenance and experimental documentation |
| [Complete Experimental Results – Excel](NLP_Research_Results.xlsx) | Comprehensive experimental results workbook |

---

## 10. Key Research Findings

- RoBERTa achieved the highest reported validation performance among the evaluated models.
- The saved notebook evaluation achieved a weighted test F1-score of approximately 84.50%.
- Transformer-based representations demonstrate strong potential for informative tweet classification.
- Class-level evaluation provides insight into classification errors.
- Training curves indicate opportunities to improve model generalization.

---

## 11. Research Limitations

- The research focuses on English-language COVID-19 tweets.
- The baseline comparison is based on the results reported in the research paper rather than independent retraining.
- The dataset description reports 2,000 test samples, while the saved notebook evaluation contains 2,001 samples. The reason for this discrepancy has not been verified.
- ROC-AUC and Precision-Recall curves are not included because original prediction probabilities are unavailable in the exported results.
- Additional experiments are required to evaluate robustness and generalization across different datasets and domains.

## 12. Future Improvements

- Early stopping and model checkpoint selection.
- Advanced hyperparameter optimization.
- Regularization techniques.
- Error analysis of misclassified tweets.
- ROC-AUC and Precision-Recall evaluation.
- Cross-domain and multilingual text classification.
- Comparison with additional Transformer architectures.

---

## Additional Resources

- [Research Paper](../paper/)
- [Source Code and Google Colab Notebooks](../notebooks/)
- [Main Project Documentation](../README.md)
