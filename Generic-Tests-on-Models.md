## Links and Resources
* data tests: https://docs.getdbt.com/docs/build/data-tests#generic-data-tests


## Project Code (uncommitted changes)
>**models/bronze/properties.yml**
```yml
version: 2

models:
 - name: bronze_products
   columns:
    - name: category
      tests: 
       - accepted_values:
          ["Doohickey", "Widget", "Gizmo", "Gadget"]
    - name: id
      tests: 
       - relationships:
          field: product_id
          to: ref('bronze_orders')
```