Upcoming releases
* Enterprise 11.5 on May 22nd
* AGOL and Enterprise 11.5 on July 2nd

To assist with your active development work and planning when you need to make changes to your solution, below are the key milestones and branches you will use for these releases.
 
**Now - May 7th (Enterprise 11.5 Cert/Dev Complete)**
The master branch will be used for changes that are going into May Enterprise 11.5 and July AGOL release.
 
Anything checked in during this time will be released in the May Enterprise 11.5 release if that solution is in the manifest for Enterprise. You should only check in changes for solutions that are not in the Enterprise manifest or changes that are planned to go out in the Enterprise 11.5 release on May 22nd.
 
**May 8th - Jun 11th (Holistic Complete)**
On March 8th we will turn of the automatic Enterprise build, tag the master branch, and create a release for Enterprise 11.5. This will be the official 11.5 May release. We will then create a release/enterprise-11.5 branch from master.
 
The master branch will be used for changes going into the July AGOL release. The release/enterprise-11.5 branch will be used for changes going into the July Enterprise 11.5 release.
 
Anything checking in to master during this time will be released in the July AGOL release. These changes will not automatically be added to the July Enterprise 11.5 release. If you want these changes to also release in the July Enterprise 11.5 release you need to indicate in your PR that the changes apply to Enterprise 11.5 release. The reviewer who merges the PR will cherry pick the changes into the release/enterprise-11.5 branch. 
 
**Jun 12th - June 16th (Release Candidate Complete)**
On June 13th we will create a release/agol-2025-07 branch from master.
 
The release/agol-2025-07 branch will be used for changes going into the July AGOL release. The release/enterprise-11.5 branch will continue to be used for changes going into the July Enterprise 11.5 release.
 
Changes to either the release/agol-2025-07 or release/enterprise-11.5 branches will need RAD approval. If you want changes in July AGOL and Enterprise 11.5 release you will need to submit a PR against the release/agol-2025-07 branch and indicate the changes apply to Enterprise 11.5 release. The reviewer who merges the PR will cherry pick the changes into the release/enterprise-11.5 branch.