The **Upload Solution Item** tool can be used to create a solution item in an ArcGIS Organization using the definition of the solution item within the repository. The build process uses similar logic to build solution items for the Certify app and as part of our ArcGIS Online and Enterprise releases. You will typically use the **Upload Solution Item** tool after you have downloaded new changes to the repo or make local changes to files associated with a solution. This will allow you to deploy the resulting solution item and verify the changes you made.

To upload a solution item from the repository complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Upload Solution Item** tool.

1. In the **Upload Type** parameter select **Create New**.

1. In the **Solution Folder** parameter browse to **Folders** > **solution-items** > **solutions** and select the folder for your solution. Click **OK** to add the folder.

1. Optionally, specify the title of the solution item in the **Solution Item Title** parameter. If left blank the item will have the same name as the solution.

1. Optionally, specify the name of the folder to create the solution item under in the **Folder name in My Contents** parameter. The folder will be created if does not exist. If left blank the item will be created in the user's home folder.

1. Optionally, enable the **Insert Original ID Tags** parameter. This parameter is used to connect new deployed items with the original item in the repo. Use this option if you will be testing the item or if you are updating or creating a solution which will reuse existing content.

1. Optionally, enable the **Format Solution for Enterprise**. You will use this option if you want to deploy and test your solution in ArcGIS Enterprise.

1. Click **Run**.

   If the tool fails it means that there is an issue with one or more files associated with the solution. A common cause of this is a JSON formatting issue in one of the files, for example a missing comma. In the tool messages it will report where the error occurred and in some cases which line in the file. If it is a JSON error and you are not sure where the exact error is you can use the [JSON Online Validator](https://jsonlint.com/) website to copy/paste your JSON and highlight the error. Once you resolve the error in the file, try to run the tool again. If it is still failing and you are unable to figure out the cause log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

   When the tool successfully runs it will create the new solution item in your content. This will not deploy the solution item. From a web browser you can log into your org to view the item and you can follow the steps in the [Deploy solution item](../wiki/Deploy-solution-item) topic to deploy the solution item.
