With the new ability coming at June 2024 release to edit within Dashboard, it is really easy to create a Manager like experience in Dashboards. This doc will help you understand and decide which one to use for your workflow.

## Manager

* Manager offers better support for multiple maps and multiple editable layers/tables and the ability to switch between these layers/tables. In Dashboard, the table and details widgets can only be configured for one datasource, so you need to duplicate the widgets for each layer and the UI gets more complex with multiple tabs.
* Manager supports editing attachments and viewing and editing related records. Manager supports deleting records.
* Manager allows you to select either in the table or the map to drive what is viewed in the details section. I have not found a way to do this in Dashboard as the 2 selections conflict with each other.
* CSV Export is more visible in Manager and uses field aliases as the column headings.
* Manager offers better ability to switch between single and multiple row selections using keyboard shortcuts and clearing the selection is intuitive. Dashboard you configure the table to allow either single or multi row selection.
* Manager allows you to change the sort order in the table, show or hide columns and resize columns at runtime.
* Manager supports URL parameters to select a specific map, layer and feature which helps with integration in other workflows. 
* Manager supports floor filtering.
* Manager allows in table editing.
* Manager allows showing only selected features.
* Manager shows total/selected count of features.
* Manager allows collapsing map by default.
* Manager allows users to export only visible fields in the table.


## Dashboards 

* Dashboard offers the ability to add other widgets like charts and indicators. This offers another way to potentially slice your data to find records you want to edit. This is a request we have received in the past for Manager.
* Dashboard give you more flexibility in the UI, you could choose to place the widgets wherever you want and adjust the size in the config and at runtime.
* I prefer the Dashboard behavior for zooming to the record when I select it in the table, rather than having to click a separate button. zoom to record is much more elegantly handled.
* I like the way you can just click anywhere in the row to select the row in Dashboard. I know we are using the Table widget in the JS api and that is the default behavior, I just think it is more intuitive to just click anywhere in the row to select.
* Dashboard table offers the ability to do advanced formatting, so for example if a cell contains a status of ‘Critical’ you could highlight it in Red. This is done via arcade and offers a lot of ability to offer rich information.
* In Dashboard I like how the active filter selection is visible in the UI, it is easier to see what filter is applied while using the app.
* Dashboard app is aesthetically pleasing, cell borders are more prominent.
* Clean look with the filters but header will be cluttered if the dashboard has lot of filters.
* Edit record open in a modal to focus only on the editing workflow In Dashboard.