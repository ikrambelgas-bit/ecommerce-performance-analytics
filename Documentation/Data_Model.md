# Data Model

## Model Structure

I created a data model using one fact table and four dimension tables.

- **Fact Table:** Transactions
- **Dimension Tables:** DimDate, DimProduct, DimCustomer and DimCountry.

## Relationships

I connected the dimension tables to the Transactions table using the following fields:

- DimDate – InvoiceDate_Date
- DimProduct – StockCode
- DimCustomer – Customer ID
- DimCountry – Country

## Purpose

This model helps organise the data and analyse transactions from different perspectives, including dates, products, customers and countries.

## Evidence

### Power BI Data Model

![Power BI Data Model](Evidence/Data_Model.png)
