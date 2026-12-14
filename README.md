# 🩺 Multiple Disease Prediction Using Machine Learning

## 📌 Project Overview

Multiple Disease Prediction is a web-based Machine Learning application designed to predict the possibility of three diseases:

- Diabetes
- Heart Disease
- Parkinson's Disease

The application uses pre-trained Machine Learning models to analyze user-provided health parameters and generate predictions through an interactive Streamlit web interface.

The main objective of this project is to demonstrate how Machine Learning can be applied to healthcare-related data analysis and predictive systems.

## ✨ Features

- **Diabetes Prediction:** Predicts the possibility of diabetes using health-related input parameters.
- **Heart Disease Prediction:** Analyzes relevant medical parameters to predict the possibility of heart disease.
- **Parkinson's Disease Prediction:** Uses relevant input features to predict the possibility of Parkinson's disease.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.
- **Pre-trained Models:** Uses saved Machine Learning models for predictions.
- **Real-time Predictions:** Generates results based on user inputs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Web application interface |
| Scikit-learn | Machine Learning |
| NumPy | Numerical computations |
| Pandas | Data processing |
| Pickle | Loading saved model files |

## 📂 Project Structure

```text
Multiple-Disease-Prediction/
│
├── app.py
├── trained_model.sav
├── heart_disease_model.sav
├── parkinsons_model.sav
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Akshayaraja-sekar/Multiple-Disease-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Multiple-Disease-Prediction
```

### 3. Create a virtual environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 🤖 Machine Learning Workflow

1. Collect and prepare disease-related datasets.
2. Process the input features.
3. Train Machine Learning models.
4. Save the trained models.
5. Load the saved models into the Streamlit application.
6. Accept user input through the interface.
7. Generate predictions using the trained models.

## 🚀 Future Enhancements

- Improve prediction performance through model optimization.
- Add more disease prediction modules.
- Enhance the user interface.
- Include visualizations for better understanding of input data.
- Deploy the application online.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes only. Predictions are not medical diagnoses and should not be used as a substitute for professional medical advice. Always consult a qualified healthcare professional for medical decisions.

## 👩‍💻 Author

**Akshaya Rajasekar**

GitHub: [@Akshayaraja-sekar](https://github.com/Akshayaraja-sekar)

---

⭐ If you find this project interesting, consider giving the repository a star!
