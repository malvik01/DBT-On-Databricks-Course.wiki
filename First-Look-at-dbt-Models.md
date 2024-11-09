## Links and Resources
* dbt compile command: https://docs.getdbt.com/reference/commands/compile
* dbt run command: https://docs.getdbt.com/reference/commands/run
* dbt materializations: https://docs.getdbt.com/docs/build/materializations
* configuring models: https://docs.getdbt.com/docs/configuring-models


## Project Code (committed changes)

>**models/bronze_orders.sql**
```sql
SELECT
* 
FROM dbt_project_catalog.landing.orders
```

>**dbt_project.yml**
```yml
name: 'dbt_databricks_project' #updated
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
  +materialized: table #updated

```
