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
    prod:
      catalog: dbt_project_catalog_prod
      host: "insert your sql warehouse host"
      http_path: "insert your sql warehouse http_path"
      schema: default
      threads: 1
      token: "insert your token"
      type: databricks
  target: dev
```