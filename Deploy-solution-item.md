Once you have created your solution item either by using the [Create Solution](https://solutionstest.geocloud.com/create) app or by using the Upload Solution tool from the solution-items repo you can deploy it to ArcGIS Online or ArcGIS Enterprise to verify all the items are created properly and behave as expected.

> When deploying a solution item for testing it is recommended to deploy to a different organization than the organization that owns the original items used to author the solution. This will help you identify any problems related to items still referencing the original items used in authoring the solution.

## Deploy a solution item in ArcGIS Online
1. Join the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group. If you have already joined the group you can skip this step.

   1. Open the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group.

   1. Click Sign-in and sign in with your the credentials of the organization that owns your solution item.

   1. Click **Join this group**.

1. Log into the organization that owns your solution item and browse to its item details page.

1. Click **Share** and select **Everyone (public)**.

1. Click **Edit group sharing** and select the ArcGIS Solutions Online Test group.

1. Click **OK** and then **Save**.
 
1. Open the [Test Deployment](https://solutionstest.geocloud.com/online-test/index.html) app and sign into the organization you want to deploy the solution to.

1. Search for your solution in the gallery and click it to open.

1. Click **Deploy now**.

   > This will open the My Solutions page and a progressor will display on the card as the solution item is being deployed. When it finishes you should receive a message that the solution was successfully deployed. If it fails, try it again as sometimes instabilities in ArcGIS Online or the network can result in failures. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution card to open the deployed Solution item details page in your org.

1. Verify all items were created properly and the solution is functioning as expected.

## Deploy a solution item in ArcGIS Enterprise
Solutions authored in ArcGIS Online can have feature services with mixed case fields and different editor tracking and shape length and area fields. These services will fail when deployed to Enterprise. To handle this we have logic in our Download Solution tool to find these field references and swap them out with a variable. We will then replace these variables when creating a new solution item using the Upload Solution tool. This allows you to create an Enterprise compatible version of your solution. 

You can create an Enterprise compatible version of the solution by following the [Upload a Solution Item](https://devtopia.esri.com/WebGIS/solution-items/wiki/Upload-a-Solution-Item) workflow and enabling the **Format Solution for Enterprise** parameter.

### Find an Enterprise environment for testing

1. In a browser go the [Enterprise Release Maintained Servers](https://rpublicservers.esri.com/) page.

1. Click **Actively Updated** > **Large VM Based Environments** for environments with the latest version of Enterprise or **Previous Versions** > _Version Number_ for a previous version of Enterprise.

1. The page displays a table listing all the portals available for Windows and Linux.

   > The Last Updated column displays the date the machine was updated, the Build column displays the build of Enterprise, and the Authentication column displays the type of authentication supported. To deploy a solution to Enterprise using the the [Deploy a Solution](https://solutionstest.geocloud.com/solution.js/demos/deploySolution/dist/) demo app the portal will need to support Built-In authentication. Select an environment with Built-In authentication.

1. Go to one of the Portals by clicking the link in the Portal column.
   
   > Depending on the type of authentication for the Portal, on the Portal home page it may have a link like "Click Here for a list of available pre-made users". This can be used to find all the pre-configured usernames and passwords for the Portal.

1. Log into the Portal

### Deploy a solution item

1. Go the [Deploy a Solution](https://solutionstest.geocloud.com/solution.js/demos/deploySolution/dist/) demo app. 

1. In the **Credentials in source organization** parameter provide the username, password and portal for the organization that owns your solution item. You can leave the portal property blank for ArcGIS Online.

1. In the **Enter a Solution ID** parameter paste the item ID of your solution item.

1. In the **Credentials in destination organization** parameter provide the username, password and portal for the Enterprise portal that you want to deploy the solution to.

1. Optionally enable the **Use Existing Items** parameter if you want to test the behavior for reusing already deployed shared items. Most of the time you will leave this option disabled.

1. Click **Deploy Solution(s)**.