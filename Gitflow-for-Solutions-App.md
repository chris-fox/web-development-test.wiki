There are 3 git repos required to build the ArcGIS Solutions app for ArcGIS Online and Enterprise. To better manage our releases, ensure consistency in the build process, and allow us to hotfix previously releases we have come up with a gitflow described below for each repo:

[Solution Items](https://devtopia.esri.com/WebGIS/solution-items/)
* Active development will occur in the master branch and builds run from this branch.
  * https://dev.arcgis.com/ (ArcGIS Enterprise), 
  * https://devext.arcgis.com, 
  * https://qaext.arcgis.com/, 
  * https://www.arcgis.com (Test org/user/group)
* At code freeze create a new branch following the conventions **release/agol-YYYY-MM** or **release/enterprise-X.X**
* Only bug fixes in the release branch and builds now run from this branch.
* At release for Online, we run a build to the Release org/user/group in https://www.arcgis.com.
* Just after release run the following repo cleaner tools.
  * Clean Unused Templates - Removes any templates no longer referenced by any solution.
  * Flip All Templates to RELEASED - Flips the release flag on every template in the repo.
  * Repair Solution README - Update each Solution README.md file based on templates listed in data.json file.
  * Clean Related Solutions Lists - Clean out invalid solution IDs in relatedSolutions property of all Solutions.
* Last commit on the release branch is the Release. 
  * Tag the commit following the pattern **agol-YYYY.MM** or **enterprise-X.X** and create a Release with the name **ArcGIS Online MMM YYYY** or **ArcGIS Enterprise X.X**.
* Merge into master and keep the release branch open.
* If we need to create a patch for Online or Enterprise:
  * Create a branch following the conventions **patch/agol-YYYY-MM.X** or **patch/enterprise-X.X.X** from the release branch.
  * Once finalized, make sure to clean unused templates and flip release flags, and then merge the patch branch into the release branch.
  * Delete the patch branch.
  * The merge commit into the release branch gets a tag **agol-YYYY.MM.X** or **enterprise-X.X.X** and a release **ArcGIS Online MMM YYYY Patch X** or **ArcGIS Enterprise X.X.X**.
  * Only merge to master if the fixes should carry forward.

[ArcGIS Solutions App](https://github.com/ArcGIS/solution-deployment-app)
* Active development will occur in the develop branch and builds run from this branch.
  * DevEXT
  * ec2/appdev
  * Enterprise
* At string freeze/code freeze create a new branch following the conventions **release/agol-X.X** or **release/enterprise-X.X**
* Only bug fixes in the release branch and builds now run from this branch.
* Last commit on the release branch is the Release. 
  * Tag the commit following the pattern **agol-X.X** or **enterprise-X.X** and create a Release with the name **ArcGIS Online X.X** or **ArcGIS Enterprise X.X**.
  * For ArcGIS Online, we should wait until the final patch is released before applying the tag and creating the release.
  * For ArcGIS Online, build to ec2/app.
* Merge into master and develop and keep the release branch open.
* If we need to create a patch for Online or Enterprise:
  * Create a branch **patch/agol-X.X.X** or **patch/enterprise-X.X.X** from the release branch.
  * Last commit released with patch gets a tag **agol-X.X.X** or **enterprise-X.X.X** and a release **ArcGIS Online X.X.X** or **ArcGIS Enterprise X.X.X**.
  * Only merge to develop if the fixes should carry forward. Don't merge to master directly.
  * Keep the patch branch open.

[Solution.js](https://github.com/Esri/solution.js)
* Active development will occur in the develop branch and builds run from this branch.
  * DevEXT
  * ec2/appdev
  * Enterprise
* At string freeze/code freeze create a new branch following the convention **release/X.X.X**.
* Only bug fixes in the release branch and builds now run from this branch.
* Last commit on the release branch is the Release. 
  * Tag the commit following the pattern **X.X.X** and create a Release with the name **vX.X.X**.
  * We will know which version of solution.js that went out with the solutions app via the package.json file.
  * For ArcGIS Online, we should wait until the final patch is released before applying the tag and creating the release.
* Merge into master and develop and keep the release branch open.
* If we need to create a patch for Online or Enterprise:
  * Create a branch **patch/X.X.X** from the release branch.
  * Last commit released with patch gets a tag **X.X.X** and a release **vX.X.X**.
  * Only merge to develop if the fixes should carry forward. Don't merge to master directly.
  * Keep the patch branch open.