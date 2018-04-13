# Create image in docker filename **Dockerfile**

FROM openjdk:8

ADD target/hello-server.jar hello-server.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "hello-server.jar"]


***



### 1. Docker version 

docker -v
***


### 2. Now go to project root directory

cd  E:\newmicroservice\spring-cloud-zull-api-master\hello-server

***

### 3. Then run the below docker build command

docker build -f Dockerfile -t  hello-server . 

***

### 4.  After created docker images then you can check docker image run below command

docker images ls

***


### 6. Create account dockerhub then login

docker login

Username: amresh087

Password:******

***

### 7. Tag the image

docker tag image username/repository:tag

For example

docker tag com.paypal.hwsip/dcgetcntrbservice amresh087/amreshjavaproject:latest
***


### 8. Publish the image

docker push username/repository:tag

for example

docker push amresh087/amreshjavaproject:latest
***


### 9. Pull and run the image from the remote repository

docker run -p 4000:80 username/repository:tag

For example

docker run -p 8080:8080 amresh087/amreshjavaproject:latest 
***






# Pull mysql image from dockerhub

docker pull mysql

***

### Then check docker image

docker images

### Now run mysql on docker 


docker run --name mysql-standalone -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=test -e MYSQL_USER=me -e MYSQL_PASSWORD=password


where mysql-standalone is mysql instance

***



# Now show container

docker container ls

***


# Now link myproject image and Mysql image


docker run -p 8080:8080 --name hello-server  --link mysql-standalone -d hello-server


***


# How can check docker log

docker logs hello-server


***



# run db2 in docker


docker run -it -p 50000:50000 -e DB2INST1_PASSWORD=db2inst1-pwd -e LICENSE=accept ibmcom/db2express-c:latest bash

su - db2inst1

db2start

Create sample schema(database) 

db2sampl
You can create another database using db2 create db <dbname> command.

`db2 create db T1HASBRD`

***



# Remove container

docker rm 785429fa23f2

where 785429fa23f2 container id

or

docker rm container name
***


# Remove image

docker rmi Image ibmcom/db2express-c

where ibmcom/db2express-c is image name



***

# Jdbc connection with db2 in docker images

db2 : [
    

    'db.dialect' : 'org.hibernate.dialect.DB2Dialect',

    'jdbc.driver': 'com.ibm.db2.jcc.DB2Driver',

    'jdbc.user'  : 'db2inst1',

    'jdbc.pass'  : 'db2inst1-pwd',

    'jdbc.url'   : 'jdbc:db2://127.0.0.1:50000/T1HASBRD'
]

***
