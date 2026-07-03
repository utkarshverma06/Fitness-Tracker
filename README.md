# Fitness-Tracker
Fitness Tracker
Demo Link: https://fitnes-stracker.streamlit.app/

# 🏋️ Personal Fitness Tracker

A Machine Learning-powered web application that predicts the number of calories burned during exercise based on user health and workout parameters. The application is built using **Python**, **Streamlit**, and **Scikit-learn**.

---

## 📌 Features

- 🔥 Predict calories burned during exercise
- 👤 User-friendly interface built with Streamlit
- 📊 Accepts health and workout parameters:
  - Age
  - Gender
  - BMI
  - Exercise Duration
  - Heart Rate
  - Body Temperature
- 🤖 Machine Learning prediction using Random Forest Regressor
- 📈 Displays users with similar calorie burn
- 📋 Provides comparative fitness statistics

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📂 Project Structure

```
Personal-Fitness-Tracker/
│
├── app.py                 # Main Streamlit application
├── exercise.csv           # Exercise dataset
├── calories.csv           # Calories dataset
├── requirements.txt       # Python dependencies
├── README.md
└── images/                # Screenshots (optional)
```

---

## 📊 Machine Learning Model

The application uses a **Random Forest Regressor** to estimate calories burned.

### Input Features

- Age
- Gender
- BMI
- Duration
- Heart Rate
- Body Temperature

### Output

- Predicted Calories Burned (Kilocalories)

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Personal-Fitness-Tracker.git
```

```bash
cd Personal-Fitness-Tracker
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
streamlit run app.py
```

---

## 📈 How It Works

1. Enter your fitness parameters.
2. The application preprocesses the input.
3. The trained Random Forest model predicts the calories burned.
4. The application displays:
   - Estimated calories burned
   - Similar exercise records
   - Comparative fitness insights

---

## 📸 Screenshots

You can add screenshots here.

Example:

```
images/home.png
images/prediction.png
```

---

## 📚 Dataset

The project uses two datasets:

- **exercise.csv**
- **calories.csv**

These datasets are merged using the **User_ID** column before training the model.

---

## 🎯 Future Improvements

- User Authentication
- Workout Recommendations
- Diet Recommendations
- BMI Classification
- Interactive Charts
- Model Deployment on Cloud
- Exercise History Tracking

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 👨‍💻 Author

**Utkarsh Verma**

B.Tech Computer Science Engineering  
VIT-AP University

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
