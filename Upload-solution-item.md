After modifying solution items on disk, they will need to be tested in ArcGIS Online before being committed to the Solution Items repository. This workflow is designed to help you test items after being edited on disk or to generate a solution item which will be used to update a solution.  

Use this tool if you want to take an solutions item (or related resources of an item) from the codebase (devtopia) then push it into an AGOL or Enterprise organization. This will not deploy the solution item. Once the solution item is in your organization, you'll need to share it with the testing app and deploy it.

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch that has the version of the solution item you want to build from.

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the “C:\git\solution-items” folder and click **OK**. 

1. From the Sign-in, sign into the organization you want to upload the solution item to.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Upload Solution Item** tool.

1. In the **Upload Type** parameter select **Create New**.

1. In the **Solution Folder** parameter browse to **Folders** > **solution-items** > **src** and select the folder for your solution. Click **OK** to add the folder.

1. Optionally specify the title of the solution item in the **Solution Item Title** parameter. If left blank the item will have the same name as the solution.

1. Optionally specify the name of the folder to create the solution item under in the **Folder name in My Contents** parameter. If left blank the item will have the same name as the solution. The folder will be created if does not exist. If left blank the item will be created in the user's home folder.

1. **Insert Original ID Tags**: Add a tag to each template specifying the Original Item ID. Use this option only if you are updating or creating a solution which will share content.

1. **Format Solution for Enterprise**: Use this option when testing on ArcGIS Enterprise. It will format your solution for use in ArcGIS Enterprise

1. Click **Run**.


