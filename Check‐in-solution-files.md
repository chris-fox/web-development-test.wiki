After your Solution Item has been downloaded and everything is working correctly, it will need to be checked into the Solutions Item repository. This workflow assumes you have already connected to the Solution Items repository with a desktop git client such as GitHub Desktop or Source Tree and downloaded the Solution Item. 

**Before checking in your solution item, ensure any gallery images you want to include have been added to the resources folder and the item.json has been updated. See [Local Edits](https://devtopia.esri.com/WebGIS/solution-items/wiki/Local-Solution-Item-Editing) for further instructions on updating this file.**  

## Commit local changes
A commit in Git is a snapshot of changes made to a repository at a specific point in time. It represents a saved state including any modifications to files or directories. Each commit has a unique identifier, a message describing the changes made, and a pointer to the previous commit, forming a chronological history of changes. Here is how you can commit changes to your local repository:

1. Open GitHub Desktop and from the **Current Branch** dropdown ensure your local branch your created previously when [downloading the solution item](../wiki/Download-solution-item) or making [local edits](../wiki/Review-and-make-local-edits) is selected, for example fox/citizen-problem-reporter-3.0.

2. From the **Changes** tab review the added, removed and updated files and ensure all the files you want to include in the commit are checked on. These are your staged changes for the commit.

3. Below the list of staged changes, you will find the Summary field to enter a commit message. Describe the changes you made in a clear and concise manner.

4. Click the **Commit to _branch_** button.

You can add multiple commits to your branch. This is helpful when you are making different specific changes to your solution. For example you might make a commit resolving an issue for a Dashboard and then another commit to update gallery images in your solution. Separating changes into multiple commits make it easier to go back to a specific change and potentially revert or undo it if it causes a problem.

## Push changes to remote branch
Pushing changes to a remote branch in Git involves sending your committed changes from your local repository to the remote repository on a server, for example GitHub or Devtopia. This allows you to share your work with others and collaborate on projects. It also backs up your changes in case anything were to be removed or deleted on your local machine. Here is how you can push changes to your remote repository:

1. Open GitHub Desktop and from the **Current Branch** dropdown ensure your local branch you committed local changes to is selected, for example fox/citizen-problem-reporter-3.0.

2. If your branch doesn't already exist in the remote repository, click the **Publish branch** button. This will create the branch on the remote repository and push your commits to the branch.

   If the branch already exists in the remote repository, click the **Push origin** button. This will push the commits from your local branch to the remote branch.

3. Browse to the [branches in the solution-items](../branches) repo and search for your branch. 

This branch now has your changes saved and others can view and collaborate on the changes. To make additional changes you can add additional local commits and push the changes to the remote branch.

> You will be unable to push changes to the master branch or any release branches as these branches are protected.

## Submit a pull request
Pushing changes to a remote branch in Git involves sending your committed changes from your local repository to the remote repository on a server, for example GitHub or Devtopia. This allows you to share your work with others and collaborate on projects. It also backs up your changes in case anything were to be removed or deleted on your local machine. Here is how you can push changes to your remote repository:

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