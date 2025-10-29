Project Overview – Car Dataset ED
<br>
Project Title:
<br>
Exploratory Data Analysis (EDA) on Car Features and Prices
<br>
Objective:

The goal of this project is to perform Exploratory Data Analysis (EDA) on a dataset containing details of various cars — including manufacturer, price, mileage, dimensions, engine specifications, and safety features.
Through this project, we aim to:

Understand the structure of the dataset.

Handle missing and duplicate data.

Explore relationships between numerical and categorical features.

Visualize insights like price trends, mileage efficiency, and car types.

Prepare the dataset for further Machine Learning applications (like price prediction).
Dataset Details:

File: archive (1).zip → contains a CSV file (e.g., cars.csv)
Rows: ~93
Columns: 28

Key Features:

Column Name	Description
Manufacturer	Car company name (e.g., Audi, BMW, Toyota)
Model	Model name of the car
Type	Type of car (Small, Midsize, Large, etc.)
Price	Average price of the car
MPG.city	Mileage in city (miles per gallon)
MPG.highway	Mileage on highway
AirBags	Airbag availability
Passengers	Seating capacity
Length, Width, Weight	Physical dimensions
Origin	Country of manufacture (USA / non-USA)
Make	Combined Manufacturer + Model name
🧠 Steps Performed in the Project
1. Data Loading

Imported the dataset using pandas.read_csv()

Displayed first few records using .head()

2. Data Inspection

Used .info(), .shape, .columns, .describe() to understand dataset structure and types.

Checked for null values with .isnull().sum()

3. Data Cleaning

Handled missing values using:

dropna(), fillna(), and fill()

Example: df['AirBags'].fillna('Unknown')

Removed unnecessary columns using drop()

Filled numeric NaNs with mean values.

4. Data Filtering & Sorting

Filtered data using conditions like df[df['Price'] > 40]

Sorted values using sort_values() for top/bottom car analysis.

5. Exploratory Analysis

Found highest/lowest priced cars.

Compared price across car types, fuel efficiency, and origin.

Counted unique manufacturers and car types.

6. Visualization

Plotted relationships using matplotlib and seaborn:

Price vs Weight

City Mileage vs Price

Distribution of Car Prices

Correlation Heatmap

7. Insights

Larger/heavier cars tend to be more expensive.

Non-USA cars often show better mileage.

Most cars have seating capacity between 4–6.

Some attributes (like AirBags, Luggage.room) have missing data needing cleaning.

📊 Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

🧾 Possible Extensions

Predict car price using Linear Regression or Random Forest.

Perform feature engineering to derive new insights.

Create interactive dashboards using Plotly or Power BI.

🧷 Sample README.md (You Can Copy This)
# 🚗 Car Dataset - Exploratory Data Analysis (EDA)

## 📌 Overview
This project focuses on performing Exploratory Data Analysis (EDA) on a dataset containing various car details such as manufacturer, price, mileage, and technical specifications. The purpose is to clean, understand, and visualize the dataset to gain valuable insights into car pricing and performance patterns.

## 🎯 Objectives
- Understand dataset structure and types of variables.
- Handle missing data using dropna(), fillna(), etc.
- Analyze relationships between car features and price.
- Visualize trends in car specifications and pricing.
- Prepare the dataset for potential machine learning models.

## 🧩 Dataset Information
- **Source:** archive (1).zip  
- **Rows:** ~93  
- **Columns:** 28  
- **Key Attributes:** Manufacturer, Model, Type, Price, MPG.city, MPG.highway, AirBags, Weight, Origin, etc.

## 🧠 Steps in the Notebook
1. Data Loading and Inspection  
2. Data Cleaning (drop, fillna, handling NaN)  
3. Filtering and Sorting Operations  
4. Exploratory Data Analysis  
5. Visualization (scatter plots, histograms, heatmap)  
6. Key Insights and Conclusions  

## 🧰 Tools & Libraries
- Python  
- Pandas  
- Numpy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

## 📈 Key Insights
- Larger and heavier cars usually cost more.
- Non-USA cars generally offer better mileage.
- Some columns contain missing data requiring proper treatment.
- Most cars are 4–6 seaters.

## 🔮 Future Scope
- Build ML models to predict car prices.
- Perform advanced visualizations using Plotly or Tableau.
- Deploy interactive dashboards.

---

### 👨‍💻 Author
**Pranav Kumar Shendge**

---
