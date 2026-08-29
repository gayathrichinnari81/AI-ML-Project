# AI/ML Capstone Project

A hands-on **Artificial Intelligence and Machine Learning Capstone Project** covering dataset exploration, visualization, preprocessing, and deep learning model development using the **MNIST handwritten digit dataset**.

## 📌 Project Overview

This project was completed as part of the **AI/ML Capstone Program at Technology Innovation Hub (TIH), IIT Guwahati**.

The notebook demonstrates an end-to-end machine learning workflow, starting from understanding the dataset and performing exploratory analysis to preprocessing image data and developing a **Convolutional Neural Network (CNN)** for handwritten digit recognition.

## 🎯 Objectives

- Understand and explore the MNIST dataset.
- Verify the structure and dimensions of the dataset.
- Visualize sample handwritten digit images.
- Perform image data preprocessing.
- Understand the importance of normalization in neural networks.
- Build a Convolutional Neural Network (CNN).
- Train the model on handwritten digit images.
- Evaluate the model's performance.
- Use the trained model for digit prediction.

## 🗂️ Dataset

### MNIST Handwritten Digit Dataset

The MNIST dataset contains grayscale images of handwritten digits ranging from **0 to 9**.

| Dataset | Number of Images | Image Size |
|---|---:|---:|
| Training Set | 60,000 | 28 × 28 |
| Testing Set | 10,000 | 28 × 28 |

## 🔄 Project Workflow

```text
Dataset Loading
       ↓
Dataset Understanding
       ↓
Data Verification
       ↓
Visualization
       ↓
Image Preprocessing
       ↓
CNN Model Development
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Digit Prediction
```

## 🧠 Model Used

### Convolutional Neural Network (CNN)

A **Convolutional Neural Network** is used for handwritten digit classification. CNNs are well suited to image-based tasks because they learn spatial features directly from images.

```text
Input Image
     ↓
Convolution
     ↓
Pooling
     ↓
Feature Extraction
     ↓
Flattening
     ↓
Fully Connected Layers
     ↓
Output Layer
     ↓
Predicted Digit
```

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras

## 📊 Data Exploration & Visualization

The notebook includes:

- Checking the number of training and testing samples.
- Examining image dimensions.
- Inspecting labels.
- Visualizing handwritten digit samples.
- Understanding the structure of image data.

## ⚙️ Data Preprocessing

The preprocessing workflow includes:

1. Loading the image data.
2. Inspecting image dimensions.
3. Normalizing pixel values.
4. Preparing the data in the required format for CNN processing.
5. Preparing labels for classification.

## 📈 Model Evaluation

The trained CNN is evaluated on unseen test images to determine how well it generalizes beyond the training data.

> **Note:** Exact final performance metrics should be taken from the executed notebook results.

## 🔮 Prediction

After training, the model can be used to predict the digit represented by an input image.

```text
Input Image
     ↓
Trained CNN
     ↓
Prediction
     ↓
Predicted Digit
```

## 📁 Repository Structure

```text
AI-ML-Capstone-Project/
│
├── AIML_Capstone_T5_T_Gayathri.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── outputs/
    └── README.md
```

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd AI-ML-Capstone-Project
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the Notebook

Open the notebook using **Google Colab**, **Jupyter Notebook**, or **JupyterLab**.

## 💡 Key Learnings

- Machine learning workflow
- Dataset exploration
- Image data visualization
- Image preprocessing
- Pixel normalization
- Neural network fundamentals
- Convolutional Neural Networks
- Model training
- Model evaluation
- Image classification
- TensorFlow/Keras

## 🎓 Program

**AI/ML Capstone Program**  
**Technology Innovation Hub (TIH), IIT Guwahati**

## 👩‍💻 Author

**T. Gayathri**

B.Tech – Computer Science / AI & Data Science

## 📌 Future Improvements

- Experiment with different CNN architectures.
- Compare different neural network configurations.
- Apply data augmentation techniques.
- Perform detailed error analysis.
- Visualize model predictions and misclassified samples.
- Compare CNN performance with other machine learning approaches.

## 📜 License

This project is intended for **educational and learning purposes**.
