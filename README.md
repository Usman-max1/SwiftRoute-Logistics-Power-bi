# SwiftRoute Logistics Dashboard | Power BI

## Project Overview
SwiftRoute Logistics Dashboard is an interactive Power BI project designed to monitor and analyze logistics operations. It provides insights into order performance, delivery efficiency, drivers, hubs, and vehicle utilization.

The dashboard allows users to explore operational performance through interactive slicers and compare monthly results.

## Dashboard Preview

### 1. Overview
[Overview Dashboard](assets/01-overview-dashboard.png)

### 2. Drivers Overview
[Drivers Dashboard](assets/02 drivers-overview.png)

### 3. Hubs Overview
[Hubs Dashboard](assets/03-hubs-overview.png)

### 4. Vehicles Overview
[Vehicles Dashboard](assets/04-vehicles-overview.png)

## Dashboard Pages

### 1. SwiftRoute Logistics Dashboard
Provides an overall view of logistics performance through:
- Total Orders
- On-Time Delivery Rate
- Customer Satisfaction (CSAT)
- Average Delivery Time
- Hub Capacity and Performance
- Driver Performance
- Vehicle Utilization

**Monthly KPI Comparison:**
- Selected Month: Displays results for the selected Year and Month.
- PM (Previous Month): Displays the previous month's results.
- MoM: Shows the percentage change compared with the previous month.

For example, selecting February 2024 displays February results, compares them with January 2024, and calculates the MoM change.

### 2. Drivers Overview
Analyzes driver performance through:
- Total Number of Drivers
- Experience vs. Rating
- Drivers with Most Delays
- Individual Driver Profile
- Monthly Order Trends

### 3. Hubs Overview
Monitors hub operations and efficiency through:
- Total Number of Hubs
- Orders Processed vs. Hub Capacity
- Hub Performance Ranking
- Daily Order Processing Time

### 4. Vehicles Overview
Analyzes fleet utilization and maintenance through:
- Total Number of Vehicles
- Active vs. Maintenance Vehicles
- Orders by Vehicle Model
- Vehicle Age vs. Breakdowns
- Breakdowns by Vehicle Code
- Breakdowns by Vehicle Model
- Orders by Vehicle Type

## Interactive Features
- Year and Month slicers for dynamic monthly analysis.
- Previous Month (PM) and Month-over-Month (MoM) comparisons.
- Driver selection for individual performance analysis.
- Vehicle Type and Vehicle Status filters.
- Interactive charts and cross-filtering across dashboard visuals.

## Tools Used
- Microsoft Power BI
- DAX
- Power Query

## Project Structure
- `README.md` – Project overview and dashboard documentation.
- `INSIGHTS_REPORT.md` – Key business insights and recommendations.
- `assets/` – Dashboard screenshots.
- `.pbix` – Power BI project file.
