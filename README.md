# EcomSalesAnalysis
# E-commerce Sales Analysis and Optimization Project

## 1. Project Overview

This project aims to analyze e-commerce sales data to identify key trends, performance bottlenecks, and opportunities for revenue enhancement and customer satisfaction improvement. Through a structured approach involving data cleaning, exploratory data analysis, hypothesis testing, and deep-dive investigations, we have formulated concrete, actionable strategies with estimated Returns on Investment (ROI).

## 2. Data Source and Initial Processing

**Data:** The analysis is based on three primary datasets: `Train.csv`, `Test.csv`, and `Sample_Submission.xlsx`, contained within `/content/archive (1).zip`. These files were extracted into the `/content/extracted_data/E-Commerce_Participants_Data` directory.

**Initial Checks:**
*   **`Sample_Submission.xlsx`:** Contains `Selling_Price` (1051 entries, `float64`), all non-null, with prices ranging from ~198 to ~49258.
*   **`Test.csv`:** Contains 7 columns (1051 entries), including `Product`, `Product_Brand`, `Item_Category`, `Subcategory_1`, `Subcategory_2` (all `object` types), `Item_Rating` (`float64`), and `Date` (`object`). All columns are non-null.
*   **`Train.csv`:** Contains 8 columns (2452 entries), identical to `Test.csv` but also includes `Selling_Price` (`float64`). All columns are non-null.

## 3. Data Cleaning and Preprocessing

1.  **Date Conversion:** The `Date` columns in both `Train` and `Test` DataFrames were converted from `object` to `datetime64[ns]` format (`%d/%m/%Y`).
2.  **Duplicate Handling:** No duplicate rows were found in either `Train` or `Test` DataFrames.
3.  **Categorical Standardization:** Categorical features (`Product`, `Product_Brand`, `Item_Category`, `Subcategory_1`, `Subcategory_2`) were standardized by converting them to lowercase and removing leading/trailing whitespace to ensure consistency.
4.  **Numerical Feature Review:** `Item_Rating` was confirmed to be within the expected 1-5 range for both datasets. `Selling_Price` in the `Train` DataFrame showed a very wide range (33.0 to 116289.0), indicating potential outliers or high-value premium products, suggesting further investigation was needed.

## 4. Hypothesis Definition and Formulation

Based on initial data characteristics, two main hypotheses were formulated:

**Hypothesis 1: Specific `Item_Category` or `Product_Brand` products exhibit significantly low average `Selling_Price` or `Item_Rating`, indicating opportunities for revenue improvement or quality enhancement.**

**Hypothesis 2: `Selling_Price` and `Item_Rating` show clear temporal trends (e.g., seasonality, long-term trends), which can be leveraged for sales strategy and customer satisfaction management.**

## 5. Exploratory Data Analysis (EDA) and Visualization

### Hypothesis 1: Category & Brand Performance

*   **Item Category Performance:**
    *   `jewellery`, `furniture`, and `automation robotics` showed the highest average selling prices.
    *   `clothing` and `bags wallets belts` had lower average selling prices and often lower average ratings.
    *   Box plots revealed significant variance in `Selling_Price` across categories (log-scaled), with some categories showing wide spreads (`automation robotics`, `furniture`) and others narrower (`clothing`).
    *   `Item_Rating` distributions showed most categories centered around 3-4, with `home improvement` and `home decor festive needs` having higher median ratings.
*   **Product Brand Performance (Top 10):**
    *   Brands like `b-1517`, `b-2307`, `b-405` showed very high average selling prices.
    *   Brand `b-3078` displayed a consistently high average item rating with moderate selling prices, suggesting strong customer satisfaction for a value-for-money proposition.

### Hypothesis 2: Temporal Trends

*   **Yearly Trends:**
    *   Average `Selling_Price` fluctuated, peaking around 2017-2018, then declining.
    *   Average `Item_Rating` remained relatively stable year-over-year.
*   **Monthly Trends:**
    *   Average `Selling_Price` showed some monthly variations, with a slight increase in December (likely due to holiday sales).
    *   Average `Item_Rating` remained consistent across months.
*   **Day of Week Trends:**
    *   Both average `Selling_Price` and `Item_Rating` showed relatively consistent patterns across different days of the week, with no drastic fluctuations.

## 6. Deep Dive Analysis and Problem Identification

### Low-Performing Categories: `clothing` and `bags wallets belts`
*   **Subcategory Analysis:** Within `clothing`, `men s clothing` (e.g., `jeans`, `winter seasonal wear`) and `women s clothing` (e.g., `western wear`, `winter seasonal wear`) had varied average selling prices. Within `bags wallets belts`, `suitcases` showed high average selling prices, while `hand bags` and `backpacks` were lower.
*   **Specific issues:** `clothing` often presented lower `Item_Rating`s (1.0-2.5 range), confirming quality/satisfaction concerns.

### High-Rated, Moderate-Priced Brand: `b-3078`
*   **Category Composition:** Dominant in `clothing`, `footwear`, `beauty and personal care`, `watches`, and `kitchen dining`.
*   **Performance Comparison:** For `b-3078`, average `Selling_Price` within its main categories was generally lower than the overall category average, but `Item_Rating`s were comparable or slightly above. This reinforces its position as an affordable option maintaining competitive customer satisfaction.

### High-Revenue Categories: Yearly Trends
*   **Top 5 Categories by Selling Price:** `jewellery`, `furniture`, `clothing`, `computers`, `automotive`.
*   **Trend Analysis:** `jewellery` consistently maintained a very high average `Selling_Price`. The overall peak in 2017-2018 followed by a decline was influenced by diverse trends across these top categories, potentially due to shifts in high-value product introductions or market dynamics.

### "Sweet Spot" Products (High Price & High Rating)
*   **Definition:** Products in the top 10% for both `Selling_Price` (above $2,670.50) and `Item_Rating` (above 4.70).
*   **Characteristics:** Predominantly found in `jewellery` (12 products), `furniture` (5 products), and `computers` (3 products). Key brands include `b-1517`, `b-405`, `b-793`, and `b-2307`. These products represent successful offerings that command premium prices with high customer satisfaction.

## 7. Price-Rating Sweet Spot Analysis

### Scatter Plot Observations:
*   **Overall:** No strong linear correlation between `Item_Rating` and `Selling_Price`.
*   **High-Value Categories:** `jewellery`, `furniture`, `computers`, `automotive` showed higher `Selling_Price` clusters with good `Item_Rating`s (3.5-5.0).
*   **Low-Value Categories:** `clothing` and `bags wallets belts` had lower `Selling_Price` with some instances of low `Item_Rating` (1.0-2.5).
*   **"Sweet Spot" (Moderate Price, High Rating):** `beauty and personal care`, `home decor festive needs`, `footwear` showed good concentrations.
*   **Pricing Issues:** Scattered high-priced, low-rated items were observed, particularly in `jewellery` and `furniture`, indicating potential overpricing or specific product issues.
*   **Brand Performance:** `b-3078` reinforced its value image. `b-1517`, `b-2307`, `b-405` were associated with high prices and good ratings.

### Subcategory Detailed Comparison:
*   **Clothing:** `men s clothing` (`jeans`, `winter seasonal wear`) and `women s clothing` (`winter seasonal wear`) had varying average selling prices. `sports wear` showed high pricing potential.
*   **Jewellery:** `necklaces chains` and `earrings` subcategories had high average selling prices and generally high ratings, aligning with `jewellery` as a high-revenue category.

## 8. Concrete Improvement Proposals and ROI Evaluation

Four key proposals were developed based on the analysis, and their ROI was estimated:

1.  **Optimizing Promotions and Inventory Management based on Monthly Sales Trends**
    *   **Description:** Leverage the December sales increase with early and aggressive promotions (e.g., Black Friday/Cyber Monday). Implement advanced forecasting for popular items and collaborate with suppliers for optimal inventory.
    *   **Expected Sales Increase:** 3% increase of overall annual sales ($183,486.27)
    *   **Estimated Costs:** $35,000 (enhanced marketing, inventory system upgrades)
    *   **ROI:** **424.25%**
    *   **Justification:** Targets efficiency across the entire product catalog and capitalizes on identified seasonal demand, leading to foundational operational improvement.

2.  **Strategic Product Development and Pricing in High-Revenue Categories (`jewellery`, `furniture`, `computers`, `automotive`)**
    *   **Description:** Focus on new product introductions during peak buying seasons, utilize dynamic pricing for technology products, and invest in exclusive designs for high-value items.
    *   **Expected Sales Increase:** 7% increase for these categories ($312,415.67)
    *   **Estimated Costs:** $100,000 (market research, seasonal planning, dynamic pricing system)
    *   **ROI:** **212.42%**
    *   **Justification:** Targets significant revenue drivers by optimizing product lifecycle and pricing to capture maximum value.

3.  **Enhance and Expand the `b-3078` Brand Presence**
    *   **Description:** Focus on cost-effective brand expansion (e.g., new color/size variations of existing products). Implement low-cost cross-selling tactics and strengthen loyalty through personalized, minimal-cost campaigns.
    *   **Expected Sales Increase:** 10% increase for `b-3078` products ($53,717.40)
    *   **Estimated Costs:** $105,000 (new product development, cross-selling integration, loyalty programs)
    *   **ROI:** **-48.84%**
    *   **Justification (Re-evaluated):** Initial negative ROI suggests high costs relative to assumed sales increase. Re-evaluation needed to find more cost-effective strategies or adjust long-term expectations. However, leveraging strong customer trust remains strategically important.

4.  **Targeted Improvement for Low-Performing Subcategories (`clothing`, `bags wallets belts`)**
    *   **Description:** Conduct micro-level customer feedback analysis to pinpoint quality/design deficiencies. Prioritize improvements for specific products, re-evaluate supplier partnerships, and A/B test pricing adjustments. Focus marketing on improved features.
    *   **Expected Sales Increase:** 5% increase for these categories ($28,527.25)
    *   **Estimated Costs:** $90,000 (quality improvements, targeted marketing, pricing analysis)
    *   **ROI:** **-68.30%**
    *   **Justification (Re-evaluated):** Negative ROI indicates that the investment might not yield immediate significant financial returns. This is a long-term investment in brand reputation; start with small, measurable improvements to validate the approach.

## 9. Sales Promotion Actions for 'Sweet Spot' Products

For the identified 'sweet spot' products (high selling price, high item rating, predominantly `jewellery`, `computers`, `furniture`, and brands like `b-1517`, `b-405`):

### Promotion Ideas:
1.  **Exclusive Pre-order Campaigns:** For new premium arrivals, targeting loyal customers.
2.  **"Curated Collection" Bundles:** Themed bundles combining complementary high-value products.
3.  **Limited Edition Collaborations:** Partnering with designers/artists for unique, collectible items.
4.  **"White Glove" Delivery/Installation:** For high-value furniture and computer systems.
5.  **Personalized Styling/Consultation Services:** For jewellery selection or furniture advice.
6.  **Loyalty Tier Upgrades & Early Access:** Rewarding sweet spot purchases with elevated loyalty benefits.
7.  **"Trade-In & Upgrade" Programs:** For high-end computers.
8.  **Luxury Packaging:** Enhancing the unboxing experience for all sweet spot products.

### Marketing Channels:
*   **Email Marketing:** VIP/loyalty segments, personalized recommendations.
*   **Social Media:** Private groups, Instagram/Pinterest for visual showcasing.
*   **Luxury Lifestyle Publications:** Digital & Print for prestige and affluent reach.
*   **Website/E-commerce Platform:** Dedicated landing pages, product detail page placements.
*   **Influencer Marketing:** Partnering with luxury/niche influencers.
*   **PR & Media Outreach:** Generating editorial coverage.
*   **Dedicated Customer Service/Sales Team:** High-touch interactions.
*   **Online Booking Platforms/Live Chat:** For consultations.
*   **Direct Mail/Brochures:** For a truly premium feel.

### Success Metrics & Expected Impact:
Metrics are categorized under Sales Performance & Operational Efficiency, Sales Performance & Profitability, Customer Engagement & Brand Loyalty, and Customer Satisfaction & Product Quality Improvement. Key targets include:
*   **Sales Volume:** 15-20% increase during promotional periods.
*   **Revenue Growth:** 10-15% year-over-year in targeted categories.
*   **Gross Profit Margin:** 2-3 percentage point increase.
*   **Repeat Purchase Rate:** 5% increase for `b-3078`.
*   **Item Rating:** 0.5 point increase for low-performing subcategories.
*   **Stockout Rate:** 50% reduction for top-selling products.

## 10. Overall Business Impact and KGI Focus

This analysis and the resulting proposals directly target **revenue enhancement** through:
*   **Total Gross Merchandise Value (GMV):** Increased sales across all categories.
*   **Average Order Value (AOV):** Improved via cross-selling and high-priced product sales.
*   **Customer Lifetime Value (CLTV):** Enhanced by quality improvements and loyalty programs.
*   **Profit Margins:** Optimized through dynamic pricing and efficient inventory.

## Conclusion

The project provides a robust framework for understanding e-commerce performance and implementing data-driven strategies. Prioritizing initiatives with higher ROI, such as optimizing promotions/inventory and strategic product development in high-revenue categories, will drive immediate and significant financial gains. Re-evaluating and refining proposals with negative ROIs will be crucial for long-term strategic success and holistic business improvement.
