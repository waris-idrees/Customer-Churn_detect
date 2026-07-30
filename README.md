#  Customer Churn Prediction System

A Machine Learning project that predicts whether a customer is likely to leave (churn) based on historical customer data. This system uses data preprocessing, feature engineering, and multiple machine learning algorithms to build and evaluate predictive models.

---

##  Features

-  Customer data preprocessing and cleaning
-  Exploratory Data Analysis (EDA)
-  Feature encoding and scaling
-  Multiple Machine Learning algorithms
-  Model training and evaluation
-  Customer churn prediction
-  Save and load trained models
-  Performance metrics and visualizations

---

## 🛠️ Technologies Used

- Python 3.x
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

---

##  Project Structure

```
Customer-Churn-Prediction/
│
├── data/
│   └── customer_churn.csv
│
├── notebooks/
│   └── Customer_Churn_Analysis.ipynb
│
├── models/
│   └── churn_model.pkl
│
├── src/
│   ├── preprocess.py
│   ├── train.py
│   └── predict.py
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

##  Dataset

This project uses the **Telco Customer Churn** dataset, which contains customer demographic information, account details, services, and churn status.

**Target Variable**
- `Churn`
  - Yes = Customer left
  - No = Customer stayed

---

## 🤖 Machine Learning Algorithms

The project can be trained and evaluated using:

- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Naive Bayes

---

##  Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

---

##  Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
```

```bash
cd customer-churn-prediction
```

### Create Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

##  Run the Project

Train the model:

```bash
python train.py
```

Predict customer churn:

```bash
python predict.py
```

Or run the Jupyter Notebook:

```bash
jupyter notebook
```

---

##  Sample Output

```text
Customer ID : 7590-VHVEG

Prediction : Churn

Confidence : 92%
```

---

##  Requirements

Generate requirements file:

```bash
pip freeze > requirements.txt
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

##  Future Improvements

- Deploy using Flask or Django
- Build a React or HTML/CSS frontend
- Hyperparameter tuning
- Cross-validation
- Feature importance visualization

---

## Author

**Waris Ali**

- BS Computer Science Student
- Minhaj University Lahore
- Passionate about Machine Learning, Artificial Intelligence, and Python Development

GitHub: https://github.com/waris-idrees

---

## License

This project is licensed under the MIT License.
