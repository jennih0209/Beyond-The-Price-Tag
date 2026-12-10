# Beyond the Price Tag: Skincare Satisfaction Across Sephora and Amazon

This repository contains our analysis of whether more expensive skincare products actually earn better customer feedback, using about **1.09 million Sephora reviews (2008–2023)** and **about 0.7 million Amazon beauty reviews**. We also identify which products and categories Sephora should consider featuring.

## Deliverables
* **Analysis Notebook:** [`B04-Beyond-The-Price-Tag.ipynb`](B04-Beyond-The-Price-Tag.ipynb)
* **Live Website:** [Price vs. Love: Beyond the Price Tag](https://beyond-the-price-tag.vercel.app/) (https://beyond-the-price-tag.vercel.app/)
* **Interactive Dashboard:** [B04 Sephora Skincare Pulse (Tableau Public)](https://public.tableau.com/app/profile/dylan.rubinstein/viz/B04-Sephora-Skincare-Pulse/Pulse)
* **Interactive Environment:** (https://colab.research.google.com/drive/1WYHJtzPwDZTuloCvNtEtdmUHaMKIyaoW)

---

## Business Problem & Motivation
Many shoppers believe that "you get what you pay for" with skincare. If that were true, Sephora could simply push its premium products. Our earlier Team Assignment found that the price effect is small and changes by category, so in this phase we look at **where** price actually matters, **whether** that still holds once we handle data problems, and **what** Sephora should promote instead. The analysis is built for Sephora category managers (premium placement), merchandising (which products to feature) and marketing (how to talk about value).

**Core Research Question:** *Which skincare products should Sephora feature, and in which categories do premium products actually receive better feedback?*

---

## Data & Methodology
* **Primary Data Source:** [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) (nadyinky, Kaggle; collected from sephora.com in March 2023): 6 CSV files, 8,494 products and ~1.09M reviews, joined on `product_id`.
* **Supporting Data Source:** [Amazon Reviews 2023, `All_Beauty`](https://amazon-reviews-2023.github.io/) (McAuley Lab, UC San Diego): 2 JSONL files, 694,252 cleaned reviews, joined on `parent_asin`. The two retailers share no product key, so they are compared at the **brand level** (Sephora `brand_name` = Amazon `store`).
* **Pipeline:** Raw files loaded into **Google BigQuery** and cleaned with one `CREATE OR REPLACE TABLE ... AS SELECT` per table, so the raw `_raw` tables stay intact.
* **Key Definitions:**
  * **Price Bands:** under $25, $25–$59, and $60+, compared within eight comparable skincare categories.
  * **Premium-Price Gap:** $60+ products must beat under-$25 products in the same category by at least **0.10 stars and 3 percentage points recommended**, with at least 5 products and 30 reviews in each group.
  * **"Proven Performers":** products with **100+ rated reviews, an average rating of 4.5+, and 90%+ recommending** (based on 30+ recommendation answers).
* **Robustness Checks:** product-weighted vs. review-weighted comparisons, removing minis and duplicate reviews shared between a mini and its full size (Q9), and same-brand price comparisons (Q10).
* **New Questions (Final Phase):**
  * **Q8:** Do brands sold on both Sephora and Amazon get the same ratings on both sites?
  * **Q9:** Does the premium result hold without minis and with each shared review kept on one listing?
  * **Q10:** Inside the same brand, do pricier products get better ratings?
  * **Q11:** Where do the proven performers sit by price, and which affordable ones should we feature?

---

## Key Findings
1. **Price Is a Weak Guide to Customer Satisfaction:**
   * Average ratings rise only slightly across price bands: **4.25 → 4.30 → 4.34 stars**, and recommendation rates rise from **81.2% to 85.9%**.
   * The correlation between price and average product rating is just **r = 0.091** across 1,589 eligible products.
2. **The Premium Gap Exists in Only a Few Categories:**
   * **Eye Care, Cleansers and Treatments** meet our premium-gap criteria under both weighting approaches and still pass after removing minis and duplicate shared reviews.
   * **Masks and Moisturizers** qualify only when each product gets equal weight, and premium sunscreens are actually rated **lower** than affordable ones.
3. **Within the Same Brand, Pricier Products Are Barely Better Rated:**
   * Comparing cheaper and pricier products inside the same brand, the more expensive products score only **+0.047 stars** higher on average.
4. **322 Proven Performers, Including Affordable Picks:**
   * **322 of 1,246** eligible products pass our quality screen (101 in Treatments), including **32 products under $25** across seven categories.
5. **Sephora and Amazon Customers Disagree:**
   * Across the **25 brands** sold on both sites, average ratings are **4.23 on Sephora vs. 4.03 on Amazon**, and the two sites' brand ratings are only weakly correlated (**r = 0.11**).

---

## Strategic Recommendations for Stakeholders
* **For Merchandising:** Test featured placements for products on the proven-performer shortlist against current featured products, after checking inventory, prices and returns.
* **For Category Managers:** Start controlled premium-placement tests in **Eye Care, Cleansers or Treatments**, the categories where the premium gap held up across every approach.
* **For Marketing:** Try **value badges** on affordable proven performers (under $25) to highlight products customers love that don't require a premium price.
* **For Analytics Teams:** Base Sephora placement decisions mainly on **Sephora's own reviews**, since Amazon ratings for the same brands tell a different story.

*Note: these findings describe past reviews (a March 2023 snapshot). They do not show that a higher price or a different placement causes better results.*

---

## Tech Stack
* **Data & Languages:** Google BigQuery (SQL), Python, Google Colab, Google Cloud Storage
* **Visualization:** Tableau (dashboard), web front end hosted on Vercel
* **Team B04:** Grace Wong, Pushan Parihar, Jenniffer Hierro Cruz, Dylan Rubinstein, and Anna Zvanskaya
