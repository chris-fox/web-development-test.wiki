You can generate dynamic report from Print widget and Feature report widget (scheduled to be released June 2024) in Experience Builder. This comparison list will help you decide which widget to choose for your workflow.

## Reporting using Print widget in Experience Builder

* Uses custom print service with reporting capability.
* Generate report in PDF format.
* Service needs to be created and published through ArcGIS Pro.
* Enterprise specific functionality (technically user can have 11.2 enterprise print service with reporting capability but need 11.3 Experince Builder for this functionality to work, so I use 11.3 in my documentation because I don't want to confuse users and they will need 11.3 Experience Builder or ArcGIS Online anyway), when shared publicly the custom print service can be used in ArcGIS Online environment and can be accessible to the members of the organization.
* Have advanced reporting options like grouping, sorting, related records report, summary etc.
* Can contain multiple sub-reports (sub section of reports, for example you can have one master report that contains multiple reports using multiple layer’s attribute information).
* Report template schema needs to be same as the layer schema (no field matching option)
* Can use output data source from other widgets to create report.
* Users can upload Layout templates (.pagx) and Report templates (.rptx) as portal items that can be passed to print services from Print widget. 

**Downside:**

* The process of creating templates and publishing custom print service in Pro has a learning curve, it takes a bit of time.
* Generating report takes a bit of time when there are many layers and large number of features in each layer. 

## **Reporting using Feature report widget in Experience Builder**

* The Feature Report widget allows to create reports in PDF and DOCX format.
* The data source must be a feature layer that is associated with a ArcGIS Survey123 survey,  future updates will allow for non survey related feature services to be used with the feature report template.
* Using this widget consumes credits. To use the widget at run time, the user must be signed in with an ArcGIS account that has privileges to print feature reports. Will not consume credit when using Enterprise but has some limitations in that scenario
* Built to use in ArcGIS Online environment.
* It can create a template, or users can upload their templates directly.
* Templates are created as a docx file. 

**Downside:**

* Feature layer needs to be associated with a survey.
* Do not have option to use other widget’s output data source.
* Do not have option to use multiple layer’s information. These limitations are directly related to the layers that are comprised of the survey being referenced.  So, if the survey has related tables, the data can be referenced in the report within those related tables.  However, a feature report would not be able to reference any layers or data outside of what is in the specific survey feature service.

