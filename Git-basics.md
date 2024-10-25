## What is Git?
Git is a free, open-source version control system that allows developers to track changes to their code over time. It's the most popular version control system in the world and is considered the modern standard for software development. Here are some features of Git: 

1. **Distributed**: Each developer has a local copy of the project's codebase, which is a complete version control repository. This allows developers to work offline or remotely. 
1. **Branching**: Developers can create copies of their source code, called branches, to work on in parallel. 
1. **Merging**: Developers can combine the histories of two branches into one. 
1. **Reverting**: Developers can easily undo changes and revert to an earlier version of the code. 
1. **Pull requests**: Teams can use pull requests to collaborate on branches and review each other's code. 

## Git Terminology
Understanding these terms will help you navigate and utilize Git effectively.

| Term | Description|
| --------------- | --------------- |
| Repository (Repo) | A storage space for your project, which can contain files, folders, and the entire history of changes. | 
| Remote   | A version of the repository that is hosted on the internet or another network. | 
| Clone    | A copy of a repository that is downloaded to your local machine. This allows you to work on the project offline. | 
| Commit   | A snapshot of your changes. Each commit has a unique ID and includes a message describing the changes. | 
| Branch   | A parallel version of the repository. It allows you to work on different features or fixes without affecting the main codebase. |
| Merge    | The process of combining changes from different branches. This can create a new commit that includes changes from both branches. |
| Clone    | A copy of a repository that is downloaded to your local machine. This allows you to work on the project offline. |
| Pull     | Fetching changes from a remote repository and merging them into your local branch. |
| Push     | Sending your committed changes from your local repository to a remote repository. |

## What is GitHub?
GitHub is a web-based platform that allows developers to store, share, and collaborate on code. It uses Git software, providing the distributed version control of access control, bug tracking, software feature requests, task management, continuous integration, and wikis for every project.

## What is GitHub Desktop?
GitHub Desktop is a graphical user interface (GUI) application that simplifies the process of using Git and GitHub for version control. It is designed to make it easier for developers to manage their repositories without needing to use command-line tools. We will use GitHub Desktop in the workflows described in this wiki.

## Github.com vs Devtopia
* [Github.com](https://github.com/) is the cloud/SAS implementation of Github. We have 2 organizations on Github.com.
  * [Esri](https://github.com/Esri/): Intended for public repositories.
  * [ArcGIS](https://github.com/arcgis/): Intended for private repositories.
* [Devtopia](https://devtopia.esri.com/) is our implementation of Github Enterprise.
  * Managed by Esri and updated regularly.

## Basic Git workflow using GitHub Desktop
A basic Git workflow is a process that developers follow to manage changes in their codebase using Git. We use this workflow the majority of time when making changes to our solution items. The rest of the wiki will go into more details on each step but this is intended to give at a high level the process for making changes in the repo.

1. **Clone the Repository**
   - Open GitHub Desktop and click on "File" > "Clone Repository."
   - Select the repository you want to clone from your GitHub account and click "Clone."
2. **Create a New Branch**
   - In GitHub Desktop, click on the "Current Branch" dropdown.
   - Select "New Branch," enter a name for your new branch, and click "Create Branch."
3. **Make Changes**
   - Open the local repository folder on your computer and edit the files as needed. This could involve adding new features, fixing bugs, or making improvements.
4. **Stage Changes**
   - Return to GitHub Desktop. You will see the changed files listed in the "Changes" tab.
   - Review the changes and select the files you want to stage by checking the boxes next to them.
5. **Commit Changes**
   - In the "Summary" field, enter a brief description of the changes you made.
   - Click the "Commit to <branch-name>" button to save your changes.
6. **Pull Latest Changes**
   - Before pushing your changes, click on the "Fetch origin" button to check for any updates from the remote repository.
   - If there are updates, click "Pull origin" to merge the latest changes into your branch.
7. **Resolve Conflicts (if any)**
   - If there are merge conflicts, GitHub Desktop will notify you. Click on the conflicted files to resolve them manually in your text editor.
   - After resolving conflicts, return to GitHub Desktop, stage the resolved files, and commit the changes.
8. **Push Changes**
   - Once everything is up to date and conflicts are resolved, click the "Push origin" button to send your changes to the remote repository.
9. **Create a Pull Request**
   - Go to your repository on GitHub or Devtopia in your web browser.
   - You will see a prompt to create a pull request for your recently pushed branch. Click on "Compare & pull request."
   - Fill in any additional details and click "Create pull request."
10. **Review and Merge**
    - Collaborate with your team to review the changes. Once approved, you the pull request can be merged into the main branch directly on GitHub or Devtopia.
