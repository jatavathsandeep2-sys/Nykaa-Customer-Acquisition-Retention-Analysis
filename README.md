<p align="center">
  <img src="Images/nykaa-banner.png" alt="Nykaa Customer Analytics Banner" width="100%">
</p>

# Nykaa Customer Acquisition and Retention Analysis

**Power BI · Power Query · DAX · Data Modeling · Hypothesis-Driven Analysis**

A Power BI project that examines which customers come back to buy again, based on their acquisition channel, welcome offer and product category.

## Key Findings

| # | Hypothesis | Result | Evidence (repeat customer rate) |
|---|---|---|---|
| H1 | Influencer-acquired customers return less often than others | **Partially supported** | Influencer 30.6%, below Referral (39.9%) and Organic (35.0%), above Google Ads (21.0%) |
| H2 | The 40% welcome offer attracts one-time buyers | **Supported** | 40% off: 15.5%, 20% off: 33.6%, No offer: 45.6% |
| H3 | Skincare buyers return more often than makeup buyers | **Supported** | Skincare 55.6%, Makeup 30.4% |

## Dataset

Analysis period: **June 1 – October 31, 2026**

| File | Records | Description |
|---|---:|---|
| `Customers.csv` | 2,000 | Customer details, acquisition channel, city tier, age group, welcome offer |
| `Orders.csv` | 3,028 | Customer and product IDs, quantity, discount, order type |
| `Products.csv` | 29 | Product name, brand, category, MRP |
| `Channels.csv` | 4 | Channel type, campaign details, marketing spend |

## Approach

1. **ETL:** Imported the four CSV files and checked column structure, data types and completeness in Power Query.
2. **Data modeling:** Connected the tables using customer and product IDs.
3. **EDA:** Explored customer distribution, order frequency, category purchases and acquisition cost.
4. **DAX:** Built KPI and business metric calculations.
5. **Dashboard:** Visualized the results in an interactive Power BI report.

## Hypothesis Analysis

### H1: Acquisition Channel

![Repeat customer rate by acquisition channel](Images/repeat_rate_by_channel.png)

Influencer marketing does not have the weakest retention. Google Ads does.

### H2: Welcome Offer

![Repeat customer rate by welcome offer](Images/repeat_rate_by_welcome_offer.png)

Customers who received 40% off had the lowest repeat rate of the three groups.

### H3: Product Category

![Repeat customer rate by product category](Images/repeat_rate_by_category.png)

Skincare buyers had a higher repeat rate than makeup buyers. Customers who bought from both categories may be counted in both groups.

## Dashboard

**KPIs:** Sales, New Customers, Repeat Customers, Repeat Rate, Customer Acquisition Cost (CAC)

**Visuals:**
- Repeat rate by acquisition channel and welcome offer
- Orders by product category and order type
- CAC by acquisition channel

**Filters:** City Tier, Brand, Order Date

<!-- Add a dashboard screenshot here: ![Dashboard](Images/dashboard.png) -->

## Recommendations

- Judge marketing channels on both CAC and repeat rate.
- Test a smaller welcome offer against the 40% offer and compare repeat rates.
- Try replenishment reminders or bundles to improve makeup retention.
- Study skincare reorder patterns to find more repeat-sale opportunities.

## Limitations

- The results show associations, not proof of cause.
- Customers acquired late in the period had less time to place a second order.
- Differences between groups were compared descriptively, without statistical significance tests.

## Repository Structure

```text
Nykaa-Customer-Acquisition-Retention-Analysis/
├── Dataset/
│   ├── Channels.csv
│   ├── Customers.csv
│   ├── Orders.csv
│   └── Products.csv
├── PowerBI/
│   └── Nykaa project dashboard.pbix
├── Images/
│   ├── nykaa-banner.png
│   ├── repeat_rate_by_channel.png
│   ├── repeat_rate_by_welcome_offer.png
│   └── repeat_rate_by_category.png
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Open `PowerBI/Nykaa project dashboard.pbix` in Power BI Desktop.
3. If the data does not refresh, update the CSV file paths under **Transform data → Data source settings**.

## Author

**Jatavath Sandeep**
[GitHub](https://github.com/jatavathsandeep2-sys) ·
