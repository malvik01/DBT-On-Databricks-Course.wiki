## Links and Resources
* properties: https://docs.getdbt.com/reference/model-properties
* model configurations: https://docs.getdbt.com/reference/model-configs

## Project Code (committed changes)
>**models/gold_daily_sales.sql**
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
>**models/gold_daily_sales.sql**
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
```