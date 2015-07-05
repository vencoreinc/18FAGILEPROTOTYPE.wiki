![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####m. Setup or used configuration management

Team Foundation Server (TFS) was used to plan, manage and track the development of the project. Work items, such as stories and tasks were created, reviewed and assigned within TFS. Developers generated and modified code based on the pulled work items, and committed the code into the repository on GitHub.
Those testing the application logged any issues in TFS. The team members then assign issues to themselves based on the priority of the issues reported and resolve them.  Those resulting in change to the application were updated and returned for confirmation and closure.  
Each commit to GitHub triggered a build (a.k.a continuous integration), we utilized Jenkins for Continuous Integration.  An automated Continuous Integration server, which was administered and managed by the Configuration Management team, upon each successful build triggered the suite of unit testing, Deployment and integration testing. Each successful build was also baselined through the use of Git tags, which were automatically created in GitHub for each successful build. Each tag relating the code to a specific build, and each build to a list of changes.  Each successful build also packaged the application for final release.

•	GitHub Repository  used for Prototype
 
![Github Repository] (https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-m/Evidence-M-1.png)

