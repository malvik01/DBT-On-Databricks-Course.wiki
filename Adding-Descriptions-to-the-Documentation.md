## Links and Resources
* description: https://docs.getdbt.com/reference/resource-properties/description

## Project Code (committed changes)
>**models/sources/landing_sources.yml**
```yml
version: 2

sources:
  - name: landing
    database: "{{ env_var('DBT_CATALOG') }}"
    schema: landing  
    description: >
          The 'landing' schema represents a collection of tables that store data related to orders, products, reviews, and users.

          It is primarily used for file uploads and serves as a central repository for managing and analyzing customer and product data.
    tables:
      - name: orders
        description: '{{doc("orders")}}'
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
        description: '{{doc("products")}}'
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
        description: '{{doc("reviews")}}'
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
        description: '{{doc("users")}}'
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

>**models/sources/_sources.md**
```md
{% docs orders %}

| Column       | Description              |
|--------------|--------------------------|
| id           | Primary Key              |
| created_at   | Record creation time     |
| user_id      | Foreign Key to Users     |
| product_id   | Foreign Key to Products  |
| quantity     | Number of items          |
| unit_price   | Price per unit           |

{% enddocs %}

{% docs products %}

| Column       | Description              |
|--------------|--------------------------|
| id           | Primary Key              |
| created_at   | Record creation time     |
| title        | Product title            |
| category     | Product category         |
| ean          | European Article Number (EAN) |
| vendor       | Product vendor           |
| price        | Product price            |

{% enddocs %}

{% docs users %}

| Column       | Description                  |
|--------------|------------------------------|
| id           | Primary Key                  |
| created_at   | Record creation time         |
| name         | Full name of the individual  |
| email        | Email address                |
| city         | City of residence            |
| state        | State of residence           |
| zip          | ZIP or postal code           |
| birth_date   | Date of birth                |
| source       | Source of data collection    |

{% enddocs %}

{% docs reviews %}

| Column       | Description                  |
|--------------|------------------------------|
| id           | Primary Key                  |
| created_at   | Record creation time         |
| reviewer     | Reviewer name or ID          |
| product_id   | Foreign Key to Products      |
| rating       | Rating given by the reviewer |
| body         | Text of the review           |

{% enddocs %}
```