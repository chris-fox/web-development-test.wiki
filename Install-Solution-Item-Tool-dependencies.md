## Install the dependencies
Before you can run the Generate Schema Report Details tool you need to create a new python environment, install the required packages and set an environment variable. We provide a batch file in the repo that does this automatically.
1. Close all instances of ArcGIS Pro.
1. In Windows Explorer browse to the your solution-items\src folder that was created when downloading the repo.
1. Right-click the **install-deps.bat** and click 'Run as administrator' and click 'Yes' to the User Access Control prompt.

   > **_NOTE:_** In the command window, if you get a warning that the environment already exists, you type 'N' and hit enter. You have already installed the environment and don't need to finish the install.
1. When the window closes the install has completed.
1. Open ArcGIS Pro and click **Settings**.
1. Select **Package Manager** and verify that soltools is selected as the Active Environment. If it is not, select it from the dropdown.
