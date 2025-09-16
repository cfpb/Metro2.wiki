## Explore the Metro2 interface

### Events list

This is the landing page for the Metro 2 application and displays a list of all the events that have been assigned to you. 

| <img width="700"  alt="event_list" src="https://github.com/user-attachments/assets/b348c4ec-ec89-47c6-8a69-250d12f8dbc5" /> |
| -- |

<ol>
<li>
<b>Application title: </b> Clicking this text on any screen will take you back to the events list page.
</li>
<li>
<b>User guide link: </b> The link to the user guide is present on all pages. If you have questions about the application, the user guide is a good place to start looking for information.
</li>
<li>
<b>Welcome message: </b> Displays name of currently logged in user.
</li>
<li>
<b>Event list: </b> Shows all the events that have been assigned to you. Typically, the event list will contain name, the date range that this data covers, and a link to access the evaluator results for the event.
</li>
</ol>

### Evaluator list

This page displays a list of all the evaluators that flagged inconsistencies in the event's data.

| <img width="700"  alt="event_list" src="https://github.com/user-attachments/assets/57149d40-4568-4652-af3a-398d757ea2d8" /> |
| -- |

<ol>
<li>
<b>Title bar: </b> Displays institution name and the date range covered by the Metro 2 data. 
</li>

<li>
<b>Evaluator column: </b> Provides the names of the evaluators that flagged inconsistencies in the data. 
</li>

<li>
<b>Description column: </b> Displays a description of the logic check performed by each evaluator to help you understand the nature of the inconsistency found.
</li>

<li>
<b>Categories column: </b> The type of inconsistency that the evaluator identified. 
</li>

<li>
<b>Total instances column: </b> The total number of inconsistencies, or "hits", recorded by this evaluator for this event.
</li>

<li>
<b>Total accounts column: </b> The number of unique accounts affected by this inconsistency for this event. 
</li>

<li>
<b>Save results button: </b> This lets you save a link to this URL or download the summary table shown on this screen in a .csv file. 
</li>

</ol>

### Single evaluator list

This view provides details about the logic check performed by the evaluator and the inaccuracies it found in the data.

| <img width="700"  alt="event_list" src="https://github.com/user-attachments/assets/7d69d4e1-8633-4aba-92fa-cea419b2e76a" /> |
| -- |

<ol>
<li>
<b>Title bar: </b> Contains the name of the evaluator being shown on the page.
</li>

<li>
<b>Details: </b> Details about the evaluator, including the time frame for this event's data, the date range when this inconsistency occurred in the data, the total number of times the evaluator hit on the data, and the total number of accounts affected by the inconsistency.
</li>

<li>
<b>Description: </b> A short description of the evaluator’s logic. It provides a high-level summary of the inconsistency found by the evaluator. 
</li>

<li>
<b>Criteria evaluated: </b> A more thorough pseudo-code description of the evaluator, detailing which Metro2 fields it looks at and the values it looks for in those fields, to help users understand the results. 
</li>

<li>
<b>How to evaluate the results: </b> When available, this metadata provides more context for interpreting the evaluator results. This may include: the rationale for why the evaluator exists, the type of potential harm to consumers that may result from this inconsistency, locations in the Consumer Reporting Resource Guide that may provide more context about the evaluator, and alternative explanations for why the evaluator could hit without indicating consumer harm. 
</li>

<li>
<b>Results view: </b> The sample view is displayed by default, showing a representative sample of up to 20 hits taken from across the time frame of the event. Clicking the `All results` tab allows users to view and filter all the results for the evaluator.
</li>

<li>
<b>Results table: </b> The columns displayed in the table vary for different evaluators. They include the fields used by the evaluator, all filterable fields, and any additional fields that may be helpful in determining the impact of the inaccuracy.
</li>

<li>
<b>Save results button: </b> Allows users to save a link to this URL or download a CSV containing the sample or all results for the evaluator, depending on which tab is selected. Any filters you’ve applied will be included. 
</li>

</ol>


### Single account view

This page shows all data associated with an individual account from the event's data.


| <img width="700"  alt="event_list" src="https://github.com/user-attachments/assets/7c3dc797-94b3-4b98-841f-b03ff952c989" /> |
| -- |
<ol>
<li>
<b>Title bar: </b> The account number of the account being shown on the page.
</li>

<li>
<b>Account details: </b> Information that generally does not change across the lifetime of an account, such as portfolio type, account type, and the date the account was opened. 
</li>

<li>
<b>Contact information: </b> Clicking “show” initiates a request for the contact information of the account holder, including name, address, and phone number.
</li>

<li>
<b>Inconsistencies found: </b> List of all the evaluators that found inconsistencies in this account’s data.  
</li>

<li>
<b>Account data table: </b> This table shows all records for this account over the time frame of the event, in chronological order.
</li>

<li>
<b>Save account data: </b> Allows you to save a link to this page or download an Excel file (.xlsx) containing the data from the table and (optionally) the contact information for the account holder.
</li>
</ol>
