## Links and Resources
* ephemeral: https://docs.getdbt.com/docs/build/materializations#ephemeral

## Databricks SQL Code
>**dropping the schemas**
```sql
drop schema dbt_project_catalog.bronze cascade;
drop schema dbt_project_catalog.silver cascade;
drop schema dbt_project_catalog.gold cascade;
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
  dbt_databricks_project:
    bronze:
      +materialized: table
      +schema: bronze
    silver:
      +materialized: ephemeral
      +schema: silver
    gold:
      +materialized: view
      +schema: gold

seeds:
  dbt_databricks_project:
    +schema: bronze
```

