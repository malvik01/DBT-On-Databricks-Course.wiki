## Links and Resources
* properties: https://docs.getdbt.com/reference/model-properties
* model configurations: https://docs.getdbt.com/reference/model-configs

## Project Code (committed changes)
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
  dbt_databricks_project: #updated
    +materialized: table #updated
```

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
  dbt_databricks_project: #updated
    +materialized: table #updated
    gold:
      +materialized: view
```

>**models/gold/properties.yml**
```yml
version: 2

models:
 - name: gold_sales__daily
   config: 
     materialized: table
```


>**models/gold/gold_sales__daily.sql**
```sql
{{
   config(
          materialized = 'view'
   )
}}

SELECT
    o.order_date,
    p.product_name,
    p.category,
    p.vendor,
    u.city,
    u.state,
    u.sales_channel,
    sum(o.order_amount) as total_revenue
FROM
{{ ref('silver_orders') }} o 
LEFT JOIN {{ ref('silver_products') }} p 
ON o.product_id = p.id
LEFT JOIN {{ ref('silver_users') }} u 
ON o.user_id = u.id
group by all
```