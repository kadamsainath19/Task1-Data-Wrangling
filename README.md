# Task 1: Data Immersion & Wrangling

**Internship:** ApexPlanet Software Pvt. Ltd. | Data Analytics (60 Days)
**Author:** [Sainath Punjaram Kadam]

## Objective
To understand the sales dataset, find data quality problems, clean the data, and create an analysis-ready dataset.

## Dataset
- **File:** ApexPlanet_DataAnalytics_Dataset.xlsx
- **Size:** 1,000 rows and 12 columns
- **Content:** Sales orders with customer details (age, gender, city), product, category, quantity, price and total sales.
- **Period:** Jan 2025 to Jan 2026

## Data Issues Found
| Issue | Details |
|---|---|
| Missing values | Age: 20 missing, City: 13 missing |
| Duplicate Order_IDs | 8 Order_IDs appear more than once |
| Date format | Order_Date was stored as text |
| Outliers | [number] orders in Total_Sales are above the IQR upper limit |
| Unrealistic prices | Items like Rice and Book have prices up to ₹49,000 (data looks synthetic) |
| Customer ID conflict | 52 Customer_IDs are linked to more than one name |

## Cleaning Steps
1. Converted `Order_Date` to a proper date format.
2. Removed duplicate `Order_ID`s (kept the first record).
3. Filled missing `City` with "Unknown".
4. Filled missing `Age` with the median and added an `Age_Missing` flag column.
5. Removed extra spaces and standardized text case in text columns.
6. Flagged outliers using the IQR method (not deleted, because they are valid large orders).

## New Columns Created
| Column | Description |
|---|---|
| Order_Year, Order_Month, Order_Quarter | Taken from Order_Date |
| Age_Group | 18-25, 26-35, 36-50, 51-65 |
| Order_Size | Small, Medium, Large (based on Total_Sales) |
| Age_Missing | True if the original age was missing |
| Sales_Outlier | True if the order is an outlier |

## Project Structure
```
Task1-Data-Wrangling/
├── ApexPlanet_DataAnalytics_Dataset.xlsx   (raw dataset)
├── cleaned_sales_data.csv                  (cleaned dataset)
├── data_cleaning.ipynb                     (cleaning notebook)
├── data_dictionary.md                      (column descriptions)
└── README.md                               (project overview)
```

## How to Run
1. Install the libraries: `pip install pandas openpyxl`
2. Run the script: `python script/data_cleaning.py`
3. The cleaned file will be saved in the `data` folder.

## Tools Used
Python, Pandas, VS Code

## Result
The final dataset has [992] rows and [19] columns, with no missing values, no duplicate orders, and is ready for analysis.
