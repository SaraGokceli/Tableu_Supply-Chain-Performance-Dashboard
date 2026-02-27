# Tableu_Supply-Chain-Performance-Dashboard
Supermarket Sales end to end logistics and profitability analysis using Tableau Public
An end-to-end data visualization project focused on delivery efficiency and profit margins for a retail giant.

## 🚀 Live Interactive Dashboard
[![Tableau](https://img.shields.io/badge/Tableau-View_Interactive_Dashboard-orange?style=for-the-badge&logo=tableau)]([YOUR_TABLEAU_PUBLIC_LINK_HERE](https://public.tableau.com/views/SupplyChainPerformanceDashboard_17721697159790/SupplyChainPerformanceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))
---

## 📊 Project Overview
This project analyzes a retail dataset to uncover insights into delivery performance and financial health. The analysis is divided into three key areas:
1. **Sales & Profit Trends:** Dual-axis time-series analysis.
2. **Profitability Deep-Dive:** Heatmap analysis of categories and shipping modes using calculated fields.
3. **Logistics Performance:** Geographic mapping of average delivery delays across the US.

## 🛠 Key Features & Calculations
- **Profit Ratio:** Custom calculated field: `SUM([Profit]) / SUM([Sales])`
- **Shipping Delay:** Calculated using DATEDIFF: `DATEDIFF('day', [Order Date], [Ship Date])`
- **Dynamic Filtering:** Integrated "Apply" button filters for Segment, Ship Mode, and Order Date.
- **Synchronized Dual-Axis:** Standardized scales for direct comparison between Revenue and Profit.
  
## 📸 Dashboard Preview
[![Click to view the interactive dashboard](Supply Chain Performance Dashboard.png)](https://public.tableau.com/views/SupplyChainPerformanceDashboard_17721697159790/SupplyChainPerformanceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
## 🧰 Tech Stack
- **Data Visualization:** Tableau Public
- **Data Cleaning/Formatting:** Microsoft Excel (Locale adjustment & CSV formatting)
- **Data Source:** Sample Superstore Dataset

## 💡 Key Findings
* **Delivery Bottlenecks:** Identified specific states where the average delivery time exceeds the 4-day target.
* **Profitability:** Noticed high sales volume in certain sub-categories that surprisingly yield low or negative profit margins.
* **Shipping Correlation:** Analyzed how different shipping modes (Standard vs. First Class) impact overall profitability.

---
*Created as part of a Data Analytics Mentorship Program.*
