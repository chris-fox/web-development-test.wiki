It is possible to make simple changes to the definition of individual items within a solution item by editing the corresponding file in the solution-items repo. For example, if you want to edit the description on a specific webmap, you can browse to the corresponding webmap folder under the `C:\git\solution-items\templates\Web Map` folder and edit the item.json file. 

Inside this json file will be a description property that corresponds to the description property on the item. By editing this property and saving this file you can change the description that will be applied when the solution is deployed. Refer to the [Understanding this repository](../wiki/Understanding-this-repository) topic to learn how to find the files for the items in your solution.

While it can be quick to fix issues by editing local files it is also possible to break functionality or items as well. It is always a best practice to follow the steps in [Upload solution item](../wiki/Upload-solution-item) and [Deploy solution item](../wiki/Deploy-solution-item) to test out any changes you make to a solution.

Some local edits are required when authoring a new solution or a new version of an existing solution. Three subtopics, [Edit the manifest](#edit-the-manifest), [Edit related solutions](#Edit-related-solutions) and [Edit gallery images](#Edit-gallery-images) need to be completed for any new solution and many times when adding a new version of an existing solution. Please be sure to go through each of these sections when authoring a new solution or a new version of an existing solution.

## Create a local branch
If you are making local edits to one or more solutions that has already been checked into the repo you will need to first create a local branch to edit against. You can skip these steps if you have already created a branch prior to [downloading a solution item]((../wiki/Deploy-solution-item)).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.

## Edit local files

### JSON files
1. Browse browse to the file under `C:\git\solution-items\` that you want to edit and open it in Notepad++.

1. Make the desired edits in the file.

1. Click **Save**.

### ZIP or Image files
1. Browse browse to the file under `C:\git\solution-items\` that you want to replace.

1. Copy and paste the new file into the folder.

   * If it has the same name click **Replace the file in the destination** to overwrite the original file.

   * If the file has a different name, copy the file name of the original file and delete the original file. Rename the new file to the same name as the original file

## Edit the manifest
The manifest file in the repository is used to define the solutions that should build for ArcGIS Online or ArcGIS Enterprise. If you are adding a new solution, removing a solution, or want to add an existing solution to the ArcGIS Online or ArcGIS Enterprise release you will need to edit the manifest.json file.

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

To define the related solutions for your solution compete the following steps:
> The related solutions you define in your solution item should match the related solutions defined in your solution product brief. 

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the `C:\git\solution-items` folder and click **OK**. 

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Define Related Solutions** tool.

1. In the **Solution Folder** parameter browse to **Folders** > **solution-items** > **src** and select the folder for your solution. Click **OK** to add the folder.

1. From the **Related Solution Items** parameter, choose one or more solutions that should be related to the solution.

   > Solutions will display in the order they are added to this parameter in the **You may also like** section of the Solutions app. 

1. Click **Run**.

## Edit gallery images
1. Follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide to generate your gallery images.
   > Ensure your the resolution of your exported images is 720 x 405.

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