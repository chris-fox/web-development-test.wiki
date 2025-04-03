We use GitHub to manage our solution items as source code. This gives us the ability to track changes with our solutions and keep the history of our solutions for our various releases. We can also easily build these solution items for a specific release to a specified environment. To a new solution item or make changes to an existing solution item you first need to use the **Download Solution Item** tool to download the contents of a solution item and create or update all the required files in your local repository. You can then review the file changes using GitHub Desktop.

To download a solution item to your local repository complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. From the Sign-in, sign into the organization that has the solution item you want to download.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Download Solution Item** tool.

1. In the **Item ID** paste the item ID of the solution item you want to download.

1. Optionally, enable the **Use Default Thumbnails** parameter. When enabled each item in the solution will use the default thumbnail for the item type. This is the default behavior and should only be unchecked if you have items that need to have thumbnails different from the default item type thumbnail.

1. Optionally, enable the **Download Released Templates (Silent Update)** parameter. By default only templates with a status of Not Released will be downloaded. When this setting is enabled changes to Released templates will also be downloaded.

   > The tool will display two read-only parameters listing all the templates included in the solution by their release status. Released templates are versions of an item or group that have gone out to users in a release of a solution and it means they may have already been deployed to a user. Not Released templates are versions of an item or group that has not gone out in a release of a solution. 
   >
   > This is important because if you make a silent update (modify a released template) you will have users with the same version of the solution, but potentially different functionality or capabilities between their versions. Silent updates should only be reserved for functionality that is not significantly impact the capabilities of the solution and is not important to note in a release note for users and technical support.

1. Click **Run**.

   If the tool fails, log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

   When the tool successfully runs it will download the solution item as files in your local repository (`C:\git\solution-items`). You can view the files changes using GitHub Desktop as discussed in the [Review and make local edits](../wiki/Review-and-make-local-edits) topic.