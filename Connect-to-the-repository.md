In order to add your solution to this repository, you must first connect to it with a desktop client. This workflow will help you to connect to the ArcGIS Solutions Items repository using GitHub Desktop or Source Tree. Other desktop git clients can be used but may have slightly different workflows. 

## GitHub Desktop
1. Download and install the GIT Large File Storage Extension (https://git-lfs.github.com/ )
2. Navigate to File > Options 
3. In the options menu, sign into GitHub Enterprise with the following connection information:  

     > Enterprise address: https://devtopia.esri.com  
     > Username: Your AVWorld username  
     > Password: Your AVWorld password  

4. Go to File > Clone repository
5. Choose GitHub Enterprise
6. Filter the repository for “solution-items”
7. Select the WebGIS/solution-items repository
8. Change local path to “C:\Git”  (There are limitations with file name lengths in windows that can be exceeded if you clone to a longer base directory)
9. Clone the repository
10. A pop up will appear asking if you wish to Initialize Git LFS, click “Initialize Git LFS”  

    
    ![git lfs](https://devtopia.esri.com/storage/user/897/files/2cb60840-70e1-4c18-8b54-4c1652d6bcc4)


## Source Tree  
1. Download and install the GIT Large File Storage Extension (https://git-lfs.github.com/ )
2. Click the “Remote” tab
3. On the Remote repositories page, click “Add an account”
4. Use the following settings to connect 

     > Hosting Service: GitHub Enterprise  
     > Host URL: https://devtopia.esri.com  
     > Preferred Protocol: HTTPS  
     > Authentication: Basic  
     > Username: Your AVWorld username  
     > Password: Your AVWorld password (to see this, you must click Refresh Password)  

5. Click the “Clone” tab and use the following settings to connect to the repository  

     > Source Path / URL:  https://devtopia.esri.com/WebGIS/solution-items.git  
     > Destination Path: “C:\Git”  (There are limitations with file name lengths in windows that can be exceeded if you clone to a longer base directory)  

6. Click “Clone”
7. A message will appear asking if you would like to “Run ‘git lfs pull’ now?”, click "Yes"

