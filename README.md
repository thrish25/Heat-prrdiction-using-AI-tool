# 🌆 AI Urban Heat Awareness Tool
---

## 1. SDG Alignment

- **Primary SDG:** SDG 11 – Sustainable Cities and Communities  
- **Secondary SDG:** SDG 13 – Climate Action  

This project supports sustainable urban development by raising awareness about urban heat risks using AI.

---

## 2. Problem Statement

Urban areas experience higher temperatures due to dense buildings, reduced green cover, and extensive road networks.  
The lack of awareness about **Urban Heat Islands (UHI)** increases health risks and negatively impacts sustainable urban living.

---

## 3. Objective

To develop an **AI-based awareness tool** that:
- Predicts **urban heat risk levels**
- Helps citizens and planners understand **heat vulnerability**
- Supports **sustainable and climate-resilient city planning**

---

## 4. Dataset Description

The project uses a **sample urban environmental dataset** containing:
- Temperature
- Green cover percentage
- Building density
- Road density
- Heat risk label (target variable)

Similar datasets from other cities or regions can also be used with this model.

---

## 5. AI Model Used – Logistic Regression

**Logistic Regression** is a supervised machine learning classification algorithm used to predict binary outcomes.

### Why Logistic Regression?
- Simple and interpretable
- Suitable for awareness-based applications
- Transparent decision-making
- Efficient for small and medium datasets

In this project, it classifies urban areas into:
- **High Urban Heat Risk**
- **Low Urban Heat Risk**

---

## 6. Implementation

The project is implemented using **Python in Google Colab**.

### Key Steps:
1. Load urban heat dataset
2. Split data into training and testing sets
3. Train Logistic Regression model
4. Evaluate model accuracy
5. Predict heat risk levels
6. Export predictions to Excel
7. Predict heat risk for new urban areas

---

## 7. Implementation Code

```python
# AI Urban Heat Awareness Tool

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# Load dataset
data = pd.read_excel("/content/drive/MyDrive/urban_heat_data.xlsx")

# Features and target
X = data[['temperature', 'green_cover', 'building_density', 'road_density']]
y = data['heat_risk']

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train AI model
model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)

# Predict on test set
y_test_pred = model.predict(X_test)
test_accuracy = accuracy_score(y_test, y_test_pred)
print("Test Set Accuracy:", test_accuracy)

# Create Test Set Report
test_results = X_test.copy()
test_results['actual_heat_risk'] = y_test
test_results['predicted_heat_risk'] = y_test_pred
test_results['heat_risk_label'] = test_results['predicted_heat_risk'].apply(
    lambda x: "High Urban Heat Risk" if x == 1 else "Low Urban Heat Risk"
)

print(test_results.head())

# Predict on the full dataset
all_predictions = model.predict(X)
data['predicted_heat_risk'] = all_predictions
data['heat_risk_label'] = data['predicted_heat_risk'].apply(
    lambda x: "High Urban Heat Risk" if x == 1 else "Low Urban Heat Risk"
)

# Export predictions
data.to_excel("/content/urban_heat_predictions.xlsx", index=False)

# Predict a new area
def predict_new_area(temp, green, building, road):
    new_area = pd.DataFrame(
        [[temp, green, building, road]],
        columns=['temperature', 'green_cover', 'building_density', 'road_density']
    )
    pred = model.predict(new_area)[0]
    return "High Urban Heat Risk Area" if pred == 1 else "Low Urban Heat Risk Area"

print(predict_new_area(37, 15, 85, 75))

# Risk summary
print(data['heat_risk_label'].value_counts())
