# 📋 Looker LookML Templates

Production-ready LookML view and explore templates. Copy, adapt to your schema, and extend.

---

## Template 1 — SaaS Metrics (MRR, Churn, LTV)

```lookml
# views/subscriptions.view.lkml

view: subscriptions {
  sql_table_name: `project.dataset.subscriptions` ;;

  dimension: subscription_id {
    type: string
    primary_key: yes
    sql: ${TABLE}.subscription_id ;;
  }

  dimension: customer_id {
    type: string
    sql: ${TABLE}.customer_id ;;
  }

  dimension_group: started {
    type: time
    timeframes: [raw, date, week, month, quarter, year]
    sql: ${TABLE}.started_at ;;
  }

  dimension_group: ended {
    type: time
    timeframes: [raw, date, week, month, quarter, year]
    sql: ${TABLE}.ended_at ;;
  }

  dimension: plan_name {
    type: string
    sql: ${TABLE}.plan_name ;;
  }

  dimension: mrr {
    type: number
    sql: ${TABLE}.mrr ;;
    value_format_name: usd
  }

  dimension: is_churned {
    type: yesno
    sql: ${TABLE}.ended_at IS NOT NULL AND ${TABLE}.ended_at <= CURRENT_TIMESTAMP() ;;
  }

  dimension: subscription_status {
    type: string
    sql:
      CASE
        WHEN ${TABLE}.ended_at IS NULL THEN 'Active'
        WHEN ${TABLE}.ended_at > CURRENT_TIMESTAMP() THEN 'Scheduled Cancel'
        ELSE 'Churned'
      END
    ;;
  }

  dimension: contract_months {
    type: number
    sql: DATE_DIFF(
           COALESCE(DATE(${TABLE}.ended_at), CURRENT_DATE()),
           DATE(${TABLE}.started_at), MONTH) ;;
  }

  # ── Measures ──────────────────────────────────────────────

  measure: active_subscriptions {
    type: count
    filters: [subscription_status: "Active"]
    label: "Active Subscriptions"
  }

  measure: total_mrr {
    type: sum
    sql: ${mrr} ;;
    filters: [subscription_status: "Active"]
    value_format_name: usd
    label: "Total MRR"
    drill_fields: [customer_id, plan_name, mrr, started_date]
  }

  measure: churned_mrr {
    type: sum
    sql: ${mrr} ;;
    filters: [is_churned: "yes"]
    value_format_name: usd
    label: "Churned MRR"
  }

  measure: churn_rate {
    type: number
    sql: ${churned_mrr} / NULLIF(${total_mrr} + ${churned_mrr}, 0) ;;
    value_format_name: percent_2
    label: "Churn Rate"
  }

  measure: arpu {
    type: number
    sql: ${total_mrr} / NULLIF(${active_subscriptions}, 0) ;;
    value_format_name: usd
    label: "ARPU (Average Revenue Per User)"
  }

  measure: average_contract_length {
    type: average
    sql: ${contract_months} ;;
    value_format_name: decimal_1
    label: "Avg Contract Length (Months)"
  }

  measure: ltv_estimate {
    type: number
    sql: ${arpu} / NULLIF(${churn_rate}, 0) ;;
    value_format_name: usd
    label: "Estimated LTV"
    description: "ARPU / Churn Rate — simplified LTV estimate"
  }
}
```

---

## Template 2 — Ecommerce Orders & Items

```lookml
# views/order_items.view.lkml

view: order_items {
  sql_table_name: `project.dataset.order_items` ;;

  dimension: id {
    type: number
    primary_key: yes
    sql: ${TABLE}.id ;;
    hidden: yes
  }

  dimension: order_id {
    type: number
    sql: ${TABLE}.order_id ;;
  }

  dimension: product_id {
    type: number
    sql: ${TABLE}.product_id ;;
    hidden: yes
  }

  dimension: user_id {
    type: number
    sql: ${TABLE}.user_id ;;
    hidden: yes
  }

  dimension: status {
    type: string
    sql: ${TABLE}.status ;;
  }

  dimension: sale_price {
    type: number
    sql: ${TABLE}.sale_price ;;
    value_format_name: usd
  }

  dimension_group: created {
    type: time
    timeframes: [raw, date, week, month, quarter, year]
    sql: ${TABLE}.created_at ;;
  }

  dimension_group: returned {
    type: time
    timeframes: [raw, date, week, month]
    sql: ${TABLE}.returned_at ;;
  }

  dimension: is_returned {
    type: yesno
    sql: ${TABLE}.returned_at IS NOT NULL ;;
  }

  # ── Measures ──────────────────────────────────────────────

  measure: count {
    type: count
    label: "Number of Items"
    drill_fields: [id, order_id, status, sale_price, created_date]
  }

  measure: order_count {
    type: count_distinct
    sql: ${order_id} ;;
    label: "Number of Orders"
  }

  measure: total_revenue {
    type: sum
    sql: ${sale_price} ;;
    filters: [is_returned: "no"]
    value_format_name: usd
    label: "Total Revenue (excl. returns)"
    drill_fields: [order_id, created_date, users.full_name, products.name, sale_price]
  }

  measure: gross_revenue {
    type: sum
    sql: ${sale_price} ;;
    value_format_name: usd
    label: "Gross Revenue (incl. returns)"
  }

  measure: average_sale_price {
    type: average
    sql: ${sale_price} ;;
    value_format_name: usd
    label: "Average Item Price"
  }

  measure: return_rate {
    type: number
    sql: 1.0 * COUNTIF(${is_returned}) / NULLIF(${count}, 0) ;;
    value_format_name: percent_2
    label: "Return Rate"
  }

  measure: revenue_per_order {
    type: number
    sql: ${total_revenue} / NULLIF(${order_count}, 0) ;;
    value_format_name: usd
    label: "Revenue per Order (AOV)"
  }
}
```

---

## Template 3 — Marketing Campaign Performance

```lookml
# views/campaigns.view.lkml

view: campaigns {
  sql_table_name: `project.dataset.campaigns` ;;

  dimension: campaign_id {
    type: string
    primary_key: yes
    sql: ${TABLE}.campaign_id ;;
  }

  dimension: campaign_name {
    type: string
    sql: ${TABLE}.campaign_name ;;
  }

  dimension: channel {
    type: string
    sql: ${TABLE}.channel ;;
    # Paid Search, Organic Search, Paid Social, Email, Display, Affiliate
  }

  dimension: campaign_type {
    type: string
    sql: ${TABLE}.campaign_type ;;
    # Brand, Non-Brand, Retargeting, Prospecting
  }

  dimension_group: start {
    type: time
    timeframes: [raw, date, week, month, quarter]
    sql: ${TABLE}.start_date ;;
  }

  dimension: budget_usd {
    type: number
    sql: ${TABLE}.budget_usd ;;
    value_format_name: usd
  }

  # ── Measures ──────────────────────────────────────────────

  measure: total_impressions {
    type: sum
    sql: ${TABLE}.impressions ;;
    value_format_name: decimal_0
  }

  measure: total_clicks {
    type: sum
    sql: ${TABLE}.clicks ;;
    value_format_name: decimal_0
  }

  measure: total_spend {
    type: sum
    sql: ${TABLE}.spend_usd ;;
    value_format_name: usd
  }

  measure: total_conversions {
    type: sum
    sql: ${TABLE}.conversions ;;
  }

  measure: total_revenue {
    type: sum
    sql: ${TABLE}.conversion_revenue_usd ;;
    value_format_name: usd
  }

  measure: ctr {
    type: number
    sql: ${total_clicks} / NULLIF(${total_impressions}, 0) ;;
    value_format_name: percent_2
    label: "CTR (Click-Through Rate)"
  }

  measure: cpc {
    type: number
    sql: ${total_spend} / NULLIF(${total_clicks}, 0) ;;
    value_format_name: usd
    label: "CPC (Cost per Click)"
  }

  measure: cpa {
    type: number
    sql: ${total_spend} / NULLIF(${total_conversions}, 0) ;;
    value_format_name: usd
    label: "CPA (Cost per Acquisition)"
  }

  measure: roas {
    type: number
    sql: ${total_revenue} / NULLIF(${total_spend}, 0) ;;
    value_format_name: decimal_2
    label: "ROAS (Return on Ad Spend)"
  }

  measure: conversion_rate {
    type: number
    sql: ${total_conversions} / NULLIF(${total_clicks}, 0) ;;
    value_format_name: percent_2
    label: "Conversion Rate"
  }
}
```

---

## Template 4 — Model File (Production Pattern)

```lookml
# models/analytics.model.lkml

connection: "bigquery"

# Include all views
include: "/views/**/*.view.lkml"
include: "/derived_tables/**/*.view.lkml"

# Datagroups
datagroup: daily_etl_complete {
  sql_trigger: SELECT MAX(updated_at) FROM `project.dataset.etl_log`
               WHERE status = 'success' ;;
  max_cache_age: "25 hours"
  description: "Triggers after nightly ETL pipeline completes"
}

datagroup: hourly_refresh {
  sql_trigger: SELECT FLOOR(UNIX_SECONDS(CURRENT_TIMESTAMP()) / 3600) ;;
  max_cache_age: "2 hours"
}

# ── Explores ───────────────────────────────────────────────────

explore: order_items {
  label:       "Orders & Revenue"
  description: "Analyse order performance, revenue, returns, and customer behaviour"
  group_label: "Ecommerce"
  persist_with: daily_etl_complete

  join: orders {
    type:         left_outer
    sql_on:       ${order_items.order_id} = ${orders.order_id} ;;
    relationship: many_to_one
  }

  join: users {
    type:         left_outer
    sql_on:       ${order_items.user_id} = ${users.id} ;;
    relationship: many_to_one
  }

  join: products {
    type:         left_outer
    sql_on:       ${order_items.product_id} = ${products.id} ;;
    relationship: many_to_one
  }

  join: customer_lifetime_value {
    type:         left_outer
    sql_on:       ${users.id} = ${customer_lifetime_value.user_id} ;;
    relationship: one_to_one
  }

  access_filter: {
    field: users.region
    user_attribute: region
  }
}

explore: subscriptions {
  label: "SaaS Metrics"
  description: "MRR, churn, LTV, and subscription cohort analysis"
  group_label: "Product & Retention"
  persist_with: daily_etl_complete

  join: users {
    type:         left_outer
    sql_on:       ${subscriptions.customer_id} = ${users.id} ;;
    relationship: many_to_one
  }

  join: churn_predictions {
    type:         left_outer
    sql_on:       ${subscriptions.customer_id} = ${churn_predictions.user_id} ;;
    relationship: many_to_one
  }
}

explore: campaigns {
  label: "Marketing Performance"
  description: "Campaign ROI, channel attribution, spend efficiency"
  group_label: "Marketing"
  persist_with: hourly_refresh
}
```
