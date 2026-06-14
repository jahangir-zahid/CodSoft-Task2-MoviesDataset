# 🎬 Movie Rating Prediction with Python

A machine learning project that predicts IMDb ratings of Indian movies based on features like genre, director, and actors. Built as **Task 2** of the CodSoft Data Science Internship.

---

## 📌 Project Overview

The goal of this project is to analyze historical IMDb movie data and build a regression model that accurately estimates the rating given to a movie by users. This project covers data cleaning, feature engineering, exploratory data analysis, and machine learning modeling.

---

## 📁 Dataset

- **File:** `IMDb_Movies_India_1_.csv`
- **Source:** [Kaggle - IMDb Movies India](https://www.kaggle.com/)
- **Shape:** 15,509 rows × 10 columns

| Column | Description |
|---|---|
| `Name` | Movie name |
| `Year` | Release year |
| `Duration` | Movie duration (in minutes) |
| `Genre` | Movie genre |
| `Rating` | IMDb rating (Target variable) |
| `Votes` | Number of user votes |
| `Director` | Director name |
| `Actor 1` | Lead actor |
| `Actor 2` | Supporting actor 1 |
| `Actor 3` | Supporting actor 2 |

---

## 🛠️ Technologies Used

- **Python 3**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning models

---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/your-username/movie-rating-prediction.git
cd movie-rating-prediction
```

2. **Install required libraries**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. **Run the script**
```bash
python movie_rating_prediction.py
```

---

## 🔄 Project Workflow

```
1. Load Dataset (with latin1 encoding)
         ↓
2. Data Cleaning
   → Remove rows with missing Rating
   → Extract Year, Duration, Votes as numbers
   → Fill missing values with median/mode
         ↓
3. Feature Engineering
   → Label encode Genre, Director, Actors
   → Group rare categories as 'Other'
         ↓
4. Exploratory Data Analysis (EDA)
   → Rating distribution
   → Top genres by avg rating
   → Votes vs Rating
   → Movies per year trend
         ↓
5. Train / Test Split (80% / 20%)
         ↓
6. Train 3 Regression Models
   → Linear Regression
   → Random Forest Regressor
   → Gradient Boosting Regressor
         ↓
7. Evaluate & Compare Models
         ↓
8. Save Output Charts
```

---

## 🤖 Models Used & Results

| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | 1.0353 | 1.2951 | 0.0978 |
| Random Forest | 0.8390 | 1.1131 | 0.3336 |
| **Gradient Boosting** ✅ | **0.8295** | **1.0944** | **0.3558** |

> 🏆 **Gradient Boosting** performed best with **R² Score of 0.3558** and lowest MAE of **0.8295**

### 📐 Metrics Explained
| Metric | Meaning |
|---|---|
| **MAE** | Mean Absolute Error — lower is better |
| **RMSE** | Root Mean Squared Error — lower is better |
| **R²** | How well model explains variance — higher is better (max = 1.0) |

---

## 📊 Output Charts

### 1. EDA Analysis (`eda_movies.png`)
- Rating distribution with mean line
- Top 10 genres by average rating
- Log(Votes) vs Rating scatter plot
- Number of movies released per year (1990+)

### 2. Model Results (`model_results.png`)
- Actual vs Predicted ratings scatter plot
- Model comparison bar chart by R² Score

### 3. Feature Importance (`feature_importance.png`)
- Shows which features influenced movie ratings most

| Rank | Feature | Impact |
|---|---|---|
| 1 | Votes | Highest |
| 2 | Director | High |
| 3 | Actor 1 | Medium |
| 4 | Genre | Medium |
| 5 | Year / Duration | Lower |

---

## 💡 Key Findings

- **Votes** is the strongest predictor — highly voted movies tend to have more reliable and higher ratings
- **Director** has a strong influence on movie quality and rating
- **Genre** plays a moderate role — certain genres consistently rate higher
- **Gradient Boosting** outperformed other models due to its ability to handle non-linear relationships

---

## 📂 Project Structure

```
movie-rating-prediction/
│
├── IMDb_Movies_India_1_.csv        # Dataset
├── movie_rating_prediction.py      # Main Python script
├── eda_movies.png                  # EDA visualization
├── model_results.png               # Model comparison chart
├── feature_importance.png          # Feature importance chart
└── README.md                       # Project documentation
```

---

## 🙋‍♂️ Author

**Your Name**
- GitHub: [Jahangir Ali](https://github.com/jahangir-zahid)
- LinkedIn: [Jahangir Ali](https://www.linkedin.com/in/jahangir-ali-51b8a036b/)



---

⭐ If you found this project helpful, please give it a star!
