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
While we use a web based ERP system to track production, the UI of ERP has some limitations and engineers got to used a wide tabular view in old Excel based tracking xls files with autofilter feature. I have built this solution to mimic the legacy view of tracking xls files with the actual ERP data and added some extra features which are missing from ERP. 
Had to consider some limitations when the SSRS report was selected:
* The company has an on-prem Power BI server which is limited to pre-set time interval updates (e.g. once per an hour). The production engineers have to see live data with the shorter latency - they should able to trigger the data refresh themselves instead of scheduled updates
* The DWH SQL server of the ERP is limited only for few users. Production engineers have no access to the DWH, they can't refresh data of Power Query/SQL connection with their own users.

The users open the read-only Excel file and click on Refresh in Excel when they want to see up to date data. This ensures the engineers see that possible latest ERP data and reduces the workload of the DWH server to only on-demand updates. 
![image](https://github.com/otapi/Portfolio/assets/31888571/4116dc20-5b2e-40e8-a980-196e607c10e3)

Added gross margin calculation based on the order and sales finance lines
 
![image](https://github.com/otapi/Portfolio/assets/31888571/5f0eb8a1-7a8f-4bf0-8fe1-1d6d9985ee7a)

Added calendar with heatmap of workload for each resources

![image](https://github.com/otapi/Portfolio/assets/31888571/2af3d488-1796-428d-ad2b-ca9c3b5112c7)

The Power Query of the Excel file loads the data from the SSRS report directly via the contact point of the SSRS server. 

![image](https://github.com/otapi/Portfolio/assets/31888571/3fa5b944-fc02-4b6e-85e7-de16876ac9ee)

The users can change settings in the Excel file to pre-filter the SSRS report on specific statuses or clients. This reduces the workload and load time as the SQL query of SSRS report is pre-filtered using these values as parameters. 

![image](https://github.com/otapi/Portfolio/assets/31888571/58823699-84e5-418c-9e1a-5644919284d9)

The users can open the SSRS report directly on the Power BI Report Server browser, but for this application it is used only for troubleshoot in case the refresh of the SymTracking Excel would have any issues.

![image](https://github.com/otapi/Portfolio/assets/31888571/2384dab5-fa00-4cd5-b4a7-21bff82e2b1d)

SQL query of the SSRS report is a wide table filtering the DWH of ERP for only specific accounts. 

![image](https://github.com/otapi/Portfolio/assets/31888571/80d712ed-bd74-44a8-bd7e-ed188b17e53b)

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Power Query: QA Dashboard
We receive linguistic review results from client via separated Excel files for each languages and projects using the same format. I created a Power Query process to automatize the previously manual load of all Excel QA forms from a local folder. The loaded tables are shared on SharePoint to all stakeholders; like reviewers and translators to able to see the results and search for any issue descriptions for their reference.

![image](https://github.com/otapi/Portfolio/assets/31888571/31961c88-50ef-4130-b08a-b10f6f0e79a3)

### Summary table
One of the result tables is the LC_Summary, which stores the header info of all QA forms. The M script iterates on all xlsx files below the specified folder.
![image](https://github.com/otapi/Portfolio/assets/31888571/580af8a1-57d3-4751-a8bb-d0257d616c60)

The QA form contains 4 columns with info, each of them is parsed in separated M functions, e.g. see one of them:

![image](https://github.com/otapi/Portfolio/assets/31888571/589b9d6e-cdc3-4294-a054-11147d52a991)
 
### Records table
The second table stores all the listed errors in the QA forms. The M scripts iterates on all xlsx files in the QA form folder and parse the error records from them calling the 'Transform File - Records' M function:
![image](https://github.com/otapi/Portfolio/assets/31888571/9a97cc06-de4d-41b2-ac8d-4789ebe5e39a)

![image](https://github.com/otapi/Portfolio/assets/31888571/0f45bdf4-a298-4e2c-8e0d-d07c0855bd05)

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Power Automate Flows
### Retrieve Details of Purchase Orders
Usually we have 150-200 active purchase orders at the client, and we are allowed to invoice only amounts registered as delivered on the client's finance portal. As part of the Monthly invoicing, the project manager has to open each POs individually and save screenshot for registered delivered amount to be invoiced as evidence.
I created a desktop flow to automate and speed up this process. The list of purchase orders can be exported from the portal as Excel file, the main flow iterates through the PO numbers from the Excel sheet. 

![image](https://github.com/otapi/Portfolio/assets/31888571/2673fa3a-b452-4562-aa27-260ce0d028b0)

The main flow calls the subflow 'onePO' at each purchase order number.
* navigates the browser to the details page of the purchase order
* Checks and updates the log.txt file. Sometimes the flow brakes, the script is error prone to resume the process from the last logged purchase order.
* Saves the opened purchase order details page to png file
* Get the details of the purchase order (like delivered, invoiced amounts) and appends to the POs.csv

![image](https://github.com/otapi/Portfolio/assets/31888571/355e687c-74d7-44b8-9f31-e07bcc90f1cd)

### Assign Due date to a flagged Outlook email
I am tracking part of my ad-hoc todos and delegated tasks via the received emails themselves by adding due date to them and viewing in Microsoft Todo app. However, the mobile app of Microsoft Outlook doesn't have a feature to add due date to mails easily. As workaround, I wrote this cloud flow to automatically add a due date for any flagged emails.

![image](https://github.com/otapi/Portfolio/assets/31888571/5d4bdafd-d638-45e5-b2e3-0d7bb12abe9b)

### Export completed tasks from Microsoft ToDo
As I track part of my tasks with the Microsoft ToDo (see above), I need to export the completed task to Excel to analyze and archive it. Without native feature to export from MS ToDo, I created this cloud flow to export all completed ToDo tasks to Excel sheet.

![image](https://github.com/otapi/Portfolio/assets/31888571/2863df76-7cd6-403e-b174-2cea05c0423d)

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## PowerBI Dashboard: Project finances

This is an project finance overview dashboard published to the company's on-prem Power BI Server for project managers. The data of the ERP system is replicated to an SQL DWH server with a snowflake scheme of database with multiple fact tables and lot of dimension tables. The data is loaded into the Power BI via SQL queries. 

### Monthly Quotes Amounts
Dashboard to visualize the Quoted amounts per Months

![image](https://github.com/otapi/Portfolio/assets/31888571/67501912-2efb-42fc-bb6a-815f67a7b0d0)

### Gross Margin dashboard

Dashboard to analyze gross margins of completed jobs

![image](https://github.com/otapi/Portfolio/assets/31888571/bdbd684d-74c9-4197-bd09-c233d2e2a16a)

### Symfonie Sales Amounts
Dashboard to compare the quoted amounts and the actually added sales lines to the ERP system

![image](https://github.com/otapi/Portfolio/assets/31888571/b159166f-6e57-4db4-af35-666be5050dd1)

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## POC project with for Google Cloud

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)
***
## Python ETL with distributed workload between 14 VM machines
### Client's SSRS report ETL to local SQL
### PowerBI Dashboard

[back to the top](#barnabas-nagy--turning-boring-data-intoinsights)