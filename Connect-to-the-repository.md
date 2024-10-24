In order to use the tools included, you must first connect to it with a desktop client. This workflow will help you to connect to the ArcGIS Solutions Items repository using GitHub Desktop. Other git clients can be used but may have slightly different workflows. 

1. Install GitHub Desktop (https://desktop.github.com/)
1. Install the GIT Large File Storage Extension (https://git-lfs.github.com/ )
1. Open GitHub Desktop and navigate to File > Options 
1. In the options menu, sign into GitHub Enterprise with the following connection information:  

     > Enterprise address: https://devtopia.esri.com  
     > Username: Your AVWorld username  
     > Password: Your AVWorld password
     > Provide your two-factor authentication code  

1. Go to File > Clone repository
1. Choose GitHub Enterprise
1. Filter the repository for “solution-items”
1. Select the WebGIS/solution-items repository
1. Change local path to “C:\Git”  (There are limitations with file name lengths in windows that can be exceeded if you clone to a longer base directory)
1. Clone the repository
1. A pop up will appear asking if you wish to Initialize Git LFS, click “Initialize Git LFS”  