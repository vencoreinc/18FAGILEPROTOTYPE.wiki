![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####p. Provided sufficient documentation to install and run their prototype on another machine

Install instructions are provided in the README.MD file at the following URL
https://github.com/vencoreinc/18FAGILEPROTOTYPE/tree/master/dist

### Install application on another machine (non-docker):
1. Make sure you have nodejs, npm, pm2, grunt-cli and git installed.
2. Clone vencore git repository to local folder.

 ```sudo git clone https://github.com/vencoreinc/18FAGILEPROTOTYPE/vfdademo.git```

3. Change to folder "18FAGILEPROTOTYPE/vfdademo" and execure the following command to start the application on port 80. If port 80 is not available update 80 to avialble port in the following command before executing it.

	   sudo PORT="80" pm2 start app.js

4. test the application using url ```http://<Host IP or DNS>:<application port> ```  eg: http://192.162.1.1:80
