# Kushagra-singh-celebal-ds-internship
Data Science &amp; ML Internship – Weekly Tasks and Projects


Week 1 – Statistical Learning & Exploratory Data Analysis

Dataset: Auto MPG

Source: "UCI Machine Learning Repository" (https://archive.ics.uci.edu/dataset/9/auto+mpg)

- Observations: 398
- Features: 9
- Description: Automobile specifications and fuel efficiency.

Dataset Features

Feature| Description
mpg| Fuel efficiency (miles per gallon)
cylinders| Number of engine cylinders
displacement| Engine displacement
horsepower| Engine horsepower
weight| Vehicle weight
acceleration| Acceleration performance
model_year| Manufacturing year
origin| Country of origin
name| Car name

1. Dataset Inspection

Used Pandas to load and examine the dataset.

Command| Purpose
"df.head()"| Displays the first five rows.
"df.info()"| Displays column names, data types and non-null counts.
"df.describe()"| Provides statistical summaries such as mean, standard deviation, minimum, maximum and quartiles.
"df.isnull().sum()"| Counts missing values in each column.
"df.shape"| Returns the number of rows and columns.

2. Exploratory Data Analysis (EDA)

A. Univariate Analysis

Examines one numerical feature at a time to understand its distribution, spread and potential outliers.

1. Histograms

- Generated histograms for all numerical columns using "numeric_df".
- Features included mpg, cylinders, displacement, horsepower, weight, acceleration, model_year and origin.
- X-axis represents value intervals (bins).
- Y-axis represents the number of observations in each interval.
- Used to identify concentration of values, skewness and distribution patterns.

2. Boxplots

- Generated boxplots for all numerical columns using "numeric_df".
- Features included mpg, cylinders, displacement, horsepower, weight, acceleration, model_year and origin.
- Show the median, first quartile (Q1), third quartile (Q3) and interquartile range (IQR).
- Points beyond the whiskers indicate potential outliers.
- Used to identify unusual observations and compare feature variability.

B. Bivariate Analysis

Examines two numerical variables together to understand their relationships and associations.

1. Scatter Plot

- Compared "weight" (X-axis) against "mpg" (Y-axis).
- Each point represents an individual automobile.
- Used to examine the relationship between vehicle weight and fuel efficiency.
- Helps identify whether heavier vehicles generally have lower MPG.

2. Scatter Matrix (Pair Plot)

- Generated using "mpg", "weight", "horsepower" and "displacement".
- Displays scatter plots comparing pairs of these four numerical features.
- Each dot represents an individual automobile.
- Diagonal plots show individual feature distributions.
- Used to identify positive and negative relationships between vehicle characteristics and fuel efficiency.

3. Correlation Heatmap

- Generated using all numerical columns through "numeric_df.corr()".
- Displays correlation coefficients between numerical features.
- Values range from -1 to +1.
- Positive values indicate positive linear relationships.
- Negative values indicate negative linear relationships.
- Values closer to zero indicate weaker linear relationships.
- Used to identify strongly correlated features and potential multicollinearity.

3. Key Dataset Insights

1. Weight and MPG: Vehicle weight shows a negative correlation with fuel efficiency. Heavier vehicles generally tend to have lower MPG.

2. Horsepower and Displacement: These features show a positive relationship, indicating that vehicles with larger engine displacement generally tend to have higher horsepower.

3. Missing Values: The horsepower column contains missing observations, highlighting the need for missing-value identification and handling before model training.

4. Bias-Variance Simulation

Generated a noisy synthetic dataset and fitted Polynomial Regression models using degrees 1, 2, 5 and 10.

- Used different polynomial degrees to examine model complexity.
- Calculated training and testing Mean Squared Error (MSE).
- Plotted training and testing MSE against polynomial degree.
- Compared model performance to understand underfitting and overfitting.

Objective: Observe how increasing model complexity affects bias, variance and generalisation to unseen data.

5. Manual MSE Calculation

Implemented Mean Squared Error using NumPy without using Scikit-learn's built-in MSE function.

[
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
]

The calculation involved finding prediction errors, squaring them and computing their average.

6. Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

7. Repository Structure

intern-name-ml-internship/
│
├── week1/
│   └── week1_eda_report.ipynb
│
├── README.md
└── requirements.txt