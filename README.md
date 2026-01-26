AI Urban Heat Awareness Tool
Prototype Link (Google Colab): https://colab.research.google.com/drive/1rhJBzjUgGay4j-IKN6l0KPDUi3YcQDlI?usp=sharing
1. SDG Alignment
Primary SDG: SDG 11 – Sustainable Cities and Communities Secondary SDG: SDG 13 – Climate Action
2. Problem Statement
Urban areas experience higher temperatures due to dense buildings, reduced green cover, and extensive road networks. Lack of awareness about urban heat islands increases health risks and affects sustainable urban living.
3. Objective
To develop an AI-based awareness tool that predicts urban heat risk levels and helps citizens understand heat vulnerability for sustainable city planning.
4. Dataset Description
The project uses a sample urban environmental dataset containing temperature, green cover, building density, and road density. Other similar urban datasets from different cities or regions can also be used for this model.
5. AI Model Used – Logistic Regression
Logistic Regression is a supervised machine learning classification algorithm. It is used to predict binary outcomes such as high or low urban heat risk. The model is simple, interpretable, and suitable for sustainability awareness applications.
6. Implementation Code (Used in Project)
The implementation was done using Python in Google Colab. The code includes data loading, training a Logistic Regression model, predicting heat risk, and exporting results. AI Model Used – Logistic Regression
Logistic Regression is a supervised machine learning algorithm used for classification problems. In this project, it is used to classify urban areas into High or Low Heat Risk based
on environmental features. The model is simple, interpretable, and suitable for awareness-based sustainability applications.
Implementation Code
# AI Urban Heat Awareness Tool import pandas as pd from sklearn.model_selection import train_test_split from sklearn.linear_model import LogisticRegression from sklearn.metrics import accuracy_score # Load dataset data = pd.read_excel("/content/drive/MyDrive/urban_heat_data.xlsx") # Features and target X = data[['temperature', 'green_cover', 'building_density', 'road_density']] y = data['heat_risk'] # Train-test split X_train, X_test, y_train, y_test = train_test_split( X, y, test_size=0.2, random_state=42 ) # Train AI model model = LogisticRegression(max_iter=1000) model.fit(X_train, y_train) # Predict on test set y_test_pred = model.predict(X_test) test_accuracy = accuracy_score(y_test, y_test_pred) print("Test Set Accuracy:", test_accuracy) # Create Test Set Report test_results = X_test.copy() test_results['actual_heat_risk'] = y_test test_results['predicted_heat_risk'] = y_test_pred test_results['heat_risk_label'] = test_results['predicted_heat_risk'].apply( lambda x: "High Urban Heat Risk" if x == 1 else "Low Urban Heat Risk" ) print(test_results.head()) # Predict on the full dataset
all_predictions = model.predict(X) data['predicted_heat_risk'] = all_predictions data['heat_risk_label'] = data['predicted_heat_risk'].apply( lambda x: "High Urban Heat Risk" if x == 1 else "Low Urban Heat Risk" ) # Export predictions data.to_excel("/content/urban_heat_predictions.xlsx", index=False) # Predict a new area def predict_new_area(temp, green, building, road): new_area = pd.DataFrame( [[temp, green, building, road]], columns=['temperature', 'green_cover', 'building_density', 'road_density'] ) pred = model.predict(new_area)[0] return "High Urban Heat Risk Area" if pred == 1 else "Low Urban Heat Risk Area" print(predict_new_area(37, 15, 85, 75)) # Risk summary print(data['heat_risk_label'].value_counts())
7. Screenshots
Figure 1: Model Output & Predictions
Figure 2: Dataset Used for the Project
8. Responsible AI Considerations
• No personal data is used • Transparent and explainable model • Used only for awareness purposes • No automated harmful decision-making
9. Conclusion
This project demonstrates how AI can be responsibly used to identify urban heat risks and improve public awareness. It supports sustainable cities and climate-resilient urban planning.
