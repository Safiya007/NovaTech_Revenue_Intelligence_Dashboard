NovaTech Revenue Intelligence Dashboard
A unified Amazon Quick (QuickSight) dashboard connecting marketing, sales, and support data — with a natural-language AI layer on top.

Built as the capstone project for the AWS AI & ML Scholars — Agentic AI Business Professional Nanodegree (Udacity), this project turns three disconnected systems into one interactive view for Sarah Chen, VP of Revenue Operations, so leadership can see the full customer journey — and ask questions about it in plain English — without touching a spreadsheet.

Author: Rania Triek · Date: September 2026

📌 At a Glance
Role	Business Intelligence Analyst
Stakeholder	Sarah Chen, VP of Revenue Operations
Platform	Amazon Quick (AWS QuickSight)
Sources unified	3 datasets → 1 (499 deals · 2,240 leads · 3,000 tickets → 63,420-row joined dataset)
Dashboard	3 interactive sheets, cross-sheet navigation, AI-powered Q&A
Deliverable	Executive report + full evidence trail (verification, transformations, Q testing)
🗂️ Data Sources
                         ┌─────────────────────────────────────────┐
                         │          NOVATECH DATA SOURCES          │
                         └───────────────────┬─────────────────────┘
                                             │
        ┌────────────────────────────────────┬────────────────────────────────────┐
        ▼                                    ▼                                    ▼
┌──────────────────────┐          ┌──────────────────────┐             ┌────────────────────────┐
│      CRM Deals       │          │ Marketing Campaigns  │             │   Support Tickets      │
├──────────────────────┤          ├──────────────────────┤             ├────────────────────────┤
│ 499 deals, 20 cols   │          │ 2,240 leads, 20 cols │             │ 3,000 tickets, 20 cols │
│ + Days_to_close      │          │ + Campaign_ROI       │             │ + Resolution_Time_Days │
│ + Is_Won             │          │ + Is_Converted       │             │ + Is_High_Risk         │
└──────────┬───────────┘          └──────────┬───────────┘             └──────────┬─────────────┘
           │                                 │                                    │
           └─────────────────────────── account_id ───────────────────────────────┘
                                             │
                                             ▼
                            ┌───────────────────────────────────┐
                            │  NovaTech_Unified_Rania (SPICE)   │
                            │  63,420 rows — Left Join on CRM   │
                            └───────────────────────────────────┘
🏗️ Project Workflow
 STAGE 1                STAGE 2                 STAGE 3                 STAGE 4                STAGE 5
Verification    ──▶    Data Prep &     ──▶     3-Sheet          ──▶    AI Topic &     ──▶    Executive
 (Quick Chat           Unified Join            Dashboard               Quick Chat             Report &
 vs. data                                      (KPIs, filters,         (baseline →            Annotations
 dictionary,                                   cross-nav,              Topic →
 6+ entries)                                   cross-dataset           re-test,
                                                visual)                 11 questions)
📊 Dashboard Sheets
Sheet	Focus	Key Visuals
Marketing Funnel	Campaign performance & lead conversion	Spend / Leads / Response KPIs, leads by channel, funnel stage distribution, ROI by campaign
Sales Pipeline	Deal flow & revenue	Deals / Win Rate / Revenue / Avg. Days-to-Close KPIs, loss reasons, revenue by product, win rate by region
Customer Health	Account risk & support load	Tickets / Resolution Time / High-Risk KPIs, ticket volume by account, product area issues, cross-dataset risk table (tickets + sentiment + deal value)
Each sheet includes scoped filter controls and at least one cross-sheet navigation action linking support signals to the related sales context.

🤖 AI Layer: Quick Chat + Topic
A Topic ("NovaTech Revenue Intelligence") was configured on the unified dataset with business-friendly synonyms and hidden internal ID fields, then benchmarked before/after and across 11 total questions:

Result	Finding
✅ Reliable	Direct, single-metric queries (totals, averages, counts on one field)
❌ Struggled	Calculated rates from boolean fields (e.g. win rate, response rate) without an explicit instruction
❌ Misread	Ambiguous wording overlapping a category value (e.g. "high risk" vs. priority = "high")
⚠️ Partial	Multi-condition cross-dataset questions (applied one filter, ignored the other)
Full detail → Q Exploration Log/

💡 Key Insights
Campaign ROI is negative across all six campaigns (≈ -0.55 to -0.98), driven by a 27.2% lead response rate → reassess targeting before scaling spend.
Win rate is 63.75% across 496 deals, averaging 62 days to close → investigate loss reasons behind the ~36% lost deals.
85 accounts are flagged high-risk (negative sentiment + 3+ tickets in 30 days) → prioritize outreach, especially high-deal-value accounts, to reduce churn.
📑 Submission Checklist
#	Deliverable	Description	Folder
1	Verification Log	6 entries checking Quick Chat against the data dictionary, across all 3 knowledge bases	Verification log/
2	Data Transformation Evidence	Data type corrections, calculated fields, unified join diagram & config	Data transformation screenshots/
3	Dashboard PDF Export	All 3 sheets, filters in action, navigation action	Dashboard PDF export/
4	Before/After Topic Screenshots	Same 3 questions, pre- and post-Topic	Before after Topic screenshots/
5	Q Exploration Log	11 questions across all 3 domains + 1 cross-dataset question	Q Exploration Log/
6	Executive Summary Text	Auto-generated from the published dashboard	Dashboard executive summary text/
7	Annotated Dashboard	3+ quantified, action-oriented annotations	Annotated Dashboard Screenshots/
8	Executive Report	1–3 page report for VP Sarah Chen	Written Report for VP/
🧭 How to Read This Submission
Start with Written Report for VP/ for the full narrative.
Check Verification log/ and Q Exploration Log/ for the underlying testing detail.
Browse Dashboard PDF export/ for the finished dashboard, filters, and navigation action.
See Data transformation screenshots/ and Annotated Dashboard Screenshots/ for build evidence and in-dashboard insights.
8. File Index
📄 Verification Log
Verification log (markdown)
🔧 Data Transformation Screenshots
novatech_crm_deals — data types
novatech_marketing_campaigns — data types
novatech_support_tickets — data types
CRM calculated field · result
Days to close calculated field · result
Marketing calculated field · result
Support calculated field · result
NovaTech unified join diagram · join result
📊 Dashboard PDF Export
Marketing Funnel Dashboard (PDF) · with filters
Sales Pipeline Dashboard (PDF) · with filters
Customer Health Dashboard (PDF) · with filters
Navigation action
💬 Before/After Topic Screenshots
Question 1: before · after
Question 2: before · after
Question 3: before · after
🔍 Q Exploration Log
Q Exploration Log (markdown)
Which campaign channel has the highest response rate?
What is the average deal value by product category?
Which product area has the most support tickets?
What is the average resolution time for critical priority tickets?
Show me accounts with high deal value and negative customer sentiment
📝 Dashboard Executive Summary Text
Marketing Funnel — summary (docx) · screenshot
Sales Pipeline — summary (docx) · screenshot
Customer Health — summary (docx) · screenshot
🖊️ Annotated Dashboard Screenshots
Marketing Funnel — annotated
Sales Pipeline — annotated
Customer Health — annotated
📑 Written Report for VP
NovaTech Executive Report (docx)
