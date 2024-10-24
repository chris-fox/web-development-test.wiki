**Resources and quick tips to get started with Workflow Manager:**
 
* [Introducing ArcGIS Workflow Manager in ArcGIS Online - July 2023](https://www.esri.com/arcgis-blog/products/workflow-manager/announcements/introducing-arcgis-workflow-manager/)
* [Resources for ArcGIS Workflow Manager - July 2023](https://www.esri.com/arcgis-blog/products/workflow-manager/data-management/arcgis-workflow-manager-resources/)
* [Esri Training Plan - WF Manager Fundamentals](https://www.esri.com/training/catalog/61b8d6d03e0b1341e9ade57e/arcgis-workflow-manager-fundamentals/)
* [Environmental Review Demo - November 2022](https://mediaspace.esri.com/media/t/1_mx0enkie)
* [Overview of Workflow Manager (permit process) - Sept 2021](https://www.youtube.com/watch?v=rFEpURtrHhk)
 
**Lessons learned:**
* Make sure you activate the diagram before testing a workflow (can't just save it)
* If you want to add text to the diagram, double-click in the grid while in edit mode (helpful for Question step types or to write a note anywhere)
* If you want to change the type of step you already chose and it’s linked up in the workflow already, you can drag a new step on top of it to replace the step type.
* Webhook format to create a new job from a Survey123 form in ArcGIS Online (different for Enterprise)
  * https://workflow.arcgis.com/<your org id>/<workflow item id>/webhooks/createJobFromSurveyResponse/<job template id>
  * Follow the steps here: https://enterprise.arcgis.com/en/workflow/latest/administer/create-jobs-using-a-webhook.htm
  * To define the job location with the survey123 geometry, this would be the expression jobExtendedProperty($job,'<name of survey123 table>', 'shape')
* To include attachments in emails, in General Settings you need to enable custom SMTP server (server name is smtp.office365.com and Port is 587) and enable authenticated SMTP (avworldusername@esri.com for username)
* You can change the default Job Name by adding an Update Job Properties step and using arcade (example is jobExtendedProperty($job, 'survey', 'projectname')). This one renames the job with the Project Name from the survey form.
* You are not able to test a single step in the workflow, you have to go through the whole thing