Before contributing to the Solution Items repository, it is important to understand how solutions are broken down and stored. Once downloaded, the solution item itself and the items and groups contained within the solution are separated out into different folders.

## solutions folder
The solutions folder at the root of the repository contains the definitions of all the solution items in the repo. Each subfolder corresponds to a specific solution by the specified name. So for example the 3D Basemaps folder contains files that define the 3D Basemaps solution item. Inside each folder will have 4 files and a resources folder. These files are described below:

* **item.json**: Contains the definition of the item details for the solution item. This will have information like the item snippet, description, tags, etc.

* **data.json**: Contains a reference to the templates (items and groups) contained within the solution as well as the definition of any parameters configured for the solution (ex. spatial reference).

* **README.md**: A helpful listing with links to the templates (items and groups) contained within the solution. This README.md file is designed for easy reference and navigation on GitHub. It does not impact the content of the solution.

* **_Thumbnail image_**: An image file, which name will vary, is used as the thumbnail for the solution.

The **resources** folder will contain one or more gallery images that are used when viewing the solution within the Solutions app.

## templates folder
This folder contains subfolders for each unique item type supported across all of our solutions. Within each item type folder is a folder for every unique template (item or group) delivered across all of our solutions. So for example within the templates/Feature Service folder is a folder for every feature service delivered in any solution. Because templates can be referenced across multiple solutions they are only stored in the repo once. Each template folder will have the name of the item/group as well as the original ID of the item/group that was packaged with the solution. This ID uniquely identifies the template across all of our solutions.

Inside each folder there will be 3-5 files and optionally a resources and expr folder. These files are described below:

* **item.json** (Required): Contains the definition of the item/group details for the item/group. This will have information like the item snippet, description, tags, etc.

* **README.md** (Required): Indicates whether the template has been released as part of a solution. If a template has been released we should generally not make changes to the template in updates as the user will not receive the update when deploying the new version of the solution if they have already deployed the previous version.

* **template.json** (Required): Contains three key properties:
   
   * **resources**: References the resources associated with the template. This includes the thumbnail, the zip file or other file download delivered with the item, as well as any other resources delivered with the item.
   
   * **dependencies**: A list of IDs that correspond to templates that this template has a dependency on. For example a web map would have dependencies on the feature services that are referenced by the web map.

   * **group**: A list of IDs that correspond to the groups that this template is to be shared with when deploying the solution.

* **data.json** (Optional): Contains the definition of an item's data. An Item's data.json stores the properties, settings or configurations of the item. For example, in a Web Map, the data.json stores the definition of the layers, including symbology, pop-ups, labels, etc. When you make changes to the web map via the MapViewer the settings are stored in the data.json. Other common item types that have data.json file for storing their configurations include Dashboards, Web Experiences, Instant Apps, Hub Sites, and Hosted Feature Layers.

* **properties.json** (Optional): Contains miscellaneous settings for the template. It is commonly used for feature services to store the definition of the service and the layers included in the services.

The **resources** folder will contain any resources associated with the template. This includes the thumbnail, the zip file or other file download delivered with the item, as well as any other resources delivered with the item. The thumbnail is optional; without it, the template will use the default thumbnail for the item type.

The **expr** folder will contain any arcade expressions extracted from the item into separate .js files. Extracting the expressions into separate files makes it easier to edit these files on disk and view the changes made.

## src folder
The **src** folder contains the SolutionItemsTools.atbx and the corresponding source code for the tools. This toolbox is used in many places in this documentation to help users work with the repository and automate solution item workflows.

## history folder
The **history** folder contains the online_version_matrix and enterprise_version_matrix markdown files that can be used to see what solutions and specific versions were available in each release of Enterprise and Online.