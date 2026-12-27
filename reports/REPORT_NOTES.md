# Report Notes

## Project
Pneumonia Detection from Chest X-Ray Images Using ResNet-50 Transfer Learning.

## Dataset
[Kaggle Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia), by Paul Mooney. Binary labels: NORMAL and PNEUMONIA.

The notebook creates a stratified validation subset from the training directory because the supplied validation directory contains very few images. The official test directory is held out for final evaluation.

## Method
1. Resize images to 224 × 224.
2. Create a stratified validation subset from the training directory.
3. Apply augmentation during training.
4. Use ImageNet-pretrained ResNet-50 as feature extractor.
5. Train the classification head and fine-tune the upper backbone layers.
6. Evaluate on the held-out official test directory.
7. Generate Grad-CAM visualizations for qualitative inspection.

## Recorded test results
The executed notebook reports the following results on 624 images from the official test directory:

- Test accuracy: **83.49%**
- Test AUC: **94.17%**
- Macro precision: **87.82%**
- Macro recall: **78.50%**
- Macro F1-score: **80.43%**
- Weighted precision: **85.82%**
- Weighted recall: **83.49%**
- Weighted F1-score: **82.36%**

### Classification report

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| NORMAL | 0.9580 | 0.5855 | 0.7268 | 234 |
| PNEUMONIA | 0.7983 | 0.9846 | 0.8817 | 390 |

### Confusion matrix
Rows are actual classes and columns are predicted classes, ordered NORMAL then PNEUMONIA:

|  | Predicted NORMAL | Predicted PNEUMONIA |
|---|---:|---:|
| Actual NORMAL | 137 | 97 |
| Actual PNEUMONIA | 6 | 384 |

The results show high recall for PNEUMONIA (98.46%) but lower recall for NORMAL (58.55%). The model misclassified 97 NORMAL images as PNEUMONIA, so class-wise performance should be discussed rather than relying on accuracy alone.

## Limitations
This is an academic demonstration, not a medical diagnostic system. Test performance on one public dataset does not establish clinical validity, robustness, or generalization to other settings. Grad-CAM is a qualitative visualization and is not proof of model correctness. Do not use this model for diagnosis or treatment decisions.
