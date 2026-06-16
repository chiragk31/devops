



>> ***docker pull <image>*** : This command downloads a Docker image from Docker Hub to the

local machine.



eg. docker pull hello-world





>>***docker images*** : This command shows all Docker images available on the local system





>> ***docker ps*** :This command displays all currently running Docker containers.



>> ***docker ps -a*** :This command lists all Docker containers, including both active and

stopped containers. The -a option means “all”. 



>> ***docker pull ubuntu*** : command downloads the official Ubuntu image with the default

latest tag from Docker Hub to the local system





>>***docker run -id -d <image\_id>*** : command creates and starts a new Docker container from

the downloaded Ubuntu image in detached and interactive mode.





>> ***docker exec -it <container\_id> bash***: command is used to open an interactive Bash

terminal inside the

running Docker container with the specified container ID.





>> ***docker diff <container\_id>*** : command displays all changes made inside a Docker

container, such as added, modified, or deleted files, since the container was created.





>> ***docker commit <container\_id> <new\_image\_name>*** : command is used to create a new

Docker image from

the current state of an existing container.





>>***docker restart <container\_id>*** command is used to stop and then start a Docker container

again.dock





>>***docker rename <container\_id> <new\_name>*** : command is used to change the name of

an existing Docker container.





>> ***docker stop <container\_id>***: This command stops a running Docker container safely



>> ***docker kill <container\_id>*** : This command forcefully terminates a running Docker

container.





>> ***docker rmi <image\_id>*** : This command deletes a Docker image from the local system.







>> ***docker login*** : This command is used to log in to a Docker registry such as Docker Hub





>>***docker logout*** :This command logs out from the Docker registry and removes stored

credentials.

































