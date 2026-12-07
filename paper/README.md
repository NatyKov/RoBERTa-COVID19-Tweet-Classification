# Research Paper

## Identifying Informative COVID-19 English Tweets Using Hugging Face RoBERTa

**Author:** Einat Kovalyo  
Department of Information Systems  
University of Haifa

## Abstract

This research investigates the automatic identification of informative COVID-19 English tweets using a pre-trained RoBERTa Transformer model. The proposed methodology integrates text preprocessing, tokenization, model fine-tuning, and comparative performance evaluation against traditional machine learning and deep learning baseline models.

The study is based on the WNUT-2020 Task 2 dataset and focuses on identifying tweets containing relevant information about confirmed, suspected, recovered, and fatal COVID-19 cases.

## Research Methodology

- Natural Language Processing (NLP)
- Text preprocessing and normalization
- RoBERTa tokenization and fine-tuning
- TensorFlow and Hugging Face Transformers
- TPU-accelerated training
- Comparative model evaluation
- Classification performance and error analysis

## Validation Performance

| Model | F1-score (%) | Accuracy (%) |
|---|---:|---:|
| Random Forest | 81.59 | 82.07 |
| SVM | 82.71 | 82.05 |
| CNN | 83.74 | 83.07 |
| **RoBERTa** | **85.26** | **85.40** |

## RoBERTa Test Performance

| Metric | Result |
|---|---:|
| Accuracy | 84.51% |
| Weighted Precision | 84.51% |
| Weighted Recall | 84.51% |
| Weighted F1-score | 84.50% |

## Research Contributions

- Application of Transformer-based deep learning to informative tweet classification.
- Implementation of a text preprocessing and classification pipeline.
- Comparative evaluation against Random Forest, SVM, and CNN baseline models.
- Analysis of training performance, classification errors, and overfitting.
- Evaluation of model generalization on a separate test dataset.

## Full Research Paper

[Read the complete research paper (PDF)](RoBERTa_COVID19_Research_Paper_Final.pdf)

## Additional Resources

- [Source Code and Notebooks](../notebooks/)
- [Experimental Results and Visualizations](../results/)
- [Project Overview](../README.md)

## Research Limitations

The baseline comparison is based on the validation results reported in the research paper. Test performance is based on the saved notebook evaluation.

Further research may include early stopping, improved hyperparameter selection, and additional evaluation of model robustness and generalization.
