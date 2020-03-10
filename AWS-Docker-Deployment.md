# Intro and Purpose

Project is running Successfully

## Project Description 
In this project, I have installed Docker software on ec2, then deployed Project R1(Photosite) into this Docker container and created image for the project and the image is uploaded to the docker hub. I have created EC2 instance on Amazon with the latest version of Ubuntu. Then installed Ruby on Rails onto this instance. Then, I have deployed my rails project PhotoSite on it. Run it by the command - $ sudo docker run -d -p 3000:3000 hh5829/image_name:latest.

## Youtube Url

I made two Videos:

https://youtu.be/SYYohpVZ7e8


https://youtu.be/uctB-Ms0-DU

## Discuss how your group discovered how to create a Docker Container and show how it was made
 Firstly, we tried to install docker. Then we found this website link - https://geekylane.com/install-docker-on-aws-ec2-ubuntu-18-04-script-method/ - to install docker on amazon ec2. 

## Demonstration - Screenshots

## Launching AWS Instances:

### Navigate to EC2 in AWS console:

<img width="944" alt="Screen Shot 2020-03-07 at 10 48 23 PM" src="https://user-images.githubusercontent.com/49818828/76362514-6aa9dc00-62de-11ea-9e10-89fa8a7111cc.png">


### Click on Launch instance in EC2:

<img width="977" alt="Screen Shot 2020-03-07 at 10 48 46 PM" src="https://user-images.githubusercontent.com/49818828/76362490-5fef4700-62de-11ea-8479-5a65e9bac5f1.png">


### Select Ubuntu server 18.04 LTS:

<img width="896" alt="Screen Shot 2020-03-07 at 10 49 02 PM" src="https://user-images.githubusercontent.com/49818828/76362436-4f3ed100-62de-11ea-8b94-d2430ea7581f.png">


### Select General Purpose Free tier eligible:

<img width="1237" alt="Screen Shot 2020-03-07 at 10 49 19 PM" src="https://user-images.githubusercontent.com/49818828/76362342-24547d00-62de-11ea-87f4-2c13aa72f3bc.png">

### Configure security group and add a port:

<img width="1125" alt="Screen Shot 2020-03-07 at 10 49 31 PM" src="https://user-images.githubusercontent.com/49818828/76362329-19015180-62de-11ea-8058-5450ecd6ecef.png">

### Review and Launch:

<img width="1415" alt="Screen Shot 2020-03-07 at 10 50 02 PM" src="https://user-images.githubusercontent.com/49818828/76362312-0dae2600-62de-11ea-84e7-d2cb039e5adc.png">

### Download the private Key File:

<img width="1433" alt="Screen Shot 2020-03-07 at 10 50 29 PM" src="https://user-images.githubusercontent.com/49818828/76362287-01c26400-62de-11ea-9bd9-e201c4a91220.png">

### CLick on View instances to see all the instances:

<img width="692" alt="Screen Shot 2020-03-07 at 10 50 59 PM" src="https://user-images.githubusercontent.com/49818828/76362267-f707cf00-62dd-11ea-8588-8eb4d9d6509f.png">


<img width="1199" alt="Screen Shot 2020-03-07 at 10 51 40 PM" src="https://user-images.githubusercontent.com/49818828/76362222-de97b480-62dd-11ea-8d12-8aa9b98094fe.png">



### Screenshot for ssh connection for AWS EC2:

<img width="1008" alt="Project R2- 1" src="https://user-images.githubusercontent.com/49818828/76157863-10cdca00-60c4-11ea-894f-b1c9069240cc.png">

### Screenshot for docker login: 

<img width="1028" alt="Project R2 -2" src="https://user-images.githubusercontent.com/49818828/76157871-34911000-60c4-11ea-8ffe-422edc9e9f16.png">

### Screenshot for displaying docker images:

<img width="725" alt="Project R2- 3" src="https://user-images.githubusercontent.com/49818828/76157880-4ecaee00-60c4-11ea-9838-9dc693042ac2.png">

### Screenshot for pushing docker images to Docker Hub:

<img width="749" alt="Project R2- 4" src="https://user-images.githubusercontent.com/49818828/76157889-5d190a00-60c4-11ea-9107-687233503a94.png">

### Screenshot of Docker Hub with pushed image:

<img width="1299" alt="Project R2- 8" src="https://user-images.githubusercontent.com/49818828/76157906-90f42f80-60c4-11ea-8038-c0a261a1c890.png">

### Screenshot for running PhotoSite application with Docker run:

<img width="726" alt="Project R2 - 5" src="https://user-images.githubusercontent.com/49818828/76157893-6904cc00-60c4-11ea-9d0b-8fb2b2c2f040.png">

### Running the PhotoSite application with public DNS IPV4:

<img width="798" alt="Project R2 - 7" src="https://user-images.githubusercontent.com/49818828/76157899-85a10400-60c4-11ea-9976-d83215041c97.png">

<img width="1053" alt="Project R2 -6" src="https://user-images.githubusercontent.com/49818828/76157895-73bf6100-60c4-11ea-8003-71803423728f.png">



### Answer the question: "what happens when an instance stops running?"

When an instance stops running, all the data is lost. In order not to lose our data, we can create an AMI in Amazon S3 i.e re-instance or duplicate our data. It is like we are keeping a copy of our data in S3. So, when an instance stops running, we will still have a copy of our data.

### Answer the question: "what happens when you reboot an instance and what can you do?"

When we reboot an instance, we lose our previously existing IP address and get a new IP address. In order to avoid this, we use Elastic IPs. Elastic IPs in AWS allow you to allocate an IP address. Using Elastic IPs, we can reboot an instance, still we won't lose our IP address.
