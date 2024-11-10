## Links and Resources
* custom generic tests: https://docs.getdbt.com/best-practices/writing-custom-generic-tests

## Project Code (committed changes)
>**tests/generic/assert_non_negative.sql**
```sql
{% test assert_non_negative(model, column_name) %}

SELECT
*
FROM {{ model }}
WHERE {{ column_name }} <0

{% endtest %}
```

>**models/landing/landing_sources.yml**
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
