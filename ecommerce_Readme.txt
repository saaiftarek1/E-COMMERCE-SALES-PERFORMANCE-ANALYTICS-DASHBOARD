E-COMMERCE SALES PERFORMANCE & ANALYTICS DASHBOARD
PROJECT DOCUMENTATION & README

================================================================================
DATASET OVERVIEW
================================================================================
* Sheet 1: Tele-Sales Data – 8,260 rows containing initial outreach, lead qualification, and meeting scheduling metrics.
* Sheet 2: Sales Data – 3,524 rows tracking finalized deals, revenue, and subscription details.

================================================================================
DATA CLEANING & PROCESSING
================================================================================

Sheet 1: Tele-Sales Data
-------------------------
* Date Error Correction: Handled chronological anomalies in the Communication Date (تاريخ التواصل) column by fixing instances where dates incorrectly preceded the baseline timeline.
* Empty Row Stripping: Isolated and removed 630 rows where all columns were completely blank except for the Unique Identifier/Code (الكود).
* Deduplication: Identified and eliminated 631 exact duplicate rows across all columns to ensure data integrity.

Sheet 2: Sales Data
--------------------
* Structural Realignment: Rearranged columns to bring the unique tracking identifier (الكود) to the first column (Column A) for optimized lookup functionality.
* Case Unification: Standardized text casing and formatting within the Category column to prevent duplicate category groupings.
* Time-Intelligence Modeling: Engineered new calculated columns for Year and Quarter to enable historical quarter-over-quarter sales calculations and Year-over-Year (YoY) growth analysis.

================================================================================
REPORT BREAKDOWN & KPIS
================================================================================
(Reflecting the timeline from January 12, 2023, to May 22, 2026)

Top-Level KPI Cards:
-------------------
* Total Leads: 8,105 potential customers contacted (إجمالي العملاء).
* Total Meetings: 3,524 qualified leads who successfully moved to the meeting stage (إجمالي الاجتماعات).
* Total Deals: 229 closed contracts/paying customers (إجمالي العقود). Calculated strictly where the "Done?" column equals "TRUE" and the Price is greater than 0.
* Leads to Meetings: 43.48% conversion rate from initial contact to a scheduled meeting.
* Meetings to Deals: 6.50% conversion rate from a scheduled meeting to a closed contract (Closer efficiency).
* Total Revenue: 1,005,791 cumulative financial generation, calculated exclusively when the Done status is "TRUE".
* Conversion Rate: 2.83% macro-conversion percentage tracking initial leads all the way to closed paying deals.
* Average Order Value (AOV): 4,392.10 average monetary value spent per closed transaction.
* Average Quarterly Growth: 1.9% average QoQ growth percentage, calculated after excluding the initial base quarter which was omitted as a baseline outlier.
* Total Subscription Months: 541 aggregate sum of all subscription periods sold.
* Average Subscription Period: 2.36 months mean length of active customer subscriptions.

================================================================================
MARKETING CHANNEL ANALYSIS
================================================================================
A comparative analysis tracking five primary acquisition channels: TikTok, Snapchat, Cold Outreach, Landing Pages, and Others to identify the most cost-effective and highest-yielding traffic sources across the following metrics:

* Total Leads & Leads Percentage (%)
* Meetings Scheduled & Conversion to Meeting (%)
* Total Deals Closed, Conversion to Deal (%), & Overall Conversion Rate (%)
* Total Revenue & Average Order Value (AOV)
* Total Subscription Months Generated

Advanced Interactive Visualization (Dynamic Channel Analysis):
--------------------------------------------------------------
To maximize dashboard space and deliver a clean user experience, the traditional layout of 10 separate charts was replaced with a single, highly interactive Dynamic 3D Bar Chart driven entirely by user selection.

* Data Validation Dropdown: An interactive menu is embedded directly inside the chart header. Users can seamlessly toggle between all 10 analytical metrics with a single click.
* Real-Time Rendering: Upon selecting a metric, the chart dynamically references the underlying marketing channel table via advanced lookup logic, instantly updating the visual bars, vertical axis scales, and data labels for TikTok, Snapchat, Cold Outreach, Landing Pages, and Others.

================================================================================
TEAM PERFORMANCE TRACKING
================================================================================

Sales Closers Team:
-------------------
* Revenue Generation: Tracks individual monetary volume brought in by each closer across 24 tracked sales agents.
* Closing Conversion Rate: Measures effectiveness in converting scheduled meetings into finalized deals.
* Deals: Total number of individual deals closed per agent.
* Meeting: Tracks the  number of meetings handled by each agent 
* Aov: the average deal value
* T.suscribtion months: Total number of months subscribed for each agent

Tele-Sales Team:
-----------------
* total Leeds: Tracks the raw number of leads by each agent.
* Meeting Volume: Tracks the raw number of meetings successfully booked by each agent (e.g., MC, Z, EC, SA, etc.).
* conversion meetings: Conversion Rate: Measures qualifying efficiency in turning raw leads into confirmed meetings.

================================================================================
================================================================================
GROWTH & SALES TRENDS (LINE CHARTS)
================================================================================
* Growth Rate Trend (Line Chart): A dynamic line chart illustrating the quarter-over-quarter (QoQ) growth percentage over time (covering periods such as Q4-2023 through Q4-2025), highlighting upward and downward business momentum.
* Total Sales Over Time (Line Chart): A chronological line chart tracking aggregate revenue generation across the same quarterly timeline, providing a clear visual representation of historical sales performance and revenue peaks.