This topic describes tools that can be helpful when developing solution items. In this topic you will find the following sections:

* [Solution health check](#Solution-health-check) Use this tool to test if your solution has all the required information prior to release.

* [Generate feature service descriptions](#Generate-feature-service-field-descriptions) Use these tools to automate the creation of feature service descriptions using AI.

* [Batch update item properties](#Batch-update-item-properties) Use these tools to quickly edit the tags, snippet and description of items in a solution using Excel.

* [Clean unused folders](#Clean-unused-folders) Use this tool to delete empty or unused folders in your local repository.

## Solution health check

The Solution Health Check tool can be used to test if your solution has all the required information prior to release and identify any issues that might cause unexpected behavior in the solutions app. You can run this tool at any time on your solution, but it is recommended you run it and resolve any errors and warnings (optional) prior to submitting a PR for the master or a release branch. After resolving any errors or warnings you can re-run on the solution to verify the issues are no longer reported. 

The same health check will run when a PR is submitted against a release or the master branch. When it completes it will post a comment to the PR and you will get an e-mail notification. The comment will either say that no errors were found or list the errors and warnings that were found.

To run the health check on your solution complete the following steps:

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox and double-click the **Solution Health Check** tool.

1. In the **Solutions** parameter select one or more solutions that you want to run the check on.

1. Optionally, specify a folder in the **Output Report Folder** parameter. When provided the tool will write any errors or warnings to a XLXS file. This can be helpful when sharing the list of issues with others to resolve or if many issues are reported and you need to sort or filter them to work through.

1. Click **Run**.
 
   If the tool succeeds then no errors or warnings were found with the specified solutions. If the tool completes with warnings then at least one warning was found in one or more of the specified solutions. If the tool fails then at least one error was found in one or more of the specified solutions.

1. If the tool completed with warnings or failed click **View Details** to view the tool messages.

   A table will display in the tool messages listing the errors and warnings that were found.

### Health checks

Below is a table describing the list of checks that are performed on the solutions and how each can be resolved. Errors are required to be resolved before the solution can be checked in. Warnings are recommended to be resolved, but in some cases there may be exceptions to these.

| Issue | Type | How to resolve |
| -------- | ------- | ------- |
| Max Categories | Error | Remove one or more industry categories from the solution item to get below the 18 limit |
| Missing Categories | Error | Provide at least one industry category in the solution item |
| Missing Description | Error | Add a description to the specified item or group |
| Missing Id | Error | Add the solution id to the solution item typeKeywords property |
| Missing Learn More | Error | Provide the learn more url in the solution item description and under solution properties |
| Missing Previews | Error | Provide at least one preview (gallery) image for the solution item |
| Missing Snippet | Error | Add a snippet (summary) to the specified item or group |
| Missing Tags | Error | Add at least one tag to the specified item or group |
| Missing Thumbnail | Error | Add a thumbnail to the specified item or group |
| Missing Version | Error | Add the version number to the solution item typeKeywords property |
| Preview Size | Error | Update preview (gallery) images so they are 720x405px |
| Preview Missing | Error | Add the missing preview (gallery) image defined in the solution item to the resources folder |
| Preview Case | Error | Update the extension on the preview (gallery) image to match the case defined within the solution item |
| Thumbnail Size | Error | Provide a new thumbnail that is at least 400px wide |
| Type Keywords | Error | Ensure the following Type Keywords are specified on the solution item: 'Solution', 'Template', and 'ArcGIS Solution' |
| Spatial Reference | Error | Apply the spatial reference parameter to at least one of the services in the solution |
| Submission URL | Error | Remove the submission URL setting from the Survey123 xlsx file used by Connect |
| Item Html| Warning | Remove html tags from the item or group description |
| Manifest | Warning | Add the solution to the manifest either under Online, Enterprise or both |
| Related | Warning | Add at least one related solution to the solution |
| Template Orphan | Warning | Remove the item or group as it is not referenced by any solution |
| Template Released | Warning | Discard or undo edits made to a released item or group |

## Generate feature service field descriptions
Including field descriptions with Feature Services can help users understand the purpose of each field and the anticipated values it contains. These field descriptions can edited manually from the item details page. We also provide a set of tools that can help you automatically generate field descriptions using AI, review the resulting descriptions and apply them to a live feature service or the a feature service definition in the repo. Field descriptions should be applied to all the feature services delivered in our solutions.
> **_NOTE:_** You only need to apply descriptions to the source feature service fields. Views automatically inherit descriptions from the fields in the source service.

### Generate a schema report with details
In ArcGIS Pro there are tools that allow you to generate schema reports from feature classes and feature services. These schema reports can be used as a way to visualize and explore your data model, as a data dictionary, or as the foundation for a more detailed document. Currently there is no way to store descriptions on geodatabase feature classes and as a result the out of the box schema reports don't support field descriptions. We have created a custom tool, Generate Schema Report Details, that builds off the out of the box Generate Schema Report tool that adds a 'Details' column to store descriptions on fields. When run against an existing feature service it will pull any descriptions on fields and write them to the Details field. In addition, you can use the tool to automatically generate field descriptions using ChatGPT. 
> **_NOTE:_** For best results add an item description to your service and each layer and table to provide ChatGPT with more context when generating field descriptions. We will also use the field name, alias and domain as context for generating the description.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Schema** toolset and double-click the **Generate Schema Report Details** tool.

1. In the **Geodatabase or Feature Service** parameter browse to the Feature Service in your content.

1. In the **Output Folder** parameter browse to a folder on your machine to save the Schema Report.

1. Specify the **Output File Name**, this will default to the name of the feature service.

1. Specify the **Output Formats**, you can select one or more. XLXS is the best format for reviewing the descriptions and making edits.

1. The **Existing Details** parameter can be used if you want to apply the field descriptions from an existing Schema Report. This will typically be used by teams who are using Schema Reports to document their geodatabase feature classes. In most cases you can ignore this parameter.

1. Optionally enable the **Generate Field Details** parameter. When enabled the tool will use ChatGPT to generate field descriptions automatically.

   > **_NOTE:_** You must be connect to VPN to run the tool with **Generate Field Details** enabled.

1. Optionally enable the **Overwrite Existing Field Details** parameter. If you leave disabled the tool will only use ChatGPT to generate field descriptions for fields that don't already have descriptions. When enabled it will overwrite any existing descriptions coming from the feature service.

1. Click **Run**.

1. When finished the Schema Report files will be in the Output Folder you specified under a folder with the same name as the Output File Name parameter.

1. Open the XLSX file and go to the Fields tab in the workbook. 

1. Review the field descriptions in the Details column and make changes to the descriptions as needed.

1. Save the XSLX.

### Apply schema report to feature service
You can use the Apply Schema Report Details To Feature Service tool to apply the field descriptions defined in a schema report to a feature service in ArcGIS Online/Enterprise or to a feature service in the solution-items repo.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Schema** toolset and double-click the **Apply Schema Report Details To Feature Service** tool.

1. In the **Schema Report** parameter browse to your Schema Report (.xlsx format) containing field descriptions.

1. In the **Feature Service or Feature Service** Folder parameter browse to a feature service in your active portal or to a feature service in the solution-items repo.

   > **_NOTE:_** When writing to a feature service definition in the repo browse to \solution-items\templates\Feature Service and select the folder for the feature service for example 'Requests-9daf5761f0974c2ba20afa6e8c386d0e'

1. Optionally disable the **Overwrite Existing Descriptions** parameter. When enabled it will overwrite any existing descriptions in the feature service with the descriptions defined in the schema report.

1. Click **Run**.

## Batch update item properties
When a solution has been downloaded to the repo you can quickly review and edit the tags, snippet, and descriptions properties from the items and groups included with a solution using Excel. This is helpful for ensuring consistency across the items in a solution and to make quick changes in bulk across all the items and groups in a solution.

### Export item properties to Excel
You can use the Export Templates to Excel tool to export the tags, snippet, and descriptions properties from the items and groups included with a solution to Excel. You can then edit these properties in the excel file.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Dev** toolset and double-click the **Export Templates to Excel** tool.

1. In the **Solution** parameter select the solution that you want to export the item properties.

1. In the **Output Folder** parameter browse to a folder on your machine to save the Excel file.

1. Click **Run**.

   > When finished the excel file will be in the Output Folder you specified with the same name as the solution.

1. Open the XLSX file. Each row in the worksheet corresponds to an item or group included with the solution and you can identify each using the **Type** and **Title** columns. 

1. Review and edit the **Tags**, **Snippet**, or **Descriptions** columns. Unique tags need to be seperated by commas.

1. Optionally, change the **Thumbnail** from Keep Existing to Use Default. This will change the item template to use the default thumbnail for the item type.

1. Save the XSLX.

### Batch update item properties from Excel
You can use the Batch Update Templates From Excel tool to apply the item properties defined in the Excel file you modified in the previous steps to the items and groups associated with a solution.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Dev** toolset and double-click the **Batch Update Templates From Excel.

1. In the **Solution** parameter select the solution that you want to export the item properties.

1. In the **Template Properties Excel Table** parameter browse to the .XLSX file containing the modified item properties.

1. Click **Run**.

   > Open Github Desktop and from the Changes tab review the modified files to verify the updated item properties.

## Clean unused folders
Sometimes through the process of downloading solution items and discarding changes there may be left over empty folders in your local repository. These folders don't impact the repo as empty folders are not included in commits and are not pushed to the remote repository. However, the empty folders can sometimes make it difficult to navigate the repo on disk and find the specific template folder you are looking for. A tools is provided to clean out these empty folders.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Admin** toolset and double-click the **Clean Unused Folders** tool.

1. Click **Run**.