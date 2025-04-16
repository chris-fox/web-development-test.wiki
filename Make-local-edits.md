It is possible to make simple changes to the definition of individual items within a solution item by editing the corresponding file in the solution-items repo. For example, if you want to edit the description on a specific webmap, you can browse to the corresponding webmap folder under the `C:\git\solution-items\templates\Web Map` folder and edit the item.json file. 

Inside this json file will be a description property that corresponds to the description property on the item. By editing this property and saving this file you can change the description that will be applied when the solution is deployed. Refer to the [Understanding this repository](../wiki/Understanding-this-repository) topic to learn how to find the files for the items in your solution.

While it can be quick to fix issues by editing local files it is also possible to break functionality or items as well. It is always a best practice to follow the steps in [Upload solution item](../wiki/Upload-solution-item) and [Deploy solution item](../wiki/Deploy-solution-item) to test out any changes you make to a solution.

Some local edits are required when authoring a new solution or a new version of an existing solution. Four subtopics, [Edit the manifest](#edit-the-manifest), [Edit related solutions](#Edit-related-solutions), [Edit gallery images](#Edit-gallery-images), and [Batch update templates properties](#Batch-update-templates-properties) need to be completed for any new solution and many times when adding a new version of an existing solution. Please be sure to go through each of these sections when creating a new solution or a new version of an existing solution. 

Jump to topics on this page
* [Create a local branch](#Create-a-local-branch)
* [Edit local files](#Edit-local-files)
* [Edit solution item details](#Edit-solution-item-details)
* [Edit the manifest](#Edit-the-manifest)
* [Edit related solutions](#Edit-related-solutions)
* [Edit gallery images](#Edit-gallery-images)
* [Batch update templates properties](#Batch-update-templates-properties)
* [Require Hub Premium](#Require-Hub-Premium)
* [Review local changes](#Review-local-changes)

## Create a local branch
If you are making local edits to one or more solutions that has already been checked into the repo you will need to first create a local branch to edit against. You can skip these steps if you have already created a branch prior to [downloading a solution item](../wiki/Download-solution-item) or [updating the released templates](../wiki/Update-released-templates).

1. Click **Fetch origin** to see if there are any changes. Click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

## Edit local files

### JSON files
1. Browse to the file under `C:\git\solution-items\` that you want to edit and open it in Notepad++.

1. Make the desired edits in the file.

1. Click **Save**.

### ZIP or Image files
1. Browse to the file under `C:\git\solution-items\` that you want to replace.

1. Copy and paste the new file into the folder.

   * If it has the same name click **Replace the file in the destination** to overwrite the original file.

   * If the file has a different name, copy the file name of the original file and delete the original file. Rename the new file to the same name as the original file.

## Edit solution item details
The solution item.json has some key properties that are used by the Solutions app and must be included with each solution item, such as the description, tags, categories, help URL or version. In some cases, it may be easier to edit these properties directly in the item.json file of a solution. Refer to the [Solution (Template) item JSON](../wiki/Solution-item-definition#solution-template-item-json) topic to view an example JSON file and the definitions of the key properties.

1. Browse to the `C:\git\solution-items\solutions` folder and open the folder corresponding to your solution.

1. Open the item.json file in Notepad++.

1. Make the desired edits in the file.

1. Click **Save**.

## Edit the manifest
The manifest file in the repository is used to define the solutions that should be built for ArcGIS Online or ArcGIS Enterprise. If you are adding a new solution, removing a solution, or want to add an existing solution to the ArcGIS Online or ArcGIS Enterprise release you will need to edit the manifest.json file.

1. Open the manifest.json file in in the `C:\git\solution-items` folder in Notepad++.

   > The manifest.json has two properties **ArcGIS Online** and **ArcGIS Enterprise**. Each property is an array of solutions that should be built for that release. The order of the solutions doesn't matter for the build but we try to keep it in alphabetical order to make it easier to find solutions in the list.

1. To add a new or existing solution to a release, add an entry in the manifest for your solution. For example, to add a solution named "My Fun Solution" to the ArcGIS Online release, find the ArcGIS Online property and scroll down to the M solutions and add a new row for your solution:

   ``` json
    "Mosquito Treatments",
    "Mowing Operations",
    "My Fun Solution",
    "My Neighborhood Services",
    "My Trash Services",
   ```
1. To remove a solution from a release, find the entry for your solution under the specific release property, ArcGIS Online or ArcGIS Enterprise, and delete it.

1. Click **Save**.
 
## Edit related solutions
Related solutions help customers discover other solutions they may be interested in deploying. Related solutions can be defined for any new or existing solution items. If a solution has related solutions, they will be shown to users in two locations:

* When viewing the solution under the **You may also like** section.

* When the user is logged and has deployed at least one solution, the **Suggested for you** filter option is available. When enabled it will filter the gallery to show solutions related to the user's deployed solutions.

To define the related solutions for your solution complete the following steps:
> The related solutions you define in your solution item should match the related solutions defined in your solution product brief. 

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the `C:\git\solution-items` folder and click **OK**. 

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Define Related Solutions** tool.

1. In the **Solution* parameter select the solution that you want to edit the related solutions.

1. From the **Related Solution Items** parameter, choose one or more solutions that should be related to the solution.

   > Solutions will display in the order they are added to this parameter in the **You may also like** section of the Solutions app. 

1. Click **Run**.

## Edit gallery images
1. Follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide to generate your gallery images.
   > Ensure that the resolution of your exported images is 720 x 405.

1. Copy and paste the images to the resource folder for the solution item for example: `C:\git\solution-items\solutions\3D Basemaps\resources`. If there is not already a resources folder you can create one.

1. Open the item.json file in the same solutions folder, for example `C:git\solution-items\solutions\3D Basemaps` in Notepad++. 

1. Locate the the properties property and add the following property

   ``` json
    "preview": [],
   ```

1. For each gallery image, add the section of code below to the new property. Be sure to advance the slide number for each image and provide alt text.    
   > Ensure extension case matches the extension case of the file in the resources folder (.JPG vs .jpg). If it doesn't match the gallery image won't load in the solutions app.

   ``` json
    {
        "name": "Slide1.JPG",
        "format": "image",
        "alt": "Image"
    }
   ```

   The final properties section should look similar to the sample below. 

   ``` json
    "properties": {
        "schemaVersion": 3,
        "learnMoreUrl": "[[https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-3d-buildings.htm||https://doc.arcgis.com/en/arcgis-solutions/11.4/reference/introduction-to-3d-buildings.htm]]",
        "preview": [
            {
                "name": "Slide1.JPG",
                "format": "image",
                "alt": "3D Buildings"
            },
            {
                "name": "Slide2.JPG",
                "format": "image",
                "alt": "3D Buildings"
            }
        ]
    }
   ```

1. Click **Save**.

## Batch update templates properties
Each item and group included in a solution should have at least a snippet, description, and tags defined. These properties can easily be reviewed and edited in bulk using Excel. This is helpful for ensuring consistency across the items in a solution and to make quick changes in bulk across all the items and groups in a solution.

> We typically use the same text for the summary and description of an item. Follow the patterns used in other solutions for an example of how to document different item types. The same tags can be applied to all items within the solution. 

### Export template properties to Excel
You can use the Export Templates to Excel tool to export the tags, snippet, and description properties from the items and groups included with a solution to Excel.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Dev** toolset and double-click the **Export Templates to Excel** tool.

1. In the **Solution** parameter select the solution that you want to export the item properties.

1. In the **Output Folder** parameter browse to a folder on your machine to save the Excel file.

1. Click **Run**.

   > When finished the excel file will be in the Output Folder you specified with the same name as the solution.

1. Open the XLSX file. Each row in the worksheet corresponds to an item or group included with the solution identifying each using the **Type** and **Title** columns. 

1. Review and edit the **Tags**, **Snippet**, or **Description** columns. Unique tags need to be separated by commas.

1. Optionally, change the **Thumbnail** from Keep Existing to Use Default. This will change the item template to use the default thumbnail for the item type.

1. Save the XLSX.

### Batch update template properties from Excel
You can use the Batch Update Templates From Excel tool to apply the item properties defined in the Excel file to the items and groups associated with a solution.

1. Open ArcGIS Pro and in a project connect to the `C:\git\solution-items` folder.

1. Expand the “src” folder.

1. Expand the **SolutionItemTools** toolbox > **Dev** toolset and double-click the **Batch Update Templates From Excel**.

1. In the **Solution** parameter select the solution that you want to apply the item properties.

1. In the **Template Properties Excel Table** parameter browse to the .XLSX file containing the modified item properties.

1. Click **Run**.

## Require Hub Premium
Some solutions require ArcGIS Hub Premium be enabled and licensed in the user's organization for the solution to function properly. It is possible to define this in the solution so that users without Hub Premium enabled can not deploy the solution without ArcGIS Hub Premium activated in their organization. To require ArcGIS Hub Premium you need to add a typeKeyword in the solution item.json file.

1. Browse to the `C:\git\solution-items\solutions` folder and open the folder corresponding to your solution.

1. Open the item.json file in Notepad++.

1. In the typeKeywords property add the keyword `HubPremium`. For example:

   ```json
    "typeKeywords": [
        "ArcGIS Solution",
        "Solution",
        "solutionid-9r9knqiakxrvw9qc7jzkju4b088byhgj",
        "solutionversion-4.0",
        "Template",
        "HubPremium"
    ]
   ```

1. Click **Save**.

## Review local changes
You can use GitHub Desktop to review changes to local files and compare the changes that were made. This is helpful to understand specifically what changes were made and if the correct changes were made. You also have the ability to discard changes that were not intended to be made. To review local changes complete the following steps:

1. Open GitHub Desktop and from the **Current Branch** dropdown ensure your local branch your created previously is selected.

1. From the **Changes** tab you can see the new, deleted and modified files.
   > New files show with a green square with plus, modified files show with a yellow square with a dot, and deleted files show with a red square with a dash.

1. Select a modified file to preview the changes. In the preview red lines show lines that were removed and green lines show lines that were added.

1. To discard the changes to one or more files use ctrl+click or shift+click to select the files and then right-click and select **Discard changes** or **Discard X selected changes**.

1. To discard specific edits within a file, select the file to preview the changes. Hover over the left-most column for the highlighted changes, right-click and select **Discard modified lines**.