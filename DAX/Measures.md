# DAX Measures

This file contains some of the main DAX measures used in the Power BI report.

I used these measures to calculate sales, customer activity, product performance, and data quality indicators.

## 1. Sales & Revenue

### Revenue
Calculates the total sales value using quantity multiplied by unit price. It includes regular product transactions only.

```dax
Revenue =
CALCULATE(
    SUMX(
        Transactions,
        Transactions[Quantity] * Transactions[Price]
    ),
    Transactions[TransactionCategory] = "Transaction",
    Transactions[StockCodeType] = "Product"
)
```

### Product Net Revenue
Calculates revenue after subtracting the value of cancelled products.

```dax
Product Net Revenue =
[Revenue] - [Product Cancelled Value]
```

### Product Cancelled Value
Calculates the total value of cancelled products.

```dax
Product Cancelled Value =
CALCULATE(
    SUMX(
        Transactions,
        ABS(Transactions[Quantity] * Transactions[Price])
    ),
    Transactions[TransactionCategory] = "Cancellation",
    Transactions[StockCodeType] = "Product"
)
```

### Product Orders
Counts the number of regular product invoices.

```dax
Product Orders =
CALCULATE(
    DISTINCTCOUNT(Transactions[Invoice]),
    Transactions[TransactionCategory] = "Transaction",
    Transactions[StockCodeType] = "Product"
)
```

### Average Order Value (AOV)
Calculates the average revenue per product invoice.

```dax
AOV =
DIVIDE(
    [Revenue],
    CALCULATE(
        DISTINCTCOUNT(Transactions[Invoice]),
        Transactions[TransactionCategory] = "Transaction",
        Transactions[StockCodeType] = "Product"
    )
)
```

## 2. Customer Analysis

### Customer ID Count
Counts unique customers, excluding blank customer IDs.

```dax
Customer ID Count =
CALCULATE(
    DISTINCTCOUNT(Transactions[Customer ID]),
    REMOVEFILTERS(Transactions),
    Transactions[Customer ID] <> BLANK()
)
```

### Repeat Customers
Counts customers with more than one invoice.

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Transactions[Customer ID]),
        CALCULATE(DISTINCTCOUNT(Transactions[Invoice])) > 1
    )
)
```

### Repeat Customer Rate
Calculates the percentage of repeat customers.

```dax
Repeat Customer Rate =
DIVIDE(
    [Repeat Customers],
    [Customer ID Count]
)
```

### One-Time Customers
Counts customers who have only one invoice.

```dax
One-Time Customers =
[Customer ID Count] - [Repeat Customers]
```

### Average Revenue per Customer
Calculates the average revenue per customer.

```dax
Average Revenue per Customer =
DIVIDE(
    [Revenue],
    CALCULATE(
        DISTINCTCOUNT(Transactions[Customer ID]),
        Transactions[Customer ID] <> BLANK(),
        Transactions[TransactionCategory] = "Transaction",
        Transactions[StockCodeType] = "Product"
    )
)
```

## 3. Product & Price Analysis

### Product StockCode Count
Counts unique product codes.

```dax
Product StockCode Count =
CALCULATE(
    DISTINCTCOUNT(Transactions[StockCode]),
    Transactions[StockCodeType] = "Product"
)
```

### Price Outlier Count
Counts product transaction lines with a price above the upper price limit.

```dax
Price Outlier Count =
VAR UpperLimit = [Overall Upper Bound Price]
RETURN
CALCULATE(
    COUNTROWS(Transactions),
    Transactions[StockCodeType] = "Product",
    Transactions[TransactionCategory] = "Transaction",
    Transactions[Price] > UpperLimit
)
```

### Overall Upper Bound Price
Calculates the upper price limit using the IQR method.

```dax
Overall Upper Bound Price =
VAR Q1 =
    CALCULATE(
        PERCENTILE.INC(Transactions[Price], 0.25),
        REMOVEFILTERS(DimProduct),
        Transactions[StockCodeType] = "Product",
        Transactions[TransactionCategory] = "Transaction"
    )
VAR Q3 =
    CALCULATE(
        PERCENTILE.INC(Transactions[Price], 0.75),
        REMOVEFILTERS(DimProduct),
        Transactions[StockCodeType] = "Product",
        Transactions[TransactionCategory] = "Transaction"
    )
RETURN
    Q3 + 1.5 * (Q3 - Q1)
```

## 4. Data Quality

### Other Adjustment Rows
Counts records classified as other adjustments.

```dax
Other Adjustment Rows =
CALCULATE(
    COUNTROWS(Transactions),
    Transactions[TransactionCategory] = "Other Adjustment"
)
```

### Count Blank Customer
Counts adjustment records with missing customer IDs.

```dax
Count Blank Customer =
CALCULATE(
    COUNTBLANK(Transactions[Customer ID]),
    Transactions[StockCodeType] = "Product",
    Transactions[TransactionCategory] = "Other Adjustment"
)
```

### Count Blank Desc
Counts adjustment records with missing product descriptions.

```dax
Count Blank Desc =
CALCULATE(
    COUNTBLANK(Transactions[Description]),
    Transactions[StockCodeType] = "Product",
    Transactions[TransactionCategory] = "Other Adjustment"
)
```
