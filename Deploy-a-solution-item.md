Once you have created your solution item either by using the [Create Solution](https://solutionstest.geocloud.com/create) app or by using the Upload Solution tool from the solution-items repo you can deploy it to ArcGIS Online or ArcGIS Enterprise to verify all the items are created properly and behave as expected.

> When deploying a solution item for testing it is recommended to deploy to a different organization than the organization that owns the original items used to author the solution. If you use the same organization it is possible that items you deploy look they are behaving correctly, when in reality they are still pointing to the original items used to deploy to the solution. When deploying to a different organization these resources are more likely to show as broken if this is the case.

## Deploy a solution item in ArcGIS Online
1. Login into the organization with your solution item and share the item with everyone and the ArcGIS Solutions Online Test group.

If your user that owns the Solution Item previously created is not a member of the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group, browse to the group and click Join this group. This will prompt you to sign in. After you sign in with your credentials, click Join this group again to join.

1. Login into the organization with your solution item and share the item with everyone and the ArcGIS Solutions Online Test group.
 
1. In a browser open the [Test Deployment](https://solutionstest.geocloud.com/online-test/index.html) app and sign into the organization you wish to deploy the solution to. To prevent confusion, use a different organization than the source solution item resides. 

1. Click your solution in the gallery and click Get Now to deploy it.

1. This will take you to My Solutions and you will see the progressor spin as the solution is being deployed. When it finishes hover over the card and click open to view the deployed solution in your organization.

1. Validate the Solution Contents section of the item details and verify all items were created properly and the solution is functioning properly.

1. If you find errors in the resulting items, verify that the errors didn't exist in the original items. If they do exist in the original items, resolve in those items and repeat the workflows to re-author the Solution and test the results. If the errors didn't exist in the original items and were introduced at some point when the Solution was created or deployed work with [Andy Shoemaker and Chris Fox](mailto:ashoemaker@esri.com;chris_fox@esri.com) to debug the issue.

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

    
