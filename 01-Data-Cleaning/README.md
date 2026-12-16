# Data Cleaning

## Definition
Data Cleaning is the process of identifying and correcting inaccurate, incomplete, duplicate, or inconsistent data.

## Main Techniques

| Technique | Description |
|---|---|
| Missing Value Handling | Managing empty or NULL values |
| Duplicate Removal | Identifying duplicate records |
| Data Type Correction | Correcting incorrect data types |
| Invalid Value Detection | Finding invalid values |
| Whitespace Removal | Removing unnecessary spaces |
| Text Standardization | Making text formats consistent |

## Business Application

Data Cleaning is an essential step in product data integration. Before matching products from different sales systems, raw data must be checked and cleaned.

## Practical Examples

- Removing extra spaces from product names
- Standardizing Persian and Arabic characters
- Detecting missing product codes
- Checking invalid prices
- Identifying duplicate records

## Key Takeaway

Clean data is the foundation of reliable data integration and product matching.


Data Cleaning
1. Definition

Data Cleaning is the process of identifying and correcting inaccurate, incomplete, duplicate, or inconsistent data.

هدف: آماده‌سازی داده‌ها برای تحلیل دقیق و قابل اعتماد.

2. Main Techniques

2.1 Missing Value Handling

شناسایی و مدیریت مقادیر خالی (NULL).

SQL Example:

SELECT *
FROM Products_Raw
WHERE SalePrice IS NULL;

2.2 Duplicate Removal

شناسایی رکوردهای تکراری.

SQL Example:

SELECT ProductName, SalePrice, SalesSystem, COUNT(*) AS DuplicateCount
FROM Products_Raw
GROUP BY ProductName, SalePrice, SalesSystem
HAVING COUNT(*) > 1;

2.3 Whitespace Removal

حذف فاصله‌های اضافی ابتدا و انتهای متن.

SQL Example:

SELECT TRIM(ProductName) AS CleanProductName
FROM Products_Raw;

2.4 Text Standardization

یکسان‌سازی شکل نوشتاری متن‌ها؛ مثلاً تبدیل حروف عربی به فارسی.

SQL Example:

SELECT REPLACE(
           REPLACE(TRIM(ProductName), N'ي', N'ی'),
           N'ك', N'ک'
       ) AS NormalizedName
FROM Products_Raw;

2.5 Data Type Correction

اصلاح نوع داده و تبدیل مقادیر به نوع مناسب.

SQL Example:

SELECT TRY_CONVERT(BIGINT, SalePrice) AS ConvertedPrice
FROM Price_Test;

2.6 Invalid Value Detection

شناسایی مقادیر نامعتبر بر اساس قوانین کسب‌وکار.

SQL Example:

SELECT *
FROM Products_Raw
WHERE SalePrice IS NULL
   OR SalePrice <= 0
   OR ProductID <= 0
   OR TRIM(ProductName) = '';

3. Business Application

Data Cleaning is an essential step in product data integration.

Before matching products from different sales systems, raw data must be checked and standardized.

Examples:

Removing unnecessary spaces from product names

Standardizing Persian and Arabic characters

Detecting missing product codes

Checking invalid prices

Identifying duplicate records

4. Key Takeaway

Clean data is the foundation of reliable data integration, product matching, and business intelligence.
