After your Solution Item has been downloaded and everything is working correctly, it will need to be checked into the Solutions Item repository. This workflow assumes you have already connected to the Solution Items repository with a desktop git client such as GitHub Desktop or Source Tree and downloaded the Solution Item. 

**Before checking in your solution item, ensure any gallery images you want to include have been added to the resources folder and the item.json has been updated. See [Local Edits](https://devtopia.esri.com/WebGIS/solution-items/wiki/Local-Solution-Item-Editing) for further instructions on updating this file.**  

## Commit local changes
1. Open GitHub Desktop and from the **Current Branch** dropdown ensure your local branch your created previously when [downloading the solution item](../wiki/Download-solution-item) or making [local edits](../wiki/Review-and-make-local-edits) for example fox/citizen-problem-reporter-3.0.

2. 

2. Change your branch to match your personal branch Ex: andy/Emergency-Debris-Management
3. Review the files you’ve downloaded to ensure everything is correct. Keep an eye out for the following:

> * Correct images in the resource folders
> * Correct descriptions (no HTML present, matches documentation)
> * Correct Tags
> * Correct Categories
> * Correct Solution Version
> * Correct Solution ID (matches documentation)
> * Solution name is added to the manifest.json file under the appropriate platform (ArcGIS Online and\or ArcGIS Enterprise).
> Updating the manifest.json only has to happen the first time you check something into the build.

5. Commit the changes to your branch. 

>GitHub Desktop:
>* Provide Summary and Description of changes (bottom left of UI)
>* Click “Commit to <Branch Name>”  (bottom left of UI)
>* Click “Publish Branch” or “Push Origin” (top left of the UI, this will change if the branch is already present in the repo)
>
>Source Tree:
>* Repository > Push

6. Navigate to the repository in devtopia: [https://devtopia.esri.com/WebGIS/solution-items ](https://devtopia.esri.com/WebGIS/solution-items)
7. Select the “Pull requests” tab
8. Click “New Pull Request”
9. Change the base to match the branch selected in step 2 (ex agol-2021-11) and the compare to the branch you created (ex: andy/Emergency-Debris-Management)
10. Create the pull request and assign it to Andy Shoemaker and Chris Fox

## Push changes to remote branch

## Submit a pull request
