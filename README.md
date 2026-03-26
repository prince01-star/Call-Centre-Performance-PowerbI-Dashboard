# Call Centre Performance Analysis | Power BI Dashboard

## Description  
An end-to-end Power BI project analyzing call centre operations, customer interactions, and service performance using interactive dashboards to generate actionable business insights.



## Problem Statement  
Call centres handle large volumes of customer interactions across multiple channels, making it difficult to monitor performance, identify key issues, and ensure service quality.

This project addresses:
- Lack of performance visibility  
- Inefficient tracking of customer issues  
- Poor SLA monitoring  
- Limited insights into customer sentiment  


## Objective  

- Analyze call centre performance across channels and regions  
- Identify major reasons for customer calls  
- Track SLA and response efficiency  
- Understand customer sentiment trends  
- Enable data-driven decision-making  


## Key Insights  

- Total Calls: **32.94K**  
- Total Call Duration: **13.74K hours / 824.22K minutes**  
- Avg Call Duration: **25.02 minutes**  
- Response Rate: **75.26%**  

### Observations:
- Billing issues are the highest contributor (~23K calls)  
- Call-Center channel dominates (~32%)  
- Negative sentiment is highest → improvement needed  
- Peak call days: Thursday & Friday  
- Top cities: Los Angeles, Baltimore  


##  Dataset  

The dataset includes:
- Customer Name & ID  
- Channel (Call-Center, Chatbot, Email, Web)  
- State & City  
- Reason (Billing, Payments, Service Outage)  
- Response Time (SLA Status)  
- Call Duration  


## Process  

### 1️. Data Collection  
- Imported CSV dataset into Power BI  

### 2️.  Data Cleaning & Transformation  
- Removed inconsistencies  
- Standardized categorical fields  

### 3️.  Data Modeling  
- Applied star schema approach  
- Created relationships  

### 4️⃣ DAX Measures  
- Total Calls  
- Total Duration  
- Avg Call Duration  
- Response %  

### 5️. Dashboard Development  


#### Home Page  
- KPI Cards  
- Calls by Day  
- Calls by Channel  
- Calls by Sentiment  
- Calls by State  
- Calls by Reason  

#### Grid View  
- Detailed tabular data  
- Drill-down capability  

### 6️. Interactivity  
- Filters (Date, City, Channel)  
- Cross-filtering visuals  


## Tools & Technologies  

- Power BI  
- DAX  
- Data Modeling  
- CSV Dataset  


## Business Value  

- Identifies key customer issues (Billing)  
- Improves SLA monitoring  
- Enhances decision-making  
- Supports operational optimization
- 

## Features  

- Interactive Dashboard  
- KPI Tracking  
- Sentiment Analysis  
- SLA Monitoring  
- Drill-down Reports  

---

## Project Structure  

call-centre-dashboard
 ┣ Call Centre.pbix
 ┣ Call Center.csv
 ┣ Call Centre.pdf
 ┗ EADME.md



## Future Enhancements  

- Predictive analytics (forecasting)  
- Real-time dashboard integration  
- AI-based sentiment analysis  
- Agent-level performance metrics  

---

## Tags  

PowerBI, DataAnalytics, BusinessIntelligence, Dashboard, DataVisualization, DAX, AnalyticsProject
