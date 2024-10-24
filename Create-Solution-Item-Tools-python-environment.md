Before running the Solution Item Tools you need to create a new python environment, install the required python packages, and set an environment variable. To assist with this process a batch file is provided in the repo to do this for you.

1. Close all instances of ArcGIS Pro.
1. In Windows Explorer browse to the your C:\git\solution-items\src folder.
1. Right-click the **install-deps.bat**, click **Run as administrator** and click **Yes** to the User Access Control prompt.

   > **_NOTE:_** In the command window, if you get a warning that the environment already exists, you type 'N' and hit enter. You have already installed the environment and don't need to finish the install.

1. When the window closes the install has completed.
1. Open ArcGIS Pro and click **Settings**.
1. Select **Package Manager** and verify that **soltools **is selected as the Active Environment. If it is not, select it from the dropdown.

   > **_NOTE:_** It is ok to switch your active python environment when using Pro for other workflows. However, when using the Solution Item Tools always change your active environment back to the soltools environment.

### Upgrade existing environment
With each release of ArcGIS Pro, the contents of the default arcgispro-py3 environment are updated to include stable versions of Python and specific Python packages available at that time. If you created the soltools environment on a previous version of ArcGIS Pro it will have a set of packages that are incompatible with another version of ArcGIS Pro and needs to be upgraded.

