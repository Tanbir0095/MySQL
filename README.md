# MySQL VIEWS
### View 1: `sales_preinv_discount`

**Purpose:** This view combines sales transactions, product details, customer information, gross prices, fiscal year data, and pre-invoice discount percentages into a unified dataset.

**Tables Used:**
- `fact_sales_monthly`
- `dim_product`
- `dim_date`
- `fact_gross_price`
- `fact_pre_invoice_deductions`
- `dim_customer`

**Key Features & Benefits:**

- **Data Integration:** Combines six tables using SQL JOIN operations.
- **Query Simplification:** Reduces repetitive complex JOIN queries.
- **Business Context:** Provides product names, variants, customer markets, and fiscal year information.
- **Gross Sales Calculation:** Calculates total gross price by multiplying sold quantity by gross price per item.
- **Discount Analysis:** Includes pre-invoice discount percentages for further analysis.
- **Power BI Readiness:** Creates a structured dataset suitable for sales reporting and business intelligence dashboards.

**Business Value:** This view simplifies sales data analysis by bringing essential business information into a single dataset, making it easier to analyze gross sales and pre-invoice discounts across products, customers, markets, and fiscal years.
