# 🗃️ Looker — Dataset Reference

All examples use BigQuery-compatible schemas from the Google Cloud public dataset ecosystem, extended for portfolio use.

---

## ecommerce_schema

Based on the `bigquery-public-data.thelook_ecommerce` public dataset.

### orders
| Column | Type | Description |
|---|---|---|
| order_id | INTEGER | Unique order identifier |
| user_id | INTEGER | Customer identifier |
| status | STRING | Order status: complete, processing, cancelled, returned |
| gender | STRING | Customer gender |
| created_at | TIMESTAMP | Order creation timestamp |
| returned_at | TIMESTAMP | Return timestamp (null if not returned) |
| shipped_at | TIMESTAMP | Shipment timestamp |
| delivered_at | TIMESTAMP | Delivery timestamp |
| num_of_item | INTEGER | Number of items in order |

### order_items
| Column | Type | Description |
|---|---|---|
| id | INTEGER | Item-level primary key |
| order_id | INTEGER | Parent order |
| user_id | INTEGER | Customer |
| product_id | INTEGER | Product |
| inventory_item_id | INTEGER | Specific inventory unit |
| status | STRING | Item status |
| created_at | TIMESTAMP | Item created |
| shipped_at | TIMESTAMP | Item shipped |
| delivered_at | TIMESTAMP | Item delivered |
| returned_at | TIMESTAMP | Item returned |
| sale_price | FLOAT | Sale price (USD) |

### users
| Column | Type | Description |
|---|---|---|
| id | INTEGER | User primary key |
| first_name | STRING | First name |
| last_name | STRING | Last name |
| email | STRING | Email address (PII) |
| age | INTEGER | Customer age |
| gender | STRING | Gender |
| state | STRING | US state |
| city | STRING | City |
| zip | STRING | ZIP code |
| country | STRING | Country |
| latitude | FLOAT | Geolocation |
| longitude | FLOAT | Geolocation |
| traffic_source | STRING | Acquisition channel |
| created_at | TIMESTAMP | Account created |

### products
| Column | Type | Description |
|---|---|---|
| id | INTEGER | Product primary key |
| cost | FLOAT | Product cost (USD) |
| category | STRING | Product category |
| name | STRING | Product name |
| brand | STRING | Brand name |
| retail_price | FLOAT | Retail list price |
| department | STRING | Men/Women/Kids |
| sku | STRING | Stock keeping unit |
| distribution_center_id | INTEGER | Fulfilment centre |

---

## saas_schema

Custom schema for SaaS business metrics.

### subscriptions
| Column | Type | Description |
|---|---|---|
| subscription_id | STRING | Unique subscription |
| customer_id | STRING | Account identifier |
| plan_name | STRING | Product plan |
| plan_tier | STRING | Starter/Growth/Enterprise |
| mrr | FLOAT | Monthly recurring revenue |
| arr | FLOAT | Annual recurring revenue |
| started_at | TIMESTAMP | Subscription start |
| ended_at | TIMESTAMP | Subscription end (null = active) |
| churn_reason | STRING | Why customer churned |
| is_trial | BOOLEAN | Trial subscription flag |
| seats | INTEGER | Number of licensed seats |
| contract_type | STRING | Monthly/Annual/Multi-year |

### usage_events
| Column | Type | Description |
|---|---|---|
| event_id | STRING | Event identifier |
| customer_id | STRING | Account |
| user_id | STRING | Individual user |
| event_type | STRING | login, feature_used, export, api_call |
| feature_name | STRING | Feature accessed |
| event_at | TIMESTAMP | Event timestamp |
| session_id | STRING | Session grouping |

---

## marketing_schema

### campaigns
| Column | Type | Description |
|---|---|---|
| campaign_id | STRING | Campaign identifier |
| campaign_name | STRING | Campaign name |
| channel | STRING | Paid Search, Organic, Social, Email, Display |
| campaign_type | STRING | Brand, Non-Brand, Retargeting |
| start_date | DATE | Campaign start |
| end_date | DATE | Campaign end |
| budget_usd | FLOAT | Allocated budget |
| spend_usd | FLOAT | Actual spend |
| impressions | INTEGER | Ad impressions |
| clicks | INTEGER | Clicks |
| conversions | INTEGER | Conversion events |
| conversion_revenue_usd | FLOAT | Revenue attributed to campaign |
| target_audience | STRING | Audience segment |
| creative_type | STRING | Image, Video, Text |
