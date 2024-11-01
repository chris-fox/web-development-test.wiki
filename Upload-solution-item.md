The **Upload Solution Item** tool can be used to create a solution item in an ArcGIS Organization using the definition of the solution item within the repository. 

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

1. Optionally, specify the title of the solution item in the **Solution Item Title** parameter. If left blank the item will have the same name as the solution.

1. Optionally, specify the name of the folder to create the solution item under in the **Folder name in My Contents** parameter. The folder will be created if does not exist. If left blank the item will be created in the user's home folder.

1. Optionally, enable the **Insert Original ID Tags** parameter. You will use this option only if you are updating or creating a solution which will reuse existing content.

1. Optionally, enable the **Format Solution for Enterprise**. You will use this option only if you want to deploy and test your solution in ArcGIS Enterprise.

1. Click **Run**.

   If the tool fails it means that there is an issue with one or more files associated with the solution. A common cause of this is a JSON formatting issue in one of the files, for example a missing comma. In the tool messages it will report where the error occurred and in some cases which line in the file. If it is a JSON error and you are not sure where the exact error is you can use the [JSON Online Validator](https://jsonlint.com/) website to copy/paste your JSON and highlight the error. Once you resolve the error in the file, try to run the tool again. If it is still failing and you are unable to figure out the cause log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

   When the tool successfully runs it will create the new solution item in your content. This will not deploy the solution item. From a web browser you can log into your org to view the item and you can follow the steps in the [Deploy solution item](../wiki/Deploy-solution-item) topic to deploy the solution item.
