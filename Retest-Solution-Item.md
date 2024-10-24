After modifying and uploading two copies of your solution item, it is best practice to verify everything still works and that breaking changes were not accidentally introduced. Use the following workflows to test your solution in ArcGIS Online and (if applicable) ArcGIS Enterprise.  

## ArcGIS Online

1. If your user that owns the Solution Item previously created is not a member of the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group, browse to the group and click Join this group. This will prompt you to sign in. After you sign in with your credentials, click Join this group again to join.
2. Login into the organization with your solution item and share the item with everyone and the ArcGIS Solutions Online Test group.
3. In a browser open the [Test Deployment](https://solutionstest.geocloud.com/online-test/index.html) app and sign into the organization you wish to deploy the solution to. To prevent confusion, use a different organization than the source solution item resides. 
4. Click your solution in the gallery and click Get Now to deploy it.
5. This will take you to My Solutions and you will see the progressor spin as the solution is being deployed. When it finishes hover over the card and click open to view the deployed solution in your organization.
6. Validate the Solution Contents section of the item details and verify all items were created properly and the solution is functioning properly.
7. If you find errors in the resulting items, verify that the errors didn't exist in the original items. If they do exist in the original items, resolve in those items and repeat the workflows to re-author the Solution and test the results. If the errors didn't exist in the original items and were introduced at some point when the Solution was created or deployed work with [Andy Shoemaker and Chris Fox](mailto:ashoemaker@esri.com;chris_fox@esri.com) to debug the issue.

## ArcGIS Enterprise

1. In a browser open the [Test Deployment](https://solutionstest.geocloud.com/solution.js/demos/deploySolution/dist/) app
2. Provide the credentials for the organization in which your Solution Item currently resides
3. Enter the Solution item's Item ID
4. Provide the credentials for the Enterprise Portal to which you want to deploy the solution. 
5. Deploy the Solution
6. Validate the Solution Contents section of the item details and verify all items were created properly and the solution is functioning properly.
7. If you find errors in the resulting items, verify that the errors didn't exist in the original items. If they do exist in the original items, resolve in those items and repeat the workflows to re-author the Solution and test the results. If the errors didn't exist in the original items and were introduced at some point when the Solution was created or deployed work with [Andy Shoemaker and Chris Fox](mailto:ashoemaker@esri.com;chris_fox@esri.com) to debug the issue.