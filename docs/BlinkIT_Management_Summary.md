# BlinkIT Grocery Sales Analysis - Management Summary

## Snapshot

- **Records:** 8,523
- **Total Sales:** 1,201,681.49 (currency/units not stated)
- **Average Sales per record:** 140.99
- **Average Rating:** 3.97
- **Largest item type by total Sales:** Fruits and Vegetables
- **Top outlet by total Sales:** OUT035

## Findings

1. Sales totals are mainly shaped by record counts, so total Sales and average Sales per record must be read together. The largest item type by total Sales is **Fruits and Vegetables**; the weakest item type by average Sales per record is **Baking Goods**.
2. Data quality issues were material but fixable: **1,463** Item Weight values were missing and **526** zero-visibility values were treated as missing. No rows or Sales were changed.
3. No fully duplicate rows and no duplicate Item Identifier + Outlet Identifier pairs were found. Repeated Item Identifiers across outlets are expected product distribution, not duplication.
4. Visibility had 144 IQR outliers and was retained as valid observed variation. Sales had no IQR outliers.
5. Ratings were not changed. The concentration at 4.0 means rating-led decisions should be treated as directional and validated with richer feedback.

## Actions

1. Protect availability for the top item contributors and use cumulative-share results to set replenishment priorities.
2. Review Grocery Store outlets with a scorecard showing both total Sales and average Sales per record.
3. Run targeted assortment tests for low average-sales item types, beginning with categories that also have below-average ratings.
4. Use controlled display experiments to test visibility; the correlation analysis does not prove that visibility causes Sales.
5. Preserve the imputation flags and re-run sensitivity checks before using the cleaned fields in inventory or display decisions.

## Caveat

The data has no time dimension, profit/cost fields, promotions, traffic, or stated currency. It supports descriptive comparisons and prioritization, not profitability, seasonality, or causal conclusions.
