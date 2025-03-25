When you create a solution item it is a snapshot of those items when the solution is created. Any changes you make to the items after the solution item was created will have no impact on the Solution. If you need to make changes to any items you will need to recreate the solution item to incorporate the changes. Before creating your solution item review our [best practices and known issues](../wiki/Best-practices-and-known-issues) page.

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