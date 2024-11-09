## Links and Resources
* packages: https://docs.getdbt.com/docs/build/packages
# packages hub: https://hub.getdbt.com/

## Project Code (committed changes)
>**packages.yml**
```yml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.0
```

## Project Code (uncommitted changes)
>**analyses/date_spine_demo.sql**
```sql
{{ dbt_utils.date_spine(
    datepart="day",
    start_date="cast('2024-01-01' as date)",
    end_date="cast('2024-01-06' as date)"
   )
}}
```
