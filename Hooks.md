## Links and Resources
* hooks: https://docs.getdbt.com/docs/build/hooks-operations
* print function: https://docs.getdbt.com/reference/dbt-jinja-functions/print

## Project Code (uncommitted changes)
>**models/bronze/bronze_orders.sql**
```sql
{{
  config(
          pre_hook = "{{ print('started the run on (config): ' ~ target.database) }}",
          post_hook = "{{ print('finished the run on (config): ' ~ target.database) }}"
         )
}}
SELECT
*
FROM 
{{ source('landing', 'orders') }}
```
>**dbt_project.yml**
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

on-run-start:
 - "{{ print('started the run on: ' ~ target.database) }}"
on-run-end:
 - "{{ print('finished the run on: ' ~ target.database) }}"

models:
  dbt_databricks_project:
    pre-hook:
     - "{{ print( 'started building: ' ~ this }}"
    post-hook:
     - "{{ print( 'finished building: ' ~ this }}"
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