# Brazilian E-Commerce Analysis: Customer Repurchase & Seller Complaints

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_14+-336791?logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/Language-R_4.x-276DC3?logo=r&logoColor=white)
![Methods](https://img.shields.io/badge/Methods-GEE_%7C_GLMM-blueviolet)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This project analyzes **96,470 delivered orders** from the [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) using **PostgreSQL** and **R**. It examines two practical business questions: how delivery delays and shipping costs affect repeat purchases, and whether poor customer reviews are driven more by individual sellers or regional logistics.

---

## Business Questions

### 1. Customer Repurchase Behavior
* **Delivery Delays:** After controlling for order price, shipping cost ratio, cross-state shipping, and review scores, how much do delivery delays reduce the likelihood that a customer buys again?
* **Customer Differences:** Do repeat buyers differ significantly in their baseline tendency to repurchase, or in how sensitive they are to shipping costs?

### 2. Seller Complaints & Negative Reviews
* **Complaint Drivers:** After accounting for each seller's total order volume, how strongly do delivery delays increase a seller's complaint rate (defined as orders with a review score of 1 or 2)?
* **Seller vs. Region:** When an order receives a low review score, how much of that risk comes from the individual seller versus the state the seller operates in?

---

## Key Findings

| Focus Area | Main Takeaway | Supporting Result |
| :--- | :--- | :--- |
| **Delivery Delays & Retention** | Late deliveries significantly lower the chance of repeat purchases. | A 1-SD increase in delivery delay reduces population repurchase odds by **7.36%** (OR = 0.93, *p* = 0.012). |
| **Repeat Buyer Consistency** | Repeat buyers show little unexplained individual variation in repurchase behavior or shipping-cost sensitivity. | Customer-level variance = **0.00%**; shipping-cost random slope test was non-significant (*p* = 1.00). |
| **Delivery Delays & Complaints** | Sellers with longer average delivery delays face noticeably higher complaint rates. | A 1-SD increase in average delay raises the complaint rate by **22.79%** (IRR = 1.23, *p* < 0.001). |
| **Seller vs. State Impact** | Low reviews are tied to individual seller execution rather than seller state. | Individual sellers account for **7.18%** of complaint-risk variance, compared to **0.00%** at the state level. |

### Practical Implications
* **Prioritize on-time delivery:** Delivery delays hurt both sides of the marketplace—they trigger more customer complaints and lower the odds of repeat purchases.
* **Target seller operations over regional assumptions:** Because state-level differences explain virtually none of the variation in negative reviews, quality control efforts are better focused on monitoring and supporting underperforming individual sellers.

---

## Project Workflow

```text
Kaggle CSV Files (9 files)
        │
        ▼
1. PostgreSQL Setup       ──► 8 relational tables, primary/composite keys, B-tree indexes
        │
        ▼
2. Master Analytical View ──► analytical_orders_master (96,470 delivered orders)
        │
        ▼
3. R Data Preparation     ──► Pulled via DBI/RPostgres; saved as Parquet & RDS
        │
        ├──► Customer Analysis (GEE & Logistic GLMM on 5,869 repeat-buyer orders)
        │
        └──► Seller Analysis (Negative Binomial GLMM & 3-Level Logistic GLMM)
        
1. Data Engineering (PostgreSQL)
Schema & Indexing (sql/01_schema_and_indexes.sql): Loaded the raw Kaggle files into 8 relational tables (raw_customers, raw_orders, raw_order_items, raw_order_payments, raw_order_reviews, raw_products, raw_sellers, and raw_category_translation). Added primary/composite keys and B-tree indexes on join keys and timestamps to speed up queries.

Feature Engineering (sql/02_analytical_orders_master.sql): Built an analytical_orders_master view using CTEs to calculate order value (GMV), shipping cost ratio, actual vs. estimated delivery delay (in days), cross-state flags, payment installments, and complaint flags (review_score <= 2). Filtered to 96,470 delivered orders with complete timestamps.

2. Analytical Datasets (R)
Connected R directly to PostgreSQL (DBI, RPostgres) and created three cleaned datasets (saved in .parquet and .rds formats), standardizing continuous variables for model stability:

df_repeat_panel (5,869 orders from 2,792 repeat customers): Tracks order sequence, days between purchases, and whether the customer placed a follow-up order.

df_seller_complaints (1,742 active sellers): Summarizes seller-level complaint counts, average delivery delays, cross-state ratios, and total order volume.

df_order_complaints (95,195 single-seller orders): Order-level complaint records nested under sellers and seller states.

3. Statistical Modeling Approach
Rather than using standard regression that assumes every order is independent, this project applies models designed for repeated and grouped data:

Generalized Estimating Equations (GEE): Used (geepack) to estimate the overall population effect of delivery delays on repeat purchases while accounting for repeated orders from the same customer. Compared Independence, Exchangeable, and AR-1 correlation structures using QIC (Independence performed best, QIC = 8,118.21).

Logistic Mixed Models (GLMM): Used (lme4) to check whether individual customers have different baseline repurchase tendencies or react differently to shipping costs (via random intercepts and random slopes). Because customer-level variance was effectively zero, the mixed-model estimates matched the population-level GEE results.

Poisson vs. Negative Binomial GLMM: Modeled seller complaint counts while controlling for total order volume as an offset. Diagnostic checks (performance) showed strong overdispersion in the Poisson model (dispersion ratio = 2.85, p < 0.001). Switching to a Negative Binomial GLMM (glmmTMB) substantially improved model fit (AIC dropped from 7,550.39 to 6,910.80).

Multilevel Variance Decomposition (VPC): Fitted a 3-level logistic GLMM (orders nested within sellers, nested within states) to measure how much complaint risk is attributable to individual sellers (7.18%) versus seller states (0.00%).

Full model specifications, diagnostic checks, and code outputs are available in notebooks/olist-ecommerce-gee-glmm.ipynb.

Repository Structure

├── sql/
│   ├── 01_schema_and_indexes.sql       # Table definitions, keys, and B-tree indexes
│   └── 02_analytical_orders_master.sql # Order-level analytical view with engineered metrics
├── notebooks/
│   └── olist-ecommerce-gee-glmm.ipynb  # Full R analysis, model diagnostics, and outputs
├── data/                               # Prepared analytical datasets (Parquet & RDS)
│   ├── df_repeat_panel.parquet
│   ├── df_seller_complaints.parquet
│   └── df_order_complaints.parquet
├── README.md
└── LICENSE
