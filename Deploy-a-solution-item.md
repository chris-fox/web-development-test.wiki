Once you have created your solution item either by using the [Create Solution](https://solutionstest.geocloud.com/create) app or by using the Upload Solution tool from the solution-items repo you can deploy it to ArcGIS Online or ArcGIS Enterprise to verify all the items are created properly and behave as expected.

> When deploying a solution item for testing it is recommended to deploy to a different organization than the organization that owns the original items used to author the solution. This will help you identify any problems related to items still referencing the original items used in authoring the solution.

## Deploy a solution item in ArcGIS Online
1. Join the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group. If you have already joined the group you can skip this step.

   1. Open the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group.

   1. Click Sign-in and sign in with your the credentials of the organization that owns your solution item.

   1. Click **Join this group**.

1. Login into the organization that owns your solution item and browse to its item details page.

1. Click **Share** and select **Everyone (public)**.

1. Click **Edit group sharing** and select the ArcGIS Solutions Online Test group.

1. Click **OK** and then **Save**.
 
1. Open the [Test Deployment](https://solutionstest.geocloud.com/online-test/index.html) app and sign into the organization you want to deploy the solution to.

1. Search for your solution in the gallery and click it to open it.

1. Click **Deploy now**.

   > This will open the My Solutions page and a progressor will display on the card as the solution item is being deployed. When it finishes you should receive a message that the solution was successfully deployed. If it fails, try it again as sometimes instability in ArcGIS Online or the network can result in failures. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution card to open the deployed Solution item details page in your org.

1. Verify all items were created properly and the solution is functioning properly.

## Deploy a solution item in ArcGIS Enterprise

In order to test a solution in ArcGIS Enterprise, you will first need to create an ArcGIS Enterprise version of your solution. You can do this with the [Upload a Solution Item](https://devtopia.esri.com/WebGIS/solution-items/wiki/Upload-a-Solution-Item) workflow and selecting "Format Solution for Enterprise"

If your solution contains an ArcGIS Hub site, this workflow will fail. Instead you will need to submit your solution item and wait for it to built for ArcGIS Enterprise by the automated tools. 

1. In a browser go the [Enterprise Release Maintained Servers](https://rpublicservers.esri.com/RagsQA.php) page.
2. The page displays a table listing all the portals available for Windows and Linux. The LastUpdate column displays the date the machine was updated and the Comments column displays the build of Enterprise.
3. Go to one of the Portals by clicking the link in the Portal column.
   * Depending on the type of Authentication for the Portal, on the Portal home page it may have a link like "Click Here for a list of available premade users and licenses assigned". This can be used to find all the pre-configured usernames and passwords for the Portal.
4. Login into the Portal
5. In a new browser tab go the [Enterprise Certify](https://solutionstest.geocloud.com/enterprise-certify/deploySolution/) application. 

> Use the following settings to deploy the solution item  
> 
> **Credentials in source organization**: The credentials and portal url for the organization which contains the solution item formatted for ArcGIS Enterprise.  
> **Enter a Solution ID**: The Item ID of the solution item formatted for ArcGIS Enterprise.  
> **Credentials in destination organization**: The credentials and portal URL for the ArcGIS Enterprise portal you wish to deploy into.  
> **Use Existing Items**: Enable this if testing a new version of a solution which will reuse content.  
> **Custom Params**: If your solution requires a spatial reference to be set, put a json string in here to provide the spatial reference. 


![deploy ent](https://devtopia.esri.com/storage/user/897/files/6e4fb7a7-9f78-45a9-96ed-092e5a94c653)

    
