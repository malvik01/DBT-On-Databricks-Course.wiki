## Links and Resources
* dbt_expectations: https://hub.getdbt.com/calogica/dbt_expectations/latest/

## Project Code (uncommitted changes)
>**packages.yml**
```yml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.0
  - package: calogica/dbt_expectations
    version: 0.10.4
```
>**models/gold/_gold.yml**
```yml
version: 2
models:
  - name: gold_sales__daily
    tests:
      - dbt_expectations.expect_table_columns_to_match_set:
          column_list: ["order_date", "product_name", "category", "vendor", "city", "state", "sales_channel", "total_revenue"]
```