# Abome Cherine - 24843
# Big Data Assignment
# 🛺 Uber Fare Data Cleaning and Exploratory Analysis

This project performs data cleaning and exploratory analysis on an Uber fare dataset using **Python**, **Pandas**, **NumPy**, **Seaborn**, and **Matplotlib**.

---

## 📁 Dataset

The input dataset is expected to be located at:

```
../Data/uber.csv
```

The output files after processing will be:

- `../Data/Cleane_uber.csv`: After initial cleaning (nulls, duplicates)
- `../Data/uber_fare_final.csv`: Fully cleaned and feature-engineered dataset

---

## 📌 Key Tasks

### 1. **Loading and Inspecting Data**
- Reads CSV data using `pandas`
- Prints data head and structure
- Provides summary statistics
![alt text](image-1.png)

### 2. **Data Cleaning**
- Removes:
  - Missing values
  - Duplicates
- Saves cleaned data to `Cleane_uber.csv`
![alt text](image-2.png)

### 3. **Feature Engineering**
- **Distance Calculation**:
  - Uses the Haversine formula to calculate trip distances (in km) between pickup and dropoff coordinates
  - Filters out unrealistic distances (≤0 km or ≥100 km)
  ![alt text](image-5.png)

- **Datetime Processing**:
  - Extracts hour, day, month, and weekday from `pickup_datetime`

- **Peak Hour Classification**:
  - Labels trips as `Peak` or `Off-Peak` based on time of day
  ![alt text](image-6.png)

### 4. **Exploratory Data Analysis (EDA)**
- Visualizes:
  - Fare amount distribution (`histplot`)
  - Fare vs. Distance (`scatterplot`)
  - Outliers in fares (`boxenplot`)
  ![alt text](image-7.png)
  ![alt text](image-8.png)

---

## 📊 Libraries Used

- `pandas` – Data manipulation
- `numpy` – Numerical computations
- `seaborn` – Statistical data visualization
- `matplotlib` – General plotting
- `math` – Haversine formula for distance

---

## 🧮 Distance Calculation - Haversine Formula

```python
def HaversFunction(lat1, lon1, lat2, lon2):
    # Convert decimal degrees to radians
    # Compute great-circle distance using spherical law of cosines
```
![alt text](image-3.png)

---

## 📝 Output

- A cleaned, engineered, and enriched dataset:
  - Includes calculated distances
  - Identifies peak and off-peak trips
  - Ready for modeling or further analysis

---

## 📦 Final Output File

```bash
../Data/uber_fare_final.csv
```

---

## 📂 Example Usage

To run the script:

```python
python Notebook.ipynb
```

Make sure your CSV input file is placed correctly in the `../Data/` directory before running.

---
