# Crime-Analysis-Report-Dashboard
Developed interactive Power BI dashboards to analyse crime patterns, locations, and temporal trends, supporting data-driven decision-making for crime prevention.

Objective
The goal of this project was to create an interactive Crime Analytics Dashboard that helps law enforcement agencies, analysts, and city administrators understand crime patterns, geographic hotspots, and temporal trends. The dashboard supports effective crime prevention, resource allocation, and strategic decision-making.

🛠️ Tools & Technologies

Power BI Desktop
Geo-Mapping (Filled Maps, ArcGIS, Shape Maps)
Power Query for Data Preparation
DAX for Measures & Calculations
Data Modelling (Star Schema)
Live / Scheduled Data Refresh


Step-by-Step Process

1️⃣ Data Import & Cleaning:

Loaded crime data from multiple sources (CSV, SQL database, or API-based feeds).

Cleaned the dataset by:
Removing duplicates,
Standardising date/time formats,
Normalising crime categories,
Handling null or corrupted location values,
Built a reliable dataset ready for modelling and analytics.

2️⃣ Data Modelling & Transformation

Designed a logical data model with fact tables (crime incidents) and dimension tables (crime type, location, time).

Created DAX measures for:

Total crimes

Arrest rate

Year-over-Year (YoY) change

Crime severity segmentation

Optimised the model to support drill-through and interactive filtering.

3️⃣ Dashboard Design & Development:

Built multiple analytical views inside Power BI, including:

Geospatial Crime Mapping

Used geocoded data to identify hotspot locations.

Created interactive crime density maps to highlight high-risk zones.

⏱️ Temporal Analysis

Hour-of-day, day-of-week, and month-by-month breakdown.

YoY trend comparisons to identify peak crime periods.

📊 Crime Category Insights

Breakdown of violent vs. non-violent crime categories.

Top 10 most frequent crime types and contributing factors.

👮 Arrest vs. Non-Arrest Comparative Analysis

Benchmarked arrest outcomes against total incidents.

Provided insights into law enforcement effectiveness in different regions.

4️⃣ Reporting & User Experience Enhancements

Added slicers for crime type, location, date range, and severity.
Included KPI cards for at-a-glance insights.
Configured tooltips, bookmarks, and drill-through pages for deeper exploration.
Enabled scheduled refresh to support near-real-time crime monitoring.

📈 Key Results & Impact

Provided law enforcement agencies with instant access to crime hotspots, improving patrol planning and resource optimisation.
Identified high-risk locations and time periods, enabling proactive crime prevention strategies.
Delivered measurable improvements in situational awareness, strategic planning, and public safety reporting.
Equipped analysts with a scalable, interactive platform for ongoing crime trend analysis.
