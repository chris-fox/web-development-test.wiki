After modifying solution items on disk, they will need to be tested in ArcGIS Online before being committed to the Solution Items repository. This workflow is designed to help you test items after being edited on disk or to generate a solution item which will be used to update a solution.  

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch that has the version of the solution item you want to build from.

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the “C:\git\solution-items” folder and click **OK**. 

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Upload Solution Item** tool.

1. 

> Use the following settings to upload the solution item  
>
> **Upload Type**: Create new
> **Source Folder**: The path to the solution folder on disk that is being uploaded. These folders are found in the 'solutions' folder in the solution-items repo.  
> **Solution Item Title**:The name of the solution item to be created in the org. If not provided, title will default to what is found in base.json file.  
> **Folder name in My Content**: Folder where item will be saved in user's contents. Folder will be created if does not exist. Default is the root of user's contents.  
> **Insert Original ID Tags**: Add a tag to each template specifying the Original Item ID. Use this option only if you are updating or creating a solution which will share content.  
> **Format Solution for Enterprise**: Use this option when testing on ArcGIS Enterprise. It will format your solution for use in ArcGIS Enterprise

    
    
    
![uplaod](https://devtopia.esri.com/storage/user/897/files/e1aa0506-7def-4909-86fe-466c9e12658f)


**Note:** Use this tool if you want to take an solutions item (or related resources of an item) from the codebase (devtopia) then push it into an AGOL or Enterprise organization. This will not deploy the solution item. Once the solution item is in your organization, you'll need to share it with the testing app and deploy it.
