# ✈️ Flight Price Analysis & Feature Engineering

> Understanding flight pricing through data exploration, visualization, and feature engineering.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

## 📌 About the Project

Have you ever wondered why flight ticket prices vary so much, even when travelling to the same destination?

This project explores flight pricing data to understand how airlines, travel duration, number of stops, departure time, destination, and booking time are associated with ticket prices.

The main focus is Exploratory Data Analysis (EDA), data cleaning, and feature engineering. Rather than directly building a prediction model, this project focuses on understanding the data and preparing it for future machine learning applications.

## 🎯 Project Objectives

- Understand the structure and characteristics of flight pricing data.
- Identify missing values, duplicate records, and data quality issues.
- Explore relationships between flight characteristics and ticket prices.
- Visualize meaningful patterns and trends.
- Transform categorical and numerical features.
- Prepare a numerical dataset for future machine learning applications.

## 📊 Dataset Overview

| Description | Details |
|---|---|
| Total flight records | 300,153 |
| Original columns | 12 |
| Final dataset columns | 30 |
| Input features | 29 |
| Target variable | `price` |
| Airlines | 6 |
| Cities | 6 |
| Travel classes | Economy and Business |
| Missing values in supplied datasets | 0 |
| File format | CSV |

### Dataset Features

| Feature | Description |
|---|---|
| `airline` | Name of the airline |
| `flight` | Flight identification code |
| `source_city` | Departure city |
| `departure_time` | Departure time category |
| `stops` | Number of intermediate stops |
| `arrival_time` | Arrival time category |
| `destination_city` | Arrival city |
| `class` | Economy or Business class |
| `duration` | Flight duration in hours |
| `days_left` | Days remaining before departure |
| `price` | Flight ticket price |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis and development |
| CSV | Dataset storage |

## 🔄 Project Workflow

### 1. Data Loading and Initial Inspection

The dataset is loaded using Pandas and inspected to understand its structure, data types, statistical properties, and categorical values.

### 2. Data Cleaning

- Remove the unnecessary index column.
- Check for missing values and duplicate records.
- Examine inconsistent labels and data types.
- Remove the flight identification column.
- Check for constant-value columns.
- Identify price outliers using the Interquartile Range (IQR) method.
- Retain price outliers because expensive tickets may represent genuine fares.

### 3. Exploratory Data Analysis (EDA)

The notebook explores flight price distribution, airline frequency, median fares by airline and destination, departure and arrival times, booking lead time, stops, duration, and numerical correlations.

### 4. Date and Time Feature Analysis

The dataset does not contain raw journey dates or exact clock times. Instead, the notebook validates `days_left`, `departure_time`, and `arrival_time`.

### 5. Feature Engineering

Categorical stop values are converted into numerical representations:

| Original value | Transformed value |
|---|---:|
| zero | 0 |
| one | 1 |
| two_or_more | 2 |

Flight duration is converted from hours to total minutes:

```python
df['duration_minutes'] = (df['duration'] * 60).round().astype(int)
```

The original duration column is then removed to avoid redundant information.

### 6. Categorical Feature Encoding

One-hot encoding converts categorical variables into numerical features.

```python
cat_cols = df.select_dtypes(include=['object', 'string']).columns.tolist()
df = pd.get_dummies(df, columns=cat_cols, drop_first=True, dtype=int)
```

### 7. Final Dataset Validation

The processed dataset is checked for missing values, data types, and remaining categorical columns. Input features and the target are separated:

```python
X = df.drop('price', axis=1)
y = df['price']
```

The processed dataset is exported as `flight_price_cleaned.csv`.

## 📈 Key Findings

### Flight Price Statistics

| Metric | Value |
|---|---:|
| Average ticket price | ₹20,890 |
| Median ticket price | ₹7,425 |
| Most represented airline | Vistara |
| Highest median fare | Vistara |
| Lowest median fare | AirAsia |

### Median Price by Airline

| Airline | Median ticket price |
|---|---:|
| AirAsia | ₹3,276 |
| Indigo | ₹4,453 |
| GO FIRST | ₹5,336 |
| SpiceJet | ₹5,654 |
| Air India | ₹11,520 |
| Vistara | ₹15,543 |

### Important Observations

- **Price distribution:** Flight prices are right-skewed, with expensive tickets increasing the average price.
- **Airline differences:** Median fares vary considerably across airlines.
- **Booking time:** Flights booked closer to departure generally tend to be more expensive.
- **Stops and duration:** More stops and longer durations are associated with higher fares in the notebook's analysis.
- **Travel timings:** Departure and arrival time categories also show differences in median fares.

These observations describe patterns in the data and do not establish causal relationships. The statistics above are calculated from the supplied CSV files.

## 📉 Data Visualizations

| Visualization | Purpose |
|---|---|
| Histogram | Understand flight price distribution |
| Box plot | Identify price outliers and compare stops |
| Bar chart | Compare airlines, destinations, and travel timings |
| Line chart | Analyze prices based on days left |
| Scatter plot | Explore duration and price |
| Correlation heatmap | Understand numerical relationships |

## 📂 Repository Structure

```text
Flight-Price-Analysis/
├── Clean_Dataset.csv
├── flight_price_cleaned.csv
├── Flight_Price_EDA_Feature_Engineering_2.ipynb
└── README.md
```

| File | Description |
|---|---|
| [Clean_Dataset.csv](Clean_Dataset.csv) | Original flight pricing dataset |
| [flight_price_cleaned.csv](flight_price_cleaned.csv) | Processed and feature-engineered dataset |
| [Flight_Price_EDA_Feature_Engineering_2.ipynb](Flight_Price_EDA_Feature_Engineering_2.ipynb) | Analysis, preprocessing, and visualizations |
| README.md | Project documentation |

## 🚀 Getting Started

### Step 1 — Download the Repository

Use GitHub's **Code → Download ZIP** option, extract the archive, and open the project folder.

### Step 2 — Install Dependencies

Make sure Python is installed, then run:

```bash
pip install pandas matplotlib seaborn notebook
```

### Step 3 — Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 4 — Run the Analysis

Open `Flight_Price_EDA_Feature_Engineering_2.ipynb` and select **Run All Cells**. Keep `Clean_Dataset.csv` in the same directory as the notebook. Running the export cell will overwrite the processed CSV in that directory.

## 🧠 What I Learned

Working on this project helped me understand that building a good machine learning solution starts with understanding the data.

Through this project, I gained practical experience in data cleaning, exploratory analysis, statistical interpretation, outlier detection, categorical encoding, numerical feature transformation, and visualization.

One important takeaway is that not every outlier is an error. In flight pricing, unusually expensive tickets can represent genuine fares and may contain valuable information.

## 🔮 Future Improvements

- Implement Linear Regression, Random Forest, and XGBoost models.
- Compare model performance using MAE, RMSE, and R².
- Explore feature importance and hyperparameter tuning.
- Build an interactive flight price dashboard.
- Develop a flight price prediction web application.

These are possible extensions, not features implemented in the current project.

## 📝 Reproducibility Note

The supplied processed CSV includes encoded source-city and travel-class features. The notebook's written conclusion states that these columns were removed as constants, which does not match the supplied CSV files. The dataset dimensions reported here describe the actual uploaded files. Rerun the notebook and review its conclusion before relying on regenerated results.

## ✅ Conclusion

This project demonstrates how raw flight pricing data can be transformed into a structured numerical dataset through data cleaning, exploratory analysis, and feature engineering.

The goal was not just to clean the data, but to understand the information behind it and make it useful for further analysis.

## 👨‍💻 Author

**Prasanna** — Artificial Intelligence and Machine Learning (AIML) Engineering Student

[![GitHub](https://img.shields.io/badge/GitHub-Prasanna--123211-181717?style=for-the-badge&logo=github)](https://github.com/Prasanna-123211)

## ⭐ Support

If you found this project helpful or interesting, consider giving the repository a star. Suggestions, feedback, and contributions are always welcome.

---

**Built with curiosity, Python, and a passion for learning.**

*Turning raw data into meaningful insights, one analysis at a time.*
