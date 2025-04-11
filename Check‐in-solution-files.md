This topic assumes that you have made already changes to files in your local repository either by [downloading a solution-item](../wiki/Download-solution-item) or [making local edits](../wiki/Make-local-edits). When you have tested and verified your changes you can follow the steps below to check-in your changes to include them in a given release.

> Before checking in your solution item run the [Solution Health Check](../wiki/Helpful-tools#Solution-health-check) tool and resolve any errors and warnings (optional) reported by the tool.

## Commit local changes
A commit in Git is a snapshot of changes made to a repository at a specific point in time. It represents a saved state including any modifications to files or directories. Each commit has a unique identifier, a message describing the changes made, and a pointer to the previous commit, forming a chronological history of changes. Here is how you can commit changes to your local repository:

1. Open GitHub Desktop and from the **Current Branch** dropdown ensure the local branch you created previously when [downloading the solution item](../wiki/Download-solution-item) or making [local edits](../wiki/Make-local-edits) is selected, for example fox/citizen-problem-reporter-3.0.

1. From the **Changes** tab review the the new, deleted and modified files and ensure all the files you want to include in the commit are checked on. These are your staged changes for the commit.

1. Below the list of staged changes, you will find the Summary field to enter a commit message. Describe the changes you made in a clear and concise manner.

1. Click the **Commit to _branch_** button.

You can add multiple commits to your branch. This is helpful when you are making different specific changes to your solution. For example you might make a commit resolving an issue for a Dashboard and then another commit to update gallery images in your solution. Separating changes into multiple commits make it easier to go back to a specific change and potentially revert or undo it if it causes a problem.

> It is possible to undo commits to undo the change prior to pushing to the remote branch. Once you push to remote this is no longer possible.

## Push changes to remote branch
Pushing changes to a remote branch in Git involves sending your committed changes from your local repository to the remote repository on a server, for example GitHub or Devtopia. This allows you to share your work with others and collaborate on projects. It also backs up your changes in case anything were to be removed or deleted on your local machine. Here is how you can push changes to your remote repository:

1. Open GitHub Desktop and from the **Current Branch** dropdown ensure the local branch you committed local changes to is selected, for example fox/citizen-problem-reporter-3.0.

1. If your branch doesn't already exist in the remote repository, click the **Publish branch** button. This will create the branch on the remote repository and push your commits to the branch.

   If the branch already exists in the remote repository, click the **Push origin** button. This will push the commits from your local branch to the remote branch.

1. Browse to the [branches in the solution-items](../branches) repo and search for your branch. 

This branch now has your changes saved and others can view and collaborate on the changes. To make additional changes you can add additional local commits and push the changes to the remote branch.

> You will be unable to push changes to the master branch or any release branches as these branches are protected.

## Submit a pull request
A Pull Request (PR) is a way to propose and discuss changes to a codebase. It allows you to show what you've changed, explain why the changes were made, and ask to include those changes in the main code. It's a formal process for collaboration and ensuring quality before merging code. We use pull requests to review changes before they are committed to the master or release branches. Here is how you can submit a pull request:

1. Browse to the [branches in the solution-items](../branches) repo and search for your branch that contains changes you would like to merge into another branch. 

1. Click the **More options** `...` button next to your branch and select **New pull request**.

1. Ensure the base branch matches the branch you want to merge the changes into, for example master.

1. Add a title for your pull request providing a brief description of the changes being made.

1. If the changes are to add a new solution or update the version of a solution do the following:

   1. Click the **Preview** tab.

   1. Click the New Solution or New Version template to pre-populate the description with a list of requirements for the pull request.

   1. Ensure all the checklist items are completes as part of the pull request, populate the target environments for the change, and describe any items that are reused as part of the solution.

   > It is easiest to check on the checklist items after the Pull Request is submitted. Take note of all the checklist items and fix any items that are missing before submitting the PR. You can then check on the items after submitting the PR.

1. If not using a template for a new solution or version update, delete the existing text and then provide a description of the changes and the solutions that are impacted.

1. Click **Create pull request**.

At this point the PR is ready for review. Reviewers will inspect the changes and may request additional changes prior to merging the PR. To make additional changes you can follow the same steps as described above: make local changes, commit changes to your local branch, push commits to the remote branch. Additional commits added to the remote branch will automatically be added to the PR, there is no need to resubmit the PR. Add a comment to the PR when you have added the requested changes.

Once the reviewers approve the PR they will merge into the branch and your changes will now be available in that branch for a given release.

