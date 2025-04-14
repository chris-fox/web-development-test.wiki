This workflow describes the process to make edits to a solution once it has been downloaded and how you can check-in those changes and certify them after they have been merged into the repo. This is typically done as a continuation of another workflow where you have created a new solution or updated an existing solution and downloaded it to your local repository.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Edit, test, check-in and certify solutions](https://github.com/user-attachments/assets/1cb5a6ab-7f7c-4a64-859f-f55afd817790)

1. [Make local edits](../wiki/Make-local-edits)
   > Some local edits are required when authoring a new solution or a new version of an existing solution, follow the steps in the topic to make these changes. In addition, it is possible to make simple changes to the definition of individual items within a solution item by editing the corresponding file in the solution-items repo. For all other edits to the solution you will make these directly to new items you deploy in your organization by following the next steps.

1. [Upload solution item](../wiki/Upload-solution-item)
   > You will upload a version of your solution based on the version in your local branch. Enable the **Insert Original ID Tags** parameter when you run the tool to ensure that any changes you make to items after deploying the item can be downloaded back to your local branch.

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > Deploy the solution you uploaded in the previous step to your organization to test and make any desired changes.

At this point new items have been deployed to your organization. You will again test your solution and verify all the new items were created successfully and the solution is functioning properly.

If you discover issues or changes that need to be made, make these changes on the newly deployed items. These items represent the latest version of your solution. **Important:** Do not go back to the original items, as you may have made updates to your solution since they were packaged. Returning to the original items could result in the loss of those changes. At this stage, you can also add new items or remove items from the solution as needed.

After completing all your changes follow the steps in the [Recreate solution item](../wiki/Recreate-solution-item) topic to package a new solution item from the deployed items. You will then repeat steps 3 - 6 to download the changes, upload, and deploy the solution to verify the changes and items behave as expected. You may iterate on this workflow multiple times until all issues are resolved.

When you have resolved all the issues and are ready to add your solution to the build for certification you can proceed to the next step check your solution files into the repo.

1. [Download solution item](../wiki/Download-solution-item)

1. [Check-in solution files](../wiki/Check‐in-solution-files)

1. [Certify solution item](../wiki/Certify-solution-item)
   > You will again test your solution, but this time using the Certify Deployment app. If you discover issues or changes that need to be made at this point you will want to return to step 5 to upload and then deploy your solution item. Once you make the desired changes you can recreate the solution item and download the changes. 
   >
   > This is also where you would share your solution with team members for testing or as part of our holistic testing phase. Issues that are discovered through this testing can be resolved in the same way.
   >
   > When you have resolved all the issues found during and testing and verified your solution in the Certify Deployment app your solution is ready for release.