# 🚗 Car Evaluation Analysis & Classification Project
### 📌 Project Overview

This project focuses on analyzing and classifying car acceptability using the Car Evaluation dataset. The objective is to explore how different vehicle attributes influence overall car evaluation and to build a machine learning model capable of predicting car acceptability based on these attributes.

The project demonstrates the full data analysis and machine learning workflow, from data understanding and preprocessing to model training and evaluation.

### 🎯 Problem Statement

Car evaluation decisions depend on multiple factors such as buying price, maintenance cost, safety, comfort, and luggage capacity. Manually assessing these combinations is inefficient and subjective.

#### Goal:
To build a data-driven model that accurately classifies cars into predefined acceptability categories using structured categorical data.

### 📊 Dataset Description

The dataset consists of categorical features related to car characteristics and a target variable representing car acceptability.

#### Features

* Buying Price – Cost of purchasing the car

* Maintenance Cost – Cost of maintaining the car

* Number of Doors

* Passenger Capacity

* Luggage Boot Size

* Safety Level

* Target Variable

#### Car Evaluation Class

* Unacceptable

* Acceptable

* Good

* Very Good

### 🛠️ Tools & Technologies

* Python

* Pandas & NumPy – Data manipulation

* Matplotlib / Seaborn – Data visualization

* Scikit-learn – Machine learning modeling

* Jupyter Notebook

### 🔍 Data Preprocessing

* Checked for missing and inconsistent values

* Converted categorical variables into numerical format using encoding techniques

* Performed feature transformation to make data suitable for machine learning models

* Split data into training and testing sets

### 📈 Exploratory Data Analysis (EDA)

* Analyzed distribution of car evaluation classes

* Explored relationships between safety, price, and acceptability

* Identified key features influencing car evaluation outcomes

### Key Insight:
Safety level and price-related features play a significant role in determining car acceptability.

### 🤖 Model Development

Several classification models were trained and evaluated, including:

* Logistic Regression

* Decision Tree Classifier

Models were evaluated using:

* Accuracy score

* Confusion matrix

* Classification report (precision, recall, F1-score)

### ✅ Model Performance

The final model achieved strong classification performance, demonstrating that car acceptability can be effectively predicted using categorical vehicle attributes.

The results show that:

* Higher safety levels significantly improve car acceptability

* Lower buying and maintenance costs increase acceptance probability

### 📌 Key Findings

* Safety is the most influential feature in car evaluation

* Price-sensitive features strongly affect acceptability

* Tree-based models perform particularly well on categorical data

### 🚀 Conclusion

This project highlights the effectiveness of machine learning in automating decision-making processes using structured data. The developed model can assist car dealers, manufacturers, or buyers in quickly evaluating vehicle acceptability based on defined attributes.


### 🔮 Future Improvements

* Hyperparameter tuning for improved accuracy

* Feature importance visualization

* Deployment as a simple web application

* Comparison with additional ensemble models

### 👤 Author

#### Bolaji Bello
*Data Analyst | Data Coach (Data Analysis & Data Science)*
