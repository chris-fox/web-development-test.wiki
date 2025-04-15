This workflow is designed when you are creating a **new solution (version 1.0)** and **don't need to modify existing items** but want to **reuse existing items** from the solution-items repo as part of your solution. Reuse existing items means that you want to use items or groups already checked into the repo in your solution, but don't need to modify these items. For example, reuse a feature layer from another solution.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Create a new solution that reuses items](https://github.com/user-attachments/assets/aeb34c96-cdff-4cd4-aa09-9136082e59fd)

To create a new solution that reuses items complete the following steps:

1. [Upload solution item](../wiki/Upload-solution-item)

   Upload the existing solution that has the item(s) you want to reuse. If there are multiple items across different solutions upload each. Enable the **Insert Original ID Tags** parameter when you run the tool.

1. [Deploy solution item](../wiki/Deploy-solution-item)

   Deploy the solution(s) you uploaded in the previous step. This will create the item(s) that you can reuse in your new solution.

1. Author the items and groups for your solution.

   In addition to creating the new items and groups for your solution you can also add or reference the items that you want to reuse from the solution(s) you deployed in the previous step. Do not edit the items you want to reuse. If you need to modify these items follow the steps in the [Create a new solution that modifies items](../wiki/Create-a-new-solution-that-modifies-items) workflow instead.

1. [Create solution item](../wiki/Create-solution-item)

   Create a new solution item from the items and groups you authored in the previous step.

1. [Deploy solution item](../wiki/Deploy-solution-item)
   
    Deploy the solution you uploaded in the previous step to your organization to test and verify the items are created and behave as expected. If you discover issues or changes that need to be made, go back to step 3 and make the changes to the items. You will then create, deploy, and test the solution again. You may iterate on this workflow multiple times until all issues are resolved.

   When you have resolved all the issues you can proceed to the next step where you will download the solution item to your local repository for further review and testing.

1. [Download solution item](../wiki/Download-solution-item)

   Download the latest solution item you tested and verified in the previous step.

1. [Edit, test, check-in and certify solutions](../wiki/Edit,-test,-check‐in,-and-certify-solutions)

   You will now move to the **Edit, test, check-in and certify solutions** workflow. This is a shared workflow that is common across all solution development and allows you to work with you solution item directly in the solution-items repo. At this point you should no longer return to the original items you authored for your solution. Once downloaded to the repo, you can make changes to your items locally and returning to the original items could result in the loss of these changes. This workflow describes how you can test and make edits to your solution after it has been downloaded and ultimately check-in into the repo to include for release.