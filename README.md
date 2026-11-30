# AI Air Quality Prediction and Analytics Dashboard

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Application-red?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-orange?logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey)

An interactive Python and Streamlit application for exploring air quality data, analysing pollution patterns across Indian cities, predicting AQI values from pollutant concentrations, and generating downloadable reports.

**Live application:** [Open the Air Quality Dashboard](https://shreya-air-quality-prediction.streamlit.app/)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Application Pages](#application-pages)
- [How the Project Works](#how-the-project-works)
- [Dataset](#dataset)
- [Machine Learning Model](#machine-learning-model)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Using the Application](#using-the-application)
- [AQI Categories and Health Guidance](#aqi-categories-and-health-guidance)
- [Model Limitations and Important Notes](#model-limitations-and-important-notes)
- [Future Enhancements](#future-enhancements)
- [Troubleshooting](#troubleshooting)
- [Author](#author)

---

## Project Overview

Poor air quality is associated with respiratory, cardiovascular, and environmental risks. This project converts air quality measurements into an easy-to-understand, interactive dashboard that helps users:

- Compare AQI and pollutant levels across cities.
- Inspect historical pollutant and AQI trends.
- Understand the relationship between pollutants and AQI.
- Enter pollutant values and obtain an estimated AQI.
- Download a filtered CSV dataset or generate a PDF report.
- View city rankings and aggregate air quality statistics.

The project combines data analysis, machine learning, visualization, and a multi-page Streamlit interface. It is designed as an educational environmental analytics application and can be used for demonstrations, academic submissions, or data science portfolio work.

---

## Key Features

### Interactive dashboard
- City selector with all cities available in the dataset.
- Latest AQI, PM2.5, PM10, and humidity KPI cards.
- AQI gauge with color-coded category ranges.
- Last-seven-days AQI line chart.
- Pollutant comparison bar chart.
- AQI category distribution donut chart.
- Seven-day illustrative forecast bar chart.
- City-specific recent history table.
- AQI health recommendations.
- CSV export from the dashboard header.
- Automatic page refresh every five seconds.

### AQI prediction
- Accepts PM2.5, PM10, NO2, SO2, CO, and O3 values.
- Uses a Random Forest Regressor trained on pollutant observations.
- Displays the predicted AQI and its corresponding health category.

### Analytics
- Total records, city count, average AQI, and maximum AQI.
- Top ten polluted cities based on average AQI.
- Monthly average AQI trend.
- AQI category distribution.
- Pollutant comparison.
- AQI minimum, average, maximum, and median.
- City-wise average AQI ranking.
- Dataset summary and latest records.
- Automatically identifies the highest and lowest average-AQI cities.

### Reports
- Generates a PDF report containing city, AQI, PM2.5, PM10, category, date, and health recommendation.
- Provides a CSV download for the selected city or complete data view.

### Settings and about sections
- Theme selection interface.
- Default-city preference interface.
- Refresh interval options.
- Dashboard visibility options.
- AQI alerts and daily reminder toggles.
- Project information and technology overview.

> The Settings page provides interface controls; persistent browser settings and notification delivery are not fully connected to a backend in the current implementation.

---

## Application Pages

| Page | Description |
| --- | --- |
| **Dashboard** | Main city-filtered monitoring, visualization, forecast, history, and export view |
| **Prediction** | Predicts AQI from six user-entered pollutant concentrations |
| **Analytics** | Presents dataset-wide statistics, pollutant comparisons, rankings, and monthly trends |
| **Report** | Generates a PDF summary for the latest selected-city values |
| **About** | Describes the project objective, features, technologies, and machine learning model |
| **Settings** | Contains appearance, city, refresh, dashboard, and notification preferences |

---

## How the Project Works

1. The application loads `dataset/clean_air_quality.csv` with Pandas.
2. The Dashboard filters observations for the city selected from the sidebar/header.
3. The latest row for that city is used to populate KPI cards, the AQI gauge, pollutant chart, and report.
4. Plotly converts the filtered data into interactive line, bar, gauge, and pie/donut charts.
5. The Prediction page trains or loads an in-memory Random Forest model using pollutant values as features.
6. The model outputs a continuous numerical AQI estimate.
7. The application converts the estimate into a health category and recommendation.
8. ReportLab creates a PDF with the latest or generated air quality summary.
9. Streamlit renders all components and handles user interaction.

---

## Dataset

The primary dataset is:

```text
dataset/clean_air_quality.csv
```

The project also contains `dataset/city_day.csv`, which is the source-style city-day dataset retained in the repository.

### Dataset summary

| Property | Value |
| --- | --- |
| Clean dataset records | 16,010 |
| Cities | 24 |
| Date range | 2015-01-01 to 2020-07-01 |
| Minimum AQI | 14 |
| Average AQI | 141.36 |
| Maximum AQI | 1,389 |

### Available columns

| Column | Meaning |
| --- | --- |
| `City` | Name of the Indian city |
| `Date` | Observation date |
| `PM2.5` | Fine particulate matter concentration |
| `PM10` | Coarse particulate matter concentration |
| `NO2` | Nitrogen dioxide concentration |
| `SO2` | Sulphur dioxide concentration |
| `CO` | Carbon monoxide concentration |
| `O3` | Ozone concentration |
| `AQI` | Air Quality Index |
| `AQI_Bucket` | AQI category label |

The 24 cities represented in the clean dataset are Ahmedabad, Aizawl, Amaravati, Amritsar, Bengaluru, Bhopal, Brajrajnagar, Chandigarh, Chennai, Coimbatore, Delhi, Gurugram, Guwahati, Hyderabad, Jaipur, Jorapokhar, Kochi, Kolkata, Mumbai, Patna, Shillong, Talcher, Thiruvananthapuram, and Visakhapatnam.

### AQI category distribution

| Category | Records |
| --- | --- |
| Good | 1,106 |
| Satisfactory | 6,061 |
| Moderate | 5,750 |
| Poor | 1,566 |
| Very Poor | 1,057 |
| Severe | 470 |

**Data note:** This repository uses a historical CSV dataset. It does not currently connect to a live government, weather, or sensor API, so dashboard values should not be presented as real-time observations.

---

## Machine Learning Model

The project uses a supervised **Random Forest Regressor**.

### Model inputs

The model uses these six features:

- PM2.5
- PM10
- NO2
- SO2
- CO
- O3

### Model target

The target variable is `AQI`.

### Training process

`train_model.py`:

1. Loads the clean CSV dataset.
2. Splits it into 80% training and 20% testing data.
3. Creates a Random Forest with 200 estimators.
4. Sets `random_state=42` for repeatable results.
5. Measures performance with R² and Mean Absolute Error.
6. Saves the trained model to `model/aqi_model.pkl`.

### Verified performance

Running `train_model.py` in this project produced:

| Metric | Value |
| --- | --- |
| R² Score | 0.925 |
| Mean Absolute Error | 16.50 AQI points |

The R² score indicates that the model explains approximately 92.5% of the variation in AQI within the test set. The MAE means that predictions differ from actual test values by about 16.5 AQI points on average.

The Prediction page currently trains a Random Forest on the complete clean dataset and stores it in Streamlit's resource cache. `train_model.py` also provides a separate train/test evaluation workflow and model file.

---

## Technology Stack

| Category | Technology | Purpose |
| --- | --- | --- |
| Language | Python | Core application and data processing |
| Interface | Streamlit | Web dashboard and routing |
| Data processing | Pandas | Loading, filtering, grouping, and exporting data |
| Numerical data | NumPy | Numerical and array operations |
| Visualization | Plotly Express and Plotly Graph Objects | Interactive charts and gauges |
| Machine learning | scikit-learn | Random Forest Regressor and model evaluation |
| Model serialization | Joblib | Saving and loading trained models |
| PDF generation | ReportLab | Creating downloadable PDF reports |
| Navigation | streamlit-option-menu | Sidebar navigation menu |
| Auto refresh | streamlit-autorefresh | Periodic dashboard refresh |

Core dependencies are listed in `requirements.txt`.

---

## Project Structure

```text
Air_Quality_Prediction/
├── app.py                       # Main Streamlit application and dashboard routing
├── prediction.py                # Interactive AQI prediction page
├── analytics.py                 # Dataset-wide analytics and visualizations
├── dashboard.py                 # Standalone dashboard module
├── aqi_report.py                # PDF report generation
├── settings.py                  # Settings page controls
├── about.py                     # About and project information page
├── utils.py                     # Utility module
├── train_model.py               # Train/test/evaluate/save Random Forest model
├── requirements.txt             # Python dependencies
├── README.md                    # Project documentation
├── .gitignore                   # Ignored environments, caches, and model files
├── dataset/
│   ├── clean_air_quality.csv    # Cleaned analysis and modelling dataset
│   └── city_day.csv             # Source-style city-day data
└── model/
    └── aqi_model.pkl            # Generated model file, ignored by Git
```

---

## Installation and Setup

### Prerequisites

- Python 3.9 or newer is recommended.
- `pip`
- Internet access for installing Python packages.
- A modern web browser.

### 1. Clone the repository

```bash
git clone https://github.com/msdcitskills-stack/Air_Quality_Prediction.git
cd Air_Quality_Prediction
```

### 2. Create a virtual environment

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Train the model

Training is optional for the Prediction page because that page trains a cached model from the dataset. It is useful for evaluating the model and generating `model/aqi_model.pkl`.

```bash
python train_model.py
```

This prints the R² and MAE results and creates the model file.

---

## Running the Application

From the project root:

```bash
streamlit run app.py
```

Streamlit normally opens the application at:

```text
http://localhost:8501
```

If a browser does not open automatically, copy the local URL shown in the terminal.

To stop the app, press `Ctrl+C` in the terminal.

---

## Using the Application

### Dashboard
1. Select a city from the city dropdown.
2. Review the AQI, PM2.5, PM10, pollutant chart, and category distribution.
3. Inspect the last seven recorded AQI values.
4. Use **Download CSV** to export the dataset.
5. Open **Report** to create a PDF.

### Prediction
1. Open **Prediction** from the sidebar.
2. Enter PM2.5, PM10, NO2, SO2, CO, and O3 values.
3. Select **Predict AQI**.
4. Read the estimated AQI and category recommendation.

### Analytics
1. Open **Analytics**.
2. Review aggregate KPIs and city rankings.
3. Compare the monthly AQI trend with category and pollutant charts.
4. Inspect the latest dataset records and air quality insights.

### Report
1. Select a city on the Dashboard.
2. Open **Report**.
3. Select **Generate Report**.
4. Download the generated `FINAL_AQI_REPORT.pdf`.

---

## AQI Categories and Health Guidance

| AQI Range | Category | General Guidance |
| ---: | --- | --- |
| 0-50 | Good | Air quality is considered satisfactory; outdoor activities are generally safe |
| 51-100 | Satisfactory | Air quality is acceptable; unusually sensitive people may need limited caution |
| 101-200 | Moderate | Sensitive people should reduce prolonged outdoor activity |
| 201-300 | Poor | Limit outdoor exposure and consider masks in polluted environments |
| Above 300 | Very Poor / Severe | Avoid prolonged outdoor exposure and follow local health guidance |

AQI guidance in this application is simplified for educational use. It should not replace official environmental alerts or medical advice.

---

## Model Limitations and Important Notes

- The dataset is historical and does not provide live sensor measurements.
- The Prediction page retrains a model from the full dataset at runtime rather than exclusively loading `model/aqi_model.pkl`.
- The next-day and next-seven-day values shown in the main dashboard are illustrative arithmetic estimates, not validated time-series forecasts.
- The dashboard's humidity value is currently a fixed display value.
- The Settings selections are currently UI demonstrations and are not fully persisted across reruns or connected to backend services.
- AQI forecasts can be affected by weather, industrial emissions, traffic, wildfire smoke, data quality, and seasonal changes not represented by the available features.
- Model predictions are estimates and must not be treated as official air quality readings or health certifications.
- Extreme or impossible pollutant combinations may produce predictions outside real-world expectations.

---

## Future Enhancements

- Connect to a live AQI or pollutant API.
- Persist settings in session storage or a database.
- Implement true next-day and multi-day time-series forecasting.
- Add date-range and pollutant-range filters.
- Compare Random Forest with XGBoost, LightGBM, and neural network models.
- Add cross-validation and evaluation visualizations.
- Include feature-importance and model-explanation charts.
- Add unit tests and automated CI workflows.
- Implement Docker deployment and environment configuration.
- Add real notification delivery and user authentication.
- Improve PDF reports with charts and health summaries.
- Extend coverage to additional countries and live city feeds.

---

## Troubleshooting

### Streamlit cannot find the dataset

Run the application from the repository root so relative paths such as `dataset/clean_air_quality.csv` work.

```bash
cd Air_Quality_Prediction
streamlit run app.py
```

### A package is missing

Activate the virtual environment and reinstall dependencies:

```bash
pip install -r requirements.txt
```

### The model file is missing

The model file is excluded by `.gitignore` and may need to be generated:

```bash
python train_model.py
```

### Streamlit port is already in use

Start it on a different port:

```bash
streamlit run app.py --server.port 8502
```

### The PDF is not downloadable

Confirm that ReportLab is installed and generate the report through the **Report** page. The report is returned as `FINAL_AQI_REPORT.pdf`.

---

## Author

**Shreya Baranwal**

- B.Tech in Computer Science and Engineering (Artificial Intelligence)
- Python, Machine Learning, Streamlit, and Data Analytics
- GitHub: [shreyabaranwal06](https://github.com/shreyabaranwal06)
- Live project: [Air Quality Prediction Dashboard](https://shreya-air-quality-prediction.streamlit.app/)

---

<p align="center">
  Built with Python, Streamlit, Machine Learning, Pandas, and Plotly
</p>
