This topic describes tools that can be helpful when developing solution items. In this topic you will find the following sections:

* [Generate feature service descriptions](#Generate-feature-service-field-descriptions). Use these tools to automate the creation of feature service descriptions using AI.

* [Clean unused folders](#Clean-unused-folders). Use this tool to delete empty or unused folders in your local repository.

## Generate feature service field descriptions
Including field descriptions with Feature Services can help users understand the purpose of each field and the anticipated values it contains. These field descriptions can edited manually from the item details page. We also provide a set of tools that can help you automatically generate field descriptions using AI, review the resulting descriptions and apply them to a live feature service or the a feature service definition in the repo. Field descriptions should be applied to all the feature services delivered in our solutions.
> **_NOTE:_** You only need to apply descriptions to the source feature service fields. Views automatically inherit descriptions from the fields in the source service.

### Generate a schema report with details
In ArcGIS Pro there are tools that allow you to generate schema reports from feature classes and feature services. These schema reports can be used as a way to visualize and explore your data model, as a data dictionary, or as the foundation for a more detailed document. Currently there is no way to store descriptions on geodatabase feature classes and as a result the out of the box schema reports don't support field descriptions. We have created a custom tool, Generate Schema Report Details, that builds off the out of the box Generate Schema Report tool that adds a 'Details' column to store descriptions on fields. When run against an existing feature service it will pull any descriptions on fields and write them to the Details field. In addition, you can use the tool to automatically generate field descriptions using ChatGPT. 
> **_NOTE:_** For best results add an item description to your service and each layer and table to provide ChatGPT with more context when generating field descriptions. We will also use the field name, alias and domain as context for generating the description.

1. Open ArcGIS Pro and in a project connect to the "C:\git\solution-items" folder.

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

1. Open ArcGIS Pro and in a project connect to the "C:\git\solution-items" folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Schema** toolset and double-click the **Apply Schema Report Details To Feature Service** tool.

1. In the **Schema Report** parameter browse to your Schema Report (.xlsx format) containing field descriptions.

1. In the **Feature Service or Feature Service** Folder parameter browse to a feature service in your active portal or to a feature service in the solution-items repo.

   > **_NOTE:_** When writing to a feature service definition in the repo browse to \solution-items\templates\Feature Service and select the folder for the feature service for example 'Requests-9daf5761f0974c2ba20afa6e8c386d0e'

1. Optionally disable the **Overwrite Existing Descriptions** parameter. When enabled it will overwrite any existing descriptions in the feature service with the descriptions defined in the schema report.

1. Click **Run**.

## Clean unused folders
Sometimes through the process of downloading solution items and discarding changes there may be left over empty folders in your local repository. These folders don't impact the repo as empty folders are not included in commits and are not pushed to the remote repository. However, the empty folders can sometimes make it difficult to navigate the repo on disk and find the specific template folder you are looking for. A tools is provided to clean out these empty folders.

1. Open ArcGIS Pro and in a project connect to the "C:\git\solution-items" folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Admin** toolset and double-click the **Clean Unused Folders** tool.

1. Click **Run**.