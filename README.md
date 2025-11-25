<h2>Tourism Insights Dashboard – Power BI:</h2>
A data analytics project visualizing global tourism trends using Power BI, including insights on visitors, revenue, top locations, categories, and country performance. This dashboard helps decision-makers understand tourism patterns and identify high-value markets.

<h2>Project Overview:</h2>

This project analyzes a tourism dataset containing details like:

1)Countries

2)Locations

3)Visitors Count

4)Revenue

5)Categories

6)Ratings

7)Accommodation Types

<h2>The goal is to create a fully interactive dashboard that reveals:</h2>

✔ Top 7 visitors by location
✔ Top country by visitors
✔ Revenue by country
✔ Visitors by Category
✔ Rating by country
✔ Total revenue

🧩 Key Features of the Dashboard
🔹 Top KPI Cards (Top Section)

Total Visitors

Total Revenue

Visitors by Country

Total Locations

Average Rating

🔹 Middle Section Visuals

Top 7 Locations by Visitors (Interactive Bar Chart)

Visitors by Country (Table/Card with drill-down)

🔹 Bottom Section Visuals

Top 5 Locations by Visitors

Visitors by Category (Pie/Donut Chart)

Revenue by Country (Column Chart)

🔹 Slicers / Filters

Country

Category

Accommodation Type

Rating

Each slicer fully interacts with all visuals for dynamic exploration.

🛠 Tools & Technologies Used

Power BI Desktop

DAX (Data Analysis Expressions)

Power Query

Data Modeling & Visualization

📐 Important DAX Measures Used
➤ Total Visitors
TotalVisitors = SUM(tourism_dataset[Visitors])

➤ Total Revenue
TotalRevenue = SUM(tourism_dataset[Revenue])

➤ Top Country by Visitors
TopCountryVisitors = 
VAR TopCountry =
    TOPN(
        1,
        SUMMARIZE(
            tourism_dataset,
            tourism_dataset[Country],
            "TotalVisitors", SUM(tourism_dataset[Visitors])
        ),
        [TotalVisitors],
        DESC
    )
RETURN
    CONCATENATEX(TopCountry, tourism_dataset[Country], ", ")

➤ Visitors by Category
VisitorsByCategory = SUM(tourism_dataset[Visitors])

🗂 Dashboard Layout (Professional Structure)
======================
 TOURISM INSIGHTS DASHBOARD
======================

TOP → 5 KPI Cards
----------------------
| Total Visitors | Total Revenue | Visitors by Country | Locations | Avg Rating |

MIDDLE → 2 Main Charts
----------------------
| Top 10 Locations (Visitors) | Visitors by Country |

BOTTOM → 3 Supporting Charts
----------------------
| Top 5 Locations | Visitors by Category | Revenue by Country |

SIDE → Slicers
----------------------
| Country | Category | Accommodation Type | Ratings |

🎯 What You Will Learn from This Dashboard

How tourism varies across different countries

Which locations attract the most visitors

Revenue distribution across destinations

Category-wise tourism trends

How to build drill-down interactive visuals in Power BI

📁 Dataset

The dataset includes columns like:

Country

Location

Visitors

Revenue

Category

Accommodation Type

Rating

Location Count

Tourism Count

🚀 How to Use

Open .pbix file in Power BI Desktop

Explore visuals using slicers

Hover on charts for details

Click any bar or segment → dashboard filters dynamically

👤 Author

Abdul Rahman Mohamed Rafi
Power BI | Data Analyst | Dashboard Designer
