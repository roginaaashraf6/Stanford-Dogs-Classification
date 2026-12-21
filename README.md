
# Stanford Dogs Breed Classification

## Project Overview
This project uses Deep Learning and Transfer Learning to classify dog images into 120 different breeds using the Stanford Dogs Dataset.

## Dataset
- Dataset: Stanford Dogs Dataset
- Number of breeds: 120
- Total images: 20,580
- Training images: 14,406
- Validation images: 3,087
- Testing images: 3,087

The full dataset is not included in this repository.

## Team Contributions
- Rogina: Dataset, Preprocessing (including OpenCV Gaussian Blur), Baselines (MLP & Custom CNN), MobileNetV2
- Reuna: InceptionV3, Model Comparison (Model_Comparison.ipynb)
- Karen: EfficientNetB0
- Mariam: DenseNet121, FastAPI backend
- Margaret: VGG16
- George: ResNet50

  ## Model Comparison (Shared Test Split: 3,087 images)
| Model | Type | Accuracy | Macro F1 | Parameters |

| InceptionV3 | Pretrained | 0.8831 | 0.8811 | 22,048,664 |
| EfficientNetB0 | Pretrained | 0.8422 | 0.8400 | 4,208,411 |
| DenseNet121 | Pretrained | 0.7771 | 0.7758 | - |
| MobileNetV2 | Pretrained | 0.7567 | 0.7500 | 2,377,592 |
| ResNet50 | Pretrained | 0.6809 | 0.6770 | 23,833,592 |
| VGG16 | Pretrained | 0.6595 | 0.6500 | - |
| Custom CNN | Baseline | 0.0755 | - | - |
| MLP | Baseline | 0.0434 | - | - |

## Models
- MLP
- Custom CNN
- MobileNetV2
- InceptionV3
- EfficientNetB0
- DenseNet121
- VGG16
- ResNet50

## Tools and Technologies
- Python
- Google Colab
- PyTorch
- TensorFlow/Python image-processing libraries as applicable
- OpenCV
- Pandas
- Matplotlib
- Scikit-learn

Project Structure
Stanford-Dogs-Classification/
├── Dog_Breed_Member1.ipynb
├── InceptionV3.ipynb
├── Member6_VGG16/
├── models/
├── results/
├── requirements.txt
└── README.md

## How to Run
1. Open the notebook using Google Colab.
2. Download the Stanford Dogs Dataset.
3. Update the dataset path if necessary.
4. Run the notebook cells in order.

## Team Project
This repository is part of a university Deep Learning project.
