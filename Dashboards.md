[User Guide](User Guide)
***

#Working With Dashboards 
Dashboard content is specific to the visualization framework being used to render the dashboard. Argus web services do not support rendering of metric data or dashboards.

##Dashboard Structure
A dashboard includes the end date, ID, name, owner, metric, scope, shared, start date, and tags.     

| Component | Description 
| --- | ---
| Id | ID of the Dashboard 
| Name | Dashboard name 
| Content | Content of the Dashboard
| Owner | Dashboard Owner 
| Shared | Indicates if the dashboard is visible by other users 
| Description | Dashboard description

##Create a Dashboard     
To create a dashboard, click the **Add** button on the Dashboard List page. To view your new dashboard, enter your last name in the search box.     

##Modify a Dashboard
To modify an existing dashboard, search for the ID number, dashboard name, description, or last name of the owner in the search box.       

1. Click the dashboard name that you want to modify.      
2. Click the **Edit** tab.      
3. Modify the dashboard and click **Save**.    

##Delete a Dashboard
You must be logged in as a user with appropriate permissions to delete a dashboard. Select the dashboard from the dashboard list, and click **Delete**. 

##Custom tags available for Dashboard content
\<ag-dashboard/\>

\<ag-chart/\>

\<ag-table/\>

\<ag-option/\>

\<ag-metric/\>

\<ag-flags/\>
