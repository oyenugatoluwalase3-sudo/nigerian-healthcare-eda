# Nigerian Healthcare Disease Burden: Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project is a comprehensive Exploratory Data Analysis (EDA) focused on disease surveillance and healthcare facility distribution across the 36 states and Federal Capital Territory (FCT) of Nigeria. The objective of this analysis is to identify geographic hotspots, track disease trends over time, and evaluate the relationship between healthcare infrastructure and Case Fatality Rates (CFR).

## ⚠️ Important Note on Data Context
**The dataset used in this project is synthetically generated.** It was specifically engineered to simulate real-world messy data pipelines. The primary goal of this project was to demonstrate proficiency in:
1. Advanced data cleaning (handling nulls, mismatched data types, and formatting errors).
2. Feature engineering (calculating CFR and mapping geopolitical zones).
3. Identifying statistical anomalies inherent in randomized data. 

*Analytical Insight:* Because the data was generated using unweighted probability distributions, the correlation analysis between `total_facilities` and `cfr_percent` correctly yielded near-zero coefficients across all geopolitical zones, successfully proving the randomized nature of the facility distribution variables.

## 🛠️ Tech Stack
* **Python:** Primary programming language.
* **Pandas & NumPy:** Data manipulation, vectorization, and statistical aggregation.
* **Matplotlib & Seaborn:** Static data visualization and time-series plotting.
* **Plotly (`scatter_map`):** Interactive geospatial visualization.

## 📊 Key Deliverables & Visualizations
During the 'Explore' phase, several key analytical questions were answered using the cleaned dataset:
1. **Total Disease Burden:** Generated sorted Pareto-style bar charts using Seaborn to visualize the highest-impact diseases across the country.
2. **Geospatial Mapping:** Merged aggregated case data with a custom Nigerian latitude/longitude coordinate dictionary to build an interactive Plotly map showing case density by state.
![Map of Nigerian Disease Distribution](map-screenshot.png)
3. **Time Series Analysis:** Extracted the disease with the highest case count in the Northern zones dynamically and plotted its historical trend (2015-2023) using Matplotlib.
4. **Correlation Matrices:** Iterated through geopolitical zones to calculate Pearson correlation coefficients between infrastructure presence and fatality rates.

## 📂 Repository Structure
* `data/` - Contains the synthetic raw CSV files (`nigeria-disease-cases.csv` and `nigeria-health-facilities.csv`).
* `nigeria-health-eda.ipynb` - The primary Jupyter Notebook containing all cleaning, preparation, and EDA code.
* `requirements.txt` - List of dependencies required to run the environment.
* `.gitignore` - Git tracking exclusions.

## 🚀 How to Run Locally
1. Clone this repository: `git clone https://github.com/YourUsername/nigerian-healthcare-eda.git`
2. Navigate to the project directory: `cd nigerian-healthcare-eda`
3. Create a virtual environment: `python -m venv .venv`
4. Activate the environment:
   * Windows: `.venv\Scripts\activate`
   * Mac/Linux: `source .venv/bin/activate`
5. Install dependencies: `pip install -r requirements.txt`
6. Open `nigeria-health-eda.ipynb` in your preferred Jupyter environment.

---
*Developed by Oyenuga Toluwalase - Connect with me on https://www.linkedin.com/in/oyenuga-toluwalase-1751a23a1/*
