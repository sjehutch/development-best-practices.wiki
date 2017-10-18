* Every repository should have a develop branch for each codeline in active development that contains the most recent code pushed by the development team. All development and QA builds produced during active development should be built from the develop codeline. Active development should never take place on the master branch.

* If something gets pushed to develop that breaks the build, it must be fixed immediately as the highest priority item on the team's plate. There should be a CI build in place that kicks off on each push, runs any existing unit tests, optionally runs a static code analysis tool such as OCLint or Sonar, and emails success or failure to the entire construction team. This is not a QA build. Its primary purpose is to ensure the build has not been broken and that unit tests continue to pass.

* It is sometimes OK to work directly on the develop codeline if you are the only developer working on the project or if the changes are small. Normally, development should occur on a feature branch which is merged into develop when it is done and tested using a pull request (enabling peer code review). The feature branch needs to be pushed to the repository to do the pull request. Once the merge to develop is complete, the feature branch can be deleted.

* Commits should be done for each unique piece of work. Do not include the fixes for multiple defects in a single commit. Feature work can be added incrementally in a series of commits that add complete, functioning capabilities to the code (instead of waiting for the entire feature). This is known as incremental development and is key to the agile process. 

* It is excellent practice to include the Jira User Story or Defect ticket ID in the comments for a commit.

* QA builds should be kicked off manually once the develop branch contains the desired changes, upon request by the QA team, or at the end of each day, whichever comes first. The defects or features added are then moved from Dev Complete to Awaiting Review in Jira. These builds are distributed to QA for testing. QA builds should be supplied at least once per day during a sprint.

* By default, QA builds come from the develop branch, but once the app is in production, it may be necessary to create a QA build from a release branch. The jenkins job for the QA build must prompt for the desired branch.

* The team may elect to tag QA builds so if future development destabilizes the develop codeline, it can easily be returned to a known stable point.

* Once production release candidate builds need to be produced, it is necessary to maintain the master branch. The master branch should contain the codeline currently deployed in production. The master branch is maintained solely by merging release branches into it. It is never updated by any other means.

* A release branch should be created from the develop codeline when a release is being readied to send external to Your Group - either to an external QC team or production (i.e. the app store). A QA build should be created from the release branch and tested, either in QA or a staging environment. Once it passes QA, a build should be produced for the target environment using that same release branch.

* Every release that is a potential production candidate is built from a release branch. Once the the release is in production (or QC) the release branch is merged into master and master is then tagged with the release number. At this point, the release branch can be deleted, since it can always be recreated from the tag on master. Tagging release candidates is mandatory.

* If a hotfix to a release in production is needed, branch from the release tag on master and add only the changes requested for that hotfix. If the needed fix was already in develop, it can be merged into the hotfix release branch. If the fix is committed directly to the hotfix release branch, it must eventually be merged back into develop. Either way, once the fix is in production, the hotfix branch must be merged into master and tagged with the release number.

* It is only valid to have more than one development codeline if a major refactoring is occurring that will make merging and/or rebasing impossible. In this case, every change to the legacy codeline needs to be analyzed to see if it is still relevant for the new codeline, and then implemented directly into the new codeline branch. This will require distinct Jira tickets for each codeline to properly track the change through QA.