## Links and Resources
* dbt databricks setup: https://docs.getdbt.com/docs/core/connect-data-platform/databricks-setup

## Project Code (committed changes)
>**profiles.yml**
```yml
dbt_core_databricks_demo:
  outputs:
    dev:
      catalog: dbt_project_catalog
      host: "insert your sql warehouse host"
      http_path: "insert your sql warehouse http_path"
      schema: default
      threads: 1
      token: "insert your token"
      type: databricks
  target: dev
```

>**dbt_project.yml**
```yml
name: 'dbt_core_databricks_demo'
version: '1.0.0'

# This setting configures which "profile" dbt uses for this project.
profile: 'dbt_core_databricks_demo'

model-paths: ["models"]
analysis-paths: ["analyses"]
test-paths: ["tests"]
seed-paths: ["seeds"]
macro-paths: ["macros"]
snapshot-paths: ["snapshots"]

clean-targets:        
  - "target"
  - "dbt_packages"

models:
  dbt_core_databricks_demo:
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
  dbt_core_databricks_demo:
    +schema: bronze
```