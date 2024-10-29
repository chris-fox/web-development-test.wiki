## Best Practices
When you create a solution item it is a snapshot of those items when the solution is created. Any changes you make to the items after the solution item was created they will have no impact on the Solution. If after testing you discover you need to make changes, you can make changes to the original items and recreate the solution. Below are some best practices to do prior to creating your solution item that will save you having to go back to update the items and re-create the solution. 

* Document all of your items and groups. At a minimum provide a summary, description, and tags. 

   > We typically use the same text for the summary and description of an item. Follow the patterns used in other solutions for examples of how to document different item types. The same tags can be applied to all items within the solution. 

* You don't need to update thumbnails. We will handle applying the default thumbnail for the item type when the solution is downloaded for check-in to the repo.

* Validate the editing permissions and field visibility on services and views are limited to the minimum that is necessary. 

   > If a view is being shared and doesn't require update or delete permissions, disable them. If a view is intended to be shared with the public (everyone) and requires editing, enable Public Data Collection. 

## Known limitations


* To package any feature services or views in a Solution you must either own the services or be an admin in the org.
* When referencing surveys in other maps or apps, for example a pop-up that opens a survey in the web app. Always include the portalUrl parameter in the url to the survey. For example: https://survey123.arcgis.com/share/7f109e188d1542548f9836a1fd03e859?portalUrl=https://arcgis4localgov2.maps.arcgis.com. This will ensure the survey will work properly when deployed to Enterprise as the portalUrl will be swizzled properly.
* Survey123 Forms authored in Survey123 Connect should have their submission url removed prior to packaging in solution. We are unable to swizzle this during deployment and this can create unexpected results for the user if they republish the survey after deployment. You can do this by opening the survey in Survey123 Connect, going to the settings, removing the submission url, saving the spreadsheet and republishing.
* Hosted Notebooks can contain references to old items. To avoid issues clear output saving and re-creating. 
* Hosted Notebooks consume credits, ensure you are using the [runtime level](https://doc.arcgis.com/en/arcgis-online/create-maps/specify-the-runtime-of-a-notebook.htm) (Advanced or Standard). 
* Delete the [draft from Hub sites](https://doc.arcgis.com/en/hub/sites/publish-a-site-or-page.htm#:~:text=your%20draft%20version.-,Delete%20changes,of%20the%20site%20or%20page.) prior to creating the solution item.
* Layer references in Pro projects can't be swizzled during deployment. If the service References to feature services delivered with the solution should be removed. Consider leaving them as broken datasources that can be repaired as first step in a task delivered with the project.
* Any items that are downloads, for example Desktop Application Templates, Pro Project Packages, CSV, or Excel items need to be less than 50 MBs in size. This is the maximum allowable size for a resource on an item.
* Map packages created using Field Maps Designer for offline workflows are not supported. 