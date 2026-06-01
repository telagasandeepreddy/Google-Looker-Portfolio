# 🟡 Looker Intermediate

## 1. Derived Tables

Derived tables define a view based on a SQL subquery rather than a physical table.

### Native Derived Table (SQL)
```lookml
view: customer_lifetime_value {
  derived_table: {
    sql:
      SELECT
        user_id,
        COUNT(DISTINCT order_id)            AS lifetime_orders,
        SUM(sale_price)                     AS lifetime_revenue,
        MIN(created_at)                     AS first_order_date,
        MAX(created_at)                     AS last_order_date,
        DATE_DIFF(MAX(created_at), MIN(created_at), DAY) AS customer_tenure_days
      FROM `project.dataset.order_items`
      GROUP BY 1
    ;;
  }

  dimension: user_id {
    type: number
    primary_key: yes
    sql: ${TABLE}.user_id ;;
  }

  dimension: lifetime_orders {
    type: number
    sql: ${TABLE}.lifetime_orders ;;
  }

  measure: average_ltv {
    type: average
    sql: ${TABLE}.lifetime_revenue ;;
    value_format_name: usd
  }
}
```

### Persistent Derived Table (PDT)
PDTs materialise the query results as a physical table in your database — use for expensive queries.

```lookml
view: monthly_cohort_revenue {
  derived_table: {
    sql:
      SELECT
        DATE_TRUNC(first_order.created_at, MONTH)   AS cohort_month,
        DATE_TRUNC(oi.created_at, MONTH)             AS order_month,
        DATE_DIFF(
          DATE_TRUNC(oi.created_at, MONTH),
          DATE_TRUNC(first_order.created_at, MONTH),
          MONTH
        )                                             AS months_since_first,
        COUNT(DISTINCT oi.user_id)                   AS active_users,
        SUM(oi.sale_price)                           AS revenue
      FROM `project.dataset.order_items` oi
      JOIN (
        SELECT user_id, MIN(created_at) AS created_at
        FROM `project.dataset.order_items`
        GROUP BY 1
      ) first_order ON oi.user_id = first_order.user_id
      GROUP BY 1, 2, 3
    ;;

    # Persistence strategy
    datagroup_trigger: daily_refresh   # rebuild on datagroup trigger
    # OR:
    sql_trigger_value: SELECT MAX(created_at) FROM `project.dataset.order_items` ;;
    # OR:
    persist_for: "24 hours"            # rebuild after 24 hours
  }
  # ... dimensions and measures
}
```

### LookML-Native Derived Table (NDT)
NDTs reference other views using LookML syntax — no raw SQL needed.

```lookml
view: top_customers {
  derived_table: {
    explore_source: orders {
      column: user_id { field: orders.user_id }
      column: total_revenue { field: orders.total_revenue }
      column: order_count { field: orders.order_count }
      filters: {
        field: orders.created_year
        value: "last 1 year"
      }
      sort: {
        field: orders.total_revenue
        desc: yes
      }
      limit: "100"
    }
  }
  # dimensions and measures referencing ${TABLE}...
}
```

---

## 2. Datagroups (Cache & Trigger Strategy)

Datagroups define when Looker caches expire and when PDTs rebuild.

```lookml
# models/ecommerce.model.lkml

datagroup: daily_refresh {
  label: "Daily Refresh (after ETL)"
  description: "Rebuilds after nightly ETL completes"
  sql_trigger:
    SELECT MAX(updated_at)
    FROM `project.dataset.etl_log`
    WHERE status = 'complete'
  ;;
  max_cache_age: "24 hours"  -- fallback if trigger never fires
}

datagroup: hourly_refresh {
  sql_trigger: SELECT FLOOR(UNIX_TIMESTAMP() / 3600) ;;
  max_cache_age: "2 hours"
}

# Apply to Explore:
explore: orders {
  persist_with: daily_refresh
}

# Apply to PDT:
derived_table: {
  datagroup_trigger: daily_refresh
}
```

---

## 3. Parameters & Templated Filters

Parameters allow dynamic user input to change SQL logic, not just filter values.

### Dimension Parameter
```lookml
parameter: date_granularity {
  type: unquoted
  allowed_value: { label: "Day"     value: "DAY"   }
  allowed_value: { label: "Week"    value: "WEEK"  }
  allowed_value: { label: "Month"   value: "MONTH" }
  allowed_value: { label: "Quarter" value: "QUARTER" }
  allowed_value: { label: "Year"    value: "YEAR"  }
  default_value: "MONTH"
}

# Use the parameter in a dimension:
dimension: order_date_dynamic {
  type: string
  label_from_parameter: date_granularity
  sql:
    DATE_TRUNC(${created_raw}, {% parameter date_granularity %})
  ;;
  order_by_field: order_date_sort
}

dimension: order_date_sort {
  hidden: yes
  type: date
  sql: DATE_TRUNC(${created_raw}, {% parameter date_granularity %}) ;;
}
```

### Dynamic Measure Selection
```lookml
parameter: metric_selector {
  type: unquoted
  allowed_value: { label: "Revenue"       value: "revenue"  }
  allowed_value: { label: "Order Count"   value: "orders"   }
  allowed_value: { label: "Gross Profit"  value: "profit"   }
}

measure: selected_metric {
  type: number
  label_from_parameter: metric_selector
  sql:
    {% if metric_selector._parameter_value == "revenue" %}
      SUM(${sale_price})
    {% elsif metric_selector._parameter_value == "orders" %}
      COUNT(DISTINCT ${order_id})
    {% elsif metric_selector._parameter_value == "profit" %}
      SUM(${sale_price} - ${cost})
    {% endif %}
  ;;
  value_format_name: decimal_0
}
```

---

## 4. Liquid Templating

Looker uses Liquid (a Ruby-based template language) to add conditional logic to LookML.

### Conditional SQL
```lookml
dimension: region_filter {
  type: string
  sql:
    {% if region_selector._parameter_value == "EMEA" %}
      'EMEA'
    {% elsif region_selector._parameter_value == "APAC" %}
      'APAC'
    {% else %}
      'Americas'
    {% endif %}
  ;;
}
```

### Dynamic Labels
```lookml
measure: revenue_display {
  type: sum
  sql: ${sale_price} ;;
  label:
    {% if currency_param._parameter_value == "EUR" %}
      "Revenue (€)"
    {% else %}
      "Revenue ($)"
    {% endif %}
  ;;
}
```

### User Attribute Liquid
```lookml
# Access user attributes (set in Admin → User Attributes)
dimension: user_region {
  type: string
  sql: '{{ _user_attributes["region"] }}' ;;
}

# Always filter to user's region:
access_filter: {
  field: orders.region
  user_attribute: region
}
```

### HTML Formatting
```lookml
dimension: revenue_with_bar {
  type: number
  sql: ${sale_price} ;;
  html:
    <div style="background-color:
      {% if value >= 1000 %}#107C10
      {% elsif value >= 500 %}#CA5010
      {% else %}#C50F1F{% endif %};
      color: white; padding: 2px 6px; border-radius: 3px;">
      ${{ value | round: 0 | number_with_delimiter }}
    </div>
  ;;
}
```

---

## 5. Extends & Refinements

### Extends — Inherit and Override a View
```lookml
# Base view
view: base_orders {
  sql_table_name: `project.dataset.orders` ;;

  dimension: order_id {
    type: number
    primary_key: yes
    sql: ${TABLE}.order_id ;;
  }

  measure: order_count {
    type: count
    drill_fields: [order_id]
  }
}

# Extended view — adds fields, overrides some
view: orders_with_targets {
  extends: [base_orders]  # inherit everything from base_orders

  # Add new dimensions
  dimension: revenue_target {
    type: number
    sql: ${TABLE}.revenue_target ;;
    value_format_name: usd
  }

  # Override an existing measure
  measure: order_count {
    type: count
    label: "Confirmed Orders"
    drill_fields: [order_id, status, sale_price]
  }
}
```

### Refinements — Modify Without Forking
```lookml
# In a separate file: refinements/orders.refine.lkml
# Modifies the original view without changing its source file

view: +orders {  # the "+" prefix means refinement
  label: "Customer Orders"

  # Add a new dimension to the existing view
  dimension: days_to_ship {
    type: number
    sql: DATE_DIFF(${shipped_date}, ${created_date}, DAY) ;;
    description: "Days between order placement and shipment"
  }

  # Override an existing dimension's label
  dimension: status {
    label: "Fulfilment Status"
  }
}
```

---

## 6. Access Controls

### Access Filters (Row-Level Security)
```lookml
explore: orders {
  access_filter: {
    field: orders.region
    user_attribute: region  # user attribute set per user in Admin panel
  }
  access_filter: {
    field: orders.brand
    user_attribute: allowed_brand
  }
}
```

### Required Access Grants (Column-Level)
```lookml
access_grant: pii_access {
  user_attribute: data_access_level
  allowed_values: ["admin", "analyst"]
}

dimension: customer_email {
  type: string
  sql: ${TABLE}.email ;;
  required_access_grants: [pii_access]  # hidden for users without this grant
}
```

---

## 7. Lookboard (Dashboard Best Practices)

### Dashboard Layout
```
Row 1 (height: 2): 3–4 single-value KPI tiles
Row 2 (height: 4): Primary trend visual (line chart) spanning full width
Row 3 (height: 4): Two supporting charts (bar + table OR bar + bar)
Row 4 (height: 3): Detail table with drill-through enabled
```

### Cross-Dashboard Filters
```
Edit Dashboard → Filters → Add Filter
Type: Field filter
Field: orders.created_date

Connect to tiles:
  Each tile can map the filter to its own field
  e.g. Filter "Date" → orders tile uses orders.created_date
                     → returns tile uses returns.return_date
```

### Merge Results (Cross-Explore)
```
Explore → Run first query → gear icon → Merge Results
Run second query from different Explore
Define merge keys (matching dimension fields)
Looker merges results client-side into one table/chart
```
