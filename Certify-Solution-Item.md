
The Solutions defined in the [WebGIS/solutions-items](https://devtopia.esri.com/WebGIS/solution-items) repo are built twice a day for ArcGIS Online (12am and 12pm pacific) and once a day for ArcGIS Enterprise (4am pacific). After your Solution has been merged into the repo and the build is run you can certify your solution is ready for release by following the steps below for the different environments.

### ArcGIS Online
1. In a browser open the [Certify Deployment](https://solutionstest.geocloud.com/online-certify/) app and sign into the organization you wish to deploy the solution to.
1. Click your solution in the gallery and click Get Now to deploy it.
1. This will take you to My Solutions and you will see the progressor spin as the solution is being deployed. When it finishes hover over the card and click open to view the deployed solution in your organization.
1. Validate the Solution Contents section of the item details and verify all items were created properly and the solution is functioning properly.
1. If you find errors in the resulting items, verify that the errors didn't exist in the original items. If they do exist in the original items, resolve the issues in those items and repeat the steps in to Create Solution and Test Solution section and re-author the Solution and test the results. If the errors didn't exist in the original items and were introduced at some point when the Solution was created or deployed work with [Andy Shoemaker and Chris Fox](mailto:ashoemaker@esri.com;chris_fox@esri.com) to debug the issue.

**Note:** If you need to verify something that exists in the gallery only view of the app. Use the following URL: [Certify App Gallery View](https://solutionstest.geocloud.com/online-certify/index.html?gallery=true&sortField=relevance&sortOrder=desc#home)

### ArcGIS Enterprise
The Enterprise setup for ArcGIS Solutions is built twice a day and can be found at the shares below:
* Windows: \\archive2\10NonDevSetups\Apps\Solutions 
* Linux: \\archive2\10NonDevSetups_Unix\Apps\Solutions

The setup can be installed on your own instance of Enterprise or you can leverage the Release team portals which also install our latest daily setup when the machine is updated. To test using the Release team portals:
1. In a browser go the [https://rpublicservers.esri.com/RagsQA.php](https://rpublicservers.esri.com/RagsQA.php).
1. The page displays a table listing all the portals available for Windows and Linux. The LastUpdate column displays the date the machine was updated and the Comments column displays the build of Enterprise.
1. Go to one of the Portals by clicking the link in the Portal column.
   * Depending on the type of Authentication for the Portal, on the Portal home page it may have a link like "Click Here for a list of available premade users and licenses assigned". This can be used to find all the pre-configured usernames and passwords for the Portal.
   * The Portal home page will also list the build of the Solutions App that is installed, "Solutions for Enterprise build = 10.9.224"
1. Login into the Portal and from the app launcher click Solutions to open the ArcGIS Solutions app.
1. Click your solution in the gallery and click Get Now to deploy it.
1. This will take you to My Solutions and you will see the progressor spin as the solution is being deployed. When it finishes hover over the card and click open to view the deployed solution in the portal.
1. Validate the Solution Contents section of the item details and verify all items were created properly and the solution is functioning properly.
1.  If you find errors in the resulting items, verify that the errors didn't exist in the original items. If they do exist in the original items, resolve the issues in those items and repeat the steps in to Create Solution and Test Solution section and re-author the Solution and test the results. If the errors didn't exist in the original items and were introduced at some point when the Solution was created or deployed work with [Andy Shoemaker and Chris Fox](mailto:ashoemaker@esri.com;chris_fox@esri.com) to debug the issue.
