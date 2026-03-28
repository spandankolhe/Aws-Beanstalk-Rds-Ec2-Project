# Title : Using AWS Elastic Beanstalk to Set Up RDS and Access It from an EC2 Instance

---


## Architecture diagram
![Architecture](img/project-1-arch.png)


---

## Step-by-Step Setup Guide
### 1. Elastic Beanstalk Setup
- Created application using Elastic Beanstalk
- Selected platform (PHP)
- Enabled RDS while creating environment
- Used free tier instance
- Configured Cloudwatch enhanced monitoring
### 2. RDS Setup
- RDS instance was created automatically
- Got endpoint, username and password
- Checked that RDS is in same VPC
### 3. Fixing Deployment Issue
- Faced error due to subnet issue
- Fixed by ensuring VPC has multiple subnets
### 4. EC2 Setup
- Launched EC2 in same VPC
- Connected using SSH
- ssh -i key.pem ec2-user@<public-ip>
### 5. Install MySQL Client
- sudo yum install mariadb105-server -y
### 6. Connect EC2 to RDS
- mysql -h <RDS-ENDPOINT> -u admin -p
### 7. Database Setup
```
 CREATE DATABASE demo;
 USE demo;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50)
);

INSERT INTO users(name) VALUES ('test');
SELECT * FROM users;
```

### 8. PHP Setup on EC2
- sudo yum install nginx php php-mysqlnd -y
- sudo systemctl start nginx
### 9. PHP Application
- Created index.php
- Added form to insert data
- Displayed data from database
### 10. Secrets Manager Setup
- Stored DB credentials in Secrets Manager
- Used JSON format:
```
{
  "host": "endpoint",
  "username": "admin",
  "password": "password",
  "dbname": "demo"
}
```
---

## Security Considerations
- Did not allow public access to RDS
- Allowed only EC2 security group in RDS
- Avoided using 0.0.0.0/0
- Moved DB credentials to Secrets Manager
- Used IAM role to access secrets
## Screenshots and Output Examples
### 1. Beanstalk Environment
![Architecture](img/env-cr.png)

### 2. RDS Instance SG
![Architecture](img/rds-sg.png)

### 3. EC2 Connection
![Architecture](img/ec2-conn.png)

### 4. PHP Application Output
![Architecture](img/app-output.png)

### 5. Cloudwatch Monitoring
![Architecture](img/cloudwatch.png)


