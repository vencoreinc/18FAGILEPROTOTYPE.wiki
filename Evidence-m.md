![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####m. Setup or used configuration management

Team Foundation Server (TFS) was used to plan, manage and track the development of the project. Work items, such as stories and tasks were created, reviewed and assigned within TFS. Developers generated and modified code based on the pulled work items, and committed the code into the repository on GitHub.
Those testing the application logged any issues in TFS. The team members then assigned issues to themselves based on the prioritized list of issues and resolved them.  Those resulting in changes to the application were updated and returned for confirmation and closure.  

Each commit to GitHub triggered a build in Jenkins Continuous Integration (CI). Jenkins CI is an automated Continuous Integration server, which was administered and managed by the Configuration Management team. Each successful build in Jenkins CI triggered the suite of unit testing, deployment, and integration testing. Successful builds were baselined through the use of Git tags, which were automatically created in GitHub as part of the build. Each tag relating the code to a specific build, and each build to a list of changes.  Each successful build also packaged the application for final release.

* GitHub Repository used for Prototype
![Github Repository] (https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-m/Evidence-M-1.png)


* Product Backlog showing User Stories
![Evidence-M-2](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-m/Evidence-M-2.png?raw=true)


* Kanban Board used to track new, active, resolved, and closed User Stories
![Evidence-M-3](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-m/Evidence-M-3.png?raw=true)


* Team Velocity Chart
![Evidence-M-4](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-m/Evidence-M-4.png?raw=true)
There were a total of 10 sprints with most sprints having an average velocity of 20. In Sprint 7, the velocity was less at 12, than other sprints due to the project scale down for the expected delivery at the original due date, and the resultant re-energizing of the team. This led to generation of additional user stories and incorporating them in the product backlog.   