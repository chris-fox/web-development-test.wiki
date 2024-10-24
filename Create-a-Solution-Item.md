Prior to creating your solution item all of your items should be dev complete and reflect what you would like to deliver to customers. When you create a Solution it is a snapshot of those items when the Solution was created. Any changes you make to the items after the Solution item was created they will have no impact on the Solution. So if you need to make changes to any items you will need to recreate the Solution to incorporate the changes.

## Before you create your solution you should
* Load real data into your layers and validate everything works properly, pop-ups display the correct content, apps function properly. 
* Ensure all items and groups have a summary, description, and tags.
* Apply the correct [item type thumbnail](https://teams.microsoft.com/_#/files/ArcGIS%20Solutions%20App%20-%20New%20doc%20site?threadId=19%3Ad304771358924d83a5915828ff43c1c7%40thread.skype&ctx=channel&context=Item%2520Type%2520Thumbnails&rootfolder=%252Fsites%252FSolutionsDivision%252FShared%2520Documents%252FArcGIS%2520Solutions%2520App%2520-%2520New%2520doc%2520site%252FThumbnail%2520Images%252FItem%2520Type%2520Thumbnails) to each item. The exception is for items whose thumbnail is displayed in the UI of an app. For example Crowdsource Reporter/Manager or Hub Sites. In this case you should use an appropriate thumbnail for the app it is displayed in.
* Validate the editing permissions on Services and Views are limited to the minimum that is necessary. If a view is being shared and doesn't require update or delete permissions, disable them. If a view is intended to be shared with the public (everyone) and requires editing, enable Public Data Collection. 

## Known limitations and best practices
* To package any feature services or views in a Solution you must either own the services or be an admin in the org.
* When referencing surveys in other maps or apps, for example a pop-up that opens a survey in the web app. Always include the portalUrl parameter in the url to the survey. For example: https://survey123.arcgis.com/share/7f109e188d1542548f9836a1fd03e859?portalUrl=https://arcgis4localgov2.maps.arcgis.com. This will ensure the survey will work properly when deployed to Enterprise as the portalUrl will be swizzled properly.
* Survey123 Forms authored in Survey123 Connect should have their submission url removed prior to packaging in solution. We are unable to swizzle this during deployment and this can create unexpected results for the user if they republish the survey after deployment. You can do this by opening the survey in Survey123 Connect, going to the settings, removing the submission url, saving the spreadsheet and republishing.
* Hosted Notebooks can contain references to old items. To avoid issues: clear output and restart kernel before saving and re-creating. 
* Hosted Notebooks consume credits, ensure you are using the [runtime level](https://doc.arcgis.com/en/arcgis-online/create-maps/specify-the-runtime-of-a-notebook.htm) (Advanced or Standard). 
* Delete the [draft from Hub sites](https://doc.arcgis.com/en/hub/sites/publish-a-site-or-page.htm#:~:text=your%20draft%20version.-,Delete%20changes,of%20the%20site%20or%20page.) prior to creating the solution item.
* Layer references in Pro projects can't be swizzled during deployment. References to feature services delivered with the solution should be removed. Consider leaving them as broken datasources that can be repaired as first step in a task delivered with the project.
* The ArcGIS Pro Projects should have a small file size footprint. Reduce size by limiting sample data and attached files.
* Map packages created using Field Maps Designer for offline workflows are not supported at this time. 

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
