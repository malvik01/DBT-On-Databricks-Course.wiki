## Links and Resources
* seeds: https://docs.getdbt.com/docs/build/seeds
* seed configurations: https://docs.getdbt.com/reference/seed-configs

## Project Code (committed changes)
>**seeds/product_categories.csv**
```csv
category_id,category_name,description,typical_usage
1,Gadget,Small and handy devices,Personal devices
2,Gizmo,Novel and creative tools,Home automation
3,Doohickey,Simple mechanical tools,DIY tasks
4,Widget,Specialized equipment,Professional use
```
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
      +materialized: table
      +schema: gold

seeds:
  dbt_databricks_project:
    +schema: bronze
```