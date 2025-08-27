## Rewrote REST API Azure Function App 
Legacy data solution ingest had an Azure Function App which acted as HTTP REST API for a data warehouse solution. Had to fix performance issues when some incoming json payload were simply missed. Optimized the logic and code, then Built and deployed to Azure with VS Code. The changes were fixed the ingest problems without major changes in the architecture of datawarehouse.
***
## BI Automation: AS-TS
![image](https://github.com/otapi/Portfolio/assets/31888571/c19ca299-3efe-48ca-91e8-e9022aec8861)

A server side python based application running 24/7 on a virtual machine. Actions triggered by schedule or events from the message broker [RabbitMQ](https://www.rabbitmq.com/) implementation of the company (aka ServiceLayer). The AS-TS server is listening to the channel of the ERP system which sends events based on user actions. Actions are performed on conditions of events, like automate processes of the ERP system or synching a Trello dashboard with user comments - both via OData connections to the ERP and the Trello API.

![image](https://github.com/otapi/Portfolio/assets/31888571/7ee62055-3d04-43e9-b95c-870b6a333d97)

Action triggers class is to define specific triggers with actions for each supported account/client. Triggers are based on schedule or specified events from the RabbitMQ.

![image](https://github.com/otapi/Portfolio/assets/31888571/188bfbf6-cd7c-4ecc-a180-f15f33661151)

Action class is to define the high level logic. Methods handling APIs (ERP, Trello, local Office365), file and SQL activities are in separated class. 
 
### Some features
* Automated quote creation
  * The quote creation is triggered and status is shown by a special task in the ERP. AS-TS opens the account specific template with a local Excel instance and fills the values based on data from the ERP. It exports to PDF and upload to the ERP.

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

***
## Power Automate Flows
### Retrieve Details of Purchase Orders
Usually we have 150-200 active purchase orders at the client, and we are allowed to invoice only amounts registered as delivered on the client's finance portal. As part of the Monthly invoicing, the project manager has to open each POs individually and save screenshot for registered delivered amount to be invoiced as evidence.
I created a desktop flow to automate and speed up this process. The list of purchase orders can be exported from the portal as Excel file, the main flow iterates through the PO numbers from the Excel sheet. 

![image](https://github.com/otapi/Portfolio/assets/31888571/f9a5a274-0131-4833-bb15-739534da8ba8)

The main flow calls the subflow 'onePO' at each purchase order number:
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