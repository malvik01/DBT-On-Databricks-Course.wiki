## Links and Resources
* unit tests: https://docs.getdbt.com/docs/build/unit-tests

## Project Code (uncommitted changes)
>**models/silver/_silver.yml**
```yml
version: 2

unit_tests:
  - name: test_order_amount_calc
    model: silver_orders
    given: 
      - input: ref('bronze_orders')
        format: csv
        rows: |
          id,quantity,unit_price
          1,10,100.00
          2,2,5.00
    expect:
      format: csv
      rows: |
        id,order_amount
        1,1000.00
        2,10.00
```
>**models/gold/_gold.yml**
```yml
version: 2

unit_tests:
  - name: test_gold_avg_rating
    model: gold_avg_rating__daily
    given:
      - input: ref('bronze_reviews')
        format: csv
        rows: |
          id,created_at,product_id,rating
          1,2018-01-04T00:57:04.845+00:00,1,5
          2,2018-01-04T00:00:00.140+00:00,1,4
          3,2020-01-04T00:00:10.040+00:00,2,3
      - input: ref('silver_products')
        format: csv
        rows: |
          id,product_name
          1,'product1'
          2,'product2'
    expect:
      format: csv
      rows: |
        review_date,product_id,avg_rating
        2018-01-04,1,4.5
        2020-01-04,2,3
```