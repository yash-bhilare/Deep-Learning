# 🪴Plant Disease Detection🪴

Classifies leaf images into 38 classes using a fine-tuned ResNet18 in PyTorch.

## Dataset
PlantVillage (color images): 43,444 training and 10,861 validation images.

## Results
| Metric | Score |
|---|---|
| Validation accuracy | 99.36% |
| Macro F1 | 0.990 |

## Method
- Images resized to 224×224 and normalised
- Random flip and rotation for training
- Pretrained ResNet18, 3 epochs, Adam (lr 1e-4)

## Demo
A Gradio app shows the top 3 predictions and warns when confidence is below 60%.

## Limitations
- Recognises only the PlantVillage plants and diseases
- Real-world photos are often misclassified, sometimes with high confidence
