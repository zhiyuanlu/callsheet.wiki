![](https://moneykey.atlassian.net/wiki/download/attachments/9469975/Call%20Sheet%20Process.png?version=1&modificationDate=1439927994290&api=v2&effects=drop-shadow)Contains a list of customers with upcoming due dates who need to be contacted. Customers are added to the list 7 days prior to their scheduled payment and are removed once their due date has passed. 
The purpose of the list is to provide the Agents with a list of people to call, as part of general Loan Servicing.
Business Process:
The agents, during their work shift, divide up the call sheet and work the list.  Currently there are up to 50 agents who work the list; but typically less than 20 in the office/on shift.  The call sheet has 10 'agent name' tabs. The import process distributes the loans across the agent tabs. However, those agent tabs represent 'buckets' (and no longer represent agents - as some of the agents are no longer employed at MoneyKey and the tabs/list has not been maintained).  The agents are assigned a tab and work the tab. Sometimes two or three agents can be working the same tab; perhaps one from the top down and one from the bottom up.
Agents will call the customers on the tabs; and if they are not reached (RNA, voice mail, etc); the agent may try again a few hours later.
The business priority for calling the customers is as follows: 
Due Date in ASC order.  The closer we are to the payday loan pay date; the higher the priority.
Loan Seq Number in ASC order. After a customer has renewed a pay-day loan several times; they are familair with the process and therefore the urgency of reaching them decreases.  For first renewals where we don't make contact; the default rate exceeds 40%.
Last contact attempt time. We try to call them a few times a day, for several days, until we either reach them or the due date is reached.
All call attempts are logged. Unfortunately, the current google app based solution only captures the results of the last contact attempt/result.
Agents call until they reach as 'successful' resolution state: which is either 'paid in full' or 'signed a renewal'.   Hence, as part of the calling the agent may create a renewal loan on EPIC.
The agent looks up the loan on EPIC prior to calling the customer; and references the EPIC system/updates EPIC loan as appropriate.

Process:
Daily cron job populates the Call Sheet.
Agents work the list; and enter the result of their call on the "Call Sheet" widget on the intranet; which inserts a record into the "Call Sheet - Responses" sheet.
Every 5 minutes a task runs to update the Call Sheet with the responses in the "Call Sheet Responses" sheet.  Note, the task is limited to 100; so if more then 100 are entered during the 5 minute window they are just updated during the next cycle so eventually the system catches up.
There are daily and weekly jobs to email out a call sheet statistics summary report, archive the data, and purge data to keep the sheets to a reasonable size. 

Solution Implementation:
Several technologies are used to implement the solution:
Java and Unix Crontabs to generate the daily call-sheet
Google Sheets and Google App Scripts; where the App Scripts maybe tied to the MoneyKey Intranet or the sheet; and Google Triggers that are executed from Google User accounts on the sheet.

Note:
Since customers are added 7 days prior; if their data (such as pay-day) changes in the LMS system it needs to be manually changed in the Call Sheet.  This is done by searching the call sheet for the loan number and manually making the change.
There is a older implementation/solution built as part of MegaMaid  CSOGenerator.java (method: processUpcomingRenewals) that built and emailed an .xls spreadsheet.
SQL:  select * From ncp_loans nl, ncp_customers nc where due_date>now() and due_date<date_add(now(), INTERVAL 7 DAY) and nl.epic_customer_id=nc.epic_customer_id order by due_date;

FUTURE Options:
Utilize the new phone system to build a new Call Sheet functionality and decommission this solution.  
Save the responses into a database table by using the Google Sheets API to extract the responses and insert them into a table on the ais schema.


https://moneykey.atlassian.net/wiki/download/attachments/9469975/Call%20Sheet%20Process.png?version=1&modificationDate=1439927994290&api=v2&effects=drop-shadow