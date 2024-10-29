When you create a solution item it is a snapshot of those items when the solution was created. Any changes you make to the items after the solution item was created they will have no impact on the Solution. If you need to make changes to any items you will need to recreate the solution item to incorporate the changes.

## Create solution
1. In a browser login to your ArcGIS Online org containing the items you want to create a Solution from
1. Create a new group in the org giving it the name of the Solution and the tag ‘deploy.solution’. 
1. Share all the items you want to include in the Solution with the group.
1. To include groups in the solution do the following:
   * Open the details page for the group you wish to package with your solution
   * Get the Group ID for the group (can be found in the URL)
   * Navigate to the group you created above
   * Add a tag to the group. The tag should be structured as follows. "group.GroupID" for example: "group.bcda371c7bbb4b7fb3a7815e8d8e1c42"
   * Repeat for each group you want to add to the solution
1. In a browser open the [Create Solution](https://solutionstest.geocloud.com/create) app and sign in using the same org credentials used in step 1.
1. Find the card corresponding to the group you created in step 2, hover over it and click Create.
1. When complete, hover over the card and click open to view the new Solution item in your org.
1. In the item details verify all the items associated with the Solution appear under the Solution Contents.

 Tip: Solution can fail to create an item if any item being packaged are from a different organization

## Configure spatial reference parameter
When deploying a solution it is possible to prompt a user to specify the spatial reference they want to apply to feature services created during the deployment. To configure this setting, in the Create app browse to the My Templates page and click the Configure button on the solution card:

![image](https://media.devtopia.esri.com/user/591/files/d02b77d5-2b27-4087-aa3c-4abd5de101d5)

This will bring up the configuration dialog where you can enable this parameter, define which services should have this spatial reference applied to, and whether you want to present Web Mercator as the default selected spatial reference when deploying the solution. 
 
Feature services that are enabled (for example LandUseCases and ElectionGeography below) will have the user selected spatial reference applied during deployment. Feature services that are not selected will keep the originally defined spatial reference. This is important because some services should not have a custom spatial reference applied, for example Workforce Assignment services and other services may just not make sense to be in a local coordinate system.

![image](https://media.devtopia.esri.com/user/591/files/bda811e9-b6ae-4cfc-a29e-b02f225aa30b)

When you finish your config you can click OK to apply the changes to your solution item or Cancel to discard the changes.

<!--![Create a Solution 2](https://devtopia.esri.com/storage/user/897/files/1d744d54-14f2-40b2-8a31-ae1579d71bda)-->
