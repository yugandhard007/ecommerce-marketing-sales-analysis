# E-commerce Marketing & Sales Analytics

A full-year (2019) analysis of an online retailer: 52,924 transaction lines, 1,468 customers, and the company's marketing spend, coupons and tax tables. It answers **20 business questions** on acquisition, retention, coupons, products, marketing ROI, segmentation, cohorts, customer lifetime value (LTV) and pricing. Each finding is backed by a statistical test where one applies.

**Walk-through:** a short captioned tour of this case study ([full video](assets/walkthrough.mp4)).

![Walk-through](assets/walkthrough.gif)

![Python](https://img.shields.io/badge/Python-pandas_·_SciPy-3776AB?logo=python&logoColor=white) ![Stats](https://img.shields.io/badge/tests-t--test_·_ANOVA_·_Mann--Whitney-555)

## Key findings
| Area | Finding | So what |
|---|---|---|
| **Acquisition vs spend** | New-customer acquisition peaks in January (215) and falls through Q4, while marketing spend peaks in December (₹199K) | Q4 spend is buying retention, not acquisition. Rebalance it or measure it as retention spend |
| **Marketing ROI** | Monthly ROI (revenue over spend) ranges from 169% in June to **276% in July**. December is among the weakest at 180% | Move budget from December toward high-ROI months, and A/B test before cutting |
| **Revenue mix** | From April, existing customers drive a growing share of revenue. By July they out-earn new ones | Retention programmes have a measurable revenue base to protect |
| **Products** | Nest-USA earns about ₹2.7M from 21K units. Office sells 4× the units for ₹0.38M. All top-10 SKUs by revenue are Nest-USA | Revenue is concentrated in one premium line, which is a risk worth diversifying |
| **RFM segments** | Premium customers are **27.6% of customers but 63.8% of revenue** | Protect Premium with loyalty perks; nurture Gold, the largest segment at 31.8% |
| **Coupons** | Coupon orders are **₹22.9 lower** on average (t = −10.1). The gap holds under Welch's test, under Mann-Whitney (p ≈ 1e-35) and **within product categories (−₹21.7)** | Coupons cut basket value, so target them at categories where they lift volume |
| **Location / gender** | Location matters (ANOVA F = 3.11, p = 0.014; Washington DC is highest). Gender doesn't (p = 0.96) | Use location-level campaigns, not gender-targeted ones |
| **Delivery charges** | High-charge tiers have bigger orders (quantity F = 323, invoice value F = 576) | Bulk orders cause high charges, not the reverse. Use free-delivery thresholds for big baskets |
| **Tenure** | Newer customers buy more often per month than long-tenure ones (t = 11.4) | Early-life engagement fades, so add reactivation at months 3 to 6 |

| Marketing ROI by month | Cohort retention |
|---|---|
| ![ROI](assets/marketing_roi.png) | ![Cohorts](assets/cohort_retention.png) |

## Approach
1. **Data preparation:** joined five sources (sales, customers, coupons by month and category, tax by category, daily spend), fixed date types and discount formats, and computed invoice value as quantity × price × (1 + GST) − discount + delivery.
2. **Exploration by business question:** monthly acquisition and retention, new vs existing revenue, category and SKU performance, ROI, RFM scoring, monthly cohorts, and LTV by acquisition month.
3. **Hypothesis tests:** t-tests (coupon use, gender, tenure), one-way ANOVA (location, delivery tiers), plus robustness checks for the coupon effect.

## Run it
```bash
pip install -r requirements.txt
# put the five data files in data/ (see data/README.md)
jupyter notebook notebooks/ecommerce_marketing_sales.ipynb
```

## Limitations
- ROI attributes **all** monthly revenue to that month's spend. It's a ratio for comparing months, not a causal return.
- RFM segments are partly defined by spend, so "Premium earns most" is expected. The useful part is the size of the gap.
- The delivery and tenure effects are associations, not causes.

---
**Yugandhar Dhande** · [LinkedIn](https://www.linkedin.com/in/yugandhar-dhande/) · [GitHub](https://github.com/yugandhard007)
