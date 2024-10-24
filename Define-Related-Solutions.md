## What are Related Solutions?

Related Solutions will help customers discover other Solutions they may be interested in deploying. It will help increase the discoverability of our different Solutions.

Related Solutions can be defined for any new or existing solution items. For users who have deployed your Solution, these should be Solutions that either reuse items from your solution, or that you deem relevant to the same industry / workflow / audience.

Here's an example of Solutions that are related:
* Election Outreach
* Election Management
* Election Results

## Where are Related Solutions displayed?

If a Solution has Related Solutions, these will be shown to users in two locations:

1. In the ArcGIS Solutions gallery preview card, under the `You may also like` section.
![YouMayAlsoLike](https://devtopia.esri.com/storage/user/3259/files/90713c59-dbc2-4b42-bbfb-8e0bd129e353)

2. When the user is logged into their organization and has deployed at least one Solution which has related solutions defined, then the `Suggested for you` filter option is available in the gallery. Which items are listed here will depend on the Solutions the user has already deployed.
![Suggested4U](https://devtopia.esri.com/storage/user/3259/files/11364c60-6b6c-4cf2-a6d1-cd4ef5710f97)


## How to define Related Solutions

As the Solution creator, you will need to define which - if any - Solutions can be related to yours.
Before the release, you can add and remove related solutions defined for any new or existing solution items.

This step is best completed while performing local edits to your solution items and before you upload them for testing.

**Steps:**
1. Determine which solutions you'd like to define as related.
2. Open your desktop Git Client
3. Change your branch to match your personal branch _Ex: andy/Emergency-Debris-Management_
4. Open ArcGIS Pro and connect to the “solution-items” folder generated when downloading the repo.
5. Expand the “src” folder
6. Open the “Define Related Solutions” geoprocessing tool from the `SolutionItemTools.pyt` toolbox.
7. Choose the folder for your Solution.
8. From the Related Solution Items dropdown, choose one or multiple solutions to be defined as related.

![DefineRelated](https://devtopia.esri.com/storage/user/3259/files/b2acddf8-5dc0-4809-9442-5833cdfcf131)

9. Click Run.
10. Once the tool is complete, review the changes to the item.JSON before committing them to your branch. The `relatedSolutions` property should have been added with the IDs of the solution items you've defined.

![RelatedSolutions_JSON](https://devtopia.esri.com/storage/user/3259/files/f2a29539-47ea-48f0-84d5-069f1c093fb6)

11. To make any changes to the related solutions defined, repeat from step 6 and amend which solutions are listed under the Related Solution Items dropdown.