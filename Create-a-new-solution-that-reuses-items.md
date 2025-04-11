This workflow is designed when you are creating a **new solution (version 1.0)** and **don't need to modify existing items** but want to **reuse existing items** from the solution-items repo as part of your solution. Reuse items means that you want to use items or groups already checked into the repo in your solution, but don't need to modify these items. For example, reuse a feature layer from another solution or from the previous version of your new solution.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Create a new solution that reuses items](https://github.com/user-attachments/assets/aeb34c96-cdff-4cd4-aa09-9136082e59fd)

To create a new solution that reuses items complete the following steps:

1. [Upload solution item](../wiki/Upload-solution-item)
   > You should upload the existing solution that has the item(s) you want to reuse. If there are multiple items across different solutions upload each. Ensure you enable the **Insert Original ID Tags** parameter.

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > Deploy the solution(s) you uploaded in the previous step. This will create the item(s) you want to reuse in your content.

1. Author all of your items and groups for your solution in your ArcGIS Online organization.
   > You can add or reference these items from the other items in your solution. Do not edit the items that you are reusing from another solution. If you need to modify these items follow the steps in the [Create a new solution that modifies items](../wiki/Create-a-new-solution-that-modifies-items) workflow instead.

1. [Create solution item](../wiki/Create-solution-item)

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > At this point you will test your solution and verify all items were created successfully and the solution is functioning properly. If you discover issues or changes that need to be made, make these changes on the original items. You will then go back to step 1 and re-create the solution item. You may iterate on this workflow multiple times until all issues are resolved.
   >
   > When you have resolved all the issues and are ready to add your solution to the repo you can proceed to the next step where you will download the solution item to your local repository for further review and testing.

1. [Download solution item](../wiki/Download-solution-item)

1. [Make local edits](../wiki/Make-local-edits)

1. [Upload solution item](../wiki/Upload-solution-item)
   > Enable the **Insert Original ID Tags** parameter

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > At this point new items have been deployed to your organization. You will again test your solution and verify all the new items were created successfully and the solution is functioning properly.
   >
   > If you discover issues or changes that need to be made, make these changes on the newly deployed items. These items represent the latest version of your solution. **Important:** Do not go back to the original items, as you may have made updates to your solution since they were packaged. Returning to the original items could result in the loss of those changes. At this stage, you can also add new items or remove items from the solution as needed.
   >
   > After completing all your changes follow the steps in the [Recreate solution item](../wiki/Recreate-solution-item) topic to package a new solution item from the deployed items. You will then repeat steps 3 - 6 to download the changes, upload, and deploy the solution to verify the changes and items behave as expected. You may iterate on this workflow multiple times until all issues are resolved.
   >
   > When you have resolved all the issues and are ready to add your solution to the build for certification you can proceed to the next step check your solution files into the repo.

1. [Check-in solution files](../wiki/Check‐in-solution-files)

1. [Certify solution item](../wiki/Certify-solution-item)
   > You will again test your solution, but this time using the Certify Deployment app. If you discover issues or changes that need to be made at this point you will want to return to step 5 to upload and then deploy your solution item. Once you make the desired changes you can recreate the solution item and download the changes. 
   >
   > This is also where you would share your solution with team members for testing or as part of our holistic testing phase. Issues that are discovered through this testing can be resolved in the same way.
   >
   > When you have resolved all the issues found during and testing and verified your solution in the Certify Deployment app your solution is ready for release.