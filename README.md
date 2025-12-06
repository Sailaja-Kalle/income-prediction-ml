# 🧮 Census Income Classification Project  

## 📖 Overview  
This project predicts whether an individual's income exceeds **$50K/year** using U.S. Census Income data. It demonstrates the full machine learning workflow: data preprocessing, model building, evaluation, and comparison of three algorithms to identify the most accurate approach.  

---

## 📂 Dataset  
- **Source**: Census Income Dataset  
- **Target Column**: `income` (binary: ≤50K or >50K)  
- **Features**: Age, Workclass, Education, Marital Status, Occupation, Race, Sex, Hours per Week, etc.  

---

## 🧹 Data Preprocessing  
- **Label Encoding**: Converted categorical variables into numeric format using `LabelEncoder`.  
- **Feature & Target Split**: Independent features stored in `x`, target variable stored in `y`.  
- **Train-Test Split**: Data split into **70% training** and **30% testing** using `train_test_split`.  

---

## 🤖 Models Applied  

### 🔍 Logistic Regression  
- Implemented using scikit-learn’s `LogisticRegression`.  
- Trained on `x_train` and `y_train`.  
- Predictions stored in `y_pred`.  
- **Accuracy Achieved**: **0.7864 (~78.6%)**  

---

### 🌳 Decision Tree Classifier  
- Implemented using scikit-learn’s `DecisionTreeClassifier`.  
- Trained on the same training set.  
- Predictions stored in `dt_pred`.  
- **Accuracy Achieved**: **0.7924 (~79.2%)**  

---

### 🌲 Random Forest Classifier  
- Implemented using scikit-learn’s `RandomForestClassifier`.  
- Trained with multiple decision trees to improve generalization.  
- Predictions stored in `rf_pred`.  
- **Accuracy Achieved**: **0.8399 (~84.0%)**  

---

## 📈 Model Comparison  

| Model                  | Accuracy   | Key Notes                                      |  
|-------------------------|------------|------------------------------------------------|  
| **Logistic Regression** | **0.7864** | Simple, interpretable, but less effective for categorical complexity |  
| **Decision Tree**       | **0.7924** | Captures non-linear relationships, prone to overfitting |  
| **Random Forest**       | **0.8399** | Best performance, reduces variance via ensemble learning |  

---

## 🎯 Key Insights  
- Logistic Regression provided a **baseline model** with decent accuracy and fast training.  
- Decision Tree improved accuracy slightly but lacked stability.  
- Random Forest achieved the **highest accuracy (~84%)**, balancing bias and variance effectively.  

---


## 🛠️ Technologies Used  
- **Python** – core programming language  
- **Pandas, NumPy** – data manipulation  
- **Scikit-learn** – machine learning models and metrics  
- **Jupyter Notebook** – interactive development  
- **Visual Studio Code** – coding environment  

---

## ✅ Final Summary  
- **Best Model**: **Random Forest Classifier**  
- **Accuracy**: **0.8399 (~84.0%)**  
- **Reason**: Random Forest leverages ensemble learning, reduces overfitting, and captures complex feature interactions, making it the most reliable model for this dataset.  

---

