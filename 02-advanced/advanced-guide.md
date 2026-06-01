# 🔴 Looker Advanced

## 1. Looker API Automation

The Looker API (REST) lets you automate report delivery, manage content, embed dashboards, and manage users programmatically.

### Authentication
```python
import looker_sdk

# Configure in ~/.looker.ini or environment variables:
# LOOKERSDK_BASE_URL, LOOKERSDK_CLIENT_ID, LOOKERSDK_CLIENT_SECRET

sdk = looker_sdk.init40()  # Looker 4.0 API
print(sdk.me())             # verify connection
```

### Run a Look Programmatically
```python
# Run a saved Look and get results as CSV
result = sdk.run_look(
    look_id=42,
    result_format="csv",  # "json", "csv", "xlsx", "png", "pdf"
)
with open("look_42_output.csv", "w") as f:
    f.write(result)
```

### Run an Inline Query
```python
from looker_sdk import models40 as models

result = sdk.run_inline_query(
    result_format="json",
    body=models.WriteQuery(
        model="ecommerce",
        view="orders",
        fields=["orders.created_month", "orders.order_count", "orders.total_revenue"],
        filters={"orders.status": "complete", "orders.created_date": "90 days"},
        sorts=["orders.created_month desc"],
        limit=12,
    )
)
import json
data = json.loads(result)
print(data[:3])
```

### Bulk Schedule Dashboards
```python
# Create a schedule plan for a dashboard
schedule = sdk.create_scheduled_plan(
    body=models.WriteScheduledPlan(
        name="Monthly Sales Dashboard — Finance Team",
        dashboard_id="45",
        run_as_recipient=False,
        require_results=True,
        require_change=False,
        crontab="0 7 1 * *",  # 7am on 1st of each month
        scheduled_plan_destination=[
            models.ScheduledPlanDestination(
                format="pdf",
                apply_formatting=True,
                apply_vis=True,
                type="email",
                address="finance-team@company.com",
            )
        ],
    )
)
print(f"Schedule created: {schedule.id}")
```

### Automate User Management
```python
# Create a new user with role
new_user = sdk.create_user(
    body=models.WriteUser(
        email="analyst@company.com",
        first_name="Jane",
        last_name="Smith",
    )
)

# Assign to role
sdk.set_user_roles(
    user_id=new_user.id,
    body=[analyst_role_id],
)

# Set user attribute (for RLS)
sdk.set_user_attribute_user_value(
    user_id=new_user.id,
    user_attribute_id=region_attr_id,
    body=models.WriteUserAttributeWithValue(value="West"),
)
```

---

## 2. Looker Embedding

### Signed URL Embedding (SSO Embed)
Generate a signed URL server-side for secure embedding in your application.

```python
import hashlib, hmac, time, urllib.parse

def create_signed_embed_url(
    looker_host: str,
    secret: str,
    user_id: str,
    user_email: str,
    permissions: list,
    models: list,
    user_attributes: dict,
    external_user_id: str,
    embed_path: str,
    session_length: int = 3600,
) -> str:

    nonce = str(time.time())
    time_val = str(int(time.time()))

    params = {
        "nonce":              nonce,
        "time":               time_val,
        "session_length":     str(session_length),
        "external_user_id":   external_user_id,
        "permissions":        str(permissions),
        "models":             str(models),
        "user_attribute_like_names": str(list(user_attributes.keys())),
        "user_attribute_values":     str(list(user_attributes.values())),
        "access_filters":    "{}",
        "first_name":        user_id,
        "last_name":         "",
        "user_timezone":     "America/New_York",
        "force_logout_login": "true",
    }

    string_to_sign = "\n".join([
        looker_host,
        embed_path,
        params["nonce"],
        params["time"],
        params["session_length"],
        params["external_user_id"],
        params["permissions"],
        params["models"],
        "",  # group_ids
        params["access_filters"],
    ])

    signature = hmac.new(
        secret.encode("utf-8"),
        string_to_sign.encode("utf-8"),
        hashlib.sha1
    ).digest().hex()

    params["signature"] = signature
    query_string = urllib.parse.urlencode(params)
    return f"https://{looker_host}/login/embed/{urllib.parse.quote(embed_path)}?{query_string}"
```

### JavaScript Embed SDK
```javascript
// npm install @looker/embed-sdk

import { LookerEmbedSDK } from '@looker/embed-sdk'

LookerEmbedSDK.init('company.looker.com', {
  auth: {
    url: '/api/embed-auth',  // your backend signs the URL
    params: [{ name: 'user_id', value: currentUser.id }],
  }
})

LookerEmbedSDK.createDashboardWithId(45)
  .appendTo('#dashboard-container')
  .withFilters({ 'orders.region': 'West', 'orders.created_date': '30 days' })
  .on('dashboard:run:complete', (event) => {
    console.log('Dashboard loaded:', event.dashboard.title)
  })
  .build()
  .connect()
```

---

## 3. Advanced LookML Patterns

### Fanout Prevention with `count_distinct`
When joining one-to-many, SUM measures fan out (duplicate). Always use `count_distinct` for primary keys and `sum` carefully.

```lookml
# WRONG: order_count fans out when joined to order_items (many rows per order)
measure: order_count_wrong {
  type: count  # counts order_items rows, not orders
}

# CORRECT: use the order_id's view for order-level counts
measure: order_count_correct {
  type: count_distinct
  sql: ${order_id} ;;  # counts unique orders regardless of join
}

# CORRECT: for revenue, use order_items.sale_price (already at item level)
measure: total_revenue {
  type: sum
  sql: ${sale_price} ;;  # in order_items view — correct grain
}
```

### Symmetric Aggregates
Looker automatically handles fanout using symmetric aggregates when your model has proper primary keys defined. Always define `primary_key: yes` on the primary key dimension of every view.

### Abstract Base Views with `extends`
```lookml
# Abstract base: never referenced directly
view: base_metrics {
  extension: required  # cannot be used directly, must be extended

  measure: total_count {
    type: count
  }
  measure: distinct_users {
    type: count_distinct
    sql: ${user_id} ;;
  }
}

view: order_metrics {
  extends: [base_metrics]
  sql_table_name: `project.dataset.orders` ;;
  # Inherits total_count and distinct_users
}

view: session_metrics {
  extends: [base_metrics]
  sql_table_name: `project.dataset.sessions` ;;
  # Inherits total_count and distinct_users
}
```

### Set Definitions (Drill Paths)
```lookml
set: order_drill_detail {
  fields: [
    order_id,
    created_date,
    status,
    users.full_name,
    users.email,
    total_revenue,
    order_items.product_title,
  ]
}

measure: order_count {
  type: count
  drill_fields: [order_drill_detail*]  # reference the set
}
```

---

## 4. Performance Optimisation

### Aggregate Awareness
Pre-aggregate at multiple grains and let Looker route queries to the fastest table.

```lookml
explore: orders {
  aggregate_table: rollup_by_month_category {
    query: {
      dimensions: [orders.created_month, products.category]
      measures: [orders.total_revenue, orders.order_count]
      timezone: "America/New_York"
    }
    materialization: {
      datagroup_trigger: daily_refresh
    }
  }

  aggregate_table: rollup_by_week_region {
    query: {
      dimensions: [orders.created_week, orders.region]
      measures: [orders.total_revenue, orders.order_count]
      timezone: "America/New_York"
    }
    materialization: {
      datagroup_trigger: daily_refresh
    }
  }
}
# Looker automatically routes month/category queries to the first table — 100x faster
```

### Index Hints (BigQuery partitioned tables)
```lookml
view: orders {
  sql_table_name: `project.dataset.orders` ;;

  # Tell Looker to always filter on the partition column
  dimension_group: created {
    type: time
    sql: ${TABLE}.created_at ;;
    # Looker auto-generates partition-pruning WHERE clauses
  }

  # Explicit cluster hint
  measure: total_revenue {
    type: sum
    sql: ${sale_price} ;;
    tags: ["cluster:region", "cluster:category"]
  }
}
```

---

## 5. Git Workflow in Looker

```
Develop → Manage LookML Projects → select project

Development mode:
1. Create a branch: "develop" toggle → + New Branch → "feature/add-ltv-metrics"
2. Edit LookML files in browser IDE
3. Validate LookML: "Validate LookML" button — must pass before commit
4. Test in your personal development branch (changes only affect you)
5. Commit: stage changed files → write commit message → Commit Changes

Pull Request workflow:
6. Push branch to GitHub/GitLab
7. Open PR → review with team (LookML diff is readable)
8. Merge to main
9. Looker auto-deploys main to Production
```

```bash
# Git commands (if using local IDE like VS Code):
git clone https://github.com/company/looker-project.git
git checkout -b feature/add-cohort-view
# edit .lkml files
git add views/cohort_analysis.view.lkml
git commit -m "feat: add cohort revenue view with monthly retention metrics"
git push origin feature/add-cohort-view
# open PR on GitHub
```
