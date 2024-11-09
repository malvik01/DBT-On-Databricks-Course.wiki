## Project Code (committed changes)
>**models/gold_daily_sales.sql**
```sql
SELECT
    o.order_date,
    p.product_name,
    p.category,
    p.vendor,
    u.city,
    u.state,
    u.sales_channel,
    sum(o.order_amount) as total_revenue
FROM
{{ ref('silver_orders') }} o 
LEFT JOIN {{ ref('silver_products') }} p 
ON o.product_id = p.id
LEFT JOIN {{ ref('silver_users') }} u 
ON o.user_id = u.id
group by all
```

>**models/gold_daily_avg_rating.sql**
```sql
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