As part of the development process you may need to make changes to a solution that has already been downloaded to solution-items repo. To make these updates you need to first [upload the solution](../wiki/Upload-solution-item) with the Insert Original ID Tags parameter enabled and then [deploy the solution](../wiki/Deploy-solution-item). This will give you brand new items that you can use then modify to make your changes. Once you make all the desired changes you can use the [Recreate a Solution](https://solutionstest.geocloud.com/solution.js/demos/recreateSolution/dist/) demo app to repackage the deployed solution items as a new template solution item. You can then [download the solution item](../wiki/Download-solution-item) to bring the changes down to the solution-items repo.



## Recreate solution
1. In a browser login to your organization containing the deployed solution you want to package as a new template solution item.

   > Ensure you are the owner of all the items and groups or an admin in the organization. Solution recreation can fail if you are not the owner or admin or the item is owned by a different organization.

1. Copy the item ID of the deployed solution item.

1. Go the [Recreate a Solution](https://solutionstest.geocloud.com/solution.js/demos/recreateSolution/dist/) demo app. 

1. In the **Enter Item ID from a deployed solution** parameter paste the ID of the deployed solution item you copied above.

1. Optionally enable the **Embed groups in solution?** parameter if you want to include groups as part of the solution. Provide the IDs of the groups separated by a comma.

1. In the **Credentials in organization** parameter provide the username, password and portal for the organization that owns your group and items you want to package as solution.

1. Click **Create Solution**.

   > A progressor will display as the solution is being created. When it finishes you should see a link to a new solution item in your organization. If it fails, you will see an error, ensure all the correct items were shared with the group and you own all the items or are an admin in the organization. If it is still failing log a new [Troubleshooting Assistance](https://devtopia.esri.com/WebGIS/solutions-development-support/issues/new/choose) issue in the solutions-development-support repo.

1. Click the solution item ID link to open the solution item details page in your org.

1. On the item details page verify all the items associated with the solution appear under the Solution Contents section.