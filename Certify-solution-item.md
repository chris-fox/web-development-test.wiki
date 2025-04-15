After your solution file changes have been merged into the repository and the build is run you can certify your solution is ready for release by following the steps below for the different environments described below. Depending on where we are in the release cycle the build may come from the master branch or a specific release branch. Most of the time we build from the master branch and we typically only switch to a release branch as we get closer to the release. We will post any changes to the release build branch to Teams when they are made. 

Solutions are built for our certification environments in two ways:

### Automatically
When files associated with a solution are modified and merged into the next release branch via a PR the solution item is automatically built to the certification environment. We are using github actions to automate this build and it typically finishes within a few minutes of the PR being merged. 

You can see the status of this automatic build in repository via the [Build To Online Certify and Enterprise](https://devtopia.esri.com/WebGIS/solution-items/actions/workflows/build_solution_changes.yml) workflow under the Actions tab. In the list find your PR and when a green check mark is displayed next to your PR the solution item has been successfully built and is ready to certify.

### Scheduled
There are some changes that will not trigger an automatic build, such as adding a new solution to the manifest. These changes will be included when the next scheduled build runs which are scheduled daily at the following times:

* Online: 12:00 to 12:30 AM Pacific / 3:00 - 3:30 AM Eastern
* Enterprise: 12:45 to 1:15 AM Pacific / 3:45 - 4:15 AM Eastern

You can see the status of these scheduled builds in Teams via the [Automated Testing Channel](https://teams.microsoft.com/l/channel/19%3Ae1c3396b44004fbaba535d39bdce3c61%40thread.skype/Automated%20Testing?groupId=58150bd2-f004-4c79-91a5-cdb4733a7a12&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d). Look for a post called 'Solution Item Daily Builds - Online' or 'Solution Item Daily Builds - Enterprise'. If there were any failures it will list the names of the solutions that failed in the post.

## ArcGIS Online
To certify your solutions for the next ArcGIS Online release complete the following steps:

1. Open the [Certify Deployment](https://solutionstest.geocloud.com/online-certify/index.html) app and sign into the organization you want to deploy the solution to.

1. Search for your solution in the gallery and click it to open it.

1. Click **Deploy now**.

   > This will open the My Solutions page and a progressor will display on the card as the solution item is being deployed. When it finishes you should receive a message that the solution was successfully deployed. If it fails, try it again as sometimes instability in ArcGIS Online or the network can result in failures. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution card to open the deployed Solution item details page in your org.

1. Verify all items were created properly and the solution is functioning properly.

## ArcGIS Enterprise
To certify your solutions for the next version of ArcGIS Enterprise complete the following steps:

1. In a browser go the [Enterprise Release Maintained Servers](https://rpublicservers.esri.com/) page.

1. Click **Actively Updated** > **Large VM Based Environments** for environments with the latest version of Enterprise.

1. The page displays a table listing all the portals available for Windows and Linux.

   > The Last Updated column displays the date the machine was updated, the Build column displays the build of Enterprise, and the Authentication column displays the type of Authentication supported.

1. Go to one of the Portals by clicking the link in the Portal column.
   
   > Depending on the type of Authentication for the Portal, on the Portal home page it may have a link like "Click Here for a list of available pre-made users". This can be used to find all the pre-configured usernames and passwords for the Portal.

1. Log into the Portal

1. Click the app launcher next to sign-in in the upper-right corner of the page and click Solutions to open the ArcGIS Solutions app.

1. Search for your solution in the gallery and click it to open it.

1. Click **Deploy now**.

   > This will open the My Solutions page and a progressor will display on the card as the solution item is being deployed. When it finishes you should receive a message that the solution was successfully deployed. If it fails, try it again as sometimes instability in ArcGIS Online or the network can result in failures. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution card to open the deployed Solution item details page in your org.

1. Verify all items were created properly and the solution is functioning properly.