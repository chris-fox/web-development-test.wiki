During deployment variables in the JSON are replaced to reference new items created during deployment or properties on the new organization. In some cases you may need to add the variables manually to the solution item definition.  This will become apparent while testing your solution item because content will point to the original items or organization used for creation. 

Local edits will also be required to upload and insert gallery images for solution items. Please follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide for instructions on how to use the [Gallery Slides Template](https://esriis.sharepoint.com/:p:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Solution%20Development%20Resources/Image%20Resources/Gallery%20Slides%20template.pptx?d=wc9b357b8f48f4420a883c91e8ddfefd2&csf=1&web=1&e=Bjeeez) to generate gallery images. 

If changes are not needed or gallery images are already present skip forward to [Checking in](https://devtopia.esri.com/WebGIS/solution-items/wiki/Check-in-Solution-Item) your Solution Item. 
  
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

## Add Related Solutions
Related Solutions will help customers discover other Solutions they may be interested in deploying. It will help increase the discoverability of our different Solutions. Related Solutions can be defined for any new or existing solution items. For users who have deployed your Solution, these should be Solutions that either reuse items from your solution, or that you deem relevant to the same industry / workflow / audience.

If a Solution has Related Solutions, these will be shown to users in two locations:

1. In the ArcGIS Solutions modal under the `You may also like` section.

2. When the user is logged into their organization and has deployed at least one Solution which has related solutions defined, then the `Suggested for you` filter option is available. When enabled it will filter the gallery to show solutions related to the user's deployed solutions.



## How to define Related Solutions

As the Solution creator, you will need to define which - if any - Solutions can be related to yours.
Before the release, you can add and remove related solutions defined for any new or existing solution items.

This step is best completed while performing local edits to your solution items and before you upload them for testing.

**Steps:**
1. Determine which solutions you'd like to define as related.
2. Open your desktop Git Client
3. Change your branch to match your personal branch _Ex: andy/Emergency-Debris-Management_
4. Open ArcGIS Pro and connect to the “solution-items” folder generated when downloading the repo.
5. Expand the “src” folder
6. Open the “Define Related Solutions” geoprocessing tool from the `SolutionItemTools.pyt` toolbox.
7. Choose the folder for your Solution.
8. From the Related Solution Items dropdown, choose one or multiple solutions to be defined as related.

![DefineRelated](https://devtopia.esri.com/storage/user/3259/files/b2acddf8-5dc0-4809-9442-5833cdfcf131)

9. Click Run.
10. Once the tool is complete, review the changes to the item.JSON before committing them to your branch. The `relatedSolutions` property should have been added with the IDs of the solution items you've defined.

![RelatedSolutions_JSON](https://devtopia.esri.com/storage/user/3259/files/f2a29539-47ea-48f0-84d5-069f1c093fb6)

11. To make any changes to the related solutions defined, repeat from step 6 and amend which solutions are listed under the Related Solution Items dropdown.

## Add Gallery Images
1. Follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide to generate your gallery images.

1. Copy and paste the images to the resource folder for the solution item for example: "C:\git\solution-items\solutions\3D Basemaps\resources". If there is not already a resources folder you can create one.

1. Open the item.json file for the solution item in Notepad++. 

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

6. Save the changes 