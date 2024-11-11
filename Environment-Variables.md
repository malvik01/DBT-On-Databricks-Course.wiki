## Links and Resources
* environment variables: https://docs.getdbt.com/docs/build/environment-variables


## Project Code (committed changes)
>**models/sources/landing_sources.yml**
```sql
version: 2

sources:
  - name: landing
    database: "{{ env_var('DBT_CATALOG') }}"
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
```