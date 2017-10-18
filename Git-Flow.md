CopperMobile has a standardized process for working with Git to ensure understanding across the organization. 

CopperMobile uses a Git flow based on Vincent Driessen's A Successful Git Branching Model. Here are the fundamental principals of CopperMobile's unique flavor of Git Flow:

* All development happens on a feature branch

* The develop branch contains QA ready, well tested code. The source code in develop must compile, and all tests must always pass. - you cannot break the build!

* Release branches are used for release candidate code

* Release code is merged into the master branch

* All releases from master are marked in repository with git tags indicating the release number

* All merges to the develop branch are made via pull requests, but only after a rebase from develop branch

* Git Flow refers to the system of branching used to manage codelines within Git. The following diagram shows the relationship between the various branch types involved in a well defined Git Flow:

![](https://dl.dropboxusercontent.com/u/32232546/71918B0C-D37F-466C-BBA6-1D5C1CD2DC1F.png)

**Develop Branch**

Every repository will have a develop branch for each codeline in active development that contains the most recent code pushed by devs. All CI and QA builds produced during active development should be built from the develop codeline. 

Active development should never take place on the develop branch. The develop branch will always contain “test ready” code that can be delivered to QA without breaking the build or functionality.

It is only OK to work directly on the develop codline if you are the only developer working on that codeline or if the changes are very minor. Otherwise, development should occur on a feature branch which is merged into develop (via Github Pull Requests.) once it's done and tested.

**Feature Branches**

When development begins on a task, story, or defect, a new feature branch is created. Multiple developers may work on the same feature branch and developers may even cut sub-feature branches as required and then use git pull requests to merge into the main feature branch. Feature branches should be pushed to github frequently to reduce risk of data loss on developer’s system. Also, frequent commits to feature branch allows easy experimentation and roll-backs. Clean up old feature branches occasionally (branch timestamp helps).

Feature branches are named by: feature/<username>/<yymmdd>-<ticket>-<description>
Example: feature/sjehutch/130206-WW-1234-FixedCrashOnMenu

**Release Branches**

Once code in the develop branch is deemed ready for release, the Tech Lead might request a code freeze and cut a release branch. Once the release branch has been cut, development on future features can continue on the develop branch. The newly cut release branch should never contain any feature development-- Only bug fixes targeted for the release can be committed to the new release branch. Once the release branch is deemed ready for production, it will be merged into Master.

Release branches are named by: Release-x.y
Example: Release-0.5

The number x.y are the first two digits as per the release numbering convention defined under Development Standards. Obviously the build number (3rd digit) is not relevant for the release branch (as multiple builds may get generated off that same release branch).

**Hotfix Branches**

If a hotfix to a release in production is needed, branch from the release tag on master and add only the changes requested for that hotfix. If the needed fix was already in develop, it can be merged into the hotfix release branch. If the fix is committed directly to the hotfix release branch, it must eventually be merged back into develop. Either way, the change must be merged into master and tagged once the final release is built and deployed.

**The Master Branch**

Once a production release candidate build has been produced, it is now necessary to maintain the master branch. The master branch will contain the latest code in production. All updates to the master branch occur by merging from a release branch. Each release candidate is tagged on the master branch so that the release branch can be removed.

CopperMobile Git Flow Best Practices follow a merge always policy.