                                  ## ## ##    ENO8 QA Process  ## ## ## 

ENO8 QA Process should be followed by all teams (Dev & QA) and below are the Key Items for same:-

**Jira Bug / Issue reporting:**

Jira as we all know is used for bug tracking, issue tracking, and project management. For QA team below fields should be filled for very BUG they report:

* Project - Project Name

* Issue Type - BUG

* Summary: Summary Should describe the Bug in one liner.

* Description: This field should contain 3 Sub Fields:

  a. Step To Reproduce

  b. Expected Result

  c. Actual Result

* Fix Version/s: This field should be always filled by the developer, When they move the ticket to QA for testing.

* Priority: By default it should be Medium , It should be changed by scott or By Nikhil Based on client expectation.
Labels: Use Label as "iOS" if the ticket is related to iOS , "Android" if ticket is related to Android and "Eno8Web" if ticket is related to Eno8 Website.

* Environment: It should have detail for Device Names and OS version running on Test Device, If we are using Emulator or simulator then Should contain the details of Emulator/Simulator.

* Attachment: For Non-Functional Bugs i.e. Related to UI it's mandatory to attach Screenshot, For Functional Defects it's mandatory to attach Device logs and Screenshot of the error displayed.

* Affects Version/s - Current version of the build under test.

* Linked Issues - 

  a.If due to the Bug we are reporting, Some other Bug or Task if blocked for testing, Then select "Blocks" followed  by "Issue Ids" which are blocked.

  b.If the bug we are reporting is found during the testing or some other Bug then select "Is Caused By" followed by "Issue Id" which we were testing.

* Sprint- We should select the current Sprint name under this.

**Comments on Story and Bug:**

* When ever developer sends a Story for QA , They should describe the Application functionalities implemented or affected due to the work done on story under comments and also the screenshot .
* When QA is Blocked on a ticket due to following reasons (Credentials required, Not enough detail on ticket for QA to understand what to test ) they should raise flag and comment on the ticket CC. to Developer.
* If the issue is tested and is failed, So Tester have to again attach Screenshot and logs and comments before sending it to In-Progress
* If the issue is tested and it is passed , then Comments should describe what all you tested like "I have tested the Issue on This Build (Dev/Prod) and i have tested these functionalities(Functionalities) and on These Devices(Device OS )".
* If there is any Jira issue sent to DEV for reproducing and if they are not able to reproduce and hence no fix was made from your side ticket should not move to QA and also if they want QA to help Dev in reproducing the issue they should add comment tagging QA they need help from in Comment.

