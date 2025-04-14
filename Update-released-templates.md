The **Upload Solution Item** tool can be used to create a solution item in an ArcGIS Organization using the definition of the solution item within the repository. The build process uses similar logic to build solution items for the Certify app and as part of our ArcGIS Online and Enterprise releases. You will typically use the **Upload Solution Item** tool after you have downloaded new changes to the repo or make local changes to files associated with a solution. This will allow you to deploy the resulting solution item and verify the changes you made.

To upload a solution item from the repository complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Update Released Templates** tool.

1. In the **Upload Type** parameter select **Create New**.

1. In the **Solution* parameter select the solution that you want to update the released templates.

1. Optionally, in the **Templates - Released"" parameter select the templates that you plan to update in the solution.
   > These templates are not shared by any other solution and as a result will not impact any other solutions.

1. Optionally, in the **Templates - Shared"" parameter select the templates that you plan to update in the solution.
   > These templates are shared by other solutions and will require an update to these other solutions.

1. Click **Run**.

When the tool successfully runs it will create the new solution item in your content. This will not deploy the solution item. From a web browser you can log into your org to view the item and you can follow the steps in the [Deploy solution item](../wiki/Deploy-solution-item) topic to deploy the solution item.
