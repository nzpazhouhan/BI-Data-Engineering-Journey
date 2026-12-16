# Data Profiling & Data Cleaning

# Part 1: Data Profiling & Data Quality

## 1. Data Profiling Definition

Data Profiling is the process of examining and analyzing data to understand its structure, content, quality, and potential issues before performing data transformations or cleaning operations.

**Key Difference:**
- Data Profiling identifies and measures data quality issues.
- Data Cleaning fixes or handles those issues.

## 2. Data Quality Dimensions

### 2.1 Completeness
Measures whether all required data values are present.

Example: A product record with a NULL SalePrice.

### 2.2 Uniqueness
Measures whether records are free from unintended duplicates.

Example: Identical sales records appearing multiple times.

### 2.3 Validity
Checks whether values follow predefined business rules and logical constraints.

Example: A product with a negative sale price.

### 2.4 Consistency
Checks whether the same information is represented consistently across different systems.

Example: The same product having different names in System_A and System_B.

### 2.5 Accuracy
Measures whether data correctly represents real-world information.

Example: A product price in the database differs from its actual price.

## 3. SQL Techniques for Data Profiling

### 3.1 Row Count

Counts the total number of records in a table.

```sql
SELECT COUNT(*) AS TotalRecords
FROM Products_Raw;
```

### 3.2 Non-NULL Count

Counts the number of non-NULL values in a specific column.

```sql
SELECT COUNT(SalePrice) AS NonNullPrices
FROM Products_Raw;
```

### 3.3 NULL Count

Calculates the number of missing values.

```sql
SELECT
    COUNT(*) - COUNT(SalePrice) AS NullPriceCount
FROM Products_Raw;
```

### 3.4 Invalid Value Count

Counts values that violate predefined conditions, such as zero or negative prices.

```sql
SELECT COUNT(*) AS InvalidPriceCount
FROM Products_Raw
WHERE SalePrice <= 0;
```

### 3.5 Distinct Count

Counts the number of unique values in a column.

```sql
SELECT COUNT(DISTINCT ProductName) AS UniqueProducts
FROM Products_Raw;
```

### 3.6 Data Distribution

Groups records by a specific column to analyze their distribution.

```sql
SELECT
    SalesSystem,
    COUNT(*) AS RecordCount
FROM Products_Raw
GROUP BY SalesSystem;
```

### 3.7 Schema & Data Type Profiling

Examines column names, data types, and NULL settings.

```sql
SELECT
    COLUMN_NAME,
    DATA_TYPE,
    IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Products_Raw';
```

## 4. Key Takeaway

Data Profiling helps identify data quality issues before cleaning, transformation, and integration.

It provides a clear understanding of the dataset and helps determine which cleaning operations are necessary.

---

# Part 2: Data Cleaning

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
