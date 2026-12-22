# PROJECT 05 – STREAMLIT INTERACTIVE MACHINE LEARNING WEB APP

## Description
This project develops an interactive machine learning web application using Streamlit. A previously trained machine learning model is saved and loaded into the application. Users can enter input values through interactive controls and receive predictions through a simple web interface.

## Technologies Used
- Python
- Streamlit
- Scikit-Learn
- Pandas
- NumPy
- Joblib / Pickle
- Web Browser

## Features
- Creates an interactive Streamlit interface.
- Loads a previously trained machine learning model.
- Uses joblib or pickle for model storage.
- Provides sliders and other input controls.
- Accepts user-provided feature values.
- Processes inputs for model prediction.
- Displays prediction results interactively.

## Requirements
Install the required libraries:

```bash
pip install streamlit scikit-learn pandas numpy joblib
```

## Project Files
The project requires:
- `app.py` – Streamlit application.
- `model.pkl` or `model.joblib` – Previously trained machine learning model.

## How to Run
1. Place the application file and saved model in the same project folder.
2. Ensure that the application uses the same input features and order as the trained model.
3. Open a terminal in the project folder.
4. Run the following command:

```bash
streamlit run app.py
```

5. Open the local application address displayed in the terminal.
6. Enter the required values and view the prediction.

## Expected Outcome
The project demonstrates how a trained machine learning model can be integrated into an interactive web application, allowing users to generate predictions through a simple interface.

## Conclusion
This project provides practical experience in machine learning model integration and Streamlit application development. It demonstrates how machine learning functionality can be made accessible through an interactive web interface.

## Author
M. Ayshwarya
