# 🔍 Looker Portfolio — Basics to Advanced

A comprehensive reference portfolio for building production-grade Looker dashboards, Explores, and LookML models. Covers the full spectrum from UI navigation through to advanced LookML patterns, Looker API automation, and Google Cloud AI integration.

---

## 🗂️ Structure

| Level | Folder | Topics |
|---|---|---|
| 🟢 Basics | `00-basics/` | Looker UI, Explores, dimensions, measures, filters, looks |
| 🟡 Intermediate | `01-intermediate/` | LookML views, models, derived tables, PDTs, parameters, liquid templating |
| 🔴 Advanced | `02-advanced/` | NDTs/PDTs optimisation, extends & refinements, datagroups, Looker API, embedding |
| 🤖 AI & BQML | `03-ai-insights/` | Looker AI, BQML in LookML, Vertex AI, Duet AI for Looker, conversational analytics |
| 📋 Templates | `04-templates/` | LookML view/model templates for Sales, Ecommerce, SaaS Metrics, Marketing |
| 📚 Resources | `05-resources/` | LookML cheat sheet, naming conventions, Git workflow, review checklist |
| 🗃️ Datasets | `datasets/` | Sample schema definitions used throughout |

---

## 🚀 How to Use This Portfolio

1. **Looker is model-first** — understand the LookML layer before building dashboards
2. **Each `.md` file** contains LookML code blocks, SQL snippets, and Liquid templates ready to paste
3. **AI section** covers both Looker's native AI features and BigQuery ML integration via LookML
4. **Templates** are production-ready LookML view files you can adapt to your schema
5. **Always work in a development branch** — Looker's Git integration keeps changes safe

---

## 📁 Sample Datasets

All examples reference:
- `ecommerce_schema.md` — Orders, order_items, products, users, events (based on BigQuery public dataset)
- `saas_schema.md` — Subscriptions, MRR, churn events, user activity
- `marketing_schema.md` — Campaigns, impressions, clicks, conversions, spend

---

## 🏷️ Quick Reference

- **LookML cheat sheet** → `05-resources/lookml-cheat-sheet.md`
- **Naming conventions** → `05-resources/naming-conventions.md`
- **Git workflow** → `05-resources/git-workflow.md`
- **Performance checklist** → `05-resources/performance-checklist.md`
- **Review checklist** → `05-resources/review-checklist.md`

---

## 🤖 AI Capabilities at a Glance

| Feature | What It Does | Best For |
|---|---|---|
| Looker AI (Gemini) | Natural language questions → Explore results | Self-service analytics |
| Duet AI in Looker Studio | AI-generated charts and summaries | Looker Studio reports |
| BQML in LookML | Train and score ML models in SQL, surface in Looker | Churn, LTV, segmentation |
| Vertex AI integration | Call Vertex endpoints from LookML derived tables | Embeddings, classification |
| Looker Explore AI | Conversational data exploration | Analyst productivity |
| Forecasting in Looker | Built-in time-series forecasting | Demand planning, revenue |

---

*Portfolio built for data engineers and BI developers building semantic layers in Looker.*

Connect → [linkedin.com/in/sandyreddybi](https://www.linkedin.com/in/sandyreddybi/)
