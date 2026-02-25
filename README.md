# Facial Emotion Detection using CNN (Implementation 1)

## 📌 Project Overview
This project implements a Convolutional Neural Network (CNN) to classify facial images into 7 common emotions using the FER2013 dataset.

## 🎯 Objective
To identify the following facial emotions:
- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

---

## 📂 Dataset

- Dataset: FER2013 (Image Folder Format)
- Source: Kaggle (Downloaded using KaggleHub)
- Total Images: 35,887

### Data Split:
- Training Images: 28,709
- Validation Images: 3,589
- Test Images: 3,589

### Label Mapping:
0 = Angry  
1 = Disgust  
2 = Fear  
3 = Happy  
4 = Sad  
5 = Surprise  
6 = Neutral  

---

## 🧠 Model Architecture

The baseline CNN consists of:

- Conv2D (32 filters) + MaxPooling
- Conv2D (64 filters) + MaxPooling
- Conv2D (128 filters) + MaxPooling
- Flatten
- Dense (128, ReLU)
- Output Layer (7 neurons, Softmax)

Total Parameters: 1,732,679

---

## ⚙️ Training Configuration

- Image Size: 96x96
- Batch Size: 32
- Epochs: 10
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy

---

## 📊 Results

- Training Accuracy: 94.34%
- Validation Accuracy: 53.94%

The difference between training and validation accuracy indicates overfitting, which is common in baseline CNN models.

---

## 📈 Evaluation

- Accuracy & Loss graphs generated
- Confusion Matrix created
- Sample predictions displayed

---

## 💾 Saved Model

The trained model is saved as:

- emotion_model_v1.h5
- emotion_model_v1.keras

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

## 🔗 Repository Structure

- Facial_Emotion_Detection_Implementation_1.ipynb
- emotion_model_v1.h5
- README.md

---

## 🚀 Future Improvements

- Add data augmentation
- Apply dropout regularization
- Use transfer learning
- Improve validation accuracy
