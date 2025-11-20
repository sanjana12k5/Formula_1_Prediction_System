# 🏎️ Formula 1 Race Winner Prediction (1950–2020)

This project uses machine learning to predict whether a Formula 1 driver will win a race based on historical data from the **Kaggle F1 World Championship (1950–2020)** dataset. A **Random Forest Classifier** is trained using driver, constructor, grid position, circuit, weather, and other race features.  
The notebook also includes an interactive input section that allows users to enter race parameters and receive a real-time prediction.

---

## 📂 Dataset
The dataset is automatically downloaded from Kaggle using `kagglehub`:
- Drivers  
- Constructors  
- Circuits  
- Races  
- Results  
- Weather data  

Dataset source: *rohanrao/formula-1-world-championship-1950-2020*

---

## 🚀 Features
- Data cleaning and preprocessing  
- Label encoding of categorical race attributes  
- Train/test split for model evaluation  
- Random Forest Classifier for winner prediction  
- Interactive user input section for custom predictions  

---

## 🧠 Machine Learning Model
The project uses:

- **RandomForestClassifier**
- **LabelEncoder** for categorical features
- Feature set includes:
  - Driver
  - Constructor
  - Grid position
  - Circuit
  - Weather conditions
  - Race year & round

Output:  
`Winner` or `Not Winner`

---

## 📘 How It Works
1. Load and prepare the Kaggle dataset  
2. Encode all categorical fields  
3. Train a Random Forest model on historical F1 results  
4. Prompt the user for driver, team, year, grid, weather, etc.  
5. Predict whether the driver will win the race  

---

## 🛠️ Requirements
Install dependencies:

```bash
pip install pandas scikit-learn kagglehub
