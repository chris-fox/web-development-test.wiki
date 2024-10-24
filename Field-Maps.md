<strong><u>Tasks</u></strong>

**Notes from Field Maps Closed Holistic (11/15-16):**

While not a one for one replacement of Workforce, Tasks give the ability to create and assign tasks that mobile workers can view and take action on within Field Maps. I've attached some of the documentation from the holistic below, but here are a few key takeaways:
 
* Tasks are really just feature layers with a specific information model and associated JSON resources. They can be points lines or polygons.
* At initial release, tasks can only be created via Field Maps Designer. You use it to create tasks, configure form editing, set feature templates and manage action buttons.
* There are three required fields- type, assignee, and status- each are controlled via a domain. Biggest limitation currently is that assignee users must be entered manually or via csv (named user & actual name)- In future this will not be an issue as there will be an interface for selecting users similar to current workforce.
* There is NO DISPATCHER app. As a feature layer, any edit widget can be used to create a new task and make an assignment. This may be a pain point for users but also creates an opportunity for solutions to illustrate the pattern!
* Tasks can be self-initiated from the field maps app.
* Mobile workers receive notifications from the app when they get assigned a task. In the app they can view a list of all assignments and take action.
* The best part of the mobile experience is the introduction of action buttons that can be configured to support a wide range of things a user might want to do (edit data, trigger another app via url, view directions, etc.)- The layout of buttons is also configurable by status, so the presentation of buttons can change as a user proceeds through their assignment.
* Tech preview is coming soon- beta tentatively at R2, full release tentatively R3.

Resources
* [Tasks Information Model Overview](https://esriis.sharepoint.com/:b:/r/sites/SolutionsDivision/Shared%20Documents/Tech%20News/Tasks%20Information%20Model.pdf?csf=1&web=1&e=3VNDXU)
* [PPT from Holistic](https://esriis.sharepoint.com/:b:/r/sites/SolutionsDivision/Shared%20Documents/Tech%20News/Tasks%20Information%20Model.pdf?csf=1&web=1&e=3VNDXU)
