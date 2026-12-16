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

```
