Facial Emotion Detection using CNN
📌 Project Overview

Facial emotion recognition is an important application of artificial intelligence and computer vision that enables machines to interpret human emotions from facial expressions. In this project, a Convolutional Neural Network (CNN) was developed to classify facial images into seven different emotional categories. The system was trained and evaluated using the FER2013 dataset, which contains thousands of labeled facial images representing common human emotions.

Two model implementations were developed during the project. The first implementation serves as the baseline CNN model, while the second implementation introduces additional techniques designed to improve training behavior and reduce overfitting. These implementations allow a comparison between a simple CNN architecture and an improved training strategy using regularization methods.

🎯 Objective

The main objective of this project is to build a deep learning model capable of recognizing human emotions from facial images. The model was designed to classify facial expressions into seven categories: Angry, Disgust, Fear, Happy, Sad, Surprise, and Neutral. By learning visual features from facial images, the CNN model attempts to predict the emotional state represented in each image.

📂 Dataset

The dataset used in this project is the FER2013 facial expression dataset obtained from Kaggle. The dataset contains a large collection of grayscale facial images labeled with different emotions. Each image represents a cropped face captured under various lighting conditions and facial poses.

The complete dataset contains 35,887 images. These images were divided into three groups for model development. The training set contains 28,709 images used to train the neural network. The validation set contains 3,589 images used to monitor model performance during training. The test set contains another 3,589 images used for final evaluation.

The dataset labels represent seven emotions. Label 0 corresponds to Angry, label 1 represents Disgust, label 2 represents Fear, label 3 represents Happy, label 4 represents Sad, label 5 represents Surprise, and label 6 represents Neutral.

🧠 Implementation 1 – Baseline CNN

The first implementation was developed as a baseline model using a standard Convolutional Neural Network architecture. The model consists of several convolutional layers that extract visual features from the input images. These layers are followed by pooling layers that reduce spatial dimensions while preserving important information. After feature extraction, the output is flattened and passed through fully connected layers to perform classification.

The final output layer contains seven neurons with a Softmax activation function, allowing the model to predict probabilities for each emotion category. The total number of trainable parameters in the model is 1,732,679.

⚙️ Training Configuration

The baseline model was trained using facial images resized to 96 by 96 pixels. A batch size of 32 images was used during training, meaning the model processes 32 images before updating its weights. The model was trained for 10 epochs using the Adam optimizer. The loss function used for training was Sparse Categorical Crossentropy, which is suitable for multi-class classification problems where labels are represented as integers.

📊 Results of Implementation 1

After training, the baseline CNN model achieved a training accuracy of 94.34 percent. The validation accuracy obtained from the validation dataset was 53.94 percent. The significant difference between training accuracy and validation accuracy indicates that the model experienced overfitting. This means the model learned the training data very well but struggled to generalize to unseen images.

📈 Evaluation

Several evaluation techniques were used to analyze model performance. Accuracy and loss graphs were generated to visualize how the model learned during training. A confusion matrix was created to observe how well the model classified each emotion category. Sample predictions were also displayed to verify the model’s predictions on test images.

🚀 Implementation 2 – Improved CNN

The second implementation was designed to improve the baseline model by introducing techniques that reduce overfitting and improve generalization. The architecture of the CNN remained mostly similar, but additional training strategies were introduced to improve model behavior.

Implementation 2 focuses on applying regularization methods during training. These techniques help the model learn more generalized patterns instead of memorizing training data.

🔧 Techniques Applied in Implementation 2

Three important techniques were introduced in the second implementation. The first technique is data augmentation. Data augmentation increases the diversity of the training dataset by applying transformations such as flipping, rotation, and zoom to the images. This allows the model to learn facial features under slightly different conditions.

The second technique is dropout regularization. Dropout layers were added after dense layers with a dropout rate of 0.3. During training, dropout randomly disables a portion of neurons, forcing the model to learn stronger and more distributed features.

The third technique used is early stopping. Early stopping monitors validation loss during training and automatically stops the training process when validation performance stops improving. This prevents unnecessary training and helps reduce overfitting.

📊 Results of Implementation 2

The improved model achieved a training accuracy of approximately 68 percent and a validation accuracy of approximately 52.10 percent. Although the validation accuracy did not surpass the baseline model, the training process became more controlled due to the introduction of regularization techniques. These techniques helped reduce excessive memorization of training data.

🔍 Model Comparison

When comparing the two implementations, the baseline model achieved slightly higher validation accuracy but showed stronger signs of overfitting due to the large gap between training and validation performance. The improved model introduced techniques such as data augmentation, dropout, and early stopping to regulate the training process. While these techniques improved training stability, the validation accuracy remained slightly lower than the baseline model.

🛠 Technologies Used

This project was developed using several tools and libraries commonly used in deep learning projects. The programming language used was Python. The deep learning framework used for building the neural network was TensorFlow with the Keras API. Additional libraries such as NumPy and Matplotlib were used for data handling and visualization. Scikit-learn was used for generating evaluation metrics such as the confusion matrix. The project was developed and executed using Google Colab.

📁 Repository Structure

The project repository contains the notebook files for both implementations along with the trained models and documentation. The repository includes the notebook for Implementation 1, the notebook for Implementation 2, the trained model files for both implementations, and the README documentation describing the project.

🚀 Future Improvements

Although the project successfully demonstrates facial emotion detection using CNNs, several improvements can be made in the future. Transfer learning techniques using pretrained models such as VGG16, ResNet, or EfficientNet could improve accuracy. Increasing dataset diversity through advanced augmentation techniques could also improve generalization. Additionally, further hyperparameter tuning may lead to improved validation performance.
