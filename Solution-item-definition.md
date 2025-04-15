A Solution is an item type in ArcGIS Online and Enterprise. The item has two states which is defined by a typeKeyword on the item

### Solution (Template)
A Solution item with the typeKeyword of 'Template' can be used to deploy a solution to ArcGIS Online or Enterprise. 

* The solution contains the definition of all the items and groups included in the Solution.
  * This include the item details, data, thumbnail and other resources 
* The solution is authored from existing items
  * Once authored it is a snapshot of those items. 
  * Changes to the original items will not change the solution.
* the solution stores the dependencies between items
  * This is used to determine the order in which items should be created during deployment
* Variables are used to support replacement during deployment
  * Item Ids, URLs, Item Extent, Org/Portal Properties
  * Optional variables allow advanced configuration options

The Solutions app in ArcGIS Online and Enterprise queries a well-known group in ArcGIS Online for these solution (template) items and displays them to the user to deploy. This repo stores the definition of these solution items and we use tools in the repo to build them for each release.

### Solution (Deployed)
A Solution item with the typeKeyword of 'Deployed' represents a solution that has been deployed to ArcGIS Online or Enterprise. 

* During deployment all items defined in the solution (template) are created in user’s content under a new folder
* A new solution (deployed) item is also created in the same folder
  * Stores a relationship to all items included in the solution
  * Stores the dependencies between items
* The solution’s item details page provides visual of items included and their dependencies
  * Allows quick access to individual items included in the Solution

## Solution (Template) item json
The Solution item.json has some key properties that are used by the Solutions app and must be included with each solution item. The example below provides all of these required properties and a description of each.

### Example item.json
```json
{
    "categories": [
        "/Categories/Public Safety/Emergency Management",
        "/Categories/State and Local Government/Planning and Development",
        "/Categories/State and Local Government/Emergency Management",
        "/Categories/AEC",
        "/Categories/New Release",
    ],
    "description": "It provides a series of workflows that streamline the creation and maintenance of 3D buildings and 3D content that supports diverse information needs. This optimized approach allows organizations to leverage existing data (for example, lidar, building footprints, integrated meshes) and generate 3D visualizations that increase understanding and community engagement. 3D Basemaps is typically implemented by planning departments, emergency management agencies, and GIS departments that want to use 3D to visualize the built environment.<br /><br />The 3D Buildings solution delivers a set of capabilities that help you leverage existing data (for example, lidar, building footprints), develop a standard set of 3D layers and visualize your community in an immersive way.<br /><br /><a href='[[https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-3d-buildings.htm||https://doc.arcgis.com/en/arcgis-solutions/11.4/reference/introduction-to-3d-buildings.htm]]' target='_blank' rel='nofollow ugc noopener noreferrer'>Learn more</a>",
    "properties": {
        "learnMoreUrl": "[[https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-3d-buildings.htm||https://doc.arcgis.com/en/arcgis-solutions/11.4/reference/introduction-to-3d-buildings.htm]]",
        "preview": [
            {
                "name": "1_2b9gkeu1",
                "format": "kaltura"
            },
            {
                "name": "Slide1.JPG",
                "format": "image",
                "alt": "3D Buildings"
            },
            {
                "name": "Slide2.JPG",
                "format": "image",
                "alt": "3D Buildings"
            },
            {
                "name": "Slide3.JPG",
                "format": "image",
                "alt": "3D Buildings"
            }
        ],
        "relatedSolutions": [
            "vrrh5yvnj1b8ba2tkfab6kf36c2t18np",
            "57ca09pav1sph8ygf4g3qxxq5lgqst34",
            "p5rlc5t1j3pq9gldduebe1p8jxfyseef"
        ]
    },
    "snippet": "3D Buildings can be used to author and maintain 3D buildings and 3D content for an organization.",
    "tags": [
        "Lidar",
        "Buildings",
        "3D",
        "3D City",
        "ArcGIS Solutions",
        "Floors"
    ],
    "title": "3D Buildings",
    "typeKeywords": [
        "Solution",
        "solutionid-zdtg6flcy34cvv35aayvpfg9j2one6ex",
        "solutionversion-1.1",
        "Template",
        "ArcGIS Solution"
    ]
}
```

### Description of properties

* **categories**: Defines the industry/domain the solution displays under when filtering within the Solutions app.
* **description**: More detailed and comprehensive explanation of the solution. This is the additional paragraphs within the solution overview.
* **properties**: An object containing miscellaneous properties for the solution.
  * **learnMoreUrl**: The link to the help documentation for the solution. To support Online and Enterprise, both links are included inside double brackets `[[ ]]` and separated by a double pipe `||`. The link to the left of the double pipe `||` is the Online help link and the link to the right is the Enterprise help link.
  * **preview**: An array of objects defining videos or images displayed within the Solution app modal dialog.
    * **name**: The name of the image resource on the solution or the unique id of the kaltura video.
    * **format**: Determines if the preview is an image or video. Valid values are 'image' or 'kaltura'.
    * **alt**: A written description of an image that conveys its meaning and context. Valid for format of 'image'.
  * **relatedSolutions**: The URL to the thumbnail image of the item.
* **snippet**: Brief summary or teaser text of the solution. This is the first paragraph in the solution overview.
* **tags**: Keywords or tags associated with the solution. Provide good tags to help the item be more discoverable via search within the app
* **title**: The name of the solution.
* **typeKeywords**: The five typeKeywords shown are required. solutionversion-X.X identifies the version of the solution. solutionid-XXXXX uniquely identifies the solution and is the same across different versions of the solution. This should be a 32 alphanumeric character string.

## Solution (Template) data json
The Solution data.json defines all the item and groups deployed with the solution. The example below shows a simplified version of all of these properties and a description of each.

### Example data.json
```json
{
    "params": {
        "wkid": {
            "label": "Spatial Reference",
            "default": 3857,
            "valueType": "spatialReference",
            "attributes": {
                "required": "true"
            }
        }
    },
    "templates": [
        {
            "itemId": "918f24a1d5e4480ba183bcbf51dcffca",
            "type": "Web Experience",
            "resources": [
                "918f24a1d5e4480ba183bcbf51dcffca/images/icon-resources-list.json",
                "918f24a1d5e4480ba183bcbf51dcffca/images/image-resources-list.json",
                "918f24a1d5e4480ba183bcbf51dcffca/images/widget_168/1695245776922.png",
                "918f24a1d5e4480ba183bcbf51dcffca_info_thumbnail/blob.png"
            ],
            "dependencies": [
                "50e2d574d5c44169af3eddb68a1ce9a8",
                "7ec49f0ada57427a9d63e38cf4c7b31f"
            ],
            "groups": [
                "f7424ba82d814031b14d63ff38da6dc8"
            ],
            "item": { },
            "data": { },
            "properties": { }
        }
    ]
}
```

### Description of properties

* **params**: An array of parameter objects available to configure the deployment. This is optional, parameters are not required.
  * **wkid**: The unique name of the parameter. This corresponds to the variable used during replacement on deployment.
    * **label**: The label of the parameter displayed in the UI.
    * **default**: Defines the default value for the parameter
    * **valueType**: The type of parameter.
    * **attributes**: An object defining the parameter properties.
      * **required**: Defines if the parameter is required for deployment
* **templates**: An array of template objects included with the solution. Each template corresponds to an item or group deployed with the solution.
  * **itemId**: The item ID or group ID of the original item or group.
  * **type**: The type of item or group
  * **resources**: An array of paths to resources associated with the item. This includes any original resources on the item, the item thumbnail, or the item data if it was a binary item type (.zip file for example). Each resource from the original item is uploaded to the solution in a folder named with the original item or group ID.
  * **dependencies**: An array of item or group IDs of items or groups that the item is dependent on. For example a Web Experience would be dependent on the web map and feature services that it uses. This controls the order in which the items are created during deployment.
  * **groups**: An array of group IDs of groups the item should be shared with during deployment.
  * **item**: The item.json of the original item or group.
  * **data**: The data.json of the original item or group.
  * **properties**: An object containing miscellaneous properties for item or group. This is required for some item types, for example feature services use the properties object to store the definition of the service. 