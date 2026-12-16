# BlinkIT Data Issues Found and Handling

1. **Missing Item Weight:** 1,463 nulls, all from OUT027 and OUT019. Filled from the same Item Identifier where another weight existed; four items without any observed weight used the Item Type median. Added `Item Weight Imputed`.
2. **Inconsistent Fat Content:** LF/low fat standardized to Low Fat; reg to Regular. NC products recoded to Non-Edible.
3. **Inconsistent Outlet Size:** OUT010, OUT017, and OUT045 had multiple sizes. Standardized each to its most frequent observed size and retained the original `Outlet Size`. Outlet Type, Location Tier, and Establishment Year were verified as one-to-one per outlet.
4. **Invalid Visibility:** 526 zero values treated as missing and replaced with item-level mean or Item Type mean. Added `Item Visibility Imputed`.
5. **Visibility Outliers:** 144 IQR outliers retained because they are valid observed display shares.
6. **Suspicious Ratings:** Ratings were not changed. The 4.0 pile-up is flagged as a possible default-value issue, so rating conclusions are directional.
7. **Duplicates:** No fully duplicate rows and no duplicate Item Identifier + Outlet Identifier pairs. Repeated item codes across outlets are expected.
8. **Sales Outliers:** No IQR outliers on Sales.
9. **Feature engineering:** Added Item Category, Outlet Age, Visibility Bin, Weight Bin, Rating Band, and imputation flags.
