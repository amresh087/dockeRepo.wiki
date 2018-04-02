### 1. docker version 

docker -v

### 2. Now go to project root directory

cd  E:\newmicroservice\spring-cloud-zull-api-master\hello-server

### 3. Then run the below docker build command

docker build -f Dockerfile -t  hello-server . 

### 4.  After created docker images then you can check docker image run below command

docker images ls

### 5. Now run the application 

### 6. create account dockerhub then login

docker login

Username: amresh087

Password:******

### 7. Tag the image

docker tag image username/repository:tag

for example

docker tag com.paypal.hwsip/dcgetcntrbservice amresh087/amreshjavaproject:latest

### 8. Publish the image

docker push username/repository:tag

for example

docker push amresh087/amreshjavaproject:latest

### 9. Pull and run the image from the remote repository

docker run -p 4000:80 username/repository:tag

for example

docker run -p 8080:8080 amresh087/amreshjavaproject:latest 


