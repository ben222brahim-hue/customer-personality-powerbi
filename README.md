# Customer Personality Analysis: Power BI Dashboard

An interactive 3-page Power BI dashboard that analyses about 2,200 customers of a retail company to understand who they are, what they buy, and who responds to marketing campaigns.

## Business questions
1. Who are our customers (age, income, family situation)?
2. Where does the money come from (products and sales channels)?
3. Which customers respond to marketing campaigns, and which ones don't?

## Dataset
[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (Kaggle): 2,240 customers with demographics, spending by product category, purchases by channel, and responses to 6 marketing campaigns.

## What I did
**Data cleaning (Power Query)**
- Removed invalid marital status values and standardised the remaining categories
- Filtered out unrealistic records and missing values (2,240 rows reduced to 2,209)
- Checked data types and column profiles

**Calculated columns and measures**
- Age and Age Group, Income Group, Family Type (with / without children)
- Total Spend, Spend Segment (Low / Medium / High), Campaigns Accepted, Responded to Campaigns
- Measures: Total Customers, Campaign Acceptance Rate, Average Spend per Purchase
- Unpivoted the product and channel columns to compare categories in a single chart

## Dashboard pages
| Page | Question | Main visuals |
|---|---|---|
| 1. Who are our customers? | Customer profile | KPI cards, spend by age group and income group, family type, slicers |
| 2. Products and channels | Where does the money come from? | Spend by product, purchases by channel, average spend per purchase by age group |
| 3. Who responds? | Campaign response | Acceptance rate by spend segment, family type and income group |

<img width="1322" height="637" alt="image" src="https://github.com/user-attachments/assets/8cb91cf5-133d-49ff-9762-bfaef0aca532" />
<img width="1315" height="737" alt="image" src="https://github.com/user-attachments/assets/f546e96e-f157-4cc2-ba38-4a3373a22a1c" />
<img width="1318" height="735" alt="image" src="https://github.com/user-attachments/assets/374ecc50-7d01-430e-a276-7ed3c3d5664d" />

## Key findings
- Only about 30% of customers accepted at least one campaign.
- Acceptance rises steeply with income: about 79% in the 70k+ group, versus about 7% under 30k.
- Customers without children accept at about 60%, versus about 18% for customers with children.
## Recommendations
1. Focus the next campaign on high-income customers and customers without children, the most responsive groups.
2. Test a different offer or channel for lower-income families, whom current campaigns barely reach.
3. [One recommendation based on your Page 2 results.]

## Limitations
- Income and family situation overlap, so the gaps between groups may partly reflect each other.
- Customers who accept campaigns probably also spend more because of them, so the link between spending and response goes both ways.
- Some groups are small, so their rates are less reliable.

## Tools
Power BI Desktop, Power Query, DAX

## Files
- `customer-personality-dashboard.pbix`: the Power BI report
- `screenshots/`: images of the 3 pages
