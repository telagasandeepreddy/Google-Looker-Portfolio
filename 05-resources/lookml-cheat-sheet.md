# 📚 Looker Resources

## LookML Cheat Sheet

### Dimension Types
| Type | Use | Example |
|---|---|---|
| `string` | Text values | Customer name, status |
| `number` | Numeric (non-aggregated) | Unit price, discount % |
| `yesno` | Boolean (TRUE/FALSE) | Is returned, Is active |
| `date` | Date only | Order date |
| `time` | Datetime | Created at |
| `duration` | Time between two dates | Days to ship |
| `zipcode` | US zip (enables mapping) | 10001 |
| `tier` | Numeric bins | Revenue tiers |
| `location` | Lat/long for maps | Store location |

### Measure Types
| Type | Use |
|---|---|
| `count` | Row count (with optional filters) |
| `count_distinct` | Unique count of a field |
| `sum` | Sum of a numeric dimension |
| `average` | Mean of a numeric dimension |
| `median` | Median (BigQuery only) |
| `max` / `min` | Maximum / minimum value |
| `number` | Custom calculation between measures |
| `list` | Comma-separated list of values |
| `percentile` | Nth percentile |
| `percent_of_total` | % of total (auto-calculated) |
| `running_total` | Cumulative sum |

### Common Parameters
```lookml
# Dimension parameters
dimension: example {
  type: string
  label: "Friendly Name"                    -- display name in UI
  description: "Shown in field picker"
  sql: ${TABLE}.column_name ;;
  hidden: yes                               -- hide from UI but still usable
  tags: ["pii", "finance"]                 -- custom tags for discovery
  required_access_grants: [pii_access]     -- column-level security
  group_label: "Customer Info"             -- group related fields
  group_item_label: "Email Address"        -- label within group
  value_format_name: usd                   -- number format
  html: <b>{{ value }}</b> ;;              -- custom HTML rendering
  link: {                                  -- drill-through link
    label: "View in CRM"
    url: "https://crm.example.com/{{value}}"
  }
}

# Measure parameters
measure: example_measure {
  type: sum
  sql: ${TABLE}.amount ;;
  filters: [status: "complete"]            -- conditional aggregation
  drill_fields: [order_id, amount, date]   -- what to show on click
  direction: "column"                      -- for running_total
}

# Dimension group parameters
dimension_group: created {
  type: time
  timeframes: [
    raw, time, date,
    week, week_of_year,
    month, month_num, month_name,
    quarter, quarter_of_year,
    year,
    day_of_week, day_of_month, day_of_year,
    hour, hour_of_day
  ]
  convert_tz: yes                          -- respect user timezone
  sql: ${TABLE}.created_at ;;
}
```

### Explore Parameters
```lookml
explore: orders {
  label: "Orders"
  description: "Description shown in Explore picker"
  group_label: "Sales"                     -- group in Explore menu
  hidden: yes                              -- hide from non-developers
  persist_with: daily_datagroup            -- cache policy
  always_filter: {
    filters: [orders.status: "complete"]   -- default filter (user can change)
  }
  sql_always_where: ${status} != 'test' ;; -- permanent filter (user cannot remove)
  required_access_grants: [analyst]        -- who can access this Explore
  tags: ["core", "certified"]

  join: products {
    from: products                         -- view name (if different from alias)
    type: left_outer                       -- left_outer, full_outer, inner, cross
    sql_on: ${orders.product_id} = ${products.id} ;;
    relationship: many_to_one             -- one_to_one, one_to_many, many_to_one, many_to_many
    fields: [products.name, products.category]  -- limit fields from this join
  }
}
```

---

## Naming Conventions

### Files
```
views/dim_users.view.lkml          -- dimension views: descriptive noun
views/fact_order_items.view.lkml   -- fact views: fact_ prefix
views/ndt_cohort_revenue.view.lkml -- native derived tables: ndt_ prefix
views/pdt_ltv.view.lkml            -- persistent derived tables: pdt_ prefix
models/ecommerce.model.lkml        -- one model per business domain
```

### View Names
```
orders              -- singular, snake_case
order_items         -- compound nouns: snake_case
customer_ltv        -- abbreviations OK if common in org
```

### Dimension & Measure Names
```
# Dimensions — what the thing IS
user_id             -- ID fields: _id suffix
created_at          -- raw timestamp
created_date        -- timeframe: _date, _week, _month, _year
is_returned         -- boolean: is_ prefix
days_to_ship        -- duration: unit in name
revenue_usd         -- include unit if not obvious

# Measures — what you COUNT or SUM
total_revenue       -- total_ for sums
order_count         -- _count for counts
unique_user_count   -- unique_ for distinct counts
average_order_value -- average_ for averages
return_rate         -- _rate for percentages
revenue_per_user    -- _per_ for ratios
```

---

## Performance Checklist

### LookML Model
- [ ] Primary key defined (`primary_key: yes`) on every view
- [ ] All joins set to correct cardinality (`relationship:` parameter)
- [ ] Cross-filter joins avoided unless necessary (causes fanout)
- [ ] PDTs have `datagroup_trigger` (not `persist_for` alone — less reliable)
- [ ] Aggregate awareness tables defined for high-traffic Explores
- [ ] `sql_always_where` used to limit data scans on large tables
- [ ] `required_access_grants` applied to sensitive Explores

### Derived Tables
- [ ] PDTs use partitioned/clustered source tables where possible
- [ ] NDTs preferred over SQL DTs for maintainability
- [ ] Long-running PDT builds scheduled off-peak hours
- [ ] `datagroup_trigger` aligns with ETL completion, not wall clock

### Query Performance
- [ ] Explore-level caching configured (`persist_with:`)
- [ ] High-cardinality dimensions (e.g. order_id) hidden from dimension picker
- [ ] `always_filter` applied on date dimensions to prevent full table scans
- [ ] Aggregate awareness routing verified via Looker query logs
- [ ] Slow queries investigated in BigQuery Query History

---

## Git Workflow

### Branch Naming
```
feature/add-ltv-metrics
fix/return-rate-calculation
refactor/order-explore-joins
chore/update-datagroup-triggers
```

### Commit Message Format
```
feat: add customer cohort retention view
fix: correct fanout in order_items revenue measure
refactor: replace SQL DT with native derived table for top_customers
docs: add descriptions to all product dimensions
chore: update daily_refresh datagroup SQL trigger
```

### Development Workflow
```
1. Switch to Development mode in Looker
2. Create branch: feature/my-changes
3. Edit LookML in browser IDE or VS Code (Looker extension)
4. Click "Validate LookML" — must pass (0 errors, 0 warnings)
5. Test in Explore — verify SQL, results, drill behaviour
6. Commit changes → push to GitHub
7. Open Pull Request — include:
   - What changed and why
   - Screenshots of Explore results
   - SQL generated (paste from SQL tab)
8. Code review → merge to main
9. Looker auto-deploys main to Production
```

### LookML Linting (.lkmlstyle.yaml)
```yaml
# .lkmlstyle.yaml — enforce team standards
rules:
  no_cross_filter:       error    # prevent Many-to-Many ambiguity
  count_without_filters: warning  # flag raw counts without filters
  no_top_level_hidden:   warning  # hidden fields should be in groups
  field_description:     warning  # all fields should have descriptions
  explicit_primary_key:  error    # all views must have primary key
```
