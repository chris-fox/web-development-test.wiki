The **Update Released Templates** tool can be used to create new versions of templates (items and groups) associated with one or more solutions. This tool is typically used at the beginning of development when you need to create an update to an existing solution or want to update an existing item or group that you would like to reuse in a new solution. When run the tool will create copies of the requested templates and any templates that have dependencies on the requested template. Each new template will have a new ID and this is critical to ensure that these are seen as new items when the user deploys the solution rather than reusing previously deployed items. The tool will also update the version number of any solutions that reference the new templates. If a new feature service template is created the solution will get a major version changes (ex. 1.0 -> 2.0). Otherwise it will get a minor version changes (ex 1.0 -> 1.1).

To update the released templates for one or more solutions in the repository complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Update Released Templates** tool.

1. In the **Solution** parameter select the solution that you want to update the released templates.

1. Optionally, in the **Templates - Released** parameter select the templates that you plan to update in the solution.
   > These templates are not shared by any other solution and as a result will not impact any other solutions.

1. Optionally, in the **Templates - Shared** parameter select the templates that you plan to update in the solution.
   > These templates are shared by other solutions and will require an update to these other solutions.

1. Click **Run**. 
   > When the tool successfully runs it will update the files in your local repository `C:\git\solution-items`. You can view the files changed using GitHub Desktop as discussed in the [Review and make local edits](../wiki/Make-local-edits) topic.

1. Commit changes to your local branch. Before moving on we want to save the state of any new template folders by creating a commit. This makes it easier to review any changes that come from new development later on. In GitHub Desktop, fill out the Summary field and Click the **Commit to _branch_** button.

