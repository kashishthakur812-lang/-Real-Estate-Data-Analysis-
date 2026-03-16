# 🏠 Real Estate Data Analysis — India Property Market
**Tools:** Python · Pandas · Data Cleaning  
**Dataset:** 14,528 Indian Property Listings (Chennai, Delhi & more)

## 📌 Problem Statement
Real estate datasets are often messy — prices stored as text with symbols 
(₹, Cr, L), inconsistent category labels, and mixed data types that make 
analysis impossible. This project focuses on cleaning and transforming raw 
property data into a structured, analysis-ready format using Python and Pandas.

## 🔍 What Was Done

### 1. Data Exploration
- Loaded 14,528 property listings with 9 columns:
  Name, Property Title, Price, Location, Total Area, 
  Price per SQFT, Description, Baths, Balcony
- Explored value distributions using `.value_counts()` and `.nunique()`

### 2. Data Transformation using `.map()`
- Mapped Balcony column: `Yes → Y`, `No → N`
- Mapped Baths column: numeric values (1–6) → 
  descriptive labels (Single bath, Double bath, 3 bath etc.)

### 3. Data Cleaning using `.str.replace()`
- Removed currency symbols and units from Price column 
  (₹, Cr, L, k) using regex
- Stripped all non-numeric characters to extract clean numeric values

### 4. Data Type Conversion
- Converted Price column from `object` → `float64` using `.astype()`
- Verified all data types using `.info()`

## 📊 Key Findings
- **8,580** properties have a balcony vs **5,948** without
- Most common bath count is **3 baths** (7,523 properties)
- Price column had mixed formats (Cr, L, k) — 
  successfully standardised to numeric float
- Dataset covers major Indian cities including Chennai and New Delhi

## 🛠 Skills Demonstrated
- Data Cleaning & Preparation
- String Operations with Regex (`.str.replace()`)
- Value Mapping & Transformation (`.map()`, `.apply()`)
- Data Type Conversion (`.astype()`)
- Exploratory Data Analysis (EDA)

## 📁 Files
- `Real_Estate_Analysis.ipynb` — Full Python cleaning notebook

