When you create a solution item it is a snapshot of those items when the solution is created. Any changes you make to the items after the solution item was created will have no impact on the Solution. If you need to make changes to any items you will need to recreate the solution item to incorporate the changes.

<details>
<summary><h2>Best practices and known issues</h2></summary>
Below are some best practices to do prior to creating your solution item that will save you having to go back to update the items and re-create the solution. 

* Document all of your items and groups. At a minimum provide a summary, description, and tags. 

   > We typically use the same text for the summary and description of an item. Follow the patterns used in other solutions for examples of how to document different item types. The same tags can be applied to all items within the solution. 

* You don't need to update thumbnails. We will handle applying the default thumbnail for the item type when the solution is downloaded to your local repository.

* Validate the editing permissions and field visibility on services and views are limited to the minimum that is necessary. 

   > If a view is being shared and doesn't require update or delete permissions, disable them. If a view is intended to be shared with the public (everyone) and requires editing, enable Public Data Collection. 

* To package any feature services or views in a Solution you must either own the services or be an admin in the org.

* When referencing surveys in other maps or apps, for example a pop-up that opens a survey in the web app, include the portalUrl parameter in the url to the survey. For example: https://survey123.arcgis.com/share/7f109e188d1542548f9836a1fd03e859?portalUrl=https://arcgis4localgov2.maps.arcgis.com. 

   > This will ensure the survey will work properly when deployed to Enterprise as the portalUrl will be swizzled properly.

* Survey123 Forms authored in Survey123 Connect should have their submission url removed prior to packaging in solution. We are unable to swizzle this during deployment and this can create unexpected results for the user if they republish the survey after deployment. You can do this by opening the survey in Survey123 Connect, going to the settings, removing the submission url, saving the spreadsheet and republishing.

* Hosted Notebooks can contain references to old items. Clear all outputs in the notebook before packaging it with the solution. 

* Hosted Notebooks consume credits, ensure you are using the minimum [runtime level](https://doc.arcgis.com/en/arcgis-online/create-maps/specify-the-runtime-of-a-notebook.htm) required for the notebook. 

* Layer references in Pro projects can't be swizzled during deployment. If the service References to feature services delivered with the solution should be removed. Consider leaving them as broken datasources that can be repaired as first step in a task delivered with the project.

* Any items that are downloads, for example Desktop Application Templates, Pro Project Packages, CSV, or Excel items need to be less than 50 MBs in size. This is the maximum allowable size for a resource on an item.

* Map packages created using Field Maps Designer for offline workflows are not supported. 
</details>

## Create solution
1. In a browser login to your organization containing the items you want to package as a solution.

   > Ensure you are the owner of all the items and groups or an admin in the organization. Solution creation can fail if you are not the owner or admin or the item is owned by a different organization.

1. Create a new group in the organization.

1. Name the group the name of your Solution and add the tag ‘deploy.solution’.

1. Share all the items you want to include in the Solution with the group.

   > Previously we have documented that you don't need to include everything, just the apps. However, as a best practice we are now recommending that you share every item with the group included all services and views. Ensure you own all the items or are an admin in the org

1. To include groups in the solution do the following:
   1. Open the details page for the group you wish to package with your solution

   1. Get the Group ID for the group (can be found in the URL)

   1. Navigate to the group you created above

   1. Add a tag to the group. The tag should be structured as follows. "group.GroupID" for example: "group.bcda371c7bbb4b7fb3a7815e8d8e1c42"

   1. Repeat for each group you want to add to the solution

1. Open the [Create Solution](https://solutionstest.geocloud.com/create) app and sign in using the same org credentials.

1. Find the card corresponding to the group you created and click to open it.

1. Click **Create**.

   > This will open the My Templates page and a progressor will display on the card as the solution item is being created. When it finishes you should receive a message that the solution was successfully created. If it fails, ensure all the correct items were shared with the group and you own all the items or are an admin in the organization. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution card to open the Solution item details page in your org.

1. On the item details page verify all the items associated with the Solution appear under the Solution Contents.

## Configure spatial reference parameter
When deploying a solution it is possible to prompt a user to specify the spatial reference they want to apply to feature services created during the deployment. To configure this parameter, complete the following steps:

1. Open the [Create Solution](https://solutionstest.geocloud.com/create) app and sign in to your organization.

1. Click **My Templates**.

1. Click the **Configure **button on your solution card.

   > This will open the configuration dialog where you can enable this parameter, define which services should have this spatial reference applied to, and whether you want to present Web Mercator as the default selected spatial reference when deploying the solution.

1. Toggle on **Enable spatial reference parameter**

1. Toggle on one or more services.

   > Feature services that are enabled will have the user selected spatial reference applied during deployment. Feature services that are not selected will keep the originally defined spatial reference. This is important because some services should not have a custom spatial reference applied, for example Workforce Assignment services and other services may just not make sense to be in a local coordinate system.

1. Optionally, enable the default spatial reference of Web Mercator 3857.

   >  When enabled when the parameter is loaded it will default to Web Mercator 3857 and a user can just click deploy without selecting a spatial reference in the UI.

1. Click **OK** to apply the changes.