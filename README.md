# Hardening-Multi-Tier-Banking-Application-using-AWS-Systems-Manager-SSM



 Hardening Multi-Tier Application Services via Secrets Management: Create an EC2 instance with an IAM Role and use a script to securely retrieve encrypted database passwords from AWS Systems Manager (SSM) Parameter Store to avoid hardcoding credentials implementing Spring Boot Application.

Create an EC2 instance + Amazon RDS MySQL + IAM Role + SSM Parameter Store
 
Complete Practical Roadmap
Part 1
Understand the Architecture

↓

Part 2
Create Database (RDS)

↓

Part 3
Store Password in Parameter Store

↓

Part 4
Create IAM Role

↓

Part 5
Launch EC2

↓

Part 6
Attach IAM Role

↓

Part 7
Connect EC2

↓

Part 8
Install Java & Maven

↓

Part 9
Create Spring Boot Application

↓

Part 10
Retrieve Password from SSM

↓

Part 11
Connect to Database

↓

Part 12
Run Application

↓

Part 13
Cleanup
________________________________________
PART 1 – Understanding the Architecture (Theory)
Goal
Understand what we are building.
Architecture
                 Customer

                    │

                    ▼

          Spring Boot Application

                 (EC2)

                    │

          IAM Role Authentication

                    │

      AWS Parameter Store (Password)

                    │

                    ▼

          Amazon RDS (MySQL)  
Question
Why don't we store passwords like this?
spring.datasource.password=Bank@123
Answer:
Because if someone steals the source code, they also steal the database password.
Instead,
Application

↓

Ask AWS

↓

AWS returns password securely
That is called Secrets Management.
________________________________________
PART 2 – Create MySQL Database (Amazon RDS)
Step 1
Login to AWS
Open
https://console.aws.amazon.com
 

________________________________________
Step 2
Select Region
Top Right
Asia Pacific (Mumbai)

ap-south-1
 
________________________________________
Step 3
Search
RDS
Open
Amazon RDS
 

________________________________________
Step 4
Click
Create Database
 
 


________________________________________
Step 5
Choose
Standard Create
NOT
Easy Create
 


________________________________________
Step 6
Engine
Choose
MySQL
 

________________________________________
Step 7
Engine Version
Choose latest available
MySQL 8.x

________________________________________
Step 8
Template
Choose
Free Tier
If Free Tier is not shown, choose Dev/Test and review the estimated monthly cost before proceeding.
 
 

________________________________________
Step 9
DB Identifier
banking-db
 

________________________________________
Step 10
Master Username
Admin
 

________________________________________
Step 11
Credential Management
Choose
Self Managed
 

________________________________________
Step 12
Password
Bank@12345
Confirm password.
 

________________________________________
Step 13
Instance
db.t3.micro
(or whichever Free Tier eligible class AWS offers)
 
 

________________________________________
Step 14
Storage
20 GB
General Purpose SSD.
 

________________________________________
Step 15
Connectivity
VPC
Default
 

________________________________________
Public Access
Yes
(Only for this lab. In production this should normally be No.)
 
 
 

 


________________________________________
Security Group
Create New

bank-db-sg
 
 
 
 
 
 
 
 
 


________________________________________
Step 16
Click
Create Database
Wait
Creating

↓

Available
________________________________________
Step 17
Copy
Endpoint
Example
banking-db.xxxxxx.ap-south-1.rds.amazonaws.com
We'll use this later.
________________________________________
PART 3 – Store Password in Parameter Store
Search
Systems Manager
Open.
 
 

________________________________________
Left Menu
Application Management 
 
 


↓

Parameter Store 

________________________________________
Click
Create Parameter 

________________________________________
Fill
Name
/bank/database/password 

________________________________________
Description
Database Password 

________________________________________
Tier
Standard 

________________________________________
Type
SecureString  

________________________________________
Value
Bank@12345
 
 

________________________________________
Click
Create Parameter
Done.
Password is encrypted.  
 

________________________________________
PART 4 – Create IAM Role
Search
IAM 
 

________________________________________
Click
Roles

↓

Create Role 

________________________________________
Trusted Entity
AWS Service 

________________________________________
Use Case
EC2 

Next.
________________________________________
Search Policy
AmazonSSMReadOnlyAccess
Select.  

________________________________________
Next.  
 

________________________________________
Role Name
EC2-SSM-Role 
 
 

________________________________________
Create Role.
Done.  

________________________________________
PART 5 – Launch EC2
Search
EC2 

________________________________________
Click
Launch Instance 

________________________________________
Name
Banking-Application 
 

________________________________________
AMI
Amazon Linux 2023 

________________________________________
Instance Type
t2.micro

or

t3.micro 
 

________________________________________
Key Pair
Create new.
Download
bank.pem 
  


________________________________________
Network
Default.  

________________________________________
Advanced Details
Find
IAM Instance Profile
Choose
EC2-SSM-Role 
 
 

________________________________________
Launch.  

________________________________________
Wait
Running 

________________________________________
PART 6 – Connect EC2
Click
Instance

↓

Connect

↓

EC2 Instance Connect

↓

Connect
Linux terminal opens.  

________________________________________
PART 7 – Verify IAM Role
Run
aws sts get-caller-identity
Expected
{
Account:...
Arn:...
}
Good.  
 
 

________________________________________
PART 8 – Verify AWS CLI
aws --version
Expected
aws-cli/2.x 

________________________________________
PART 9 – Retrieve Password
Run
aws ssm get-parameter \ 

--name "/bank/database/password" \
--with-decryption
Output
{
Parameter:{
Value:"Bank@12345"
}
}
Success.  
 
  
 


________________________________________
PART 10 – Create Script
nano get-db-password.sh 
 

Paste
#!/bin/bash

PASSWORD=$(aws ssm get-parameter \
--name "/bank/database/password" \
--with-decryption \
--query "Parameter.Value" \
--output text)
 
echo "Password = $PASSWORD"
Save
CTRL+O

Enter

CTRL+X
________________________________________
Give permission
chmod +x get-db-password.sh 

Run
./get-db-password.sh 

Output
Password = Bank@12345 

________________________________________
PART 11 – Install Java
sudo dnf install java-17-amazon-corretto -y 
 
 
  

 

Verify
java -version  
 


________________________________________
PART 12 – Install Maven
sudo dnf install maven -y 

Verify 

mvn -version  
 


________________________________________
PART 13 – Spring Boot Application
Create a Java 17 Spring Boot project that includes:
•	Spring Web
•	Spring Data JPA
•	MySQL Driver
•	AWS SDK for SSM
In application.properties, do not include:
spring.datasource.password=...
Instead, your application should use the AWS SDK to read:
/bank/database/password
from Parameter Store at startup and use that value to configure the database connection.
________________________________________
PART 14 – Test the Application
Start the application.
mvn spring-boot:run 
 
 

Verify:
•	The password is retrieved from Parameter Store.
•	The application connects successfully to the MySQL database.
•	No database password appears in the source code or configuration file.
________________________________________
PART 15 – Cleanup (Very Important)
To avoid unnecessary charges:
1.	Delete the EC2 instance.
2.	Delete the RDS database.
3.	Delete the Parameter Store parameter.
4.	Delete the IAM role if it's no longer needed.
5.	Delete the security group (if it's not attached to any resource).
________________________________________
•	Build:
•	A Java 17 Spring Boot application
•	A Customer table in MySQL
•	REST APIs (GET /customers, POST /customers)
•	Database password fetched securely from SSM Parameter Store
•	Running on EC2
•	Connected to Amazon RDS
This demonstrates not only AWS security concepts but also a production-style Java full-stack architecture, making it an excellent end-to-end cloud security.
The application will:
•	Run on Java 17
•	Connect to MySQL RDS
•	Retrieve the database password from AWS SSM Parameter Store
•	Display customer records using a REST API
•	Never store the database password in application.properties
Important: This practical assumes you have already completed:
•	✅ Part 2: Created an RDS MySQL instance
•	✅ Part 3: Stored /bank/database/password in SSM Parameter Store
•	✅ Part 4–6: Created an EC2 instance with an IAM Role that has permission to read Parameter Store
________________________________________
PART 13 – Create Spring Boot Banking Application
Step 1: Install Java 17
On your EC2 instance:
sudo dnf install java-17-amazon-corretto -y
Verify:
java -version
Expected output:
openjdk version "17..."
________________________________________
Step 2: Install Maven
sudo dnf install maven -y
Verify:
mvn -version
________________________________________
Step 3: Create Spring Boot Project
Open:
https://start.spring.io
Choose:
Setting	Value
Project	Maven
Language	Java
Spring Boot	Latest Stable
Java	17
Group	com.bank
Artifact	bankingapp
Name	bankingapp
Packaging	Jar

 
	
________________________________________
Add Dependencies
Click Add Dependencies and select:
•	Spring Web
•	Spring Data JPA
•	MySQL Driver 
•	
AWS SDK here add it manually.
Click Generate.
Extract the ZIP.  

Open the project in IntelliJ IDEA or Eclipse.
________________________________________
Step 4: Add AWS SDK Dependency
Open:
pom.xml
Add this dependency inside <dependencies>:
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>ssm</artifactId>
</dependency>
Also add the AWS SDK BOM in the <dependencyManagement> section:
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>bom</artifactId>
            <version>2.31.50</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
Then refresh the Maven project.
________________________________________
Step 5: Create Customer Table in MySQL
Connect to your RDS database:
mysql -h YOUR_RDS_ENDPOINT \
-u admin \
-p
Enter:
Bank@12345
Create a database:
CREATE DATABASE banking;
Use it:
USE banking;
Create a table:
CREATE TABLE customer(

id INT PRIMARY KEY AUTO_INCREMENT,

name VARCHAR(50),

account_number VARCHAR(20),

balance DOUBLE

);
Insert sample data:
INSERT INTO customer(name,account_number,balance)

VALUES

('Amit','ACC1001',50000),

('Priya','ACC1002',75000),

('Rahul','ACC1003',92000);
Verify:
SELECT * FROM customer;
________________________________________
Step 6: application.properties
Open:
src/main/resources/application.properties
Write:
server.port=8080

spring.datasource.url=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/banking

spring.datasource.username=admin

spring.jpa.hibernate.ddl-auto=none

spring.jpa.show-sql=true
Notice:
There is NO PASSWORD.
________________________________________
Step 7: Create AWS SSM Service
Create:
SSMService.java
package com.bank.bankingapp.service;

import org.springframework.stereotype.Service;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.ssm.SsmClient;
import software.amazon.awssdk.services.ssm.model.GetParameterRequest;

@Service
public class SSMService {

    public String getPassword() {

        SsmClient client = SsmClient.builder()
                .region(Region.AP_SOUTH_1)
                .build();

        GetParameterRequest request = GetParameterRequest.builder()
                .name("/bank/database/password")
                .withDecryption(true)
                .build();

        return client.getParameter(request)
                .parameter()
                .value();
    }
}
What this does:
Spring Boot

↓

AWS SDK

↓

Parameter Store

↓

Decrypt Password

↓

Return Password
________________________________________
Step 8: Configure DataSource
Create:
DatabaseConfig.java
package com.bank.bankingapp.config;

import javax.sql.DataSource;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.zaxxer.hikari.HikariDataSource;
import com.bank.bankingapp.service.SSMService;

@Configuration
public class DatabaseConfig {

    @Bean
    public DataSource dataSource(SSMService service) {

        HikariDataSource ds = new HikariDataSource();

        ds.setJdbcUrl("jdbc:mysql://YOUR_RDS_ENDPOINT:3306/banking");

        ds.setUsername("admin");

        ds.setPassword(service.getPassword());

        return ds;
    }
}
Notice:
Instead of
spring.datasource.password=Bank@12345
We do:
service.getPassword();
This retrieves the password securely from AWS.
________________________________________
Step 9: Create Entity
Create:
Customer.java
@Entity

public class Customer{

@Id

@GeneratedValue

private Integer id;

private String name;

private String accountNumber;

private Double balance;

}
Generate getters and setters.
________________________________________
Step 10: Repository
public interface CustomerRepository

extends JpaRepository<Customer,Integer>{

}
________________________________________
Step 11: Controller
@RestController

public class CustomerController{

@Autowired

CustomerRepository repo;

@GetMapping("/customers")

public List<Customer> getCustomers(){

return repo.findAll();

}

}
________________________________________
Step 12: Build Project
Inside project folder:
mvn clean install
Expected:
BUILD SUCCESS
________________________________________
PART 14 – Test the Application
Run:
mvn spring-boot:run
________________________________________
What Happens Internally?
Spring Boot Starts

↓

Reads application.properties

↓

Finds URL

↓

Username

↓

Password Missing

↓

Calls SSMService

↓

AWS Parameter Store

↓

Decrypt Password

↓

Returns Password

↓

Spring Boot Connects

↓

MySQL Connected

↓

Application Started
________________________________________
Step 15: Open Browser
Visit:
http://EC2_PUBLIC_IP:8080/customers
Expected output:
[
{
"id":1,

"name":"Amit",

"accountNumber":"ACC1001",

"balance":50000

},

{

"id":2,

"name":"Priya",

"accountNumber":"ACC1002",

"balance":75000

}
]
________________________________________
Verify the Practical
Check 1
Open
application.properties
Password should not exist.
Correct:
spring.datasource.url=...

spring.datasource.username=admin
Wrong:
spring.datasource.password=Bank@12345
________________________________________
Check 2
Run:
aws ssm get-parameter \
--name "/bank/database/password" \
--with-decryption
Password is stored in AWS.
________________________________________
Check 3
Start Spring Boot.
It should connect successfully to MySQL without any password in the configuration file.
________________________________________


