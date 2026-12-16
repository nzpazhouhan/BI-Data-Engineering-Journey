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


# Data Cleaning

## 1. Definition

Data Cleaning is the process of identifying and correcting inaccurate, incomplete, duplicate, or inconsistent data to improve data quality and reliability.

## 2. Main Techniques

### 2.1 Missing Value Handling

Identifying and managing missing or NULL values in a dataset.

**SQL Example:**
```sql
SELECT *
FROM Products_Raw
WHERE SalePrice IS NULL;
```

### 2.2 Duplicate Detection

Identifying records that contain identical values in selected columns.

**SQL Example:**
```sql
SELECT
    ProductName,
    SalePrice,
    SalesSystem,
    COUNT(*) AS DuplicateCount
FROM Products_Raw
GROUP BY ProductName, SalePrice, SalesSystem
HAVING COUNT(*) > 1;
```

### 2.3 Whitespace Removal

Removing unnecessary spaces from the beginning and end of text values.

**SQL Example:**
```sql
SELECT
    ProductID,
    TRIM(ProductName) AS CleanProductName
FROM Products_Raw;
```

### 2.4 Text Standardization

Converting inconsistent text formats into a consistent format.

For example, replacing Arabic characters with their Persian equivalents.

**SQL Example:**
```sql
SELECT
    REPLACE(
        REPLACE(TRIM(ProductName), N'ي', N'ی'),
        N'ك', N'ک'
    ) AS NormalizedName
FROM Products_Raw;
```

### 2.5 Data Type Correction

Converting columns or values into appropriate data types to ensure accurate calculations and comparisons.

**SQL Example:**
```sql
SELECT
    TRY_CONVERT(BIGINT, SalePrice) AS ConvertedPrice
FROM Price_Test;
```

### 2.6 Invalid Value Detection

Identifying values that violate predefined business rules or logical conditions.

**SQL Example:**
```sql
SELECT *
FROM Products_Raw
WHERE SalePrice IS NULL
   OR SalePrice <= 0
   OR ProductID <= 0
   OR TRIM(ProductName) = '';
```

## 3. Business Application

Data Cleaning is an essential step in data integration and business intelligence projects.

Before combining data from different sales systems, raw data must be checked, cleaned, and standardized.

Common examples include:

- Removing unnecessary spaces from product names.
- Standardizing Persian and Arabic characters.
- Detecting missing product codes.
- Identifying invalid prices.
- Detecting duplicate records.
- Correcting inconsistent data types.

## 4. Key Takeaway

Clean data is the foundation of reliable data integration, product matching, and business intelligence.
