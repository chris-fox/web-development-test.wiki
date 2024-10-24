In order to automate the process of uploading your Solution Item to ArcGIS Online and ArcGIS Enterprise, the Solution must be downloaded and merged into the repository. This workflow assumes you have already connected to the Solution Items repository with a desktop git client such as GitHub Desktop or Source Tree. 


1. Open your desktop Git Client 
2. Change your branch to match the current release you are working on. If working on the next release this will be the default branch in the repo.
3. Create a new branch from this with your name and the solution item. Ex: andy/Emergency-Debris-Management

     >GitHub Desktop: Branch > New Branch  
     >Source Tree: Repository > Branch  

4. Open ArcGIS Pro and connect to the “solution-items” folder generated when downloading the repo. 
5. Expand the “src” folder
6. Run the “Download Solution Item” tool in the SolutionItemTools python toolbox
    
     
    ![gp - dwlnd](https://devtopia.esri.com/storage/user/897/files/75e77669-75a9-468c-a182-135221f9ae26)


    ![downloaded solution](https://devtopia.esri.com/storage/user/897/files/8e40a846-9ae5-42e5-929a-4f974bd13a25)


     > The following settings can be used to download the solution item
     >
     >**Output Folder**: The path to the folder on disk to be used for saving item parts. Folders and files will be written here. If saving to a repo, select the root folder.  
     >**Item Id**: Specify the Item ID of the Solution Item Template. Deployed Solutions cannot be downloaded by this tool.  
     >**Overwrite Released Templates**: For Testing Only. This will overwrite all downloaded templates so you can easily use a git client to compare changes. After comparing, the changes need to be discarded and the tool rerun without this setting.  
     >**Solution Contents**: The items to download. Items with detected changes based on last modified timestamps or detected as new will automatically be selected. See below for further information on this section. 

### About the Solution Contents Section
The Solutions Contents Section is integral to updating your solution and ensuring your downloads work correctly. This section will show all the templates associated with the solution you wish to download. If you are downloading a new solution, by default nothing will be checked. This is expected behavior and will still download everything. 

The auto-selection of items to download are based on the last modified timestamp. If you have items automatically selected that aren't being updated or created, ensure they aren't selected when you run the tool. Inadvertent changes to a template can occur during Solution creation -- ensuring that only items you need to download are checked will keep everything working smoothly. 

Selecting a template to download indicates to the tool that it has changes or is new and will require a new ID. A new ID will only be generated if the existing template on disk is flagged as released. If a new ID is generated, the tool will walk any upstream dependencies and generate new IDs as needed. If an item accidentally has been flagged, duplicate items will be generated in your local repository and when deployed will not reuse content correctly. 