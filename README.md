# Medical Image Analysis - Chest X-ray Pneumonia Detection

## Project Description
AI system for analyzing Chest X-ray images and classifying them as Normal vs Pneumonia.

## Pipeline
1. Preprocessing: Gaussian Filter + Median Filter + CLAHE + Normalization
2. Segmentation: Otsu Thresholding + K-means Clustering
3. Feature Extraction: GLCM + Statistical + Edge Features (11 features)
4. Classification: SVM, Random Forest, CNN
5. Evaluation: Accuracy, Precision, Recall, F1-Score, AUC, Confusion Matrix

## Results
| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|-------|----------|-----------|--------|----------|-----|
| SVM | 0.7901 | 0.7923 | 0.9000 | 0.8427 | 0.8211 |
| Random Forest | 0.7756 | 0.7671 | 0.9205 | 0.8368 | 0.8600 |
| CNN | 0.7516 | 0.7164 | 0.9974 | 0.8339 | 0.9273 |

## Dataset
Chest X-ray Pneumonia from Kaggle (5,856 images)
- Training: 5,216 images
- Testing: 624 images
- Validation: 16 images

## Technologies
Python 3.12, OpenCV, scikit-learn, scikit-image, TensorFlow 2.21, Keras, NumPy, Pandas, Matplotlib, Seaborn

## How to Run
1. Clone the repo
2. Create venv and install requirements.txt
3. Download dataset from Kaggle
4. Run jupyter notebook in notebooks folder

## Author
Joe
