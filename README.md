# Where to Open a Restaurant in Bangalore: A Zomato Market Analysis

## The question
A first-time restaurant owner has a fixed budget and can choose only one area. Where should they open, what should they sell, and at what price?

## Recommendation
- **Area: Richmond Road.** Average rating 3.83 (city 3.63), typical cost for two ₹400.
- **Cuisine: test Rajasthani.** Rated 3.88 across 39 restaurants, with none listed on Richmond Road.
- **Price: about ₹400 for two.** It fits the budget and area. This band is crowded and averages 3.55, so food quality must set the restaurant apart.

## Dashboard
![Dashboard](dashboard.png)

## Data
[Zomato Bangalore Restaurants (Kaggle)](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants): 51,717 listings, 12,499 restaurants after removing repeats by name and address.

## Method
1. Cleaned ratings (`NEW` and `-` treated as missing) and cost (commas removed).
2. Kept one row per restaurant for counts and averages.
3. Compared online ordering, areas, cuisines and price bands.
4. Built the dashboard in Power BI.

## Other findings
- Restaurants with online ordering get more votes (median 55 vs 8), but ratings are similar (3.65 vs 3.59). This does not show that online ordering causes more votes.
- Ratings are clearly higher mainly at ₹1,000+ (4.03).

## Limits
- This is listing data, not orders or sales.
- There is no rent data, so rents must be checked before investing.
- No Rajasthani restaurant on Richmond Road may mean a gap, or a lack of demand.

## Tools
Python (pandas, matplotlib, seaborn) on Kaggle, and Power BI.
