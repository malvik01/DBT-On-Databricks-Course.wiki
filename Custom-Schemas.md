## Links and Resources
* custom schemas: https://docs.getdbt.com/docs/build/custom-schemas#how-does-dbt-generate-a-models-schema-name


## Project Code (committed changes)
>**dbt_project.yml**
```yml
name: 'dbt_databricks_project'
version: '1.0.0'
config-version: 2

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
```

>**macros/generate_custom_schema.sql**
```sql
{% macro generate_schema_name(custom_schema_name, node) -%}

    {%- set default_schema = target.schema -%}
    {%- if custom_schema_name is none -%}

        {{ default_schema }}

    {%- else -%}

        {{ custom_schema_name | trim }}

    {%- endif -%}

{%- endmacro %}
```

## Project Code (uncommitted changes)

>**models/gold/gold_properties.yml**
```yml
version: 2

models:
  - name: gold_avg_rating__daily
    config: 
      schema: gold
```

>**models/gold/gold_avg_rating__daily.yml**
```sql
{{
  config(
         schema = 'gold'
        )
}}

SELECT
    date(date_format(r.created_at, 'yyyy-MM-dd')) as review_date,
    r.product_id,
    p.product_name,
    avg(r.rating) as avg_rating
FROM {{ ref('bronze_reviews') }} r 
LEFT JOIN {{ ref('silver_products') }} p 
ON r.product_id = p.id
group by all
```

