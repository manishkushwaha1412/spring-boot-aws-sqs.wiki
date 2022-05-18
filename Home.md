Welcome to the spring-boot-aws-sqs wiki!

### Amazon Account 
Create Account in AWS - Assuming AWS account is already created for the user. 

### Create Queue
Go to SQS screen in Amazon and click on create queue - you will get two option Standard and FIFO - for this we will proceed with Standard, there are few differences between these queues which is already explained in AWS SQL page. 
- Give name as my-spring-boot-queue and click on create 

### Create User and Group to access the Queue 
* Go to IAM screen and click on create group - you can give any group name say sqs-user-group 
* Assign Administrator and EC2Full Access to the group 
* Create one user say sprint-boot-sqs-user and assign above user group to the user. 
* select Programmatic access not console one 
* once user is created you will get Access Key Id and Secret Key Id - Take a note of it 

### Create Spring boot project and add AWS dependency
you can refer code which is added to this repository, required dependency is added to the POM. Please note that we need to exclude some classes and reason I don't know but couple of ways I got to resolve this 1. to add classes which I need to exclude in order to avoid conflict 2. you can configure this in application.yml (this I skipped) and excluded classes in boot. 

Once you write program as given in this repository make sure that you are changing access key, secret key and your queue name and region. 

### Run your spring boot and publish message 

Url is exposed to localhost:8181/publish{youmessage} - once message is published you can go to Amazon SQS screen and refresh your screen. 
* select queue 
* Click on send and receive messages 
* click on poll for message and you can see couple of message with ID under message section. Click on Id and popup will open and click on body. 

### Consume message through Message Listener
you need to write program in order to receive message which is published 
open your controller class where you have written function to publish the message. Write another function as below 
 ` @SqsListener("manish-queue")`
    `public void readMessageFromAWSQueue(String message){`
        `System.out.println("Message you have publish is :: "+message);`
    `}`
Start server and test, you can see when message published, immediate same message is printed on server console. 

Happy coding !!!