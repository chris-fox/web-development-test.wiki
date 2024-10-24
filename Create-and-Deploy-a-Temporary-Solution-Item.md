To begin a Solution Item update, you will need to create and deploy the solution as a temporary Solution Item. This is done to ensure that any changes that have been made to the info products in the repository are captured when you begin editing. This will also allow you to build a new solution item should you need to reuse existing layers. 

## Before you create the temporary item you should
* Ensure the account in which you wish to use to build or edit this solution does not contain any of the unique info products (shared layers, apps, maps, etc. are ok)
* Ensure you have the most recent version of this repository on your machine ("master"). Follow [Connect to this Repository](https://devtopia.esri.com/WebGIS/solution-items/wiki/Connect-to-the-repository) if you do not have this saved locally. 

## Create Temporary Solution Item
1. Open ArcGIS Pro and make a folder connection to the solution-items repo 
2. Expand the Src folder and the SolutionItemTools.pyt
3. Open the Upload Solution Item Tool
4. Use the following settings to upload the temporary item

     >**Upload Type**: Create New  
     >**Source Folder**: The path to the solution folder on disk that is being uploaded. These folders are found in the 'solutions' folder in the solution-items repo.  
     >**Solution Item Title**: The name of the solution item to be created in the org. This should be an easy to search name as you will want to find it in your content in the next step.  
     >**Insert Original ID Tags**: True

5. After the item has been created, locate it in your contents.
6. Share this item with the [ArcGIS Solutions Online Test](https://www.arcgis.com/home/group.html?id=478e18c821f547978fb401105af4fad1) group
7. Using the ArcGIS Online [Test Deployment](https://solutionstest.geocloud.com/online-test/index.html) app, deploy the solution item. 

     >Tip: Delete the temporary solution item created in Step 4 after deploying to avoid confusion

## Make updates
Use the content you just deployed as the starting place for your solution item edits or solution with shared content. Because this item was generated with the Original ID tags, the Download/Upload tools will recognize this as the original content used to create the solution. If the original items still exist make sure they are not accidentally included in your updates. 