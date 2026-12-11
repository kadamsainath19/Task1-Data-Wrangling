# Data Dictionary

| Column | Type | Meaning | Business use |
|---|---|---|---|
| Order_ID | Text | Unique order number | Identify orders, find duplicates |
| Order_Date | Date | Date of purchase | Trend and seasonality |
| Customer_ID | Text | Unique customer code | Repeat customers, retention |
| Customer_Name | Text | Name of the customer | Customer identification |
| Age | Number | Age of the customer | Segmentation |
| Gender | Text | Male or Female | Segmentation |
| City | Text | Customer location | Regional sales |
| Product | Text | Item sold | Best sellers |
| Category | Text | Product group | Category performance |
| Quantity | Integer | Units bought | Volume |
| Unit_Price | Decimal | Price per unit (₹) | Pricing analysis |
| Total_Sales | Decimal | Quantity × Unit_Price (₹) | Revenue |

## Columns added during cleaning
| Column | Meaning |
|---|---|
| Age_Missing | True if the original age was missing |
| Sales_Outlier | True if the order is an outlier (IQR method) |
| Order_Year / Order_Month / Order_Quarter | Taken from Order_Date |
| Age_Group | 18-25, 26-35, 36-50, 51-65 |
| Order_Size | Small, Medium or Large order |
