# Nykaa Customer Acquisition and Retention Analysis

<p align="center">
  <img src="Images/nykaa-banner.png" alt="Nykaa Customer Analytics Banner" width="100%">
</p>

<p align="center">
  **Power BI | Customer Analytics | Business Intelligence | Hypothesis-Driven Analysis**
</p>

## 1. Project Overview

Customer acquisition is important, but retaining existing customers is equally essential for sustainable business growth.

This project analyzes Nykaa customer, order, product, and marketing-channel data to understand purchasing behavior and identify factors associated with repeat purchases.

The analysis investigates three business hypotheses related to influencer marketing, welcome offers, and product categories. The findings are presented through an interactive Power BI dashboard to support data-driven marketing and customer retention decisions.

## 2. Business Problems

The project investigates three hypotheses raised by business stakeholders:

| Hypothesis | Business Problem |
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

**Analysis period:** June 1 – October 31, 2026.

## 4. ETL – Data Preparation

The datasets were imported into Power BI and prepared for analysis.

- **Extract:** Imported customer, order, product, and channel CSV files.
- **Transform:** Reviewed column structures, data types, and data completeness using Power Query.
- **Prepare:** Examined customer IDs and product IDs to connect related datasets.
- **Model:** Established relationships between relevant tables for combined analysis.
- **Analyze:** Prepared the data for customer acquisition, order behavior, and retention analysis.

## 5. Exploratory Data Analysis (EDA)

The analysis focused on understanding customer and purchasing patterns.

- Examined customer distribution across acquisition channels.
- Analyzed order frequency and repeat purchasing behavior.
- Compared retention across different welcome-offer groups.
- Investigated purchasing patterns across product categories.
- Evaluated marketing acquisition costs across channels.
- Compared customer behavior using relevant business dimensions.

## 6. Hypothesis Testing and Key Findings

### H1 – Influencer Acquisition and Customer Retention

**Business Hypothesis:** Customers acquired through influencer marketing return less often than customers from other acquisition channels.

**Analysis:** Compared repeat customer rates across acquisition channels.

![Repeat Customer Rate by Acquisition Channel](Images/repeat_rate_by_channel.png)

| Acquisition Channel | Repeat Customer Rate |
|---|---:|
| Google Ads | 21.0% |
| Instagram Influencer | 30.6% |
| Organic | 35.0% |
| Referral | 39.9% |

**Finding:** Partially supported. Influencer customers have a lower repeat rate than Organic and Referral customers, but a higher rate than Google Ads customers.

### H2 – Impact of the 40% Welcome Offer

**Business Hypothesis:** The 40% welcome offer attracts deal-seeking customers who are less likely to purchase again.

**Analysis:** Compared repeat customer rates across welcome-offer groups.

![Repeat Customer Rate by Welcome Offer](Images/repeat_rate_by_welcome_offer.png)

| Welcome Offer | Repeat Customer Rate |
|---|---:|
| 40% Off | 15.5% |
| 20% Off | 33.6% |
| No Offer | 45.6% |

**Finding:** Supported. Customers receiving the 40% welcome offer have the lowest repeat customer rate among the three groups.

### H3 – Skincare vs Makeup Customer Retention

**Business Hypothesis:** Skincare buyers return more often than makeup buyers.

**Analysis:** Compared repeat customer rates among customers purchasing products from each category.

![Repeat Customer Rate by Product Category](Images/repeat_rate_by_category.png)

| Product Category | Repeat Customer Rate |
|---|---:|
| Skincare | 55.6% |
| Makeup | 30.4% |

**Finding:** Supported. Skincare customers show a higher repeat customer rate than makeup customers.

*Note: Customers purchasing products from multiple categories may be included in more than one category group.*

## 7. Power BI Dashboard

Developed an interactive Power BI report to monitor customer acquisition, purchasing behavior, and retention patterns.

### Key Performance Indicators

- Sales
- New Customers
- Repeat Customers
- Repeat Rate
- Customer Acquisition Cost (CAC)

### Dashboard Analysis

- Repeat customer rate by acquisition channel.
- Repeat customer rate by welcome offer.
- Order distribution by product category and order type.
- Customer acquisition cost by acquisition channel.

### Interactive Filters

- City Tier
- Brand
- Order Date

## 8. Key Business Insights

- Referral and Organic acquisition channels demonstrate stronger repeat customer rates than Instagram Influencer and Google Ads.
- Customers receiving the 40% welcome offer show a considerably lower repeat customer rate.
- Skincare customers demonstrate stronger repeat purchasing behavior than makeup customers.
- Marketing performance should be evaluated using customer retention alongside acquisition cost.
- Promotional campaigns should be assessed based on long-term customer value, not only initial purchases.

## 9. Business Recommendations

- Evaluate marketing channels based on both acquisition cost and repeat purchasing behavior.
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
├── Images/
│   ├── nykaa-banner.png
│   ├── repeat_rate_by_channel.png
│   ├── repeat_rate_by_welcome_offer.png
│   └── repeat_rate_by_category.png
│
└── README.md
```

## 13. Skills Demonstrated

- Business problem identification
- Hypothesis-driven analysis
- Exploratory Data Analysis (EDA)
- Data preparation and transformation
- Power Query
- Data modeling
- DAX calculations
- KPI development
- Customer acquisition analysis
- Customer retention analysis
- Interactive dashboard development
- Business insight generation

## 14. Project Outcome

Evaluated three business hypotheses using customer and order data and developed an interactive Power BI dashboard to understand customer acquisition, promotional offers, and repeat purchasing behavior.

The analysis identified differences in customer retention across marketing channels, welcome offers, and product categories, providing insights to support better marketing and customer retention strategies.

---

<p align="center">
  **Thank you for exploring this project!**
</p>
