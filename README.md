Cat & Dog Image Classification Using CNN

**PawVision** is a deep learning project that classifies images of cats and dogs using a custom Convolutional Neural Network (CNN) built with **PyTorch**. The model learns visual features from images and predicts whether an uploaded image contains a cat or a dog.

## 🎯 Project Objective

The objective is to develop an image classification model using CNN architecture and understand the complete deep learning workflow, from dataset preprocessing to model training, evaluation, and prediction.

## 📊 Dataset

- **Dataset:** [Microsoft Cats vs Dogs Dataset](https://www.kaggle.com/datasets/shaunthesheep/microsoft-catsvsdogs-dataset)
- **Classes:** Cat and Dog
- **Image format:** RGB
- **Input image dimensions:** 128 × 128 pixels
- **Dataset split:** 80% Training, 10% Validation, 10% Testing

Invalid or corrupted images are filtered during dataset preparation.

## 🧠 CNN Architecture

A custom CNN architecture is implemented using PyTorch.

| Layer | Configuration |
|---|---|
| Input | 128 × 128 × 3 |
| Conv Layer 1 | 32 filters, 3 × 3 |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Conv Layer 2 | 64 filters, 3 × 3 |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Conv Layer 3 | 128 filters, 3 × 3 |
| Activation | ReLU |
| Max Pooling | 2 × 2 |
| Flatten | Feature vector |
| Fully Connected | 256 neurons |
| Dropout | 0.5 |
| Output | 2 classes (Cat / Dog) |

## ⚙️ Technologies & Libraries

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Google Colab

## 🚀 Model Training

The model is trained using the following configuration:

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Cross Entropy Loss |
| Learning Rate | 0.001 |
| Batch Size | 32 |
| Epochs | 10 |
| Execution Environment | Google Colab GPU |

## 📈 Model Evaluation

The model's performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Training and Validation Loss
- Training and Validation Accuracy

## 🔍 Image Prediction

The trained model accepts a new image as input and predicts whether it belongs to the Cat or Dog class.

The prediction pipeline includes:
1. Loading the input image.
2. Resizing and normalizing the image.
3. Passing it through the trained CNN.
4. Generating class probabilities using Softmax.
5. Displaying the predicted class and confidence score.

## 📁 Project Structure

```text
cats-dogs-cnn/
│
├── PawVision_CNN_Classification.ipynb
├── README.md
└── pawvision_cnn.pth
```

*The trained model file is optional and may be stored separately rather than committed to GitHub.*

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/gauthamkrishna-coder/cats-dogs-cnn.git
   ```

2. Open the notebook using Google Colab.

3. Install the required dependencies.

4. Download the dataset using KaggleHub.

5. Execute the notebook cells sequentially.

6. Train and evaluate the CNN model.

7. Upload a new image to test the prediction.

## 🔮 Future Improvements

- Implement data augmentation to improve generalization.
- Experiment with different CNN architectures.
- Apply transfer learning using ResNet18 or VGG16.
- Optimize hyperparameters to improve performance.
- Develop a web-based interface using Streamlit.
- Deploy the trained model for real-time image classification.

## 👨‍💻 Author

**Gautham Krishna**

B.Tech – Artificial Intelligence and Machine Learning

[GitHub Profile](https://github.com/gauthamkrishna-coder)

---

⭐ If you find this project interesting, consider giving the repository a star!
