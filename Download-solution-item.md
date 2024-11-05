We use GitHub to manage our solution items as source code. This gives us the ability to track changes with our solutions and keep the history of our solutions for our various releases. We can also easily build these solution items for a specific release to a specified environment. To a new solution item or make changes to an existing solution item you first need to use the **Download Solution Item** tool to download the contents of a solution item and create or update all the required files in your local repository. You can then review the file changes using GitHub Desktop.

To download a solution item to your local repository complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the “C:\git\solution-items” folder and click **OK**. 

1. From the Sign-in, sign into the organization that has the solution item you want to download.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Download Solution Item** tool.

1. The **Output Folder** parameter should default to "C:\git\solution-items".

1. In the **Item ID** paste the item ID of the solution item you want to download.

1. Optionally, enable the **Use Default Thumbnails** parameter. When enabled each item in the solution will use the default thumbnail for the item type. This is the default behavior and should only be unchecked if you have items that need to have thumbnails different from the default item type thumbnail.

1. Optionally, enable the **Overwrite Released Templates (For Testing Only)** parameter. This will overwrite all downloaded templates even those have already been released so you can compare the changes in GitHub Desktop. After comparing, the changes need to be discarded and the tool rerun without this setting.

1. Click **Run**.

   If the tool fails, log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

   When the tool successfully runs it will download the solution item as files in your local repository (C:\git\solution-items). You can view the files changes using GitHub Desktop as discussed in the [Review and make local edits](../wiki/Review-and-make-local-edits) topic.

## Solution Contents parameter
The **Solutions Contents** parameter is integral to updating your solution and ensuring your downloads work correctly. This section will show all the templates associated with the solution you wish to download. If you are downloading a new solution, by default nothing will be checked. This is expected behavior and will still download everything. 

The auto-selection of items to download are based on the last modified timestamp. If you have items automatically selected that aren't being updated or created, ensure they aren't selected when you run the tool. Inadvertent changes to a template can occur during Solution creation -- ensuring that only items you need to download are checked will keep everything working smoothly. 

Selecting a template to download indicates to the tool that it has changes or is new and will require a new ID. A new ID will only be generated if the existing template on disk is flagged as released. If a new ID is generated, the tool will walk any upstream dependencies and generate new IDs as needed. If an item accidentally has been flagged, duplicate items will be generated in your local repository and when deployed will not reuse content correctly. 