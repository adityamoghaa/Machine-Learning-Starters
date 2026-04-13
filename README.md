# 🤖 Machine Learning & Deep Learning — Jupyter Notebook Collection

> A curated collection of hands-on machine learning and deep learning programs implemented in Python using **scikit-learn**, **TensorFlow/Keras**, and **OpenCV** — ranging from classical ML algorithms to neural networks and computer vision.

---

## 📌 About This Repository

This repository serves as a comprehensive, well-documented reference for foundational machine learning and deep learning concepts, implemented as clean, readable Jupyter Notebooks. Whether you're a student, a self-learner, or someone revisiting the basics, each notebook is self-contained with explanations, visualizations, and reproducible results.

All programs are organized by topic and difficulty. They cover everything from setting up your Python environment to building neural networks and computer vision pipelines.

---

## 📂 Repository Structure

```
ml-notebook-collection/
│
├── setup/
│   └── environment_setup.ipynb
│
├── classification/
│   ├── decision_tree.ipynb
│   ├── knn.ipynb

├── clustering/
│   ├── clustering_iris.ipynb
│   └── customer_segmentation.ipynb
│
├── regression/
│   └── linear_regression.ipynb
│   └── logistic_regression.ipynb
│
├── feature_engineering/
│   ├── feature_selection_diabetes.ipynb
│   └── feature_selection_house.ipynb
│
├── deep_learning/
│   ├── mnist_nn.ipynb
│   ├── house_price_nn.ipynb
│   └── sentiment_analysis.ipynb
│
├── computer_vision/
│   └── license_plate_recognition.ipynb
│
└── requirements.txt
```

---

## 📋 Programs Overview

| # | Program | Dataset | Library | Topic |
|---|---------|---------|---------|-------|
| 01 | Environment Setup | — | pip / conda | Setup |
| 02 | Decision Tree Classification | Iris | scikit-learn | Classification |
| 03 | K-Nearest Neighbours | Iris | scikit-learn | Classification |
| 04 | Clustering Techniques | Iris | scikit-learn | Unsupervised Learning |
| 05 | K-Means Customer Segmentation | Mall Customers | scikit-learn | Clustering |
| 06 | Handwritten Digit Recognition | MNIST | TensorFlow/Keras | Neural Networks |
| 07 | House Price Prediction (NN) | California Housing | TensorFlow/Keras | Regression |
| 08 | Sentiment Analysis | IMDB Movies | TensorFlow/Keras | NLP |
| 09 | Feature Selection | Diabetes | scikit-learn | Feature Engineering |
| 10 | Feature Selection (Regression) | California Housing | scikit-learn | Feature Engineering |
| 11 | Logistic Regression | Breast Cancer | scikit-learn | Binary Classification |
| 12 | Linear Regression | California Housing | scikit-learn | Regression |
| 13 | License Plate Recognition | Custom / OpenCV | OpenCV + Tesseract | Computer Vision |

---

## 📓 Notebook Descriptions

### 01 — Environment Setup
**File:** `environment_setup.ipynb`

Guides you through installing Python, Jupyter Notebook, and all necessary libraries including `scikit-learn`, `TensorFlow`, `Keras`, `OpenCV`, and `Tesseract OCR`. Includes a verification step to confirm all packages are correctly installed and ready to use.

**Topics covered:** pip, conda, virtual environments, Jupyter, library verification

---

### 02 — Decision Tree Classification on Iris Dataset
**File:** `decision_tree.ipynb`

Implements a Decision Tree Classifier on the famous Iris dataset to classify flower species (Setosa, Versicolor, Virginica) based on sepal and petal measurements.

**Topics covered:** Decision trees, Gini impurity, entropy, train-test split, confusion matrix, classification report, tree visualization

---

### 03 — K-Nearest Neighbours on Iris Dataset
**File:** `knn.ipynb`

Implements the K-Nearest Neighbours (KNN) algorithm on the Iris dataset, exploring the effect of different `k` values on model accuracy. Includes an elbow curve to find the optimal k.

**Topics covered:** KNN, Euclidean distance, hyperparameter tuning, accuracy vs k plot, decision boundaries

---

### 04 — Clustering Techniques on Iris Dataset
**File:** `clustering_iris.ipynb`

Applies unsupervised clustering algorithms to the Iris dataset — without using class labels — to discover natural groupings in the data. Compares results against actual labels.

**Topics covered:** K-Means, Agglomerative Hierarchical Clustering, DBSCAN, silhouette score, elbow method, dendrograms

---

### 05 — Customer Segmentation Using K-Means
**File:** `customer_segmentation.ipynb`

Performs customer segmentation on the Mall Customer dataset to identify distinct spending groups using K-Means clustering. Results are visualized in 2D and 3D cluster plots.

**Topics covered:** K-Means, WCSS, elbow method, cluster profiling, Annual Income vs Spending Score plots, business insights

---

### 06 — Handwritten Digit Recognition (MNIST)
**File:** `mnist_nn.ipynb`

Builds a fully connected neural network and a Convolutional Neural Network (CNN) to classify handwritten digits (0–9) from the MNIST dataset, achieving 98%+ accuracy.

**Topics covered:** Dense layers, CNNs, ReLU activation, softmax, categorical cross-entropy, dropout, batch normalization, training curves

---

### 07 — House Price Prediction Using Neural Networks
**File:** `house_price_nn.ipynb`

Trains a multi-layer neural network on the California Housing dataset to predict median house prices based on geographic and demographic features.

**Topics covered:** Regression with neural networks, feature normalization, MSE & MAE loss, learning rate tuning, early stopping, prediction vs actual plots

---

### 08 — Sentiment Analysis on IMDB Reviews
**File:** `sentiment_analysis.ipynb`

Builds a sentiment classifier that determines whether a movie review is positive or negative, using neural networks on the IMDB dataset of 50,000 reviews.

**Topics covered:** Text tokenization, word embeddings, LSTM, Bidirectional RNN, binary classification, accuracy and loss curves, custom review prediction

---

### 09 — Feature Selection on Diabetes Dataset
**File:** `feature_selection_diabetes.ipynb`

Applies multiple feature selection techniques on the Pima Indians Diabetes dataset to identify which clinical features (BMI, glucose, age, etc.) are most predictive of diabetes.

**Topics covered:** Univariate selection (SelectKBest), Recursive Feature Elimination (RFE), feature importance via Random Forest, correlation heatmaps

---

### 10 — Feature Selection for House Price Prediction
**File:** `feature_selection_house.ipynb`

Applies feature selection methods to the California Housing dataset to identify the most informative features for predicting house prices, then compares model performance with and without selection.

**Topics covered:** Pearson correlation, mutual information, SelectFromModel, Lasso-based selection, model comparison with selected vs all features

---

### 11 — Logistic Regression for Binary Classification
**File:** `logistic_regression.ipynb`

Implements Logistic Regression on the Wisconsin Breast Cancer dataset to classify tumors as malignant or benign. Includes detailed evaluation with ROC curves and probability calibration.

**Topics covered:** Logistic regression, sigmoid function, binary cross-entropy, precision, recall, F1-score, ROC-AUC curve, confusion matrix heatmap

---

### 12 — Linear Regression for House Price Prediction
**File:** `linear_regression.ipynb`

Implements both Simple and Multiple Linear Regression on the California Housing dataset to predict median home values, including feature coefficient analysis and residual plots.

**Topics covered:** OLS regression, R² score, RMSE, multicollinearity check (VIF), coefficient bar chart, residual analysis, prediction plots

---

### 13 — Vehicle License Plate Recognition
**File:** `license_plate_recognition.ipynb`

Builds a license plate detection and OCR pipeline using OpenCV for image processing and Tesseract OCR for character recognition, capable of reading plate text from vehicle images.

**Topics covered:** Image preprocessing, edge detection (Canny), contour detection, morphological operations, Tesseract OCR, bounding box extraction, perspective transformation

---

## 🛠️ Tech Stack

| Library | Version (recommended) | Purpose |
|---|---|---|
| Python | 3.9+ | Core language |
| scikit-learn | ≥ 1.3 | Classical ML algorithms |
| TensorFlow / Keras | ≥ 2.12 | Neural networks & deep learning |
| NumPy | ≥ 1.24 | Numerical computing |
| Pandas | ≥ 2.0 | Data manipulation |
| Matplotlib | ≥ 3.7 | Plotting & visualization |
| Seaborn | ≥ 0.12 | Statistical visualization |
| OpenCV (`cv2`) | ≥ 4.8 | Computer vision |
| Tesseract OCR | ≥ 5.0 | Optical character recognition |
| Jupyter Notebook | ≥ 7.0 | Interactive notebooks |

---

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ml-notebook-collection.git
cd ml-notebook-collection
```

### 2. Create a Virtual Environment (recommended)
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Install Tesseract OCR (for Notebook 13)
- **Ubuntu/Debian:** `sudo apt install tesseract-ocr`
- **macOS:** `brew install tesseract`
- **Windows:** Download installer from [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)

### 5. Launch Jupyter Notebook
```bash
jupyter notebook
```

Open any `.ipynb` file from the file browser and run cells in order.

---

## 📦 requirements.txt

```
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
opencv-python
pytesseract
jupyter
notebook
ipykernel
```

---

## 📊 Datasets Used

| Dataset | Source | Task |
|---|---|---|
| Iris | `sklearn.datasets` (built-in) | Classification, Clustering |
| Mall Customers | [Kaggle](https://www.kaggle.com/vjchoudhary7/customer-segmentation-tutorial-in-python) | Clustering |
| MNIST | `keras.datasets` (built-in) | Image Classification |
| California Housing | `sklearn.datasets` (built-in) | Regression |
| IMDB Reviews | `keras.datasets` (built-in) | Sentiment Analysis |
| Diabetes (Pima Indians) | `sklearn.datasets` (built-in) | Feature Selection |
| Breast Cancer Wisconsin | `sklearn.datasets` (built-in) | Binary Classification |
| Vehicle Images | Custom / Internet | License Plate Recognition |

All built-in datasets are automatically downloaded by their respective libraries. No manual download is required for most notebooks.

---

## 🧠 Concepts Covered

- **Supervised Learning:** Classification, Regression, Binary Classification
- **Unsupervised Learning:** Clustering, Dimensionality insights
- **Feature Engineering:** Feature selection, correlation analysis, RFE
- **Deep Learning:** Fully connected networks, CNNs, RNNs, LSTMs
- **NLP:** Tokenization, embeddings, sequence modeling
- **Computer Vision:** Image preprocessing, contour detection, OCR
- **Model Evaluation:** Confusion matrix, ROC-AUC, RMSE, R², silhouette score
- **Best Practices:** Train-test splits, normalization, early stopping, dropout

---

## 🌟 Who Is This For?

- **Students** in data science or AI/ML courses looking for reference implementations
- **Self-learners** working through ML concepts systematically
- **Interviewers / Recruiters** evaluating practical ML coding skills
- **Beginners** wanting clean, readable code with explanations

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙋 Author

**Aditya Mogha**
- GitHub: [@adityamoghaa](https://github.com/adityamoghaa)

---

<p align="center">
  <i>If you found this helpful, consider giving it a ⭐ — it means a lot!</i>
</p>
