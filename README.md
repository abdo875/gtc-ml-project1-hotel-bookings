# Hotel Bookings - Data Preprocessing Project

## 📌 Project Overview
This project is part of **GTC ML Project 1**, where the objective is to **prepare the hotel bookings dataset for machine learning modeling**.  
The focus is not on building the final prediction model, but on **cleaning, preprocessing, and engineering features** to ensure high-quality input data for future models.

Business Problem:  
The revenue team has identified that last-minute booking cancellations significantly impact profitability.  
Your task is to preprocess the raw data and prepare it for a robust machine learning pipeline.

---

## 📂 Repository Structure
```
gtc-ml-project1-hotel-bookings/
│── hotel_bookings.csv       # Original dataset
│── Hotel_Bookings.ipynb     # Colab notebook with EDA, cleaning, and preprocessing
│── README.md                # Project documentation
```

---

## ⚙️ Steps Completed

### Phase 1: Exploratory Data Analysis (EDA)
- Loaded dataset and generated summary statistics (`.describe()`, `.info()`).
- Identified missing values and visualized them with heatmaps.
- Detected outliers in key columns (`adr`, `lead_time`) using boxplots and the IQR method.
- Documented main data quality issues.

### Phase 2: Data Cleaning
- Handled missing values:
  - `company`, `agent`: filled with `0` or `"None"`.
  - `country`: imputed with mode or `"Unknown"`.
  - `children`: imputed with median/mode.
- Removed duplicate rows.
- Handled outliers: capped extreme `adr` values above 1000.
- Fixed data types: converted date columns to datetime format.

### Phase 3: Feature Engineering & Preprocessing
- Created new features:
  - `total_guests = adults + children + babies`
  - `total_nights = stays_in_weekend_nights + stays_in_week_nights`
  - `is_family = Yes/No` flag if booking includes children or babies.
- Encoded categorical variables:
  - One-Hot Encoding for low-cardinality features (`meal`, `market_segment`).
  - Frequency encoding/grouping for high-cardinality features (`country`).
- Removed **data leakage columns**:
  - `reservation_status`
  - `reservation_status_date`
- Split dataset into **training (80%)** and **testing (20%)** sets.

---

## 🛠️ Tools & Libraries
- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib & Seaborn (for visualization)  
- Scikit-learn (for preprocessing and splitting data)  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/YourUsername/gtc-ml-project1-hotel-bookings.git
   ```
2. Open the notebook:
   ```bash
   jupyter notebook Hotel_Bookings.ipynb
   ```
   or upload it to **Google Colab**.
3. Run the notebook cells step by step.

---

## ✅ Deliverables
- **Notebook** with EDA, cleaning, and preprocessing.  
- **Dataset (`hotel_bookings.csv`)** included for reproducibility.  
- **README.md** (this file) explaining the project.  

---

## 📊 Next Steps
- Train machine learning models (Random Forest, XGBoost, etc.) using the cleaned dataset.  
- Evaluate performance with accuracy, F1-score, ROC AUC.  
- Deploy the best-performing model for hotel booking cancellation prediction.
