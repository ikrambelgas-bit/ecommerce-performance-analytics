# Data Preparation

## 1. Data Source

The project uses the Online Retail II dataset, which contains two Excel sheets:

- 2009–2010
- 2010–2011

I combined the two sheets to analyse the full dataset.

## 2. Data Cleaning

I checked the data for missing values and unusual records.

The main steps included:

- Checking missing customer IDs.
- Checking missing product descriptions.
- Reviewing unusual prices.
- Identifying negative quantities.
- Checking product codes and descriptions.

## 3. Product Classification

I created a column called `StockCodeType` to separate normal products from special codes.

- **Product:** Normal product codes.
- **Special:** Codes such as POST, DOT, M, S, D, GIFT and other special records.

This helped separate product sales from other records.

## 4. Transaction Classification

I created another column called `TransactionCategory` to classify the records.

- **Transaction:** Normal sales transactions.
- **Cancellation:** Invoices starting with C.
- **Other Adjustment:** Records with negative quantities that were not cancellations.

This classification helped analyse sales, cancellations, and adjustments separately.

## 5. Product Description Cleaning

Some products had missing or different descriptions.

I used the available product descriptions to clean the data:

- If a product had only one valid description, I used it to fill missing descriptions.
- If a product had multiple descriptions, I used the most frequent valid description.
- If no valid description was available, I left it blank.

## 6. Final Result

After these steps, the data was ready for the Power BI data model and report.

The cleaned data was used for sales, customer, product, geographical, and data quality analysis.

## Evidence

### Power Query – Data Preparation

![Power Query Cleaning](Evidence/Power_Query_Cleaning.png)

### Transaction Classification

![Transaction Classification](Evidence/Transaction_Classification.png)
