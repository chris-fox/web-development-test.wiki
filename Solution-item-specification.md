A Solution is an item type in ArcGIS Online and Enterprise. The item has two states which is defined by a typeKeyword on the item

### Solution (Template)
A Solution item with the typeKeyword of 'Template' can be used to deploy a solution to ArcGIS Online or Enterprise. 

* The solution contains the definition of all the items and groups included in the Solution.
  * This include the item details, data, thumbnail and other resources 
* The solution is authored from existing items
  * Once authored it is a snapshot of those items. 
  * Changes to the original items will not change the solution.
* Solution stores the dependencies between items
  * This is used to determine the order in which items should be created during deployment
* Variables are used to support replacement during deployment
  * Item Ids, URLs, Item Extent, Org/Portal Properties
  * Optional variables allow advanced configuration options

### Solution (Deployed)
A Solution item with the typeKeyword of 'Deployed' represents a solution that has been deploy a solution to ArcGIS Online or Enterprise. 

* During deployment all items defined in the solution (template) are created in user’s content under a new folder
* A new solution (deployed) item is also created in the same folder
  * Stores a relationship to all items included in the solution
  * Stores the dependencies between items
* Solution’s item details provides visual of items included and their dependencies
  * Allows quick access to individual items included in the Solution

is comprised of one or more related items and groups that work together as part of a workflow. It can be deployed to create a copy of all the items and groups that make up the Solution.

Before contributing to the Solution Items repository, it is important to understand how solutions are broken down and stored. Once downloaded, the ArcGIS Solutions Items are separated out into the following folders. 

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