# 📊 Customer Purchase Behaviour Analysis

### Data Acquisition | Data Cleaning | Exploratory Data Analysis (EDA) | Customer Churn Analysis

---

## 📌 Project Overview

This project focuses on analyzing customer purchase behaviour using Python and statistical visualization techniques. The objective is to understand customer purchasing patterns, explore relationships between customer attributes, and identify behavioural factors associated with customer churn.

The project uses a CSV dataset and applies data acquisition, data understanding, data cleaning, and Exploratory Data Analysis (EDA) to transform raw customer data into meaningful business insights.

## 🎯 Project Objectives

- Load and understand customer purchase data using Pandas.
- Identify and handle missing values.
- Perform data cleaning and data type conversion.
- Analyze customer age, income, and purchase distributions.
- Explore relationships between gender, purchases, income, and churn.
- Identify correlations between numerical variables.
- Visualize customer behaviour using statistical charts.

## 📂 Dataset Information

**Dataset Name:** `Customer_Purchase_Data.csv`

**Dataset Size:** 500 Rows × 10 Columns

| Column Name | Description |
|---|---|
| Customer_ID | Unique customer identification |
| Age | Customer age |
| Gender | Customer gender |
| Income | Customer income |
| Purchases | Number of purchases |
| Total_Purchase | Total purchase amount |
| Average_Order_Value | Average amount spent per order |
| Days_Since_Last_Purchase | Days since last purchase |
| Customer_Tenure | Customer relationship duration |
| Churn | Customer churn status (0 or 1) |

## 🛠️ Technologies & Libraries

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Interactive development environment

## ⚙️ Project Workflow

### 1. Data Acquisition
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Stored customer purchase information in a DataFrame.

### 2. Data Understanding
Used the following Pandas functions:

- `head()` – View the first five records.
- `tail()` – View the last five records.
- `info()` – Understand columns and data types.
- `describe()` – Generate statistical summaries.

### 3. Data Cleaning
- Identified missing values using `isnull().sum()`.
- Filled missing Gender values using Mode.
- Filled missing Income values using Mean.
- Filled missing Average_Order_Value values using Mean.
- Converted Gender into a categorical data type.

### 4. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Customer Age Distribution
- Customer Income Distribution
- Customer Purchase Distribution

**Bivariate Analysis**
- Average Purchases by Gender
- Average Income by Churn Status

**Multivariate Analysis**
- Correlation Heatmap
- Pairplot of Age, Income, and Purchases based on Churn.

## 📈 Key Visualizations

The project includes the following visualizations:

1. Age Distribution Histogram
2. Income Distribution Histogram
3. Purchases Distribution Histogram
4. Gender vs Average Purchases
5. Income vs Churn
6. Correlation Heatmap
7. Customer Behaviour Pairplot

## 📁 Repository Structure

```text
Customer-Purchase-Behaviour-Analysis/
│
├── Customer_Purchase_Data.csv
│
├── PR.1.ipynb
│
└── README.md
```

## 🚀 How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/Customer-Purchase-Behaviour-Analysis.git
```

**Step 2:** Navigate to the project folder.

```bash
cd Customer-Purchase-Behaviour-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter ydata-profiling
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `PR.1.ipynb` and execute the cells.

Make sure the CSV file is in the same project directory.

## 💡 Business Applications

This analysis can help businesses:

- Understand customer purchasing behaviour.
- Identify differences in purchasing patterns.
- Analyze customer churn-related behaviour.
- Discover relationships between customer income and purchases.
- Support customer retention strategies.
- Make data-driven business decisions.

## 🏁 Conclusion

This project demonstrates the practical application of Python for customer purchase behaviour analysis. Through data acquisition, cleaning, statistical exploration, and visualization, raw customer data is transformed into meaningful insights.

The analysis provides a foundation for further development of customer segmentation and machine learning-based churn prediction models.

---

## 👨‍💻 Author

**Kanish Singh**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Visualization

---

⭐ If you find this project useful, consider giving this repository a star!
