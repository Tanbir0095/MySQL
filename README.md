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


### View 2: `net_invoice_sales`

**Purpose:** This view calculates net invoice sales by applying pre-invoice discounts to the total gross sales.

**Source View:** `sales_preinv_discount`

**Key Features & Benefits:**

- **Net Sales Calculation:** Calculates net invoice sales after deducting pre-invoice discounts.
- **Discount Impact Analysis:** Helps evaluate the impact of discounts on gross sales.
- **Query Simplification:** Reuses the previously created `sales_preinv_discount` view instead of repeating complex JOIN operations.
- **Data Consistency:** Centralizes the net invoice sales calculation.
- **Business Intelligence:** Provides prepared data for revenue analysis and Power BI dashboards.
- **Reusability:** Makes net invoice sales data easily accessible for further SQL analysis.

**Business Value:** This view helps analyze revenue after pre-invoice discounts, allowing businesses to understand discount impacts and evaluate sales performance across products, customers, markets, and fiscal years.


### View 3: `net_sales`

**Purpose:** This view calculates final net sales after deducting post-invoice discounts and other deductions from net invoice sales.

**Source Views and Tables:**
- `net_invoice_sales`
- `fact_post_invoice_deductions`

**Key Features & Benefits:**

- **Final Net Sales Calculation:** Calculates sales revenue after applying pre-invoice and post-invoice deductions.
- **Discount Analysis:** Evaluates the impact of post-invoice discounts and other deductions on revenue.
- **Data Integration:** Combines invoice sales information with post-invoice deduction data.
- **Query Simplification:** Reuses the previously created `net_invoice_sales` view.
- **Business Performance Analysis:** Supports revenue analysis across products, customers, markets, and fiscal years.
- **Power BI Readiness:** Provides structured sales data for business intelligence dashboards.

**Business Value:** This view provides a more comprehensive picture of sales revenue by accounting for both pre-invoice and post-invoice deductions. It helps businesses analyze their net sales performance and understand the impact of different deductions on revenue.
