This workflow is designed when you **don't need to reuse any existing items** from the solution-items repo as part of your solution. This could be when creating a **brand new solution (version 1.0)** or an **update to an existing solution with all new items**. All new items means that no items or groups in the solution are shared with another solution in the repo.

You will start by authoring all of your items and groups in your ArcGIS Online organization. When your items are ready to package into a solution you can begin the workflow. Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

![Create a new solution](https://github.com/user-attachments/assets/ba35c58b-52ca-4e68-b215-827e8f0a7df7)

To create a new solution complete the following steps:

1. [Create solution item](../wiki/Create-solution-item)

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > At this point you will test your solution and verify all items were created successfully and the solution is functioning properly. If you discover issues or changes that need to be made you can go back to the original items and make the desired changes. You will then go back to step 1 and re-create the solution item. You may do this several times during the development process. 
   >
   > When you have resolved all the issues and are ready to add your solution to the repo you can proceed to the next step where you will download the solution item to your local repository for further review and testing.

1. [Download solution item](../wiki/Download-solution-item)

1. [Make local edits](../wiki/Make-local-edits)

1. [Upload solution item](../wiki/Upload-solution-item)
   > Enable the **Insert Original ID Tags** parameter

1. [Deploy solution item](../wiki/Deploy-solution-item)
   > At this point new items have been deployed to your organization. You will again test your solution and verify all the new items were created successfully and the solution is functioning properly.
   >
   > If you discover issues or changes you would like to make you will make the changes on the new deployed items. The new deployed items reflect the latest version of your solution. You should not return to the original items as you may have made changes to your solution since the original items were packaged and this would cause you to lose these changes. In addition to editing the items, you can also add or remove items from the solution at this point. 
   >
   > When you have completed all your changes follow the steps in the [Recreate solution item](../wiki/Recreate-solution-item) topic to package a new solution item. You will then repeat steps 3 - 6 to download the changes, upload, and deploy the solution to verify the changes and items behave as expected.
   >
   > You will iterate on this workflow until there are no more issues and you are ready to check your solution files into the repo to have it included in the build for certification.

1. [Check-in solution files](../wiki/Check‐in-solution-files)

1. [Certify solution item](../wiki/Certify-solution-item)
   > You will again test your solution, but this time using the Certify Deployment app. If you discover issues or changes that need to be made at this point you will want to return to step 5 to upload and then deploy your solution item. Once you make the desired changes you can recreate the solution item and download the changes. 
   >
   > This is also where you would share your solution with team members for testing or as part of our holistic testing phase. Issues that are discovered through this testing can be resolved in the same way.
   >
   > When you have resolved all the issues found during and testing and verified your solution in the Certify Deployment app your solution is ready for release.