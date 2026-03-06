🚢 Titanic Survival Prediction using Decision Tree & Random Forest
📌 Overview

This project predicts whether a passenger survived the Titanic disaster using machine learning algorithms. The goal is to analyze passenger information such as age, gender, class, and ticket fare to determine survival probability.

The project implements two classification models:

Decision Tree Classifier

Random Forest Classifier

These models learn patterns from historical Titanic passenger data and predict survival outcomes. The Titanic dataset is widely used in beginner machine-learning projects and competitions such as the Kaggle Titanic Challenge.

📊 Dataset

The dataset contains passenger information from the Titanic ship.

Key Features
Feature	Description
PassengerId	Unique passenger ID
Survived	Target variable (0 = No, 1 = Yes)
Pclass	Passenger class (1st, 2nd, 3rd)
Name	Passenger name
Sex	Gender
Age	Age of passenger
SibSp	Number of siblings/spouses aboard
Parch	Number of parents/children aboard
Ticket	Ticket number
Fare	Ticket price
Cabin	Cabin number
Embarked	Port of embarkation

The objective is to predict the Survived column using the other features.

⚙️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

🧠 Machine Learning Models
1️⃣ Decision Tree

A Decision Tree splits the dataset into branches based on feature conditions to classify whether a passenger survived.

Advantages

Easy to interpret

Handles both numerical and categorical data

Fast training

2️⃣ Random Forest

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

Advantages

Higher accuracy

Handles complex relationships

Reduces overfitting compared to a single tree

🔎 Project Workflow

1️⃣ Import Libraries

2️⃣ Load Titanic Dataset

3️⃣ Data Cleaning

Handle missing values

Drop unnecessary columns

4️⃣ Exploratory Data Analysis (EDA)

Survival rate analysis

Visualization using plots

5️⃣ Feature Engineering

Convert categorical variables into numerical format

6️⃣ Model Training

Train Decision Tree model

Train Random Forest model

7️⃣ Model Evaluation

Accuracy score

Confusion matrix

8️⃣ Prediction

Predict passenger survival

📂 Project Structure
Titanic-decision-tree_random_forest
│
├── titanic.csv
├── Titanic_decision_tree_random_forest.ipynb
├── README.md
└── requirements.txt
🚀 Installation
1️⃣ Clone the Repository
git clone https://github.com/pankaj7-hash/Titanic-decision-tree_random_forest.git
2️⃣ Go to Project Folder
cd Titanic-decision-tree_random_forest
3️⃣ Install Dependencies
pip install -r requirements.txt
▶️ Run the Project

Open Jupyter Notebook:

jupyter notebook

Run:

Titanic_decision_tree_random_forest.ipynb
📈 Model Performance

Typical results for Titanic models:

Model	Accuracy
Decision Tree	~78–82%
Random Forest	~80–84%

Random Forest generally performs better because it averages predictions from many trees.

💡 Future Improvements

Hyperparameter tuning

Feature engineering improvements

Deploy using Streamlit

Create a web prediction interface

🤝 Contributing

Contributions are welcome!

Steps:

Fork the repository

Create a new branch

Commit your changes

Submit a Pull Request

📜 License

This project is licensed under the MIT License.

👨‍💻 Author

Pankaj Mahure
Master’s in Data Science with Generative AI

GitHub
https://github.com/pankaj7-hash
