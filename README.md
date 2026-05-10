# flight-fare-prediction-ml
Machine learning project to predict Indian domestic flight fares using Random Forest, Gradient Boosting, and Linear Regression. Includes feature engineering on datetime/duration/categorical columns and model comparison.

# ✈️ Flight Fare Prediction

A machine learning project that predicts Indian domestic flight ticket prices using historical fare data. Compares three regression models and includes end-to-end feature engineering on datetime, duration, and categorical columns.

---

## 📂 Project Structure

```
flight-fare-prediction-ml/
│
├── FlightFarePrediction_Colab.ipynb   # Main notebook (Google Colab ready)
├── README.md
└── requirements.txt                   # (optional, for local runs)
```

---

## 📊 Dataset

- **Source:** [Flight Fare Prediction – Kaggle](https://www.kaggle.com/datasets/prithvirajshukla/flight-fare-prediction)
- **Format:** Excel (`.xlsx`)
- **Size:** ~10,000 rows
- **Features include:** Airline, Source, Destination, Route, Date of Journey, Departure/Arrival Time, Duration, Total Stops, Additional Info
- **Target:** `Price` (INR)

Downloaded automatically in the notebook via `kagglehub`.

---

## 🔧 Feature Engineering

| Raw Column | Transformation |
|---|---|
| `Date_of_Journey` | Extracted `journey_day`, `journey_month` |
| `Dep_Time` | Extracted `dep_hour`, `dep_min` |
| `Arrival_Time` | Extracted `arrival_hour`, `arrival_min` |
| `Duration` | Parsed into `Duration_hours`, `Duration_mins` |
| `Airline` | OneHotEncoding (rare carriers grouped as `Other`) |
| `Source` | OneHotEncoding |
| `Destination` | OneHotEncoding (`New Delhi` → `Delhi`) |
| `Total_Stops` | Ordinal encoding (non-stop=0, 1 stop=1, …) |

---

## 🤖 Models Compared

| Model | Train R² | Test R² |
|---|---|---|
| Random Forest | ~95% | ~82% |
| Gradient Boosting | ~88% | ~80% |
| Linear Regression | ~62% | ~61% |

> *Scores are approximate and may vary slightly by run.*

Random Forest performed best overall and is saved as the final model (`flight_fare_rf_model.pkl`).

---

## 🚀 How to Run

### On Google Colab (recommended)

1. Open `FlightFarePrediction_Colab.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Get your Kaggle API token from [kaggle.com/settings](https://www.kaggle.com/settings) → **API → Create New Token**
3. Paste your `KGAT_...` token into the auth cell
4. Run all cells (`Runtime → Run all`)

### Locally

```bash
pip install kagglehub pandas numpy matplotlib seaborn scikit-learn openpyxl
export KAGGLE_API_TOKEN=KGAT_your_token_here
jupyter notebook FlightFarePrediction_Colab.ipynb
```

---

## 📦 Requirements

```
kagglehub
pandas
numpy
matplotlib
seaborn
scikit-learn
openpyxl
jupyter
```

---

## 📈 Sample Output

The notebook produces:
- Price distribution plots (raw + log-scaled)
- Correlation heatmap
- Actual vs Predicted scatter plots per model
- Feature importance chart (Random Forest)
- Side-by-side model comparison (R², MAE, RMSE)

---

## 📁 Saved Artifacts

After running the notebook, two files are downloaded:

| File | Description |
|---|---|
| `flight_fare_rf_model.pkl` | Trained Random Forest model |
| `feature_cols.pkl` | Ordered list of feature column names for inference |

---

## 🙋 Author

<!-- Add your name and links here -->

---

## 📄 License

This project is for educational purposes. Dataset credit: [Prithviraj Shukla on Kaggle](https://www.kaggle.com/datasets/prithvirajshukla/flight-fare-prediction).
