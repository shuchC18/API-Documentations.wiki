Data analysis is a process of extracting meaningful insights from raw datasets by transforming and reviewing them thoroughly. The analytical insights aid in uncovering hidden data patterns and better-decision making for business growth. 

You cannot directly use raw data for analysis as it can be messy and generate unreliable results. To resolve this issue, you must opt for data preparation which involves processing raw data into a usable format. This is where data pipelines come into picture. A data pipeline refers to series of steps used to ingest and process raw data to make it ready for analysis.

Let's look in detail how to develop an end-to-end data pipeline to prepare data for analysis using Python. To do this, we will be using a sample credit card customer dataset named 'BankChurners'.

## Steps to Create End‐to‐End Data Pipeline Using a Raw Dataset in Order to Prepare Data for Data Analysis

### Step 1: Import Necessary Libraries
First, call all the essential libraries that you will require to prepare and analyze your data.

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### Step 2: Data Ingestion
Next, load your dataset into Python environment like Jupyter notebook as shown here:

```
data = pd.read_csv("BankChurners.csv")

data.head() #Preview data
```
![Screenshot showing dataset](https://github.com/user-attachments/assets/96e90cb4-345b-402f-bec3-19e08c061cdd)

### Step 3: Preliminary EDA

In this step, we will perform preliminary exploratory data analysis (EDA) to understand the data structure and generate a statistical summary of our dataset.

```
data.shape #To find number of columns and rows

data.info() #Identify numeric and categorical columns
```
![Screenshot 3](https://github.com/user-attachments/assets/506bf0e7-924e-4357-ae96-56f124dc4fe9)

```
data.describe() #Statistical summary
```
![Screenshot 4](https://github.com/user-attachments/assets/dacec38c-6e65-4469-949f-d7ea417f4d3e)

```
data.isnull().sum() #Check for null values
```
![Screenshot 5](https://github.com/user-attachments/assets/39267780-b81a-4918-9708-40b6b427fa21)

This dataset does not contain null values.

### Step 4: Data Visualization
After performing preliminary EDA, data cleaninng and trnasformation, you can visualize your prepared dataset. Here, the given dataset does not require cleaning and transformation as it does not contain null, duplicate, or outlier values. So, let's visualize our prepared data. For ease of operations, we will first separate numeric and categorical columns as shown below:

```
# Separate numeric and categorical columns
numeric_cols = data.select_dtypes(include=['number']).columns
categorical_cols = data.select_dtypes(exclude=['number']).columns
```
This is visual for customer churn prediction that shows number of existing vs attrited customers.
```
sns.countplot(x='Attrition_Flag', data=data)
plt.title('Customer Churn Distribution')
plt.xlabel('Churn (0 = Existing, 1 = Attrited)')
plt.ylabel('Count')
plt.show()
```
![Screenshot 6](https://github.com/user-attachments/assets/74ea550a-c34f-4a49-a00b-6c30b332443f)

The below visual shows a correlation heatmap between numerical features to show positive or negative correlations.

```
# 2. Correlation Heatmap (numeric features only)
plt.figure(figsize=(10, 6))
sns.heatmap(data[numeric_cols].corr(), cmap='coolwarm', annot=False)
plt.title('Correlation Heatmap')
plt.show()
```
![Screenshot showing correlation heatmap](https://github.com/user-attachments/assets/1e434d73-18a4-4d5f-9821-9c84e37302a5)

This completes the step-by-step process of building a robust data pipeline to prepare data for analysis. After analysis, if you want to build a machine learning pipeline, you can perform feature encoding for categorical values and scale numerical features during data preparation.

## Conclusion
Data preparation is crucial to perform effective data analytics for well-informed business decision-making. This article comprehensively explains how to create a data pipeline to prepare data for analysis using basic Python libraries. We called a sample dataset to perform preliminary EDA and visualize critical data for analysis. This workflow can be further expanded to include feature engineering, model training and hyperparameter tuning to develop machine learning pipelines.

## Assesment

**Q1.** Which step usually comes **first** in a typical data analysis workflow?  
- A) Model evaluation  
- B) Data preprocessing  
- C) Model training  
- D) Feature selection  

**Q2.** In Python’s Pandas library, the method used to check the first few rows of a DataFrame is `______`.  

**Q3.** If a column contains values like `"Red"`, `"Blue"`, `"Green"`, it is considered:  
- A) Numerical data  
- B) Categorical data  

**Q4.** Write one line of Python code to find missing values in a DataFrame `data`.


