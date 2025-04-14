This workflow is designed when you are creating a **new solution (version 1.0)** and need **modify existing items** from the solution-items repo as part of your solution. Modify existing items means that you want to use items or groups already checked into the repo in your solution, but also need to modify these items. For example, you want reuse a feature layer from another solution but need to make updates to the layer like add new fields or a new layer or table. 

In this scenario, you will also need to modify and create a new version of any solutions that also reference that item. So for example, your new solution you are creating will be version 1.0, but you will also need to create a version 2.0 of the other solution that references the same feature layer. This is required to ensure that users who have already deployed the version 1.0 of the other solution will get the updated feature layer when they deploy the 2.0 version of the other solution.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Create a new solution that reuses items](https://github.com/user-attachments/assets/aeb34c96-cdff-4cd4-aa09-9136082e59fd)

To create a new solution that reuses items complete the following steps:

1. [Update released templates](../wiki/Update-released-templates)
   > You will use the Update Released Templates tool to create a new version of the item(s) you want to modify and reuse. This tool will also update the version number of the solution(s) that share this item.

1. [Upload solution item](../wiki/Upload-solution-item)
   > Upload the solution that was updated in the previous step. If multiple solutions were updated upload each. Enable the **Insert Original ID Tags** parameter when you run the tool.

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > Deploy the solution(s) you uploaded in the previous step. This will create all the items for the updates solution(s).

1. Author all of your items and groups for your new solution and updates the items from the other solution(s) in your organization.
   > If we take the example of making an update to a shared feature layer, at this point you could make the desired schema changes to the feature layer you deployed in the previous step. You could then add or reference this layer in the new items you author for your new solution. You will also want to make any desired updates to the items deployed with the solution(s) in the previous step to account for these feature layer changes. Once you have 

1. [Create solution item](../wiki/Create-solution-item)
   > Create a solution item for you new solution.

1. [Recreate solution item](../wiki/Recreate-solution-item)
   > Recreate solution item(s) from the deployed solution item(s) that was created in step 3.

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > You will now want to deploy the new solution and the updated solutions and verify all items were created successfully and all the solutions are functioning properly. If you discover issues or changes that need to be made, make these changes on the original items. You will then go back to step 5 to create the new solution and/or recreate the updated solution item(s). You may iterate on this workflow multiple times until all issues are resolved.
   >
   > When you have resolved all the issues and are ready to add your new solution to the repo you can proceed to the next step.

1. [Download solution item](../wiki/Download-solution-item)
   > Download your new solution item and repeat for the updated solution item(s) you created in step 6.

1. [Make local edits](../wiki/Make-local-edits)

1. [Upload solution item](../wiki/Upload-solution-item)
   > Enable the **Insert Original ID Tags** parameter when you run the tool.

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