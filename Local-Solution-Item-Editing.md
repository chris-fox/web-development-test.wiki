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

## Local Editing -- Adding Gallery Images
1. Follow the [Getting Started](https://esriis.sharepoint.com/:w:/r/sites/SolutionsDivision/Shared%20Documents/Solutions%20Development/Getting%20Started/Getting%20Started_README.docx?d=w8b23f5bd24514afc84b70212685ea42e&csf=1&web=1&e=5BnvxE) guide to generate your gallery images. 
2. Add the gallery images to the resource folder for the solution item. ex. "solution-items\solutions\3D Basemaps\resources"
3. Open the item.json file for the solution item in the text editor of your choice. 
4. Locate the the properties property and add the following property


>           "preview": [  
>                ],


5. For each gallery image, add the section of code below to the new property. Be sure to advance the slide number for each image and provide alt text. 

>            {
>                "name": "Slide1.JPG",
>                "format": "image",
>                "alt": "Image"
>            }

Your final properties section should look similar to the sample below. 

>            "properties": {
>                "schemaVersion": 3,
>                "learnMoreUrl": "[[https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-3d-basemaps.htm||https://doc.arcgis.com/en/arcgis-solutions/10.9.1/reference/introduction-to-3d-basemaps.htm]]",
>                "preview": [
>                    {
>                    "name": "Slide1.JPG",
>                    "format": "image",
>                    "alt": "3D Basemaps"
>                    },
>                    {
>                    "name": "Slide2.JPG",
>                    "format": "image",
>                    "alt": "3D Basemaps"
>                    }
>                ]
>            }

6. Save the changes 