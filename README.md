# 🥗 NutriClass: Food Classification Using Nutritional Data

## 📌 Project Overview
NutriClass is a machine learning–based classification system that categorizes food items into multiple classes using nutritional attributes such as calories, protein, carbohydrates, fats, and sugar.  
The project aims to demonstrate how structured nutritional data can be leveraged to build accurate, interpretable, and scalable multi-class classification models for real-world food and health applications.

This project covers the complete machine learning lifecycle, including data preprocessing, feature engineering, model training, evaluation, and performance comparison.

---

## 🎯 Problem Statement
With growing dietary awareness, the ability to automatically classify food based on nutritional composition is increasingly valuable.  
This project focuses on developing a robust multi-class classification model using tabular nutrition data to accurately label food categories and extract insights into what distinguishes each category.

---

## 🧠 Business Use Cases
- **Smart Dietary Applications**  
  Recommend food options based on nutritional balance and category.

- **Health Monitoring Tools**  
  Assist nutritionists and dieticians in classifying food for diet planning.

- **Food Logging Systems**  
  Automatically classify user-entered food items in calorie-tracking applications.

- **Educational Platforms**  
  Help learners understand nutrition and food categories using AI-driven insights.

- **Grocery & Meal Planning Apps**  
  Suggest healthier alternatives within the same food category.

---

## 🛠️ Tech Stack
### Programming Language
- Python

### Libraries & Frameworks
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

### Machine Learning Techniques
- Multi-class Classification
- Feature Engineering
- Dimensionality Reduction (PCA)
- Model Evaluation & Comparison

---

## 📂 Project Structure
NutriClass-Food-Classification/
│
├── data/
│ └── food_nutrition.csv
│
├── notebooks/
│ └── nutri_classification.ipynb
│
├── models/
│ └── trained_models.pkl
│
├── README.md

yaml
Copy code

---

## 🔄 Project Workflow

### 1. Data Understanding & Exploration
- Load and inspect the nutritional dataset
- Analyze class distribution and imbalance
- Visualize sample records to understand inter-class variation

### 2. Data Preprocessing
- Handle missing values (imputation or removal)
- Detect and manage outliers
- Remove duplicate records
- Normalize and standardize numerical features

### 3. Feature Engineering
- Dimensionality reduction using Principal Component Analysis (PCA)
- Encoding of class labels using Label Encoding

### 4. Model Selection & Training
The following classification models were trained and compared:
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting Classifier
- XGBoost (conceptual)

### 5. Model Evaluation
Each model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Cross-Validation Scores

---

## 📊 Evaluation Metrics
- **Accuracy** – Overall prediction correctness  
- **Precision** – Correctness of positive predictions  
- **Recall** – Ability to identify all relevant instances  
- **F1-Score** – Balance between precision and recall  
- **Confusion Matrix** – Class-wise performance analysis  

---

## 📈 Results & Insights
- Comparative analysis of multiple machine learning models
- Identification of the best-performing classifier
- Insights into the importance of nutritional features
- Clear visualization of model performance and misclassifications

---

## 📊 Visualizations Included
- Class distribution plots
- Feature correlation heatmaps
- PCA explained variance plots
- Confusion matrices for each model
- Model performance comparison charts

---

## 🧪 Testing & Validation
- Models validated using k-fold cross-validation
- Hyperparameter tuning applied where required
- Performance monitored to avoid overfitting and underfitting

---

## 🎯 Conclusion
NutriClass demonstrates how machine learning can be effectively applied to nutritional data for accurate food classification.  
The project highlights strong skills in data preprocessing, feature engineering, model evaluation, and interpretation, making it suitable for real-world applications in health, nutrition, and food-tech domains.

---

## 👤 Author
**Manimaran Arockiyadoss**  
Machine Learning & Data Analytics Enthusiast
