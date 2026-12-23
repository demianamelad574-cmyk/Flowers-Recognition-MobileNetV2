# Flowers Recognition Using MobileNetV2 🌸

## Project Overview
This project focuses on classifying flower images into five categories using a Convolutional Neural Network (CNN) and Transfer Learning.

We used MobileNetV2, a pre-trained CNN architecture, and fine-tuned it for our flower classification task.

## Dataset
The dataset contains five flower categories:
- Daisy
- Dandelion
- Rose
- Sunflower
- Tulip

Dataset cleaning results:
- Valid images before duplicate removal: 4,317
- Corrupted images: 0
- Exact duplicate images removed: 6
- Total images after cleaning: 4,311

## Methodology
1. Dataset inspection and cleaning
2. Exploratory Data Analysis (EDA)
3. Image resizing and preprocessing
4. Data augmentation (random flip, rotation, and zoom)
5. Train, validation, and test split
6. Baseline CNN experiment
7. Transfer Learning using MobileNetV2
8. Fine-tuning
9. Model evaluation and error analysis

## Data Split
The dataset was divided into:
- Training: 3,017 images (70%)
- Validation: 647 images (15%)
- Testing: 647 images (15%)

## Model Performance

| Model / Metric | Result |
|---|---:|
| Baseline CNN Test Accuracy | 63% |
| MobileNetV2 Test Accuracy | 87% |
| MobileNetV2 Test Macro F1-Score | 87% |

**Target:** Macro F1-Score of at least 90%.

**Final result:** The achieved test Macro F1-Score was 87%, so the target was not reached.

## Evaluation
The final model was evaluated using:
- Test loss and test accuracy
- Macro F1-Score
- Classification report (Precision, Recall, and F1-Score)
- Confusion matrix
- Correct and incorrect prediction examples
- Evidence-based dataset and model insights

## Technologies Used
- Python
- TensorFlow and Keras
- MobileNetV2
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow (PIL)

## Team Members
- Demiana Melad
- Rahma Mohammed
- Reda Mohammed
- Khalil Tghyan

## Conclusion
The Baseline CNN achieved 63% test accuracy. To improve performance, we applied Transfer Learning with MobileNetV2, which achieved 87% test accuracy and 87% test Macro F1-Score. Although the model performed better than the baseline, the target Macro F1-Score of 90% was not achieved.
