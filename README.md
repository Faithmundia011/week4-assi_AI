# Breast Cancer Priority Prediction

This project implements a machine learning model to classify breast
cancer priority levels (Low, Medium, High) based on clinical features.
It includes data preprocessing, feature selection, model training using
a Random Forest classifier, and model evaluation.

## Features

-   Data loading and cleaning
-   Feature engineering and scaling
-   Label encoding and class balancing
-   Train-test split and model training
-   Random Forest pipeline with hyperparameter tuning
-   Model evaluation (Accuracy, F1 score, Classification report,
    Confusion matrix)
-   Export of:
    -   Jupyter Notebook
    -   Trained model (`priority_rf_pipeline.joblib`)

## Model Performance

-   **Accuracy:** 99%
-   **Macro F1 Score:** 0.991
-   Very balanced classification across High, Medium, and Low priority
    classes.

## Files Included

-   `breast_cancer_priority_notebook.ipynb` -- full training notebook
-   `priority_rf_pipeline.joblib` -- trained model pipeline
-   `README.md` -- project documentation

## How to Use

1.  Install required dependencies:

        pip install pandas scikit-learn joblib matplotlib

2.  Load the model in Python:

    ``` python
    import joblib
    model = joblib.load("priority_rf_pipeline.joblib")
    ```

3.  Prepare your input data as a DataFrame with the same structure used
    in training.

4.  Predict:

    ``` python
    predictions = model.predict(X_new)
    ```

## Notes

-   Ensure feature names and formats match the training dataset.
-   The model is optimized for medical-priority classification use
    cases.

## Author

Generated with assistance from ChatGPT.

