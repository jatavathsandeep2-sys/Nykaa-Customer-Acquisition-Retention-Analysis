# Nykaa Customer Acquisition and Retention Analysis

## 1. Project Overview

Customer acquisition is important for business growth, but retaining existing customers is equally essential.

This project analyzes Nykaa customer, order, product, and marketing-channel data to understand customer purchasing behavior and identify factors influencing repeat purchases.

The analysis focuses on three business hypotheses related to influencer marketing, welcome offers, and product categories. Using Power BI, the project evaluates customer retention patterns and generates insights to support better marketing and business decisions.

## 2. Business Problems

The project investigates three business hypotheses:

| Hypothesis | Business Question |
|---|---|
| H1 – Acquisition Channel | Do customers acquired through influencer marketing return less often than customers from other channels? |
| H2 – Welcome Offer | Does the 40% welcome offer attract customers who make only one purchase? |
| H3 – Product Category | Do skincare buyers return more often than makeup buyers? |

## 3. Dataset Overview

Four datasets were used for the analysis.

| Dataset | Records | Description |
|---|---:|---|
| Customers.csv | 2,000 | Customer details, acquisition channels, city tiers, age groups, and welcome offers |
| Orders.csv | 3,028 | Order transactions, customer IDs, product IDs, quantities, discounts, and order types |
| Products.csv | 29 | Product names, brands, categories, and MRP |
| Channels.csv | 4 | Marketing channels, channel types, campaign details, and marketing spend |

**Analysis Period:** June 1 – October 31, 2026.

## 4. ETL – Data Preparation

The datasets were imported into Power BI and prepared for analysis.

- **Extract:** Imported customer, order, product, and channel CSV files.
- **Transform:** Reviewed column structures, data types, and data completeness using Power Query.
- **Prepare:** Examined customer IDs and product IDs to connect related datasets.
- **Model:** Established relationships between relevant tables.
- **Analyze:** Prepared the data for customer acquisition, purchasing behavior, and retention analysis.

## 5. Exploratory Data Analysis (EDA)

The analysis focused on understanding customer and purchasing patterns.

- Examined customer distribution across acquisition channels.
- Analyzed order frequency and repeat purchasing behavior.
- Compared customer retention across welcome-offer groups.
- Investigated purchasing patterns across product categories.
- Evaluated marketing acquisition costs across channels.
- Compared customer behavior across different business dimensions.

## 6. Hypothesis Testing and Key Findings

### H1 – Influencer Acquisition and Customer Retention

**Hypothesis:** Customers acquired through influencer marketing return less often than customers from other channels.

**Analysis:** Compared repeat customer rates across acquisition channels.

| Acquisition Channel | Repeat Customer Rate |
|---|---:|
| Google Ads | 21.0% |
| Instagram Influencer | 30.6% |
| Organic | 35.0% |
| Referral | 39.9% |

**Finding:** Partially Supported.

Instagram Influencer customers have a lower repeat rate than Organic and Referral customers, but a higher rate than Google Ads customers.

### H2 – Impact of the 40% Welcome Offer

**Hypothesis:** The 40% welcome offer attracts customers who are less likely to make repeat purchases.

**Analysis:** Compared repeat customer rates across welcome-offer groups.

| Welcome Offer | Repeat Customer Rate |
|---|---:|
| 40% Off | 15.5% |
| 20% Off | 33.6% |
| No Offer | 45.6% |

**Finding:** Supported.

Customers receiving the 40% welcome offer have the lowest repeat customer rate among the three groups.

### H3 – Skincare vs Makeup Customer Retention

**Hypothesis:** Skincare buyers return more often than makeup buyers.

**Analysis:** Compared repeat customer rates among customers purchasing products from each category.

| Product Category | Repeat Customer Rate |
|---|---:|
| Skincare | 55.6% |
| Makeup | 30.4% |

**Finding:** Supported.

Skincare customers show a higher repeat customer rate than makeup customers.

*Note: Customers purchasing products from multiple categories may be included in more than one category group.*

## 7. Power BI Dashboard

Developed an interactive Power BI report to analyze customer acquisition, purchasing behavior, and retention patterns.

### Key Performance Indicators

- Sales
- New Customers
- Repeat Customers
- Repeat Rate
- Customer Acquisition Cost (CAC)

### Dashboard Visualizations

- Repeat customer rate by acquisition channel.
- Repeat customer rate by welcome offer.
- Order distribution by product category and order type.
- Customer acquisition cost by acquisition channel.

### Interactive Filters

- City Tier
- Brand
- Order Date

## 8. Key Business Insights

- Referral and Organic channels demonstrate stronger repeat customer rates than Instagram Influencer and Google Ads.
- Customers receiving the 40% welcome offer show a considerably lower repeat customer rate.
- Skincare customers demonstrate stronger repeat purchasing behavior than makeup customers.
- Marketing performance should be evaluated using both acquisition cost and customer retention.
- Promotional campaigns should be assessed based on long-term customer value, not only initial purchases.

## 9. Business Recommendations

- Evaluate acquisition channels based on acquisition cost and repeat purchasing behavior.
- Review the long-term effectiveness of high-discount welcome offers.
- Explore customer engagement strategies to improve makeup customer retention.
- Study skincare purchasing patterns to identify opportunities for repeat sales.
- Monitor customer retention metrics to improve marketing decisions.

## 10. Tools and Technologies

| Technology | Application |
|---|---|
| Power BI | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | KPI and business metric calculations |
| Data Modeling | Relationships between datasets |
| CSV | Source datasets |

## 11. Project Workflow

**Data Collection → ETL → Data Modeling → EDA → DAX Analysis → Dashboard Development → Business Insights**

## 12. Repository Structure

```text
Nykaa-Customer-Acquisition-Retention-Analysis/
│
├── Dataset/
│   ├── Channels.csv
│   ├── Customers.csv
│   ├── Orders.csv
│   └── Products.csv
│
├── PowerBI/
│   └── Nykaa project dashboard.pbix
│
└── README.md
```

## 13. Skills Demonstrated

- Business Problem Identification
- Hypothesis-Driven Analysis
- Exploratory Data Analysis (EDA)
- Data Preparation and Transformation
- Power Query
- Data Modeling
- DAX Calculations
- KPI Development
- Customer Acquisition Analysis
- Customer Retention Analysis
- Interactive Dashboard Development
- Business Insight Generation

## 14. Project Outcome

Evaluated three business hypotheses using customer and order data and developed an interactive Power BI dashboard to understand customer acquisition, promotional offers, and repeat purchasing behavior.

The analysis identified differences in customer retention across marketing channels, welcome offers, and product categories, providing insights to support better marketing and customer retention strategies.
