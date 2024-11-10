## Links and Resources
* jinja for loop variables: https://jinja.palletsprojects.com/en/stable/templates/#for

## Project Code (uncommitted changes)
>**dbt_project.yml**
```yml
name: 'dbt_databricks_project'
version: '1.0.0'
config-version: 2

profile: 'default'

model-paths: ["models"]
analysis-paths: ["analyses"]
test-paths: ["tests"]
seed-paths: ["seeds"]
macro-paths: ["macros"]
snapshot-paths: ["snapshots"]

target-path: "target"
clean-targets:   
  - "target"
  - "dbt_packages"

models:
  dbt_databricks_project:
    bronze:
      +materialized: table
      +schema: bronze
    silver:
      +materialized: table
      +schema: silver
    gold:
      +materialized: view
      +schema: gold

seeds:
  dbt_databricks_project:
    +schema: bronze
```
>**models/gold/properties.yml**
```yml
version: 2

models:
 - name: gold_sales__daily
   config:
    materialized: view
```
>**models/gold/gold_sales__daily.sql**
```sql
{{
   config(
          materialized = 'view'
         )
}}

SELECT
    date(date_format(r.created_at, 'yyyy-MM-dd')) as review_date,
    r.product_id,
    p.product_name,
    avg(r.rating) as avg_rating
FROM {{ ref('bronze_reviews') }} r 
LEFT JOIN {{ ref('silver_products') }} p 
ON r.product_id = p.id
group by all
```
