This workflow describes the process to make edits to a solution once it has been downloaded and how you can check-in those changes and certify them after they have been merged into the repo. This is typically done as a continuation of another workflow where you have created a new solution or updated an existing solution and downloaded it to your local repository.

Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Edit, test, check-in and certify solutions](https://github.com/user-attachments/assets/1cb5a6ab-7f7c-4a64-859f-f55afd817790)

1. [Make local edits](../wiki/Make-local-edits)

   Some local edits are required when authoring a new solution or a new version of an existing solution, follow the steps in the topic to make these changes. In addition, it is possible to make simple changes to the definition of individual items within a solution item by editing the corresponding file in the solution-items repo. For all other edits to the solution you will make these directly to new items you deploy in your organization by following the next steps.

1. [Upload solution item](../wiki/Upload-solution-item)

   You will upload a version of your solution based on the version in your local branch. Enable the **Insert Original ID Tags** parameter when you run the tool to ensure that any changes you make to items after deploying can be downloaded and associated with the correct templates in your local branch.

1. [Deploy solution item](../wiki/Deploy-solution-item)

   Deploy the solution you uploaded in the previous step to your organization to test and verify the items are created and behave as expected. You will also want to verify any local changes made are working as expected.

   If there are changes you need to make your items you can make them to the newly deployed items. **Important:** Do not go back to the original items, as you may have made updates to your solution since they were packaged. Returning to the original items could result in the loss of those changes. You can also add new items or remove items from the solution as needed. After making the changes you will need to complete the following additional steps to get these changes back to your local branch:

   1. [Recreate solution item](../wiki/Recreate-solution-item)

      You will recreate a new solution item from your deployed solution item. This will pickup all the edits you made to the deployed items and groups as well as any items or groups you added or removed.

   1. [Download solution item](../wiki/Download-solution-item)

      Download the new solution item created in the previous step to download the latest changes to your local branch.

   You may iterate on this workflow multiple times until all issues are resolved. When you have resolved all the issues and are ready to add your solution to the build for certification you can proceed to the next step check your solution files into the repo.

1. [Check-in solution files](../wiki/Check‐in-solution-files)

   Create commits on your local branch to save your changes, push your branch to the remote repository, and submit a pull request to merge your changes into master or a release branch. 

1. [Certify solution item](../wiki/Certify-solution-item)

   You will again test your solution, but this time using the Certify Deployment app. If you discover issues or changes that need to be made at this point you will want to return to beginning of this process to either make local edits directly or upload a new solution item, deploy it, modify the items. Once you make the desired changes you can recreate the solution item and download the changes. 

   This is also where you would share your solution with team members for testing or as part of our holistic testing phase. Issues that are discovered through this testing can be resolved in the same way.

   When you have resolved all the issues found during and testing and verified your solution in the Certify Deployment app your solution is ready for release.