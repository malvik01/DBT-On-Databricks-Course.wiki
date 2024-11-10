## Project Code (committed changes)
>**packages.yml**
```yml
name: 'dbt_databricks_project'
version: '1.0.0'
config-version: 2

model-paths: ["models"]
analysis-paths: ["analyses"]
test-paths: ["tests"]
seed-paths: ["seeds"]
macro-paths: ["macros"]
snapshot-paths: ["snapshots"]

target-path: "target"  # directory which will store compiled SQL files
clean-targets:         # directories to be removed by `dbt clean`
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

>**models/bronze/bronze_orders.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'orders') }}
```