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