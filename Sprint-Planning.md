Sprint planning is a session where the UX architect, technical architect and/or the project manager present the highest priority user stories to the construction team along with supporting documentation. This material should have been covered during sprint 0, but is now repeated as a refresher so that the next sprint can be planned in detail. 

The UX architect, technical architect and/or the project manager play the role of the Product Owner in the standard scrum agile process.

A good overview of sprint planning can be found at Sprint Planning from Mountain Goat Software [here](http://www.mountaingoatsoftware.com/agile/scrum/sprint-planning-meeting)

For a simple step by step explanation, look at Sprint Planning Checklist [Here](http://www.leadingagile.com/2012/08/simple-cheat-sheet-to-sprint-planning-meeting/)

Sprint planning session should not be longer than 4 hours (2 hours for S-M, and 4 for L+)

Sprint definition will not change once the team accepts the workload


***

**Sprint Planning Exit Criteria**

1. Detailed tasks written for each user story (ie- not “code”, or “implement story”)

2. Story point estimation for each story - validated or revised

3. Differences in effort from original estimations should be recorded by TM

4. Assignments, and time estimations for each task

5. Technical lead and project manager review sprint definition and accept workload, and stories based on overall project goals and development capacity


***

**Overview**

User stories are used to organize requirements into manageable segments of work within an agile project. During sprint 0 and again during sprint planning, the user stories should be reviewed against design artifacts such as the wireframes and technical design until the construction team understands the functionality to be developed.

Each user story should be decomposed into a set of one or more technical tasks that are required to complete the user story.


***


**Story Points**

User Stories are estimated using story points. Story points follow a Fibonacci sequence:

0,1,2,3,5,8,13,21

In the purist sense, the numbers simple denote relative complexity, e.g. a 3 is harder than a 2, but easier than a 5.

In reality, a developer should be able to complete either a 3 or 5 point user story in a single day, depending on his skill level.

The number of story points a team can close in a sprint defines their velocity.

Stories that have points of 13 or higher need to be decomposed into more granular user stories. These are known as Epics.


***


**How many man hours is a story point?**

A lot of people want to map story points to man hours or vice versa. In a strictly agile process, this is not possible or desirable. But we live in the real world and having some base guidance here help keep everyone on the same page and provides a common currency for story points.

Our plans on having a senior developer complete between 12 and 15 story points in a 5 day sprint. Junior and mid level developers are expected to complete fewer story points, usually 6 -8 and 8 - 10 respectively. If we assume a developer is working on new features for 3+ days during a 5 day sprint, a story point becomes roughly 2 man hours. And this hold true pretty well for stories with story points of 8 or lower. However, a 13 is not 1.75 times an 8 - the risk and uncertainly go up significantly at 13 and go through the roof at 21, so the time correlation starts to break down. That is why we want user stories of 8 or lower during sprint planning.

So a rough guideline for a senior developer:

* 1 point = 2 hours
* 2 points = Half a day
* 3 points = More than half a day
* 5 points = One day or a bit more
* 8 points = 2 days
* Beyond that - I don't know!


***

**Where do User Stories come from?**

There is usually a set of User Stories in the SOW and/or the Technical Design for a project. These are normally at the level of Epics. Prior to sprint 0, the Product Owner (this is usually the Project Manager or a combination of PM and Technical Architect) needs to decompose the Epics into more granular User Stories that can be used to manage the project development process. The following video on creating and estimating user stories explains how best to do this.

**Keys to this process:**

* Architect is responsible for producing User Stories
* Architect works with UX as required
* UX approves User Stories prior to sprint 0 starting
* Design Walkthrough Session
* Conducted early in Sprint 0
* Design is presented to the Construction Team
* Each User Story is explained using
* Wireframes
* Technical Design
* User Stories are accepted by Construction Team
* Team Lead loads User Stories into Jira
* Sprint 1 Planning Session can now occur

Planning Poker is the process by which the development team all specify their opinion on the story points for a given user story without. Each developer needs to submit their estimate without knowing anyone else's estimate so they are not influenced. If the values are the same or close, an agreed upon value can be arrived at quickly, otherwise further clarification and/or discussion is required followed by a revote.

If there is a moderator who is not voting, the easiest way for this to happen is for each developer to skype their vote to the moderator.

If you want to get more sophisticated, try this planning poker site] [Here](https://www.planningpoker.com/)


Tech leads will ensure that the team commits to completing stories as per the schedule. If required, the tech lead will assign a target date for each story and ensure that they are done by then throughout the sprint. This will help monitoring the burn-down of story points though out the sprint and take corrective actions as appropriate. The tech lead will ensure an even burn down rate through the sprint.