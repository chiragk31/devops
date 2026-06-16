docker --version

docker -- version



docker pull redis

docker pull ubuntu



***------to view diagnostic listing of all active and***

***historically terminated containers on the system.***



docker ps -a





***------Run the command docker run -d nginx to initialize and spin up an Nginx web***

***server container in detached background mode.***





docker run nginx



docker run -d nginx  (detached)



***------Execute lifecycle commands such as docker stop to halt running containers and***

***view the status updates using docker ps -a.***



docker ps -a



docker ps



docker stop containerID





***-------Execute the command docker rm appended with a target container ID to***

***permanently delete stagnant, inactive container assets.***



docker rm containerID





***------inspect active images***



docker images





***----run docker on the specific port***



docker run -d 8080:80 nginx





\------remove docker images



docker rmi containerID





***------Execute a global removal query command docker rm 54fa5fde308c***

***731f1a07b004 to manually clean up multiple specific container instances at once.***



docker rm containeriid containerid





***-----Stop an operational system profile smoothly using its string identifier by***

***executing the targeted termination instruction docker stop ogshub.***





***---run***



docker run --name ogShub -d -p 2000:80 nginx





***-----Run the remote execution command docker exec -it ogshub ls to list the internal***

***root filesystem directory layers of a container***









*-----**. Develop a simple containerized application using Docker***



git clone fork--simple-java-maven-app



\--open the path of app simple-java-maven in cmd



mvn clean package











\----

Dockerfile

from eclipse-temurin:17



WORKDIR/APP



COPY target/\*.jar app.jar



EXPOSE 8080



ENTRYPOINT\["Java","-jar","app.jar"]







docker build -t simple-java-maven-app .





docker push imagename:latest





***-----rename***



docker ps -a



docker rename eager\_keldysh ogshub

















