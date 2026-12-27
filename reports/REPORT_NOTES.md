# Report Notes

## Project
Pneumonia Detection from Chest X-Ray Images Using ResNet-50 Transfer Learning.

## Dataset
[Kaggle Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia), by Paul Mooney. Binary labels: NORMAL and PNEUMONIA.

## Method
1. Resize images to 224 × 224.
2. Create a stratified validation subset from the training directory.
3. Apply augmentation during training.
4. Use ImageNet-pretrained ResNet-50 as feature extractor.
5. Train the classification head and optionally fine-tune upper backbone layers.
6. Evaluate on the held-out official test directory.
7. Generate Grad-CAM visualizations for qualitative inspection.

## Results
**No experimental results are recorded yet.** Populate this section only after running the notebook. Include confusion matrix, precision, recall, F1-score, accuracy, and model configuration. Never present illustrative numbers as measured results.

## Limitations
This is an academic demonstration, not a medical diagnostic system. Test performance on one public dataset does not establish clinical validity, robustness, or generalization. Grad-CAM is not proof of model correctness.
