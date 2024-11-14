## Install GitHub Desktop and clone repository
In order to work the Solution Items repository you must first clone it locally. When you clone a repo locally you are essentially downloading all the files from the repo to your local machine. This is where you will access all the tools from the repo and the files used to build the solution items.

To do this you first need to install GitHub Desktop and the Git Large File Storage extension. You can then sign into your devtopia account from GitHub Desktop and clone the repo locally. 

> Other git clients can be used to clone the repository locally but all the documentation in this wiki will assume you are using Github Desktop. Only use another client if you are already comfortable with these applications and git workflows.

1. Install [GitHub Desktop](https://github.com/apps/desktop).

1. Install [Git Large File Storage](https://git-lfs.com/) extension.

1. Open GitHub Desktop and navigate to **File** > **Options**.

1. In the options menu, sign into GitHub Enterprise with the following connection information:  

   > Enterprise address: https://devtopia.esri.com  
   > Username: Your AVWorld username  
   > Password: Your AVWorld password  

1. Go to **File** > **Clone** repository.

1. Choose **GitHub Enterprise**.

1. Type “solution-items” in the **Filter the repository** search box.

1. Select the WebGIS/solution-items repository.

1. Change local path to “C:\git\solution-items”.

   > There are limitations with file name lengths in windows that can be exceeded if you clone to a longer base directory. All references in the wiki will assume your local repository is located at C:\git\solution-items.

1. Click **Clone**.

1. A pop up will appear asking if you wish to Initialize Git LFS, click **Initialize Git LFS**.

1. Once the clone finishes you can browse to “C:\git\solution-items” to see all the folders and files downloaded from the solution-items repo.