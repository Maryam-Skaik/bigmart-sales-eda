# 🛒 BigMart Sales EDA

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-yellow)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Overview
This project performs **Exploratory Data Analysis (EDA)** on the BigMart sales dataset to uncover patterns, relationships, and key factors affecting product sales across different outlets.

The goal is to:
- Understand the dataset structure
- Clean and preprocess data
- Explore feature distributions
- Analyze relationships with the target variable (`Item_Outlet_Sales`)
- Extract actionable insights for future modeling

---

## 📂 Dataset Summary
- **Total Records:** 8523  
- **Features:** 12  
- **Target Variable:** `Item_Outlet_Sales`  

### Feature Types
- **Numerical:** `Item_Weight`, `Item_Visibility`, `Item_MRP`, `Outlet_Establishment_Year`, `Item_Outlet_Sales`  
- **Categorical:** `Item_Fat_Content`, `Item_Type`, `Outlet_Size`, `Outlet_Location_Type`, `Outlet_Type`  

---

## 🧹 Data Cleaning

### 1. Missing Values
- **Item_Weight (~17%)**
  - Missing values were **not random** (related to `Item_Type`)
  - Filled using **median per Item_Type**

- **Outlet_Size (~28%)**
  - Missing values were **not random** (related to `Outlet_Type`)
  - Filled using **mode per Outlet_Type**

---

### 2. Data Consistency
- Standardized `Item_Fat_Content` values:
  - `LF`, `low fat` → `Low Fat`
  - `reg` → `Regular`

- No duplicate records found

---

## 📊 Exploratory Data Analysis

### 🔹 Univariate Analysis
- `Item_Visibility` is **right-skewed**, with many small values and some high outliers  
- `Item_MRP` shows a **wide but balanced price distribution**  
- `Item_Outlet_Sales` is **right-skewed**, with few high-revenue items  
- `Outlet_Size`: Small outlets dominate (~56%)  
- `Outlet_Location_Type`: Tier 3 is most common (~39%)  
- `Outlet_Type`: Supermarket Type1 dominates (~65%)

---

### 🔹 Bivariate Analysis (vs Target)

#### Item Features
- `Item_Weight` → No correlation with sales  
- `Item_Fat_Content` → Similar average sales for Low Fat and Regular  
- `Item_Type` → Some types (Fruits & Vegetables, Snack Foods) perform better  
- `Item_Visibility` → Slight **negative correlation (-0.13)**  
- `Item_MRP` → Strong **positive correlation (0.57)**  

#### Outlet Features
- `Outlet_Size` → Medium stores perform best  
- `Outlet_Location_Type` → Tier 2 & 3 outperform Tier 1  
- `Outlet_Type` → Supermarket Type3 has highest sales  
- `Outlet_Establishment_Year` → No meaningful relationship with sales  

---

### 🔹 Multivariate Analysis
- Used **hue-based visualizations** to compare multiple categorical features  
- Explored interactions such as:
  - `Item_Type` × `Outlet_Type`
  - `Outlet_Size` × `Outlet_Location_Type`
- Confirmed that **outlet characteristics significantly impact sales**

---

## 📈 Key Insights

### 🧩 Product Insights
- Price (`Item_MRP`) is the **strongest driver of sales**  
- Product type affects revenue distribution  
- Fat content and weight have minimal impact  

### 🏪 Outlet Insights
- Medium-sized outlets provide the best balance → highest revenue  
- Smaller cities (Tier 2 & 3) generate more sales than expected  
- Store type strongly influences performance  

### 📉 Sales Behavior
- Sales are **highly skewed**  
- A small number of products generate **very high revenue**  
- Most products contribute moderate or low sales  

---

## ⚠️ Observations & Limitations
- Some features are **imbalanced** (e.g., Outlet_Type dominance)  
- Imputation introduced repeated values (expected behavior)  
- Weak correlations in some features indicate **non-linear or complex relationships**

---

## 🚀 Conclusion
- **Key drivers:** `Item_MRP`, `Outlet_Type`, `Outlet_Size`  
- **Less impactful features:** `Item_Weight`, `Outlet_Age`, `Item_Visibility`  
- Business strategies should focus on:
  - Pricing optimization  
  - Outlet-level decisions  
  - Promoting high-performing product categories  

---

## 📌 Next Steps
- Feature engineering (e.g., `Outlet_Age`)  
- Handle skewness (log transformation of target)  
- Build predictive models (Regression / ML)  
- Evaluate feature importance  

---

## 🛠️ Tech Stack
- Python 🐍  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  

---

## 📎 Author
**Maryam Skaik**  
Backend Developer | Data Science Enthusiast
