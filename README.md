# 🚴 Bike Buyers Analysis & Sales Dashboard (Excel)

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Project](https://img.shields.io/badge/Project-Data%20Analysis-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview

The **Bike Buyers Analysis & Sales Dashboard** is an Excel-based data analysis project focused on understanding customer demographics, purchasing behaviour, and the factors associated with bike purchases.

The project started with a raw customer dataset containing inconsistent data entries. I performed data cleaning and standardization, prepared a working dataset, created Pivot Tables for exploratory analysis, and developed an interactive Excel dashboard.

The main objective was to transform raw customer information into meaningful insights that can help businesses understand their customers and make better data-driven decisions.

---

## 🎯 Project Objectives

- Understand customer demographics and purchasing behaviour.
- Identify and correct inconsistent data entries.
- Transform raw data into a structured, analysis-ready dataset.
- Analyze bike purchasing patterns using Pivot Tables.
- Compare average customer income based on bike purchase decisions.
- Explore the relationship between commute distance, age, and bike purchases.
- Develop an interactive dashboard for business reporting.
- Present important information through charts and visualizations.

---

## 📂 Dataset Description

The project uses a Bike Buyers dataset containing customer information and their bike purchasing decisions.

### Dataset Information

| Description | Details |
|---|---|
| Total Records | 1,000 |
| Total Columns | 14 |
| Dataset Type | Customer Demographic Data |
| Target Variable | Purchased Bike |
| Data Format | Excel |

### Dataset Columns

| Column | Description |
|---|---|
| ID | Unique customer identifier |
| Married Status | Customer's marital status |
| Gender | Customer's gender |
| Income | Customer's annual income |
| Children | Number of children |
| Education | Educational qualification |
| Occupation | Customer's occupation |
| Home Owner | Home ownership status |
| Cars | Number of cars owned |
| Commute Distance | Distance travelled for commuting |
| Region | Customer's geographical region |
| Age | Customer's age |
| Age Brackets | Categorized age groups |
| Purchased Bike | Whether the customer purchased a bike |

### Raw Dataset

The original dataset contained inconsistent categorical values, particularly in the Gender and Commute Distance columns.

These inconsistencies needed to be addressed before performing meaningful analysis.

---

## 🧹 Data Cleaning & Preparation

Data cleaning was one of the most important stages of this project.

The original dataset contained inconsistent text values that could affect grouping, categorization, and Pivot Table results.

I created a separate **Working Sheet** to preserve the original dataset and perform data preparation without modifying the raw data.

### 1. Gender Standardization

The original Gender column contained an incorrectly formatted category:

| Original Value | Corrected Value |
|---|---|
| FeMaleale | Female |
| Male | Male |

There were **489 entries** containing the inconsistent value `FeMaleale`.

I standardized these entries to `Female` to maintain consistency across the dataset.

**Why was this important?**

Inconsistent categorical values can cause Excel to treat the same category as multiple different groups.

For example, `Female` and `FeMaleale` would appear as separate categories in a Pivot Table.

Standardization ensures accurate grouping and meaningful analysis.

### 2. Commute Distance Standardization

The Commute Distance column also contained inconsistent category formatting.

| Original Value | Standardized Value |
|---|---|
| 10+ Miles | 10 Miles+ |
| 0-1 Miles | 0-1 Miles |
| 1-2 Miles | 1-2 Miles |
| 2-5 Miles | 2-5 Miles |
| 5-10 Miles | 5-10 Miles |

I standardized **111 entries** from `10+ Miles` to `10 Miles+`.

This ensured consistent distance categories for Pivot Table analysis and dashboard visualization.

### 3. Age Group Categorization

Instead of analyzing every customer age individually, I created a new column called `Age Brackets`.

I used the Excel IF function to categorize customers into three age groups.

**Formula Used:**

```excel
=IF(L2>54,"Old",IF(L2>=31,"Middle Age",IF(L2<31,"Adolescent","invalid")))
```

### Age Classification

| Age Condition | Category |
|---|---|
| Below 31 | Adolescent |
| 31–54 | Middle Age |
| Above 54 | Old |

This transformation made it easier to analyze purchasing behaviour across different age groups.

### 4. Data Preparation Summary

| Cleaning Operation | Entries Updated |
|---|---:|
| Gender Standardization | 489 |
| Commute Distance Standardization | 111 |
| Total Cell-Level Corrections | 600 |
| Age Group Categorization | IF Formula |

The original dataset was preserved, while the cleaned information was maintained separately in the Working Sheet.

**Final Outcome:** A more consistent and structured dataset ready for further analysis.

---

## 📊 Exploratory Data Analysis (Pivot Tables)

After cleaning and preparing the data, I created four Pivot Tables to explore customer purchasing behaviour.

### Pivot Table 1: Average Income by Gender and Bike Purchase

**Objective:** Understand how average customer income differs between customers who purchased a bike and those who did not.

Analysis includes:
- Gender-wise income comparison.
- Average income of bike buyers.
- Average income of non-buyers.
- Overall average income.

This analysis helps explore the relationship between customer income and purchasing decisions.

### Pivot Table 2: Bike Purchases by Commute Distance

**Objective:** Analyze how commute distance relates to bike purchasing behaviour.

Analysis includes:
- Customer counts across commute distance categories.
- Comparison between bike buyers and non-buyers.
- Identification of purchasing patterns across distance groups.

This helps businesses understand whether commuting distance is associated with customer purchasing decisions.

### Pivot Table 3: Bike Purchases by Age Brackets

**Objective:** Understand purchasing behaviour across different customer age groups.

The analysis divides customers into:

- Adolescent
- Middle Age
- Old

It compares the number of customers who purchased bikes with those who did not in each age group.

This helps identify which age segments show stronger purchasing activity.

### Pivot Table 4: Bike Purchases by Customer Age

**Objective:** Explore purchasing behaviour at individual customer age levels.

Analysis includes:
- Customer counts by age.
- Bike purchase comparison.
- Identification of age-related purchasing patterns.

This provides a more detailed view than the grouped age bracket analysis.

---

## 📈 Interactive Excel Dashboard

The final stage of the project was developing an interactive Bike Sales Dashboard.

The dashboard combines important analysis results into a single visual interface.

### Dashboard Visualizations

| Visualization | Purpose |
|---|---|
| Average Income Per Purchase | Compares average income based on bike purchase decisions |
| Distance Per | Visualizes bike purchasing behaviour across commute distances |
| Customer Age | Shows purchasing patterns across customer ages |

### Interactive Slicers

I added three slicers to make the dashboard interactive.

| Slicer | Function |
|---|---|
| Married Status | Filter analysis by marital status |
| Education | Filter customers by educational qualification |
| Region | Filter analysis by geographical region |

These slicers are connected to the four Pivot Tables, allowing users to explore different customer segments dynamically.

Users can select different filter combinations and observe how the dashboard changes.

---

## 🖼️ Dashboard Preview

The following image shows the final Excel dashboard.

<img width="1119" height="575" alt="Screenshot 2026-12-12 010051" src="https://github.com/user-attachments/assets/a11d9020-def5-4447-aa78-03dcce783e6f" />


---

## 🔄 Project Workflow

The project follows a structured data analysis workflow:

```mermaid
flowchart TD
    A["Raw Bike Buyers Dataset"] --> B["Data Inspection"]
    B --> C["Data Cleaning"]
    C --> D["Data Standardization"]
    D --> E["Working Sheet"]
    E --> F["Pivot Table Analysis"]
    F --> G["Interactive Dashboard"]
    G --> H["Business Insights"]
```

Each stage transforms the original dataset into a more useful format for business analysis.

---

## 💡 Business Importance

Customer purchasing behaviour is important for businesses that want to improve their marketing strategies and understand their target audience.

This project demonstrates how customer data can be used to:

- Understand different customer segments.
- Compare purchasing behaviour across age groups.
- Explore income-related purchasing patterns.
- Analyze the relationship between commuting distance and bike purchases.
- Support customer segmentation.
- Present analytical results through interactive reporting.

A well-structured dashboard can help business teams explore customer data without manually analyzing thousands of individual records.

---

## 🛠️ Skills & Tools Used

### Microsoft Excel

- Data Cleaning
- Data Standardization
- Data Transformation
- IF Function
- Conditional Categorization
- Pivot Tables
- Pivot Table Analysis
- Data Visualization
- Bar Charts
- Line Charts
- Interactive Slicers
- Dashboard Development

### Analytical Skills

- Data Quality Improvement
- Customer Segmentation
- Exploratory Data Analysis (EDA)
- Comparative Analysis
- Identifying Purchasing Patterns
- Business-Oriented Data Interpretation

---

## 📁 Project Files

| File | Description |
|---|---|
| `Data/` | Original bike buyers dataset |
| `Excel Project Dataset.xlsx` | Complete Excel workbook containing Raw Data, Working Sheet, Pivot Tables, and Dashboard |
| `README.md` | Project documentation |

---

## 🎓 Key Learnings

Through this project, I gained practical experience in:

1. Understanding and inspecting raw datasets.
2. Identifying inconsistent categorical values.
3. Cleaning and standardizing data.
4. Separating raw data from prepared data.
5. Creating calculated categories using Excel formulas.
6. Performing exploratory analysis using Pivot Tables.
7. Building charts to communicate analytical findings.
8. Developing interactive dashboards using slicers.
9. Understanding how data preparation supports accurate business analysis.

---

## 🚀 Conclusion

This project demonstrates an end-to-end Excel data analysis workflow, starting from raw customer data and progressing through data cleaning, transformation, exploratory analysis, and interactive dashboard development.

It highlights the importance of data quality and structured data preparation before generating business insights.

**The key takeaway:** Reliable analysis begins with clean and consistent data.

---

⭐ If you find this project useful, feel free to explore the repository!
