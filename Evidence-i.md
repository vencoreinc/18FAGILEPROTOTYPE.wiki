![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####i. Used at least five modern and open-source technologies, regardless of architectural layer (frontend, backend, etc)

We have implemented the application using open source technologies for backend, frontend and at infrastructure layers. For services layer we have used NodeJS and Express for application development and Mocha for Unit testing. For front-end we have used HTML5, Bootstrap, AngularJS, Angular plugins and Google Charts for development and Protractor for integration testing. The project dependencies are defined in [package.json] (https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/development/src/package.json) 

* Backend:
 * [Node.js](https://nodejs.org/) is the application platform 
 * [Express](http://expressjs.com/) is the web framework for Node.js
* Unit Testing:
 * [Mocha](http://mochajs.org/) - Used for writing unit tests framework for node.js
* Frontend:
 * [HTML5](http://www.w3.org/TR/html5/) 
 * [Bootstrap](http://getbootstrap.com/) - Used for developing responsive webpages
 * [Angularjs](https://angular.io/) - Used for binding the view and model 
 * [Google Charts](https://developers.google.com/chart/interactive/docs/gallery/geochart) - MapView component
* Integration Testing:
 * [Protractor](https://angular.github.io/protractor/#/) - Used for writing functional tests for AngularJS
 * [PhantomJS](http://phantomjs.org/) - Headless browser for running Protractor tests with Jenkins
* DevOps:
 * [Jenkins](https://jenkins-ci.org/) - Used for Continuous Integration
 * [Grunt](http://gruntjs.com/) - Used for build and archiving
 * [Selenium](http://www.seleniumhq.org/) - Selenium server to run Protractor tests
 * [Docker](https://www.docker.com/) - LxC container for deploying the application Prototype
* Code Scan
 * [NodeScanJS](http://opensecurity.in/nodejsscan/) - Used for Static Code Analyzer of the project
* 508 Compliance
 * [ACCVerify](http://warc.calpoly.edu/accessibility/accverify.html) - Used for verifying 508 compliance
* IaaS/PaaS
 * [AWS EC2](http://aws.amazon.com/ec2/) - Used for application hosting