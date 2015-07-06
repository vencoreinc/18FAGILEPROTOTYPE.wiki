![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####n. Setup or used continuous monitoring

Vencore selected Amazon Web Services (AWS) as the deployment target, and utilized the AWS API, infrastructure, and SVCs Dashboard as our continuous monitoring solution. The infrastructure team setup EC2 instance monitoring and alerts on AWS to monitor for high CPU and memory utilization of the deployed application. The infrastructure team will be able to take appropriate action as they receive high priority alerts.

* AWS Instance level monitoring dashboard.
![Evidence-N-1](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-n/Evidence-N-1.png?raw=true)

The security team runs static code analysis scans to continuously monitor for security issues. For the prototype, we have used [NodeJSScan](http://opensecurity.in/nodejsscan/) tool for scanning our prototype application, the scans are done nightly.