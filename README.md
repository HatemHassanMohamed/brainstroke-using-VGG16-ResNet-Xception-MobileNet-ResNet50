📌 Project Overview

Early and accurate detection of brain stroke is critical for reducing mortality and long-term disability. This project evaluates and compares the performance of five state-of-the-art CNN architectures using transfer learning to support automated medical diagnosis.

🔍 Evaluated Architectures

ResNet

ResNet50

VGG

MobileNet

Xception

📊 Results & Performance Comparison

All models were evaluated on the same held-out test set. The results are summarized below:

Model	Accuracy	Precision	Recall	Loss
ResNet	98.40%	97.64%	99.20%	0.0611
Xception	98.40%	96.90%	100%	0.1012
ResNet50	96.80%	93.98%	100%	0.1050
MobileNet	96.00%	92.59%	100%	0.2731
VGG	50.00%	0.00%	0.00%	0.7112
🔍 Key Insights
🏆 Best Overall Model – ResNet

ResNet achieved the lowest loss (0.0611) with high accuracy (98.40%), making it the most balanced and reliable model.

🚨 Highest Sensitivity (Recall = 100%)

Xception, ResNet50, and MobileNet detected all stroke cases, resulting in zero false negatives, which is crucial in medical diagnosis.

⚠️ VGG Model Failure

The VGG model failed to converge (50% accuracy ≈ random guessing), suggesting it may require:

A different learning rate

More aggressive fine-tuning

Larger datasets for effective training

🚀 Model Architecture & Training Details

Framework: TensorFlow / Keras

Approach: Transfer Learning

Feature extraction using ImageNet weights

Partial fine-tuning of deeper layers

Layer Freezing: Applied selectively per architecture

Input Image Size: 224 × 224

Loss Function: Binary Cross-Entropy

Optimizer: Adam

📂 Dataset Structure
Brain_Data_Organised/
├── Train/
│   ├── Stroke/
│   └── Normal/
├── Test/
│   ├── Stroke/
│   └── Normal/

Pre-processing Steps

Image normalization

Data augmentation (rotation, flipping, zoom)

Resizing to model input dimensions

🛠️ Installation & Usage
1️⃣ Clone the Repository
git clone https://github.com/yourusername/brain-stroke-classification.git
cd brain-stroke-classification

2️⃣ Install Dependencies
pip install tensorflow pandas matplotlib scikit-learn

3️⃣ Run the Notebook

Open the following notebook in Google Colab or Jupyter Notebook:

brainstroke_with_freeze_layers.ipynb


This notebook reproduces all training, evaluation, and visualization results.

📈 Visualizations Included

The project automatically generates:

✅ Confusion Matrices

📉 Training & Validation Accuracy/Loss Curves

📊 ROC Curves (Sensitivity vs. Specificity)

These visualizations help assess both classification performance and clinical reliability.
