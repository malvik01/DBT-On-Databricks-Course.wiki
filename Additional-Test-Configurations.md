## Links and Resources
* data test configurations: https://docs.getdbt.com/reference/data-test-configs

## Databricks SQL Code
>**orders_incremental ddl code**
```sql
select * from dbt_project_catalog.bronze.products_snapshot where id = 200;
```
## Project Code (committed changes)
>**snapshots/_snapshots.yml**
```yml
version: 2

snapshots:
 - name: products_snapshot
   columns:
    - name: id
      tests: 
       - unique:
          config:
           where: "dbt_valid_to is not null"
           severity: warn
```



## Project Code (uncommitted changes)
>**snapshots/_snapshots.yml**
```yml
version: 2

snapshots:
 - name: products_snapshot
   columns:
    - name: id
      tests: 
       - unique:
          config:
           where: "dbt_valid_to is not null"
      name: category
      tests: 
       - unique:
          config:
           warn_if: ">1"
           error_if: ">3"
           store_failures: true
```

