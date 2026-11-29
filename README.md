# Resume–Job Fit Matching with Cross-Domain Generalization

## Project Overview
This project investigates the ability of traditional and pretrained NLP methods to classify resume–job description pairs into three categories: Good Fit, Potential Fit, and No Fit.

## Methods
- Traditional NLP: TF-IDF + Logistic Regression.
- Pretrained NLP: Sentence-BERT + Logistic Regression.

## Experimental Setup
Leave-One-Domain-Out (LODO) evaluation is applied across three occupational domains: Finance, Data, and Software.

## Results

| Model | Mean Accuracy | Mean Macro F1 |
|---|---:|---:|
| TF-IDF + LR | 57.31% | 36.71% |
| Sentence-BERT + LR | 63.07% | 43.58% |

Sentence-BERT achieved better overall cross-domain performance.

## Dataset
[Resume–Job Fit Merged V1](https://huggingface.co/datasets/med2425/resume-job-fit-merged-v1)

## Course Information
- Course: ARTI 404 – Natural Language Processing
- University: Imam Abdulrahman Bin Faisal University
- Group: 3
- Academic Year: 2026–2027
