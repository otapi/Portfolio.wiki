# _Barnabas Nagy // Turning Boring Data into Insights_

I'm an experienced Senior Project Manager and Data Analyst/BI Developer with a demonstrated history of working in the translation and localization industry on multi-linguistic projects who analyze and report finance data of the projects. Google Cloud Certified Professional Data Engineer, building up automated data flows and dashboards to continuously evaluate wordcounts and other workload/financials data for the whole program team. Skilled in Localization Project Management, C# and Python development and BI dashboards. Strong program and project management professional with a University / Master of Science focused in Information Engineering at University of Miskolc.

Please see below some examples of my work. If you are interested more about me, also see my social contacts:
* email: otapi@protonmail.ch
* LinkedIn: [Barnabas Nagy | LinkedIn](https://www.linkedin.com/in/otapi/)
* Medium: https://otapi.medium.com/
* GitHub: https://github.com/otapi

_All the confidential data was masked and/or was obfuscated with random numbers on the screenshots to ensure keeping confidential company data private._

***
## PowerBI Dashboard: Weekly status with workload and price analysis
![image](https://github.com/otapi/Portfolio/assets/31888571/8147fa4e-9a39-4fcb-bd7f-9b2c0d89c6e0)

![image](https://github.com/otapi/Portfolio/assets/31888571/0e35fcbf-5a94-4af9-809b-5ea2ccb8af9d)

### UI Features
![image](https://github.com/otapi/Portfolio/assets/31888571/849c199d-f849-4bdf-9e16-7e0fd7039875)

1. Slicer to select Account/Client
2. Responsive buttons to the other pages
3. Slicers for languages and services
4. PI and KPI cards on each pages with sparklines to show the history of the PI. KPI cards show different border colors with three (bad, warning and good) sentiments.
5. Arrow button to expand for more slicers for the page
6. Last synch with the data of ERP system. Instead of showing the last refresh time, it shows the actual time spent since last updated data available.
7. Date period slicer for the actual page
8. The table below is a wide table with actual selected/filtered items on the page. Starting with actual links to the jobs and tasks to open them in the ERP system directly. The user can either click on the links or open the table in Focus mode with all the columns.

### Data Model
![image](https://github.com/otapi/Portfolio/assets/31888571/f25241c1-d5de-4f35-b175-10ab98fc4e67)

The data of the ERP system is replicated to an SQL DWH server with a snowflake scheme of database with multiple fact tables and lot of dimension tables. To optimize performance of PowerBI, the required data is loaded to a star scheme with one fact table (tasks). Any other related (and required) fact tables (e.g. orderAmounts and salesAmounts) are loaded into dimension tables by aggregating and pivoting the data and grouping by the taskId to make 1:1 relationships. 
The DAX measures are organized into the top table into folders.

![image](https://github.com/otapi/Portfolio/assets/31888571/9e6c6c1d-3a00-4fce-813a-e64c3de5b811)

Most of the Power Queries uses SQL queries with inner joins and aggregations to create the star scheme. To reduce the refresh time and data load, each sources are filtered in the SQL query for specified Fiscal years and Client Ids in parameters.
The company's standard Date table from the DWH is loaded and extended with weekly and Monthly period dates.

![image](https://github.com/otapi/Portfolio/assets/31888571/1eec1093-fc9e-4de2-8378-864857222c09)

I'm using Calculation Groups in Tabular Editor for Time Intelligence measures to reduce the number of measures.

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## BI Automation: AS-TS
![image](https://github.com/otapi/Portfolio/assets/31888571/c19ca299-3efe-48ca-91e8-e9022aec8861)

A server side python based application running 24/7 on a virtual machine. Actions triggered by schedule or events from the message broker [RabbitMQ](https://www.rabbitmq.com/) implementation of the company (aka ServiceLayer). The AS-TS server is listening to the channel of the ERP system which sends events based on user actions. Actions are performed on conditions of events, like automate processes of the ERP system or synching a Trello dashboard with user comments - both via OData connections to the ERP and the Trello API.

![image](https://github.com/otapi/Portfolio/assets/31888571/411561c1-a20d-4e6a-b5d7-41048203b8b5)

Action triggers class is to define specific triggers with actions for each supported account/client. Triggers are based on schedule or specified events from the RabbitMQ.

![image](https://github.com/otapi/Portfolio/assets/31888571/188bfbf6-cd7c-4ecc-a180-f15f33661151)
Action class is to define the high level logic. Methods handling APIs (ERP, Trello, local Office365), file and SQL activities are in separated class. 
 
### Some features
* Automated quote creation: 
  * The quote creation is triggered and status is showned by a special task in the ERP. AS-TS opens the account specific template with a local Excel instance and fills the values based on data from the ERP. It exports to PDF and upload to the ERP.

* AutoPrep - Prepare workflows and tasks
  * Automatize loc handoff preparation, creating of tasks in the ERP, and preparing file structure for archiving

* Warn due task
  * Send a warning message to assignee when a task is due in 30 minutes 

* Fill sales order info from MS Dynamic Navision
  * Adds and fills a custom field to the ERP task with the sales order number if it exists in the Navision for the actual task

* Synch ERP task user comments to Trello dashboard
  * add comment threads as new Trello card to ToDo list
  * update existing Trello task with new comments on existing comment threads
  * move the Trello card of the comment thread to Done list when the last comment is from an internal user 

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## SSRS and Excel Power Query Report: SymTracking
While we use a web based ERP system to track production, the UI of ERP has some limitations and engineers got to used a wide tabular view in old Excel based tracking xls files with autofilter feature. I have built this solution to mimic the legacy view of tracking xls files with the actual ERP data and adding some extra features which are missing from ERP:
* gross margin calculation
* productivity difference from reference values
  * shows the 100% diff from the reference productivity hours. Below 0% means less hours were paid than the productivity ref, 0% means the same hours were paid, and anything above 0% means more hours were paid than the reference hours.  

![image](https://github.com/otapi/Portfolio/assets/31888571/2384dab5-fa00-4cd5-b4a7-21bff82e2b1d)
The users can open the SSRS report directly on the Power BI Report Server browser, but for this application it is used only for error debug in case the refresh of the SymTracking Excel would failed.

![image](https://github.com/otapi/Portfolio/assets/31888571/80d712ed-bd74-44a8-bd7e-ed188b17e53b)
The result of the SQL query is a wide table filtering the DWH of ERP for only specific accounts. 

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Project Overview SharePoint Site With embedded Excels
### Project status xls with BTs and embedded SP page
### Schedule page
### QA Dashboard with automated refresh from QA Excel sheets

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Power Automate Flows
### Client POs
### Export completed task from MS ToDo to Excel sheet

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## PowerBI Dashboard: Project finances

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## POC project with for Google Cloud

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Python ETL with distributed workload between 14 VM machines
### Client's SSRS report ETL to local SQL
### PowerBI Dashboard

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)