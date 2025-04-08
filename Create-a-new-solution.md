This workflow can be used when creating a **brand new solution (version 1.0)** or an **update to an existing solution with all new items**. All new items means that no items or groups in the solution are shared with another solution in the repo.

You will start by authoring all of your items and groups in your ArcGIS Online organization. When your items are ready to package into a solution you can begin the workflow. Each of the green process steps corresponds to its own page in the wiki. This is an iterative process as you will likely need to make changes to the items included in the solution as you discover issues in testing along the way.

<img alt="Create a new solution" src="https://github.com/user-attachments/assets/2c8f3c8d-2560-4ff5-9819-821e98c3943c" />

To create a new solution complete the following steps:

1. [Create solution item](../wiki/Create-solution-item)

1. [Deploy solution item](../wiki/Deploy-solution-item)

   At this point you will test your solution and verify all items were created successfully and the solution is functioning properly. If you discover issues or changes that need to be made you can go back to the original items and make the desired changes. You will then go back to step 1 and re-create the solution item. You may do this several times during the development process. 

   When you have resolved all the issues and are ready to add your solution to the repo you can proceed to the next step where you will download the solution item to your local repository for further review and testing.

1. [Download solution item](../wiki/Download-solution-item)

1. [Make local edits](../wiki/Make-local-edits)

1. [Upload solution item](../wiki/Upload-solution-item)

1. [Deploy solution item](../wiki/Deploy-solution-item)

   At this point you will again test your solution and verify all items were created successfully and the solution is functioning properly. If you discover issues or changes that need to be made you have two options:

   ### Edit files on disk
   For some changes you may find it easiest to make the changes by editing the files in your local repository. This requires an understanding of JSON and how different item settings are written to the item JSON. After making your local changes you can re-test the solution by uploading the solution item and deploying it again. 

   1. [Make local edits](../wiki/Make-local-edits)

   1. [Upload solution item](../wiki/Upload-solution-item)

   1. [Deploy solution item](../wiki/Deploy-solution-item)

   ### Edit items in ArcGIS Online
   For most changes it will be easiest to edit the items in ArcGIS Online, re-package, and download the solution. Since it is possible that you already made local changes to your solution, it is best practice to upload you solution from the local repository and deploy new items in your organization. If you go back use the original items you packaged in step 1 and you will lose any local changes you have made since when you repackage the items. 

   When you upload from the repository to make changes, you will want to enable the Insert Original ID Tags parameter in the **Upload Solution Item** tool. You will also use a new Recreate a Solution tool

   1. [Upload solution item](../wiki/Upload-solution-item)

   1. [Deploy solution item](../wiki/Deploy-solution-item)

   1. [Recreate solution item](../wiki/Recreate-solution-item)

   1. [Download solution item](../wiki/Download-solution-item)

   1. [Make local edits](../wiki/Make-local-edits)

   1. [Upload solution item](../wiki/Upload-solution-item)

   1. [Deploy solution item](../wiki/Deploy-solution-item)
   
   You will iterate on either of these workflows until you have resolved all the issues and are happy with the state of your solution. At this point you are now ready to check your solution files into the repo and have it included in the build for certification.

1. [Check-in solution files](../wiki/Check‐in-solution-files)

1. [Certify solution item](../wiki/Certify-solution-item)

   You will again test your solution, but this time using the Certify Deployment app. If you discover issues or changes that need to be made at this point you have the same two options as above. Make the changes locally by returning to step 4 in the workflow or edit the original items in your organization and return to step 1 in the workflow.

   This is also where you would share your solution with team members for testing or as part of our holistic testing phase. Issues that are discovered through this testing can be resolved in the same way, either by making local edits returning to step 4 or editing the original items and returning to step 1 in the workflow.

   When you have resolved all the issues found during and testing and verified your solution in the Certify Deployment app your solution is ready for release.