Some local edits are required when authoring a new solution or a new version of an existing solution. Three subtopics, [Edit the manifest](#edit-the-manifest), [Add related solutions](#Add-related-solutions) and [Add gallery images](#Add-gallery-images) need to be completed for any new solution and many times when adding a new version of an existing solution. Please be sure to go through each of these sections when authoring a new solution or a new version of an existing solution.


During deployment variables in the JSON are replaced to reference new items created during deployment or properties on the new organization. In some cases you may need to add the variables manually to the solution item definition.  This will become apparent while testing your solution item because content will point to the original items or organization used for creation. 

Local edits will also be required to upload and insert gallery images for solution items. Please follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide for instructions on how to use the [Gallery Slides Template](https://esriis.sharepoint.com/:p:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Solution%20Development%20Resources/Image%20Resources/Gallery%20Slides%20template.pptx?d=wc9b357b8f48f4420a883c91e8ddfefd2&csf=1&web=1&e=Bjeeez) to generate gallery images. 

If changes are not needed or gallery images are already present skip forward to [Checking in](https://devtopia.esri.com/WebGIS/solution-items/wiki/Check-in-Solution-Item) your Solution Item. 

## Create a local branch
If you are making local edits to an a solution that has already been checked into the repo you will need to first create a local branch to edit against. This branch can be used 

1. Open GitHub Desktop and from the **Current Branch** dropdown select the branch for the current release you are working on. In most cases this will be master, but in some cases in the release cycle this may be a specific release branch (ex. release/agol-2024-06).

1. Click **Fetch origin** to see if there are any changes if there are changes click **Pull origin** to pull the latest changes from the remote repository.

1. Click **Branch** > **New branch...** to create a new local branch.

1. Name the branch following the pattern of _yourname_/_solution-name-or-feature-name_. For example fox/citizen-problem-reporter-3.0. Spaces in the name will be replaced with dashes.

1. Click **Create branch**. You will now make changes against this branch in your local repository.


## Local Editing -- Adding variables
1. Open your desktop Git Client 
2. Change your branch to match your personal branch Ex: andy/Emergency-Debris-Management
3. Using the [Understanding the Repository](https://devtopia.esri.com/WebGIS/solution-items/wiki/Understanding-the-Repository) reference page as a guide, locate the folder for the individual item you wish to update
4. Using the text editor of your choice, edit the **data.json** file found in the folder.

> Some common variables used in solution items you may need to add
> 
> * {{portalBaseUrl}} - Will be replaced with target organization's URL.
> * {{XXX.itemId}} - Will be replaced with the new Item ID of the of the referenced item.
> * {{XXX.url}} - Will be replaced with the new URL of the of the referenced item. 
> * {{XXX.layer0.url}} - Will be replaced with the new URL of layer0 in the referenced feature service.

5. Save the changes 

## Edit the manifest
The manifest file in the repository is used to define the solutions that should build for ArcGIS Online or ArcGIS Enterprise. If you are adding a new solution, removing a solution, or want to add an existing solution to the ArcGIS Online or ArcGIS Enterprise release you will need to edit the manifest.json file.

1. Open the manifest.json file in in the "C:\git\solution-items" folder in Notepad++.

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
 
## Add related solutions
Related solutions help customers discover other solutions they may be interested in deploying. Related solutions can be defined for any new or existing solution items. If a solution has related solutions, these will be shown to users in two locations:

* When viewing the solution under the *You may also like* section.

* When the user is logged and has deployed at least one solution, the **Suggested for you** filter option is available. When enabled it will filter the gallery to show solutions related to the user's deployed solutions.

To define the related solutions for your solution compete the following steps:

1. Open ArcGIS Pro and open an existing project or create a new project.

1. From the **Insert** tab click **Add Folder**.

1. Browse to and select the “C:\git\solution-items” folder and click **OK**. 

1. In the **Catalog** pane, expand **Folders** > **solution-items** > **src** > **SolutionItemTools.atbx**. 

1. Open the **Define Related Solutions** tool.

1. In the **Solution Folder** parameter browse to **Folders** > **solution-items** > **src** and select the folder for your solution. Click **OK** to add the folder.

1. From the **Related Solution Items** parameter, choose one or more solutions that should be related to the solution.

1. Click **Run**.

## Add gallery images
1. Follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide to generate your gallery images.
   > Ensure your the resolution of your exported images is 720 x 405.

1. Copy and paste the images to the resource folder for the solution item for example: "C:\git\solution-items\solutions\3D Basemaps\resources". If there is not already a resources folder you can create one.

1. Open the item.json file in the same solutions folder, for example "C:git\solution-items\solutions\3D Basemaps" in Notepad++. 

1. Locate the the properties property and add the following property

   ``` json
    "preview": [],
   ```

1. For each gallery image, add the section of code below to the new property. Be sure to advance the slide number for each image and provide alt text. 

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