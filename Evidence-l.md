![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####l. Setup or used a continuous integration system to automate the running of tests and continuously deployed their code to their IaaS or PaaS provider.


We utilized [Jenkins](https://jenkins-ci.org/) for continuous intergration. Jenkins was configured with the GitHub plugin and webhooks to monitor the checkins. When a commit is detected, Jenkins starts the Grunt build process. 

CI steps are outlined below:

* Developer checks in code
* GitHub notifies the Jenkins CI server 
* Jenkins pulls the code from GitHub
* Jenkins runs unit tests
 * Success: Create a "dist" directory and copies the archive file and configuration files to it
 * Fail: Stop and notify the dev team
* Jenkins runs dockerfile to create a new container on AWS
 * Success: Deploy and start the application
 * Fail: Stop and notify the dev team
* Jenkins starts the Selenium server and runs integration test cases
 * Success: Creates a tag, applies to the GitHub repository and deploys the application to QC server
 * Fail: Stop and notify the developers

  
* Continuous Integration and Deployment steps
![CI Process](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-l/Evidence-l-1.png)

* Webhooks and Services setup
![Github webhooks](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-l/Evidence-l-2.png)

* Github increments the release number after tagging
![Github Tags](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-l/Evidence-l-3.png)

* DevOps Process 
           ![DevOps](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-l/DevOps_-_Jenkins_CI.gif)