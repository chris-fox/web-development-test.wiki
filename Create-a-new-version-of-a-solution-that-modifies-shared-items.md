This workflow is designed for when you are creating a **new version of a solution (version 1.0 -> 1.1, 2.0)** and **need to modify items** shared with one or more solutions from the solution-items repo as part of your update. For example, you want to update a feature layer that is reused across other solutions.

> You can determine if the items you want to modify are shared with another solution by using the [Update released templates](../wiki/Update-released-templates) tool. In the tool, select the Solution and review the two parameters, **Templates - Released** and **Templates - Shared**. If any of the items or groups you want to update are under the **Templates - Shared** parameter then these items are shared by at least one other solution. If you select one or more of the shared items it will display another parameter listing Solutions that share the template.

In this scenario, you will also need to modify and create a new version of any solutions that also reference that item. So for example, if two solutions share the same feature layer you will need to create a version 2.0 of both solutions even if you don't plan to make any other changes to the other solution other than the feature layer. You will also need to understand which items from your previous version you will need to modify and which items you want to keep the same. This is important because when a user deploys the new version of your solution after previously having deployed the old version, they will only get the items you modified as part of this workflow. All other items will be reused from the previous version. This is helpful, for example, if you don't need to modify the feature layers the user won't have to reload data into new feature layers after deploying the new version of the solution.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

> **Important** In the workflows below you will be working with multiple solutions at the same time. You will want to complete each step for all the modified solutions before proceeding to the next step. This will ensure each solution stays in sync with the other solutions through the process rather than working on one solution at a time and repeating the workflow for the next solution.

![Create a new version of a solution that modifies shared items](https://github.com/user-attachments/assets/62d37962-35a4-40f3-8fd9-ca63880922f1)

To create a new version of a solution that modifies shared items complete the following steps:

1. [Update released templates](../wiki/Update-released-templates)

   You will use the Update Released Templates tool to create a new version of the items you want to modify for the new version of your solution. This tool will also update the version number of any solutions that share the item. **Important**: If you don't need to modify any of the items or groups that appear under the **Templates - Shared** parameter you will want to follow the steps in the [Create a new version of a solution that does not modify shared items](../wiki/Create-a-new-version-of-a-solution-that-does-not-modify-shared-items) workflow.

1. [Upload solution items](../wiki/Upload-solution-item)

   Upload all the solutions that were modified in the previous step. Enable the **Insert Original ID Tags** parameter when you run the tool.

1. [Deploy solution items](../wiki/Deploy-solution-item)

   Deploy all the solutions you uploaded in the previous step. This will create all the items that you can modify for your updated solutions.

1. Make the edits to the items you marked as being updated. Author new items or remove items from the solutions.

   At this point you can make any edits to the updated items that were deployed in the previous step. You can also add new items or remove existing items. If you find that you need to edit items that you didn't create new templates for in step 1, you will need to return to step 1 and rerun the tool for these items.

1. [Recreate solution items](../wiki/Recreate-solution-item)

   Recreate a solution item for each of the deployed solution items that you deployed in step 3. This will pickup all the edits you made to the deployed items and groups as well as any items or groups you added or removed.

1. [Deploy solution items](../wiki/Deploy-solution-item)

   Deploy the solutions you created in the previous step to your organization to test and verify the items are created and behave as expected. If you discover issues or changes that need to be made, go back to step 4 and make the changes to the items. You will then recreate, deploy, and test the solutions again. You may iterate on this workflow multiple times until all issues are resolved.

   When you have resolved all the issues you can proceed to the next step where you will download the solution items to your local repository for further review and testing.

1. [Download solution items](../wiki/Download-solution-item)

   Download the latest solution items you tested and verified in the previous step.

1. [Edit, test, check-in and certify solutions](../wiki/Edit,-test,-check‐in,-and-certify-solutions)

   You will now move to the **Edit, test, check-in and certify solutions** workflow. This is a shared workflow that is common across all solution development and allows you to work with you solution item directly in the solution-items repo. At this point you should no longer return to the original items you authored for your solution. Once downloaded to the repo, you can make changes to your items locally and returning to the original items could result in the loss of these changes. This workflow describes how you can test and make edits to your solution after it has been downloaded and ultimately check it into the repo to include for release.