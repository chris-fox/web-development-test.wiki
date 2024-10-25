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

## Solution (Template) item example


### Example item.json
```json
{
    "appCategories": [],
    "banner": null,
    "categories": [
        "/Categories/Public Safety/Emergency Management",
        "/Categories/State and Local Government/Planning and Development",
        "/Categories/State and Local Government/Emergency Management",
        "/Categories/AEC",
        "/Categories/Airports, Ports, and Rails",
        "/Categories/State and Local Government/Airports"
    ],
    "culture": "en-us",
    "description": "It provides a series of workflows that streamline the creation and maintenance of 3D buildings and 3D content that supports diverse information needs. This optimized approach allows organizations to leverage existing data (for example, lidar, building footprints, integrated meshes) and generate 3D visualizations that increase understanding and community engagement. 3D Basemaps is typically implemented by planning departments, emergency management agencies, and GIS departments that want to use 3D to visualize the built environment.<br /><br />The 3D Buildings solution delivers a set of capabilities that help you leverage existing data (for example, lidar, building footprints), develop a standard set of 3D layers and visualize your community in an immersive way.<br /><br /><a href='[[https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-3d-buildings.htm||https://doc.arcgis.com/en/arcgis-solutions/11.4/reference/introduction-to-3d-buildings.htm]]' target='_blank' rel='nofollow ugc noopener noreferrer'>Learn more</a>",
    "documentation": null,
    "extent": [],
    "groupDesignations": null,
    "industries": [],
    "languages": [],
    "listed": false,
    "name": null,
    "properties": {
        "schemaVersion": 3,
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
            },
            {
                "name": "Slide4.JPG",
                "format": "image",
                "alt": "3D Buildings"
            },
            {
                "name": "Slide5.JPG",
                "format": "image",
                "alt": "3D Buildings"
            },
            {
                "name": "Slide6.JPG",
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
    "proxyFilter": null,
    "screenshots": [],
    "snippet": "3D Buildings can be used to author and maintain 3D buildings and 3D content for an organization.",
    "spatialReference": null,
    "tags": [
        "Lidar",
        "Buildings",
        "3D",
        "3D City",
        "ArcGIS Solutions",
        "Floors"
    ],
    "title": "3D Buildings",
    "type": "Solution",
    "typeKeywords": [
        "Solution",
        "solutionid-zdtg6flcy34cvv35aayvpfg9j2one6ex",
        "solutionversion-1.1",
        "Template",
        "ArcGIS Solution"
    ]
}
```

* solutions  
     * \<NAME OF SOLUTION>
     * \<NAME OF SOLUTION>
* templates
     * CSV
          * \<NAME OF CSV>
          * \<NAME OF CSV>
     * Dashboard
          * \<NAME OF DASHBOARD>
          * \<NAME OF DASHBOARD>
     * Feature Service
          * \<NAME OF FEATURE SERVICE>
          * \<NAME OF FEATURE SERVICE>
     * Form
          * \<NAME OF FORM>
          * \<NAME OF FORM>
     * Group
          * \<NAME OF GROUP>
          * \<NAME OF GROUP>
     * Microsoft Excel
          * \<NAME OF EXCEL FILE>
          * \<NAME OF EXCEL FILE>
     * Microsoft Word
          * \<NAME OF WORD FILE>
          * \<NAME OF WORD FILE>
     * Web Map
          * \<NAME OF WEB MAP>
          * \<NAME OF WEB MAP>
     * Web Mapping Application
          * \<NAME OF WEB MAPPING APPLICATION>
          * \<NAME OF WEB MAPPING APPLICATION>
  
The template folders contain individual items organized by type that can be reused across multiple solutions. Each item has a release flag indicating whether it is part of a released solution. Released Items cannot be overwritten. 