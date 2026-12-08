E-Commerce Merchant Performance Analysis : 
        A data analysis project on **958 e-commerce merchants**: where sales come from, what drives performance, and what can be done to grow profit. The project includes data cleaning, exploratory analysis, merchant segmentation and a client-ready report
## Overview
| Item | Detail |
|---|---|
| Dataset | E-commerce merchant insights (958 merchants, 13 variables) |
| Unit of analysis | One row per merchant |
| Key variables | Listed products, units sold, product prices, discount, ratings, rating counts, urgency messaging |
| Goal | Find the main drivers of sales and recommend actions to increase profit |
| Deliverables | 4-page client report and a detailed 13-page analysis report |
## Key Findings
| # | Finding | Evidence |
|---|---|---|
| 1 | **Sales are concentrated** in a small group of merchants | Top 20% of merchants (191) generate **77.7%** of units sold |
| 2 | **Deep discounts do not pay off** | Merchants with a discount over 70% sell the least on average (6,086 units vs 7,687 in the 31-70% band) |
| 3 | **Urgency messaging is linked to higher sales** | 9,346 average units with urgency vs 5,593 without (+67%), with no drop in rating |
| 4 | **Most merchants are small** | 66% sell a single product; typical (median) sales are 1,000 units vs an average of 7,124 |
| 5 | **More products raise total sales, not per-product sales** | Per-product sales stay at roughly 3.8k to 4.6k units across portfolio sizes |
| 6 | **Review volume matters more than rating score** | Correlation with units sold: rating count 0.297, rating score 0.095 |
 **Report Preview (Page by Page)**

### Page 1: Summary

**4 key numbers:** 958 merchants analysed | 77.7% of sales from the top 20% | 66% sell only 1 product | +67% average units for merchants using urgency tactics

**Executive summary:** 958 merchants were analysed. The data had no duplicates, and 59% blank urgency values were set to 0. The three most important queries are shown with charts and the rest in tables.

**Main findings**
1. **Sales depend on a small group.** The top 20% of merchants (191) generate 77.7% of units sold. A typical merchant sells 1,000 units, while the average is 7,124.
2. **Very deep discounts do not help.** Merchants discounting over 70% sell the least (6,086 units on average); the 31-70% band performs best (7,687).
3. **Urgency messaging is linked to higher sales.** Users average 9,346 units vs 5,593 for non-users, with no drop in rating. A controlled test is needed to confirm.
4. **Growth comes mostly from more products.** 66% sell a single product, and merchants with 2-3 products sell nearly twice as much in total.
5. **Review volume matters more than rating score** (correlation 0.30 vs 0.10).

**Data notes:** 34% of merchants show a negative discount (looks like a placeholder, grouped with "no discount"); two discount columns are identical; units sold are often rounded; revenue is estimated; no cost data exists, so profit effects are directional.

### Page 2: Query 1 and Query 2 (with charts)

**Query 1: Sales concentration.** *Who generates the sales?*
- Charts: top 10 merchants by estimated revenue, and the top 20% share (77.7%).
- The top 20% (191 merchants) account for 77.7% of units sold, close to the 80/20 rule.
- The top 10 merchants hold 14.8% of estimated revenue; the largest holds 1.96%. No single merchant dominates.
- **Takeaway:** losing a few top merchants would hurt far more than losing many small ones, so retaining the top tier is the first priority.

**Query 2: Discount impact.** *Do higher discounts lead to higher sales and ratings?*
- Charts: average and median units sold by discount tier, and merchants per tier.
- Over 70% discount: lowest average sales (6,086), about 21% below the Medium band (7,687). Rating stays near 4.04 in every tier.
- **Takeaway:** deep discounts cut margin without adding volume. Favour the 31-70% band and treat discounts above 70% as planned clearance only.

### Page 3: Query 3 and Other Results

**Query 3: Urgency tactics.** *Do merchants using urgency messages sell more?*
- Charts: units sold and average rating, with and without urgency.
- 391 merchants (41%) use urgency: 9,346 average units vs 5,593 (+67%). The median gap is smaller (1,300 vs 1,000), so large merchants lift the average.
- Larger merchants also use more urgency, so this is an association, not proven cause.
- **Takeaway:** low-cost and promising; run an A/B test for 4 to 6 weeks.

**Other query results (tables)**

| Query | Result |
|---|---|
| **4. Portfolio size** | Single (635 merchants, 4,638 avg sales), Small 2-3 (248, 8,701), Medium 4-10 (73, 22,052), Large 10+ (2, 56,400). More products raise total sales, but per-product sales stay flat. |
| **5. Correlation with units sold** | Rating count +0.297 (strongest), rating score +0.095, urgency text rate +0.007, average discount -0.028, mean product price -0.069. |
| **6. Special merchants** | **Hidden Gems:** 27 merchants (rating above 4.3, 100 units or less); feature them in search and campaigns. **High-Volume Risk:** 10 merchants (20,000+ units, rating below 3.9); run a quality review with a target rating of 4.0. |

### Page 4: Recommendations

| # | Action | Impact | Effort |
|---|---|---|---|
| **1** | Protect and grow the top 20% merchants with account managers and priority support | High | Medium |
| **2** | Cap discounts under 70%; favour the 31-70% band | High | Low |
| **3**| A/B test urgency messaging for 4-6 weeks | Medium-High | Low |
| **4** | Help single-product merchants add a 2nd and 3rd product | High | Medium |
| **5** | Automate post-purchase review requests | Medium | Low |
| **6** | Promote the 27 Hidden Gems | Medium | Low |
| **7** | Fix quality at the 10 High-Volume Risk merchants | Medium-High | Medium |
| **8** | Verify discount data and add cost, margin and date fields | Foundation | Low |

**KPIs to track:** share of sales from the top 20% merchants, share of merchants above 70% discount, average products per merchant, review count per merchant, and merchants with 20k+ units and rating below 3.9.

**Limitations and next steps:** findings show association, not cause, so confirm them with pilots. Cost, returns and date data are missing, so profit and trends cannot be measured yet. Next, confirm the meaning of negative discounts and blank urgency values, add margin and date data, then repeat the analysis on profit.

## Recommendations

**1**. Protect and grow the top 20% of merchants with account managers and priority support.
**2**. Keep discounts below 70% and favour the 31-70% band.
**3**. A/B test urgency messaging for 4 to 6 weeks before wider rollout.
**4**. Help single-product merchants add a second and third product.
**5**. Automate post-purchase review requests to grow review volume.
**6**. Promote the 27 "Hidden Gem" merchants (rating above 4.3, 100 units or less).
**7**. Run a quality recovery plan for the 10 "High-Volume Risk" merchants (20,000+ units, rating below 3.9).
**8**. Verify discount data and add cost, margin and date fields so profit can be measured.

## Methodology

1. **Data profiling:** rows, columns, duplicates and missing values were checked before and after cleaning.
2. **Cleaning:** no duplicate rows were found. Blank urgency values (59.2%) were set to 0, assuming the merchant did not use urgency messaging.
3. **Exploratory analysis:** summary statistics, anomaly checks (negative and zero values), correlations and category breakdown.
4. **Business analysis:**
   - Revenue estimate (units sold x mean product price) and market share
   - Pareto (80/20) analysis
   - Product portfolio efficiency by number of products
   - Discount tier comparison
   - Urgency tactics comparison
   - Merchant segmentation (Hidden Gems and High-Volume Risk)
5. **Reporting:** charts and a client-ready PDF report.

## Repository Structure

```
ecommerce-merchant-analysis/
├── README.md
├── reports/
│   ├── E-Commerce_Client_Report_4pages.pdf        # Short report for clients
│   └── E-Commerce_Merchant_Analysis_Report.pdf    # Detailed 13-page report
└── images/
    └── page-1.png ... page-4.png                  # Report previews used in this README
```

## Limitations

- **No cost or margin data.** Revenue is estimated, so profit effects are directional only.
- **Association, not causation.** Findings on urgency, discounts and portfolio size should be confirmed with controlled tests.
- **Data quality.** 34% of merchants have a negative discount, which looks like a placeholder value and was grouped with "no discount". The two discount columns are identical. Units sold are often rounded.
- **No time dimension.** Trends and seasonality cannot be assessed.

## Tools Used

Python, Sql , pandas, matplotlib, Seaboren , libraries 

## Next Steps

- Confirm the meaning of negative discounts and blank urgency values with the data owner.
- Add cost, margin, returns and date data, then repeat the analysis on profit.
- Run pilots for urgency messaging, discount limits and Hidden Gem promotion.
- Build a segmentation or regression model once data quality is fixed.

## Author

**[Muhammad Hamza]**
Aspiring Data Analyst
[**Email**](muhammadhamza47301@gmail.com)
