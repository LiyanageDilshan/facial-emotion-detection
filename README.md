Facial Emotion Detection using CNN
📌 Project Overview

This project implements a Convolutional Neural Network (CNN) to classify facial images into seven common emotions using the FER2013 dataset.

Two model implementations were developed during this project.

Implementation 1 – Baseline CNN model

Implementation 2 – Improved model using regularization techniques

🎯 Objective

The objective of this project is to detect human emotions from facial images.

The model classifies faces into the following emotions:

😠 Angry

🤢 Disgust

😨 Fear

😄 Happy

😢 Sad

😲 Surprise

😐 Neutral

📂 Dataset

Dataset Name: FER2013
Source: Kaggle (downloaded using KaggleHub)

Total images in dataset: 35,887

Dataset split:

Training images: 28,709

Validation images: 3,589

Test images: 3,589

Label mapping used:

0 – Angry

1 – Disgust

2 – Fear

3 – Happy

4 – Sad

5 – Surprise

6 – Neutral

🧠 Implementation 1 – Baseline CNN

Implementation 1 uses a basic Convolutional Neural Network architecture to classify facial emotions.

🏗 Model Architecture

The CNN model includes several convolution and dense layers.

Architecture structure:

Convolution layer with 32 filters followed by max pooling

Convolution layer with 64 filters followed by max pooling

Convolution layer with 128 filters followed by max pooling

Flatten layer

Dense layer with 128 neurons using ReLU activation

Output layer with 7 neurons using Softmax activation

Total number of parameters: 1,732,679

⚙️ Training Configuration

The model was trained with the following settings:

Image size: 96 × 96

Batch size: 32

Epochs: 10

Optimizer: Adam

Loss function: Sparse Categorical Crossentropy

📊 Results

The baseline model achieved the following results:

Training accuracy: 94.34%

Validation accuracy: 53.94%

The large difference between training accuracy and validation accuracy indicates overfitting, which is common in baseline CNN models.

📈 Evaluation

To evaluate model performance, the following analyses were performed:

📉 Training and validation accuracy graphs

📉 Training and validation loss graphs

🔍 Confusion matrix for emotion classification

🖼 Sample predictions of the model

💾 Saved Model

The trained model was saved as:

emotion_model_v1.h5

emotion_model_v1.keras

🚀 Implementation 2 – Improved CNN

Implementation 2 was developed to improve the baseline model by applying techniques to reduce overfitting and improve generalization.

🔧 Techniques Applied

Three main techniques were introduced.

🔄 Data Augmentation

Data augmentation was used to increase the diversity of the training dataset.

Training images were randomly transformed using operations such as:

Horizontal flipping

Rotation

Zoom

This helps the model learn more robust facial features.

🎯 Dropout Regularization

Dropout layers were added after dense layers with a dropout rate of 0.3.

This technique randomly disables neurons during training to prevent the model from memorizing the training data.

⏹ Early Stopping

Early stopping was applied to automatically stop training when validation loss stopped improving.

This prevents unnecessary training and helps control overfitting.

⚙️ Training Configuration

The improved model used the following settings:

Image size: 96 × 96

Batch size: 32

Maximum epochs: 20

Optimizer: Adam

Loss function: Sparse Categorical Crossentropy

Training automatically stopped when validation loss stopped improving.

📊 Results

The improved model achieved:

Training accuracy: approximately 68%

Validation accuracy: approximately 52.10%

Although the validation accuracy did not exceed the baseline model, the use of regularization techniques improved the training methodology and stability.

🔍 Model Comparison

Implementation 1 achieved slightly higher validation accuracy but showed stronger overfitting.

Implementation 2 applied data augmentation, dropout, and early stopping to improve model generalization and control training behavior.

📈 Evaluation

Both implementations were evaluated using:

Accuracy and loss curves

Confusion matrix analysis

Sample prediction visualization

These evaluation methods helped analyze model performance and detect overfitting.

🛠 Technologies Used

The following tools and libraries were used:

🐍 Python

🤖 TensorFlow / Keras

🔢 NumPy

📊 Matplotlib

📚 Scikit-learn

☁ Google Colab

📁 Repository Structure

The repository includes:

Implementation1_Image_Classification.ipynb

Implementation2_Image_Classification.ipynb

emotion_model_v1.h5

emotion_model_v2.h5

README.md

🚀 Future Improvements

Possible future improvements include:

Applying transfer learning using models such as VGG16 or EfficientNet

Increasing dataset diversity with additional augmentation techniques

Performing hyperparameter tuning to improve model performance
