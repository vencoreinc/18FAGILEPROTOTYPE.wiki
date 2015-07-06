![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####k. Wrote unit tests for their code


We have used [Mocha](http://mochajs.org/) framework for writing unit test cases. The test cases are written in test.js file and has 2 test cases. The test case can run as a separate task or as part of build process  using Grunt tasks. The test cases are located in [Github](https://github.com/vencoreinc/18FAGILEPROTOTYPE/tree/master/development/src/test). 

Following are the instruction on how to run unit test from the source

* Clone git repository to a directory 
* Change directory to src directory in above created directory
* Run grunt unitTest task form command line

```
git clone https://github.com/vencoreinc/18FAGILEPROTOTYPE.git vencoredemo
cd vencoredemo/development/src
grunt unitTest
```

Also continues integration process will run these unitTest as part of build process. Additional details are provided in [Evidence-l](https://github.com/vencoreinc/18FAGILEPROTOTYPE/wiki/Evidence-l).