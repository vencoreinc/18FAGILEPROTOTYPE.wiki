![](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/vencore_letterhead.jpg)
####o. Deploy their software in a container (i.e., utilized operating-system-level virtualization)
For this effort we leveraged our existing DevOps infrastructure, and made technology and tool adjustments to conform to the RFQ constraints. Our existing infrastructure used a deployment tool called Packer, which generated VM images to be deployed into the cloud environment (AWS). Packer was used in our existing infrastructure primarily because of its support for deployment to windows based servers, and concern about the maturity of windows support with Docker.
The Team decided to switch from our tool and utilize Docker based on the information provided in the solicitation and to ensure we were compliant with the requirements.

### Installation Instructions

Following information will help in setting up a nodejs application running on a Docker container.
These instructions were tested on ubuntu 14.04.1 LTS operating system with nodejs 0.12.4 and Docker version 1.2.0.

### Pre-Requisites:
1. Linux OS. (Vencore used Ubuntu 14.04.1 LTS with nodejs version 0.12.4)
2. Docker client 1.2.0 is installed
3. Docker daemon 1.2.0 is installed
4. Following command can be executed to check if Docker client and daemon are running               
               ```sudo docker version```
5. Docker server should have internet access in order to download a Docker image from Docker Hub.
6. Port 80 available on the server where the docker container is being created.
7. sudo privileges to execute any command.

* Showing Docker version and other details
![Evidence-O-1](https://github.com/vencoreinc/18FAGILEPROTOTYPE/blob/master/evidence/Evidence-o/Evidence-O-1.png)


### Application install instructions:
1. Connect to the Docker Machine and create a folder. eg: "/vencore/docker"

2. Change to the folder created in step 1 and clone vencore git repository. 

```sudo git clone https://github.com/vencoreinc/18FAGILEPROTOTYPE/vfdademo.git```

3. change to folder "18FAGILEPROTOTYPE/dist". The following files are necessary to install the application.
                
                Dockerfile
                archive.tar
                vencoreDemoApp.sh
             
4. Run the below command to make the file executable

                sudo chmod +x vencoreDemoApp.sh

5. Run the below command to build the docker container and launch application on port 80.   
_If the application installation folder or the port need to be changed, update the script file (vencoreDemoApp.sh) before executing it. Change "AppDir" variable value to change application folder eg: AppDir="/vencore/docker/vfdademo-master". Update "PMap" variable value to change application port eg: PMap="80"._

                sudo ./vencoreDemoApp.sh > "VencoreDemoAppInstall-$(date +"%Y-%m-%d:%T").log"

6. To check if application is running, replace the appropriate values in the below URL 
 
                 http://<DockerHostIP or DNS>:<application port>   eg: http://192.162.1.1:80

