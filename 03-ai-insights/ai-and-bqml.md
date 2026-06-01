# 🤖 Looker — AI & Machine Learning Features

## 1. Looker AI (Gemini in Looker)

Google has deeply integrated Gemini throughout the Looker platform for conversational analytics, automatic insight generation, and development assistance.

### Looker Explore AI (Conversational Analytics)
```
In any Explore → click the Gemini icon (✨) or type in the chat bar

Example prompts:
  "Show me monthly revenue trend for the past 12 months by product category"
  "Which 5 customers have the highest lifetime value this year?"
  "Compare conversion rates across acquisition channels for Q4 2025"
  "What's the average order value for first-time vs returning customers?"

Looker translates natural language → Explore query → renders result
Users can then modify, save, or add to dashboard
```

### Looker AI in LookML IDE
```
Develop → IDE → Gemini sidebar (right panel)

Use cases:
  "Generate a LookML view for this BigQuery table" → paste CREATE TABLE DDL
  "Explain what this derived table SQL does"
  "Refactor this dimension group to add fiscal year and fiscal quarter"
  "Write a measure that calculates 90-day rolling average revenue"
  "Add access filters for multi-tenant RLS to this explore"
```

### Auto-Generated Dashboard Summaries
```
Dashboard → gear icon → Generate Summary (Gemini)

Output: "Revenue grew 18% YoY to $4.2M in Q4 2025.
         The Electronics category drove 42% of growth.
         North America outperformed all other regions.
         3 product lines (Cameras, Tablets, Monitors) missed their targets."

Summaries update dynamically when dashboard filters change.
```

---

## 2. BigQuery ML (BQML) in LookML

BQML lets you train, evaluate, and score ML models using SQL — and surface predictions directly in Looker without moving data.

### Step 1: Train a Churn Prediction Model in BigQuery
```sql
-- Run this in BigQuery SQL editor or via Looker's SQL Runner

CREATE OR REPLACE MODEL `project.dataset.churn_model`
OPTIONS (
  model_type = 'LOGISTIC_REG',
  input_label_cols = ['churned'],
  max_iterations = 50,
  enable_global_explain = TRUE
)
AS
SELECT
  user_id,
  DATE_DIFF(CURRENT_DATE, MAX(created_at), DAY)   AS days_since_last_order,
  COUNT(DISTINCT order_id)                          AS order_count_90d,
  SUM(sale_price)                                   AS revenue_90d,
  COUNT(DISTINCT product_category)                  AS category_breadth,
  AVG(sale_price)                                   AS avg_order_value,
  COUNTIF(returned_at IS NOT NULL) / COUNT(*)       AS return_rate,
  MAX(CASE WHEN DATE_DIFF(CURRENT_DATE, created_at, DAY) > 90
           THEN 1 ELSE 0 END)                       AS churned  -- label
FROM `project.dataset.order_items`
WHERE created_at >= DATE_SUB(CURRENT_DATE, INTERVAL 180 DAY)
GROUP BY 1;
```

### Step 2: Create a BQML Scoring PDT in LookML
```lookml
view: churn_predictions {
  derived_table: {
    sql:
      SELECT
        user_id,
        predicted_churned,
        predicted_churned_probs[OFFSET(1)].prob AS churn_probability,
        (SELECT explanation.attributions
         FROM UNNEST(explanations) AS explanation
         LIMIT 1)                                AS top_feature
      FROM ML.PREDICT(
        MODEL `project.dataset.churn_model`,
        (
          SELECT
            user_id,
            DATE_DIFF(CURRENT_DATE, MAX(created_at), DAY)   AS days_since_last_order,
            COUNT(DISTINCT order_id)                          AS order_count_90d,
            SUM(sale_price)                                   AS revenue_90d,
            COUNT(DISTINCT product_category)                  AS category_breadth,
            AVG(sale_price)                                   AS avg_order_value,
            COUNTIF(returned_at IS NOT NULL) / COUNT(*)       AS return_rate
          FROM `project.dataset.order_items`
          WHERE created_at >= DATE_SUB(CURRENT_DATE, INTERVAL 90 DAY)
          GROUP BY 1
        )
      )
    ;;
    datagroup_trigger: daily_refresh
  }

  dimension: user_id {
    type: number
    primary_key: yes
    sql: ${TABLE}.user_id ;;
  }

  dimension: churn_probability {
    type: number
    sql: ${TABLE}.churn_probability ;;
    value_format_name: percent_1

    html:
      <div style="background:
        {% if value >= 0.7 %}#C50F1F
        {% elsif value >= 0.4 %}#CA5010
        {% else %}#107C10{% endif %};
        color:white; padding:2px 8px; border-radius:10px; display:inline-block;">
        {{ rendered_value }}
      </div>
    ;;
  }

  dimension: churn_risk_tier {
    type: string
    sql:
      CASE
        WHEN ${churn_probability} >= 0.7 THEN 'High Risk'
        WHEN ${churn_probability} >= 0.4 THEN 'Medium Risk'
        ELSE 'Low Risk'
      END
    ;;
  }

  measure: high_risk_customer_count {
    type: count
    filters: [churn_risk_tier: "High Risk"]
    label: "High Churn Risk Customers"
  }

  measure: avg_churn_probability {
    type: average
    sql: ${churn_probability} ;;
    value_format_name: percent_1
  }
}
```

### Step 3: Join to Orders Explore
```lookml
explore: orders {
  join: churn_predictions {
    type: left_outer
    sql_on: ${orders.user_id} = ${churn_predictions.user_id} ;;
    relationship: many_to_one
  }
}
```

---

## 3. Vertex AI Integration

Call Vertex AI endpoints directly from LookML derived tables.

### Text Embeddings for Product Search
```lookml
view: product_embeddings {
  derived_table: {
    sql:
      SELECT
        product_id,
        product_name,
        product_description,
        -- Call Vertex AI text-embedding-004 model via BQML
        embedding
      FROM ML.PREDICT(
        MODEL `project.dataset.embedding_model`,
        (SELECT product_id, product_name,
                CONCAT(product_name, '. ', product_description) AS content
         FROM `project.dataset.products`)
      )
    ;;
    datagroup_trigger: weekly_refresh
  }
}
```

### Sentiment Analysis on Reviews
```lookml
view: review_sentiment {
  derived_table: {
    sql:
      SELECT
        review_id,
        product_id,
        review_text,
        ml_generate_text_result['candidates'][0]['content']['parts'][0]['text'] AS sentiment_label,
        SAFE_CAST(
          ml_generate_text_result['candidates'][0]['content']['parts'][0]['text']
          AS FLOAT64
        ) AS sentiment_score
      FROM ML.GENERATE_TEXT(
        MODEL `project.dataset.gemini_flash`,
        (
          SELECT
            review_id,
            product_id,
            review_text,
            CONCAT(
              'Classify the sentiment of this product review as Positive, Neutral, or Negative.',
              ' Return only the label. Review: ', review_text
            ) AS prompt
          FROM `project.dataset.product_reviews`
        ),
        STRUCT(0.0 AS temperature, 1 AS max_output_tokens)
      )
    ;;
  }
}
```

---

## 4. Forecasting in Looker

Looker has built-in time-series forecasting powered by the ARIMA+ model.

### Enable in a Line Chart
```
Run a time-series query in Explore:
  X-axis: created_month
  Y-axis: total_revenue

Visualisation → Edit → Series → Enable Forecasting
  Forecast periods: 6
  Confidence interval: 95%

Looker trains an ARIMA model on your visible data and extends the line
with predicted values and confidence bands.
```

### Custom BQML Forecast in LookML
```lookml
view: revenue_forecast {
  derived_table: {
    sql:
      -- Train and predict in one query
      SELECT
        forecast_timestamp      AS forecast_date,
        forecast_value          AS predicted_revenue,
        prediction_interval_lower_bound AS lower_bound,
        prediction_interval_upper_bound AS upper_bound,
        'Forecast'              AS data_type
      FROM ML.FORECAST(
        MODEL `project.dataset.revenue_arima`,
        STRUCT(90 AS horizon, 0.95 AS confidence_level)
      )
      UNION ALL
      SELECT
        DATE_TRUNC(created_at, MONTH),
        SUM(sale_price),
        NULL, NULL,
        'Actual'
      FROM `project.dataset.order_items`
      GROUP BY 1
    ;;
  }
}
```

---

## 5. AI Use Case Examples

### Use Case 1 — SaaS: MRR Churn Prediction
```
Business problem: Which subscribers will cancel in the next 30 days?

Pipeline:
1. LookML views: subscriptions, usage_events, billing_events
2. BQML logistic regression model trained on 12 months of churn labels
3. Scoring PDT refreshes nightly via datagroup
4. Looker dashboard:
   - KPI: 87 accounts at high churn risk (17% of base)
   - MRR at risk: $124K/month
   - Churn drivers (BQML global explanations): low DAU, no integrations, single user
5. CSM team uses Looker AI: "Show me all high-risk accounts in the $1K-$5K MRR tier"
6. Automated Looker schedule: sends at-risk account list to Salesforce CRM daily
```

### Use Case 2 — Ecommerce: Product Recommendation Engine
```
Business problem: Which products should we surface to each customer?

Pipeline:
1. BQML matrix factorisation model on user × product purchase history
2. ML.RECOMMEND() generates top-10 product recommendations per user
3. LookML derived table surfaces recommendations
4. Looker explore: segment customers by top recommendation category
5. Gemini in Looker: "Which customers are recommended products they've never browsed?"
6. Marketing team exports segment → personalised email campaign
```

### Use Case 3 — Finance: Anomaly Detection on GL Data
```
Business problem: Detect unusual journal entries that may indicate errors or fraud.

Pipeline:
1. BQML ARIMA_PLUS model on GL transaction amounts by account × day
2. ML.DETECT_ANOMALIES() scores each transaction
3. LookML derived table: is_anomaly flag, anomaly_score, expected_range
4. Looker dashboard: anomalous transactions table, drill to GL entry detail
5. Alert: schedule daily to finance controller when anomaly_score > 0.95
6. Looker AI narrative: "3 unusual entries detected in Account 4200 today,
   averaging 4.2σ above the 90-day mean for this account and weekday."
```

### Use Case 4 — Marketing: Attribution Modelling
```
Business problem: Which channels drive the most revenue, accounting for full path?

Pipeline:
1. BQML logistic regression on conversion paths (session sequences)
2. Shapley value attribution calculated per channel per conversion
3. LookML view: channel_attribution with attributed_revenue column
4. Looker Explore: compare last-click vs data-driven attribution by channel
5. Gemini summary: "Organic Search is 28% undervalued by last-click attribution.
   Paid Social is 15% overvalued. Reallocating 20% of Paid Social budget to
   Organic Search optimisation would improve ROAS by an estimated 1.4×."
```
