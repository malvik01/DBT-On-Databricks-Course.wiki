## Links and Resources
* target variables: https://docs.getdbt.com/reference/dbt-jinja-functions/target


## Project Code (committed changes)
>**models/sources/landing_sources.yml**
```yml

```version: 2

sources:
  - name: landing
    database: |
     {%- if target.name == "prod" -%} dbt_project_catalog_prod
     {%- else -%} dbt_project_catalog
     {%- endif -%}
    schema: landing  
    tables:
      - name: orders
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
          - name: quantity
            tests:
              - assert_non_negative
          - name: unit_price
            tests:
              - assert_non_negative
      - name: products
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
      - name: reviews
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
      - name: users
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn