Food Delivery Profitability Investigation

Which operational factors are linked to unprofitable food delivery orders?

Tools: Excel, Power Query, Power BI, DAX
Note: The data is simulated for portfolio purposes. It does not represent a real company.

Overview
About 100,000 orders across 10 cities, July 2025 to June 2026.

Workflow: Excel files → Power Query → Data model → DAX → Power BI dashboard → Recommendations

Business questions
1. What percentage of orders are unprofitable?
2. Is delivery distance related to profitability?
3. How does delivery cost change with distance?
4. Are peak-period orders less profitable?
5. Do delivery and preparation times differ for unprofitable orders?
6. Which cities and restaurants have higher unprofitable-order rates?

Data preparation
- Used five source tables: Orders, Customers, Restaurants, Delivery Partners and Operational Costs
- Removed duplicate orders, standardised text, set data types and checked for invalid values
- Filled missing preparation times with the restaurant's average; left missing ratings blank
- Created distance bands, peak status (12:00–14:00 and 19:00–22:00, ₹10 surcharge) and profitability status

Data model 
<img width="1717" height="768" alt="data_model" src="https://github.com/user-attachments/assets/22ae88ea-af23-4a46-beb3-aaac863d06a5" />

Orders is the central table, linked to Customers, Restaurants, Delivery Partners and Date. Operational Costs stays disconneted

Profit calculation
Profit = Revenue − Discount − Delivery Cost − Operational Cost
- Revenue: order value for delivered orders, zero for cancelled or failed orders
- Delivery cost: distance × cost per km
- Operational cost: platform cost + payment cost + peak surcharge

Dashboard
<img width="1427" height="795" alt="Profitibility_overview" src="https://github.com/user-attachments/assets/59813e1a-c3f5-4cd8-9b8f-5e9e9d7f0779" />
<img width="1434" height="806" alt="Profitibility_drivers" src="https://github.com/user-attachments/assets/3a52c121-bcc7-444c-87fb-9ef26fd4b4b8" />


Key findings
Total revenue was ₹38 million and total profit ₹25.87 million; 9.41% of orders were unprofitable.
| Measure | 0–2 km | 8+ km |
| Average delivery cost | ₹10.23 | ₹83.97 |
| Average profit | ₹284.50 | ₹210.08 |
| Unprofitable orders | 8.73% | 12.20% |
- Peak orders did slightly worse than non-peak: 9.96% vs 9.27% unprofitable.
- Delivery time, preparation time, order value and discount differed only slightly between profitable and unprofitable orders.

Recommendations
- Review delivery zones, pricing and order allocation for long distances.
- Investigate restaurants with higher unprofitable-order rates.
- Monitor capacity and costs during peak periods.
- Track cost, profit and unprofitable-order rate by distance band.

Limitations
- The data is simulated, and the findings show association, not causation.
- The profit formula is simplified: it treats order value as platform revenue and does not subtract food cost or restaurant payouts.
- Recommendations would need testing on real data.
