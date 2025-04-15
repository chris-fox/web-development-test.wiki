This workflow is designed for when you are creating a **new solution (version 1.0)** and need to **modify existing items** from the solution-items repo as part of your solution. Modify existing items means that you want to use items or groups already checked into the repo in your solution, but also need to modify these items. For example, you want reuse a feature layer from another solution but need to make updates to the layer like add new fields or a new layer or table. 

In this scenario, you will also need to modify and create a new version of any solutions that also reference that item. So for example, your new solution you are creating will be version 1.0, but you will also need to create a version 2.0 of the other solution that references the same feature layer. This is required to ensure that users who have already deployed the version 1.0 of the other solution will get the updated feature layer when they deploy the 2.0 version of the other solution.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Create a new solution that modifies items](https://github.com/user-attachments/assets/dae63b2d-239f-4588-9337-addfe7a3ef64)

To create a new solution that modifies existing items complete the following steps:

1. [Update released templates](../wiki/Update-released-templates)

   You will use the Update Released Templates tool to create a new version of the item(s) you want to modify. This tool will also update the version number of the solution(s) that share this item. It is important to commit file changes made by this tool before moving forward with this workflow.

1. [Upload solution items](../wiki/Upload-solution-item)

   Upload the solution that was updated in the previous step. If multiple solutions were updated upload each. Enable the **Insert Original ID Tags** parameter when you run the tool.

1. [Deploy solution items](../wiki/Deploy-solution-item)

   Deploy the solution(s) you uploaded in the previous step. This will create all the items that you can modify for your new solution and the updated solutions.

1. Author all of your items and groups for your new solution. Make the updates to the items you marked as being updated in step 1.

   For example let's use the example of making an update to a shared feature layer. At this point you can make the desired schema changes to the feature layer you deployed in the previous step. You can add or reference this layer in the new items you author for your new solution. You can also make any needed edits to the items in the other solutions that reference this feature layer.

1. [Create solution item](../wiki/Create-solution-item)

   Create a new solution item from the items and groups you authored in the previous step.

1. [Recreate solution item(s)](../wiki/Recreate-solution-item)

   Recreate solution item(s) from the deployed solution item(s) that you deployed in step 3. This will pickup all the edits you made to the deployed items and groups as well as any items or groups you added or removed.

1. [Deploy solution items](../wiki/Deploy-solution-item)

   Deploy all the solutions you created in the previous two steps to your organization to test and verify the items are created and behave as expected. If you discover issues or changes that need to be made, go back to step 4 and make the changes to the items. You will then create, deploy, and test the solutions again. You may iterate on this workflow multiple times until all issues are resolved.

   When you have resolved all the issues you can proceed to the next step where you will download the solution items to your local repository for further review and testing.

1. [Download solution items](../wiki/Download-solution-item)

   Download your new solution item and repeat for all the updated solution items you tested and verified in the previous step.

1. [Edit, test, check-in and certify solutions](../wiki/Edit,-test,-check‐in,-and-certify-solutions)

   You will now move to the **Edit, test, check-in and certify solutions** workflow. This is a shared workflow that is common across all solution development and allows you to work with you solution item directly in the solution-items repo. At this point you should no longer return to the original items you authored for your solution. Once downloaded to the repo, you can make changes to your items locally and returning to the original items could result in the loss of these changes. This workflow describes how you can test and make edits to your solution after it has been downloaded and ultimately check it into the repo to include for release.