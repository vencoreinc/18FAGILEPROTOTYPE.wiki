![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)

####p. Provided sufficient documentation to install and run their prototype on another machine

Install instructions are provided in the README.MD file at the following URL
https://github.com/vencoreinc/18FAGILEPROTOTYPE/tree/master/dist

### Installing the application on another machine (non-Docker):

### Pre-Requisites:
1. node (v.0.12.4)
2. npm
3. pm2 
4. grunt-cli (v.0.4.5)
5. git

### Install instructions
1. Clone Vencore GitHub repository to a local folder "vencoredemo"

		git clone https://github.com/vencoreinc/18FAGILEPROTOTYPE.git vencoredemo

2. Change to folder "vencoredemo/development/src" and execute the following command to start the application on port 8080.  
	_If port 8080 is not available update 8080 to available port in the following command before executing it._

		sudo PORT="8080" pm2 start app.js
		

3. Test the application using the below URL replacing the appropriate values

		http://<Host IP or DNS>:<application port>  eg: http://192.162.1.1:8080
		
		