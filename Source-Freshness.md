## Links and Resources
* source freshness: https://docs.getdbt.com/reference/resource-properties/freshness


## Project Code (uncommited changes)
>**models/landing_sources.yml**
```yml
version: 2

sources:
  - name: landing
    database: dbt_project_catalog  
    schema: landing  
    tables:
      - name: orders
        freshness:
          warn_after:
            count: 365
            period: day
          error_after:
            count: 1460
            period: day
          loaded_at_field: created_at
      - name: products
      - name: reviews
      - name: users
```
